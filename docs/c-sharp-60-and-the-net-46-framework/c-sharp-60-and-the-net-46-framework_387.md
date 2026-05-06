# 创建 Inventory 表

要开始构建测试数据库，请启动 Visual Studio，并使用 IDE 的“视图”菜单打开服务器资源管理器。接下来，右键单击“数据连接”节点，然后选择“创建新的 SQL Server 数据库”菜单选项（参见图 21-3）。

![9781484213339_Fig21-03.jpg](img/image01794.jpeg)

图 21-3. 在 Visual Studio 中创建新的 SQL Server 数据库

在出现的对话框中，你需要在“服务器名称”文本区域输入一个值，该值表示将创建数据库的计算机。服务器名称由计算机标识符和实例名称组成。如果你已在计算机上安装了 Microsoft SQL Server（完整版或 Express 版），请输入 `(local)`（包括括号），或者输入一个句点后跟反斜杠和实例名称（如果使用默认实例，则为空白）。例如，在我的计算机上，我需要输入 `.\SQLEXPRESS2014`。

将新数据库命名为 `AutoLot`（Windows 身份验证应该没问题；参见图 21-4）。

![9781484213339_Fig21-04.jpg](img/image01795.jpeg)
```


图 21-4. 使用 Visual Studio 创建新的 SQL Server Express 数据库

此时，`AutoLot` 数据库中没有任何数据库对象（例如表、存储过程等）。要插入新的数据库表，请右键单击“表”节点并选择“添加新表”（参见图 21-5）。

![9781484213339_Fig21-05.jpg](img/image01796.jpeg)

图 21-5. 添加 Inventory 表

使用表编辑器添加四列（`CarId`、`Make`、`Color` 和 `PetName`）。将 `CarId` 设置为 `int` 类型，其他属性设置为 `nvarchar(50)` 类型。确保 `CarId` 列已设置为主键（通过右键单击 `CarId` 行并选择“设置主键”），并设置为标识规范（在“属性”选项卡中通过向 SQL 添加 `IDENTITY` 来更改，或者如图图 21-6 所示，在表设计器中添加标识列）。另外，请注意，除 `CarId` 之外的所有列都可以分配空值。图 21-6 显示了最终的表格设置。

![9781484213339_Fig21-06.jpg](img/image01797.jpeg)

图 21-6. 设计 Inventory 表

创建表架构后，在 T-SQL 窗口中将表命名为 `Inventory`，然后通过单击“更新”按钮保存您的工作（如图 21-6 所示）。在下一个屏幕（图 21-7）上，单击“更新数据库”以提交操作。

![9781484213339_Fig21-07.jpg](img/image01798.jpeg)

图 21-7. 将 Inventory 表提交到数据库

# 向 Inventory 表添加测试记录

要向您的第一个表添加记录，请右键单击 Inventory 表图标并选择“显示表数据”。注意：如果您没有看到 `Inventory` 表，请右键单击 `Tables` 文件夹并单击“刷新”。输入您选择的几辆新车（为了更有趣，请确保包含一些颜色和品牌相同的汽车）。请记住，`CarId` 字段是一个标识列，因此数据库会为您处理创建唯一值。图 21-8 显示了一个可能的库存列表。

![9781484213339_Fig21-08.jpg](img/image01799.jpeg)

图 21-8. 填充 Inventory 表

## 编写 `GetPetName()` 存储过程

在本章后面，您将学习如何使用 ADO.NET 调用存储过程。您可能已经知道，存储过程是存储在特定数据库中的例程，通常对表数据进行操作以返回一个值。您将添加一个存储过程，该过程将根据提供的 `CarId` 值返回汽车的昵称。为此，请在服务器资源管理器中右键单击 `AutoLot` 数据库的“存储过程”节点，然后选择“添加新存储过程”。在弹出的编辑器中输入以下内容：

```
CREATE PROCEDURE GetPetName
@carID int,
@petName char(10) output
AS
SELECT @petName = PetName from Inventory where CarId = @carID
```

![Image](img/image01664.jpeg) **注意** 存储过程不必像此处所示使用输出参数返回数据；然而，这样做为讨论 `SqlParameter` 的 `Direction` 属性奠定了基础，我将在本章后面介绍该属性。

当您单击“更新”保存存储过程时，它将根据您的 `CREATE PROCEDURE` 语句自动命名为 `GetPetName`。完成此操作后，您应该会在服务器资源管理器中看到新的存储过程（参见图 21-9）。

![9781484213339_Fig21-09.jpg](img/image01800.jpeg)

图 21-9. `GetPetName` 存储过程

# 创建 Customers 和 Orders 表

`AutoLot` 数据库将有两个额外的表：`Customers` 和 `Orders`。`Customers` 表（顾名思义）将包含客户列表，并由三列表示：`CustId`（应设置为主键）、`FirstName` 和 `LastName`。您可以按照创建 `Inventory` 表时使用的相同步骤创建 `Customers` 表；请务必使用图 21-10 所示的架构创建 `Customers` 表。

![9781484213339_Fig21-10.jpg](img/image01801.jpeg)

图 21-10. 设计 Customers 表

保存并命名表后，添加一些客户记录（参见图 21-11）。

![9781484213339_Fig21-11.jpg](img/image01802.jpeg)

图 21-11. 填充 Customers 表

您将使用最后一个表 `Orders` 来表示特定客户有兴趣购买的汽车。通过将 `OrderId` 值映射到 `CarId`/`CustId` 值来实现这一点。图 21-12 显示了最后一个表的结构（再次注意，`OrderId` 是主键）。

![9781484213339_Fig21-12.jpg](img/image01803.jpeg)

图 21-12. 设计 Orders 表

现在向 `Orders` 表添加数据。您尚未创建任何表关系，因此必须手动确保输入的值在每个表中都存在。为每个 `CustId` 值选择一个唯一的 `CarId`（有关基于前面显示的示例数据的条目，请参见图 21-13）。

![9781484213339_Fig21-13.jpg](img/image01804.jpeg)

图 21-13. 填充 Orders 表

例如，本文中使用的条目表明 Dave Brenner（`CustId = 1`）对黑色宝马（`CarId = 5`）感兴趣，而 Pat Walton（`CustId = 4`）则看中了粉色宝马（`CarId = 7`）。

# 在 Visual Studio 中创建表关系

最后一项任务是在 `Customers`、`Orders` 和 `Inventory` 表之间建立父子表关系。右键单击 Orders 表并选择“打开表定义”。在列网格的右侧，右键单击“外键”并选择“添加新外键”，如图 21-14 所示。

![9781484213339_Fig21-14.jpg](img/image01805.jpeg)

图 21-14. 创建新的外键

外键的默认名称是 `FK_<CurrentTable>_ToTable`。在这种情况下，它输入的是 `FK_Orders_ToTable`。将 `ToTable` 替换为 `Inventory`。在撰写本文时，外键的属性网格存在问题，因此您必须手动更新 SQL。在 T-SQL 编辑器窗口中，更新以下行：

```
CONSTRAINT [FK_Orders_Inventory] FOREIGN KEY ([Column]) REFERENCES ToTable
```

为以下内容：

```
CONSTRAINT [FK_Orders_Inventory] FOREIGN KEY ([CarId]) REFERENCES Inventory,
```

将约束复制到 T-SQL 编辑器窗口中的新行，并将其更新为匹配以下内容（确保库存约束后跟逗号）：

```
CONSTRAINT [FK_Orders_Customers] FOREIGN KEY ([CustId]) REFERENCES [dbo].[Customers] ([CustId]),
```

表的完整 SQL 应如下所示（根据您使用的 SQL Server 版本，可能存在细微差异）：

```
CREATE TABLE [dbo].[Orders] (
  [OrderId] INT IDENTITY (1, 1) NOT NULL,
  [CustId]  INT NOT NULL,
  [CarId]   INT NOT NULL,
  PRIMARY KEY CLUSTERED ([OrderId] ASC),
  CONSTRAINT [FK_Orders_Inventory] FOREIGN KEY ([CarId])
    REFERENCES Inventory,
  CONSTRAINT [FK_Orders_Customers] FOREIGN KEY ([CustId])
    REFERENCES Customers,
);
```



在设计器中点击 `Update`，然后在弹出的对话框中再次点击 `Update`，这些关系就会被添加到 `AutoLot` 数据库中。如果在更新数据库时遇到错误，说明你输入到 orders 表中的数据不正确。例如，你在 `Orders` 表中输入了一个在 `Customers` 表中不存在的 `CustId`。请修正数据并重新更新数据库。

至此，`AutoLot` 数据库就完成了！当然，这与真实的企业级数据库相去甚远，但它足以满足你在本书剩余部分的需求。现在你有了一个可供测试的数据库，就可以深入探究 ADO.NET 数据提供程序工厂模型的细节了。

# ADO.NET 数据提供程序工厂模型

.NET 数据提供程序工厂模式允许你使用通用数据访问类型构建单一代码库。此外，通过使用应用程序配置文件（以及 `<connectionStrings>` 子元素），你可以声明式地获取提供程序和连接字符串，而无需重新编译或重新部署使用 ADO.NET API 的程序集。

要理解数据提供程序工厂的实现，请回顾表 21-1，其中提到数据提供程序中的类都派生自 `System.Data.Common` 命名空间中定义的相同基类。

- `DbCommand`：所有命令类的抽象基类
- `DbConnection`：所有连接类的抽象基类
- `DbDataAdapter`：所有数据适配器类的抽象基类
- `DbDataReader`：所有数据读取器类的抽象基类
- `DbParameter`：所有参数类的抽象基类
- `DbTransaction`：所有事务类的抽象基类

每个微软提供的数据提供程序都包含一个派生自 `System.Data.Common.DbProviderFactory` 的类类型。这个基类定义了多个用于检索特定于提供程序的数据对象的方法。以下是 `DbProviderFactory` 的成员：

```
public abstract class DbProviderFactory
{
..public virtual bool CanCreateDataSourceEnumerator { get; };
  public virtual DbCommand CreateCommand();
  public virtual DbCommandBuilder CreateCommandBuilder();
  public virtual DbConnection CreateConnection();
  public virtual DbConnectionStringBuilder CreateConnectionStringBuilder();
  public virtual DbDataAdapter CreateDataAdapter();
  public virtual DbParameter CreateParameter();
  public virtual CodeAccessPermission CreatePermission(PermissionState state);
  public virtual DbDataSourceEnumerator CreateDataSourceEnumerator();
}
```

要获取数据提供程序的 `DbProviderFactory` 派生类型，`System.Data.Common` 命名空间提供了一个名为 `DbProviderFactories`（注意类型名称中的复数形式）的类类型。你可以使用静态方法 `GetFactory()` 来获取指定数据提供程序的特定 `DbProviderFactory` 对象；只需指定一个表示包含该提供程序功能的 .NET 命名空间的字符串名称即可，如下所示：

```
static void Main(string[] args)
{
  // 获取 SQL 数据提供程序的工厂。
  DbProviderFactory sqlFactory =
    DbProviderFactories.GetFactory("System.Data.SqlClient");
...
}
```

当然，与其使用硬编码的字符串字面量来获取工厂，不如从客户端的 `*.config` 文件中读取这些信息（就像之前的 `MyConnectionFactory` 示例一样）。你很快就会学到如何做到这一点；目前，一旦你为数据提供程序获取了工厂，就可以获取相关的特定于提供程序的数据对象（例如，连接、命令和数据读取器）。

![Image](img/image01664.jpeg) **注意** 实际上，你可以将传递给 `DbProviderFactories.GetFactory()` 的参数视为数据提供程序的 .NET 命名空间名称。实际上，`machine.config` 中的值会使用这个字符串值从全局程序集缓存中动态加载正确的库。

# 完整的数据提供程序工厂示例

作为一个完整的示例，你可以创建一个新的 C# 控制台应用程序（命名为 `DataProviderFactory`），用于打印 `AutoLot` 数据库中的汽车库存信息。在这个初始示例中，你将把数据访问逻辑直接硬编码在 `DataProviderFactory.exe` 程序集中（目前为了简单起见）。然而，当你开始深入研究 ADO.NET 编程模型的细节时，你会将数据逻辑隔离到一个特定的 .NET 代码库中，并在本书的剩余部分使用它。

首先，添加对 `System.Configuration.dll` 程序集的引用，并导入 `System.Configuration` 命名空间。接下来，更新 `App.config` 文件，添加一个空的 `<appSettings>` 元素。添加一个新的键值对，键名为 `provider`，其值映射到你想要获取的数据提供程序的命名空间名称（`System.Data.SqlClient`）。同时，定义一个连接字符串，表示与 `AutoLot` 数据库（位于 SQL Server Express 的本地实例上）的连接。

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
 <appSettings>
  <!-- 使用哪个提供程序？ -->
  <add key="provider" value="System.Data.SqlClient" />

<!-- 使用哪个连接字符串？ -->
  <add key="connectionString" value= "Data Source=(local)\SQLEXPRESS2014;
            Initial Catalog=AutoLot;Integrated Security=True"/>
 </appSettings>
 <startup>
  <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6"/>
 </startup>
</configuration>
```

![Image](img/image01664.jpeg) **注意** 稍后你将更详细地了解连接字符串；不过，如果你在服务器资源管理器中选择 `AutoLot` 数据库图标，可以从 Visual Studio 属性窗口的连接字符串属性中复制并粘贴正确的连接字符串。

现在你有了一个正确的 `*.config` 文件，就可以使用 `ConfigurationManager.AppSettings` 索引器读取 `provider` 和 `connectionString` 的值。`provider` 值将被传递给 `DbProviderFactories.GetFactory()`，以获取特定于数据提供程序的工厂类型。你将使用 `connectionString` 值来设置 `DbConnection` 派生类型的 `ConnectionString` 属性。

假设你已经导入了 `System.Data`、`System.Data.Common` 和 `static System.Console` 命名空间，你可以像这样更新你的 `Main()` 方法：

```
static void Main(string[] args)
{
  WriteLine("***** 数据提供程序工厂乐趣多 *****\n");
  // 从 *.config 获取连接字符串/提供程序。
  string dataProvider =
    ConfigurationManager.AppSettings["provider"];
  string connectionString =
    ConfigurationManager.AppSettings["connectionString"];

// 获取工厂提供程序。
  DbProviderFactory factory = DbProviderFactories.GetFactory(dataProvider);

// 现在获取连接对象。
  using (DbConnection connection = factory.CreateConnection())
  {
    if (connection == null)
    {
      ShowError("Connection");
      return;
    }
    WriteLine($"你的连接对象是: {connection.GetType().Name}");
    connection.ConnectionString = connectionString;
    connection.Open();

// 创建命令对象。
    DbCommand command = factory.CreateCommand();
    if (command == null)
    {
      ShowError("Command");
      return;
    }
    WriteLine($"你的命令对象是: {command.GetType().Name}");
    command.Connection = connection;
    command.CommandText = "Select * From Inventory";

// 使用数据读取器打印数据。
    using (DbDataReader dataReader = command.ExecuteReader())
    {
      WriteLine($"你的数据读取器对象是: {dataReader.GetType().Name}");

WriteLine("\n***** 当前库存 *****");
      while (dataReader.Read())
        WriteLine($"-> 汽车 #{dataReader["CarId"]} 是 {dataReader["Make"]}。");
    }
  }
  ReadLine();
}

private static void ShowError(string objectName)
{
  WriteLine($"创建 {objectName} 时出现问题");
    ReadLine();
}
```



请注意，出于诊断目的，你可以使用反射服务来打印底层连接、命令和数据读取器的名称。如果运行此应用程序，你将在控制台中看到 `AutoLot` 数据库的 `Inventory` 表中打印出以下当前数据：

```
***** Fun with Data Provider Factories *****

Your connection object is a: SqlConnection
Your command object is a: SqlCommand
Your data reader object is a: SqlDataReader

***** Current Inventory *****
-> Car #1 is a VW.
-> Car #2 is a Ford.
-> Car #3 is a Saab.
-> Car #4 is a Yugo.
-> Car #5 is a BMW.
-> Car #6 is a BMW.
-> Car #7 is a BMW.
```

现在，将 `*.config` 文件更改为指定 `System.Data.OleDb` 作为数据提供程序（并使用 `Provider` 段更新连接字符串，并将 `Integrated Security` 的值从 `true` 更改为 `SSPI`），如下所示：

```
<configuration>
 <appSettings>
  <!-- 使用哪个提供程序？ -->
  <add key="provider" value="System.Data.OleDb" />
  <!-- 使用哪个连接字符串？ -->
  <add key="cnStr" value=
  "Provider=SQLOLEDB;Data Source=(local)\SQLEXPRESS2014;
    Integrated Security=SSPI;Initial Catalog=AutoLot"/>
 </appSettings>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6"/>
  </startup>
</configuration>
```

这样做表明在后台使用了 `System.Data.OleDb` 类型，并给出以下输出：

```
***** Fun with Data Provider Factories *****

Your connection object is a: OleDbConnection
Your command object is a: OleDbCommand
Your data reader object is a: OleDbDataReader

***** Current Inventory *****
-> Car #1 is a VW.
-> Car #2 is a Ford.
-> Car #3 is a Saab.
-> Car #4 is a Yugo.
-> Car #5 is a BMW.
-> Car #6 is a BMW.
-> Car #7 is a BMW.
```

当然，根据你对 ADO.NET 的经验，你可能不太确定连接、命令和数据读取器对象实际上*做*什么。暂时不必纠结于细节（毕竟本章还有不少篇幅！）。此时，只需知道你可以使用 ADO.NET 数据提供程序工厂模型来构建一个单一的代码库，该代码库能够以声明方式使用各种数据提供程序。

## 数据提供程序工厂模型的潜在缺点

尽管这是一个强大的模型，但你必须确保代码库仅通过抽象基类的成员使用所有提供程序共有的类型和方法。因此，在编写代码库时，你只能使用 `DbConnection`、`DbCommand` 以及 `System.Data.Common` 命名空间中其他类型公开的成员。

鉴于此，你可能会发现这种通用方法阻止你直接访问特定 DBMS 的某些高级功能。如果你必须能够调用底层提供程序（例如 `SqlConnection`）的特定成员，你可以通过显式转换来实现，如下例所示：

```
using (DbConnection connection = factory.CreateConnection())
{
  if (connection == null)
  {
    ShowError("Connection");
    return;
  }
  WriteLine($"Your connection object is a: {connection.GetType().Name}");
  connection.ConnectionString = connectionString;
  connection.Open();

var sqlConnection = connection as SqlConnection;
  if (sqlConnection != null)
  {
    // 打印出所使用的 SQL Server 版本。
    WriteLine(sqlConnection.ServerVersion);
  }
  // 为简洁起见，省略了其余部分
}
```

然而，这样做时，你的代码库会变得难以维护（且灵活性降低），因为你必须添加许多运行时检查。尽管如此，如果你需要以尽可能灵活的方式构建数据访问库，数据提供程序工厂模型提供了一个很好的机制。

# `<connectionStrings>` 元素

目前，你的连接字符串数据位于 `*.config` 文件的 `<appSettings>` 元素中。应用程序配置文件可以定义一个名为 `<connectionStrings>` 的元素。在此元素内，你可以定义任意数量的名称-值对，这些名称-值对可以使用 `ConfigurationManager.ConnectionStrings` 索引器以编程方式读入内存。这种方法（与使用 `<appSettings>` 元素和 `ConfigurationManager.AppSettings` 索引器相比）的一个优点是，你可以以一致的方式为单个应用程序定义多个连接字符串。

为了演示这一点，请按如下方式更新当前的 `App.config` 文件（请注意，每个连接字符串都使用 `name` 和 `connectionString` 属性进行记录，而不是你在 `<appSettings>` 中找到的 `key` 和 `value` 属性）：

```
<configuration>
 <appSettings>
  <!-- 使用哪个提供程序？ -->
  <add key="provider" value="System.Data.SqlClient" />
 </appSettings>

<!-- 这里是连接字符串。 -->
  <connectionStrings>
    <add name ="AutoLotSqlProvider" connectionString =
        "Data Source=(local)\SQLEXPRESS2014;
        Integrated Security=SSPI;Initial Catalog=AutoLot"/>

<add name ="AutoLotOleDbProvider" connectionString =
        "Provider=SQLOLEDB;Data Source=(local)\SQLEXPRESS2014;
        Integrated Security=SSPI;Initial Catalog=AutoLot"/>
 </connectionStrings>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6"/>
  </startup>
</configuration>
```

现在，你可以按如下方式更新 `Main()` 方法：

```
static void Main(string[] args)
{
  WriteLine("***** Fun with Data Provider Factories *****\n");
  string dataProvider =
    ConfigurationManager.AppSettings["provider"];
  string connectionString =
    ConfigurationManager.ConnectionStrings["AutoLotSqlProvider"].ConnectionString;
...
}
```

至此，你已经拥有一个应用程序，它可以使用中立的代码库显示 `AutoLot` 数据库的 `Inventory` 表的结果。将提供程序名称和连接字符串卸载到外部的 `*.config` 文件中，意味着数据提供程序工厂模型可以在后台动态加载正确的提供程序。在完成第一个示例之后，你现在可以深入了解 ADO.NET 连接层的细节。

![Image](img/image01664.jpeg) **注意** 既然你已经了解了 ADO.NET 数据提供程序工厂的作用，本书中的其余示例将专注于手头的任务，显式使用 `System.Data.SqlClient` 命名空间中的类型。如果你使用不同的数据库管理系统（例如 Oracle），则需要相应地更新你的代码库。

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 21 章` 子目录中找到 `DataProviderFactory` 项目。

# 理解 ADO.NET 的连接层

回顾一下，ADO.NET 的*连接层*允许你使用数据提供程序的连接、命令和数据读取器对象与数据库进行交互。你已经在之前的 `DataProviderFactory` 应用程序中使用过这些对象，现在你将再次经历这个过程，这次使用一个扩展的示例。当你想要连接到数据库并使用数据读取器对象读取记录时，需要执行以下步骤：

1. 分配、配置并打开你的连接对象。
2. 分配并配置一个命令对象，将连接对象指定为构造函数参数或使用 `Connection` 属性。
3. 在配置好的命令类上调用 `ExecuteReader()`。
4. 使用数据读取器的 `Read()` 方法处理每条记录。

为了开始，创建一个名为 `AutoLotDataReader` 的新控制台应用程序项目，并导入 `System.Data` 和 `System.Data.SqlClient` 命名空间。以下是 `Main()` 中的完整代码（随后将进行分析）：

```
class Program
{
  static void Main(string[] args)
  {
    WriteLine("***** Fun with Data Readers *****\n");
```


```csharp
// 创建并打开连接。
using (SqlConnection connection = new SqlConnection())
{
    connection.ConnectionString =
        @"Data Source=(local)\SQLEXPRESS2014;Integrated Security=SSPI;" +
        "Initial Catalog=AutoLot";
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
            WriteLine($"-> Make: {myDataReader["Make"]}, PetName: {myDataReader["PetName"]}, Color: {myDataReader["Color"]}.");
        }
    }
}
ReadLine();
```

## 使用连接对象

使用数据提供程序的第一步是利用连接对象（如前所述，它派生自 `DbConnection`）与数据源建立会话。.NET 连接对象带有一个格式化的*连接字符串*；该字符串包含多个由分号分隔的名称-值对。你可以使用这些信息来标识要连接的机器名称、所需的安全设置、该机器上的数据库名称以及其他特定于数据提供程序的信息。

从前面的代码可以看出，`Initial Catalog` 名称指的是你要建立会话的数据库。`Data Source` 名称标识了维护该数据库的机器名称。在这里，`(local)` 允许你定义一个单一的标记来指定当前的本地机器（无论该机器的实际名称是什么），而 `\SQLEXPRESS2014` 标记则告知 SQL Server 提供程序，你正在连接一个命名实例为 SQLEXPRESS2014 的 SQL Server Express 版本。如果你是在本地计算机上设置为默认实例的 Microsoft SQL Server 上创建了 `AutoLot`，则指定 `Data Source=(local)`）。

![Image](img/image01664.jpeg) **注意** 还有一种机制使用 `(LocalDb)` 作为服务器名称。这会将数据库与项目/解决方案一起存储。你仍然可以通过服务器资源管理器使用 `(LocalDb)\MSSQLLocalDB` 作为服务器名称（或 `(LocalDb)\v11.0`，具体取决于你的 Visual Studio 起始模板版本）来访问该数据库。

除此之外，你还可以提供任意数量的表示安全凭据的标记。在这里，你将 `Integrated Security` 设置为 `SSPI`（对于 SQL Server 连接字符串，相当于 `true`），这将使用当前的 Windows 帐户凭据进行用户身份验证。

![Image](img/image01664.jpeg) **注意** 请查阅 .NET Framework 4.6 SDK 文档中数据提供程序连接对象的 `ConnectionString` 属性，以了解针对特定 DBMS 的每个名称-值对的更多信息。

建立连接字符串后，你可以调用 `Open()` 来与 DBMS 建立连接。除了 `ConnectionString`、`Open()` 和 `Close()` 成员之外，连接对象还提供了许多成员，允许你配置有关连接的其他设置，例如超时设置和事务信息。表 21-5 列出了 `DbConnection` 基类的一些（但不是全部）成员。

表 21-5. DbConnection 类型的成员

| 成员 | 含义 |
| --- | --- |
| `BeginTransaction()` | 使用此方法开始数据库事务。 |
| `ChangeDatabase()` | 使用此方法更改打开的连接上的数据库。 |
| `ConnectionTimeout` | 此只读属性返回在终止并生成错误之前建立连接时要等待的时间（默认值为 15 秒）。如果要更改默认值，请在连接字符串中指定 `Connect Timeout` 段（例如 `Connect Timeout=30`）。 |
| `Database` | 此只读属性获取连接对象所维护的数据库的名称。 |
| `DataSource` | 此只读属性获取连接对象所维护的数据库的位置。 |
| `GetSchema()` | 此方法返回一个包含数据源架构信息的 `DataTable` 对象。 |
| `State` | 此只读属性获取连接的当前状态，该状态由 `ConnectionState` 枚举表示。 |

`DbConnection` 类型的属性通常是只读的，并且仅在你想在运行时获取连接的特征时才有用。当你需要覆盖默认设置时，必须修改连接字符串本身。例如，以下连接字符串将 `connection timeout` 设置从 15 秒更改为 30 秒：

```csharp
static void Main(string[] args)
{
    WriteLine("***** 数据读取器乐趣无穷 *****\n");

    using(SqlConnection connection = new SqlConnection())
    {
        connection.ConnectionString =
            @"Data Source=(local)\SQLEXPRESS2014;" +
            "Integrated Security=SSPI;Initial Catalog=AutoLot;Connect Timeout=30";
        connection.Open();

        // 新的辅助函数（见下文）。
        ShowConnectionStatus(connection);
        ...
    }
}
```

在前面的代码中，你将连接对象作为参数传递给 `Program` 类中一个名为 `ShowConnectionStatus()` 的新静态辅助方法，其实现如下：

```csharp
static void ShowConnectionStatus(SqlConnection connection)
{
    // 显示当前连接对象的各种统计信息。
    WriteLine("***** 关于你的连接的信息 *****");
    WriteLine($"数据库位置: {connection.DataSource}");
    WriteLine($"数据库名称: {connection.Database}");
    WriteLine($"超时时间: {connection.ConnectionTimeout}");
    WriteLine($"连接状态: {connection.State}\n");
}
```

虽然这些属性大多不言自明，但 `State` 属性值得特别提及。你可以为此属性分配 `ConnectionState` 枚举的任何值，如下所示：

```csharp
public enum ConnectionState
{
    Broken, Closed,
    Connecting, Executing,
    Fetching, Open
}
```

然而，唯一有效的 `ConnectionState` 值是 `ConnectionState.Open`、`ConnectionState.Connecting` 和 `ConnectionState.Closed`（此枚举的其余成员保留供将来使用）。此外，关闭当前连接状态为 `ConnectionState.Closed` 的连接始终是安全的。

# 使用 ConnectionStringBuilder 对象

以编程方式处理连接字符串可能很繁琐，因为它们通常表示为字符串字面量，难以维护且极易出错。Microsoft 提供的 ADO.NET 数据提供程序支持*连接字符串生成器对象*，它允许你使用强类型属性建立名称-值对。请考虑对当前 `Main()` 方法进行以下更新：

```csharp
static void Main(string[] args)
{
    WriteLine("***** 数据读取器乐趣无穷 *****\n");

    // 通过生成器对象创建连接字符串。
    var cnStringBuilder = new SqlConnectionStringBuilder
    {
        InitialCatalog = "AutoLot",
        DataSource = @"(local)\SQLEXPRESS2014",
        ConnectTimeout = 30,
        IntegratedSecurity = true
    };

    using(SqlConnection connection = new SqlConnection())
    {
        connection.ConnectionString = cnStringBuilder.ConnectionString;
        connection.Open();
        ShowConnectionStatus(connection);
        ...
    }
    ReadLine();
}
```


在本次迭代中，你创建了一个`SqlConnectionStringBuilder`实例，相应地设置其属性，并通过`ConnectionString`属性获取内部字符串。另请注意，你使用了该类型的默认构造函数。如果你愿意，也可以通过传入现有连接字符串作为起点来创建数据提供程序的连接字符串生成器对象（当你从`App.config`文件动态读取这些值时，这会很有帮助）。一旦你用初始字符串数据填充了该对象，就可以使用相关属性更改特定的名称-值对，如下例所示：

```
static void Main(string[] args)
{
  WriteLine("***** 数据读取器趣味实践 *****\n");

// 假设你确实从 *.config 文件中获取了 connectionString 值。
  string connectionString = @"Data Source=(local)\SQLEXPRESS;" +
                  "Integrated Security=SSPI;Initial Catalog=AutoLot";

SqlConnectionStringBuilder cnStringBuilder =
    new SqlConnectionStringBuilder(connectionString);

// 更改超时值。
  cnStringBuilder.ConnectTimeout = 5;
...
}
```

## 使用命令对象

现在你已经更好地理解了连接对象的作用，下一步要了解的是如何向目标数据库提交 SQL 查询。`SqlCommand` 类型（派生自 `DbCommand`）是 SQL 查询、表名或存储过程的面向对象表示。你可以使用 `CommandType` 属性指定命令的类型，该属性可以取 `CommandType` 枚举中的任何值，如下所示：

```
public enum CommandType
{
  StoredProcedure,
  TableDirect,
  Text // 默认值。
}
```

创建命令对象时，你可以将 SQL 查询作为构造函数参数建立，或直接使用 `CommandText` 属性。此外，创建命令对象时，你需要指定要使用的连接。同样，你可以将其作为构造函数参数或通过 `Connection` 属性来完成。请考虑以下代码片段：

```
// 通过构造函数参数创建命令对象。
string sql = "Select * From Inventory";
SqlCommand myCommand = new SqlCommand(sql, connection);
// 通过属性创建另一个命令对象。
SqlCommand testCommand = new SqlCommand();
testCommand.Connection = connection;
testCommand.CommandText = sql;
```

请注意，此时你实际上并未将 SQL 查询提交给 `AutoLot` 数据库，而是为将来使用准备了命令对象的状态。表 21-6 突出了 `DbCommand` 类型的一些其他成员。

表 21-6. `DbCommand` 类型的成员

| 成员 | 含义 |
| --- | --- |
| `CommandTimeout` | 获取或设置执行命令时等待的时间，超过该时间将终止尝试并生成错误。默认值为 30 秒。 |
| `Connection` | 获取或设置此 `DbCommand` 实例使用的 `DbConnection`。 |
| `Parameters` | 获取用于参数化查询的 `DbParameter` 对象集合。 |
| `Cancel()` | 取消命令的执行。 |
| `ExecuteReader()` | 执行 SQL 查询并返回数据提供程序的 `DbDataReader` 对象，该对象提供对查询结果的只进、只读访问。 |
| `ExecuteNonQuery()` | 执行 SQL 非查询（例如，插入、更新、删除或创建表）。 |
| `ExecuteScalar()` | `ExecuteReader()` 方法的轻量级版本，专门为单例查询（例如，获取记录计数）而设计。 |
| `Prepare()` | 在数据源上创建命令的预编译（或已编译）版本。你可能知道，*预编译查询*执行速度稍快，并且在需要多次执行相同查询（通常每次使用不同参数）时非常有用。 |

## 使用数据读取器

建立活动连接和 SQL 命令后，下一步是将查询提交给数据源。你可能猜到，有多种方法可以做到这一点。`DbDataReader` 类型（实现 `IDataReader`）是从数据存储中获取信息的最简单、最快的方法。回想一下，数据读取器表示一次返回一条记录的只进、只读数据流。因此，数据读取器仅在向底层数据存储提交 SQL 选择语句时有用。

当你需要快速遍历大量数据且不需要维护内存中的表示时，数据读取器非常有用。例如，如果你从表中请求 20,000 条记录以存储到文本文件中，将所有这些信息保存在 `DataSet` 中会相当消耗内存（因为 `DataSet` 会同时将整个查询结果保存在内存中）。

更好的方法是创建一个数据读取器，尽可能快地遍历每条记录。但请注意，数据读取器对象（与你稍后将检查的数据适配器对象不同）会保持与数据源的连接打开，直到你显式关闭连接。

你可以通过调用 `ExecuteReader()` 从命令对象获取数据读取器对象。数据读取器表示它从数据库读取的当前记录。数据读取器有一个索引器方法（例如，C# 中的 `[]` 语法），允许你访问当前记录中的列。你可以按名称或基于零的整数访问该列。

以下数据读取器的用法利用了 `Read()` 方法来确定何时到达记录末尾（使用 `false` 返回值）。对于从数据库读取的每条传入记录，你使用类型索引器打印每辆汽车的品牌、昵称和颜色。另请注意，你在处理完记录后立即调用 `Close()`，这会释放连接对象。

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
      WriteLine($"-> 品牌: { myDataReader["Make"]}, 昵称: { myDataReader["PetName"]}, 颜色: { myDataReader["Color"]}.");
    }
  }
  ReadLine();
}
```

在前面的代码片段中，你重载了数据读取器对象的索引器，以接受 `string`（表示列名）或 `int`（表示列的序号位置）。因此，你可以通过以下更新来清理当前的读取器逻辑（并避免硬编码的字符串名称）（注意 `FieldCount` 属性的使用）：

```
while (myDataReader.Read())
{
  WriteLine("***** 记录 *****");
  for (int i = 0; i < myDataReader.FieldCount; i++)
  {
    WriteLine($"{myDataReader.GetName(i)} = { myDataReader.GetValue(i)} ");
  }
  WriteLine();
}
```

如果你此时编译并运行项目，应该会看到 `AutoLot` 数据库的 `Inventory` 表中所有汽车的列表。以下输出显示了我自己版本的 `AutoLot` 中的前几条记录：

```
***** 数据读取器趣味实践 *****

***** 关于你的连接的信息 *****
数据库位置: (local)\SQLEXPRESS2014
数据库名称: AutoLot
超时: 30
连接状态: 打开

***** 记录 *****
CarId = 1
品牌 = VW
颜色 = Black
昵称 = Zippy

***** 记录 *****
CarId = 2
品牌 = Ford
颜色 = Rust
昵称 = Rusty
```

## 使用数据读取器获取多个结果集

数据读取器对象可以使用单个命令对象获取多个结果集。例如，如果你想从 `Inventory` 表中获取所有行，以及从 `Customers` 表中获取所有行，你可以使用分号分隔符指定两个 SQL `Select` 语句，如下所示：

```
string sql = "Select * From Inventory;Select * from Customers";
```



获取数据读取器后，可以使用 `NextResult()` 方法遍历每个结果集。请注意，系统始终会自动返回第一个结果集。因此，如果你想读取每个表的行，可以构建以下迭代结构：

```
do
{
  while (myDataReader.Read())
  {
    WriteLine("***** 记录 *****");
    for (int i = 0; i < myDataReader.FieldCount; i++)
    {
      WriteLine($"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)}");
    }
    WriteLine();
  }
} while (myDataReader.NextResult());
```

至此，你应该更清楚地了解数据读取器对象所提供的功能。请始终记住，数据读取器只能处理 SQL `Select` 语句；你不能使用它通过 `Insert`、`Update` 或 `Delete` 请求来修改现有的数据库表。修改现有数据库需要进一步研究命令对象。

![Image](img/image01664.jpeg) **源代码**  你可以在 `第 21 章` 子目录中找到 AutoLotDataReader 项目。

# 构建可重用的数据访问库

`ExecuteReader()` 方法提取一个数据读取器对象，该对象允许你使用只进、只读的信息流来检查 SQL `Select` 语句的结果。但是，当你想要提交导致修改给定表（或任何其他非查询 SQL 语句，例如创建表或授予权限）的 SQL 语句时，你需要调用命令对象的 `ExecuteNonQuery()` 方法。此单一方法根据命令文本的格式执行插入、更新和删除操作。

![Image](img/image01664.jpeg) **注意**  从技术上讲，*非查询* 是指不返回结果集的 SQL 语句。因此，`Select` 语句是查询，而 `Insert`、`Update` 和 `Delete` 语句则不是。鉴于此，`ExecuteNonQuery()` 返回一个表示受影响行数的 `int`，而不是一组新的记录。

接下来，你将学习如何仅通过调用 `ExecuteNonQuery()` 来修改现有数据库；你的下一个目标是构建一个自定义数据访问库，该库可以封装对 `AutoLot` 数据库进行操作的过程。在生产级环境中，你的 ADO.NET 逻辑几乎总是被隔离到一个 .NET `*.dll` 程序集中，原因很简单：代码重用！本章的第一个示例没有这样做，只是为了让你专注于手头的任务；然而，对于每个需要与 `AutoLot` 数据库交互的应用程序，编写*相同*的连接逻辑、*相同*的数据读取逻辑和*相同*的命令逻辑将是一种浪费时间的行为。

将数据访问逻辑隔离到 .NET 代码库中意味着，使用任何类型前端（例如，基于控制台、桌面或 Web）的多个应用程序都可以以语言无关的方式引用该库。因此，如果你使用 C# 编写数据库，其他开发人员可以选择他们喜欢的 .NET 语言来构建 UI。

在本章中，你的数据库（`AutoLotDAL.dll`）将包含一个命名空间（`AutoLotConnectedLayer`），该命名空间使用 ADO.NET 的连接类型与 `AutoLot` 交互。在下一章中，你将向同一个 `*.dll` 添加一个新的命名空间（`AutoLotDisconnectionLayer`），其中包含使用断开连接层与 `AutoLot` 通信的类型。在第 23 章中，你将使用 Entity Framework 创建一个完整的数据访问层。在本书的其余部分，多个应用程序将利用这个库。

首先，创建一个名为 AutoLotDAL（*AutoLot 数据访问层* 的缩写）的新 C# 类库项目，并删除默认的类文件。使用“项目”![image](img/image01665.jpeg)“新建文件夹”菜单选项添加一个新文件夹（确保在解决方案资源管理器中选中了项目），并将此文件夹命名为 `ConnectedLayer`。在此新文件夹中，添加一个名为 `InventoryDAL.cs` 的新类，并将该类更改为 `public`。此类将定义各种成员来与 `AutoLot` 数据库的 `Inventory` 表进行交互。最后，导入以下 .NET 命名空间：

```
using System;

// 你将使用 SQL Server
// 提供程序；但是，为了获得更大的灵活性，
// 也可以使用 ADO.NET
// 工厂模式。
using System.Data;
using System.Data.SqlClient;
using System.Collections.Generic;

namespace AutoLotDAL.ConnectedLayer
{
  public class InventoryDAL
  {
  }
}
```

![Image](img/image01664.jpeg) **注意**  你可能还记得第 13 章中提到，当对象使用管理原始资源的类型（例如数据库连接）时，实现 `IDisposable` 并编写适当的终结器是一种良好的做法。在生产环境中，像 `InventoryDAL` 这样的类也会这样做；但在这里你不会这样做，以便专注于 ADO.NET 的细节。

# 添加连接逻辑

你必须完成的第一项任务是定义一些方法，允许调用者使用有效的连接字符串连接到数据源以及从数据源断开连接。你将硬编码你的 `AutoLotDAL.dll` 程序集以使用 `System.Data.SqlClient` 的类型，因此你需要定义一个 `SqlConnection` 的私有成员变量，该变量在创建 `InventoryDAL` 对象时分配。同时，定义一个名为 `OpenConnection()` 的方法和另一个名为 `CloseConnection()` 的方法来与此成员变量交互。

```
public class InventoryDAL
{
  // 此成员将被所有方法使用。
  private SqlConnection _sqlConnection = null;

  public void OpenConnection(string connectionString)
  {
    _sqlConnection = new SqlConnection {ConnectionString = connectionString};
    _sqlConnection.Open();
  }

  public void CloseConnection()
  {
    _sqlConnection.Close();
  }
}
```

为简洁起见，你的 `InventoryDAL` 类型不会测试可能的异常，也不会在各种情况下（例如，格式错误的连接字符串）抛出自定义异常。如果你要构建一个工业级的数据访问库，你绝对应该使用结构化异常处理技术来处理任何运行时异常。

# 添加插入逻辑

向 `Inventory` 表中插入新记录就像格式化 SQL `Insert` 语句（基于用户输入）并使用命令对象调用 `ExecuteNonQuery()` 一样简单。你可以通过向 `InventoryDAL` 类型添加一个名为 `InsertAuto()` 的公共方法来查看其实际效果，该方法接受四个参数，这些参数映射到 `Inventory` 表的四列（`CarId`、`Color`、`Make` 和 `PetName`）。你使用这些参数来格式化一个字符串类型以插入新记录。最后，使用你的 `SqlConnection` 对象执行 SQL 语句。

```
public void InsertAuto(int id, string color, string make, string petName)
{
  // 格式化并执行 SQL 语句。
  string sql = "Insert Into Inventory" +
    $"(Make, Color, PetName) Values ('{make}', '{color}', '{petName}')";

  // 使用我们的连接执行。
  using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
  {
    command.ExecuteNonQuery();
  }
}
```

此方法在语法上是正确的，但你可以提供一个重载版本，允许调用者传入一个强类型类，该类表示新行的数据。向你的项目添加一个名为 `Models` 的新文件夹，并添加一个名为 `NewCar` 的新 `public` 类。定义以下新的 `NewCar` 类，该类表示 `Inventory` 表中的新行：



```csharp
public class NewCar
{
  public int CarId { get; set; }
  public string Color { get; set; }
  public string Make { get; set; }
  public string PetName { get; set; }
}
```

现在，将以下版本的 `InsertAuto()` 方法添加到你的 `InventoryDAL` 类中（在类顶部添加 `using AutoLotDAL.Models` 指令）：

```csharp
public void InsertAuto(NewCar car)
{
  // 格式化并执行 SQL 语句。
  string sql = "Insert Into Inventory" +
    "( Make, Color, PetName) Values" +
    $"('{car.Make}', '{car.Color}', '{car.PetName}')";

// 使用我们的连接执行。
  using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
  {
    command.ExecuteNonQuery();
  }
}
```

定义表示关系数据库中记录的类是构建数据访问库的常见方式。事实上，正如你将在第 23 章中看到的，ADO.NET 实体框架可以自动生成强类型类，使你能够与数据库数据进行交互。与此相关，ADO.NET 的*断开连接层*（参见第 22 章）会生成强类型的 `DataSet` 对象，以表示关系数据库中给定表的数据。

![Image](img/image01664.jpeg) **注意** 你可能知道，从安全角度来看，使用字符串拼接构建 SQL 语句可能存在风险（想想：SQL 注入攻击）。构建命令文本的首选方法是使用参数化查询，你很快就会了解这一点。

# 添加删除逻辑

删除现有记录就像插入新记录一样简单。与创建 `InsertAuto()` 代码时不同，这次你将学习一个重要的 `try`/`catch` 作用域，它用于处理尝试删除 `Customers` 表中某个客户当前已订购的汽车的可能性。将以下方法添加到 `InventoryDAL` 类类型中：

```csharp
public void DeleteCar(int id)
{
  // 删除具有指定 CarId 的汽车
  string sql = $"Delete from Inventory where CarId = '{id}'";
  using(SqlCommand command = new SqlCommand(sql, _sqlConnection))
  {
    try
    {
      command.ExecuteNonQuery();
    }
    catch(SqlException ex)
    {
      Exception error = new Exception("抱歉！该车已被订购！", ex);
      throw error;
    }
  }
}
```

# 添加更新逻辑

在更新 `Inventory` 表中现有记录时，首先要决定的是允许调用者更改什么，无论是汽车的颜色、昵称、品牌，还是以上所有内容。赋予调用者完全灵活性的一种方法是定义一个接受 `string` 类型参数来表示任何 SQL 语句的方法，但这充其量是有风险的。

理想情况下，你希望有一组方法，允许调用者以多种方式更新记录。然而，对于这个简单的数据访问库，你将定义一个单一方法，允许调用者更新给定汽车的昵称，如下所示：

```csharp
public void UpdateCarPetName(int id, string newPetName)
{
  // 更新具有指定 CarId 的汽车的 PetName。
  string sql = $"Update Inventory Set PetName = '{newPetName}' Where CarId = '{id}'";
  using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
  {
    command.ExecuteNonQuery();
  }
}
```

# 添加选择逻辑

接下来，你需要添加一个选择方法。正如你在本章前面看到的，数据提供者的数据读取器对象允许使用只读、只进、服务器端游标来选择记录。当你调用 `Read()` 方法时，你可以以合适的方式处理每条记录。虽然这很好，但你需要解决如何将这些记录返回给应用程序的调用层的问题。

一种方法是使用 `Read()` 方法获取的数据填充并返回一个多维数组（或其他返回值，例如泛型 `List<NewCar>` 对象）。以下是使用后一种方法从 `Inventory` 表获取数据的第二种方式：

```csharp
public List<NewCar> GetAllInventoryAsList()
{
  // 这将保存记录。
  List<NewCar> inv = new List<NewCar>();

// 准备命令对象。
  string sql = "Select * From Inventory";
  using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
  {
    SqlDataReader dataReader = command.ExecuteReader();
    while (dataReader.Read())
    {
      inv.Add(new NewCar
      {
        CarId = (int)dataReader["CarId"],
        Color = (string)dataReader["Color"],
        Make = (string)dataReader["Make"],
        PetName = (string)dataReader["PetName"]
      });
    }
    dataReader.Close();
  }
  return inv;
}
```

另一种方法是返回一个 `System.Data.DataTable` 对象，它实际上是 ADO.NET 断开连接层的一部分。你将在下一章中看到关于断开连接层的完整介绍；不过，目前你应该理解 `DataTable` 是一种表示表格数据块（例如，电子表格中的网格）的类类型。

在内部，`DataTable` 类将数据表示为行和列的集合。虽然你可以通过编程方式填充这些集合，但 `DataTable` 类型提供了一个名为 `Load()` 的方法，该方法可以使用数据读取器对象自动填充这些集合！考虑以下方法，它们将 `Inventory` 中的数据作为 `DataTable` 返回：

```csharp
public DataTable GetAllInventoryAsDataTable()
{
  // 这将保存记录。
  DataTable dataTable = new DataTable();

// 准备命令对象。
  string sql = "Select * From Inventory";
  using (SqlCommand cmd = new SqlCommand(sql, _sqlConnection))
  {
    SqlDataReader dataReader = cmd.ExecuteReader();
    // 用读取器中的数据填充 DataTable 并清理。
    dataTable.Load(dataReader);
    dataReader.Close();
  }
  return dataTable;
}
```

## 使用参数化命令对象

目前，`InventoryDAL` 类型的插入、更新和删除逻辑对每个 SQL 查询都使用硬编码的字符串字面量。你可能知道，你可以使用*参数化查询*将 SQL 参数视为对象，而不是简单的文本块。以更面向对象的方式处理 SQL 查询有助于减少拼写错误（因为使用了强类型属性）；此外，参数化查询通常比字面量 SQL 字符串执行得更快，因为它们只解析一次（而不是每次将 SQL 字符串分配给 `CommandText` 属性时都解析）。参数化查询还有助于防止 SQL 注入攻击（一个众所周知的数据访问安全问题）。

为了支持参数化查询，ADO.NET 命令对象维护了一个单独的参数对象集合。默认情况下，此集合为空，但你可以插入任意数量的参数对象，这些对象映射到 SQL 查询中的*占位符参数*。当你希望将 SQL 查询中的参数与命令对象参数集合中的成员关联时，可以在 SQL 文本参数前加上 `@` 符号（至少在使用 Microsoft SQL Server 时如此；并非所有 DBMS 都支持此表示法）。

# 使用 DbParameter 类型指定参数

在构建参数化查询之前，你需要熟悉 `DbParameter` 类型（它是提供者特定参数对象的基类）。此类维护了许多属性，允许你配置参数的名称、大小和数据类型，以及其他特征，包括参数的方向。表 21-7 描述了 `DbParameter` 类型的一些关键属性。

表 21-7. DbParameter 类型的关键成员



| 属性 | 含义 |
| --- | --- |
| `DbType` | 获取或设置参数的原生数据类型，以 CLR 数据类型表示 |
| `Direction` | 获取或设置参数是仅输入、仅输出、双向还是返回值参数 |
| `IsNullable` | 获取或设置参数是否接受空值 |
| `ParameterName` | 获取或设置 `DbParameter` 的名称 |
| `Size` | 获取或设置参数数据的最大字节大小；仅对文本数据有用 |
| `Value` | 获取或设置参数的值 |

现在，让我们通过重写以下版本的 `InsertAuto()` 方法来了解如何填充命令对象的 `DBParameter` 兼容对象集合，以利用参数对象（你可以对剩余的方法进行类似的重写；不过，对于本例来说并非必要）：

```
public void InsertAuto(int id, string color, string make, string petName)
{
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
      Value = make,
      SqlDbType = SqlDbType.Char,
      Size = 10
    };
    command.Parameters.Add(parameter);

parameter = new SqlParameter
    {
      ParameterName = "@Color",
      Value = color,
      SqlDbType = SqlDbType.Char,
      Size = 10
    };
    command.Parameters.Add(parameter);

parameter = new SqlParameter
    {
      ParameterName = "@PetName",
      Value = petName,
      SqlDbType = SqlDbType.Char,
      Size = 10
    };
    command.Parameters.Add(parameter);

command.ExecuteNonQuery();
  }
}
```

再次注意，你的 SQL 查询由四个嵌入的占位符符号组成，每个符号都以 `@` 标记为前缀。你可以使用 `SqlParameter` 类型，通过 `ParameterName` 属性映射每个占位符，并以强类型方式指定各种详细信息（例如，其值、数据类型和大小）。在每个参数对象被填充后，通过调用 `Add()` 将其添加到命令对象的集合中。

![Image](img/image01664.jpeg) **注意** 此示例使用各种属性来建立参数对象。但请注意，参数对象支持许多重载的构造函数，允许你设置各种属性的值（这将产生更紧凑的代码库）。还要注意，Visual Studio 提供了许多图形设计器，可以为你生成大量这种繁琐的、以参数为中心的代码（请参阅第 22 章和第 23 章）。

虽然构建参数化查询通常需要更多代码，但最终结果是一种更便捷的方式，可以以编程方式调整 SQL 语句，并实现更好的整体性能。虽然你可以在涉及 SQL 查询时自由使用此技术，但当你想要触发存储过程时，参数化查询最为有用。

# 执行存储过程

回想一下，*存储过程*是存储在数据库中的一个命名的 SQL 代码块。你可以构建存储过程，使其返回一组行或标量数据类型，或执行任何其他有意义的操作（例如，插入、更新或删除）；你还可以让它们接受任意数量的可选参数。最终结果是一个工作单元，其行为类似于典型的函数，只是它位于数据存储中，而不是二进制业务对象中。目前，你的 `AutoLot` 数据库定义了一个名为 `GetPetName` 的存储过程，其格式如下：

```
GetPetName
@carID int,
@petName char(10) output
AS
SELECT @petName = PetName from Inventory where CarId = @carID
```

现在考虑 `InventoryDAL` 类型的以下最终方法，它调用了你的存储过程：

```
public string LookUpPetName(int carID)
{
  string carPetName;

// 建立存储过程的名称。
  using (SqlCommand command = new SqlCommand("GetPetName", _sqlConnection))
  {
    command.CommandType = CommandType.StoredProcedure;

// 输入参数。
    SqlParameter param = new SqlParameter
    {
      ParameterName = "@carID",
      SqlDbType = SqlDbType.Int,
      Value = carID,
      Direction = ParameterDirection.Input
    };
    command.Parameters.Add(param);

// 输出参数。
    param = new SqlParameter
    {
      ParameterName = "@petName",
      SqlDbType = SqlDbType.Char,
      Size = 10,
      Direction = ParameterDirection.Output
    };
    command.Parameters.Add(param);

// 执行存储过程。
    command.ExecuteNonQuery();

// 返回输出参数。
    carPetName = (string)command.Parameters["@petName"].Value;
  }
  return carPetName;
}
```

调用存储过程的一个重要方面是要记住，命令对象可以表示一条 SQL 语句（默认值）`或`一个存储过程的名称。当你想要通知命令对象它将调用一个存储过程时，你需要传入该过程的名称（作为构造函数参数或通过使用 `CommandText` 属性），并且必须将 `CommandType` 属性设置为 `CommandType.StoredProcedure` 值。（如果你不这样做，你将收到一个运行时异常，因为命令对象默认期望一条 SQL 语句。）

```
SqlCommand command = new SqlCommand("GetPetName", _sqlConnection);
command.CommandType = CommandType.StoredProcedure;
```

接下来，请注意参数对象的 `Direction` 属性允许你指定传递给存储过程的每个参数的传递方向（例如，输入参数、输出参数、输入/输出参数或返回值）。和之前一样，你将每个参数对象添加到命令对象的参数集合中。

```
// 输入参数。
SqlParameter param = new SqlParameter
{
  ParameterName = "@carID",
  SqlDbType = SqlDbType.Int,
  Value = carID,
  Direction = ParameterDirection.Input
};
command.Parameters.Add(param);
```

在通过调用 `ExecuteNonQuery()` 完成存储过程后，你可以通过检查命令对象的参数集合并进行相应的强制转换来获取输出参数的值。

```
// 返回输出参数。
carPetName = (string)command.Parameters["@petName"].Value;
```

至此，你的 `AutoLotDAL.dll` 数据访问库的初始迭代已完成！你可以使用此程序集构建任何类型的前端来显示和编辑你的数据（例如，基于控制台、桌面 GUI 或基于 HTML 的 Web 应用程序）。你尚未研究如何构建图形用户界面，因此接下来你将从一个新的控制台应用程序测试你的数据库。

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 21 章` 子目录中找到 `AutoLotDAL` 项目。

# 创建基于控制台 UI 的前端

创建一个名为 `AutoLotCUIClient` 的新控制台应用程序项目。创建新项目后，请确保添加对 `AutoLotDAL.dll` 程序集以及 `System.Configuration.dll` 的引用。如果你使用的是本书附带的示例代码，你可以从 `第 21 章` 子目录中引用 `AutoLotDAL` 项目。如果你正在为每个示例创建新的解决方案，请导航到你的 `AutoLotDAL` 解决方案，并在 `build` 目录中找到 `AutoLotDAL.dll` 文件。接下来，将以下 `using` 语句添加到你的 C# 代码文件中：

```
using AutoLotDAL.ConnectedLayer;
using AutoLotDAL.Models;
 using System.Configuration;
using System.Data;
using static System.Console;
```



打开项目中的`App.config`文件（如果不存在则新建一个），并添加`<connectionStrings>`元素，用于连接到`AutoLot`数据库实例，示例如下：

```
<configuration>
  <connectionStrings>
    <add name ="AutoLotSqlProvider" connectionString =
    "Data Source=(local)\SQLEXPRESS2014;
    Integrated Security=SSPI;Initial Catalog=AutoLot"/>
  </connectionStrings>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6" />
  </startup>
</configuration>
```

## 实现`Main()`方法

`Main()`方法负责提示用户选择特定操作，并使用`switch`语句执行该请求。该程序允许用户输入以下命令：

*   `I`：向`Inventory`表中插入新记录
*   `U`：更新`Inventory`表中的现有记录
*   `D`：从`Inventory`表中删除现有记录
*   `L`：使用数据读取器显示当前库存
*   `S`：向用户显示这些选项
*   `P`：根据`carID`查找宠物名
*   `Q`：退出程序

每个可能的选项都由`Program`类中的一个唯一静态方法处理。以下代码片段展示了`Main()`的完整实现。请注意，从`do`/`while`循环中调用的每个方法（`ShowInstructions()`方法除外）都接受一个`InventoryDAL`对象作为其唯一参数。

```
static void Main(string[] args)
{
  WriteLine("***** The AutoLot Console UI *****\n");

// Get connection string from App.config.
  string connectionString =
    ConfigurationManager.ConnectionStrings["AutoLotSqlProvider"].ConnectionString;
  bool userDone = false;
  string userCommand = "";

// Create our InventoryDAL object.
  InventoryDAL invDAL = new InventoryDAL();
  invDAL.OpenConnection(connectionString);

// Keep asking for input until user presses the Q key.
  try
  {
    ShowInstructions();
    do
    {
      Write("\nPlease enter your command: ");
      userCommand = ReadLine();
      WriteLine();
      switch (userCommand?.ToUpper()??"")
      {
      case "I":
        InsertNewCar(invDAL);
        break;
      case "U":
        UpdateCarPetName(invDAL);
        break;
      case "D":
        DeleteCar(invDAL);
        break;
      case "L":
        ListInventory(invDAL);
        break;
      case "S":
        ShowInstructions();
        break;
      case "P":
        LookUpPetName(invDAL);
        break;
      case "Q":
        userDone = true;
        break;
      default:
        WriteLine("Bad data! Try again");
        break;
      }
    } while (!userDone);
  }
  catch (Exception ex)
  {
    WriteLine(ex.Message);
  }
  finally
  {
    invDAL.CloseConnection();
  }
}
```

## 实现`ShowInstructions()`方法

`ShowInstructions()`方法的功能正如你所预期，如下所示：

```
private static void ShowInstructions()
{
  WriteLine("I: Inserts a new car.");
  WriteLine("U: Updates an existing car.");
  WriteLine("D: Deletes an existing car.");
  WriteLine("L: Lists current inventory.");
  WriteLine("S: Shows these instructions.");
  WriteLine("P: Looks up pet name.");
  WriteLine("Q: Quits program.");
}
```

## 实现`ListInventory()`方法

你可以根据数据访问库的构建方式，选择两种方式之一来实现`ListInventory()`方法。回想一下，`InventoryDAL`的`GetAllInventoryAsDataTable()`方法返回一个`DataTable`对象。你可以像这样实现此方法：

```
private static void ListInventory(InventoryDAL invDAL)
{
  // Get the list of inventory.
  DataTable dt = invDAL.GetAllInventoryAsDataTable();
  // Pass DataTable to helper function to display.
  DisplayTable(dt);
}
```

`DisplayTable()`辅助方法使用传入的`DataTable`的`Rows`和`Columns`属性来显示表格数据（同样，你将在下一章了解`DataTable`对象的全部细节，所以不必担心细节）。

```
private static void DisplayTable(DataTable dt)
{
  // Print out the column names.
  for (int curCol = 0; curCol < dt.Columns.Count; curCol++)
  {
    Write($"{dt.Columns[curCol].ColumnName}\t");
  }
  WriteLine("\n----------------------------------");

// Print the DataTable.
  for (int curRow = 0; curRow < dt.Rows.Count; curRow++)
  {
    for (int curCol = 0; curCol < dt.Columns.Count; curCol++)
    {
      Write($"{dt.Rows[curRow][curCol]}\t");
    }
    WriteLine();
  }
}
```

如果你更倾向于调用`InventoryDAL`的`GetAllInventoryAsList()`方法，可以实现一个名为`ListInventoryViaList()`的方法，如下所示（你需要为`AutoLotDAL.Models`添加`using`指令）：

```
private static void ListInventoryViaList(InventoryDAL invDAL)
{
  // Get the list of inventory.
  List<NewCar> record = invDAL.GetAllInventoryAsList();

WriteLine("CarId:\tMake:\tColor:\tPetName:");
  foreach (NewCar c in record)
  {
    WriteLine($"{c.CarId}\t{c.Make}\t{c.Color}\t{c.PetName}");
  }
}
```

## 实现`DeleteCar()`方法

删除现有汽车只需询问用户汽车的 ID，并将其传递给`InventoryDAL`类型的`DeleteCar()`方法，如下所示：

```
private static void DeleteCar(InventoryDAL invDAL)
{
  // Get ID of car to delete.
  Write("Enter ID of Car to delete: ");
  int id = int.Parse(ReadLine()??"0");

// Just in case you have a referential integrity violation!
  try
  {
    invDAL.DeleteCar(id);
  }
  catch(Exception ex)
  {
    WriteLine(ex.Message);
  }
}
```

## 实现`InsertNewCar()`方法

向`Inventory`表中插入新记录很简单：询问用户新数据（使用`ReadLine()`调用），然后将这些数据传递给`InventoryDAL`的`InsertAuto()`方法，如下所示：

```
private static void InsertNewCar(InventoryDAL invDAL)
{
  Write("Enter Car ID: ");
  var newCarId = int.Parse(ReadLine()??"0");
  Write("Enter Car Color: ");
  var newCarColor = ReadLine();
  Write("Enter Car Make: ");
  var newCarMake = ReadLine();
  Write("Enter Pet Name: ");
  var newCarPetName = ReadLine();

// Now pass to data access library.
  invDAL.InsertAuto(newCarId, newCarColor, newCarMake, newCarPetName);
}
```

回想一下，你重载了`InsertAuto()`，使其接受一个`NewCar`对象，而不是一组独立的参数。因此，你也可以像这样实现`InsertNewCar()`：

```
private static void InsertNewCar(InventoryDAL invDAL)
{
  // First get the user data.
..//omitted for brevity
  // Now pass to data access library.
  var c = new NewCar
  {
    CarId = newCarId,
    Color = newCarColor,
    Make = newCarMake,
    PetName = newCarPetName
  };
  invDAL.InsertAuto(c);
}
```

## 实现`UpdateCarPetName()`方法

以下`UpdateCarPetName()`的实现看起来类似：

```
private static void UpdateCarPetName(InventoryDAL invDAL)
{
  // First get the user data.
  Write("Enter Car ID: ");
  var carID = int.Parse(ReadLine()??"0");
  Write("Enter New Pet Name: ");
  var newCarPetName = ReadLine();

// Now pass to data access library.
  invDAL.UpdateCarPetName(carID, newCarPetName);
}
```

## 实现`LookUpPetName()`方法

获取给定汽车的宠物名与之前的方法类似；这是因为数据访问库封装了所有底层的 ADO.NET 调用。

```
private static void LookUpPetName(InventoryDAL invDAL)
{
  // Get ID of car to look up.
  Write("Enter ID of Car to look up: ");
  int id = int.Parse(ReadLine()??"0");
  WriteLine($"Petname of {id} is {invDAL.LookUpPetName(id).TrimEnd()}.");
}
```



至此，您的基于控制台的前端就完成了！是时候运行程序并测试每个方法了。以下是测试`L`、`P`和`Q`命令的部分输出：

```
***** The AutoLot Console UI *****

I: Inserts a new car.
U: Updates an existing car.
D: Deletes an existing car.
L: Lists current inventory.
S: Shows these instructions.
P: Looks up pet name.
Q: Quits program.

Please enter your command: L

CarId:  Make:   Color:   PetName:
1       VW      Black    Zippy
2       Ford    Rust     Rusty
3       Saab    Black    Mel
4       Yugo    Yellow   Cluncker
5       BMW     Black    Bimmer
6       BMW     Green    Hank
7       BMW     Pink     Pinkey

Please enter your command: P

Enter ID of Car to look up: 6
Petname of 6 is Hank.

Please enter your command: Q

Press any key to continue . . .
```

![Image](img/image01664.jpeg) **源代码** 您可以在第 21 章子目录中找到`AutoLotCUIClient`应用程序。

# 理解数据库事务

让我们通过了解数据库事务的概念来结束对 ADO.NET 连接层的探讨。简单来说，**事务**是一组数据库操作，它们必须作为一个整体要么全部成功，要么全部失败。正如您所想象的，事务对于确保表数据的安全、有效和一致至关重要。

当数据库操作涉及与多个表或多个存储过程（或数据库原子的组合）交互时，事务非常重要。经典的事务示例涉及在两个银行账户之间转移资金的过程。例如，如果您要将 500 美元从储蓄账户转入支票账户，则应以事务方式执行以下步骤：

1.  银行应从您的储蓄账户中扣除 500 美元。
2.  银行应将 500 美元存入您的支票账户。

如果资金从储蓄账户中扣除，但由于银行的某些错误而未转入支票账户，那将是一件非常糟糕的事情，因为您将损失 500 美元！但是，如果这些步骤被封装在一个数据库事务中，DBMS 会确保所有相关步骤作为一个整体执行。如果事务的任何部分失败，整个操作将**回滚**到原始状态。另一方面，如果所有步骤都成功，则事务被**提交**。

![Image](img/image01664.jpeg) **注意** 您可能从事务文献中熟悉了 ACID 这个缩写。它代表了一个严谨事务的四个关键属性：**原子性**（全有或全无）、**一致性**（数据在整个事务期间保持稳定）、**隔离性**（事务之间互不干扰）和**持久性**（事务被保存并记录日志）。

事实证明，.NET 平台以多种方式支持事务。本章将介绍 ADO.NET 数据提供程序的事务对象（对于`System.Data.SqlClient`，即`SqlTransaction`）。.NET 基类库还在众多 API 中提供了事务支持，包括：

*   `System.EnterpriseServices`：此命名空间（位于`System.EnterpriseServices.dll`程序集中）提供的类型允许您与 COM+运行时层集成，包括其对分布式事务的支持。
*   `System.Transactions`：此命名空间（位于`System.Transactions.dll`程序集中）包含的类允许您为各种服务（例如，MSMQ、ADO.NET 和 COM+）编写自己的事务应用程序和资源管理器。
*   **Windows Communication Foundation**：WCF API 提供了使用各种分布式绑定类来协调事务的服务。
*   **Windows Workflow Foundation**：WF API 为工作流活动提供了事务支持。

除了.NET 基类库内置的事务支持外，还可以使用数据库管理系统的 SQL 语言。例如，您可以编写一个使用`BEGIN TRANSACTION`、`ROLLBACK`和`COMMIT`语句的存储过程。

# ADO.NET 事务对象的关键成员

虽然基类库中到处都有支持事务的类型，但您将重点放在 ADO.NET 数据提供程序中的事务对象上，所有这些对象都派生自`DBTransaction`并实现了`IDbTransaction`接口。回顾本章开头，`IDbTransaction`定义了以下几个成员：

```
public interface IDbTransaction : IDisposable
{
  IDbConnection Connection { get; }
  IsolationLevel IsolationLevel { get; }

void Commit();
  void Rollback();
}
```

注意`Connection`属性，它返回一个引用，指向发起当前事务的连接对象（您将看到，您是从给定的连接对象获取事务对象的）。当您的每个数据库操作都成功时，调用`Commit()`方法。这将导致所有待处理的更改被持久化到数据存储中。相反，在发生运行时异常时，您可以调用`Rollback()`方法，该方法通知 DBMS 忽略任何待处理的更改，保持原始数据不变。

![Image](img/image01664.jpeg) **注意** 事务对象的`IsolationLevel`属性允许您指定事务应如何积极地防范其他并行事务的活动。默认情况下，事务在提交之前是完全隔离的。有关`IsolationLevel`枚举值的详细信息，请查阅.NET Framework 4.6 SDK 文档。

除了`IDbTransaction`接口定义的成员之外，`SqlTransaction`类型还定义了一个名为`Save()`的额外成员，它允许您定义**保存点**。此概念允许您将失败的事务回滚到指定的命名点，而不是回滚整个事务。本质上，当您使用`SqlTransaction`对象调用`Save()`时，可以指定一个友好的字符串名称。当您调用`Rollback()`时，可以将此相同的名称作为参数传入，以执行有效的**部分回滚**。不带参数调用`Rollback()`将导致所有待处理的更改被回滚。

# 向 AutoLot 数据库添加 CreditRisks 表

现在让我们看看如何使用 ADO.NET 事务。首先，使用 Visual Studio 的服务器资源管理器向`AutoLot`数据库添加一个名为`CreditRisks`的新表，该表具有与您在本章前面创建的`Customers`表相同的列：`CustId`（主键）、`FirstName`和`LastName`。顾名思义，`CreditRisks`是您存放那些未通过信用检查的不良客户的地方（参见图 21-15）。

![9781484213339_Fig21-15.jpg](img/image01806.jpeg)

图 21-15. 相互关联的 Orders、Inventory 和 Customers 表

与前面储蓄转支票的货币转账示例类似，这个将风险客户从`Customers`表移动到`CreditRisks`表的示例，应该在事务范围的监控下进行（毕竟，您需要记住那些信用不佳者的名字）。具体来说，您需要确保：要么成功地从`Customers`表中删除当前的信用风险客户并将其添加到`CreditRisks`表中，要么这两个数据库操作都不发生。

![Image](img/image01664.jpeg) **注意** 在生产环境中，您不需要构建一个全新的数据库表来捕获高风险客户；相反，您可以在现有的`Customers`表中添加一个名为`IsCreditRisk`的布尔列。但是，这个新表让您可以尝试一个简单的事务。

# 向 InventoryDAL 添加事务方法



# 以编程方式使用 ADO.NET 事务

现在，让我们看看如何以编程方式使用 ADO.NET 事务。首先，打开之前创建的 `AutoLotDAL` 代码库项目，并在 `InventoryDAL` 类中添加一个名为 `ProcessCreditRisk()` 的新公共方法，用于处理被认定为信用风险的用户。（请注意，此示例为避免实现复杂化而未使用参数化查询；但在生产级方法中，您应该使用此类查询。）

```
// InventoryDAL 类的新成员。
public void ProcessCreditRisk(bool throwEx, int custID)
{
  // 首先，根据客户 ID 查找当前姓名。
  string fName;
  string lName;
  var cmdSelect =
    new SqlCommand($"Select * from Customers where CustId = {custID}",
    _sqlConnection);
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
      return;
    }
  }

  // 创建表示操作每一步的命令对象。
  var cmdRemove =
    new SqlCommand($"Delete from Customers where CustId = {custID}",
    _sqlConnection);

  var cmdInsert =
    new SqlCommand("Insert Into CreditRisks" +
    $"(FirstName, LastName) Values('{fName}', '{lName}')",
    _sqlConnection);

  // 我们将从连接对象获取此对象。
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
    WriteLine(ex.Message);
    // 任何错误都将回滚事务。
    // 使用新的条件访问运算符检查是否为 null。
    tx?.Rollback();
  }
}
```

在这里，您使用一个传入的 `bool` 参数来表示在尝试处理违规客户时是否会抛出一个任意异常。这允许您模拟一个会导致数据库事务失败的不可预见情况。显然，此处仅为说明目的而这样做；真正的数据库事务方法不会允许调用者随意强制逻辑失败！

请注意，您使用了两个 `SqlCommand` 对象来表示将要启动的事务中的每一步。在根据传入的 `custID` 参数获取客户的姓氏和名字后，您可以使用 `BeginTransaction()` 从连接对象获取一个有效的 `SqlTransaction` 对象。接下来，也是最重要的一点，您必须通过将 `Transaction` 属性分配给您刚刚获取的事务对象来*登记每个命令对象*。如果未能这样做，`Insert`/`Delete` 逻辑将不会处于事务上下文中。

在每个命令上调用 `ExecuteNonQuery()` 之后，如果（且仅当）`bool` 参数的值为 `true`，您将抛出一个异常。在这种情况下，所有挂起的数据库操作都将被回滚。如果您没有抛出异常，则在调用 `Commit()` 后，两个步骤都将提交到数据库表。现在编译您修改后的 `AutoLotDAL` 项目，以确保没有拼写错误。

## 测试您的数据库事务

您可以使用一个新选项更新之前的 `AutoLotCUIClient` 应用程序来调用 `ProcessCreditRisk()` 方法；但相反，您将创建一个名为 `AdoNetTransaction` 的新控制台应用程序项目来完成此操作。设置对 `AutoLotDAL.dll` 程序集的引用，并导入 `AutoLotDAL.ConnectedLayer`、`AutoLotDAL.Models` 和 `static System.Console` 命名空间。

接下来，通过右键单击服务器资源管理器中的表图标并选择“显示表数据”，打开您的 `Customers` 表以进行数据输入。现在添加以下新客户，该客户将成为低信用评分的受害者（记下新记录分配的 Id）：

*   名字：Homer
*   姓氏：Simpson

最后，按如下方式更新您的 `Main()` 方法：

```
static void Main(string[] args)
{
  WriteLine("***** 简单事务示例 *****\n");

  // 一种允许事务成功或失败的简单方法。
  bool throwEx = true;

  Write("是否要抛出异常（Y 或 N）：");
  var userAnswer = ReadLine();
  if (userAnswer?.ToLower() == "n")
  {
    throwEx = false;
  }

  var dal = new InventoryDAL();
  dal.OpenConnection(@"Data Source=(local)\SQLEXPRESS2014;Integrated Security=SSPI;" +
    "Initial Catalog=AutoLot");

  // 处理客户 5 – 在下一行输入 Homer Simpson 的 ID。
  dal.ProcessCreditRisk(throwEx, 5);
  WriteLine("检查 CreditRisk 表以查看结果");
  ReadLine();
}
```

如果您运行程序并选择抛出异常，您会发现 Homer *没有*从 `Customers` 表中删除，因为整个事务已被回滚。但是，如果您没有抛出异常，您会发现客户 ID 5 不再存在于 `Customers` 表中，而是已被放入 `CreditRisks` 表中。

![Image](img/image01664.jpeg) **源代码** 您可以在 `第 21 章` 子目录中找到 `AdoNetTransaction` 项目。

## 总结

ADO.NET 是 .NET 平台的原生数据访问技术，您可以通过三种不同的方式使用它：连接模式、断开模式或通过 Entity Framework。在本章中，您研究了连接层，并了解了数据提供程序的作用，这些提供程序本质上是几个抽象基类（位于 `System.Data.Common` 命名空间中）和接口类型（位于 `System.Data` 命名空间中）的具体实现。您还了解到，可以使用 ADO.NET 数据提供程序工厂模型构建与提供程序无关的代码库。

您还了解到，可以使用连接层的连接对象、事务对象、命令对象和数据读取器对象来选择、更新、插入和删除记录。另外，请记住，命令对象支持一个内部参数集合，您可以使用它为 SQL 查询增加一些类型安全性；这些在触发存储过程时也非常有用。

# 第 22 章：ADO.NET 第二部分：断开层

![image](img/image01666.jpeg)

上一章让您有机会研究了连接层以及 ADO.NET 的基础组件，这些组件允许您使用数据提供程序的连接、命令和数据读取器对象向数据库提交 SQL 语句。在本章中，您将学习 ADO.NET 的*断开层*。使用 ADO.NET 的这一方面，您可以通过利用 `System.Data` 命名空间中的众多成员（最值得注意的是 `DataSet`、`DataTable`、`DataRow`、`DataColumn`、`DataView` 和 `DataRelation`），在调用层内的内存中对数据库数据进行建模。通过这样做，您可以提供调用层持续连接到外部数据源的假象；而实际情况是，调用者正在操作关系数据的本地副本。



# 理解 ADO.NET 的断开连接层

![Image](img/image01664.jpeg) **注意** 如前一章引言所述，Entity Framework (EF) 正日益流行并被广泛采用。我将在下一章介绍 EF，但了解 ADO.NET 的核心工作原理仍然很重要，因为 EF（以及其他 .NET 对象关系映射器 [ORM]）都是构建在 ADO.NET 之上的。虽然可以在不实际连接到关系数据库的情况下使用 ADO.NET 的*断开连接*方面，但你通常会使用数据提供程序的数据适配器对象来获取填充好的 `DataSet` 对象。正如你将看到的，数据适配器对象充当客户端层和关系数据库之间的桥梁。使用这些对象，你可以获取 `DataSet` 对象，操作其内容，并将修改后的行发送回数据库进行处理。最终结果是一个高度可扩展的、以数据为中心的 .NET 应用程序。

本章还将以 Windows Forms GUI 桌面应用程序为例，演示一些数据绑定技术，并探讨*强类型* `DataSet` 的作用。你还将使用 ADO.NET 的断开连接层，为在第 21 章中创建的 `AutoLotDAL.dll` 数据库添加一个新的命名空间。最后但同样重要的是，你将了解 LINQ to DataSet 的作用，它允许你将 LINQ 查询应用于内存中的数据缓存。

![Image](img/image01664.jpeg) **注意** 你将在本书后面学习 Windows Presentation Foundation 和 ASP.NET 应用程序的各种数据绑定技术。

## 理解 ADO.NET 的断开连接层

正如你在前一章中所见，使用连接层允许你通过主要的连接、命令和数据读取器对象与数据库进行交互。你可以使用这些类来随心所欲地选择、插入、更新和删除记录（以及调用存储过程或执行其他数据操作 [例如，用于创建表的 DDL 和用于授予权限的 DCL]）。然而，你只看到了 ADO.NET 故事的一部分。回想一下，你可以以断开连接的方式使用 ADO.NET 对象模型。

使用断开连接层，可以使用内存中的对象模型来建模关系数据。`System.Data` 中的类型远不止简单地建模一个由行和列组成的表格块，它们还允许你表示表关系、列约束、主键、视图和其他数据库原语。对数据进行建模后，你可以应用过滤器、提交内存查询，并以 XML 和二进制格式持久化（或加载）数据。所有这些都可以在不实际连接到 DBMS 的情况下完成（这就是为什么它被称为*断开连接层*），方法是从本地 XML 文件加载数据或在代码中手动构建 `DataSet`。

![Image](img/image01664.jpeg) **注意** 在第 23 章中，你将研究 ADO.NET Entity Framework，它建立在此处讨论的断开连接层概念之上。

你可以在不连接数据库的情况下使用断开连接类型，但通常仍然会使用连接和命令对象。此外，你将利用一个特定的对象——*数据适配器*（它扩展了抽象的 `DbDataAdapter` 类）——来获取和更新数据。与连接层不同，使用数据适配器获取的数据不是通过数据读取器对象处理的。相反，数据适配器对象使用 `DataSet` 对象（或者更具体地说，`DataSet` 中的 `DataTable` 对象）在调用者和数据源之间移动数据。`DataSet` 类型是任意数量 `DataTable` 对象的容器，每个 `DataTable` 都包含一个 `DataRow` 和 `DataColumn` 对象的集合。

数据提供程序的数据适配器对象会自动处理数据库连接。为了提高可扩展性，数据适配器会尽可能短地保持连接打开。在调用者接收到 `DataSet` 对象后，调用层与数据库完全断开连接，并保留远程数据的本地副本。调用者可以自由地从给定的 `DataTable` 中插入、删除或更新行，但物理数据库只有在调用者明确将 `DataSet` 中的 `DataTable` 传递给数据适配器进行更新时才会被更新。简而言之，`DataSet` 允许客户端假装它们始终处于连接状态；然而，它们实际上是在内存数据库上操作（参见图 22-1）。

![9781484213339_Fig22-01.jpg](img/image01807.jpeg)

图 22-1. 数据适配器对象在客户端层和数据库之间移动 DataSet

鉴于断开连接层的核心是 `DataSet` 类，本章的首要任务是学习如何手动操作 `DataSet`。一旦你掌握了这一点，操作从数据适配器对象检索到的 `DataSet` 的内容将毫无问题。

# 理解 DataSet 的作用

如前所述，`DataSet` 是关系数据的内存表示。更具体地说，`DataSet` 是一个类类型，它在内部维护三个强类型集合（参见图 22-2）。

![9781484213339_Fig22-02.jpg](img/image01808.jpeg)

图 22-2. DataSet 的结构

`DataSet` 的 `Tables` 属性允许你访问包含各个 `DataTable` 的 `DataTableCollection`。`DataSet` 使用的另一个重要集合是 `DataRelationCollection`。鉴于 `DataSet` 是数据库模式的断开连接版本，你可以使用它以编程方式表示其表之间的父子关系。例如，你可以使用 `DataRelation` 类型在两个表之间创建关系，以模拟外键约束。你可以使用 `Relations` 属性将此对象添加到 `DataRelationCollection`。此时，你可以在搜索数据时在相关表之间导航。你将在本章后面看到如何执行此操作。

`ExtendedProperties` 属性提供对 `PropertyCollection` 对象的访问，该对象允许你将任何额外信息作为名称-值对关联到 `DataSet`。这些信息可以是任何内容，即使它与数据库数据本身无关。例如，你可以将公司名称关联到 `DataSet`，然后它可以作为内存中的元数据。扩展属性的其他示例可能包括时间戳、访问 `DataSet` 内容时必须提供的加密密码、表示数据刷新率的数字等。

![Image](img/image01664.jpeg) **注意** `DataTable` 和 `DataColumn` 类也支持 `ExtendedProperties` 属性。

# DataSet 的关键属性

在探讨太多其他编程细节之前，让我们先看看 `DataSet` 的一些核心成员。表 22-1 描述了除 `Tables`、`Relations` 和 `ExtendedProperties` 属性之外的一些其他值得关注的属性。

表 22-1. DataSet 的属性



| 属性 | 含义 |
| --- | --- |
| `CaseSensitive` | 指示 `DataTable` 对象中的字符串比较是否区分大小写。默认值为 `false`（字符串比较默认不区分大小写）。 |
| `DataSetName` | 表示此 `DataSet` 的友好名称。通常，您将此值设置为构造函数参数。 |
| `EnforceConstraints` | 获取或设置一个值，该值指示在尝试任何更新操作时是否遵循约束规则（默认值为 `true`）。 |
| `HasErrors` | 获取一个值，该值指示 `DataSet` 中任何 `DataTable` 的任何行中是否存在错误。 |
| `RemotingFormat` | 允许您定义 `DataSet` 应如何序列化其内容（二进制或 XML，后者为默认值）。 |

# DataSet 的关键方法

`DataSet` 的方法与上述某些属性提供的功能协同工作。除了与 XML 流交互之外，`DataSet` 还提供了一些方法，允许您复制 `DataSet` 的内容、在内部表之间导航，以及建立一批更新的开始和结束点。表 22-2 描述了一些核心方法。

表 22-2. DataSet 的精选方法

| 方法 | 含义 |
| --- | --- |
| `AcceptChanges()` | 提交自加载此 `DataSet` 或上次调用 `AcceptChanges()` 以来对其所做的所有更改。 |
| `Clear()` | 通过移除每个 `DataTable` 中的所有行来完全清除 `DataSet` 数据。 |
| `Clone()` | 克隆 `DataSet` 的结构（但不包括数据），包括所有 `DataTable`，以及所有关系和任何约束。 |
| `Copy()` | 复制此 `DataSet` 的结构和数据。 |
| `GetChanges()` | 返回一个 `DataSet` 的副本，其中包含自上次加载或调用 `AcceptChanges()` 以来对其所做的所有更改。此方法已重载，以便您可以仅获取新行、仅修改的行或仅删除的行。 |
| `HasChanges()` | 获取一个值，该值指示 `DataSet` 是否有更改，包括新行、已删除行或已修改行。 |
| `Merge()` | 将此 `DataSet` 与指定的 `DataSet` 合并。 |
| `ReadXml()` | 允许您定义 `DataSet` 对象的结构，并根据从流中读取的 XML 架构和数据为其填充数据。 |
| `RejectChanges()` | 回滚自创建此 `DataSet` 或上次调用 `AcceptChanges()` 以来对其所做的所有更改。 |
| `WriteXml()` | 允许您将 `DataSet` 的内容写出到有效的流中。 |

# 构建 DataSet

现在您对 `DataSet` 的作用有了更好的理解（并且对其用途有了一些概念），创建一个名为 `SimpleDataSet` 的新控制台应用程序项目，并导入 `System.Data` 命名空间。在 `Main()` 方法中，定义一个包含三个扩展属性的新 `DataSet` 对象，这些属性分别表示时间戳、唯一标识符（表示为 `System.Guid` 类型）和您的公司名称，如下所示（您还需要添加 `using static System.Console;`）：

```
using static System.Console;
static void Main(string[] args)
{
  WriteLine("***** 使用 DataSet 的乐趣 *****\n");

// 创建 DataSet 对象并添加一些属性。
  var carsInventoryDS = new DataSet("Car Inventory");

carsInventoryDS.ExtendedProperties["TimeStamp"] = DateTime.Now;
  carsInventoryDS.ExtendedProperties["DataSetID"] = Guid.NewGuid();
  carsInventoryDS.ExtendedProperties["Company"] =
    "Mikko 的热水浴缸超级商店";

FillDataSet(carsInventoryDS);
  PrintDataSet(carsInventoryDS);

ReadLine();
}
```

![Image](img/image01664.jpeg) **注意** GUID（又称全局唯一标识符）是一个静态唯一的 128 位数字。

在插入任意数量的 `DataTable` 之前，`DataSet` 对象并不是特别有趣。因此，下一个任务是检查 `DataTable` 的内部组成，从 `DataColumn` 类型开始。

## 使用 DataColumns

`DataColumn` 类型表示 `DataTable` 中的单个列。总的来说，绑定到给定 `DataTable` 的所有 `DataColumn` 类型的集合构成了表*架构*信息的基础。例如，如果您要为 `AutoLot` 数据库的 `Inventory` 表建模（参见第 21 章），您将创建四个 `DataColumn`，每个列一个（`CarID`、`Make`、`Color` 和 `PetName`）。创建 `DataColumn` 对象后，通常将它们添加到 `DataTable` 类型的列集合中（使用 `Columns` 属性）。

根据您的背景，您可能知道可以为数据库表中的给定列分配一组约束（例如，配置为主键、分配默认值或配置为包含只读信息）。此外，表中的每一列都必须映射到底层数据类型。例如，`Inventory` 表的架构要求 `CarID` 列映射到整数，而 `Make`、`Color` 和 `PetName` 映射到字符数组。`DataColumn` 类有许多属性，允许您精确配置这些内容。表 22-3 提供了一些核心属性的概要。

表 22-3. DataColumn 的属性

| 属性 | 含义 |
| --- | --- |
| `AllowDBNull` | 使用此属性指示行是否可以在该列中指定 `null` 值。默认值为 `true`。 |
| `AutoIncrement AutoIncrementSeed AutoIncrementStep` | 使用这些属性配置给定列的自动增量行为。当您希望确保给定 `DataColumn` 中的值唯一时（例如主键），这很有帮助。默认情况下，`DataColumn` 不支持自动增量行为。 |
| `Caption` | 此属性获取或设置要为此列显示的标题。这允许您为文字数据库列名定义一个用户友好的版本。 |
| `ColumnMapping` | 此属性确定当使用 `DataSet.WriteXml()` 方法将 `DataSet` 保存为 XML 文档时，`DataColumn` 的表示方式。您可以指定数据列应写为 XML 元素、XML 属性、纯文本内容，或完全忽略。 |
| `ColumnName` | 此属性获取或设置 `Columns` 集合中列的名称（即它在 `DataTable` 内部的表示方式）。如果您未显式设置 `ColumnName`，则默认值为 `Column` 加上 *(n+1)* 数字后缀（例如 `Column1`、`Column2` 和 `Column3`）。 |
| `DataType` | 此属性定义列中存储的数据类型（例如 `Boolean`、`string` 或 `float`）。 |
| `DefaultValue` | 此属性获取或设置插入新行时分配给此列的默认值。 |
| `Expression` | 此属性获取或设置用于筛选行、计算列值或创建聚合列的表达式。 |
| `Ordinal` | 此属性获取列在 `DataTable` 维护的 `Columns` 集合中的数值位置。 |
| `ReadOnly` | 此属性确定在将行添加到表后，此列是否为只读。默认值为 `false`。 |
| `Table` | 此属性获取包含此 `DataColumn` 的 `DataTable`。 |
| `Unique` | 此属性获取或设置一个值，该值指示列中每一行的值是否必须唯一，或者是否允许重复值。如果您为列分配了主键约束，则必须将 `Unique` 属性设置为 `true`。 |

# 构建 DataColumn



# SimpleDataSet 项目与 `DataColumn` 的使用

为了继续 `SimpleDataSet` 项目（并说明 `DataColumn` 的用法），假设您想要对 `Inventory` 表的列进行建模。由于 `CarID` 列将是表的主键，您需要将此 `DataColumn` 对象配置为只读、唯一且非空（使用 `ReadOnly`、`Unique` 和 `AllowDBNull` 属性）。接下来，使用一个名为 `FillDataSet()` 的新方法更新 `Program` 类，该方法用于构建四个 `DataColumn` 对象。请注意，此方法仅接受一个 `DataSet` 对象作为其参数。

```
static void FillDataSet(DataSet ds)
{
  // Create data columns that map to the
  // "real" columns in the Inventory table
  // of the AutoLot database.
  var carIDColumn = new DataColumn("CarID", typeof (int))
  {
    Caption = "Car ID",
    ReadOnly = true,
    AllowDBNull = false,
    Unique = true,
  };

  var carMakeColumn = new DataColumn("Make", typeof (string));
  var carColorColumn = new DataColumn("Color", typeof (string));
  var carPetNameColumn = new DataColumn("PetName", typeof (string))
    { Caption = "Pet Name"};
}
```

请注意，当您配置 `carIDColumn` 对象时，您为 `Caption` 属性赋值。此属性很有用，因为它允许您定义一个用于显示目的的字符串值，该值可以与实际的数据库表列名不同（实际数据库表中的列名通常更适合编程目的 [例如，`au_fname`]，而不是显示目的 [例如，`Author First Name`]）。在这里，您出于同样的原因为 `PetName` 列设置了标题，因为 `Pet Name` 对最终用户来说比 `PetName` 看起来更美观。

# 启用自动递增字段

`DataColumn` 的一个可配置方面是其自动递增（*autoincrement*）能力。您可以使用自动递增列来确保当向给定表添加新行时，该列的值会根据当前的递增步长自动分配。当您希望确保某列没有重复值时（例如，主键），这会很有帮助。

您可以使用 `AutoIncrement`、`AutoIncrementSeed` 和 `AutoIncrementStep` 属性来控制此行为。您使用种子值来标记列的起始值；您使用步长值来标识递增时添加到种子的数值。请考虑对 `carIDColumn DataColumn` 的构造进行以下更新：

```
static void FillDataSet(DataSet ds)
{
  var carIDColumn = new DataColumn("CarID", typeof (int))
  {
    Caption = "Car ID",
    ReadOnly = true,
    AllowDBNull = false,
    Unique = true,
    AutoIncrement = true,
    AutoIncrementSeed = 1,
    AutoIncrementStep = 1
  };
}
```

在这里，您配置了 `carIDColumn` 对象，以确保随着行添加到相应的表中，此列的值会递增 `1`。您将种子设置为 `1`，因此此列将编号为 `1`、`2`、`3`、`4`，依此类推。

## 将 `DataColumn` 对象添加到 `DataTable`

`DataColumn` 类型通常不作为独立实体存在；但是，您通常将其插入到相关的 `DataTable` 中。例如，创建一个新的 `DataTable` 对象（稍后将详细说明），并使用 `Columns` 属性将每个 `DataColumn` 对象插入到列集合中，如下所示：

```
static void FillDataSet(DataSet ds):
{
...
  // Now add DataColumns to a DataTable.
  var inventoryTable = new DataTable("Inventory");
  inventoryTable.Columns.AddRange(new[]
    {carIDColumn, carMakeColumn, carColorColumn, carPetNameColumn});
}
```

此时，`DataTable` 对象包含四个 `DataColumn` 对象，它们代表了内存中 `Inventory` 表的架构。但是，该表当前没有数据，并且该表当前位于 `DataSet` 维护的表集合之外。您将处理这两个不足之处，首先使用 `DataRow` 对象向表中填充数据。

## 使用 `DataRow`

如您所见，`DataColumn` 对象的集合表示 `DataTable` 的架构。相比之下，`DataRow` 对象的集合表示表中的实际数据。因此，如果 `AutoLot` 数据库的 `Inventory` 表中有 20 行，您可以使用 20 个 `DataRow` 对象来表示这些记录。

表 22-4 记录了 `DataRow` 类型的一些（但不是全部）成员。

表 22-4. `DataRow` 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `HasErrors` `GetColumnsInError()` `GetColumnError()` `ClearErrors()` `RowError` | `HasErrors` 属性返回一个布尔值，指示 `DataRow` 中是否存在错误。如果是，您可以使用 `GetColumnsInError()` 方法获取有问题的列，并使用 `GetColumnError()` 获取错误描述。类似地，您可以使用 `ClearErrors()` 方法清除该行的每个错误列表。`RowError` 属性允许您为给定行配置错误的文本描述。 |
| `ItemArray` | 此属性使用对象数组获取或设置此行的所有列值。 |
| `RowState` | 您可以使用此属性，通过 `RowState` 枚举的值来精确定位包含 `DataRow` 的 `DataTable` 中 `DataRow` 的当前*状态*（例如，行可以被标记为新建、已修改、未更改或已删除）。 |
| `Table` | 您可以使用此属性获取对包含此 `DataRow` 的 `DataTable` 的引用。 |
| `AcceptChanges()` `RejectChanges()` | 这些方法提交或拒绝自上次调用 `AcceptChanges()` 以来对此行所做的所有更改。 |
| `BeginEdit()` `EndEdit()` `CancelEdit()` | 这些方法开始、结束或取消对 `DataRow` 对象的编辑操作。 |
| `Delete()` | 此方法标记您希望在调用 `AcceptChanges()` 方法时删除的行。 |
| `IsNull()` | 此方法获取一个值，该值指示指定列是否包含空值。 |

使用 `DataRow` 与使用 `DataColumn` 略有不同；您不能直接创建此类型的实例，因为没有公共构造函数。

```
// Error! No public constructor!
DataRow r = new DataRow();
```

相反，您从给定的 `DataTable` 获取一个新的 `DataRow` 对象。例如，假设您想在 `Inventory` 表中插入两行。`DataTable.NewRow()` 方法允许您获取表中的下一个槽位，此时您可以使用类型索引器用新数据填充每一列。这样做时，您可以指定分配给 `DataColumn` 的字符串名称或其（从零开始的）序号位置。

```
static void FillDataSet(DataSet ds)
{
...
  // Now add some rows to the Inventory Table.
  DataRow carRow = inventoryTable.NewRow();
  carRow["Make"] = "BMW";
  carRow["Color"] = "Black";
  carRow["PetName"] = "Hamlet";
  inventoryTable.Rows.Add(carRow);

  carRow = inventoryTable.NewRow();
  // Column 0 is the autoincremented ID field,
  // so start at 1.
  carRow[1] = "Saab";
  carRow[2] = "Red";
  carRow[3] = "Sea Breeze";
  inventoryTable.Rows.Add(carRow);
}
```

![Image](img/image01664.jpeg) **注意** 如果您向 `DataRow` 的索引器方法传递无效的列名或序号位置，您将收到运行时异常。

此时，您有一个包含两行的 `DataTable`。当然，您可以重复此一般过程来创建多个 `DataTable`，以定义架构和数据内容。在将 `inventoryTable` 对象插入到 `DataSet` 对象之前，您应该检查非常重要的 `RowState` 属性。

## 理解 `RowState` 属性

当您需要以编程方式识别表中所有已从其原始值更改、已新插入等的行集时，`RowState` 属性非常有用。您可以将此属性分配为 `DataRowState` 枚举中的任何值，如表 22-5 所示。



表 22-5. `DataRowState` 枚举的值

| 值 | 含义 |
| --- | --- |
| `Added` | 该行已添加到 `DataRowCollection` 中，且尚未调用 `AcceptChanges()`。 |
| `Deleted` | 该行已通过 `DataRow` 的 `Delete()` 方法标记为删除，且尚未调用 `AcceptChanges()`。 |
| `Detached` | 该行已创建，但不属于任何 `DataRowCollection`。`DataRow` 在创建后、添加到集合前处于此状态。如果已从集合中移除，也处于此状态。 |
| `Modified` | 该行已被修改，且尚未调用 `AcceptChanges()`。 |
| `Unchanged` | 自上次调用 `AcceptChanges()` 以来，该行未发生更改。 |

当以编程方式操作给定 `DataTable` 的行时，`RowState` 属性会自动设置。例如，在 `Program` 类中添加一个新方法，该方法操作一个本地 `DataRow` 对象，并沿途打印其行状态，如下所示：

```
private static void ManipulateDataRowState()
{
  // 创建一个临时 DataTable 用于测试。
  var temp = new DataTable("Temp");
  temp.Columns.Add(new DataColumn("TempColumn", typeof(int)));

  // RowState = Detached。
  var row = temp.NewRow();
  WriteLine($"调用 NewRow() 后：{row.RowState}");

  // RowState = Added。
  temp.Rows.Add(row);
  WriteLine($"调用 Rows.Add() 后：{row.RowState}");

  // RowState = Added。
  row["TempColumn"] = 10;
  WriteLine($"第一次赋值后：{row.RowState}");

  // RowState = Unchanged。
  temp.AcceptChanges();
  WriteLine($"调用 AcceptChanges 后：{row.RowState}");

  // RowState = Modified。
  row["TempColumn"] = 11;
  WriteLine($"第一次赋值后：{row.RowState}");

  // RowState = Deleted。
  temp.Rows[0].Delete();
  WriteLine($"调用 Delete 后：{row.RowState}");
}
```

![Image](img/image01664.jpeg) **注意** 请记得在此示例（以及所有使用控制台的其他示例）的代码文件顶部添加 `using static System.Console;`。

ADO.NET 的 `DataRow` 足够智能，能够记住其当前状态。因此，所属的 `DataTable` 能够识别哪些行已被添加、更新或删除。这是 `DataSet` 的一个关键特性，因为当需要将更新后的信息发送到数据存储时，只会提交修改过的数据。

## 理解 `DataRowVersion` 属性

除了通过 `RowState` 属性维护行的当前状态外，`DataRow` 对象还通过 `DataRowVersion` 属性维护其包含的数据的三个可能版本。当 `DataRow` 对象首次构造时，它只包含一份数据副本，表示为当前版本。然而，当以编程方式操作 `DataRow` 对象（使用各种方法调用）时，数据的其他版本会随之产生。具体来说，可以将 `DataRowVersion` 设置为相关 `DataRowVersion` 枚举的任意值（参见表 22-6）。

表 22-6. `DataRowVersion` 枚举的值

| 值 | 含义 |
| --- | --- |
| `Current` | 表示行的当前值，即使在更改之后也是如此。 |
| `Default` | 这是 `DataRowState` 的默认版本。对于 `DataRowState` 值为 `Added`、`Modified` 或 `Deleted` 的情况，默认版本是 `Current`。对于 `DataRowState` 值为 `Detached` 的情况，版本是 `Proposed`。 |
| `Original` | 表示首次插入 `DataRow` 时的值，或上次调用 `AcceptChanges()` 时的值。 |
| `Proposed` | 表示由于调用 `BeginEdit()` 而正在编辑的行的当前值。 |

如表 22-6 所示，`DataRowVersion` 属性的值在许多情况下依赖于 `DataRowState` 属性的值。如前所述，当对 `DataRow`（或在某些情况下对 `DataTable`）对象调用各种方法时，`DataRowVersion` 属性会在后台发生变化。以下是可能影响行 `DataRowVersion` 属性值的方法的详细说明：

*   如果调用 `DataRow.BeginEdit()` 方法并更改行的值，则 `Current` 和 `Proposed` 值变为可用。
*   如果调用 `DataRow.CancelEdit()` 方法，则 `Proposed` 值会被删除。
*   调用 `DataRow.EndEdit()` 后，`Proposed` 值变为 `Current` 值。
*   调用 `DataRow.AcceptChanges()` 方法后，`Original` 值变得与 `Current` 值相同。调用 `DataTable.AcceptChanges()` 时也会发生相同的转换。
*   调用 `DataRow.RejectChanges()` 后，`Proposed` 值被丢弃，版本变为 `Current`。

是的，这有点复杂，尤其是因为 `DataRow` 在任何给定时间可能拥有也可能不拥有所有版本（如果尝试获取当前未跟踪的行版本，将收到运行时异常）。无论复杂性如何，鉴于 `DataRow` 维护了三份数据副本，构建一个允许最终用户更改值、改变主意并回滚值或永久提交值的前端变得简单。在本章的剩余部分，你将看到操作这些方法的各种示例。

## 使用 `DataTables`

`DataTable` 类型定义了许多成员，其中许多成员在名称和功能上与 `DataSet` 的成员相同。表 22-7 描述了 `DataTable` 类型中除 `Rows` 和 `Columns` 之外的一些核心成员。

表 22-7. `DataTable` 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `CaseSensitive` | 指示表中的字符串比较是否区分大小写。默认值为 `false`。 |
| `ChildRelations` | 返回此 `DataTable` 的子关系集合（如果有）。 |
| `Constraints` | 获取表维护的约束集合。 |
| `Copy()` | 一个方法，将给定 `DataTable` 的架构和数据复制到新实例中。 |
| `DataSet` | 获取包含此表的 `DataSet`（如果有）。 |
| `DefaultView` | 获取表的自定义视图，可能包含筛选视图或光标位置。 |
| `ParentRelations` | 获取此 `DataTable` 的父关系集合。 |
| `PrimaryKey` | 获取或设置充当数据表主键的列数组。 |
| `TableName` | 获取或设置表的名称。此属性也可以作为构造函数参数指定。 |

继续当前示例，可以将 `DataTable` 的 `PrimaryKey` 属性设置为 `carIDColumn DataColumn` 对象。请注意，`PrimaryKey` 属性被分配了一个 `DataColumn` 对象集合，以应对多列键的情况。然而，在此示例中，只需指定 `CarID` 列（作为表中的第一个序号位置），如下所示：

```
static void FillDataSet(DataSet ds)
{
...
  // 标记此表的主键。
  inventoryTable.PrimaryKey = new [] { inventoryTable.Columns[0] };
}
```

### 将 `DataTables` 插入 `DataSets`

此时，`DataTable` 对象已准备就绪。最后一步是使用 `Tables` 集合将 `DataTable` 插入 `carsInventoryDS DataSet` 对象，如下所示：

```
static void FillDataSet(DataSet ds)
{
...
  // 最后，将我们的表添加到 DataSet 中。
  ds.Tables.Add(inventoryTable);
}
```

现在更新 `Main()` 方法以调用 `FillDataSet()`，并将本地 `DataSet` 对象作为参数传递。接下来，将同一个对象传递给一个名为 `PrintDataSet()` 的新（尚未编写）辅助方法，如下所示：



```csharp
static void Main(string[] args)
{
  WriteLine("***** Fun with DataSets *****\n");
...
  FillDataSet(carsInventoryDS);
  PrintDataSet(carsInventoryDS);
  ReadLine();
}
```

## 在 DataSet 中获取数据

`PrintDataSet()` 方法简单地遍历 `DataSet` 元数据（使用 `ExtendedProperties` 集合）以及 `DataSet` 中的每个 `DataTable`，并使用类型索引器打印出列名和行值。在文件顶部为 `DictionaryEntry` 类型添加 `System.Collections` 的 `using` 指令。

```csharp
static void PrintDataSet(DataSet ds)
{
  // 打印 DataSet 名称和任何扩展属性。
  WriteLine($"DataSet is named: {ds.DataSetName}");
  foreach (DictionaryEntry de in ds.ExtendedProperties)
  {
    WriteLine($"Key = {de.Key}, Value = {de.Value}");
  }
  WriteLine();

// 使用行和列打印每个表。
  foreach (DataTable dt in ds.Tables)
  {
    WriteLine($"=> {dt.TableName} Table:");

// 打印列名。
    for (var curCol = 0; curCol < dt.Columns.Count; curCol++)
    {
      Write($"{dt.Columns[curCol].ColumnName}\t");
    }
    WriteLine("\n----------------------------------");

// 打印 DataTable。
    for (var curRow = 0; curRow < dt.Rows.Count; curRow++)
    {
      for (var curCol = 0; curCol < dt.Columns.Count; curCol++)
      {
        Write($"{dt.Rows[curRow][curCol]}\t");
      }
      WriteLine();
    }
  }
}
```

如果现在运行程序，你将看到以下输出（当然，你的时间戳和 GUID 值会有所不同）：

```
***** Fun with DataSets *****

DataSet is named: Car Inventory
Key = TimeStamp, Value = 7/24/2015 6:41:09 AM
Key = DataSetID, Value = 11c533ed-d1aa-4c82-96d4-b0f88893ab21
Key = Company, Value = Mikko’s Hot Tub Super Store

=> Inventory Table:
CarID   Make    Color   PetName

1       BMW     Black   Hamlet
2       Saab    Red     Sea Breeze
```

# 使用 DataTableReader 对象处理 DataTable 数据

根据你在第 21 章中的学习，你应该注意到使用连接层（例如，数据读取器对象）和断开连接层（例如，`DataSet` 对象）处理数据的方式有很大不同。使用数据读取器通常涉及建立一个 `while` 循环，调用 `Read()` 方法，并使用索引器提取名称-值对。另一方面，`DataSet` 处理通常涉及一系列迭代结构，以深入表、行和列中的数据（请记住，`DataReader` 需要一个打开的数据库连接，以便它可以从实际数据库中读取数据）。

`DataTable` 支持一个名为 `CreateDataReader()` 的方法。此方法允许你使用类似数据读取器的导航方案获取 `DataTable` 中的数据（数据读取器现在将从内存中的 `DataTable` 读取数据，而不是从实际数据库读取，因此这里不涉及数据库连接）。这种方法的主要好处是，无论你使用 ADO.NET 的哪一层来获取数据，现在都可以使用单一模型来处理数据。假设你在 `Program` 类中编写了一个名为 `PrintTable()` 的新方法，如下所示：

```csharp
static void PrintTable(DataTable dt)
{
  // 获取 DataTableReader 类型。
  DataTableReader dtReader = dt.CreateDataReader();

// DataTableReader 的工作方式与 DataReader 完全相同。
  while (dtReader.Read())
  {
    for (var i = 0; i < dtReader.FieldCount; i++)
    {
      Write($"{dtReader.GetValue(i).ToString().Trim()}\t");
    }
    WriteLine();
  }
  dtReader.Close();
}
```

请注意，`DataTableReader` 的工作方式与数据提供程序的数据读取器对象完全相同。当你需要快速输出 `DataTable` 中的数据，而无需遍历内部行和列集合时，`DataTableReader` 是一个理想的选择。现在假设你已经更新了之前的 `PrintDataSet()` 方法，以调用 `PrintTable()`，而不是深入 `Rows` 和 `Columns` 集合。

```csharp
static void PrintDataSet(DataSet ds)
{
  // 打印任何名称和扩展属性。
  WriteLine($"DataSet is named: {ds.DataSetName}");
  foreach (DictionaryEntry de in ds.ExtendedProperties)
  {
    WriteLine($"Key = {de.Key}, Value = {de.Value}");
  }
  WriteLine();

//使用数据读取器打印每个表
  foreach (DataTable dt in ds.Tables)
  {
    WriteLine($"=> {dt.TableName} Table:");

// 打印列名。
    for (int curCol = 0; curCol < dt.Columns.Count; curCol++)
    {
      Write($"{dt.Columns[curCol].ColumnName.Trim()}\t");
    }
    WriteLine("\n----------------------------------");

// 调用我们的新辅助方法。
    PrintTable(dt); 
  }
}
```

当你运行应用程序时，输出与之前显示的完全相同。唯一的区别是你内部访问 `DataTable` 内容的方式。

# 将 DataTable/DataSet 对象序列化为 XML

`DataSet` 和 `DataTable` 都支持 `WriteXml()` 和 `ReadXml()` 方法。`WriteXml()` 允许你将对象的内容持久化到本地文件（以及任何 `System.IO.Stream` 派生类型）作为 XML 文档。`ReadXml()` 允许你从给定的 XML 文档中填充 `DataSet`（或 `DataTable`）的状态。此外，`DataSet` 和 `DataTable` 都支持 `WriteXmlSchema()` 和 `ReadXmlSchema()` 用于保存或加载 `*.xsd` 文件。

要亲自测试这一点，请更新你的 `Main()` 方法以调用以下辅助函数（注意，你将一个 `DataSet` 作为唯一参数传递）：

```csharp
static void SaveAndLoadAsXml(DataSet carsInventoryDS)
{
  // 将此 DataSet 保存为 XML。
  carsInventoryDS.WriteXml("carsDataSet.xml");
  carsInventoryDS.WriteXmlSchema("carsDataSet.xsd");

// 清除 DataSet。
  carsInventoryDS.Clear();

// 从 XML 文件加载 DataSet。
  carsInventoryDS.ReadXml("carsDataSet.xml");
}
```

如果你打开 `carsDataSet.xml` 文件（你可以在项目的 `\bin\Debug` 文件夹下找到它），你会发现表中的每一列都已编码为 XML 元素。

```xml
<?xml version="1.0" standalone="yes"?>
<Car_x0020_Inventory>
  <Inventory>
    <CarID>1</CarID>
    <Make>BMW</Make>
    <Color>Black</Color>
    <PetName>Hamlet</PetName>
  </Inventory>
  <Inventory>
    <CarID>2</CarID>
    <Make>Saab</Make>
    <Color>Red</Color>
    <PetName>Sea Breeze</PetName>
  </Inventory>
</Car_x0020_Inventory>
```

如果你在 Visual Studio 中双击生成的 `*.xsd` 文件（也位于你的 `\bin\Debug` 文件夹中），你将打开 IDE 的 XML 架构编辑器（参见图 22-3）。

![9781484213339_Fig22-03.jpg](img/image01809.jpeg)

图 22-3. Visual Studio 的 XSD 编辑器

![Image](img/image01664.jpeg) **注意** 第 24 章 将向你介绍 LINQ to XML API，这是在 .NET 平台上操作 XML 数据的首选方式。

# 以二进制格式序列化 DataTable/DataSet 对象

也可以将 `DataSet`（或单个 `DataTable`）的内容持久化为紧凑的二进制格式。当 `DataSet` 对象需要跨机器边界传递时（在分布式应用程序的情况下），这尤其有用。XML 数据表示的一个缺点是它的描述性可能导致大量的开销。

要以二进制格式持久化 `DataTable` 或 `DataSet`，请将 `RemotingFormat` 属性设置为 `SerializationFormat.Binary`。此时，你可以按预期使用 `BinaryFormatter` 类型（参见第 20 章）。考虑 `SimpleDataSet` 项目的以下最终方法（不要忘记导入 `System.IO` 和 `System.Runtime.Serialization.Formatters.Binary` 命名空间）：

```csharp
static void SaveAndLoadAsBinary(DataSet carsInventoryDS)
{
  // 设置二进制序列化标志。
  carsInventoryDS.RemotingFormat = SerializationFormat.Binary;
```



```csharp
// 将此数据集保存为二进制格式。
var fs = new FileStream("BinaryCars.bin", FileMode.Create);
var bFormat = new BinaryFormatter();
bFormat.Serialize(fs, carsInventoryDS);
fs.Close();

// 清空数据集。
carsInventoryDS.Clear();

// 从二进制文件加载数据集。
fs = new FileStream("BinaryCars.bin", FileMode.Open);
var data = (DataSet)bFormat.Deserialize(fs);
```

如果在 `Main()` 中调用此方法，你可以在 `bin\Debug` 文件夹中找到 `*.bin` 文件。图 22-4 展示了 `BinaryCars.bin` 文件的内容。

![9781484213339_Fig22-04.jpg](img/image01810.jpeg)

图 22-4. 以二进制格式保存的 `DataSet`

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 22 章` 子目录中找到 `SimpleDataSet` 应用程序。

# 将 DataTable 对象绑定到 Windows Forms GUI

到目前为止，你已经学习了如何使用 ADO.NET 的继承对象模型手动创建、填充和遍历 `DataSet` 对象的内容。虽然理解如何做到这一点非常重要，但 .NET 平台还提供了许多能够自动将数据*绑定*到用户界面元素的 API。

例如，.NET 最初的 GUI 工具包 Windows Forms 提供了一个名为 `DataGridView` 的控件，它内置了仅用几行代码就能显示 `DataSet` 或 `DataTable` 对象内容的能力。ASP.NET（.NET 的 Web 开发 API）和 Windows Presentation Foundation API 也支持数据绑定的概念。你将在本书后面学习如何将数据绑定到 WPF 和 ASP.NET GUI 元素；不过，在本章中，你将使用 Windows Forms，因为它是一个相当简单直接的编程模型。

![Image](img/image01664.jpeg) **注意** 下一个示例假设你有一些使用 Windows Forms 构建图形用户界面的经验。如果不是这样，你可能想打开解决方案并跟着操作，或者在阅读完附录 A 后再回到本节。

你的下一个任务是构建一个 Windows Forms 应用程序，该应用程序将在其用户界面中显示 `DataTable` 对象的内容。在此过程中，你还将学习如何筛选和更改表数据。你还将了解 `DataView` 对象的作用。

首先创建一个名为 `WindowsFormsDataBinding` 的新 Windows Forms 项目工作区。使用解决方案资源管理器将初始的 `Form1.cs` 文件重命名为更合适的 `MainForm.cs`。使用属性窗口将窗体的文本更改为 `Windows Forms Data Binding`。接下来，使用 Visual Studio 工具箱将一个位于“数据”选项卡中的 `DataGridView` 控件（使用属性窗口的 `(Name)` 属性将其重命名为 `carInventoryGridView`）拖到设计器图面上。你可能会注意到，当你第一次在设计器上添加 `DataGridView` 时，会激活一个上下文菜单，允许你连接到物理数据源。暂时忽略设计器的这一方面，因为你将以编程方式绑定 `DataTable` 对象。最后，在设计器中添加一个描述性的 `Label` 用于信息展示。图 22-5 展示了一种可能的外观。

![9781484213339_Fig22-05.jpg](img/image01811.jpeg)

图 22-5. Windows Forms 应用程序的初始 GUI

# 从泛型 List<T> 填充 DataTable

与之前的 `SimpleDataSet` 示例类似，`WindowsFormsDataBinding` 应用程序将构建一个 `DataTable`，其中包含一组表示各种数据列和行的 `DataColumn`。不过，这次你将使用泛型 `List<T>` 成员变量来填充行。首先，在项目中插入一个新的 C# 类（命名为 `Car`），定义如下：

```csharp
public class Car
{
  public int Id { get; set; }
  public string PetName { get; set; }
  public string Make { get; set; }
  public string Color { get; set; }
}
```

在主窗体的默认构造函数中，用一组新的 `Car` 对象填充 `List<T>` 成员变量（命名为 `listCars`），如下所示：

```csharp
public partial class MainForm : Form
{
  // Car 对象的集合。
  List<Car> listCars = null;

  public MainForm()
  {
    InitializeComponent();

    // 用一些汽车填充列表。
    listCars = new List<Car>
    {
      new Car { Id = 1, PetName = "Chucky", Make = "BMW", Color = "Green" },
      new Car { Id = 2, PetName = "Tiny", Make = "Yugo", Color = "White" },
      new Car { Id = 3, PetName = "Ami", Make = "Jeep", Color = "Tan" },
      new Car { Id = 4, PetName = "Pain Inducer", Make = "Caravan", Color = "Pink" },
      new Car { Id = 5, PetName = "Fred", Make = "BMW", Color = "Green" },
      new Car { Id = 6, PetName = "Sidd", Make = "BMW", Color = "Black" },
      new Car { Id = 7, PetName = "Mel", Make = "Firebird", Color = "Red" },
      new Car { Id = 8, PetName = "Sarah", Make = "Colt", Color = "Black" },
    };
  }
}
```

接下来，向 `MainForm` 类类型添加一个名为 `inventoryTable` 的 `DataTable` 类型成员变量，如下所示：

```csharp
public partial class MainForm : Form
{
  // Car 对象的集合。
  List<Car> listCars = null;

  // 库存信息。
  DataTable inventoryTable = new DataTable();
  ...
}
```

现在，向你的类添加一个名为 `CreateDataTable()` 的新辅助函数，并在 `MainForm` 类的默认构造函数中调用此方法。

```csharp
void CreateDataTable()
{
  // 创建表架构。
  var carIDColumn = new DataColumn("Id", typeof(int));
  var carMakeColumn = new DataColumn("Make", typeof(string));
  var carColorColumn = new DataColumn("Color", typeof(string));
  var carPetNameColumn = new DataColumn("PetName", typeof (string))
    { Caption = "Pet Name"};
  inventoryTable.Columns.AddRange(
    new[] { carIDColumn, carMakeColumn, carColorColumn, carPetNameColumn });

  // 遍历数组列表以创建行。
  foreach (var c in listCars)
  {
    var newRow = inventoryTable.NewRow();
    newRow["Id"] = c.Id;
    newRow["Make"] = c.Make;
    newRow["Color"] = c.Color;
    newRow["PetName"] = c.PetName;
    inventoryTable.Rows.Add(newRow);
  }

  // 将 DataTable 绑定到 carInventoryGridView。
  carInventoryGridView.DataSource = inventoryTable;
}
```

该方法实现首先通过创建四个 `DataColumn` 对象来创建 `DataTable` 的架构（为简单起见，你无需费心自动递增 `ID` 字段或将其设置为主键）。完成此操作后，你可以将它们添加到 `DataTable` 成员变量的列集合中。你使用 `foreach` 迭代结构和原生 ADO.NET 对象模型将 `List<Car>` 集合中的行数据映射到 `DataTable` 中。

但是，请注意 `CreateDataTable()` 方法中的最后一条代码语句将 `inventoryTable` 赋值给了 `DataGridView` 对象的 `DataSource` 属性。这是将 `DataTable` 绑定到 Windows Forms `DataGridView` 对象所需设置的唯一属性。在底层，此 GUI 控件内部读取行和列集合，这与 `SimpleDataSet` 示例中的 `PrintDataSet()` 方法类似。此时，你应该能够运行应用程序并在 `DataGridView` 控件中看到 `DataTable`，如图 图 22-6 所示。

![9781484213339_Fig22-06.jpg](img/image01812.jpeg)

图 22-6. 将 `DataTable` 绑定到 Windows Forms `DataGridView`

# 从 DataTable 中删除行



现在，假设您想要更新图形界面，允许用户从绑定到 `DataGridView` 的内存 `DataTable` 中删除一行。一种方法是调用代表要终止行的 `DataRow` 对象的 `Delete()` 方法。在这种情况下，您需要指定代表要删除的行的索引（或 `DataRow` 对象）。为了让用户指定要删除的行，请在当前设计器中添加一个 `TextBox`（命名为 `txtCarToRemove`）和一个 `Button` 控件（命名为 `btnRemoveCar`）。图 22-7 展示了一种可能的 UI 更新（请注意，此示例将这两个控件包装在一个 `GroupBox` 控件中，以说明它们之间的关联）。

![9781484213339_Fig22-07.jpg](img/image01813.jpeg)

图 22-7. 更新 UI 以支持从底层 DataTable 中删除行

新的 `Button` 的 `Click` 事件处理程序背后的逻辑如下，它根据汽车的 ID 从内存中的 `DataTable` 中删除用户指定的行。`DataTable` 类的 `Select()` 方法允许您指定搜索条件，该条件模仿了标准的 SQL 语法。返回值是一个与搜索条件匹配的 `DataRow` 对象数组。

```
// 从 DataRowCollection 中移除该行。
private void btnRemoveCar_Click (object sender, EventArgs e)
{
  try
  {
    // 找到要删除的正确行。
    DataRow[] rowToDelete = inventoryTable.Select($"Id={int.Parse(txtCarToRemove.Text)}");

// 删除它！
    rowToDelete[0].Delete();
    inventoryTable.AcceptChanges();
  }
  catch (Exception ex)
  {{
    MessageBox.Show(ex.Message);
  }
}
```

现在，您应该能够运行应用程序并指定要从 `DataTable` 中删除的汽车 ID。当您从 `DataTable` 中移除 `DataRow` 对象时，您会注意到网格的 UI 会立即更新；这是因为网格绑定到了 `DataTable` 对象的状态。

# 基于筛选条件选择行

许多以数据为中心的应用程序需要查看 `DataTable` 数据的一个小子集，该子集由某种筛选条件指定。例如，假设您只想查看内存 `DataTable` 中特定品牌的汽车（例如，仅限宝马）。您已经了解了 `DataTable` 类的 `Select()` 方法如何帮助您找到要删除的行；但是，您也可以使用此方法来获取用于显示目的的子集记录。

为了实际演示这一点，请再次更新您的 UI，这次允许用户指定一个代表他们想要查看的汽车品牌的字符串（参见 图 22-8），使用一个新的 `TextBox`（命名为 `txtMakeToView`）和一个新的 `Button`（命名为 `btnDisplayMakes`）。

![9781484213339_Fig22-08.jpg](img/image01814.jpeg)

图 22-8. 更新 UI 以启用行筛选

`Select()` 方法已被多次重载，以提供不同的选择语义。在最基本的层面上，传递给 `Select()` 的参数是一个包含某些条件操作的字符串。首先，观察新按钮的 `Click` 事件处理程序的以下逻辑：

```
private void btnDisplayMakes_Click(object sender, EventArgs e)
{
      // 基于用户输入构建筛选器。
      string filterStr = $"Make=’{txtMakeToView.Text}’";

// 查找所有匹配筛选器的行。
      DataRow[] makes = inventoryTable.Select(filterStr);

// 显示我们得到的结果！
      if (makes.Length == 0)
        MessageBox.Show("抱歉，没有找到汽车...", "选择错误！");
      else
      {
        string strMake = null;
        for (var i = 0; i < makes.Length; i++)
        {
          strMake += makes[i]["PetName"] + "\n";
        }
        // 现在在消息框中显示所有匹配项。
        MessageBox.Show(strMake,$"我们有名为 {txtMakeToView.Text} 的汽车:"); 
      }
  }
}
```

在这里，您首先根据关联的 `TextBox` 中的值构建一个简单的筛选器。如果您在筛选文本框中指定 `BMW`，它将创建一个等同于 `Make = ’BMW’` 的筛选器。当您将此筛选器发送给 `Select()` 方法时，您会得到一个 `DataRow` 类型数组，该数组代表匹配筛选器的每一行（参见 图 22-9）。

![9781484213339_Fig22-09.jpg](img/image01815.jpeg)

图 22-9. 显示筛选后的数据

同样，筛选逻辑基于标准的 SQL 语法。例如，假设您希望根据宠物的名称按字母顺序获取上一次 `Select()` 调用的结果。用 SQL 术语来说，这转化为基于 `PetName` 列的排序。幸运的是，`Select()` 方法已被重载，可以传入排序条件。

```
// 按 PetName 排序。
makes = inventoryTable.Select(filterStr, "PetName");
```

如果您希望结果按降序排列，请按如下方式调用 `Select()`：

```
// 以降序返回结果。
makes = inventoryTable.Select(filterStr, "PetName DESC");
```

通常，排序字符串包含列名，后跟 `ASC`（升序，默认值）或 `DESC`（降序）。如有必要，您可以用逗号分隔多个列。最后，要理解筛选字符串可以由任意数量的关系运算符组成。例如，假设您想查找所有 ID 大于 5 的汽车。这个辅助函数可以帮助您实现这一点：

```
private void ShowCarsWithIdGreaterThanFive()
{
  // 现在显示所有 ID 大于 5 的汽车的宠物名。
  DataRow[] properIDs;
  string newFilterStr = "ID > 5";
  properIDs = inventoryTable.Select(newFilterStr);
  string strIDs = null;
  for(int i = 0; i < properIDs.Length; i++)
  {
    DataRow temp = properIDs[i];
    strIDs += $"{temp["PetName"]} 的 ID 是 {temp["ID"]}\n";
  }
  MessageBox.Show(strIDs, "ID 大于 5 的汽车的宠物名");
}
```

# 更新 DataTable 中的行

您应该了解的 `DataTable` 的最后一个方面是使用新值更新现有行的过程。一种方法是首先使用 `Select()` 方法获取与给定筛选条件匹配的行。一旦获取了相关的 `DataRow`，就可以相应地修改它们。例如，假设您的表单上有一个名为 `btnChangeMakes` 的新 `Button`，当单击它时，会在 `DataTable` 中搜索所有 `Make` 等于 `BMW` 的行。一旦识别出这些项，您就将 `Make` 从 `BMW` 更改为 `Yugo`，如下所示：

```
// 使用筛选器找到要编辑的行。
private void btnChangeMakes_Click(object sender, EventArgs e)
{
  // 确保用户没有失去理智。
  if (DialogResult.Yes !=
    MessageBox.Show("您确定吗？？宝马比尤戈好多了！",
    "请确认！", MessageBoxButtons.YesNo)) return;
  // 构建一个筛选器。
  string filterStr = "Make=’BMW’";

// 查找所有匹配筛选器的行。 
  DataRow[] makes = inventoryTable.Select(filterStr);

// 将所有宝马改为尤戈！
  for (int i = 0; i < makes.Length; i++)
  {
    makes[i]["Make"] = "Yugo";
  }
}
```

# 使用 DataView 类型

*视图对象* 是表（或表集）的另一种表示形式。例如，您可以使用 Microsoft SQL Server 为您的 `Inventory` 表创建一个视图，该视图返回一个仅包含特定颜色汽车的新表。在 ADO.NET 中，`DataView` 类型允许您以编程方式从 `DataTable` 中提取数据子集到一个独立的对象中。

持有同一张表的多个视图的一个巨大优势是，您可以将这些视图绑定到各种 GUI 控件（例如 `DataGridView`）。例如，一个 `DataGridView` 可能绑定到一个显示 `Inventory` 中所有汽车的 `DataView`，而另一个可能配置为仅显示绿色汽车。




为了观察这一过程，请使用一个名为`dataGridYugosView`的额外`DataGridView`类型和一个描述性的`Label`来更新当前 UI。接下来，定义一个名为`yugosOnlyView`的`DataView`类型的成员变量。

```csharp
public partial class MainForm : Form
{
  // DataTable 的视图。
  DataView yugosOnlyView;
...
}
```

现在，创建一个名为`CreateDataView()`的新辅助函数，并在窗体的默认构造函数中，在`DataTable`完全构建之后立即调用此方法，如下所示：

```csharp
public MainForm()
{
... 
  // 创建一个数据表。
  CreateDataTable();

// 创建一个视图。
  CreateDataView();
}
```

以下是这个新辅助函数的实现。请注意，`DataView`的构造函数接收了`DataTable`，你将使用它来构建自定义的数据行集。

```csharp
private void CreateDataView()()
{
  // 设置用于构造此视图的表。
  yugosOnlyView = new DataView(inventoryTable);

// 现在使用过滤器配置视图。
  yugosOnlyView.RowFilter = "Make = ’Yugo’";

// 绑定到新的网格。
  dataGridYugosView.DataSource = yugosOnlyView;
}
```

如你所见，`DataView`类支持一个名为`RowFilter`的属性，该属性包含用于提取匹配行的过滤条件字符串。建立视图后，相应地设置网格的`DataSource`属性。图 22-10 展示了完成的 Windows Forms 数据绑定应用程序的实际效果。

![9781484213339_Fig22-10.jpg](img/image01816.jpeg)

图 22-10. 显示数据的独特视图

![Image](img/image01664.jpeg) **源代码**  你可以在`Chapter 22`子目录中找到 WindowsFormsDataBinding 项目。

# 使用数据适配器

现在你已经了解了手动操作 ADO.NET `DataSet`的来龙去脉，是时候将注意力转向*数据适配器对象*了。数据适配器是一个用于用`DataTable`对象填充`DataSet`的类；这个类还可以将修改后的`DataTable`发送回数据库进行处理。表 22-8 记录了`DbDataAdapter`基类的核心成员，它是每个数据适配器对象（例如`SqlDataAdapter`和`OdbcDataAdapter`）的公共父类。

表 22-8. `DbDataAdapter`类的核心成员

| 成员 | 含义 |
| --- | --- |
| `Fill()` | 执行 SQL SELECT 命令（由`SelectCommand`属性指定）以查询数据库中的数据，并将数据加载到`DataTable`中。 |
| `SelectCommand` `InsertCommand` `UpdateCommand` `DeleteCommand` | 建立当调用`Fill()`和`Update()`方法时将向数据存储区发出的 SQL 命令。 |
| `Update()` | 执行 SQL INSERT、UPDATE 和 DELETE 命令（由`InsertCommand`、`UpdateCommand`和`DeleteCommand`属性指定）以将`DataTable`的更改持久化到数据库。 |

请注意，数据适配器定义了四个属性：`SelectCommand`、`InsertCommand`、`UpdateCommand`和`DeleteCommand`。当你为特定数据提供程序（例如`SqlDataAdapter`）创建数据适配器对象时，你可以传入一个`string`，该字符串表示`SelectCommand`的命令对象所使用的命令文本。

假设四个命令对象中的每一个都已正确配置，那么你可以调用`Fill()`方法来获取一个`DataSet`（或者如果你愿意，也可以获取单个`DataTable`）。为此，你需要让数据适配器执行由`SelectCommand`属性指定的 SQL SELECT 语句。

类似地，如果你想将修改后的`DataSet`（或`DataTable`）对象持久化回数据库，你可以调用`Update()`方法，该方法将根据`DataTable`中每一行的状态使用其余的命令对象（稍后你将了解更多相关信息）。

使用数据适配器对象最奇怪的一个方面是，你永远不需要手动打开或关闭与数据库的连接。相反，与数据库的底层连接会为你管理。但是，你仍然需要向数据适配器提供一个有效的连接对象或连接字符串（你将使用它来在内部构建一个连接对象），以告知数据适配器你确切想要与哪个数据库通信。

![Image](img/image01664.jpeg) **注意**  数据适配器本质上是与具体数据库无关的。你可以动态地插入不同的连接对象和命令对象，并从各种不同的数据库中获取数据。例如，单个`DataSet`可以包含从 SQL Server、Oracle 和 MySQL 数据库提供程序获得的表数据。

## 一个简单的数据适配器示例

下一步是为你之前在第 21 章中创建的数据访问库程序集（`AutoLotDAL.dll`）添加新功能。你将首先创建一个简单的示例，该示例使用 ADO.NET 数据适配器对象用一个表填充`DataSet`。

创建一个名为`FillDataSetUsingSqlDataAdapter`的新控制台应用程序项目，并将`System.Data`、`System.Data.SqlClient`和`System.Collections`命名空间导入到你的初始 C#代码文件中。现在按如下方式更新你的`Main()`方法（你可能需要根据你在第 21 章中创建`AutoLot`数据库的方式来更改连接字符串）：

```csharp
static void Main(string[] args) 
{
  WriteLine("***** 数据适配器使用乐趣 *****\n");

// 硬编码的连接字符串。
  string connectionString = "Integrated Security = SSPI;Initial Catalog=AutoLot;" +
    @"Data Source=(local)\SQLEXPRESS2014";

// 调用者创建 DataSet 对象。
  DataSet ds = new DataSet("AutoLot");

// 告知适配器 Select 命令文本和连接。
  SqlDataAdapter adapter =
    new SqlDataAdapter("Select * From Inventory", connectionString);

// 用名为 Inventory 的新表填充我们的 DataSet。
  adapter.Fill(ds, "Inventory");

// 显示 DataSet 的内容。
  PrintDataSet(ds);
  ReadLine();

}
```

请注意，你通过指定一个将映射到 SQL SELECT 语句的字符串字面量来构造数据适配器。你将使用此值在内部构建一个命令对象，稍后你可以使用`SelectCommand`属性获取该对象。

接下来，请注意，由调用者负责创建`DataSet`类型的实例，并将其传递给`Fill()`方法。或者，你可以将第二个参数（一个字符串名称）传递给`Fill()`方法，用于设置新`DataTable`的`TableName`属性（如果你不指定表名，数据适配器将简单地将表命名为`Table`）。在大多数情况下，你分配给`DataTable`的名称将与关系数据库中物理表的名称相同；然而，这并不是必需的。

![Image](img/image01664.jpeg) **注意**  `Fill()`方法返回一个整数，表示 SQL 查询返回的行数。

最后，请注意，你在`Main()`方法中的任何地方都没有显式地打开或关闭与数据库的连接。你预先编程了给定数据适配器的`Fill()`方法，使其在从`Fill()`方法返回之前打开然后关闭底层连接。因此，当你将`DataSet`传递给`PrintDataSet()`方法（本章前面已实现，此处包含供你参考）时，你操作的是断开连接的数据的本地副本，不会产生任何往返开销来获取数据。




```csharp
static void PrintDataSet(DataSet ds)
{
  // 打印所有名称和扩展属性。
  WriteLine($"DataSet 的名称为: {ds.DataSetName}");
  foreach (DictionaryEntry de in ds.ExtendedProperties)
  {
    WriteLine($"键 = {de.Key}, 值 = {de.Value}");
  }
  WriteLine();
  foreach (DataTable dt in ds.Tables)
  {
    WriteLine($"=> {dt.TableName} 表:");
    // 打印列名。
    for (int curCol = 0; curCol < dt.Columns.Count; curCol++)
    {
      Write(dt.Columns[curCol].ColumnName + "\t");
    }
    WriteLine("\n----------------------------------");
    // 打印 DataTable。
    for (int curRow = 0; curRow < dt.Rows.Count; curRow++)
    {
      for (int curCol = 0; curCol < dt.Columns.Count; curCol++)
      {
        Write(dt.Rows[curRow][curCol].ToString().Trim() + "\t");
      }
      WriteLine();
    }
  }
}
```

## 将数据库名称映射为友好名称

如前所述，数据库管理员倾向于创建对最终用户不太友好的表和列名称（例如 `au_id`、`au_fname` 或 `au_lname`）。好消息是，数据适配器对象维护了一个内部强类型集合（名为 `DataTableMappingCollection`），其中包含 `System.Data.Common.DataTableMapping` 对象。你可以通过数据适配器对象的 `TableMappings` 属性访问此集合。

如果你愿意，可以操作此集合来告知 `DataTable` 在打印其内容时应使用哪些*显示名称*。例如，假设你想将表名 `Inventory` 映射为 `Current Inventory` 以便显示。再比如，假设你想将 `CarID` 列名显示为 `Car ID`（注意额外的空格），并将 `PetName` 列名显示为 `Name of Car`。为此，请在调用数据适配器对象的 `Fill()` 方法之前添加以下代码（请确保导入 `System.Data.Common` 命名空间以获取 `DataTableMapping` 类型的定义）：

```csharp
static void Main(string[] args)
{
...
  // 现在将数据库列名映射为用户友好的名称。
  DataTableMapping tableMapping =
    adapter.TableMappings.Add("Inventory", "Current Inventory");
  tableMapping.ColumnMappings.Add("CarId", "Car Id");
  tableMapping.ColumnMappings.Add("PetName", "Name of Car");
  dAdapt.Fill(ds, "Inventory");
...
}
```

如果再次运行此程序，你会发现 `PrintDataSet()` 方法现在显示的是 `DataTable` 和 `DataRow` 对象的友好名称，而不是数据库架构建立的名称。

```
***** 数据适配器趣味示例 *****

DataSet 的名称为: AutoLot

=> Current Inventory 表:
Car ID  Make    Color     Name of Car

1       VW      Black     Zippy
2       Ford    Rust      Rusty
3       Saab    Black     Mel
4       Yugo    Yellow    Clunker
5       BMW     Black     Bimmer
6       BMW     Green     Hank
7       BMW     Pink      Pinkey
```

![Image](img/image01664.jpeg) **源代码**  你可以在 `Chapter 22` 子目录中找到 `FillDataSetUsingSqlDataAdapter` 项目。

# 为 AutoLotDAL.dll 添加离线功能

为了演示使用数据适配器将 `DataTable` 中的更改推送回数据库进行处理的过程，你现在将更新第 21 章中创建的 `AutoLotDAL.dll` 程序集，添加一个新的命名空间（名为 `AutoLotDisconnectedLayer`）。此命名空间包含一个新类 `InventoryDALDC`，该类使用数据适配器与 `DataTable` 进行交互。你可以继续在 `AutoLotDAL` 项目中工作。在本章的下载代码中，下一个示例位于 `AutoLotDAL`（版本二）中。

## 定义初始类类型

使用“项目”![image](img/image01665.jpeg)“新建文件夹”菜单选项添加一个新文件夹。将此文件夹命名为 `DisconnectedLayer`。在此新文件夹中，使用“项目”![image](img/image01665.jpeg)“添加类”菜单选项插入一个名为 `InventoryDALDC` 的新类（代表**离**线**连**接）。接下来，在新的代码文件中为类类型添加 `public`。导入 `System.Data.SqlClient` 命名空间。

与以连接为中心的 `InventoryDAL` 类型不同，这个新类不需要提供自定义的打开/关闭方法，因为数据适配器会自动处理这些细节。

首先添加一个自定义构造函数，该函数设置一个表示连接字符串的私有 `string` 变量。同时，定义一个私有的 `SqlDataAdapter` 成员变量，并通过调用一个（尚未创建的）名为 `ConfigureAdapter()` 的辅助方法来配置它，该方法接受一个 `SqlDataAdapter` 输出参数。

```csharp
namespace AutoLotDAL2.DisconnectedLayer
{
  public class InventoryDALDC
  {
    // 字段数据。
    private string _connectionString;
    private SqlDataAdapter _adapter = null;

    public InventoryDALDC(string connectionString)
    {
      _connectionString = connectionString;

      // 配置 SqlDataAdapter。
      ConfigureAdapter(out _adapter); 
    }
  }
}
```

## 使用 SqlCommandBuilder 配置数据适配器

当你使用数据适配器修改 `DataSet` 中的表时，首要任务是为 `UpdateCommand`、`DeleteCommand` 和 `InsertCommand` 属性分配有效的命令对象（在此之前，这些属性返回 `null` 引用）。

手动配置 `InsertCommand`、`UpdateCommand` 和 `DeleteCommand` 属性的命令对象可能需要大量代码，尤其是在使用参数化查询时。回顾第 21 章，参数化查询允许你使用一组参数对象构建 SQL 语句。因此，如果选择走繁琐的路线，你可以手动实现 `ConfigureAdapter()` 来创建三个新的 `SqlCommand` 对象，每个对象都包含一组 `SqlParameter` 对象。此时，你可以将每个对象分配给适配器的 `UpdateCommand`、`DeleteCommand` 和 `InsertCommand` 属性。

Visual Studio 提供了多种设计器工具来替你处理这些单调乏味的代码。这些设计器根据你使用的 API（例如 Windows Forms、WPF 或 ASP.NET）略有不同，但它们的整体功能相似。你将在本书中看到使用这些设计器的示例，包括本章后面的一些 Windows Forms 设计器。

你目前无需编写大量代码语句来完全配置数据适配器；相反，你可以通过如下方式实现 `ConfigureAdapter()` 来走一条巨大的捷径：

```csharp
private void ConfigureAdapter(out SqlDataAdapter adapter)
{
  // 创建适配器并设置 SelectCommand。
  adapter = new SqlDataAdapter("Select * From Inventory", _connectionString);

  // 在运行时动态获取其余的命令对象
  // 使用 SqlCommandBuilder。
  var builder = new SqlCommandBuilder(adapter);
}
```

为了简化数据适配器对象的构建，每个 Microsoft 提供的 ADO.NET 数据提供程序都包含一个*命令生成器*类型。`SqlCommandBuilder` 会根据初始的 `SelectCommand` 自动生成 `SqlDataAdapter` 的 `InsertCommand`、`UpdateCommand` 和 `DeleteCommand` 属性中包含的值。这样做的好处是，你无需手动构建所有的 `SqlCommand` 和 `SqlParameter` 类型。

此时一个显而易见的问题是：命令生成器如何能够即时构建这些 SQL 命令对象？简而言之，答案是元数据。当你在运行时调用数据适配器的 `Update()` 方法时，相关的命令生成器会读取数据库的架构数据，以自动生成底层的插入、删除和更新命令对象。



显然，这样做需要额外的远程数据库往返；这意味着如果在单个应用程序中多次使用`SqlCommandBuilder`，将会影响性能。在这里，通过在构造`InventoryDALDC`对象时调用`ConfigureAdapter()`方法，并在对象的整个生命周期中保留已配置的`SqlDataAdapter`，可以将负面影响降到最低。

在前面的代码片段中，除了将数据适配器对象作为构造函数参数传递之外，没有使用命令生成器对象（本例中为`SqlCommandBuilder`）。尽管这看起来有些奇怪，但这是你至少必须做的全部工作。在底层，此类型会用剩余的命令对象配置数据适配器。

虽然你可能喜欢不劳而获的想法，但应该理解命令生成器有一些关键限制。具体来说，只有当满足以下所有条件时，命令生成器才能自动生成供数据适配器使用的 SQL 命令：

*   SQL SELECT 命令仅与单个表交互（例如，没有连接）。
*   该单个表已定义了主键。
*   该表必须有一个或多个列作为主键，并且这些列包含在 SQL SELECT 语句中。

根据你构建`AutoLot`数据库的方式，这些限制不会造成问题。然而，在更工业级的数据库中，你需要考虑此类型是否完全有用（如果没有用，请记住 Visual Studio 将使用各种数据库设计器工具自动生成大量所需代码，稍后你将看到这一点）。

## 实现`GetAllInventory()`

现在数据适配器已准备就绪，新类类型的第一个方法将使用`SqlDataAdapter`对象的`Fill()`方法来获取一个`DataTable`，该表表示`AutoLot`数据库中`Inventory`表的所有记录，如下所示：

```
public DataTable GetAllInventory()
{
  DataTable inv = new DataTable("Inventory");
  _adapter.Fill(inv);
  return inv;
}
```

## 实现`UpdateInventory()`

`UpdateInventory()`方法很简单，如下所示：

```
public void UpdateInventory(DataTable modifiedTable)
{
  _adapter.Update(modifiedTable);
}
```

在这里，数据适配器对象会检查传入的`DataTable`中每一行的`RowState`值。根据此值（例如`RowState.Added`、`RowState.Deleted`或`RowState.Modified`），会在后台使用正确的命令对象。

## 设置版本号

很好！至此，数据访问库第二个版本的逻辑已经完成。虽然不是必须的，但为了良好的代码管理，请将此库的版本号设置为`2.0.0.0`。如第 14 章所述，可以通过双击解决方案资源管理器中的`Properties`节点，然后在`Application`选项卡中单击`Assembly Information`按钮来更改.NET 程序集的版本。在出现的对话框中，将程序集版本的`Major`数字设置为`2`（更多详细信息请参见第 14 章）。完成此操作后，重新编译应用程序以更新程序集清单。

![Image](img/image01664.jpeg) **源代码** 你可以在第 22 章子目录中找到`AutoLotDAL2`项目。

## 测试断开连接的功能

现在，你可以构建一个前端来测试新的`InventoryDALDC`类。再次使用 Windows Forms API 在图形用户界面上显示数据。创建一个名为`InventoryDALDisconnectedGUI`的新 Windows Forms 应用程序，使用解决方案资源管理器将初始的`Form1.cs`文件重命名为`MainForm.cs`，并将窗体的`Text`属性设置为`Simple GUI Front End to the Inventory Table`。创建项目后，设置对更新后的`AutoLotDAL.dll`程序集的引用（确保选择版本`2.0.0.0`！）并导入以下命名空间：

```
using AutoLotDAL2.DisconnectedLayer;
```

窗体的设计包括一个`Label`控件、一个`DataGridView`控件（命名为`inventoryGrid`）和一个`Button`控件（命名为`btnUpdateInventory`），你需要配置后者以处理`Click`事件。以下是窗体的定义：

```
public partial class MainForm : Form
{
  InventoryDALDC _dal = null;

  public MainForm()
  {
    InitializeComponent();

    string cnStr =
        @"Data Source=(local)\SQLEXPRESS2014;Initial Catalog=AutoLot;" +
         "Integrated Security=True;Pooling=False";

    // 创建我们的数据访问对象。
    _dal = new InventoryDALDC(cnStr);

    // 填充我们的网格！
    inventoryGrid.DataSource = _dal.GetAllInventory();
  }

  private void btnUpdateInventory_Click(object sender, EventArgs e)
  {
    // 从网格中获取修改后的数据。
    DataTable changedDT = (DataTable)inventoryGrid.DataSource;

    try
    {
      // 提交我们的更改。
      _dal.UpdateInventory(changedDT);
      inventoryGrid.DataSource = _dal.GetAllInventory();
    }
    catch(Exception ex)
    {
      MessageBox.Show(ex.Message);
    }
  }
}
```

创建`InventoryDALDC`对象后，可以将`GetAllInventory()`返回的`DataTable`绑定到`DataGridView`对象。当用户单击`Update`按钮时，从网格中提取修改后的`DataTable`（通过`DataSource`属性）并将其传递给`UpdateInventory()`方法。

就是这样！运行此应用程序后，向网格中添加一组新行，并更新/删除其他一些行。假设你单击了`Button`控件，你将看到更改已持久化到`AutoLot`数据库中。由于数据绑定在 Windows Forms 中的工作方式，你需要重置网格上的`DataSource`才能使更改立即显示。正如你将在使用 Windows Presentation Foundation（WPF）构建应用程序时看到的那样，`Observable`模式修复了此行为。

![Image](img/image01664.jpeg) **源代码** 你可以在第 22 章子目录中找到更新后的`InventoryDALDisconnectedGUI`项目。

## 多表 DataSet 对象和数据关系

到目前为止，本章的所有示例都操作单个`DataTable`对象。然而，当`DataSet`对象包含多个相互关联的`DataTable`时，断开连接层的强大功能才得以展现。在这种情况下，可以在`DataSet`的`DataRelation`集合中定义任意数量的`DataRelation`对象，以说明表之间的相互依赖关系。客户端层可以使用这些对象在表数据之间导航，而无需产生网络往返。

![Image](img/image01664.jpeg) **注意** 为了处理`Customers`和`Orders`表，本示例没有更新`AutoLotDAL.dll`，而是将所有数据访问逻辑隔离在一个新的 Windows Forms 项目中。但是，在生产级应用程序中混合 UI 和数据逻辑是不推荐的。本章的最终示例利用各种数据库设计器工具将 UI 逻辑与数据逻辑代码解耦。

通过创建一个名为`MultitabledDataSetApp`的新 Windows Forms 应用程序开始此示例。GUI 非常简单（注意，我将初始的`Form1.cs`文件重命名为`MainForm.cs`，并将`text`属性设置为`AutoLot Database Manipulator`）。在图 22-11 中，你可以看到三个`DataGridView`控件（`dataGridViewInventory`、`dataGridViewCustomers`和`dataGridViewOrders`），它们保存从`AutoLot`数据库的`Inventory`、`Customers`和`Orders`表中检索到的数据。此外，初始的`Button`控件（命名为`btnUpdateDatabase`）使用数据适配器对象将网格中输入的所有更改提交到数据库进行处理。

![9781484213339_Fig22-11.jpg](img/image01817.jpeg)

图 22-11. 初始 UI 将显示 AutoLot 数据库每个表中的数据

## 准备数据适配器



为了保持数据访问代码尽可能简单，`MainForm`将使用命令构建器对象为三个`SqlDataAdapter`（每个表一个）自动生成 SQL 命令。以下是对`Form`派生类型的初始更新（不要忘记导入`System.Data.SqlClient`命名空间）：

```csharp
public partial class MainForm : Form
{
    // Form wide DataSet.
    private DataSet _autoLotDs = new DataSet("AutoLot");

    // Make use of command builders to simplify data adapter configuration.
    private SqlCommandBuilder _sqlCbInventory;
    private SqlCommandBuilder _sqlCbCustomers;
    private SqlCommandBuilder _sqlCbOrders;

    // Our data adapters (for each table).
    private SqlDataAdapter _invTableAdapter;
    private SqlDataAdapter _custTableAdapter;
    private SqlDataAdapter _ordersTableAdapter;

    // Form wide connection string.
    private string _connectionString;
    ...
}
```

构造函数负责创建数据相关的成员变量并填充`DataSet`。此示例假设您已编写了一个包含正确连接字符串数据的`App.config`文件（并且您已引用`System.Configuration.dll`并导入`System.Configuration`命名空间），如下例所示：

```xml
<configuration>
    <startup>
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6" />
    </startup>
    <connectionStrings>
        <add name ="AutoLotSqlProvider" connectionString =
        "Data Source=(local)\SQLEXPRESS2014;
          Integrated Security=SSPI;Initial Catalog=AutoLot"
        />
    </connectionStrings>
</configuration>
```

另请注意，您包含了对私有辅助函数`BuildTableRelationship()`的调用，如下所示：

```csharp
public MainForm()
{
    InitializeComponent();

    // Get connection string.
    _connectionString =
        ConfigurationManager.ConnectionStrings["AutoLotSqlProvider"]
            .ConnectionString;

    // Create adapters.
    _invTableAdapter = new SqlDataAdapter(
         "Select * from Inventory", _connectionString);
    _custTableAdapter = new SqlDataAdapter(
         "Select * from Customers", _connectionString);
    _ordersTableAdapter = new SqlDataAdapter(
         "Select * from Orders", _connectionString);

    // Autogenerate commands.
    _sqlCbInventory = new SqlCommandBuilder(_invTableAdapter);
    _sqlCbOrders = new SqlCommandBuilder(_ordersTableAdapter);
    _sqlCbCustomers = new SqlCommandBuilder(_custTableAdapter);

    // Fill tables in DataSet.
    _invTableAdapter.Fill(_autoLotDs, "Inventory");
    _custTableAdapter.Fill(_autoLotDs, "Customers");
    _ordersTableAdapter.Fill(_autoLotDs, "Orders");

    // Build relations between tables.
    BuildTableRelationship();

    // Bind to grids
    dataGridViewInventory.DataSource = _autoLotDs.Tables["Inventory"];
    dataGridViewCustomers.DataSource = _autoLotDs.Tables["Customers"];
    dataGridViewOrders.DataSource = _autoLotDs.Tables["Orders"];
}
```

## 构建表关系

`BuildTableRelationship()`辅助函数负责将两个`DataRelation`对象添加到`autoLotDS`对象中。回顾第 21 章，`AutoLot`数据库表达了多个父子关系，您可以通过以下代码来处理这些关系：

```csharp
private void BuildTableRelationship()
{
    // Create CustomerOrder data relation object.
    DataRelation dr = new DataRelation("CustomerOrder",
        _autoLotDs.Tables["Customers"].Columns["CustID"],
        _autoLotDs.Tables["Orders"].Columns["CustID"]);
    _autoLotDs.Relations.Add(dr);

    // Create InventoryOrder data relation object.
    dr = new DataRelation("InventoryOrder",
        _autoLotDs.Tables["Inventory"].Columns["CarID"],
        _autoLotDs.Tables["Orders"].Columns["CarID"]);
    _autoLotDs.Relations.Add(dr);
}
```

请注意，在创建`DataRelation`对象时，您使用第一个参数建立了一个友好的字符串名称（您很快就会看到这样做的用处）。您还建立了用于构建关系本身的键。请注意，父表（第二个构造函数参数）在子表（第三个构造函数参数）之前指定。

## 更新数据库表

现在`DataSet`已从数据源填充了数据，您可以本地操作每个`DataTable`。为此，请运行应用程序，并从三个`DataGridView`中的任何一个插入、更新或删除值。当您准备好将数据提交回处理时，单击“更新”按钮。此时，您应该能够轻松理解相关`Click`事件背后的代码。

```csharp
private void btnUpdateDatabase_Click(object sender, EventArgs e)
{
    try
    {
        _invTableAdapter.Update(_autoLotDs, "Inventory");
        _custTableAdapter.Update(_autoLotDs, "Customers");
        _ordersTableAdapter.Update(_autoLotDs, "Orders");
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

现在运行您的应用程序并执行各种更新。当您重新运行应用程序时，您应该会发现您的网格已填充了最近的更改。

## 在相关表之间导航

现在让我们看看`DataRelation`如何允许您在相关表之间以编程方式移动。扩展您的 UI，包括一个新的`Button`（命名为`btnGetOrderInfo`）、一个相关的`TextBox`（命名为`txtCustID`）和一个描述性的`Label`（您可以将这些控件分组在一个`GroupBox`中以获得更好的视觉效果）。

图 22-12 显示了应用程序的一种可能的 UI。

![9781484213339_Fig22-12.jpg](img/image01818.jpeg)

图 22-12. 更新后的 UI 允许用户查找客户订单信息

这个更新后的 UI 允许用户输入客户的 ID，并检索该客户订单的所有相关信息（例如，`name`、`order ID`和`car order`）。这些信息将被格式化为`string`类型，最终在消息框中显示。请考虑新`Button`的`Click`事件处理程序背后的以下代码：

```csharp
private void btnGetOrderInfo_Click(object sender, EventArgs e)
{
    string strOrderInfo = string.Empty;

    // Get the customer ID in the text box.
    int custID = int.Parse(txtCustID.Text);

    // Now based on custID, get the correct row in Customers table.
    var drsCust = _autoLotDs.Tables["Customers"].Select($"CustID = {custID}");
    strOrderInfo +=
        $"Customer {drsCust[0]["CustID"]}: {drsCust[0]["FirstName"].ToString().Trim()} {drsCust[0]["LastName"].ToString().Trim()}\n";

    // Navigate from customer table to order table.
    var drsOrder = drsCust[0].GetChildRows(_autoLotDs.Relations["CustomerOrder"]);

    // Loop through all orders for this customer.
    foreach (DataRow order in drsOrder)
    {
        strOrderInfo += $"----\nOrder Number: {order["OrderID"]}\n";

        // Get the car referenced by this order.
        DataRow[] drsInv = order.GetParentRows(_autoLotDs.Relations["InventoryOrder"]);

        // Get info for (SINGLE) car info for this order.
        DataRow car = drsInv[0];
        strOrderInfo += $"Make: {car["Make"]}\n";
        strOrderInfo += $"Color: {car["Color"]}\n";
        strOrderInfo += $"Pet Name: {car["PetName"]}\n";
    }

    MessageBox.Show(strOrderInfo, "Order Details");
}
```

图 22-13 显示了当指定客户 ID 值为`3`时的一种可能输出（您的输出可能基于`AutoLot`数据库表中的数据而有所不同）。

![9781484213339_Fig22-13.jpg](img/image01819.jpeg)

图 22-13. 导航数据关系




前面的示例应该足以让你相信 `DataSet` 类的实用性。由于 `DataSet` 与底层数据源完全断开连接，你可以使用数据的内存副本进行操作，并在各个表中导航以进行任何必要的更新、删除或插入操作，而无需往返于数据库。完成这些操作后，你可以将更改提交到数据存储区进行处理。最终的结果是一个可扩展且健壮的应用程序。

![图片](img/image01664.jpeg) **源代码** 你可以在 `Chapter 22` 子目录中找到 MultitabledDataSetApp 项目。

# Windows 窗体数据库设计器工具

到目前为止，所有示例都涉及相当多的手动工作，因为你必须手动编写所有数据访问逻辑。虽然你将大量此类代码卸载到 .NET 代码库（`AutoLotDAL.dll`）中，以便在本书后续章节中重用，但在与关系数据库交互之前，你仍然需要手动创建数据提供程序的各种对象。本章的下一个任务是了解如何使用各种 Windows 窗体数据库设计器工具，这些工具可以为你生成大量数据访问代码。

使用这些集成工具的一种方法是使用 Windows 窗体 `DataGridView` 控件支持的设计器。这种方法的问题在于，数据库设计器工具会将所有数据访问代码直接嵌入到你的 GUI 代码库中！理想情况下，你希望将所有设计器生成的代码隔离到专用的 .NET 代码库中，以便在多个项目中轻松重用数据库访问逻辑。

尽管如此，从检查如何使用 `DataGridView` 控件生成所需的数据访问代码开始可能是有帮助的，因为这种方法在小型项目和应用程序原型中确实有一定用处。之后，你将学习如何将相同的设计器生成代码隔离到 `AutoLotDAL.dll` 的第三个版本中。

## 可视化设计 DataGridView

`DataGridView` 控件有一个关联的向导，可以为你生成数据访问代码。首先创建一个名为 `DataGridViewDataDesigner` 的新 Windows 窗体应用程序项目。使用解决方案资源管理器将初始窗体重命名为 `MainForm.cs`，将 `Text` 设置为 `Windows Forms Data Wizards`，然后将一个 `DataGridView` 控件（命名为 `inventoryDataGridView`）的实例添加到初始窗体中。当你选择 `DataGridView` 控件时，一个内联编辑器应在控件右侧打开（如果没有，只需单击控件右上角的小“三角形”按钮）。从“选择数据源”下拉框中，选择“添加项目数据源”链接（参见图 22-14）。

![9781484213339_Fig22-14.jpg](img/image01820.jpeg)

图 22-14. DataGridView 编辑器

这将启动数据源配置向导。该工具会引导你完成一系列步骤，允许你选择并配置一个数据源，然后将其绑定到 `DataGridView`。向导的第一步要求你确定要与之交互的数据源类型。选择“数据库”（参见图 22-15），然后单击“下一步”按钮。

![9781484213339_Fig22-15.jpg](img/image01821.jpeg)

图 22-15. 选择数据源类型

下一步（根据你在第一步中的选择会略有不同）询问要使用哪种数据库模型。只有当你已将 Entity Framework 添加到项目中时，才会看到“数据集”数据库模型。选择“数据集”数据库模型（参见图 22-16）。

![9781484213339_Fig22-16.jpg](img/image01822.jpeg)

图 22-16. 选择数据库模型

下一步允许你配置数据库连接。如果你当前在服务器资源管理器中添加了数据库，它应该会自动列在下拉列表中。如果不是这种情况（或者如果你需要连接一个之前未添加到服务器资源管理器中的数据库），请单击“新建连接”按钮。图 22-17 显示了选择本地 `AutoLot` 实例的结果。

![9781484213339_Fig22-17.jpg](img/image01823.jpeg)

图 22-17. 选择数据库

在向导的下一步中，系统会询问你是否要将连接字符串保存在应用程序配置文件中，如图 22-18 所示。选择保存连接字符串，然后单击“下一步”按钮。

![9781484213339_Fig22-18.jpg](img/image01824.jpeg)

图 22-18. 在 app.config 文件中保存连接字符串

在最后一步中，你选择将由自动生成的 `DataSet` 和相关数据适配器处理的数据库对象。虽然你可以选择 `AutoLot` 数据库的每个数据对象，但这里你只关心 `Inventory` 表。因此，将 `DataSet` 的建议名称更改为 `InventoryDataSet`（参见图 22-19），勾选 `Inventory` 表，然后单击“完成”按钮。

![9781484213339_Fig22-19.jpg](img/image01825.jpeg)

图 22-19. 选择 Inventory 表

完成此操作后，你会看到可视化设计器已在多方面更新。最明显的变化是 `DataGridView` 显示了 `Inventory` 表的架构，如列标题所示。此外，你会在窗体设计器底部（称为*组件托盘*的区域）看到三个组件：一个 `DataSet` 组件、一个 `BindingSource` 组件和一个 `TableAdapter` 组件（参见图 22-20）。

![9781484213339_Fig22-20.jpg](img/image01826.jpeg)

图 22-20. 运行数据源配置向导后的 Windows 窗体项目

此时，你可以运行应用程序，瞧，网格中填充了 `Inventory` 表的记录！当然，在这种情况下并没有什么魔法可言。IDE 已经为你生成了大量代码，并设置了网格控件来使用这些代码。让我们深入探讨一些自动生成的代码。

## 生成的 App.config 文件

如果你检查解决方案资源管理器，你会发现项目现在包含一个 `App.config` 文件，其中包含一个 `<connectionStrings>` 元素，该元素被赋予了一个有点古怪的名称，如下所示：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
  </configSections>
  <connectionStrings>
    <add name="DataGridViewDataDesigner.Properties.Settings.AutoLotConnectionString"
        connectionString="Data Source=.\SQLEXPRESS2014;Initial Catalog=AutoLot;Integrated Security=True"
        providerName="System.Data.SqlClient" />
  </connectionStrings>
    <startup>
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6" />
    </startup>
</configuration>
```

自动生成的数据适配器对象（稍后你将了解更多）使用这个冗长的值 `"DataGridViewDataDesigner.Properties.Settings.AutoLotConnectionString"`。

## 检查强类型 DataSet




除了配置文件外，数据向导工具还生成了所谓的强类型`DataSet`。这个术语描述了一个自定义类，它扩展了`DataSet`并公开了许多成员，允许你使用更直观的对象模型与数据库交互。例如，强类型`DataSet`对象包含直接映射到数据库表名的属性。因此，你可以使用`Inventory`属性直接获取行和列，而不必使用`Tables`属性深入表集合。

如果你在项目中插入一个新的类图文件，你会注意到向导创建了一个名为`InventoryDataSet`的类。该类定义了一些成员，其中最重要的是名为`Inventory`的属性（参见图 22-21）。

![9781484213339_Fig22-21.jpg](img/image01827.jpeg)

图 22-21. 数据源配置向导创建了一个强类型`DataSet`

如果在解决方案资源管理器中双击`InventoryDataSet.xsd`文件，你将加载 Visual Studio 数据集设计器（稍后你将了解有关此设计器的更多详细信息）。如果在此设计器中右键单击并选择“查看代码”选项，你将看到以下相当空的局部类定义：

```
partial class InventoryDataSet {
}
```

如有必要，你可以向此局部类定义添加自定义成员；但实际操作发生在设计器维护的文件`InventoryDataSet.Designer.cs`中。如果使用解决方案资源管理器打开此文件，你将看到`InventoryDataSet`扩展了`DataSet`父类。请考虑以下部分代码，并添加了注释以便清晰说明：

```
// 这全是设计器生成的代码！
public partial class InventoryDataSet : global::System.Data.DataSet
{
  // InventoryDataTable 类型的成员变量。
  private InventoryDataTable tableInventory;

// 每个构造函数都调用名为 InitClass()的辅助方法。
  public InventoryDataSet()
  {
  ... 
    this.InitClass();
  ...
  }

// InitClass()准备 DataSet 并将 InventoryDataTable 添加到 Tables 集合中。
  private void InitClass()
  {
    this.DataSetName = "InventoryDataSet";
    this.Prefix = "";
    this.Namespace = "http://tempuri.org/InventoryDataSet.xsd";
    this.EnforceConstraints = true;
    this.SchemaSerializationMode =
      global::System.Data.SchemaSerializationMode.IncludeSchema;
    this.tableInventory = new InventoryDataTable();
    base.Tables.Add(this.tableInventory);
  }

// 只读的 Inventory 属性返回 InventoryDataTable 成员变量。
  public InventoryDataTable Inventory
  {
    get { return this.tableInventory; }
  }
}
```

请注意，你的强类型`DataSet`有一个成员变量，它是强类型`DataTable`；在本例中，该类名为`InventoryDataTable`。强类型`DataSet`类的构造函数调用了一个名为`InitClass()`的私有初始化方法，该方法将此强类型`DataTable`的实例添加到`DataSet`的`Tables`集合中。最后但同样重要的是，请注意`Inventory`属性的实现返回了`InventoryDataTable`成员变量。

## 检查强类型`DataTable`

现在返回类图文件，并展开`InventoryDataSet`图标上的“嵌套类型”节点。在这里，你将看到名为`InventoryDataTable`的强类型`DataTable`类和一个名为`InventoryRow`的强类型`DataRow`类。

`InventoryDataTable`类（与你之前检查的强类型`DataSet`的成员变量类型相同）定义了一组基于物理`Inventory`表列名的属性（`CarIDColumn`、`ColorColumn`、`MakeColumn`和`PetNameColumn`），以及一个自定义索引器和一个用于获取当前记录数的`Count`属性。

更有趣的是，这个强类型`DataTable`类定义了一组方法，允许你使用强类型成员在表中插入、定位和删除行（这是手动导航`Rows`和`Columns`索引器的一个有吸引力的替代方案）。例如，`AddInventoryRow()`允许你向内存中的表添加新记录行，`FindByCarID()`允许你基于表的主键进行查找，而`RemoveInventoryRow()`允许你从强类型表中删除行（参见图 22-22）。

![9781484213339_Fig22-22.jpg](img/image01828.jpeg)

图 22-22. 强类型`DataTable`嵌套在强类型`DataSet`中

## 检查强类型`DataRow`

强类型`DataRow`类也嵌套在强类型`DataSet`中，它扩展了`DataRow`类并公开了直接映射到`Inventory`表架构的属性。此外，数据设计器工具创建了一个方法（`IsPetNameNull()`），该方法将检查此列是否有值（参见图 22-23）。

![9781484213339_Fig22-23.jpg](img/image01829.jpeg)

图 22-23. 强类型`DataRow`

## 检查强类型数据适配器

为断开连接的类型提供强类型是使用数据源配置向导的一个显著好处，因为手动创建这些类会很繁琐（但完全可行）。同一个向导还生成了一个自定义数据适配器对象，该对象可以以强类型方式填充和更新`InventoryDataSet`和`InventoryDataTable`对象。在可视化类设计器上找到`InventoryTableAdapter`，并检查图 22-24 中生成的成员。

![9781484213339_Fig22-24.jpg](img/image01830.jpeg)

图 22-24. 一个自定义数据适配器，用于操作强类型`DataSet`和`DataTable`

自动生成的`InventoryTableAdapter`类型维护了一个`SqlCommand`对象集合（你可以使用`CommandCollection`属性访问），每个对象都有一组完全填充的`SqlParameter`对象。此外，这个自定义数据适配器提供了一组属性来提取底层连接、事务和数据适配器对象，以及一个用于获取表示每种命令类型的数组的属性。

## 完成 Windows 窗体应用程序

如果你检查窗体派生类型的`Load`事件处理程序（换句话说，如果你查看`MainForm.cs`的代码并找到`MainForm_Load()`方法），你会发现自定义表适配器的`Fill()`方法在启动时被调用，并传入自定义`DataSet`维护的自定义`DataTable`。

```
private void MainForm_Load(object sender, EventArgs e)
{
  this.inventoryTableAdapter.Fill(this.inventoryDataSet.Inventory);
}
```

你可以使用同一个自定义数据适配器对象将更改更新到网格。使用一个`Button`控件（命名为`btnUpdateInventory`）更新窗体的 UI。接下来，处理`Click`事件并在事件处理程序中编写以下代码：

```
private void btnUpdateInventory_Click(object sender, EventArgs e)
{
  try
  {
    // 将 Inventory 表的更改保存回数据库。
    this.inventoryTableAdapter.Update(this.inventoryDataSet.Inventory);
  }
  catch(Exception ex)
  {
    MessageBox.Show(ex.Message);
  }

// 为网格获取新副本。
  this.inventoryTableAdapter.Fill(this.inventoryDataSet.Inventory);
}
```

再次运行你的应用程序；添加、删除或更新网格中显示的记录，然后单击“更新”按钮。当你再次运行程序时，你会发现你的更改已存在并被记录。



很棒！这个例子展示了`DataGridView`控件设计器是多么有用。它让你能够处理强类型数据，并为你生成大部分必要的数据库逻辑。一个明显的问题是，这段代码与使用它的窗口紧密耦合。理想情况下，这类代码应该属于你的`AutoLotDAL.dll`程序集（或其他数据访问库）。然而，你可能会想，既然类库项目默认没有窗体设计器，如何提取使用`DataGridView`关联向导生成的代码呢？

![Image](img/image01664.jpeg) **源代码** 你可以在`Chapter 22`子目录中找到`DataGridViewDataDesigner`项目。

## 将强类型数据库代码隔离到类库中

幸运的是，你可以从任何类型的项目（基于 UI 或其他）中激活 Visual Studio 的数据设计工具，而无需在项目之间复制和粘贴大量代码。你可以通过向`AutoLotDAL.dll`添加更多功能来看到这一点。你可以继续使用现有项目。在本章的下载代码中，下一节的代码位于一个名为`AutoLotDAL3.dll`的独立项目中。

在项目中创建一个名为`DataSets`的新文件夹，并使用“项目”![image](img/image01665.jpeg)“添加新项”菜单选项（要快速找到`DataSet`项目类型，请在“新建项”对话框中选择“数据”部分；参见图 22-25），将一个新的强类型`DataSet`类（命名为`AutoLotDataSet.xsd`）插入到你的新文件夹中。

![9781484213339_Fig22-25.jpg](img/image01831.jpeg)

图 22-25. 插入一个新的强类型 DataSet

这将打开一个空白的 DataSet 设计器界面。此时，你可以使用服务器资源管理器连接到给定的数据库（你应该已经有一个到`AutoLot`的连接），然后将你想要包含在`DataSet`中的每个表和存储过程拖放到设计界面上。在图 22-26 中，你可以看到`AutoLot`的自定义方面已被考虑，并且它们的关系被自动识别（此示例没有拖入`CreditRisk`表）。

![9781484213339_Fig22-26.jpg](img/image01832.jpeg)

图 22-26. 你的自定义强类型类型，这次是在类库项目中

## 查看生成的代码

`DataSet`设计器创建了与之前 Windows Forms 示例中`DataGridView`向导相同的代码。但是，这次你处理了`Inventory`、`Customers`和`Orders`表，以及`GetPetName`存储过程，因此你拥有了更多生成的类。基本上，你拖到设计器界面上的每个数据库表都会为你提供包含在强类型`DataSet`中的`DataTable`、`DataRow`和数据适配器类。

强类型的`DataSet`、`DataTable`和`DataRow`类将被放置到项目的根命名空间（`AutoLotDAL`）中。自定义表适配器将被放置在一个嵌套的命名空间中。你可以通过使用类视图工具（从 Visual Studio 的“视图”菜单中打开）最轻松地查看所有生成的类型（参见图 22-27）。

![9781484213339_Fig22-27.jpg](img/image01833.jpeg)

图 22-27. AutoLot 数据库的自动生成强类型数据

为了完整起见，你可能希望使用 Visual Studio 属性编辑器（详见第 14 章）将`AutoLotDAL.dll`这个最新版本的版本设置为`3.0.0.0`。

![Image](img/image01664.jpeg) **源代码** 你可以在`Chapter 22`子目录中找到`AutoLotDAL3`项目。

## 使用生成的代码选择数据

现在，你可以在任何需要与`AutoLot`数据库通信的.NET 应用程序中使用你的强类型数据。为了确保你理解基本机制，创建一个名为`StronglyTypedDataSetConsoleClient`的控制台应用程序项目。接下来，添加对最新版本的`AutoLotDAL3.dll`的引用，并将`AutoLotDAL3.DataSets`、`AutoLotDAL3.DataSets.AutoLotDataSetTableAdapters`和`static System.Console`命名空间导入到你的初始 C#代码文件中。

这是一个使用`InventoryTableAdapter`对象检索`Inventory`表中所有数据的`Main()`方法。请注意，你不需要指定连接字符串，因为该信息现在是强类型对象模型的一部分。填充表后，你使用一个名为`PrintInventory()`的辅助方法打印结果。请注意，你可以像使用“普通”`DataTable`一样，使用`Rows`和`Columns`集合来操作强类型的`DataTable`。

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Fun with Strongly Typed DataSets *****\n");

    // Caller creates the DataSet object.
    var table = new AutoLotDataSet.InventoryDataTable();

    // Inform adapter of the Select command text and connection.
    var adapter = new InventoryTableAdapter();

    // Fill our DataSet with a new table, named Inventory.
    adapter.Fill(table);

    PrintInventory(table);
    Console.ReadLine();
  }

  static void PrintInventory(AutoLotDataSet.InventoryDataTable dt)
  {
    // Print out the column names.
    for (int curCol = 0; curCol < dt.Columns.Count; curCol++)
    {
      Write(dt.Columns[curCol].ColumnName + "\t");
    }
    WriteLine("\n----------------------------------");

    // Print the DataTable.
    for (int curRow = 0; curRow < dt.Rows.Count; curRow++)
    {
      for (int curCol = 0; curCol < dt.Columns.Count; curCol++)
      {
        Write(dt.Rows[curRow][curCol] + "\t");
      }
      WriteLine();
    }
  }
}
```

## 使用生成的代码插入数据

现在假设你想使用这个强类型对象模型插入新记录。以下辅助函数向当前的`InventoryDataTable`添加两行新数据，然后使用数据适配器更新数据库。你通过配置一个强类型的`DataRow`手动添加第一行；通过传入所需的列数据添加第二行，这允许`DataRow`在后台自动创建。

```csharp
public static void AddRecords(
  AutoLotDataSet.InventoryDataTable table,
  InventoryTableAdapter adapter)
{
  try
  {
    // Get a new strongly typed row from the table.
    AutoLotDataSet.InventoryRow newRow = table.NewInventoryRow();

    // Fill row with some sample data.
    newRow.Color = "Purple";
    newRow.Make = "BMW";
    newRow.PetName = "Saku";

    // Insert the new row.
    table.AddInventoryRow(newRow);

    // Add one more row, using overloaded Add method.
    table.AddInventoryRow("Yugo", "Green", "Zippy");

    // Update database.
    adapter.Update(table);
  }
  catch (Exception ex)
  {
    WriteLine(ex.Message);
  }
}
```

`Main()`方法可以调用此方法；这样做会用这些新记录更新数据库表。

```csharp
static void Main(string[] args)
{
  // ... 
  // Add rows, update, and reprint.
  AddRecords(table, adapter);
  table.Clear();
  adapter.Fill(table);
  PrintInventory(table);
  Console.ReadLine();
}
```

## 使用生成的代码删除数据

使用这个强类型对象模型删除记录也很简单。强类型`DataTable`的自动生成的`FindBy`*XXXX*`()`方法（其中*XXXX*是主键列的名称）使用主键返回正确的（强类型）`DataRow`。这是另一个辅助方法，用于删除你刚刚创建的两条记录：


```csharp
private static void RemoveRecords(
  AutoLotDataSet.InventoryDataTable table, InventoryTableAdapter adapter)
{
  try
  {
    AutoLotDataSet.InventoryRow rowToDelete = table.FindByCarId(1);
    adapter.Delete(rowToDelete.CarId, rowToDelete.Make, rowToDelete.Color,
      rowToDelete.PetName);
    rowToDelete = table.FindByCarId(2);
    adapter.Delete(rowToDelete.CarId, rowToDelete.Make, rowToDelete.Color,
    rowToDelete.PetName);
  }
  catch (Exception ex) 
  {
    WriteLine(ex.Message);
  }
}
```

如果你从 `Main()` 方法中调用此函数并重新打印表格，你会发现这两条测试记录不再显示。

![Image](img/image01664.jpeg) **注意** 如果你想让这个示例更灵活，可以使用 `Console` 类从用户那里收集数据。

## 使用生成的代码调用存储过程

让我们再看一个使用强类型对象模型的示例。在这个示例中，你将创建一个最终方法，用于调用 `GetPetName` 存储过程。当创建 `AutoLot` 数据库的数据适配器时，会生成一个名为 `QueriesTableAdapter` 的特殊类，顾名思义，它封装了在关系数据库中调用存储过程的过程。当从 `Main()` 中调用时，这个最终的辅助函数会显示指定汽车的名称：

```csharp
public static void CallStoredProc()
{
  try
  {
    var queriesTableAdapter = new QueriesTableAdapter();
    Write("输入要查找的汽车 ID：");
    string carID = ReadLine() ?? "0";
    string carName = "";
    queriesTableAdapter.GetPetName(int.Parse(carID), ref carName);
    WriteLine($"汽车 ID {carID} 的名称为 {carName}");
  }
  catch(Exception ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

至此，你已经了解了如何使用强类型数据库类型，并将它们打包到一个专用的类库中。你可以探索这个对象模型的更多方面，但如果你感兴趣，现在正是深入研究的最佳时机。为了结束本章，你将学习如何将 LINQ 查询应用于 ADO.NET `DataSet` 对象。

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 22 章` 子目录中找到 `StronglyTypedDataSetConsoleClient` 项目。

# 使用 LINQ to DataSet 编程

你在本章中已经看到，可以通过三种不同的方式操作 `DataSet` 中的数据：

* 使用 `Tables`、`Rows` 和 `Columns` 集合
* 使用数据表读取器
* 使用强类型数据类

当你使用 `DataSet` 和 `DataTable` 类型的各种索引器时，你可以以一种直接但松散类型的方式与包含的数据进行交互。回想一下，这种方法要求你将数据视为一个表格状的单元格块，如下例所示：

```csharp
static void PrintDataWithIndxers(DataTable dt)
{
  // 打印 DataTable。
  for (int curRow = 0; curRow < dt.Rows.Count; curRow++)
  {
    for (int curCol = 0; curCol < dt.Columns.Count; curCol++)
    {
      Write(dt.Rows[curRow]curCol + "\t");
    }
    WriteLine();
  }
}
```

`DataTable` 类型的 `CreateDataReader()` 方法提供了第二种方法，你可以将 `DataSet` 中的数据视为一组线性行，以顺序方式进行处理。这允许你将已连接的数据读取器编程模型应用于断开的 `DataSet`。

```csharp
static void PrintDataWithDataTableReader(DataTable dt)
{
  // 获取 DataTableReader 类型。
  DataTableReader dtReader = dt.CreateDataReader();
  while (dtReader.Read())
  {
    for (int i = 0; i < dtReader.FieldCount; i++)
    {
      Write($"{dtReader.GetValue(i)}\t");
    }
    WriteLine();
  }
  dtReader.Close();
}
```

最后，你可以使用强类型 `DataSet` 来生成一个代码库，该代码库允许你使用映射到关系数据库中列名的属性与对象中的数据进行交互。使用强类型对象允许你编写如下代码：

```csharp
static void AddRowWithTypedDataSet()
{
  InventoryTableAdapter invDA = new InventoryTableAdapter();
  AutoLotDataSet.InventoryDataTable inv = invDA.GetData();
  inv.AddInventoryRow("Ford", "Yellow", "Sal");
  invDA.Update(inv);
}
```

虽然所有这些方法都有其适用场景，但 LINQ to DataSet API 提供了另一种使用 LINQ 查询表达式操作 `DataSet` 数据的选项。

![Image **注意** 你使用 LINQ to DataSet API 仅将 LINQ 查询应用于数据适配器返回的 `DataSet` 对象，但这与直接将 LINQ 查询应用于数据库引擎无关。第 23 章 将向你介绍 ADO.NET 实体框架，它提供了一种将 SQL 查询表示为 LINQ 查询的方法。

开箱即用，ADO.NET `DataSet`（以及相关类型，如 `DataTable` 和 `DataView`）不具备成为 LINQ 查询直接目标所必需的基础设施。例如，以下方法（使用 `AutoLotDisconnectedLayer` 命名空间中的类型）会导致编译时错误：

```csharp
static void LinqOverDataTable()
{
  // 获取数据的 DataTable。
  InventoryDALDC dal = new InventoryDALDC(
    @"Data Source=(local)\SQLEXPRESS2014;Initial Catalog=AutoLot;Integrated Security=True");
  DataTable data = dal.GetAllInventory();
  // 将 LINQ 查询应用于 DataSet？
  var moreData = from c in data where (int)c["CarID"] > 5 select c;
}
```

如果你尝试编译 `LinqOverDataTable()` 方法，编译器会告诉你 `DataTable` 类型提供了*查询模式实现*。类似于将 LINQ 查询应用于未实现 `IEnumerable<T>` 的对象的过程，ADO.NET 对象必须转换为兼容的类型。了解如何做到这一点需要检查 `System.Data.DataSetExtensions.dll` 中的类型。

## DataSet 扩展库的作用

`System.Data.DataSetExtensions.dll` 程序集（默认情况下，所有 Visual Studio 项目都会引用它）通过一些新类型增强了 `System.Data` 命名空间（参见图 22-28）。

![9781484213339_Fig22-28.jpg](img/image01834.jpeg)

图 22-28. `System.Data.DataSetExtensions.dll` 程序集

到目前为止，最有用的两种类型是 `DataTableExtensions` 和 `DataRowExtensions`。这些类通过使用一组扩展方法（参见第 12 章）扩展了 `DataTable` 和 `DataRow` 的功能。另一个关键类是 `TypedTableBaseExtensions`，它定义了可以应用于强类型 `DataSet` 对象的扩展方法，以使内部的 `DataTable` 对象支持 LINQ。`System.Data.DataSetExtensions.dll` 程序集中的其余成员都是纯基础设施，不应直接在代码库中使用。

## 获取 LINQ 兼容的 DataTable

现在让我们看看如何使用 `DataSet` 扩展。假设你有一个名为 `LinqToDataSetApp` 的新 C# 控制台应用程序项目。添加对最新版本 (`3.0.0.0`) 的 `AutoLotDAL.dll` 程序集的引用，并使用以下逻辑更新你的初始代码文件：

```csharp
using System;
...

// 强类型数据容器的位置。
using AutoLotDAL3.DataSets;

// 强类型数据适配器的位置。
using AutoLotDAL3.DataSets.AutoLotDataSetTableAdapters;
using static System.Console;

namespace LinqToDataSetApp
{
  class Program
  {
    static void Main(string[] args)
    {
      WriteLine("***** 对 DataSet 使用 LINQ *****\n");

      // 获取包含 AutoLot 数据库当前库存的强类型 DataTable。
      AutoLotDataSet dal = new AutoLotDataSet();
      InventoryTableAdapter tableAdapter = new InventoryTableAdapter();
      AutoLotDataSet.InventoryDataTable data = tableAdapter.GetData();

      // 在此处调用后续方法！
      ReadLine();
    }
  }
}
```


# ADO.NET 第二部分：离线层

当你想要将 ADO.NET 的 `DataTable`（包括强类型的 `DataTable`）转换为兼容 LINQ 的对象时，必须调用由 `DataTableExtensions` 类型定义的 `AsEnumerable()` 扩展方法。该方法会返回一个 `EnumerableRowCollection` 对象，其中包含一组 `DataRow`。

然后，你可以使用 `EnumerableRowCollection` 类型，通过基本的 `DataRow` 语法（例如索引器语法）对每一行进行操作。请参考以下 `Program` 类的新方法，它接收一个强类型的 `DataTable`，获取数据的可枚举副本，并打印出每个 `CarID` 值：

```
static void PrintAllCarIDs(DataTable data)
{
  // 获取 DataTable 的可枚举版本。
  EnumerableRowCollection enumData = data.AsEnumerable();

  // 打印汽车 ID 值。
  foreach (DataRow r in enumData)
  {
    WriteLine($"Car ID = {r["CarID"]}");
  }
}
```

此时，你尚未应用 LINQ 查询；但关键在于，`enumData` 对象现在可以作为 LINQ 查询表达式的目标。再次注意，`EnumerableRowCollection` 包含一组 `DataRow` 对象，因为你正在对每个子对象应用类型索引器来打印 `CarID` 列的值。

在大多数情况下，你无需声明 `EnumerableRowCollection` 类型的变量来保存 `AsEnumerable()` 的返回值。相反，你可以直接在查询表达式内部调用此方法。以下是 `Program` 类中一个更有趣的方法，它从 `DataTable` 中所有颜色为黑色的条目（如果你的 `Inventory` 表中没有黑色汽车，请根据需要更新此 LINQ 查询）获取 `CarID + Makes` 的投影：

```
static void ShowRedCars(DataTable data)
{
  // 投影一个新的结果集，包含
  // 颜色为红色的行的 ID/颜色。
  var cars = from car in data.AsEnumerable()
             where
               (string)car["Color"] == "Black"
             select new
             {
               ID = (int)car["CarID"],
               Make = (string)car["Make"]
             };
  WriteLine("以下是我们的红色汽车库存：");
  foreach (var item in cars)
  {
    WriteLine($"-> CarID = {item.ID} 是 {item.Make}");
  }
}
```

## `DataRowExtensions.Field<T>()` 扩展方法的作用

当前 LINQ 查询表达式的一个不良方面是，你使用了大量的强制转换操作和 `DataRow` 索引器来收集结果集，如果尝试转换为不兼容的数据类型，这可能会导致运行时异常。为了在查询中注入一些强类型，你可以使用 `DataRow` 类型的 `Field<T>()` 扩展方法。这样做可以增加查询的类型安全性，因为数据类型的兼容性会在编译时进行检查。请参考以下更新：

```
var cars = from car in data.AsEnumerable()
  where
    car.Field<string>("Color") == "Black"
  select new
  {
    ID = car.Field<int>("CarID"),
    Make = car.Field<string>("Make")
  };
```

在这种情况下，你可以调用 `Field<T>()` 并指定一个类型参数来表示列的基础数据类型。作为此方法的参数，你传入列名本身。鉴于额外的编译时检查，在处理 `EnumerableRowCollection` 的角色时，你应该将使用 `Field<T>()`（而不是 `DataRow` 索引器）视为最佳实践。

除了调用 `AsEnumerable()` 方法之外，LINQ 查询的整体格式与你已在第 13 章中看到的完全相同。因此，没有必要在此重复各种 LINQ 运算符的细节。如果你想查看更多示例，可以在 .NET Framework 4.5 SDK 文档中查找主题“LINQ to DataSet 示例”。

## 从 LINQ 查询填充新的 `DataTable`

也可以基于 LINQ 查询的结果轻松填充新 `DataTable` 的数据，前提是你*没有*使用投影。当你有一个结果集，其基础类型可以表示为 `IEnumerable<T>` 时，你可以对结果调用 `CopyToDataTable<T>()` 扩展方法，如下例所示：

```
static void BuildDataTableFromQuery(DataTable data)
{
  var cars = from car in data.AsEnumerable()
             where car.Field<int>("CarID") > 5
             select car;

  // 使用此结果集构建一个新的 DataTable。
  DataTable newTable = cars.CopyToDataTable();

  // 打印 DataTable。
  for (int curRow = 0; curRow < newTable.Rows.Count; curRow++)
  {
    for (int curCol = 0; curCol < newTable.Columns.Count; curCol++)
    {
      Write(newTable.Rows[curRow][curCol].ToString().Trim() + "\t");
    }
    WriteLine();
  }
}
```

![Image](img/image01664.jpeg) **注意** 也可以使用 `AsDataView<T>()` 扩展方法将 LINQ 查询转换为 `DataView` 类型。

当你希望将 LINQ 查询的结果用作数据绑定操作的源时，你可能会发现此技术很有帮助。回想一下，Windows Forms 的 `DataGridView`（以及 ASP.NET 或 WPF 的网格控件）支持一个名为 `DataSource` 的属性。你可以按如下方式将 LINQ 结果绑定到网格：

```
// 假设 myDataGrid 是一个基于 GUI 的网格对象。
myDataGrid.DataSource = (from car in data.AsEnumerable()
             where car.Field<int>("CarID") > 5
             select car).CopyToDataTable();
```

至此，我们对 ADO.NET 离线层的探讨就结束了。使用 API 的这一方面，你可以从关系数据库中获取数据，处理数据，然后返回数据进行处理，同时使数据库连接保持打开状态的时间尽可能短。

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 22 章` 子目录中找到 `LinqToDataSetApp` 示例。

## 总结

本章深入探讨了 ADO.NET 离线层的细节。如你所见，离线层的核心是 `DataSet`。此类型是任意数量的表以及任意数量的可选相互关系、约束和表达式的内存表示。在本地表上建立关系的美妙之处在于，你可以在与远程数据存储断开连接时以编程方式在它们之间导航。

你还学习了本章中数据适配器类型的作用。使用此类型（以及相关的 `SelectCommand`、`InsertCommand`、`UpdateCommand` 和 `DeleteCommand` 属性），适配器可以解决 `DataSet` 中的更改与原始数据存储之间的冲突。你还学习了如何使用蛮力手动方法以及通常由 Visual Studio 的 Dataset Designer 工具生成的强类型对象来导航 `DataSet` 的对象模型。

最后，你了解了名为 LINQ to DataSet 的 LINQ 技术集的一个方面。这允许你获取 `DataSet` 的可查询副本，该副本可以接收格式良好的 LINQ 查询。

# 第 23 章

![image](img/image01666.jpeg)

# ADO.NET 第三部分：实体框架

前两章研究了基本的 ADO.NET 编程模型——具体来说是连接层和离线层。自平台初始发布以来，这些方法使 .NET 程序员能够（以相对直接的方式）处理关系数据。然而，微软在 .NET 3.5 Service Pack 1 中引入了 ADO.NET API 的一个新组件，称为*实体框架*（或简称为 *EF*）。



![Image](img/image01664.jpeg) **注意** 尽管首个版本饱受批评，但微软的 EF 团队一直在努力发布新版本。在撰写本文时，Visual Studio 2015 附带的是 6.1.3 版本，该版本在功能和性能上相较早期版本均有大幅提升。Entity Framework 7 仍处于早期测试阶段（同样，在撰写本文时）。我决定在本书中专注于 EF 6.*x*，因为 EF 7 存在太多问题。

EF 的总体目标是让你能够使用直接映射到应用程序中业务对象（或领域对象）的对象模型，与关系数据库中的数据进行交互。例如，你可以对一组强类型对象（称为*实体*）进行操作，而不是将一批数据视为行和列的集合。这些实体本身也原生支持 LINQ，你可以使用在第 12 章中学到的相同 LINQ 语法对它们进行查询。EF 运行时引擎会代表你将你的 LINQ 查询转换为适当的 SQL 查询。

本章将向你介绍如何使用 Entity Framework 进行数据访问。你将学习如何创建领域模型、将模型类映射到数据库，以及 `DbContext` 类的作用。你还将了解导航属性、事务和并发检查。

完成本章后，你将拥有 `AutoLotDAL.dll` 的最终版本。在本书后续学习 Windows Presentation Foundation (WPF)、ASP.NET WebForms 和 ASP.NET MVC 时，你将使用此版本的 `AutoLotDAL.dll`。

![Image](img/image01664.jpeg) **注意** 所有版本的 Entity Framework（包括 EF 6.*x* 及更早版本）都支持使用实体设计器创建实体数据模型 XML (EDMX) 文件。从 4.1 版本开始，EF 增加了对使用称为 Code First 技术的普通旧 CLR 对象 (POCO) 的支持。EF 7 将仅支持 Code First 范式，放弃所有设计器支持。因此，本章将重点介绍 Code First。

## 理解 Entity Framework 的角色

第 21 章和第 22 章中讨论的 ADO.NET 连接层和断开连接层，为你提供了一种通过连接、命令、数据读取器、数据适配器和 `DataSet` 对象来选择、插入、更新和删除数据的框架。虽然这很好，但 ADO.NET 的这些方面迫使你以一种与物理数据库模式紧密耦合的方式来处理获取的数据。例如，回想一下，当你使用连接层时，通常通过向数据读取器指定列名来遍历每条记录。另一方面，如果你选择使用断开连接层，你会发现自己需要遍历 `DataSet` 容器中 `DataTable` 对象的行和列集合。

如果你将断开连接层与强类型 `DataSet`/数据适配器结合使用，最终会得到一个提供一些有用好处的编程抽象。首先，强类型 `DataSet` 类使用类属性公开表数据。其次，强类型表适配器支持封装底层 SQL 语句构建的方法。回想一下第 22 章中的以下 `AddRecords()` 方法：

```
public static void AddRecords(AutoLotDataSet.InventoryDataTable table,
                              InventoryTableAdapter adapter)
{
  // 从表中获取一个新的强类型行。
  AutoLotDataSet.InventoryRow newRow = table.NewInventoryRow();

// 用一些示例数据填充行。
  newRow.Color = "Purple";
  newRow.Make = "BMW";
  newRow.PetName = "Saku";

// 插入新行。
  table.AddInventoryRow(newRow);

// 使用重载的 Add 方法再添加一行。
  table .AddInventoryRow("Yugo", "Green", "Zippy");

// 更新数据库。
  adapter.Update(table);
}
```

当你将断开连接层与 LINQ to DataSet 结合使用时，情况会变得更好。在该示例中，你将 LINQ 查询应用于内存中的数据以获得新的结果集。然后，你可以选择将其映射到一个独立的对象，例如新的 `DataTable`、`List<T>`、`Dictionary<K,V>` 或数据数组，如下所示：

```
static void BuildDataTableFromQuery(DataTable data)
{
  var cars = from car in data.AsEnumerable()
             where car.Field<int>("CarID") > 5 select car;

// 使用此结果集构建一个新的 DataTable。
  DataTable newTable = cars.CopyToDataTable();

// 处理 DataTable...
}
```

虽然 LINQ to DataSet 很有用，但你需要记住，LINQ 查询的目标是*从数据库返回的数据*，而不是数据库引擎本身。这意味着你将所有数据从数据库拉取到客户端，*然后*使用 LINQ 获取子集或转换数据。理想情况下，你可以构建一个直接发送到数据库引擎进行处理的 LINQ 查询，并返回一些强类型数据（这正是 ADO.NET Entity Framework 让你实现的目标）。

当你使用 ADO.NET 的连接层或断开连接层时，必须始终注意后端数据库的物理结构。你必须知道每个数据表的模式，编写可能很复杂的 SQL 查询来与该数据表交互，等等。这可能会迫使你编写相当冗长的 C# 代码，因为 C# 本身并不直接使用数据库模式的语言。

更糟糕的是，物理数据库的构建方式（由你友好的 DBA 完成）完全侧重于数据库结构，例如外键、视图和存储过程。随着 DBA 努力考虑安全性和可扩展性，由你友好的 DBA 构建的数据库可能会变得相当复杂。这也使得你必须编写的用于与数据存储交互的 C# 代码变得更加复杂。

ADO.NET Entity Framework (EF) 是一种编程模型，旨在缩小数据库结构与面向对象编程结构之间的差距。使用 EF，你可以与关系数据库交互，而无需看到一行 SQL 代码（如果你愿意的话）。相反，当你将 LINQ 查询应用于强类型类时，EF 运行时会代表你生成适当的 SQL 语句。

![Image](img/image01664.jpeg) **注意** *LINQ to Entities* 是描述将 LINQ 查询应用于 ADO.NET EF 实体对象的行为的术语。

另一种可能的方法（不是通过查找行、更新行、然后将行与一批 SQL 查询一起发送回数据库进行处理来更新数据库数据），你可以简单地更改对象的属性并保存其状态。同样，EF 运行时会自动更新数据库。

就微软而言，ADO.NET Entity Framework 只是数据访问 API 的另一种方法，并不打算完全取代直接从 C# 代码使用 ADO.NET。然而，一旦你花一些时间使用 EF，你可能会很快发现自己更喜欢这种丰富的对象模型，而不是更原始的 SQL 查询和行/列集合世界。

尽管如此，在你的 .NET 项目中，你很可能会发现这三种方法都有用武之地；在某些情况下，EF 模型可能会使你的代码库复杂化。例如，如果你要构建一个只需要与单个数据库表通信的内部应用程序，你可能更愿意使用连接层来调用一批相关的存储过程。较大的应用程序尤其可以从 EF 中受益，特别是如果开发团队熟悉使用 LINQ。与任何新技术一样，你需要确定 ADO.NET EF 如何（以及何时）适合手头的任务。



![Image](img/image01664.jpeg) **注意** 你可能还记得 .NET 3.5 引入的一个名为 LINQ to SQL 的数据库编程 API。该 API 在概念上（以及在编程结构上）与 ADO.NET EF 非常接近。LINQ to SQL 目前处于维护模式，这意味着它只会接收关键的错误修复。如果你有使用 LINQ to SQL 的应用程序，请注意微软的官方政策是，在软件“生命周期结束”后至少提供十年的支持。因此，虽然它不会被软件守护者从你的机器上移除，但雷德蒙德那些友善人士的官方建议是，你应该将精力投入到 EF 上，而不是 LINQ to SQL。他们确实是这样做的。

### 实体的作用

前面提到的强类型类被称为*实体*。实体是物理数据库的概念模型，它映射到你的业务领域。从形式上讲，这个模型被称为*实体数据模型 (EDM)*。EDM 是一组客户端类，通过实体框架的约定和配置映射到物理数据库。你应该理解，实体不必直接映射到数据库架构（就命名约定而言）。你可以自由地根据需要重构实体类，EF 运行时会把你独特的名称映射到正确的数据库架构。

![Image](img/image01664.jpeg) **注意** 在 Code First 的世界里，大多数人将 POCO 类称为*模型*，并将这些类的集合称为*模型*。当模型类用数据存储中的数据实例化时，它们被称为*实体*。实际上，这些术语几乎可以互换使用。

例如，你可能还记得你使用 图 23-1 所示的数据库架构在 `AutoLot` 数据库中创建了简单的 `Inventory` 表。

![9781484213339_Fig23-01.jpg](img/image01835.jpeg)

图 23-1. AutoLot 数据库的 Inventory 表结构

如果你要为 `AutoLot` 数据库的 `Inventory` 表创建模型（稍后你将看到如何操作），该类默认会被称为 `Inventory`。但是，你可以将这个类重命名为 `Car`，并定义你选择的唯一命名的属性，这些属性将映射到 `Inventory` 表的列。这种松散耦合意味着你可以塑造实体，使其紧密地模拟你的业务领域。图 23-2 展示了这样一个实体类。

![9781484213339_Fig23-02.jpg](img/image01836.jpeg)

图 23-2. Car 模型是对 Inventory 架构的客户端重塑

![Image](img/image01664.jpeg) **注意** 在许多情况下，模型类将与相关的数据库表同名。但是，请记住，你始终可以重塑模型以匹配你的业务情况。

稍后你将构建一个完整的 EF 示例。不过，现在请考虑以下 `Program` 类，它使用 `Car` 模型类（以及一个名为 `AutoLotEntities` 的相关上下文类）向 `AutoLot` 的 `Inventory` 表添加新行。`AutoLotEntities` 上下文类派生自 `DbContext`。这个类的工作是代表你与物理数据库通信（你很快就会了解更多细节）。

```
class Program
{
  static void Main(string[] args)
  {
    // 连接字符串自动从配置文件中读取。
    using (AutoLotEntities context = new AutoLotEntities())
    {
        // 使用我们的模型向 Inventory 表添加一条新记录。
    context.Cars.Add(new Car() { ColorOfCar = "Black",
                                       MakeOfCar = "Pinto",
                                       NicknameOfCar = "Pete" });
    context.SaveChanges();
    }
  }
}
```

EF 运行时的职责是获取 `Inventory` 表的客户端表示（此处是一个名为 `Car` 的类），并将其映射回 `Inventory` 表的正确列。请注意，你看不到任何 SQL INSERT 语句的痕迹。你只需向上下文对象中恰如其分地命名为 `Cars` 的属性所维护的集合添加一个新的 `Car` 对象，然后保存更改。果然，如果你使用 Visual Studio 的服务器资源管理器查看表数据，你会看到一条新记录（参见 图 23-3）。

![9781484213339_Fig23-03.jpg](img/image01837.jpeg)

图 23-3. 保存上下文的结果

前面的示例中没有任何魔法。在幕后，建立了与数据库的连接，生成了正确的 SQL 语句，等等。EF 的好处在于这些细节都由它为你处理。现在让我们看看使这成为可能的 EF 核心服务。

## 实体框架的构建块

EF API 构建在你已经在之前两章中研究过的现有 ADO.NET 基础设施之上。与任何 ADO.NET 交互一样，实体框架使用 ADO.NET 数据提供程序与数据存储进行通信。但是，数据提供程序必须更新以支持一组新的服务，然后才能与 EF API 交互。正如你所料，Microsoft SQL Server 数据提供程序已经更新了必要的基础设施，这在引用 `System.Data.Entity.dll` 程序集时会得到考虑。

![Image](img/image01664.jpeg) **注意** 许多第三方数据库（例如 Oracle 和 MySQL）都提供了支持 EF 的数据提供程序。请咨询你的数据库供应商以获取详细信息，或登录 `https://msdn.microsoft.com/en-us/library/dd363565.aspx` 查看已知的 ADO.NET 数据提供程序列表。EF 构建在 ADO.NET 数据提供程序模型之上，并且可以与任何存在数据提供程序的数据源一起工作。

除了向 Microsoft SQL Server 数据提供程序添加必要的位之外，`System.Data.Entity.dll` 程序集还包含各种命名空间，这些命名空间负责 EF 服务本身。目前需要关注的 EF API 的两个关键部分是 `DbContext` 类和派生的特定于模型的上下文。

### DbContext 类的作用

`DbContext` 类代表了工作单元和仓储模式的组合，可用于从数据库查询并将更改分组在一起，作为一个工作单元写回。`DbContext` 为子类提供了许多核心服务，包括保存所有更改（这会导致数据库更新）、调整连接字符串、删除对象、调用存储过程以及处理其他基本细节。*表 23-1* 显示了 `DbContext` 的一些常用成员。

表 23-1. DbContext 的常用成员

| `DbContext` 的成员 | 含义 |
| --- | --- |
| `DbContext` | 派生上下文类默认使用的构造函数。字符串参数是数据库名称或存储在 `*.config` 文件中的连接字符串。 |
| `Entry Entry<TEntity>` | 检索 `System.Data.Entity.Infrastructure.DbEntityEntry` 对象，该对象提供对信息的访问以及在实体上执行操作的能力。 |
| `GetValidationErrors` | 验证跟踪的条目并返回 `System.Data.Entity.Validation.DbEntityValidationResults` 的集合。 |
| `SaveChanges SaveChangesAsync` | 保存此上下文中所做的所有更改到数据库。返回受影响的实体数量。 |
| `Configuration` | 提供对上下文配置属性的访问。 |
| `Database` | 提供用于创建/删除/检查底层数据库的机制，对底层数据存储执行存储过程和原始 SQL 语句，并公开事务功能。 |



`DbContext` 也实现了 `IObjectContextAdapter`，因此 `ObjectContext` 类中的任何可用功能也同样可用。虽然 `DbContext` 能满足你的大部分需求，但有两个事件会非常有用，正如你将在本章后面看到的那样。表 23-2 列出了这些事件。

表 23-2. `DbContext` 中的事件

| `DbContext` 的事件 | 含义 |
| --- | --- |
| `ObjectMaterialized` | 当从数据存储区创建新的实体对象作为查询或加载操作的一部分时触发 |
| `SavingChanges` | 当更改正在保存到数据存储区但数据尚未持久化时发生 |

## 派生上下文类的作用

如前所述，`DbContext` 类在使用 EF Code First 时提供了核心功能。在你的项目中，你将创建一个从 `DbContext` 派生的类，用于你的特定领域。在构造函数中，你需要将此上下文类的连接字符串名称传递给基类，如下所示：

```
public class AutoLotEntities : DbContext
{
  public AutoLotEntities() base("name=AutoLotConnection")
  {
  }
  protected override void Dispose(bool disposing)
  {
  }
}
```

## `DbSet<T>` 的作用

要向上下文中添加表，你需要为对象模型中的每个表添加一个 `DbSet<T>`。为了启用延迟加载，上下文中的属性需要是虚拟的，如下所示：

```
public virtual DbSet<CreditRisk> CreditRisks { get; set; }
public virtual DbSet<Customer> Customers { get; set; }
public virtual DbSet<Inventory> Inventory { get; set; }
public virtual DbSet<Order> Orders { get; set; }
```

每个 `DbSet<T>` 都为每个集合提供了一系列核心服务，例如在表示的表中创建、删除和查找记录。表 23-3 描述了 `DbSet<T>` 类的一些核心成员。

表 23-3. `DbSet<T>` 的常见成员

| `DbSet<T>` 的成员 | 含义 |
| --- | --- |
| `Add` `AddRange` | 允许你向集合中插入一个新对象（或一系列对象）。它们将被标记为 `Added` 状态，并在对 `DbContext` 调用 `SaveChanges`（或 `SaveChangesAsync`）时插入到数据库中。 |
| `Attach` | 将一个对象与 `DbContext` 关联。这通常用于像 ASP.NET/MVC 这样的断开连接应用程序中。 |
| `Create` `Create<T>` | 创建指定实体类型的新实例。 |
| `Find` `FindAsync` | 通过主键查找数据行，并返回表示该行的对象。 |
| `Remove` `RemoveRange` | 标记一个对象（或一系列对象）以供删除。 |
| `SqlQuery` | 创建一个原始 SQL 查询，该查询将返回此集合中的实体。 |

一旦你深入到对象上下文的正确属性中，就可以调用 `DbSet<T>` 的任何成员。再次考虑本章开头几页中显示的示例代码：

```
using (AutoLotEntities context = new AutoLotEntities())
{
  // 使用我们的实体向 Inventory 表添加一条新记录。
  context.Cars.Add(new Car() { ColorOfCar = "Black",
                                     MakeOfCar = "Pinto",
                                     NicknameOfCar = "Pete" });
  context.SaveChanges();
}
```

这里，`AutoLotEntities` 是一个派生的 `Context`。`Cars` 属性使你可以访问 `DbSet<Car>` 变量。你使用此引用来插入一个新的 `Car` 实体对象，并告诉 `DbContext` 将所有更改保存到数据库。

`DbSet<T>` 通常是 LINQ to Entities 查询的目标；因此，`DbSet<T>` 支持你在第 12 章中学到的相同扩展方法，例如 `ForEach()`、`Select()` 和 `All()`。此外，`DbSet<T>` 从其直接父类 `DbQuery<T>` 获得了大量功能，`DbQuery<T>` 是一个表示强类型 LINQ（或 Entity SQL）查询的类。

## 空 Code First 模型或从数据库生成 Code First

在构建第一个 Entity Framework 示例之前，还有一点需要讨论。你可以从头开始构建 Entity Framework 数据模型，也可以从现有数据库进行逆向工程（就像使用 Entity Framework 设计器一样）。在接下来的章节中，你将研究这两种方法。

## 事务支持

所有版本的 EF 都将每次对 `SaveChanges`/`SaveChangesAsync` 的调用包装在一个事务中。这些自动事务的隔离级别与数据库的默认隔离级别相同（对于 SQL Server 来说是 READ COMMITTED）。如果需要，你可以在 EF 的事务支持中添加更多控制。有关更多信息，请参阅 `https://msdn.microsoft.com/en-us/data/dn456843.aspx`。

![Image](img/image01664.jpeg) **注意** 虽然本书未涉及，但现在使用 `DbContext` 数据库对象的 `ExecuteSqlCommand()` 方法执行 SQL 语句已被包装在一个隐式事务中。这是 EF 版本 6 中的新特性。

## 实体状态

`DbContext` 会自动跟踪其上下文中任何对象的状态。在前面的示例中，在 `using` 语句内部，对数据的任何更改都将被跟踪，并在对 `AutoLotEntities` 类调用 `SaveChanges` 时保存。表 23-4 列出了对象状态的可能值。

表 23-4. 实体状态枚举值

| 值 | 含义 |
| --- | --- |
| `Detached` | 对象存在但未被跟踪。实体在创建后、添加到对象上下文之前立即处于此状态。 |
| `Unchanged` | 自对象附加到上下文或自上次调用 `SaveChanges()` 方法以来，该对象未被修改。 |
| `Added` | 对象是新的，已添加到对象上下文，并且尚未调用 `SaveChanges()` 方法。 |
| `Deleted` | 对象已从对象上下文中删除，但尚未从数据存储区中移除。 |
| `Modified` | 对象上的一个标量属性已被修改，并且尚未调用 `SaveChanges()` 方法。 |

如果你需要检查对象的状态，请使用以下代码：

```
EntityState state = context.Entry(entity).State;
```

你通常不需要担心对象的状态。但是，在删除对象的情况下，你可以将对象的状态设置为 `EntityState.Deleted` 并节省一次到数据库的往返。你将在本章后面执行此操作。

## 从现有数据库生成 Code First

现在你已经从高层次上更好地理解了 ADO.NET Entity Framework 是什么以及它是如何工作的，是时候看看你的第一个完整示例了。你将构建一个简单的控制台应用程序，该应用程序使用 Code First 从现有数据库创建模型类，这些模型类表示你在第 21 章和第 22 章中构建的现有 `AutoLot` 数据库。你将在控制台应用程序中编写执行典型创建、读取、更新和删除（CRUD）操作的代码，然后你将查看为你构建的所有内容。

### 生成模型

首先创建一个名为 `AutoLotConsoleApp` 的新控制台应用程序项目。通过项目 ![image](img/image01665.jpeg) 新建文件夹菜单选项向项目添加一个文件夹，并将其命名为 `EF`。选择新的 `EF` 文件夹，然后选择项目 ![image](img/image01665.jpeg) 添加新项（确保突出显示“数据”节点）以插入一个名为 `AutoLotEntities` 的新 ADO.NET 实体数据模型项（如图 23-4 所示）。

![9781484213339_Fig23-04.jpg](img/image01838.jpeg)

图 23-4. 插入一个新的 ADO.NET EDM 项目项



点击 **Add** 按钮启动实体模型数据向导。向导的第一步允许你选择使用实体框架设计器（从现有数据库或创建空设计器）或使用 Code First（从现有数据库或创建空 `DbContext`）生成 EDM 的选项。选择“Code First from database”选项，然后点击 **Next** 按钮（参见图 23-5）。

![9781484213339_Fig23-05.jpg](img/image01839.jpeg)

图 23-5. 从现有数据库生成 EDM

你可以在向导的第二步选择数据库。如果你已经在 Visual Studio 服务器资源管理器中建立了与数据库的连接，你会在下拉组合框中看到它。如果没有，你可以点击 **New Connection** 按钮。无论哪种方式，选择你的 `AutoLot` 数据库，然后确保将连接字符串数据保存在（自动生成的）`App.config` 文件中（参见图 23-6），并将名称更改为 `AutoLotConnection`。

![9781484213339_Fig23-06.jpg](img/image01840.jpeg)

图 23-6. 选择用于生成模型的数据库

在点击 **Next** 按钮之前，花点时间检查一下连接字符串的格式。

```
Data source= .\SQLEXPRESS2014;Initial Catalog=AutoLot;Integrated Security=True;MultipleActiveResultSets=true;App=EntityFramework
```

这与你在第 21 章和第 22 章中使用的格式非常相似，只是增加了 `App=EntityFramework` 名称-值对。`App` 是应用程序名称的缩写，在排查 SQL Server 问题时可以使用。

在向导的最后一步，你可以从数据库中选择要用于生成 EDM 的项目。选择所有应用程序表，确保不要选择 `sysdiagrams`（如果它存在于你的数据库中）。对话框将类似于图 23-7。

![9781484213339_Fig23-07.jpg](img/image01841.jpeg)

图 23-7. 选择数据库项目

现在，点击 **Finish** 按钮生成你的 EDM 数据。

## 它做了什么？

完成向导后，你会在项目中看到几个新类：每个在向导中选择的表对应一个类，以及另一个名为 `AutoLotEntities` 的类（与你在向导第一步中输入的名称相同）。默认情况下，实体的名称将基于原始数据库对象名称；但是，请记住，概念模型中实体的名称可以是任何你选择的内容。你可以通过使用称为*数据注解*的特殊 .NET 属性来更改实体名称以及实体的属性名称。你将使用数据注解对模型进行一些修改。

![Image](img/image01664.jpeg) **注意** Fluent API 是另一种配置模型类和属性以映射到数据库的方式。使用数据注解可以做的所有事情，也可以通过 Fluent API 使用代码来完成。由于篇幅和时间限制，本章将重点介绍数据注解，仅简要提及 Fluent API。

打开 `Inventory` 类。你首先会注意到一系列装饰该类及其属性的属性。这些被称为*数据注解*，它们指示 EF 如何在生成数据库时构建表和属性。它们还指示 EF 如何将数据库中的数据映射到模型类。在类级别，`Table` 属性指定该类映射到的表。在属性级别，使用了两个属性。你首先看到的是 `Key` 属性。这指定了表的主键。另一个使用的属性是 `StringLength`，它在为字段生成 DDL 时指定字符串长度。该属性也用于验证，你将在后续章节中看到。

![Image](img/image01664.jpeg) **注意** 还有两个 `SuppressMessage` 属性。这指示静态分析器（如 FXCop 和新的 Roslyn 代码分析器）关闭构造函数中列出的特定规则。

```
[Table("Inventory")]
public partial class Inventory
{
  [System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Usage", "CA2214:DoNotCallOverridableMethodsInConstructors")]
  public Inventory()
  {
    Orders = new HashSet<Order>();
  }

  [Key]
  public int CarId { get; set; }

  [StringLength(50)]
  public string Make { get; set; }

  [StringLength(50)]
  public string Color { get; set; }

  [StringLength(50)]
  public string PetName { get; set; }

  [System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Usage", "CA2227:CollectionPropertiesShouldBeReadOnly")]
  public virtual ICollection<Order> Orders { get; set; }
}
```

你还可以看到 `Inventory` 类有一个 `Order` 对象的集合。这指定了 `Inventory` 和 `Order` 之间的一对多关系。在关系的另一端，`Order` 类指定了一个 `CarId` 属性和一个 `Car` 属性。

```
public partial class Order
{
  public int OrderId { get; set; }

  public int CustId { get; set; }

  public int CarId { get; set; }

  public virtual Customer Customer { get; set; }

  public virtual Inventory Inventory { get; set; }
}
```

接下来，打开 `AutoLotEntities` 类。这个类派生自 `DbContext`，并为你在向导中指定的每个表包含一个 `DbSet<TEntity>` 属性。它还重写了 `OnModelCreating()` 以使用 `FluentAPI` 来定义 `Customer` 和 `Orders` 之间以及 `Orders` 和 `Inventory` 之间的关系。

```
public partial class AutoLotEntities : DbContext
{
  public AutoLotEntities()
    : base("name=AutoLotConnection")
  {
  }

  public virtual DbSet<CreditRisk> CreditRisks { get; set; }
  public virtual DbSet<Customer> Customers { get; set; }
  public virtual DbSet<Inventory> Inventories { get; set; }
  public virtual DbSet<Order> Orders { get; set; }

  protected override void OnModelCreating(DbModelBuilder modelBuilder)
  {
    modelBuilder.Entity<Customer>()
      .HasMany(e => e.Orders)
      .WithRequired(e => e.Customer)
      .WillCascadeOnDelete(false);

    modelBuilder.Entity<Inventory>()
      .HasMany(e => e.Orders)
      .WithRequired(e => e.Inventory)
      .WillCascadeOnDelete(false);
  }
}
```

最后，打开 `App.config` 文件。你会看到一个名为 `entityFramework` 的新 `configSection`，以及由向导生成的连接字符串。大部分内容你可以忽略，但如果你更改了数据库，请注意唯一可能需要修改的是 `AutoLotConnection` 连接字符串的值（与你在向导中指定的名称相同）。

```
<configuration>
  <configSections>
    <!-- For more information on Entity Framework configuration, visit http://go.microsoft.com/fwlink/?LinkID=237468 -->
    <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6" />
  </startup>
  <entityFramework>
    <defaultConnectionFactory type="System.Data.Entity.Infrastructure.SqlConnectionFactory, EntityFramework" />
    <providers>
      <provider invariantName="System.Data.SqlClient" type="System.Data.Entity.SqlServer.SqlProviderServices, EntityFramework.SqlServer" />
    </providers>
  </entityFramework>
  <connectionStrings>
    <add name="AutoLotConnection" connectionString="data source=.\SQLEXPRESS2014;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
  </connectionStrings>
</configuration>
```

### 更改默认映射



如前所述，`[Table("Inventory")]` 特性指定该类映射到 `Inventory` 表。有了这个特性，你可以将类名改为任何你想要的名称。将类名（以及构造函数）改为 `Car`。除了 `Table` 特性，EF 还使用了 `Column` 特性。通过向 `PetName` 属性添加 `[Column("PetName")]` 特性，你可以将属性名改为 `CarNickName`。相关代码应如下所示：

```
[Table("Inventory")]
public partial class Car
{
  public Car()
  {
    Orders = new HashSet<Order>();
  }

[StringLength(50), Column("PetName")]
  public string CarNickName { get; set; }

//为简洁起见，省略了类的其余部分
}
```

如果你更改了名称但没有使用 Visual Studio 的重构功能，你的应用程序将无法编译。如果无法编译，请打开 `Order` 类，并将 `Inventory` 属性的类型和名称改为 `Car`。相关代码如下所示：

```
public partial class Order
{
  public virtual Car Car { get; set; }

//为简洁起见，省略了类的其余部分
}
```

最后需要修改的是 `AutoLotEntities` 类（除非你使用了 Visual Studio 2015 中可用的自动重构功能）。打开该文件，将两处出现的 `Inventory` 改为 `Car`，并将 `DbSet<Car>` 改为 `Cars`。更新后的代码如下所示：

```
public partial class AutoLotEntities : DbContext
{
  public AutoLotEntities()
    : base("name=AutoLotConnection")
  {
  }

// 为简洁起见，省略了其他代码

public virtual DbSet<Car> Cars { get; set; }

protected override void OnModelCreating(DbModelBuilder modelBuilder)
  {
    modelBuilder.Entity<Car>()
      .HasMany(e => e.Orders)
      .WithRequired(e => e.Car
      .WillCascadeOnDelete(false);

// 为简洁起见，省略了其他代码
  }
}
```

![Image](img/image01664.jpeg) **注意** EF 团队为 Visual Studio 发布了一套强大的工具（恰如其名：Entity Framework Power Tools）。这些工具提供了多种方式来绘制 EDM 图表以及实现其他功能。遗憾的是，在撰写本文时，它们尚不适用于 Visual Studio 2015。请关注 `https://visualstudiogallery.msdn.microsoft.com/72a60b14-1581-4b9b-89f2-846072eff19d/` 以获取更新。

### 添加到生成的模型类

所有设计器生成的类都已使用 `partial` 关键字声明，如果你还记得，这允许你在多个 C# 代码文件中实现一个类。这在处理 EF 编程模型时特别有用，因为这意味着你可以向实体类添加额外的方法，从而更好地为业务领域建模。

例如，你可以重写 `Car` 实体类的 `ToString()` 方法，以格式良好的 `string` 返回实体的状态。如果你将此方法添加到生成的类中，那么每次重新生成模型类时，你都有丢失该自定义代码的风险。相反，请在一个名为 `CarPartial.cs` 的新文件中定义以下分部类声明。新类如下所示：

```
public partial class Car
{
  public override string ToString()
  {
    // 由于 PetName 列可能为空，因此提供
    // 默认名称 **No Name**。
    return $"{this.CarNickName ?? "**No Name**"} is a {this.Color} {this.Make} with ID {this.CarId}.";
  }
}
```

### 在代码中使用模型类

现在你已经有了模型类，可以编写一些与它们（以及数据库）交互的代码了。首先，在你的 `Program` 类中添加 `using` 语句，引用 `AutoLotConsoleApp.EF` 和 `static System.Console`。

#### 插入记录

从 `Main()` 中添加一个辅助方法（命名为 `AddNewRecord()`），该方法将向 `Inventory` 表中插入一条新记录。

```
  private static int AddNewRecord()
  {
    // 向 AutoLot 数据库的 Inventory 表添加记录。
    using (var context = new AutoLotEntities())
    {
      try
      {
        // 为测试而硬编码新记录的数据。
        var car = new Car() { Make = "Yugo", Color = "Brown", CarNickName="Brownie"};
        context.Cars.Add(car);
        context.SaveChanges();
        // 保存成功后，EF 会填充数据库生成的标识字段。
        return car.CarId;
      }
      catch(Exception ex)
      {
        WriteLine(ex.InnerException.Message);
        return 0;
      }
    }
}
```

这段代码使用了 `DbSet<Car>` 类上的 `Add()` 方法。`Add()` 方法接受一个 `Car` 类型的对象，并将其添加到 `AutoLotEntities` 上下文类的 `Cars` 集合中。通过使用 `DbSet<Car>` 的 `Add()` 方法插入一个新的 `Car` 对象，然后在上下文中调用 `SaveChanges()`，你就执行了一次 SQL INSERT 操作。当调用 `SaveChanges` 时，所有待处理的更改（在此例中，仅有一条额外的记录）都会被保存到数据库。如果没有发生错误，则记录被添加，并且 `Car` 对象会更新任何数据库生成的值，在此例中为 `CarId`。

要查看实际效果，请像这样更新 `Main()` 方法：

```
static void Main(string[] args)
{
  WriteLine("***** Fun with ADO.NET EF *****\n");
  int carId = AddNewRecord();
  WriteLine(carId);
  ReadLine();
}
```

控制台的输出确实是新记录的 `CarId`。需要注意的是，虽然你无需做任何特殊操作即可获取数据库生成的 ID，但 EF 会代表你执行一条 SELECT 语句来获取 `CarId` 值。在大多数应用程序中，这没什么大不了的，但理解这一点很重要，以防出现性能或扩展问题，并且你需要开始精简调用。

#### 选择记录

使用 EF 从数据库中获取记录有多种方法。最简单的方法是遍历 `DbSet<Car>` 集合。要查看实际效果，请添加一个名为 `PrintAllInventory()` 的新方法。为 `DbContext` 的 `Cars` 属性（它返回一个 `DbSet<Car>`）添加一个 `foreach` 循环，并打印每辆汽车，如下所示：

```
private static void PrintAllInventory()
{
    // 从 AutoLot 的 Inventory 表中选择所有项目，
    // 并使用 Car 实体类的自定义 ToString() 打印数据。
    using (var context = new AutoLotEntities())
    {
    foreach (Car c in context.Cars)
      {
        WriteLine(c);
    }
  }
}
```

要查看实际效果，请像这样更新你的 `Main()` 方法：

```
class Program
{
  static void Main(string[] args)
  {
    WriteLine("***** Fun with ADO.NET EF *****\n");
    //int carId = AddNewRecord();
    //WriteLIne(carId);
    PrintAllInventory();
    ReadLine();
  }
```

枚举 `Cars` 属性公开的每个项目会隐式地向底层 ADO.NET 数据提供程序提交一条 SQL SELECT 语句。需要注意的是，EF 在底层创建了一个 `DataReader` 来从数据库加载记录，然后将 `DataReader` 中的记录转换为 `Car` 类型。

### 使用 SQL 进行查询

EF 也支持使用 SQL（内联 SQL 或存储过程）填充 `DbSet`。要测试这一点，请将 `PrintInventory()` 方法更新为以下内容：

```
private static void PrintAllInventory()
{
  // 从 AutoLot 的 Inventory 表中选择所有项目，
  // 并使用 Car 实体类的自定义 ToString() 打印数据。
  using (var context = new AutoLotEntities())
  {
    //foreach (Car c in context.Cars)
    //{
    //    WriteLine(c);
    //}
    foreach (Car c in context.Cars.SqlQuery("Select CarId,Make,Color,PetName as CarNickName from Inventory where Make=@p0", "BMW"))
    {
      WriteLine(c);
    }
  }
}
```



好消息是，这会用跟踪实体填充列表，这意味着当调用`SaveChanges`时，任何更改或删除都会传播到数据库。坏消息是（正如你从 SQL 文本中看到的），`SqlQuery`不理解你之前所做的映射更改。你不仅必须使用数据库表和字段名称，而且任何字段名称的更改（例如更改为`PetName`）都必须从数据库字段名称别名化到模型属性名称。

## 使用 LINQ 查询

当引入 LINQ 查询时，EF 变得更加强大。考虑对`PrintInventory()`方法的这个更新，它使用 LINQ 从数据库获取记录：

```csharp
private static void PrintAllInventory()
{
  // 从 AutoLot 的 Inventory 表中选择所有项，
  // 并使用 Car 实体类的自定义 ToString()打印数据。
  using (var context = new AutoLotEntities())
  {
    //foreach (Car c in context.Cars)
    //{
    //    WriteLine(c);
    //}
    //foreach (Car c in context.Cars.SqlQuery("Select CarId,Make,Color,PetName as CarNickName from Inventory where Make=@p0", "BMW"))
    //{
    //    WriteLine(c);
    //}
    foreach (Car c in context.Cars.Where(c => c.Make == "BMW"))
    {
      WriteLine(c);
    }
}
```

LINQ 语句被翻译成一个 SQL 查询，该查询创建一个`DataReader`，然后返回一个附加的`Cars`集合。生成的查询看起来像这样（在你的机器上可能略有不同）：

```sql
SELECT
    [Extent1].[CarId] AS [CarId],
    [Extent1].[Make] AS [Make],
    [Extent1].[Color] AS [Color],
    [Extent1].[PetName] AS [PetName]
    FROM [dbo].[Inventory] AS [Extent1]
    WHERE N'BMW' = [Extent1].[Make]
```

鉴于你已经在第 13 章中处理过许多 LINQ 表达式，这里再举几个例子就足够了。

```csharp
private static void FunWithLinqQueries()
{
  using (var context = new AutoLotEntities())
  {
    // 获取新数据的投影。
    var colorsMakes = from item in context.Cars select new { item.Color, item.Make };
    foreach (var item in colorsMakes)
    {
      WriteLine(item);
    }

    // 仅获取 Color == "Black"的项。
    var blackCars = from item in context.Cars where item.Color == "Black" select item;
    foreach (var item in blackCars)
    {
      WriteLine(item);
    }
  }
}
```

虽然这些查询的语法足够简单，但请记住，每次对对象上下文应用 LINQ 查询时，你都在访问数据库！回想一下，当你想要获取数据的独立副本（可以作为新 LINQ 查询的目标）时，你应该使用`ToList<T>()`、`ToArray<T>()`或`ToDictionary<K,V>()`扩展方法（以及其他方法）进行立即执行。以下是前一个方法的更新版本，它执行等效的`SELECT *`，将实体缓存为数组，并使用 LINQ to Objects 操作数组数据：

```csharp
using (var context = new AutoLotEntities())
{
  // 从 Inventory 表获取所有数据。
  // 也可以写成：
  // var allData = (from item in context.Cars select item).ToArray();
  var allData = context.Cars.ToArray();

  // 获取新数据的投影。
  var colorsMakes = from item in allData select new { item.Color, item.Make };
  foreach (var item in colorsMakes)
  {
    WriteLine(item);
  }

  // 仅获取 Color == "Black"的项。
  var blackCars = from item in allData where item.Color == "Black" select item;
  foreach (var item in blackCars)
  {
    WriteLine(item);
  }
}
```

要运行此代码，请将`Main()`方法更新为：

```csharp
static void Main(string[] args)
{
  WriteLine("***** Fun with ADO.NET EF *****\n");
  //int carId = AddNewRecord();
  //WriteLine(carId);
  //PrintAllInventory();
  FunWithLinqQueries();
  ReadLine();
}
```

#### 导航属性的作用

顾名思义，*导航属性*允许你在 Entity Framework 编程模型中捕获 JOIN 操作（无需编写复杂的 SQL 语句）。为了处理这些外键关系，模型中的每个类都包含连接类的虚拟属性。例如，在`Inventory.cs`类中，`Orders`属性被定义为`virtual ICollection<Order>`。

```csharp
public virtual ICollection<Order> Orders { get; set; }
```

这告诉 EF，每个`Inventory`数据库记录（在 C#代码中重命名为`Car`类）可以有零到多个`Order`记录。

`Order`模型有零到一个与之关联的`Inventory`（`Car`）记录。`Order`模型通过另一个`Inventory`类型的`virtual`属性导航回`Inventory`模型。

```csharp
public virtual Car Car { get; set; }
```

## 延迟加载、预先加载和显式加载

EF 有三种将数据加载到模型中的方式。延迟加载和预先加载基于上下文的设置，而第三种方式（显式加载）由开发人员控制。

### 延迟加载

`virtual`修饰符允许 EF*延迟加载*数据。这意味着 EF 为每个对象加载最少的数据，然后在代码中请求属性时检索额外的详细信息。例如，如果你有以下代码，EF 将执行一个查询来获取所有`Car`，然后为每个`Car`执行另一个查询来获取所有`Order`：

```csharp
using (var context = new AutoLotEntities())
{
  foreach (Car c in context.Cars)
  {
    foreach (Order o in c.Orders)
    {
      WriteLine(o.OrderId);
    }
  }
}
```

延迟加载防止将整个数据库（或至少比预期多得多的数据）加载到内存中。由于`Orders`与`Cars`关联，而`Customers`与`Orders`关联，如果记录被预先加载，那么获取所有`Cars`也会获取所有`Orders`和`Customers`（除了那些没有任何订单的客户）。

### 预先加载

有时你*想要*加载所有相关记录。例如，如果你绝对确定需要所有`Orders`和所有`Cars`，你可以将之前的代码更改为：

```csharp
using (var context = new AutoLotEntities())
{
  foreach (Car c in context.Cars.Include(c=>c.Orders))
  {
    foreach (Order o in c.Orders)
    {
      WriteLine(o.OrderId);
    }
  }
}
```

然后初始查询将获取所有`Cars`*和*所有`Orders`。`Include` LINQ 表达式指示 EF 编写一个查询来获取所有数据，如下所示：

```sql
SELECT
    [Project1].[CarId] AS [CarId],
    [Project1].[Make] AS [Make],
    [Project1].[Color] AS [Color],
    [Project1].[PetName] AS [PetName],
    [Project1].[C1] AS [C1],
    [Project1].[OrderId] AS [OrderId],
    [Project1].[CustId] AS [CustId],
    [Project1].[CarId1] AS [CarId1]
    FROM ( SELECT
        [Extent1].[CarId] AS [CarId],
        [Extent1].[Make] AS [Make],
        [Extent1].[Color] AS [Color],
        [Extent1].[PetName] AS [PetName],
        [Extent2].[OrderId] AS [OrderId],
        [Extent2].[CustId] AS [CustId],
        [Extent2].[CarId] AS [CarId1],
        CASE WHEN ([Extent2].[OrderId] IS NULL) THEN CAST(NULL AS int) ELSE 1 END AS [C1]
        FROM  [dbo].[Inventory] AS [Extent1]
        LEFT OUTER JOIN [dbo].[Orders] AS [Extent2] ON [Extent1].[CarId] = [Extent2].[CarId]
    )  AS [Project1]
    ORDER BY [Project1].[CarId] ASC, [Project1].[C1] ASC
```

查询的确切语法并不重要；我展示它是为了演示所有`Cars`和`Orders`都在一次数据库调用中被检索出来。

### 显式加载

显式加载加载由导航属性引用的集合或类。如果延迟加载被禁用，那么你需要预先加载相关对象或显式加载它们。你可以通过设置`DbContext`配置上的`LazyLoadingEnabled`属性来关闭延迟加载，如下所示：

```csharp
context.Configuration.LazyLoadingEnabled = false;
```



然后，要获取相关对象，你必须使用 `context` 和 `Load` 的 `Collection`（用于集合）或 `Property`（用于单个对象）方法。以下代码展示了如何使用 `Collection.Load()`：

```
foreach (Car c in context.Cars)
{
    context.Entry(c).Collection(x => x.Orders).Load();
    foreach (Order o in c.Orders)
    {
        WriteLine(o.OrderId);
    }
}
```

#### 删除记录

当你想要从数据库中删除一条记录时，一种方法是在 `DbSet<T>` 中定位到正确的项，然后调用 `Remove`，并将该实例传入。你可以通过调用 `DbSet<T>` 上的 `Find()` 方法，并传入要删除的汽车的主键来找到正确的记录。将以下方法添加到你的类中：

```
private static void RemoveRecord(int carId)
{
  // 通过主键查找要删除的汽车。
  using (var context = new AutoLotEntities())
  {
    // 检查是否存在。
    Car carToDelete = context.Cars.Find(carId);
    if (carToDelete != null)
    {
      context.Cars.Remove(carToDelete);
      context.SaveChanges();
    }
  }
}
```

要运行此代码，请将 `Main()` 方法更新为以下内容（如果你在前面的示例中注释掉了 `AddNewRecord()` 行，请记得取消注释）：

```
static void Main(string[] args)
{
  WriteLine("***** Fun with ADO.NET EF *****\n");
  int carId = AddNewRecord();
  RemoveRecord(carId);
  //WriteLine(carId);
  //PrintAllInventory();
  //FunWithLinqQueries();
  ReadLine();
}
```

![Image](img/image01664.jpeg) **注意** 在删除记录之前调用 `Find()` 需要额外往返一次数据库。正如你接下来将看到的，设置 `EntityState` 是删除记录更高效的方法。

## 使用 EntityState 删除记录

如前所述，你可以使用 `EntityState` 删除记录，这不需要往返数据库。添加一个名为 `RemoveRecordUsingEntityState()` 的新方法，如下所示：

```
private static void RemoveRecordUsingEntityState(int carId)
{
  using (var context = new AutoLotEntities())
  {
    Car carToDelete = new Car() { CarId = carId };
    context.Entry(carToDelete).State = EntityState.Deleted;
    try
    {
      context.SaveChanges();
    }
    catch (DbUpdateConcurrencyException ex)
    {
      WriteLine(ex);
    }
  }
}
```

创建一个新的 `Car` 对象，将主键设置为你想要删除的值，将 `EntityState` 设置为 `EntityState.Deleted`，然后调用 `SaveChanges()`。你获得了性能提升（因为无需额外调用数据库），但失去了对对象在数据库中是否存在的验证（如果这对你的场景很重要的话）。如果数据库中不存在该 `CarId`，EF 将在 `System.Data.Entity.Infrastructure` 命名空间中抛出 `DbUpdateConcurrencyException` 异常。可以通过异常的 `Entries` 属性访问具体出错的实体，因此你可以确定哪些实体出错。

![Image](img/image01664.jpeg) **注意** 没有更新任何内容并不会触发 `DbUpdateConcurrencyException` 异常。当*应该*被更新或删除的对象总数（基于实体状态）大于实际被更新的对象总数时，才会抛出该异常。出错的实体通过异常的 `Entries` 属性暴露出来。在每个条目上，你可以访问属性的当前值、原始值以及当前数据库值（通过执行另一个查询）。

#### 更新记录

更新记录也很直接。定位你想要更改的对象，在返回的实体上设置新的属性值，然后保存更改，如下所示：

```
private static void UpdateRecord(int carId)
{
  // 通过主键查找要删除的汽车。
  using (var context = new AutoLotEntities())
  {
    // 获取汽车，修改它，保存！
    Car carToUpdate = context.Cars.Find(carId);
    if (carToUpdate != null)
    {
      WriteLine(context.Entry(carToUpdate).State);
      carToUpdate.Color = "Blue";
      WriteLine(context.Entry(carToUpdate).State);
      context.SaveChanges();
    }
  }
}
```

## 处理数据库变更

在本节中，你创建了一个从现有数据库开始的 EF 解决方案。例如，当你的组织有专门的 DBA，并且你获得了一个你无法控制的数据库时，这种方法非常有效。随着数据库随时间变化，你只需再次运行向导并重新创建你的 `AutoLotEntities` 类；模型类也会为你重新构建。当然，你很可能需要重构任何使用你模型的代码。但是，嘿，如果*所有事情*都神奇地为你完成了，那还有什么乐趣呢！

这个初始示例应该能大大帮助你理解使用 Entity Framework 的具体细节。

![Image](img/image01664.jpeg) **源代码** 你可以在 `Chapter 23` 子目录中找到 AutoLotConsoleApp 示例。

## AutoLotDAL 版本 4

在上一节中，你从现有数据库创建了 EF 代码。EF 也可以根据你的模型类和派生的 `DbContext` 类为你创建数据库。除了创建初始数据库之外，EF 还允许你创建迁移来更新数据库以匹配模型更改。

![Image](img/image01664.jpeg) **注意** 这是 `AutoLotDAL.dll` 的版本，将在本书的其余部分继续使用。

首先，创建一个名为 AutoLotDAL 的新类库项目。删除创建的默认类，并添加两个文件夹，分别命名为 `EF` 和 `Models`。使用 NuGet 将 Entity Framework 添加到项目中。右键单击项目名称，然后单击管理 NuGet 包（参见 图 23-8）。（你不需要在前面的示例中显式添加 EF，因为向导已经为你处理了。我喜欢手动添加包，这样我就知道安装的是哪个版本。）

![9781484213339_Fig23-08.jpg](img/image01842.jpeg)

图 23-8. 选择管理 NuGet 包

一旦 NuGet 包管理器加载完成，选择 Entity Framework（如 图 23-9 所示）。

![9781484213339_Fig23-09.jpg](img/image01843.jpeg)

图 23-9. NuGet 包管理器

接受更改和许可协议，Entity Framework（在撰写本文时为版本 6.1.3）将安装到你的项目中。

### Entity Framework 数据注解

我之前简要讨论过数据注解，你看到了 `Table`、`Column`、`Key` 和 `StringLength` 的使用。还有更多注解可用于优化你的模型和添加验证，你将在本章和本书的剩余部分中使用其中的许多注解。

![Image](img/image01664.jpeg) **注意** .NET Framework 中可用的数据注解比 表 23-5 中显示的要多得多。有关更多信息，请查阅 .NET 4.6 Framework 文档中的 `System.ComponentModel.DataAnnotations` 和 `System.ComponentModel.DataAnnotations.Schema` 命名空间。

表 23-5. Entity Framework 支持的数据注解



| 数据注解 | 在生命周期中的含义 |
| --- | --- |
| `Key` | 定义模型的主键。如果键属性命名为 `Id` 或将类名与 `Id` 组合（例如 `OrderId`），则无需此属性。如果键是复合键，则必须添加带有 `Order` 的 `Column` 属性，例如 `Column[Order=1]` 和 `Column[Order=2]`。键字段隐式也是 `[Required]`。 |
| `Required` | 将属性声明为不可为 null。 |
| `ForeignKey` | 声明用作导航属性外键的属性。 |
| `StringLength` | 指定字符串属性的最小和最大长度。 |
| `NotMapped` | 声明未映射到数据库字段的属性。 |
| `ConcurrencyCheck` | 标记一个字段，用于在数据库服务器执行更新、插入或删除操作时进行并发检查。 |
| `TimeStamp` | 将类型声明为行版本或时间戳（取决于数据库提供程序）。 |
| `Table Column` | 允许你为模型类和字段命名，使其与数据库中的声明方式不同。`Table` 属性还允许指定架构（只要数据存储支持架构）。 |
| `DatabaseGenerated` | 指定字段是否由数据库生成。它接受 `Computed`、`Identity` 或 `None` 之一。 |
| `NotMapped` | 指定 EF 需要忽略此属性与数据库字段相关的部分。 |
| `Index` | 指定应为某列创建索引。你可以指定聚集、唯一、名称和顺序。 |

![Image](img/image01664.jpeg) **注意** 除了数据注解之外，EF 还支持 Fluent API 来定义表结构和关系。虽然你在前面的章节中看到了一个小示例，但 Fluent API 超出了本章的范围。你可以在此处找到有关使用 Fluent API 定义表和列的更多信息：`https://msdn.microsoft.com/en-us/data/jj591617`。你可以在此处找到有关定义关系的更多信息：`https://msdn.microsoft.com/en-us/data/jj591620`。

### 添加或更新模型类

在本节中，你可以从上一示例中创建的模型类开始，也可以从头开始，并在完成本章练习时创建新类。我将从头开始，以便你可以从头到尾跟随整个过程。

首先，向项目添加一个名为 `Models` 的新文件夹，并添加四个类，分别命名为 `CreditRisk.cs`、`Customer.cs`、`Inventory.cs` 和 `Order.cs`。

### 创建 Inventory 模型类

打开 `Inventory.cs`，将类更改为 `public` 和 `partial`，并添加以下属性，同时在类顶部添加 `System.ComponentModel.DataAnnotations` 和 `System.ComponentModel.DataAnnotations.Schema` 的 `using` 指令：

```
public partial class Inventory
{
  public int CarId { get; set; }
  public string Make { get; set; }
  public string Color { get; set; }
  public string PetName { get; set; }
}
```

### 使用数据注解配置模型

首先使用 `Table` 属性指定表名 `Inventory`。默认情况下，EF 使用表名复数化的约定，因此默认表名为 `Inventories`。将 `Key` 属性添加到 `CarId` 属性，并为每个字符串属性添加 `StringLength(50)`。`Key` 属性指示该字段是表的主键。`StringLength(50)` 设置字符串属性的最大长度。你也可以设置最小长度，但最小值仅用于验证，不会像最大值那样影响数据库字段的创建。更新后的代码如下所示：

```
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
 namespace AutoLotDAL.Models
{
  [Table("Inventory")]
  public partial class Inventory
  {
    [Key]
    public int CarId { get; set; }

[StringLength(50)]
    public string Make { get; set; }

[StringLength(50)]
    public string Color { get; set; }

[StringLength(50)]
    public string PetName { get; set; }
  }
}
```

### 向 Inventory 添加导航属性

如导航属性部分所述，与 `Inventory` 记录相关的 `Orders` 通过 `ICollection<Order>` 访问，如下所示：

```
public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();
```

完整的类如下所示：

```
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
namespace AutoLotDAL.Models
{
  [Table("Inventory")]
  public partial class Inventory
  {
    [Key]
    public int CarId { get; set; }

[StringLength(50)]
    public string Make { get; set; }

[StringLength(50)]
    public string Color { get; set; }

[StringLength(50)]
    public string PetName { get; set; }

public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();
  }
}
```

### 添加 InventoryPartial 类

现在，你将添加一个分部类来重写 `Inventory` 类的 `ToString()` 方法。在 `Models` 目录下创建一个名为 `Partials` 的新目录。添加一个名为 `InventoryPartial.cs` 的新类。打开 `InventoryPartial.cs` 类，将类重命名为 `Inventory`，并确保命名空间设置为 `AutoLotDAL.Models`（而不是默认的 `AutoLotDAL.Models.Partials`）。添加以下代码：

```
public partial class Inventory
{
  public override string ToString()
  {
    // 由于 PetName 列可能为空，因此提供
    // 默认名称 **No Name**。
    return $"{this.PetName ?? "**No Name**"} is a {this.Color} {this.Make} with ID {this.CarId}.";
  }
}
```

接下来，添加一个计算字段，该字段组合了汽车的 `Make` 和 `Color`。这是一个不存储在数据库中，并且在从数据库实例化对象时不会填充的字段，因此你需要向该属性添加 `[NotMapped]` 属性。

```
[NotMapped]
public string MakeColor => $"{Make} + ({Color})";
```

### 创建 Customer 模型类

打开 `Customer.cs` 类，并在类顶部添加 `System.ComponentModel.DataAnnotations` 和 `System.ComponentModel.DataAnnotations.Schema` 的 `using` 指令。该过程与你为 `Inventory` 类输入的过程相同，因此我将在此处仅列出代码。需要注意的一点是 `FullName` 属性，它是计算得出的，因此应用了 `NotMapped` 属性。以下是完整的类：

```
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace AutoLotDAL.Models
{
  public partial class Customer
  {
    [Key]
    public int CustId { get; set; }

[StringLength(50)]
    public string FirstName { get; set; }

[StringLength(50)]
    public string LastName { get; set; }

[NotMapped]
    public string FullName => FirstName + " " + LastName;

public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();
  }
}
```

### 创建 Order 模型类

打开 `Order.cs` 类，并在类顶部添加 `System.ComponentModel.DataAnnotations` 和 `System.ComponentModel.DataAnnotations.Schema` 的 `using` 指令。添加 `OrderId` 主键字段，然后添加 `Customer` 和 `Car` 导航属性。除了导航属性之外，还要添加外键字段 `CustId` 和 `CarId`。该类如下所示：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace AutoLotDAL.Models
{
  public partial class Order
  {
    public int OrderId { get; set; }

public int CustId { get; set; }

public int CarId { get; set; }

public virtual Customer Customer { get; set; }

public virtual Inventory Car { get; set; }
  }
}
```


```markdown

现在，你将数据注解属性应用于`Order.cs`类。主键`OrderId`也是表的主键（因此是必需的），并被设置为`Identity`列。你需要为`OrderId`属性添加三个属性。

*   `[Key]`：表示主键
*   `[Required]`：表示该字段不可为 null
*   `[DatabaseGenerated(DatabaseGeneratedOption.Identity)]`：表示该字段是一个`Identity`列

正如你在本书前面所学到的，你可以将这三个属性单独列出，或者将它们作为逗号分隔的列表放在一起。将它们全部放在一起，你的`OrderId`属性应该如下所示：

```
[Key, Required, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
public int OrderId { get; set;}
```

默认情况下，由于类型不可为 null，因此支持导航属性的两个值都是必需的。但是，为了可读性，你将显式地将它们标记为必需。

```
[Required]
public int CustId { get; set; }

[Required]
public int CarId { get; set; }
```

最后，你使用注解来指示哪些属性作为两个导航属性的支持字段。

```
[ForeignKey("CustId")]
public virtual Customer Customer { get; set; }

[ForeignKey("CarId")]
public virtual Inventory Car { get; set; }
```

整个类如下所示：

```
public partial class Order
{
  [Key, Required, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
  public int OrderId { get; set; }

[Required]
  public int CustId { get; set; }

[Required]
  public int CarId { get; set; }

[ForeignKey("CustId")]
  public virtual Customer Customer { get; set; }

[ForeignKey("CarId")]
  public virtual Inventory Car { get; set; }
}
```

## 创建`CreditRisk`类

打开`CreditRisk.cs`类，并在类顶部添加`System.ComponentModel.DataAnnotations`和`System.ComponentModel.DataAnnotations.Schema`的`using`指令。你需要对`CreditRisk.cs`模型类所做的唯一更改是将其移动到新的命名空间。初始类如下所示：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
namespace AutoLotDAL.Models
{
  public partial class CreditRisk
  {
    public int CustId { get; set; }

public string FirstName { get; set; }

public string LastName { get; set; }
  }
}
```

为`CustId`添加`Key`属性，并为`FirstName`和`LastName`添加`StringLength`属性。完整的`Order.cs`类如下所示：

```
namespace AutoLotDAL.Models
{
  public partial class CreditRisk
  {
    [Key]
    public int CustId { get; set; }

[StringLength(50)]
    public string FirstName { get; set; }

[StringLength(50)]
    public string LastName { get; set; }

}
}
```

## 添加`DbContext`

拼图中仍然缺少一个重要部分：派生自`DbContext`的上下文类！幸运的是，这很容易添加。在`AutoLotDAL`项目中选择`EF`文件夹，然后选择项目 ![image](img/image01665.jpeg) 添加新项菜单选项。在左侧边栏中选择`Data`，在主区域中选择`ADO.NET Entity Data Model`，然后输入`AutoLotEntities`作为名称（如图 23-10 所示）。

![9781484213339_Fig23-10.jpg](img/image01844.jpeg)

图 23-10. 向项目添加上下文

在实体数据模型向导中，选择`Empty Code First Model`（如图 23-11 所示）。

![9781484213339_Fig23-11.jpg](img/image01845.jpeg)

图 23-11. 选择`Empty Code First`模型

一个明显的区别是：向导从未要求你提供连接字符串！`Code First From an Empty Database`向导假定不存在数据库（可以理解），因此它会为你构建一个新的连接字符串，你将在下一节中检查该字符串。

## 对`*.config`文件和 EF 连接字符串的更新

打开`App.config`文件，查看 EF 所做的更改。其中大部分内容你应该很熟悉。两个明显的区别是连接字符串中的`data source`和`initial catalog`属性。

```
  <connectionStrings>
    <add name="AutoLotEntities" connectionString="data source=(LocalDb)\MSSQLLocalDB;initial catalog=AutoLotDAL.EF.AutoLotEntities;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
  </connectionStrings>
```

`LocalDb`是面向应用程序开发人员的 SQL Server Express 的一个版本。它使用最少的文件集，并且不需要开发人员进行任何配置。你可以使用`(LocalDb)`加上一个唯一名称，而不是像`(local)\SQLEXPRESS2014`这样的服务器名称。

目录（数据库名称）源自命名空间加上在向导中分配的名称。在本例中，它是`AutoLotDAL.EF.AutoLotEntities`。

在本章后面，你将把数据库迁移到 SQL Server Express（为了后续章节的便利），但现在只需将目录名称更改为`AutoLot`，并将连接字符串名称更改为`AutoLotConnection`。

```
<add name="AutoLotConnection" connectionString="data source=(LocalDb)\MSSQLLocalDb;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
```

## 更新上下文

你派生出的`DbContext`类的构造函数将连接字符串的名称传递给基类`DbContext`。打开`AutoLotEntities.cs`，并将构造函数中的连接字符串更改为`AutoLotConnection`。更新后的代码如下所示：

```
public class AutoLotEntities : DbContext
{
 public AutoLotEntities()
  : base("name=AutoLotConnection")
 {
 }
}
```

为模型（`AutoLotDAL.Models`）添加`using`语句，然后为每个模型类添加一个`DbSet`。相关代码如下所示：

```
public virtual DbSet<CreditRisk> CreditRisks { get; set; }
public virtual DbSet<Customer> Customers { get; set; }
public virtual DbSet<Inventory> Inventory { get; set; }
public virtual DbSet<Order> Orders { get; set; }
```

## 添加仓库

一种常见的数据访问设计模式是仓库模式。正如 Martin Fowler 所描述的，该模式的核心是在领域层和数据映射层之间进行协调。虽然对仓库模式的完整解释超出了本书的范围，但该模式有助于消除重复代码。

![Image](img/image01664.jpeg) **注意** 你可以在 Martin Fowler 的网站上找到关于仓库模式的更多信息，网址为`www.martinfowler.com/eaaCatalog/repository.html`。

### 添加`IRepo`接口

EF 的优点之一是所有模型和集合都是强类型的。你希望在你的仓库类中延续这一趋势。首先在`AutoLotDAL`项目中添加一个名为`Repos`的新文件夹。在`Repos`文件夹中添加一个名为`IRepo`的新接口。

该接口将公开模型的基本 CRUD 方法。你将公开同步和异步版本（有关异步版本的更多信息，请参见第 19 章）。完整的接口如下所示：

```
interface IRepo<T>
{
  int Add(T entity);
  Task<int> AddAsync(T entity);
  int AddRange(IList<T> entities);
  Task<int> AddRangeAsync(IList<T> entities);
  int Save(T entity);
  Task<int> SaveAsync(T entity);
  int Delete(int id);
  Task<int> DeleteAsync(int id);
  int Delete(T entity);
  Task<int> DeleteAsync(T entity);
  T GetOne(int? id);
  Task<T> GetOneAsync(int? id);
  List<T> GetAll();
  Task<List<T>> GetAllAsync();

List<T> ExecuteQuery(string sql);
  Task<List<T>> ExecuteQueryAsync(string sql);
  List<T> ExecuteQuery(string sql,object[] sqlParametersObjects );
  Task<List<T>> ExecuteQueryAsync(string sql, object[] sqlParametersObjects);
}
```

```


最后四个成员允许传入一个字符串形式的 SQL 查询（包含可接受 SQL 字符串参数的重载）。执行这些方法会将实体加载（并跟踪）到上下文的 `DbSet<T>` 中。这些方法通常不常用，因为你可以使用 LINQ 构建强大的查询，从而对开发者隐藏 SQL 细节，但在此处包含它们是为了展示如何在上下文中直接调用 SQL。

![Image](img/image01664.jpeg) **注意** 关于在高流量系统（如 Web 应用程序或服务）中异步执行数据访问代码的优缺点和潜在问题，已有大量讨论。本书将介绍 EF 中的同步和异步机制，具体采用哪种方式，由你根据实际应用进行测试。

## 添加 `BaseRepo`

接下来，在 `Repos` 目录中添加另一个名为 `BaseRepo` 的类。该类将实现所有仓储类的通用功能，所有仓储类都将继承它。该类将是一个泛型类，以便派生仓储能够对方法进行强类型化。首先，为 `AutoLotEntities` 上下文添加一个受保护的属性并进行实例化。初始类定义如下所示：

```
using AutoLotDAL.EF;
public abstract class BaseRepo<T> where T:class,new()
{
  public AutoLotEntities Context { get; } = new AutoLotEntities();
}
```

所有操作都从上下文的 `DbSet<T>` 属性开始，因此添加一个名为 `table` 的 `DbSet<T>` 受保护属性，如下所示：

```
using AutoLotDAL.EF;
public abstract class BaseRepo<T>:where T:class,new()
{
  public AutoLotEntities Context { get; } = new AutoLotEntities();
  protected DbSet<T> Table;
}
```

### 实现 `SaveChanges()` 辅助方法

接下来，添加两个用于保存更改的方法，一个同步，一个异步。这些方法仅仅是 `DbContext` 的 `SaveChanges()` 和 `SaveChangesAsync()` 方法的包装器，放在基类中以便所有派生仓储可以共享实现。通常，调用这些方法会涉及大量代码和错误处理代码，最好只编写一次。`DbContext` 上 `SaveChanges()` 方法的异常处理程序已预留了框架。在生产应用程序中，你需要相应地处理任何异常。

```
internal int SaveChanges()
{
  try
  {
    return Context.SaveChanges();
  }
  catch (DbUpdateConcurrencyException ex)
  {
    //当发生并发错误时抛出
    //目前，仅重新抛出异常
    throw;
  }
  catch (DbUpdateException ex)
  {
    //当数据库更新失败时抛出
    //检查内部异常以获取更多
    //详细信息和受影响的对象
    //目前，仅重新抛出异常
    throw;
  }
  catch (CommitFailedException ex)
  {
    //在此处处理事务失败
    //目前，仅重新抛出异常
    throw;
  }
  catch (Exception ex)
  {
    //发生了其他异常，应进行处理
    throw;
  }
}

internal async Task<int> SaveChangesAsync()
{
  try
  {
    return await Context.SaveChangesAsync();
  }
  catch (DbUpdateConcurrencyException ex)
  {
    //当发生并发错误时抛出
    //目前，仅重新抛出异常
    throw;
  }
  catch (DbUpdateException ex)
  {
    //当数据库更新失败时抛出
    //检查内部异常以获取更多
    //详细信息和受影响的对象
    //目前，仅重新抛出异常
    throw;
  }
  catch (CommitFailedException ex)
  {
    //在此处处理事务失败
    //目前，仅重新抛出异常
    throw;
  }
  catch (Exception ex)
  {
    //发生了其他异常，应进行处理
    throw;
  }
}
```

![Image](img/image01664.jpeg) **注意** 从性能角度来看，创建 `DbContext` 的新实例可能是一个开销很大的过程。当创建上下文类的新实例时，基础 `DbContext` 会与数据库进行多次通信。通信量取决于多种因素，包括模型的复杂性和迁移次数等。如果你将在 WPF 或 WinForms 等客户端上使用此类，那么实际上创建的此类实例不会很多。如果是用于 Web 应用程序（如 ASP.NET WebForms 或 ASP.NET MVC），将 `BaseRepo` 设为单例可能是明智之举。没有绝对的方法，因为每种情况都不同，必须根据你的特定应用程序进行定制。

### 检索记录

`GetOne()`/`GetOneAsync()` 方法包装了 `DbSet<T>` 的 `Find()`/`FindAsync()` 方法。类似地，`GetAll()`/`GetAllAsync()` 方法包装了 `ToList()`/`ToListAsync()` 方法。代码如下所示：

```
public T GetOne(int? id)  => Table.Find(id);

public Task<T> GetOneAsync(int? id)  => Table.FindAsync(id);

public List<T> GetAll()  => Table.ToList();

public Task<List<T>> GetAllAsync()  => Table.ToListAsync();
```

### 使用 SQL 检索记录

要实现的接口的最后四个方法是 SQL 字符串方法。它们将字符串和参数传递给 `DbSet<T>`，如下所示：

```
public List<T> ExecuteQuery(string sql)  => Table.SqlQuery(sql).ToList();

public Task<List<T>> ExecuteQueryAsync(string sql)
  => Table.SqlQuery(sql).ToListAsync();

public List<T> ExecuteQuery(string sql, object[] sqlParametersObjects)
  => Table.SqlQuery(sql, sqlParametersObjects).ToList();

public Task<List<T>> ExecuteQueryAsync(string sql, object[] sqlParametersObjects)
  => Table.SqlQuery(sql).ToListAsync();
```

![Image](img/image01664.jpeg) **注意** 对数据存储运行原始 SQL 字符串时应格外小心，尤其是当字符串接受用户输入时。这样做会使你的应用程序容易受到 SQL 注入攻击。本书不涉及安全性，但我确实想指出运行原始 SQL 语句的危险性。

### 添加记录

许多方法可以在 `BaseRepo` 中使用泛型处理。从 `Add()` 和 `AddRange()` 方法开始（请记住，你在示例中同时实现了异步和同步版本；你可能只需要其中一个）。每个 `Add()`/`AddRange()` 方法都将一个 `T`/`IList<T>` 添加到 `DbSet<T>`（由属性 `Table` 引用）。然后你需要调用 `SaveChanges()`/`SaveChangesAsync()`。代码如下所示：

```
public int Add(T entity)
{
  Table.Add(entity);
  return SaveChanges();
}

public Task<int> AddAsync(T entity)
{
  Table.Add(entity);
  return SaveChangesAsync();
}

public int AddRange(IList<T> entities)
{
  Table.AddRange(entities);
  return SaveChanges();
}
public Task<int> AddRangeAsync(IList<T> entities)
{
  Table.AddRange(entities);
  return SaveChangesAsync();
}
```

通过实现 `IDisposable` 接口来完成 `BaseRepo` 的核心部分，这有助于确保及时释放任何资源。首先将 `IDisposable` 接口添加到类中，然后添加以下代码（注意在 `Dispose()` 方法中调用 `Context.Dispose()`）：

```
public abstract class BaseRepo: IDisposable
{
  protected AutoLotEntities Context { get; } = new AutoLotEntities();

//为简洁起见，省略了 SaveChanges 和 SaveChangesAsync

bool disposed = false;
  public void Dispose()
  {
    Dispose(true);
    GC.SuppressFinalize(this);
  }
  protected virtual void Dispose(bool disposing)
  {
    if (disposed)
      return;
    if (disposing)
    {
      Context.Dispose();
      // 在此处释放任何托管对象。
      //
    }

// 在此处释放任何非托管对象。
    //
    disposed = true;
  }
}
```



![Image](img/image01664.jpeg) **注意** 你可以在 `https://msdn.microsoft.com/en-us/library/system.idisposable(v=vs.110).aspx` 找到关于实现 `IDisposable` 的更多信息。

#### 更新记录

对于 `Save()/SaveAsync()` 方法，首先将实体的 `EntityState` 设置为 `EntityState.Modified`，然后调用 `SaveChanges()/SaveChangesAsync()`。设置状态可确保上下文将更改传播到服务器。代码如下：

```
public int Save(T entity)
{
  Context.Entry(entity).State = EntityState.Modified;
  return SaveChanges();
}

public Task<int> SaveAsync(T entity)
{
  Context.Entry(entity).State = EntityState.Modified;
  return SaveChangesAsync();
}
```

#### 删除记录

你将为 `Delete()/DeleteAsync()` 方法添加类似的代码。如果调用代码传入一个对象，`BaseRepo` 中的泛型方法会将其状态设置为 `EntityState.Deleted`，然后调用 `SaveChanges()/SaveChangesAsync()`。代码如下：

```
public int Delete(T entity)
{
  Context.Entry(entity).State = EntityState.Deleted;
  return SaveChanges();
}

public Task<int> DeleteAsync(T entity)
{
  Context.Entry(entity).State = EntityState.Deleted;
  return SaveChangesAsync();
}
```

## 添加库存仓库

在 `Repos` 目录中添加一个新类，并将其命名为 `InventoryRepo.cs`。继承 `BaseRepo<Inventory>`，实现 `IRepo<Inventory>`，并将 `Table` 变量赋值为 `DbSet<Inventory>`。初始代码应如下所示：

```
public class InventoryRepo : BaseRepo<Inventory>, IRepo<Inventory>
{
  public InventoryRepo()
  {
    Table = Context.Inventory;
  }
}
```

接下来，你需要实现接口的所有成员。

## 按 Id 删除记录

当需要按主键删除 `Inventory` 记录时，你需要创建一个新的 `Inventory` 类实例，将 `CarId` 赋值为 `id` 参数，然后将状态设置为 `EntityState.Deleted`。设置状态后，调用 `SaveChanges/SaveChangesAsync`。代码如下：

```
public int Delete(int id)
{
  Context.Entry(new Inventory() {CarId=id}).State = EntityState.Deleted;
  return SaveChanges();
}

public Task<int> DeleteAsync(int id)
{
  Context.Entry(new Inventory() { CarId = id }).State = EntityState.Deleted;
  return SaveChangesAsync();
}
```

## 添加其余仓库

`CustomerRepo`、`OrderRepo` 和 `CreditRiskRepo` 类遵循与 `InventoryRepo` 类相同的模式。将 `InventoryRepo.cs` 类复制到 `CreditRiskRepo.cs`、`CustomerRepo.cs` 和 `OrderRepo.cs`，并相应地更新 `Delete()` 方法、泛型类型和构造函数。为完整起见，此处列出如下：

```
public class OrderRepo:BaseRepo<Order>,IRepo<Order>
{
  public OrderRepo()
  {
    Table = Context.Orders;
  }
  public int Delete(int id)
  {
    Context.Entry(new Order()
    {
        OrderId = id
    }).State = EntityState.Deleted;
    return SaveChanges();
  }

public Task<int> DeleteAsync(int id)
  {
    Context.Entry(new Order()
    {
      OrderId = id
    }).State = EntityState.Deleted;
    return SaveChangesAsync();
  }
}
 public class CustomerRepo:BaseRepo<Customer>,IRepo<Customer>
{
  public CustomerRepo()
  {
    Table = Context.Customers;
  }
  public int Delete(int id)
  {
    Context.Entry(new Customer()
    {
      CustId = id
    }).State = EntityState.Deleted;
    return SaveChanges();
  }

public Task<int> DeleteAsync(int id)
  {
    Context.Entry(new Customer()
    {
      CustId = id
    }).State = EntityState.Deleted;
    return SaveChangesAsync();
  }
}

public class CreditRiskRepo:BaseRepo<CreditRisk>,IRepo<CreditRisk>
{
  public CreditRiskRepo()
  {
    Table = Context.CreditRisks;
  }
  public int Delete(int id)
  {
    Context.Entry(new CreditRisk()
    {
      CustId = id
    }).State = EntityState.Deleted;
    return SaveChanges();
  }

public Task<int> DeleteAsync(int id)
  {
    Context.Entry(new CreditRisk()
    {
      CustId = id
    }).State = EntityState.Deleted;
    return SaveChangesAsync();
  }
}
```

### 初始化数据库

EF 的一个强大功能是能够使用数据初始化数据库。这在开发过程中尤其方便，因为该过程可以在每次运行代码之前将数据库恢复到已知状态。具体做法是创建一个继承自 `DropCreateDatabaseIfModelChanges<TContext>` 或 `DropCreateDatabaseAlways<TContext>` 的类。

首先在 EF 目录中创建一个新类，并将其命名为 `DataInitializer`。继承 `DropCreateDatabaseAlways<AutoLotEntities>` 并重写 `Seed()` 方法，如下所示：

```
using System.Collections.Generic;
using System.Data.Entity;
using AutoLotDAL.Models;
public class DataInitializer : DropCreateDatabaseAlways<AutoLotEntities>
{
  protected override void Seed(AutoLotEntities context)
  {
  }
}
```

`DropCreateDatabaseAlways` 类是强类型化的，绑定到 `AutoLotEntities` 上下文类，顾名思义，它会在每次执行程序时删除并重新创建数据库。同样，`DropCreateDatabaseIfModelChanges<TContext>` 类仅在模型发生更改时才会删除并重新创建数据库。`Seed()` 方法会提供一个派生上下文的实例，你可以使用它来填充表。过程很简单：在正确的 `DbSet` 上调用 `Add`，当完成添加记录后，调用 `SaveChanges`。以下是如何使用上一章中相同的记录来填充数据库的示例：

```
protected override void Seed(AutoLotEntities context)
{
  var customers = new List<Customer>
  {
    new Customer {FirstName = "Dave", LastName = "Brenner"},
    new Customer {FirstName = "Matt", LastName = "Walton"},
    new Customer {FirstName = "Steve", LastName = "Hagen"},
    new Customer {FirstName = "Pat", LastName = "Walton"},
    new Customer {FirstName = "Bad", LastName = "Customer"},
  };
  customers.ForEach(x => context.Customers.Add(x));
  var cars = new List<Inventory>
  {
    new Inventory {Make = "VW", Color = "Black", PetName = "Zippy"},
    new Inventory {Make = "Ford", Color = "Rust", PetName = "Rusty"},
    new Inventory {Make = "Saab", Color = "Black", PetName = "Mel"},
    new Inventory {Make = "Yugo", Color = "Yellow", PetName = "Clunker"},
    new Inventory {Make = "BMW", Color = "Black", PetName = "Bimmer"},
    new Inventory {Make = "BMW", Color = "Green", PetName = "Hank"},
    new Inventory {Make = "BMW", Color = "Pink", PetName = "Pinky"},
    new Inventory {Make = "Pinto", Color = "Black", PetName = "Pete"},
    new Inventory {Make = "Yugo", Color = "Brown", PetName = "Brownie"},
  };
  cars.ForEach(x => context.Inventory.Add(x));
  var orders = new List<Order>
  {
    new Order {Car = cars[0], Customer = customers[0]},
    new Order {Car = cars[1], Customer = customers[1]},
    new Order {Car = cars[2], Customer = customers[2]},
    new Order {Car = cars[3], Customer = customers[3]},
  };
  orders.ForEach(x => context.Orders.Add(x));

context.CreditRisks.Add(
    new CreditRisk
    {
      CustId = customers[4].CustId,
      FirstName = customers[4].FirstName,
      LastName = customers[4].LastName,
  });
  context.SaveChanges();
}
```

最后一步是使用以下代码设置初始化器（你将在下一节中添加）：

```
Database.SetInitializer(new DataInitializer());
```

## 测试驱动 AutoLotDAL

测试驱动代码与你之前在 `AutoLotDal.dll` 版本中所做的类似，但不再直接针对上下文编程，而是使用 `Repository` 类。首先在解决方案中添加一个名为 `AutoLotTestDrive` 的新控制台应用程序项目，并将此项目设置为启动项目。通过 NuGet 将 EF 添加到项目中，并将 `App.config` 中的 `connectionStrings` 更新为以下内容：



```xml
<connectionStrings>
  <add name="AutoLotConnection" connectionString="data source=(LocalDb)\MSSQLLocalDb;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
</connectionStrings>
```

添加对 `AutoLotDAL` 项目的引用。打开 `Program.cs`，并在 `Main()` 方法中添加以下代码：

```csharp
static void Main(string[] args)
{
  Database.SetInitializer(new DataInitializer());
  WriteLine("***** 使用 ADO.NET EF Code First 的乐趣 *****\n");
  ReadLine();
}
```

#### 打印所有库存记录

要打印所有记录，请调用 `Inventory` 仓库上的 `GetAll()` 方法，然后遍历返回的列表。这与直接针对上下文进行编码没有太大区别，但仓库模式提供了一种跨所有类访问和操作数据的一致方式。

```csharp
private static void PrintAllInventory()
{
  using (var repo = new InventoryRepo())
  {
    foreach (Inventory c in repo.GetAll())
    {
      WriteLine(c);
    }
  }
}
```

#### 添加库存记录

添加新记录展示了使用仓库调用 EF 的简便性。在生产系统中，你当然需要添加错误处理，但添加记录的工作就像在仓库上调用 `Add()` 或 `AddRange()` 一样简单。代码如下所示：

```csharp
private static void AddNewRecord(Inventory car)
{
  // 向 AutoLot 数据库的 Inventory 表中添加记录。
  using (var repo = new InventoryRepo())
  {
    repo.Add(car);
  }
}
private static void AddNewRecords(IList<Inventory> cars)
{
  // 向 AutoLot 数据库的 Inventory 表中添加记录。
  using (var repo = new InventoryRepo())
  {
    repo.AddRange(cars);
  }
}
```

要测试此代码，请在 `Main()` 方法中添加以下内容：

```csharp
static void Main(string[] args)
{
  Database.SetInitializer(new MyDataInitializer());
  WriteLine("***** 使用 ADO.NET EF Code First 的乐趣 *****\n");
  var car1 = new Inventory() { Make = "Yugo", Color = "Brown", PetName = "Brownie" };
  var car2 = new Inventory() { Make = "SmartCar", Color = "Brown", PetName = "Shorty" };
  AddNewRecord(car1);
  AddNewRecord(car2);
  AddNewRecords(new List<Inventory> { car1, car2 });
  PrintAllInventory();
  ReadLine();
}
```

#### 编辑记录

保存对记录的更改同样简单。获取一个 `Inventory` 对象，进行一些更改，然后在 `InventoryRepo` 类上调用 `Save()`。代码如下所示（其中包含一些额外代码，用于沿途输出对象的 `EntityState`）：

```csharp
private static void UpdateRecord(int carId)
{
  using (var repo = new InventoryRepo())
  {
    // 获取汽车，修改它，保存！
    var carToUpdate = repo.GetOne(carId);
    if (carToUpdate != null)
    {
      WriteLine("更改前: " + repo.Context.Entry(carToUpdate).State);
      carToUpdate.Color = "Blue";
      WriteLine("更改后: " + repo.Context.Entry(carToUpdate).State);
      repo.Save(carToUpdate);
      WriteLine("保存后: " + repo.Context.Entry(carToUpdate).State);
    }
  }
}
```

要测试此代码，请在 `Main()` 方法中添加以下内容：

```csharp
static void Main(string[] args)
{
  Database.SetInitializer(new MyDataInitializer());
  WriteLine("***** 使用 ADO.NET EF Code First 的乐趣 *****\n");
  var car1 = new Inventory() { Make = "Yugo", Color = "Brown", PetName = "Brownie" };
  var car2 = new Inventory() { Make = "SmartCar", Color = "Brown", PetName = "Shorty" };
  AddNewRecord(car1);
  AddNewRecord(car2);
  AddNewRecords(new List<Inventory> { car1, car2 });
  UpdateRecord(car1.CarId);
  PrintAllInventory();
  ReadLine();
}
```

#### 使用导航属性

添加一个名为 `ShowAllOrders()` 的方法。在该方法中，为 `OrdersRepo` 类添加一个 `using` 语句。对于从 `GetAll()` 方法返回的每条记录，打印 `itm.Customer.FullName` 和 `itm.Car.PetName` 属性。代码如下所示：

```csharp
private static void ShowAllOrders()
{
  using (var repo = new OrderRepo())
  {
    WriteLine("*********** 待处理订单 ***********");
    foreach (var itm in repo.GetAll())
    {
      WriteLine($"->{itm.Customer.FullName} 正在等待 {itm.Car.PetName}");
    }
  }
}
```

在 `Main()` 方法中添加对该方法的调用。运行程序时，你将得到类似以下的输出（具体输出取决于数据库中当前的数据）：

```
***** 使用 ADO.NET EF Code First 的乐趣 *****

*********** 待处理订单 ***********
-> Dave Brenner 正在等待 Bimmer
-> Matt Walton 正在等待 Zippy
-> Steve Hagen 正在等待 Clunker
-> Pat Walton 正在等待 Pinky
```

如果在运行应用程序时查看“输出”窗口，你会发现对数据库进行了多次单独的调用：一次用于获取所有订单，然后额外调用以获取每个 `Customer` 名称和 `Car PetName`。这是由于本章前面讨论的延迟加载造成的。接下来，你将使用 `InventoryRepo` 进行显式加载。

要从 `Main()` 调用此方法，请添加以下行：

```csharp
ShowAllOrders();
```

## 显式加载

首先为 `System.Data.Entity` 添加一个 `using` 语句。接下来，创建一个名为 `ShowAllOrdersEagerlyFetched()` 的方法。你需要直接针对 `AutoLotEntities` 进行编码，因为你没有用于显式加载数据的 `Repo` 方法。（如果你经常使用此功能，可以将其添加到 `OrderRepo` 类中。）新方法如下所示：

```csharp
private static void ShowAllOrdersEagerlyFetched()
{
  using (var context = new AutoLotEntities())
  {
    WriteLine("*********** 待处理订单 ***********");
    var orders = context.Orders
      .Include(x => x.Customer)
      .Include(y => y.Car)
      .ToList();
    foreach (var itm in orders)
    {
      WriteLine($"->{itm.Customer.FullName} 正在等待 {itm.Car.PetName}");
    }
  }
}
```

要从 `Main()` 调用此方法，请添加以下行：

```csharp
ShowAllOrdersEagerlyFetched();
```

#### 多表操作/隐式事务

回想一下，EF 会自动将所有通过 `SaveChanges` 调用传播的更改纳入一个隐式事务中。复制第 22 章中将记录从 `Customer` 表移动到 `CreditRisk` 表的事务示例非常简单。到目前为止，你编写的仓库一次只处理一个表，因此你需要直接针对上下文进行编码。

首先创建一个名为 `MakeCustomerARisk()` 的方法。此方法会将客户从 `Customers` 表移动到 `CreditRisk` 表。由于没有 `Move()` 方法，你必须将其编码为两步操作。先添加到 `CreditRisk`，然后从 `Customers` 中 `Delete`。当一个实体在一个上下文中被创建时，你必须将其分离，然后连接到新的上下文。这就是在 `Main()` 中将 `EntityState` 设置为 `EntityState.Detached`，然后在新上下文中调用 `Attach()` 的原因。代码如下所示：

```csharp
private static CreditRisk MakeCustomerARisk(Customer customer)
{
  using (var context = new AutoLotEntities())
  {
    context.Customers.Attach(customer);
    context.Customers.Remove(customer);
    var creditRisk = new CreditRisk()
    {
      FirstName = customer.FirstName,
      LastName = customer.LastName
    };
    context.CreditRisks.Add(creditRisk);
    try
    {
      context.SaveChanges();
    }
    catch (DbUpdateException ex)
    {
      WriteLine(ex);
    }
    catch (Exception ex)
    {
      WriteLine(ex);
    }
    return creditRisk;
  }
}
```

为了显示此操作的结果，创建一个名为 `PrintAllCustomersAndCreditRisks()` 的方法。使用现有的仓库类遍历 `Customer` 和 `CreditRisk` 记录。



```csharp
private static void PrintAllCustomersAndCreditRisks()
{
  WriteLine("*********** 客户 ***********");
  using (var repo = new CustomerRepo())
  {
    foreach (var cust in repo.GetAll())
    {
      WriteLine($"->{cust.FirstName} {cust.LastName} 是一位客户。");
    }
  }
  WriteLine("*********** 信用风险 ***********");
  using (var repo = new CreditRiskRepo())
  {
    foreach (var risk in repo.GetAll())
    {
      WriteLine($"->{risk.FirstName} {risk.LastName} 是一个信用风险！");
    }
  }
}
```

从 `Main()` 方法中调用这些方法，并传入一个新的 `Customer` 对象，类似于这样：

```csharp
WriteLine("***** 使用 ADO.NET EF Code First 的乐趣 *****\n");
PrintAllCustomersAndCreditRisks();
var customerRepo = new CustomerRepo();
var customer = customerRepo.GetOne(4);
customerRepo.Context.Entry(customer).State = EntityState.Detached;
var risk = MakeCustomerARisk(customer);
PrintAllCustomersAndCreditRisks();
```

如果其中一个操作（从 `Customer` 中删除或添加到 `CreditRisk`）失败，则两个操作都将失败。

![Image](img/image01664.jpeg) **源代码**  你可以在 `Chapter 23` 子目录中找到 `AutoLotTestDrive` 示例。

## Entity Framework 迁移

你从代码创建了这个版本的 `AutoLotDAL.dll`，然后创建了数据库。每次应用程序运行时，数据库都会通过初始化过程被删除并重新创建。这在开发中效果很好，但一旦你将应用程序部署到生产环境，就不能在用户每次运行应用程序时都删除数据库。如果你的模型发生变化，你需要保持数据库同步。这就是 EF 迁移发挥作用的地方。在创建第一个迁移之前，你将做一些更改来说明问题。首先打开 `Program.cs` 并注释掉以下行：

```csharp
Database.SetInitializer(new MyDataInitializer());
```

![Image](img/image01664.jpeg) **注意**  如前所述，数据初始化器会在每次应用程序运行时或模型更改时删除并重新创建数据库。如果你没有注释掉 `SetInitializer` 这一行，下一节将无法正常工作。

### 更新模型

假设业务部门要求对应用程序进行一些更改，包括并发检查。为此，你将在所有表中添加一个 `Timestamp` 属性（你将在下一节中了解如何使用 EF 进行并发检查）。回想一下数据注释列表，`Timestamp` 属性就是用于此目的的。在 SQL Server 中，`Timestamp` 注释映射到 `RowVersion` 数据类型，在 C# 中由 `byte[]` 数据类型表示。这是你这次对 `Inventory`、`Customer` 和 `Order` 类所做的唯一更改。你还将向 `CreditRisk` 添加 `Timestamp` 属性，但将在下一节中对该类进行一些额外的更改。更新后的 `Inventory`、`Customer` 和 `Order` 类如下所示。

#### Inventory 类

以下是 `Inventory` 类：

```csharp
[Table("Inventory")]
public partial class Inventory
{
  [Key]
  public int CarId { get; set; }

  [StringLength(50)]
  public string Make { get; set; }

  [StringLength(50)]
  public string Color { get; set; }

  [StringLength(50)]
  public string PetName { get; set; }

  [Timestamp]
  public byte[] Timestamp { get; set; }

  public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();
}
```

#### Customer 类

以下是 `Customer` 类：

```csharp
public partial class Customer
{
  [Key]
  public int CustId { get; set; }

  [StringLength(50)]
  public string FirstName { get; set; }

  [StringLength(50)]
  public string LastName { get; set; }

  [Timestamp]
  public byte[] Timestamp { get; set; }

  [NotMapped]
  public string FullName => FirstName + " " + LastName;

  public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();
}
```

#### Order 类

以下是 `Order` 类：

```csharp
public partial class Order
{
  [Key, Required, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
  public int OrderId { get; set; }

  [Required]
  public int CustId { get; set; }

  [Required]
  public int CarId { get; set; }

  [Timestamp]
  public byte[] Timestamp { get; set; }

  [ForeignKey("CustId")]
  public virtual Customer Customer { get; set; }

  [ForeignKey("CarId")]
  public virtual Inventory Car { get; set; }
}
```

#### Credit Risk 类

除了 `Timestamp` 属性之外，你还将使用数据注释在 `FirstName` 和 `LastName` 属性上创建一个唯一索引。由于这是一个复合键，你还需要为索引指定一个名称以及索引中每一列的顺序。在此示例中，索引名称为 `IDX_CreditRisk_Name`，索引的列顺序为 `LastName` 然后是 `FirstName`，并创建为唯一索引。更新后的代码如下所示：

```csharp
public partial class CreditRisk
{
  [Key]
  public int CustId { get; set; }

  [StringLength(50)]
  [Index("IDX_CreditRisk_Name", IsUnique = true, Order = 2)]
  public string FirstName { get; set; }

  [StringLength(50)]
  [Index("IDX_CreditRisk_Name", IsUnique = true, Order = 1)]
  public string LastName { get; set; }

  [Timestamp]
  public byte[] Timestamp { get; set; }
}
```

### 测试应用程序

注释掉 `Program.cs` 中 `Main()` 方法的所有内容，只保留对 `PrintAllInventory()` 的调用（如下面的代码片段所示），然后运行应用程序。

```csharp
static void Main(string[] args)
{
  WriteLine("***** 使用 ADO.NET EF Code First 的乐趣 *****\n");
  PrintAllInventory();
  ReadLine();
}
```

你将收到一个 `System.InvalidOperationException` 异常，并显示以下错误消息：

```
The model backing the 'AutoLotEntities' context has changed since the database was created. Consider using Code First Migrations to update the database (http://go.microsoft.com/fwlink/?LinkId=238269).
```

# 进入 EF 迁移

EF 是如何知道数据库和模型不同步的？在 EF 首次调用数据库之前，它会查找名为 `__MigrationHistory` 的表，并将当前 EF 模型的哈希值与表中存储的最新哈希值进行比较。如果你在服务器资源管理器中打开 `AutoLot` 数据库，你将看到一条记录。这是 EF 在创建数据库时自动创建的。现在你已经更改了模型，你需要创建一个新的迁移条目。

![Image](img/image01664.jpeg) **注意**  当你从现有数据库创建模型时，`__MigrationHistory` 表*不会*被创建（至少在撰写本文时是这样）。为什么这很重要？当你的 `DbContext` 类被实例化，并且在你的自定义代码首次调用数据库之前，EF 会检查迁移历史。由于此表不存在，因此会生成一系列异常。如你所知，异常可能是代价高昂的操作，这可能会导致性能问题。即使你从未计划使用迁移，你也应该按照下一节所述启用迁移。

# 创建基线迁移

首先为你的项目启用迁移。为此，请打开包管理器控制台（用于管理 NuGet 包的命令行工具），方法是选择“视图”![image](img/image01665.jpeg) “其他窗口”![image](img/image01665.jpeg) “包管理器控制台”。确保“默认项目”设置为 `AutoLotDAL`，然后输入 `enable-migrations`，如图 23-12 所示。

![9781484213339_Fig23-12.jpg](img/image01846.jpeg)

图 23-12. 在 AutoLotDAL 上启用迁移



这会创建一个 `Migrations` 文件夹，其中包含两个类：`Configuration.cs` 和 `201510060510505_InitialCreate.cs`。注意：第二个文件的名称基于日期和 CPU 时间，后跟迁移的名称。这种命名格式使 EF 能够按正确的时间顺序运行迁移（如果存在多个迁移）。由于您在启用迁移时未指定名称，因此迁移名称默认为 `InitialCreate`。

打开 `InitialCreate.cs` 类。该类有两个方法，分别名为 `Up()` 和 `Down()`。`Up()` 方法用于将更改应用到数据库，而 `Down()` 方法用于回滚更改。EF 根据您在上一节进行更改之前的模型构建了数据库，并用这些表和字段的哈希值填充了 `__MigrationHistory` 表。如果您检查 `InitialCreate` 类，您会发现 `Timestamp` 字段和 `CreditRisk` 表中的附加索引并未列出。该文件应如下所示：

```
public partial class InitialCreate : DbMigration
{
  public override void Up()
  {
    CreateTable(
      "dbo.CreditRisks",
      c => new
        {
          CustId = c.Int(nullable: false, identity: true),
          FirstName = c.String(maxLength: 50),
          LastName = c.String(maxLength: 50),
        })
        .PrimaryKey(t => t.CustId);

CreateTable(
     "dbo.Customers",
     c => new
       {
         CustId = c.Int(nullable: false, identity: true),
         FirstName = c.String(maxLength: 50),
         LastName = c.String(maxLength: 50),
       })
       .PrimaryKey(t => t.CustId);

CreateTable(
      "dbo.Orders",
      c => new
        {
          OrderId = c.Int(nullable: false, identity: true),
          CustId = c.Int(nullable: false),
          CarId = c.Int(nullable: false),
        })
        .PrimaryKey(t => t.OrderId)
        .ForeignKey("dbo.Inventory", t => t.CarId, cascadeDelete: true)
        .ForeignKey("dbo.Customers", t => t.CustId, cascadeDelete: true)
        .Index(t => t.CustId)
        .Index(t => t.CarId);

CreateTable(
      "dbo.Inventory",
      c => new
        {
          CarId = c.Int(nullable: false, identity: true),
          Make = c.String(maxLength: 50),
          Color = c.String(maxLength: 50),
          PetName = c.String(maxLength: 50),
        })
        .PrimaryKey(t => t.CarId);

}

public override void Down()
  {
    DropForeignKey("dbo.Orders", "CustId", "dbo.Customers");
    DropForeignKey("dbo.Orders", "CarId", "dbo.Inventory");
    DropIndex("dbo.Orders", new[] { "CarId" });
    DropIndex("dbo.Orders", new[] { "CustId" });
    DropTable("dbo.Inventory");
    DropTable("dbo.Orders");
    DropTable("dbo.Customers");
    DropTable("dbo.CreditRisks");
  }
}
```

`Configuration.cs` 类也包含一个方法和一些构造函数代码。构造函数中的代码指示 EF 禁用自动迁移（这是您大多数时候会使用的设置，因为您希望控制迁移的工作方式），并将 `ContextKey`（在基类中）设置为派生 `DbContext` 类的完全限定名称。`Seed()` 方法使您能够向数据库添加数据，您稍后将用到它。

```
internal sealed class Configuration : DbMigrationsConfiguration<AutoLotDAL.EF.AutoLotEntities>
{
  public Configuration()
  {
    AutomaticMigrationsEnabled = false;
    ContextKey = "AutoLotDAL.EF.AutoLotEntities";
  }

protected override void Seed(AutoLotDAL.EF.AutoLotEntities context)
  {
  }
}
```

要创建迁移，请在包管理器控制台中键入 `add-migration TimeStamps`。`add-migration` 指示 EF 获取当前模型的哈希值，并将其与 `__MigrationHistory` 表中最近的哈希值进行比较。第二个参数是迁移的名称，可以是任何内容，但应对您有意义。执行此命令（图 23-13）会在 `Migrations` 文件夹下创建一个新文件，名称为 `<timestamp>_TimeStamps.cs`。

![9781484213339_Fig23-13.jpg](img/image01847.jpeg)

图 23-13. 创建初始迁移

打开新文件（我的文件名为 `201510062307304_TimeStamps.cs`）并检查其内容。同样，它有一个应用更改的 `Up()` 方法和一个回滚更改的 `Down()` 方法。该文件如下所示：

```
public partial class TimeStamps : DbMigration
{
  public override void Up()
  {
    AddColumn("dbo.CreditRisks", "Timestamp",
      c => c.Binary(nullable: false, fixedLength: true, timestamp: true, storeType: "rowversion"));
    AddColumn("dbo.Customers", "Timestamp",
      c => c.Binary(nullable: false, fixedLength: true, timestamp: true, storeType: "rowversion"));
    AddColumn("dbo.Orders", "Timestamp",
      c => c.Binary(nullable: false, fixedLength: true, timestamp: true, storeType: "rowversion"));
    AddColumn("dbo.Inventory", "Timestamp",
      c => c.Binary(nullable: false, fixedLength: true, timestamp: true, storeType: "rowversion"));
    CreateIndex("dbo.CreditRisks", new[] { "LastName", "FirstName" },
      unique: true, name: "IDX_CreditRisk_Name");
  }

public override void Down()
  {
    DropIndex("dbo.CreditRisks", "IDX_CreditRisk_Name");
    DropColumn("dbo.Inventory", "Timestamp");
    DropColumn("dbo.Orders", "Timestamp");
    DropColumn("dbo.Customers", "Timestamp");
    DropColumn("dbo.CreditRisks", "Timestamp");
  }
}
```

最后一项任务是更新数据库。在包管理器控制台中键入 `update-database`，您将收到一条消息，提示迁移已应用。打开服务器资源管理器，并刷新“表”节点。您将看到 `__MigrationHistory` 表。如果您在该表上选择“显示表数据”，您将看到类似于图 23-14 的内容。

![9781484213339_Fig23-14.jpg](img/image01848.jpeg)

图 23-14. `__MigrationHistory` 表的内容

# 为数据库填充种子数据

`Configure.cs` 中的 `Seed()` 方法利用了 `DbSet` 类上的 `AddOrUpdate()` 方法。`AddOrUpdate()` 方法接受两个参数；第一个是表示用于标识要更新的唯一字段的 lambda 表达式，第二个是要在数据库中添加（或更新）的记录。基本语法如下：

```
context.Customers.AddOrUpdate(c=> c.CustId,
    new Customer {CustId = 1, FirstName="Foo",LastName="Bar"});
```

在此示例中，您没有通过主键进行检查，因为它是标识列。您希望确保 `FirstName` 和 `LastName` 的组合是唯一的。要使用复合标识符，您可以创建一个匿名对象来标识这些字段，而不是单个属性，如下所示：

```
context.Customers.AddOrUpdate(c=> new {c.FirstName,c.LastName},
    new Customer { FirstName="Foo",LastName="Bar"});
```

将 `DataInitialize` 类中的代码复制到 `Seed()` 方法中。将 `Add()` 调用更改为 `AddOrUpdate()`，如下所示：

```
protected override void Seed(AutoLotDAL.EF.AutoLotEntities context)
{
  var customers = new List<Customer>
  {
    new Customer {FirstName = "Dave", LastName = "Brenner"},
    new Customer {FirstName = "Matt", LastName = "Walton"},
    new Customer {FirstName = "Steve", LastName = "Hagen"},
    new Customer {FirstName = "Pat", LastName = "Walton"},
    new Customer {FirstName = "Bad", LastName = "Customer"},
  };
  customers.ForEach(x =>
    context.Customers.AddOrUpdate(c=> new { c.FirstName,c.LastName},x));
```


```csharp
var cars = new List<Inventory>
{
    new Inventory {Make = "VW", Color = "Black", PetName = "Zippy"},
    new Inventory {Make = "Ford", Color = "Rust", PetName = "Rusty"},
    new Inventory {Make = "Saab", Color = "Black", PetName = "Mel"},
    new Inventory {Make = "Yugo", Color = "Yellow", PetName = "Clunker"},
    new Inventory {Make = "BMW", Color = "Black", PetName = "Bimmer"},
    new Inventory {Make = "BMW", Color = "Green", PetName = "Hank"},
    new Inventory {Make = "BMW", Color = "Pink", PetName = "Pinky"},
    new Inventory {Make = "Pinto", Color = "Black", PetName = "Pete"},
    new Inventory {Make = "Yugo", Color = "Brown", PetName = "Brownie"},
};
cars.ForEach(x =>
    context.Inventory.AddOrUpdate(i => new { i.Make, i.Color, i.PetName }, x));

var orders = new List<Order>
{
    new Order {Car = cars[0], Customer = customers[0]},
    new Order {Car = cars[1], Customer = customers[1]},
    new Order {Car = cars[2], Customer = customers[2]},
    new Order {Car = cars[3], Customer = customers[3]},
};
orders.ForEach(x =>
     context.Orders.AddOrUpdate(o => new { o.CarId, o.CustId }, x));

context.CreditRisks.AddOrUpdate(c => new { c.FirstName, c.LastName },
    new CreditRisk
    {
        CustId = customers[4].CustId,
        FirstName = customers[4].FirstName,
        LastName = customers[4].LastName,
    });
}
```

`Seed()`方法每次从包管理器控制台运行`update-database`时都会执行。要填充数据库，请打开包管理器控制台，输入`update-database`，然后按回车键。

# 重新审视事务测试

现在，基于客户的名和姓为`CreditRisk`表创建了唯一索引，请更新`MakeACustomerRisk()`方法，将新记录添加两次。由于调用`SaveChanges()`时创建了隐式事务，客户不仅不会（两次）被添加到`CreditRisk`表中，而且也不会从`Customer`表中删除。在调用`SaveChanges()`的代码周围添加一个`try-catch`块，捕获`DbUpdateException`。在`catch`块中，将异常写入控制台。运行应用程序时，您会看到数据库确实没有发生更改，并且异常详细信息已写入控制台窗口。更新后的代码如下所示：

```csharp
private static CreditRisk MakeCustomerARisk(Customer customer)
{
    using (var context = new AutoLotEntities())
    {
        context.Customers.Attach(customer);
        context.Customers.Remove(customer);
        var creditRisk = new CreditRisk()
        {
            FirstName = customer.FirstName,
            LastName = customer.LastName
        };
        context.CreditRisks.Add(creditRisk);
        var creditRiskDupe = new CreditRisk()
        {
            FirstName = customer.FirstName,
            LastName = customer.LastName
        };
        context.CreditRisks.Add(creditRiskDupe);
        try
        {
            context.SaveChanges();
        }
        catch (DbUpdateException ex)
        {
            WriteLine(ex);
        }

        return creditRisk;
    }
}
```

# 并发

多用户应用程序中的一个常见问题是并发问题。如果您的应用程序不检查并发问题，当两个用户更新同一条记录时，最后保存的会覆盖之前的。这对于您的应用程序来说可能完全没问题，但如果不是，EF 和 SQL Server 提供了一种方便的机制来检查并发冲突。

当您在前面的部分中将时间戳属性添加到模型类时，它改变了 EF 构建和运行从数据库更新或删除数据的查询的方式。删除调用不再仅查找主键（`CarId`），还会查找`Timestamp`。例如，生成的 SQL 如下所示：

```sql
Execute NonQuery "DELETE [dbo].[Inventory] WHERE (([CarId] = @0) AND ([Timestamp] = @1))"
```

EF 自动将时间戳作为`WHERE`子句的一部分添加到删除操作中。这可以防止一个用户（或进程）覆盖另一个用户（或进程）的更改。如果删除调用使用的不是记录的最新版本，则不会更新任何内容，并且会引发`DbUpdateConcurrencyException`。

## 更正存储库

存储库中的`Delete(int id)`和`DeleteAsync(int id)`方法现在每次调用都会失败，因为没有传入`Timestamp`。首先更正`IRepo<T>`接口中的方法定义，使其接受一个时间戳值。更新后的代码如下所示：

```csharp
int Delete(int id, byte[] timeStamp);
Task<int> DeleteAsync(int id, byte[] timeStamp);
```

现在更新所有存储库以利用新的方法签名。来自`InventoryRepo`类的相关代码如下所示（其余存储库遵循相同的模式，更新后的代码可以在示例下载中找到）：

```csharp
public int Delete(int id, byte[] timeStamp)
{
    Context.Entry(new Inventory()
    {
        CarId = id,
        Timestamp = timeStamp
    }).State = EntityState.Deleted;
    return SaveChanges();
}

public Task<int> DeleteAsync(int id, byte[] timeStamp)
{
    Context.Entry(new Inventory()
    {
        CarId = id,
        Timestamp = timeStamp
    }).State = EntityState.Deleted;
    return SaveChangesAsync();
}
```

# 测试并发

以下代码演示了对`Inventory`记录的并发检查。它模拟了两个不同的用户更新同一条记录。当用户从数据库获取记录时，时间戳是相同的。当一个用户更新其记录时，时间戳会被 SQL Server 更新，但第二个用户尚未刷新其对象，因此时间戳值仍然是原始值。当该用户尝试保存记录时，时间戳不匹配，`SaveChanges`调用不会更新任何记录，并抛出异常。更新后的代码如下所示：

```csharp
private static void UpdateRecordWithConcurrency()
{
    var car = new Inventory()
    { Make = "Yugo", Color = "Brown", PetName = "Brownie" };
    AddNewRecord(car);
    var repo1 = new InventoryRepo();
    var car1 = repo1.GetOne(car.CarId);
    car1.PetName = "Updated";

    var repo2 = new InventoryRepo();
    var car2 = repo2.GetOne(car.CarId);
    car2.Make = "Nissan";

    repo1.Save(car1);
    try
    {
        repo2.Save(car2);
    }
    catch (DbUpdateConcurrencyException ex)
    {
        WriteLine(ex);
    }
    RemoveRecordById(car1.CarId, car1.Timestamp);
}
```

所有这些代码只是暴露了问题。您仍然需要决定在发生并发错误时该怎么做。这将取决于您的具体业务需求。

# 拦截

本章关于 EF 的最后一个主题是拦截。正如您在前面的示例中所看到的，数据从数据存储移动到对象模型，反之亦然，幕后发生了很多“魔法”。拦截是在过程的不同阶段运行代码的过程。

### IDbCommandInterceptor 接口

这一切都始于`IDbCommandInterceptor`接口，如下所示：

```csharp
public interface IDbCommandInterceptor : IDbInterceptor
{
    void NonQueryExecuted(DbCommand command,
        DbCommandInterceptionContext<int> interceptionContext);
    void NonQueryExecuting(DbCommand command,
        DbCommandInterceptionContext<int> interceptionContext);
    void ReaderExecuted(DbCommand command,
        DbCommandInterceptionContext<DbDataReader> interceptionContext);
    void ReaderExecuting(DbCommand command,
        DbCommandInterceptionContext<DbDataReader> interceptionContext);
    void ScalarExecuted(DbCommand command,
        DbCommandInterceptionContext<object> interceptionContext);
    void ScalarExecuting(DbCommand command,
        DbCommandInterceptionContext<object> interceptionContext);
}
```


从名称上你大概可以推断出，这个接口包含了一些方法，这些方法会在特定事件发生之前和之后被 EF 调用。例如，`ReaderExecuting()` 方法恰好在读取器*执行之前*被调用，而 `ReaderExecuted()` 方法恰好在读取器*执行之后*被调用。在这个示例中，你只需在每个方法中向控制台写入信息。在生产系统中，逻辑会更符合你的实际需求。

## 向 AutoLotDAL 添加拦截功能

在 `AutoLotDAL` 项目中新建一个名为 `Interception` 的文件夹，并在该文件夹中新建一个名为 `ConsoleWriterInterceptor` 的类。将类设为公开，添加 `System.Data.Entity.Infrastructure.Interception` 作为 `using` 指令，并继承 `IDbCommandInterceptor` 接口。实现缺失的成员后，你的代码应该如下所示：

```
public class ConsoleWriterInterceptor : IDbCommandInterceptor
{
  public void NonQueryExecuting(DbCommand command,
    DbCommandInterceptionContext<int> interceptionContext)
  {
  }

public void NonQueryExecuted(DbCommand command,
    DbCommandInterceptionContext<int> interceptionContext)
  {
  }

public void ReaderExecuting(DbCommand command,
    DbCommandInterceptionContext<DbDataReader> interceptionContext)
  {
  }

public void ReaderExecuted(DbCommand command,
    DbCommandInterceptionContext<DbDataReader> interceptionContext)
  {
  }

public void ScalarExecuting(DbCommand command,
    DbCommandInterceptionContext<object> interceptionContext)
  {
  }

public void ScalarExecuted(DbCommand command,
    DbCommandInterceptionContext<object> interceptionContext)
  {
  }
}
```

为了保持示例简单，你只需向控制台写入调用是否为异步以及命令的文本。添加 `static System.Console` 的 `using` 指令，并添加一个名为 `WriteInfo()` 的私有方法，该方法接受一个 `bool` 和一个 `string` 参数。代码如下：

```
private void WriteInfo(bool isAsync, string commandText)
{
    WriteLine($"IsAsync: {isAsync}, Command Text: {commandText}");
}
```

在接口的每个方法中，添加对 `WriteInfo()` 方法的调用，如下所示：

```
WriteInfo(interceptionContext.IsAsync,command.CommandText);
```

## 注册拦截器

拦截器可以通过代码或在应用程序配置文件中注册。通过代码注册可以将它们与配置文件的更改隔离开，从而确保它们始终被注册。如果你需要更高的灵活性，配置文件可能是更好的选择。在本示例中，你将通过代码注册拦截器。

打开 `AutoLotEntities.cs` 类，并添加以下 `using` 指令：

```
using System.Data.Entity.Infrastructure;
using System.Data.Entity.Infrastructure.Interception;
```

接下来，在构造函数中添加以下代码行：

```
DbInterception.Add(new ConsoleWriterInterceptor());
```

执行本章前面某个测试方法，你将看到日志记录器向控制台写入的额外输出。这是一个简单的示例，但展示了拦截器类的功能。

![Image](img/image01664.jpeg) **注意** `DbCommandInterceptionContext<T>` 包含的内容远比你在此处探索的要多。请查阅 .NET Framework 4.6 SDK 文档以获取更多信息。

## 添加 DatabaseLogger 拦截器

如果你只想进行简单的日志记录，EF 现在附带了一个内置的日志记录拦截器。要添加此功能，首先打开 `AutoLotEntities.cs` 类，并注释掉你的控制台日志记录器。添加一个类型为 `DatabaseLogger`（位于 `System.Data.Entity.Infrastructure.Interception` 命名空间中）的静态只读成员。构造函数接受两个参数；第一个是日志文件的文件名，第二个是可选的，指示是否应追加日志（默认为 false）。在构造函数中，调用拦截器的 `StartLogging()` 方法，并将该实例添加到拦截器列表中。更新后的代码如下所示：

```
static readonly DatabaseLogger DatabaseLogger =
  new DatabaseLogger("sqllog.txt", true);
public AutoLotEntities() : base("name=AutoLotConnection")
{
  //DbInterception.Add(new ConsoleWriterInterceptor());
  DatabaseLogger.StartLogging();
  DbInterception.Add(DatabaseLogger);
}
```

最后一个更改是利用 `DbContext` 对 `IDisposable` 模式的实现来停止日志记录并移除拦截器。代码如下所示：

```
protected override void Dispose(bool disposing)
{
  DbInterception.Remove(DatabaseLogger);
  DatabaseLogger.StopLogging();
  base.Dispose(disposing);
}
```

## ObjectMaterialized 和 SavingChanges 事件

`ObjectContext` 类包含两个事件：`ObjectMaterialized` 和 `SavingChanges`。只要这些事件能满足你的需求，它们就能让你免于创建拦截器！`ObjectMaterialized` 事件在从数据存储中重新构建对象时触发，而 `SavingChanges` 事件在对象数据即将传播到数据存储时发生，即在上下文中调用 `SaveChanges()` 方法之后。

### 访问对象上下文

回想一下，上下文派生自 `DbContext` 类。幸运的是，它还扩展了 `IObjectContextAdapter` 接口。要获取 `ObjectContext`，你需要将 `AutoLotEntities` 强制转换为 `IObjectContextAdapter`。在构造函数中像这样操作：

```
public AutoLotEntities(): base("name=AutoLotConnection")
{
  //拦截器代码
  var context = (this as IObjectContextAdapter).ObjectContext;
  context.ObjectMaterialized += OnObjectMaterialized;
  context.SavingChanges += OnSavingChanges;
}

private void OnSavingChanges(object sender, EventArgs eventArgs)
{
}

private void OnObjectMaterialized(object sender,
System.Data.Entity.Core.Objects.ObjectMaterializedEventArgs e)
{
}
```

### ObjectMaterialized

`ObjectMaterialized` 事件的参数提供了对正在重新构建的实体的访问。虽然本章不会用到此事件，但在第 30 章中会用到。目前，只需知道此事件在 EF 填充模型类的属性之后、上下文将其提供给调用代码之前立即触发即可。

### SavingChanges

如前所述，`SavingChanges` 事件恰好在调用 `SaveChanges()` 方法（在 `DbContext` 上）之后、数据库更新之前触发。通过访问传递给事件处理程序的 `ObjectContext`，可以通过 `DbContext` 上的 `ObjectStateEntry` 属性访问事务中的所有实体。表 23-6 显示了一些关键属性。

表 23-6. ObjectStateEntry 的关键成员

| DbContext 的成员 | 生命周期含义 |
| --- | --- |
| `CurrentValues` | 实体属性的当前值 |
| `OriginalValues` | 实体属性的原始值 |
| `Entity` | `ObjectStateEntry` 对象所代表的实体 |
| `State` | 实体的当前状态（例如，Modified、Added、Deleted） |

`ObjectStateEntry` 还公开了一组可用于实体的方法。表 23-7 列出了其中一些方法。

表 23-7. ObjectStateEntry 的关键方法

| DbContext 的成员 | 生命周期含义 |
| --- | --- |
| `AcceptChanges` | 接受当前值作为原始值 |
| `ApplyCurrentValues` | 将当前值设置为与提供的对象匹配 |
| `ApplyOriginalValues` | 将原始值设置为与提供的对象匹配 |
| `ChangeState` | 更新实体的状态 |
| `GetModifiedProperties` | 返回所有已更改属性的名称 |
| `IsPropertyChanges` | 检查特定属性是否有更改 |
| `RejectPropertyChanges` | 实体的当前状态（例如，Modified、Added、Deleted） |

这允许你编写代码来拒绝对车辆颜色的任何更改，例如当颜色为红色时，如下所示：



```csharp
private void OnSavingChanges(object sender, EventArgs eventArgs)
{
  //Sender 的类型是 ObjectContext。可以获取当前值和原始值，并根据需要取消/修改保存操作。
  var context = sender as ObjectContext;
  if (context == null) return;
  foreach (ObjectStateEntry item in
    context.ObjectStateManager.GetObjectStateEntries(
      EntityState.Modified | EntityState.Added))
  {
    //在此处执行重要操作
    if ((item.Entity as Inventory)!=null)
    {
      var entity = (Inventory) item.Entity;
      if (entity.Color == "Red")
      {
        item.RejectPropertyChanges(nameof(entity.Color));
      }
    }
  }
}
```

![Image](img/image01664.jpeg) **源代码** 你可以在 `Chapter 23` 子目录中找到更新后的 `AutoLotDAL` 示例。

# 部署到 SQL Server

作为最后一步，你将把数据库部署到 SQL Server Express。这只需更改连接字符串并执行 `update-database` 即可！打开 `AutoLotDAL` 中的 `App.config` 文件，并更新连接字符串以指向 SQL Server Express。注意：我还更改了默认目录的名称，因为 SQL Express 中已有一个 `AutoLot` 数据库。确切的字符串取决于你安装 SQL Server 的方式，但应该类似于这样：

```xml
<connectionStrings>
  <add name="AutoLotConnection" connectionString="data source=.\SQLEXPRESS2014;initial catalog=AutoLot2;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
</connectionStrings>
```

当你运行 `update database` 时，你将看到更新正在应用（如图 23-15 所示）。

![9781484213339_Fig23-15.jpg](img/image01849.jpeg)

**图 23-15.** 部署到 SQL Server Express

![Image](img/image01664.jpeg) **源代码** 如果迁移未执行，可能是包管理器控制台将控制台应用作为目标项目。你可以指定以下内容来解决此问题：`Update-Database -ProjectName AutoLotDAL -StartUpProjectName AutoLotDAL`

## 总结

在过去的三个章节中，你学习了使用 ADO.NET 进行数据操作的三种方法，具体来说是连接层、断开连接层和实体框架。每种方法都有其优点，你的许多应用程序可能会同时使用它们的不同方面。当然，你只是浅尝了 ADO.NET 技术集中的所有主题。要更深入地研究本书中介绍的任何主题（以及检查许多相关项目），我建议查阅 .NET Framework 4.6 SDK 文档。

本章通过研究实体框架的角色，结束了对使用 ADO.NET 进行数据库编程的正式探讨。EF 允许你针对一个与业务领域紧密映射的概念模型进行编程。虽然你可以以任何方式重塑实体，但 EF 运行时会确保更改后的数据映射到正确的物理表数据。

在此过程中，你了解了数据注解，这是描述领域模型和数据库模型之间映射的一种方式。你了解了 EF 如何处理事务；创建、保存和删除数据；以及实体状态如何与之配合。

然后，你使用数据库迁移来保持模型更改与数据库同步，检查了并发错误，并添加了日志记录和拦截。最后，在测试驱动 `AutoLotDAL.dll` 的过程中，你演练了许多不同的示例。

# 第 24 章

![image](img/image01666.jpeg)

## 介绍 LINQ to XML

作为一名 .NET 开发人员，你必定会在许多地方遇到基于 XML 的数据。应用程序和基于 Web 的配置文件将信息存储为 XML。Windows Presentation Foundation 使用基于 XML 的语法（XAML）来表示桌面 GUI。ADO.NET `DataSet` 可以轻松地将数据保存为（或加载）XML。甚至 Windows Communication Foundation 也将许多设置存储为格式良好的字符串，即 XML。

尽管 XML 确实无处不在，但如果你不精通大量的 XML 技术（XPath、XQuery、XSLT、DOM、SAX 等），那么使用 XML 进行编程历来都是繁琐、冗长且复杂的。自 .NET 平台诞生以来，微软就提供了一个名为 `System.Xml.dll` 的特定程序集，专门用于处理 XML 文档。该二进制文件中包含许多用于各种 XML 编程技术的命名空间和类型，以及一些 .NET 特定的 XML API，例如 `XmlReader`/`XmlWriter` 类。

如今，大多数 .NET 程序员更喜欢使用 LINQ to XML API 与 XML 数据进行交互。正如你将在本章中看到的，LINQ to XML 编程模型允许你在代码中捕获 XML 数据的结构，并提供了一种更简单的方法来创建、操作、加载和保存 XML 数据。虽然你可以将 LINQ to XML 仅仅用作一种更简单的创建 XML 文档的方法，但你也可以轻松地将 LINQ 查询表达式融入其中，以快速查询文档中的信息。

## 两种 XML API 的故事

当 .NET 平台首次推出时，程序员能够使用 `System.Xml.dll` 程序集中的类型来操作 XML 文档。使用其中包含的命名空间和类型，你可以在内存中生成 XML 数据并将其保存到磁盘存储。此外，`System.Xml.dll` 程序集还提供了允许你将 XML 文档加载到内存中、在 XML 文档中搜索特定节点、根据给定架构验证文档以及其他常见编程任务的类型。

虽然这个原始库已成功用于许多 .NET 项目，但使用这些类型有点繁琐（客气地说），因为编程模型与 XML 文档本身的结构无关。例如，假设你需要在内存中构建一个 XML 文件并将其保存到文件系统。如果你使用 `System.Xml.dll` 的类型，你可能会编写如下代码（如果你想跟着做，请创建一个名为 `LinqToXmlFirstLook` 的新控制台应用程序项目，并导入 `System.Xml` 命名空间）：

```csharp
private static void BuildXmlDocWithDOM()
{
 // 在内存中创建一个新的 XML 文档。
 XmlDocument doc = new XmlDocument();

// 用名为 <Inventory> 的根元素填充此文档。
 XmlElement inventory = doc.CreateElement("Inventory");

// 现在，创建一个名为 <Car> 的子元素，并带有一个 ID 属性。
 XmlElement car = doc.CreateElement("Car");
 car.SetAttribute("ID", "1000");

// 在 <Car> 元素内构建数据。
 XmlElement name = doc.CreateElement("PetName");
 name.InnerText = "Jimbo";
 XmlElement color = doc.CreateElement("Color");
 color.InnerText = "Red";
 XmlElement make = doc.CreateElement("Make");
 make.InnerText = "Ford";

// 将 <PetName>、<Color> 和 <Make> 添加到 <Car> 元素。
 car.AppendChild(name);
 car.AppendChild(color);
 car.AppendChild(make);

// 将 <Car> 元素添加到 <Inventory> 元素。
 inventory.AppendChild(car);

// 将完整的 XML 插入到 XmlDocument 对象中，并保存到文件。
 doc.AppendChild(inventory);
 doc.Save("Inventory.xml");
}
```

如果你调用此方法，你将看到 `Inventory.xml` 文件（位于 `bin\Debug` 文件夹中）包含以下数据：

```xml
<Inventory>
 <Car ID="1000">
  <PetName>Jimbo</PetName>
  <Color>Red</Color>
  <Make>Ford</Make>
 </Car>
</Inventory>
```



虽然这个方法按预期工作，但有几个观察点值得注意。首先，`System.Xml.dll`的编程模型是微软对 W3C 文档对象模型（DOM）规范的实现。在此模型下，XML 文档是从下往上创建的：先创建文档，然后创建子元素，最后将元素添加到文档中。为了在代码中实现这一点，你需要编写大量基于`XmlDocument`和`XmlElement`类（以及其他类）的函数调用。

在这个示例中，构建这个简单的 XML 文档用了 16 行代码（不包括代码注释）。如果你需要使用`System.Xml.dll`程序集构建更复杂的文档，最终可能会产生大量代码。虽然你可以通过各种循环或决策结构来构建节点以简化代码，但事实是，代码主体中几乎没有关于最终 XML 树的可视化指示。

### LINQ to XML：更好的 DOM

LINQ to XML API 是创建、操作和查询 XML 文档的另一种方式，它采用比`System.Xml` DOM 模型更函数式的方法。你不是通过逐个组装元素并通过一系列函数调用来更新 XML 树来构建 XML 文档，而是可以编写自上而下的代码，如下所示：

```csharp
private static void BuildXmlDocWithLINQToXml()
{
  // 以更"函数式"的方式创建 XML 文档。
  XElement doc =
   new XElement("Inventory",
    new XElement("Car", new XAttribute("ID", "1000"),
      new XElement("PetName", "Jimbo"),
      new XElement("Color", "Red"),
      new XElement("Make", "Ford")
    )
  );

  // 保存到文件。
  doc.Save("InventoryWithLINQ.xml");
}
```

在这里，你使用了`System.Xml.Linq`命名空间中的一组新类型，特别是`XElement`和`XAttribute`。如果你调用此方法，你会发现创建了相同的 XML 数据，但这次省去了很多麻烦。请注意，通过一些仔细的缩进，你的源代码具有与生成的 XML 文档相同的整体结构。这本身就很有用，但还要注意，你的代码量比之前的示例少得多（根据代码的间距，你节省了大约十行！）

在这里，你没有使用任何 LINQ 查询表达式，而只是使用了`System.Xml.Linq`命名空间的类型来生成内存中的 XML 文档，然后将其保存到文件。实际上，你将 LINQ to XML 用作更好的 DOM。正如你将在本章后面看到的，`System.Xml.Linq`的类具有 LINQ 感知能力，并且可以成为你在第 12 章中学到的同类 LINQ 查询的目标。

随着你对 LINQ to XML 的了解加深，你很可能会发现它比.NET 最初的 XML 库更容易使用。这并不是说你永远不会使用原始`System.Xml.dll`库的命名空间；但是，在新项目中选择使用`System.Xml.dll`的次数很可能会显著减少。

### VB 字面量语法：更好的 LINQ to XML

在你开始正式通过 C#学习 LINQ to XML 之前，我想简要提一下，Visual Basic 语言将此 API 的函数式方法提升到了一个新的水平。在 VB 中，你可以定义*XML 字面量*，它允许你将`XElement`直接分配给代码中的内联 XML 标记流。假设你有一个 VB 项目，你可以构建以下方法：

```vb
Public Class XmlLiteralExample
 Public Sub MakeXmlFileUsingLiterals()
  ' 注意，我们可以将 XML 数据内联到 XElement 中。
  Dim doc As XElement =
   <Inventory>
    <Car ID="1000">
     <PetName>Jimbo</PetName>
     <Color>Red</Color>
     <Make>Ford</Make>
    </Car>
   </Inventory>

  ' 保存到文件。
  doc.Save("InventoryVBStyle.xml")
 End Sub
End Class
```

VB 编译器处理 XML 字面量后，它会将 XML 数据映射到正确的底层 LINQ to XML 对象模型中。事实上，当你在 VB 项目中使用 LINQ to XML 时，IDE 已经理解你的 XML 字面量语法只是相关代码的简写表示法。在图 24-1 中，请注意如何将点运算符应用于`</Inventory>`结束标记，并看到与将点运算符应用于强类型`XElement`时相同的成员。

![9781484213339_Fig24-01.jpg](img/image01850.jpeg)

图 24-1. VB XML 字面量语法是使用 LINQ to XML 对象模型的简写表示法

虽然本书是关于 C#编程语言的，但很少有开发者会否认 VB 的 XML 支持非常出色。即使你是那种无法想象在日常开发中使用 BASIC 系列语言的开发者，我也鼓励你使用.NET Framework 4.6 SDK 文档查看 VB 字面量语法。你可能会发现自己将 XML 数据处理例程隔离到一个专用的`*.dll`中，仅仅是为了使用 VB 来做到这一点！

## System.Xml.Linq 命名空间的成员

有点令人惊讶的是，核心 LINQ to XML 程序集（`System.Xml.Linq.dll`）在三个不同的命名空间中定义了少量类型，具体是`System.Xml.Linq`、`System.Xml.Schema`和`System.Xml.XPath`（参见图 24-2）。

![9781484213339_Fig24-02.jpg](img/image01851.jpeg)

图 24-2. `System.Xml.Linq.dll`的命名空间

核心命名空间`System.Xml.Linq`包含一组可管理的类，这些类表示 XML 文档的各个方面（其元素及其属性、XML 命名空间、XML 注释、处理指令等）。表 24-1 记录了`System.Xml.Linq`的核心成员。

表 24-1. `System.Xml.Linq`命名空间的选定成员

| `System.Xml.Linq`的成员 | 含义 |
| --- | --- |
| `XAttribute` | 表示给定 XML 元素上的 XML 属性。 |
| `XCData` | 表示 XML 文档中的 CDATA 部分。CDATA 部分中的信息表示 XML 文档中必须包含但不符 XML 语法规则的数据（例如，脚本代码）。 |
| `XComment` | 表示 XML 注释。 |
| `XDeclaration` | 表示 XML 文档的打开声明。 |
| `XDocument` | 表示整个 XML 文档。 |
| `XElement` | 表示 XML 文档中的给定元素，包括根元素。 |
| `XName` | 表示 XML 元素或 XML 属性的名称。 |
| `XNamespace` | 表示 XML 命名空间。 |
| `XNode` | 表示 XML 树中节点（元素、注释、文档类型、处理指令或文本节点）的抽象概念。 |
| `XProcessingInstruction` | 表示 XML 处理指令。 |
| `XStreamingElement` | 表示支持延迟流式输出的 XML 树中的元素。 |

图 24-3 显示了关键类类型的继承链。

![9781484213339_Fig24-03.jpg](img/image01852.jpeg)

图 24-3. LINQ to XML 核心类层次结构

## LINQ to XML 轴方法

除了`X*`类之外，`System.Xml.Linq`还定义了一个名为`Extensions`的类，它（当然）定义了一组扩展方法，这些方法通常扩展`IEnumerable<T>`，其中`T`是`XNode`或`XContainer`的某个后代。表 24-2 记录了一些需要注意的重要扩展方法（正如你将看到的，这些方法在你想要使用 LINQ 查询时非常有用）。

表 24-2. LINQ to XML `Extensions`类的选定成员



| 扩展成员 | 含义 |
| --- | --- |
| `Ancestors<T>()` | 返回一个经过筛选的元素集合，其中包含源集合中每个节点的所有上级元素。 |
| `Attributes()` | 返回一个经过筛选的集合，其中包含源集合中每个元素的所有属性。 |
| `DescendantNodes<T>()` | 返回一个集合，其中包含源集合中每个文档和元素的所有后代节点。 |
| `Descendants<T>` | 返回一个经过筛选的元素集合，其中包含源集合中每个元素和文档的所有后代元素。 |
| `Elements<T>` | 返回一个集合，其中包含源集合中每个元素和文档的所有子元素。 |
| `Nodes<T>` | 返回一个集合，其中包含源集合中每个文档和元素的所有子节点。 |
| `Remove()` | 从父元素中移除源集合中的每个属性。 |
| `Remove<T>()` | 从源集合中移除所有出现的指定节点。 |

顾名思义，这些方法允许你查询已加载的 XML 树，以查找元素、属性及其值。这些方法统称为*轴方法*，或简称为*轴*。你可以将这些方法直接应用于节点树的各个部分，或使用它们来构建更复杂的 LINQ 查询。

![Image](img/image01664.jpeg) **注意** 抽象的 `XContainer` 类支持许多与 `Extensions` 成员同名的方法。`XContainer` 是 `XElement` 和 `XDocument` 的父类；因此，它们都支持相同的整体功能。

你将在本章中看到使用其中一些轴方法的示例。不过，这里有一个快速示例：

```
private static void DeleteNodeFromDoc()
{
 XElement doc =
  new XElement("Inventory",
   new XElement("Car", new XAttribute("ID", "1000"),
    new XElement("PetName", "Jimbo"),
    new XElement("Color", "Red"),
    new XElement("Make", "Ford")
  )
 );

// 从树中删除 PetName 元素。
 doc.Descendants("PetName").Remove();
 Console.WriteLine(doc);
}
```

如果你调用此方法，你将看到以下“修剪过”的 XML 树：

```
<Inventory>
 <Car ID="1000">
  <Color>Red</Color>
  <Make>Ford</Make>
 </Car>
</Inventory>
```

## XName（和 XNamespace）的奇特之处

如果你检查 LINQ to XML 轴方法（或 `XContainer` 的同名成员）的签名，你会注意到它们通常要求你指定一个看起来像是 `XName` 的对象。考虑一下 `XContainer` 定义的 `Descendants()` 方法的以下签名：

```
public IEnumerable<XElement> Descendants(XName name)
```

`XName` 之所以“奇特”，是因为你实际上永远不会在代码中直接使用它。事实上，由于该类没有公共构造函数，你无法创建 `XName` 对象，如下所示：

```
// 错误！无法创建 XName 对象！
doc.Descendants(new XName("PetName")).Remove();
```

如果你查看 `XName` 的正式定义，你会发现该类定义了一个自定义隐式转换运算符（有关定义自定义转换运算符的信息，请参阅第 11 章），该运算符会将一个简单的 `System.String` 映射到正确的 `XName` 对象。

```
// 我们实际上在后台创建了一个 XName！
doc.Descendants("PetName").Remove();
```

![Image](img/image01664.jpeg) **注意** `XNamespace` 类也支持相同风格的隐式字符串转换。

好消息是，在使用这些轴方法时，你可以使用文本值来表示元素或属性的名称，并让 LINQ to XML API 将你的 `string` 数据映射到必要的对象类型。

![Image](img/image01664.jpeg) **源代码** `LinqToXmlFirstLook` 示例可以在 `Chapter 24` 子目录中找到。

## 使用 XElement 和 XDocument

让我们通过一个名为 `ConstructingXmlDocs` 的新控制台应用程序项目继续研究 LINQ to XML。创建项目后，将 `System.Xml.Linq` 命名空间导入到你的初始代码文件中。正如你已经看到的，`XDocument` 在 LINQ to XML 编程模型中表示整个 XML 文档，因为它可用于定义根元素以及所有包含的元素、处理指令和 XML 声明。以下是使用 `XDocument` 构建 XML 数据的另一个示例：

```
static void CreateFullXDocument()
{
 XDocument inventoryDoc =
  new XDocument(
   new XDeclaration("1.0", "utf-8", "yes"),
   new XComment("Current Inventory of cars!"),
   new XProcessingInstruction("xml-stylesheet",
    "href=’MyStyles.css’ title=’Compact’ type=’text/css’"),
   new XElement("Inventory",
    new XElement("Car", new XAttribute("ID", "1"),
     new XElement("Color", "Green"),
     new XElement("Make", "BMW"),
     new XElement("PetName", "Stan")
    ),
    new XElement("Car", new XAttribute("ID", "2"),
     new XElement("Color", "Pink"),
     new XElement("Make", "Yugo"),
     new XElement("PetName", "Melvin")
    )
   )
  );

// 保存到磁盘。
 inventoryDoc.Save("SimpleInventory.xml");
}
```

再次注意，`XDocument` 对象的构造函数实际上是一个由其他 LINQ to XML 对象组成的树。此处调用的构造函数将 `XDeclaration` 作为第一个参数，后跟一个 `object` 参数数组（回想一下，C# 参数数组允许你传入一个逗号分隔的参数列表，这些参数会为你打包成一个数组）：

```
public XDocument(System.Xml.Linq.XDeclaration declaration, params object[] content)
```

如果你从 `Main()` 调用此方法，你将在 `SimpleInventory.xml` 文件中看到以下数据：

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<!--Current Inventory of cars!-->
<?xml-stylesheet href=’MyStyles.css’ title=’Compact’ type=’text/css’?>
<Inventory>
 <Car ID="1">
  <Color>Green</Color>
  <Make>BMW</Make>
  <PetName>Stan</PetName>
 </Car>
 <Car ID="2">
  <Color>Pink</Color>
  <Make>Yugo</Make>
  <PetName>Melvin</PetName>
 </Car>
</Inventory>
```

事实证明，任何 `XDocument` 的默认 XML 声明都是使用 UTF-8 编码、XML 版本 1.0 的独立文档。因此，你可以完全删除 `XDeclaration` 对象的创建，最终得到相同的数据；鉴于几乎每个文档都需要相同的声明，使用 `XDeclaration` 通常并不常见。

如果你不需要定义处理指令或自定义 XML 声明，你可以完全避免使用 `XDocument`，而直接使用 `XElement`。请记住，`XElement` 可用于表示 XML 文档的根元素和所有子对象。因此，你可以像这样生成一个带有注释的库存项目列表：

```
static void CreateRootAndChildren()
{
 XElement inventoryDoc =
  new XElement("Inventory",
  new XComment("Current Inventory of cars!"),
   new XElement("Car", new XAttribute("ID", "1"),
   new XElement("Color", "Green"),
   new XElement("Make", "BMW"),
   new XElement("PetName", "Stan")
  ),
  new XElement("Car", new XAttribute("ID", "2"),
   new XElement("Color", "Pink"),
   new XElement("Make", "Yugo"),
   new XElement("PetName", "Melvin")
   )
  );

// 保存到磁盘。
  inventoryDoc.Save("SimpleInventory.xml");
}
```

输出几乎相同，只是没有针对假设样式表的自定义处理指令。

```
<?xml version="1.0" encoding="utf-8"?>
<Inventory>
 <!--Current Inventory of cars!-->
 <Car ID="1">
  <Color>Green</Color>
  <Make>BMW</Make>
  <PetName>Stan</PetName>
 </Car>
 <Car ID="2">
  <Color>Pink</Color>
  <Make>Yugo</Make>
  <PetName>Melvin</PetName>
</Car>
</Inventory>
```

### 从数组和容器生成文档



到目前为止，你一直在使用固定的硬编码构造函数值来构建 XML 文档。更常见的情况是，你需要通过读取数组、ADO.NET 对象、文件数据或其他来源来生成 `XElement`（或 `XDocument`）。将内存中的数据映射到新的 `XElement` 的一种方法是使用一组标准的 `for` 循环将数据移入 LINQ to XML 对象模型。虽然这确实可行，但更简洁的做法是直接在 `XElement` 的构造过程中嵌入一个 LINQ 查询。

假设你有一个匿名类的匿名数组（仅为了减少本例的代码量；任何数组、`List<T>` 或其他容器都可以）。你可以像这样将数据映射到 `XElement`：

```
static void MakeXElementFromArray()
{
 // 创建一个匿名类型的匿名数组。
  var people = new[] {
   new { FirstName = "Mandy", Age = 32},
   new { FirstName = "Andrew", Age = 40 },
   new { FirstName = "Dave", Age = 41 },
   new { FirstName = "Sara", Age = 31}
};

XElement peopleDoc =
 new XElement("People",
  from c in people select new XElement("Person", new XAttribute("Age", c.Age),
              new XElement("FirstName", c.FirstName))
 );
 Console.WriteLine(peopleDoc);
}
```

这里，`peopleDoc` 对象定义了根元素 `<People>`，其内容来自一个 LINQ 查询的结果。这个 LINQ 查询根据 `people` 数组中的每一项创建新的 `XElement`。如果这个嵌入的查询看起来有点费眼，你可以将其分解为明确的步骤，如下所示：

```
static void MakeXElementFromArray()
{
 // 创建一个匿名类型的匿名数组。
 var people = new[] {
  new { FirstName = "Mandy", Age = 32},
  new { FirstName = "Andrew", Age = 40 },
  new { FirstName = "Dave", Age = 41 },
  new { FirstName = "Sara", Age = 31}
};

var arrayDataAsXElements = from c in people
  select
   new XElement("Person",
    new XAttribute("Age", c.Age),
    new XElement("FirstName", c.FirstName));
  XElement peopleDoc = new XElement("People", arrayDataAsXElements);
  Console.WriteLine(peopleDoc);
}
```

无论哪种方式，输出结果都是一样的。

```
<People>
 <Person Age="32">
  <FirstName>Mandy</FirstName>
 </Person>
 <Person Age="40">
  <FirstName>Andrew</FirstName>
 </Person>
 <Person Age="41">
  <FirstName>Dave</FirstName>
 </Person>
 <Person Age="31">
  <FirstName>Sara</FirstName>
 </Person>
</People>
```

### 加载和解析 XML 内容

`XElement` 和 `XDocument` 类型都支持 `Load()` 和 `Parse()` 方法，这些方法允许你从包含 XML 数据的 `string` 对象或外部 XML 文件中填充 XML 对象模型。考虑以下方法，它演示了这两种方法：

```
static void ParseAndLoadExistingXml()
{
 // 从字符串构建 XElement。
 string myElement =
  @"<Car ID =’3’>
   <Color>Yellow</Color>
   <Make>Yugo</Make>
  </Car>";
 XElement newElement = XElement.Parse(myElement);
 Console.WriteLine(newElement);
 Console.WriteLine();

// 加载 SimpleInventory.xml 文件。
 XDocument myDoc = XDocument.Load("SimpleInventory.xml");
 Console.WriteLine(myDoc);
}
```

![Image](img/image01664.jpeg) **源代码**  `ConstructingXmlDocs` 示例可以在 `Chapter 24` 子目录中找到。

### 操作内存中的 XML 文档

至此，你已经了解了使用 LINQ to XML 创建、保存、解析和加载 XML 数据的各种方法。接下来需要研究 LINQ to XML 的另一个方面：如何使用 LINQ 查询和 LINQ to XML 轴方法导航给定文档，以定位和更改树中的特定项。

为此，你将构建一个 Windows Forms 应用程序，该应用程序将显示硬盘上保存的 XML 文档中的数据。GUI 将允许用户输入新节点的数据，并将其添加到同一个 XML 文档中。最后，你将提供几种方式，让用户通过一些 LINQ 查询对文档执行搜索。

![Image](img/image01664.jpeg) **注意**  鉴于你已经在第 12 章中构建了许多 LINQ 查询，这里不再赘述。如果你有兴趣查看更多 LINQ to XML 示例，请在 .NET Framework 4.6 SDK 文档中查找主题“查询 XML 树”。

### 构建 LINQ to XML 应用程序的 UI

创建一个名为 `LinqToXmlWinApp` 的 Windows Forms 应用程序，并将初始的 `Form1.cs` 文件重命名为 `MainForm.cs`（使用解决方案资源管理器）。此窗口的 GUI 非常简单。在窗口左侧，有一个 `TextBox` 控件（名为 `txtInventory`），其 `Multiline` 属性设置为 `true`，`ScrollBars` 属性设置为 `Both`。

除此之外，还有一组简单的 `TextBox` 控件（`txtMake`、`txtColor` 和 `txtPetName`）和一个 `Button`（`btnAddNewItem`），允许用户向 XML 文档添加新条目。最后，还有另一组控件（一个名为 `txtMakeToLookUp` 的 `TextBox` 和一个名为 `btnLookUpColors` 的 `Button`），允许用户查询 XML 文档以获取一组指定的节点。图 24-4 显示了一种可能的布局。

![9781484213339_Fig24-04.jpg](img/image01853.jpeg)

图 24-4. LINQ to XML 应用程序的 GUI

为每个按钮处理 `Click` 事件以生成事件处理程序方法。同时处理窗体的 `Load` 事件。稍后你将实现这些处理程序，所以现在先让它们保持为空。

### 导入 Inventory.xml 文件

本书的可下载代码中，此示例的解决方案代码内包含一个名为 `Inventory.xml` 的文件。它在根元素 `<Inventory>` 内支持一组条目。通过选择“项目”->“添加现有项”菜单选项，将此文件导入到你的项目中。查看数据时，你会看到根元素定义了一组 `<Car>` 元素，每个元素的定义类似于以下内容：

```
<Car carID ="0">
 <Make>Ford</Make>
 <Color>Blue</Color>
 <PetName>Chuck</PetName>
</Car>
```

在继续之前，请确保在解决方案资源管理器中选中此文件，然后使用属性窗口，将“复制到输出目录”属性设置为“如果较新则复制”。这将确保在编译应用程序时，数据会被部署到你的 `\bin\Debug` 文件夹中。

### 定义 LINQ to XML 辅助类

为了隔离 LINQ to XML 数据，请向你的项目中插入一个名为 `LinqToXmlObjectModel` 的新类。此类将定义一组静态方法，这些方法封装了一些 LINQ to XML 逻辑。首先，定义一个方法，该方法根据 `Inventory.xml` 文件的内容返回一个填充好的 `XDocument`（确保将 `System.Xml.Linq` 和 `System.Windows.Forms` 命名空间导入到此新文件中）。

```
public static XDocument GetXmlInventory()
{
 try
 {
  XDocument inventoryDoc = XDocument.Load("Inventory.xml");
  return inventoryDoc;
 }
 catch (System.IO.FileNotFoundException ex)
 {
  MessageBox.Show(ex.Message);
  return null;
 }
}
```

`InsertNewElement()` 方法（如下所示）接收“添加库存项”`TextBox` 控件的值，使用 `Descendants()` 轴方法将一个新节点放入 `<Inventory>` 元素中。完成此操作后，你将保存文档。

```
public static void InsertNewElement(string make, string color, string petName)
{
 // 加载当前文档。
 XDocument inventoryDoc = XDocument.Load("Inventory.xml");

// 为 ID 生成一个随机数。
 Random r = new Random();

// 根据传入参数创建新的 XElement。
 XElement newElement = new XElement("Car", new XAttribute("ID",   r.Next(50000)),
  new XElement("Color", color),
  new XElement("Make", make),
  new XElement("PetName", petName));

// 添加到内存中的对象。
 inventoryDoc.Descendants("Inventory").First().Add(newElement);

// 将更改保存到磁盘。
 inventoryDoc.Save("Inventory.xml");
}
```



# 最终方法

最终方法 `LookUpColorsForMake()` 将接收最终 `TextBox` 中的数据，通过 LINQ 查询构建一个包含指定制造商颜色的字符串。请参考以下实现：

```
public static void LookUpColorsForMake(string make)
{
    // 加载当前文档。
    XDocument inventoryDoc = XDocument.Load("Inventory.xml");

    // 查找指定制造商的颜色。
    var makeInfo = from car in inventoryDoc.Descendants("Car")
                   where (string)car.Element("Make") == make
                   select car.Element("Color").Value;

    // 构建表示每种颜色的字符串。
    string data = string.Empty;
    foreach (var item in makeInfo.Distinct())
    {
        data += string.Format("- {0}\n", item);
    }

    // 显示颜色。
    MessageBox.Show(data, string.Format("{0} colors:", make));
}
```

## 将 UI 连接到你的辅助类

此时，你只需填充事件处理程序的细节即可。这就像调用你的静态辅助方法一样简单，如下所示：

```
public partial class MainForm : Form
{
    public MainForm()
    {
        InitializeComponent();
    }

    private void MainForm_Load(object sender, EventArgs e)
    {
        // 在 TextBox 控件中显示当前 XML 库存文档。
        txtInventory.Text = LinqToXmlObjectModel.GetXmlInventory().ToString();
    }

    private void btnAddNewItem_Click(object sender, EventArgs e)
    {
        // 向文档中添加新项目。
        LinqToXmlObjectModel.InsertNewElement(txtMake.Text, txtColor.Text, txtPetName.Text);

        // 在 TextBox 控件中显示当前 XML 库存文档。
        txtInventory.Text = LinqToXmlObjectModel.GetXmlInventory().ToString();
    }

    private void btnLookUpColors_Click(object sender, EventArgs e)
    {
        LinqToXmlObjectModel.LookUpColorsForMake(txtMakeToLookUp.Text);
    }
}
```

图 24-5 展示了添加新车并查询所有宝马（BMW）后的最终结果。

![9781484213339_Fig24-05.jpg](img/image01854.jpeg)

**图 24-5.** 完成的 LINQ to XML 应用程序

至此，我们对 LINQ to XML 的初步介绍以及你对 LINQ 的探索就告一段落了。你首次接触 LINQ 是在第 12 章，当时你学习了 LINQ to Objects。第 19 章 展示了使用 PLINQ 的各种示例，而第 23 章 则演示了如何将 LINQ 查询应用于 ADO.NET 实体对象。利用所有这些信息，你已经具备了深入挖掘的良好基础，而你也应该这样做。微软已经明确表示，随着 .NET 平台的发展，LINQ 将继续演进。

![Image](img/image01664.jpeg) **源代码** `LinqToXmlWinApp` 的 XML 示例可以在 `Chapter 24` 子目录中找到。

## 总结

本章探讨了 LINQ to XML 的作用。如你所见，该 API 是随 .NET 平台一起发布的早期 XML 操作库 `System.Xml.dll` 的替代方案。使用 `System.Xml.Linq.dll`，你能够采用自上而下的方法生成新的 XML 文档，其中代码的结构与最终的 XML 数据惊人地相似。从这个角度来看，LINQ to XML 是一个更好的 DOM。你还学习了如何以多种方式构建 `XDocument` 和 `XElement` 对象（解析、从文件加载、从内存对象映射），以及如何使用 LINQ 查询导航和操作数据。

# 第 25 章

![image](img/image01666.jpeg)

## 介绍 Windows Communication Foundation

Windows Communication Foundation (WCF) 是专门为构建分布式系统而设计的 API 名称。与你过去可能使用过的其他特定分布式 API（例如 DCOM、.NET 远程处理、XML Web 服务、消息队列）不同，WCF 提供了一个单一、统一且可扩展的编程对象模型，你可以使用它与多种以前截然不同的分布式技术进行交互。

本章首先阐述 WCF 的必要性，并通过快速回顾以前的分布式计算 API 来审视它旨在解决的问题。在了解了 WCF 提供的服务之后，你将把注意力转向检查代表此编程模型的关键 .NET 程序集、命名空间和类型。在本章的剩余部分，你将使用各种 WCF 开发工具构建多个 WCF 服务、主机和客户端。

![Image](img/image01664.jpeg) **注意** 在本章中，你将编写的代码需要以管理员权限启动 Visual Studio（此外，你必须拥有管理员权限）。要以正确的管理员权限启动 Visual Studio，请右键单击 Visual Studio 图标并选择“以管理员身份运行”。

## 分布式计算 API 的大杂烩

历史上，Windows 操作系统提供了许多用于构建分布式系统的 API。虽然确实大多数人认为*分布式系统*至少涉及两台联网的计算机，但该术语在更广泛的意义上可以指需要交换数据的两个可执行文件，即使它们碰巧运行在同一台物理机器上。根据这个定义，为你当前的编程任务选择分布式 API 通常需要提出以下关键问题：

*这个系统将仅在内部使用，还是外部用户也需要访问应用程序的功能？*

如果你为内部使用构建分布式系统，那么确保每台连接的计算机运行相同的操作系统并使用相同的编程框架（例如 .NET、COM 或 Java 平台）的可能性要大得多。运行内部系统还意味着你可以利用现有的安全系统进行身份验证、授权等。在这种情况下，为了性能，你可能愿意选择一种特定的分布式 API，该 API 会将你绑定到特定的操作系统/编程框架。

相比之下，如果你构建一个需要外部用户从外部访问的系统，你将面临另一系列问题。首先，你很可能*无法*规定外部用户可以使用哪些操作系统、可以使用哪些编程框架，或者他们如何配置安全设置。

其次，如果你恰好在一家使用多种操作系统和编程技术的大型公司或大学工作，那么内部应用程序突然会面临与面向外部的应用程序相同的挑战。在这两种情况下，你需要将自己限制在更灵活的分布式 API 上，以确保应用程序的最大覆盖范围。

基于你对这个关键分布式计算问题的回答，接下来的任务是精确确定要使用哪个 API（或一组 API）。以下各节快速回顾了 Windows 软件开发人员历史上使用的一些主要分布式 API。完成这个简短的历史课程后，你将能够很容易地看到 Windows Communication Foundation 的实用性。

![Image](img/image01664.jpeg) **注意** 为了确保我们在此达成共识，我觉得有必要指出，WCF（及其涵盖的技术）与构建基于 HTML 的网站无关。虽然 Web 应用程序确实可以被认为是分布式的，因为通常涉及两台机器进行数据交换，但 WCF 是关于在机器之间建立连接以共享远程组件的功能——而不是在 Web 浏览器中显示 HTML。第 32 章 将开始介绍如何使用 .NET 平台构建网站。

### DCOM 的作用



# .NET 平台发布之前

在 .NET 平台发布之前，分布式组件对象模型（DCOM）是微软主导的开发工作中首选的远程处理 API。使用 DCOM，可以通过 COM 对象、系统注册表和大量的手动工作来构建分布式系统。DCOM 的一个优点是它允许组件的*位置透明性*。简单来说，这让你在编写客户端软件时，无需在应用程序中硬编码远程对象的物理位置。无论远程对象位于同一台机器还是另一台联网机器上，代码库都可以保持中立，因为实际位置是在系统注册表中外部记录的。

尽管 DCOM 取得了一定程度的成功，但就实际应用而言，它是一个以 Windows 为中心的 API。仅靠 DCOM 无法提供一个框架来构建涉及多个操作系统（例如 Windows、Unix 和 Mac）的综合解决方案，也无法促进不同架构（例如 COM、Java 或 CORBA）之间的数据共享。

![图片](img/image01664.jpeg) **注意** 曾有人尝试将 DCOM 移植到各种 Unix/Linux 系统上，但最终结果乏善可陈，并最终成为了技术史上的注脚。

总的来说，DCOM 最适合内部应用程序开发，因为将 COM 对象暴露在公司防火墙之外会带来一系列额外的复杂性（例如防火墙问题等）。随着 .NET 平台的发布，DCOM 迅速成为一种遗留编程模型；除非你需要维护遗留的 DCOM 系统，否则可以将其视为一项已弃用的技术。

## COM+/企业服务的作用

仅靠 DCOM 本身，它所做的不过是定义了一种在两个基于 COM 的软件之间建立通信通道的方法。为了填补构建功能丰富的分布式计算解决方案所缺失的部分，微软最终发布了 Microsoft 事务处理服务器（MTS），后来更名为 COM+。

尽管名称如此，COM+ 并非仅由 COM 程序员使用——.NET 专业人员同样可以完全访问它。自 .NET 平台首次发布以来，基类库就提供了一个名为 `System.EnterpriseServices` 的命名空间。在这里，.NET 程序员可以构建托管库，并将其安装到 COM+ 运行时中，以访问与传统支持 COM+ 的 COM 服务器相同的一组服务。无论哪种情况，一旦一个支持 COM+ 的库被安装到 COM+ 运行时中，它就被称为*服务组件*。

COM+ 提供了许多服务组件可以利用的功能，包括事务管理、对象生命周期管理、池化服务、基于角色的安全系统、松散耦合的事件模型等等。这在当时是一个重大优势，因为大多数分布式系统都需要相同的一组服务。COM+ 提供了一个开箱即用的解决方案，而不是强迫开发人员手动编写这些代码。

COM+ 的一个引人注目的方面是，所有这些设置都可以通过管理工具以声明方式进行配置。因此，如果你想确保一个对象在事务上下文中被监控，或者属于某个特定的安全角色，你只需勾选正确的复选框即可。

尽管 COM+/企业服务至今仍在使用，但这项技术是一个仅限 Windows 的解决方案，最适合内部应用程序开发，或者作为由更具通用性的前端（例如，在后台调用服务组件[即 COM+ 对象]的公共网站）间接操作的后端服务。

![图片](img/image01664.jpeg) **注意** WCF 不提供构建服务组件的方法。但是，它确实为 WCF 服务提供了一种与现有 COM+ 对象通信的方式。如果你需要使用 C# 构建服务组件，则需要直接使用 `System.EnterpriseServices` 命名空间。有关详细信息，请查阅 .NET Framework 4.6 SDK 文档。

## MSMQ 的作用

Microsoft 消息队列（MSMQ）API 允许开发人员构建需要确保网络上消息数据可靠传递的分布式系统。开发人员非常清楚，在任何分布式系统中，都存在网络服务器宕机、数据库离线或连接莫名丢失的风险。此外，你必须以这样一种方式构建许多应用程序，即它们可以保存消息数据以供稍后传递（此过程称为*数据排队*）。

微软最初将 MSMQ 打包为一组基于 C 语言的底层 API 和 COM 对象。随着 .NET 平台的发布，C# 程序员可以使用 `System.Messaging` 命名空间来接入 MSMQ，并构建能够以可靠方式与间歇性连接的应用程序进行通信的软件。

与此相关的是，COM+ 层使用一种称为*排队组件*（QC）的技术，将 MSMQ 功能（以简化格式）集成到了运行时中。这种与 MSMQ 通信的方式被封装到了上一节提到的 `System.EnterpriseServices` 命名空间中。

无论你使用哪种编程模型与 MSMQ 运行时交互，最终结果都能确保应用程序以可靠且及时的方式传递消息。与 COM+ 一样，MSMQ 仍然是 Windows 操作系统上构建分布式软件框架的一部分。

## .NET 远程处理的作用

如前所述，DCOM 在 .NET 平台发布后迅速成为一种遗留的分布式 API。取而代之的是，.NET 基类库附带了 .NET 远程处理层，由 `System.Runtime.Remoting` 命名空间表示。这个（现已过时的）API 允许多台计算机分发对象，前提是它们都在 .NET 平台上运行应用程序。

.NET 远程处理 API 提供了许多有用的功能。最重要的是使用基于 XML 的配置文件来声明式地定义客户端和服务器软件所使用的底层管道。使用 `*.config` 文件，只需更改配置文件的内容并重新启动应用程序，就可以轻松地从根本上改变分布式系统的功能。

此外，由于只有 .NET 应用程序可以使用此 API，你可以获得各种性能优势，因为数据可以以紧凑的二进制格式进行编码，并且在定义参数和返回值时可以使用通用类型系统（CTS）。虽然可以使用 .NET 远程处理来构建跨多个操作系统的分布式系统（使用 Mono，这在第 1 章中简要提及），但与其他编程架构（例如 Java）之间的互操作性仍然无法直接实现。

## XML Web 服务的作用

前面提到的每种分布式 API 都很少（如果有的话）支持允许外部调用者以*与平台无关的方式*访问所提供的功能。当你需要将远程对象的功能暴露给*任何*操作系统和*任何*编程模型时，XML Web 服务提供了一种直接的方法。

与传统的基于浏览器的 Web 应用程序不同，Web 服务提供了一种使用标准 Web 协议来公开远程组件功能的方法。自 .NET 首次发布以来，程序员就获得了使用 `System.Web.Services` 命名空间构建和使用 XML Web 服务的卓越支持。在许多情况下，构建一个功能完备的 Web 服务并不比将 `[WebMethod]` 属性应用于你想要提供访问权限的每个公共方法更复杂。此外，Visual Studio 允许你只需点击一两次按钮即可连接到远程 Web 服务。



# Web 服务概述

Web 服务允许开发者构建可通过简单 HTTP 访问的 `.NET` 程序集，其中包含公开的类型。此外，Web 服务将其数据编码为简单的 XML。由于 Web 服务基于开放的行业标准（例如 HTTP、XML 和 SOAP），而非专有的类型系统和专有的线路格式（如 DCOM 或 `.NET` 远程处理的情况），因此它们实现了高度的互操作性和数据交换。图 25-1 展示了 XML Web 服务的无关性本质。

![9781484213339_Fig25-01.jpg](img/image01855.jpeg)

图 25-1. XML Web 服务实现了高度的互操作性

当然，没有哪种分布式 API 是完美的。Web 服务的一个潜在缺点是可能会遇到一些性能问题（由于使用了 HTTP 和 XML 数据表示）。另一个缺点是，对于内部应用程序，它们可能不是理想的解决方案，因为在这些场景中，你可以使用基于 TCP 的协议和二进制数据格式而不会产生性能损失。

### Web 服务标准

Web 服务早期面临的另一个问题是，所有大型行业参与者（例如微软、IBM 和 Sun Microsystems）创建的 Web 服务实现彼此之间并非 100% 兼容。显然，这是一个问题，因为 Web 服务的全部意义就在于跨平台和操作系统实现高度的互操作性！

为了确保 Web 服务的互操作性，万维网联盟（W3C：`www.w3.org`）和 Web 服务互操作性组织（WS-I：`www.ws-i.org`）等组织开始制定多项规范，详细说明了软件供应商（例如 IBM、微软或 Sun Microsystems）应如何构建以 Web 服务为中心的软件库以确保兼容性。

所有这些规范统称为 WS-*，它们涵盖了安全性、附件、Web 服务描述（使用 *Web 服务描述语言*，或 *WSDL*）、策略、SOAP 格式以及其他许多重要细节。正如你将看到的，WCF 支持许多这些 WS-* 规范。通常，你的 WCF 服务会根据你选择的*绑定*来选择加入各种 WS-* 规范。

![Image](img/image01664.jpeg) **注意** 除了简要介绍的分布式 API 之外，开发者还可以使用各种进程间通信协议，例如命名管道和套接字。

## WCF 的作用

种类繁多的分布式技术使得为特定任务选择合适的工具变得困难。更复杂的是，其中一些技术在它们提供的服务上存在重叠（最显著的是在事务和安全领域）。

即使 `.NET` 开发者已经为手头的任务选择了看似正确的技术，构建、维护和配置这样的应用程序充其量也是复杂的。每个 API 都有自己的编程模型、自己独特的配置工具集等等。在 WCF 出现之前，这意味着如果不编写大量自定义基础结构，就很难即插即用地使用分布式 API。例如，如果你使用 `.NET` 远程处理 API 构建系统，但后来决定 XML Web 服务是更合适的解决方案，那么你需要重新设计你的代码库。

WCF 是一个分布式计算工具包，它将以前独立的分布式技术集成到一个流线型的 API 中，该 API 主要由 `System.ServiceModel` 命名空间表示。使用 WCF，你可以通过各种技术向调用者公开服务。例如，如果你构建一个内部应用程序，其中所有连接的机器都基于 Windows，你可以使用各种 TCP 协议来确保尽可能快的性能。你也可以使用 HTTP 和 SOAP 公开相同的服务，以允许外部调用者利用其功能，无论他们使用何种编程语言或操作系统。

鉴于 WCF 允许你为任务选择正确的协议（使用通用的编程模型），你会发现即插即用地使用分布式应用程序的底层管道变得非常容易。在大多数情况下，你无需重新编译或重新部署客户端/服务软件即可做到这一点，因为繁琐的细节通常被委托给应用程序配置文件。

### WCF 功能概述

互操作性和不同 API 的集成只是 WCF 的两个（重要）方面。WCF 还提供了一个丰富的软件结构，补充了它所公开的远程处理技术。请考虑以下 WCF 主要功能列表：

*   支持强类型*以及*非类型化消息。这种方法允许 `.NET` 应用程序高效地共享自定义类型，而使用其他平台（如 Java）创建的软件可以消费松散类型的 XML 流。
*   支持多种*绑定*（例如原始 HTTP、TCP、MSMQ、WebSocket、命名管道等），允许你选择最合适的管道来传输消息数据。
*   支持最新最好的 Web 服务规范（WS-*）。
*   一个完全集成的安全模型，既包含本机 Windows/`.NET` 安全协议，也包含基于 Web 服务标准的众多中立安全技术。
*   支持类似会话的状态管理技术，以及支持单向或无状态消息。

尽管这个功能列表令人印象深刻，但它只是触及了 WCF 所提供功能的表面。WCF 还提供跟踪和日志记录功能、性能计数器、发布-订阅事件模型以及事务支持等功能。

## 面向服务的架构概述

WCF 的另一个好处是它基于*面向服务的架构*（SOA）建立的设计原则。可以肯定的是，SOA 是行业中的一个主要流行词；像大多数流行词一样，SOA 可以有多种定义方式。简而言之，SOA 是一种设计分布式系统的方式，其中多个自治的*服务*通过使用定义良好的*接口*跨边界（网络机器或同一台机器上的两个进程）传递*消息*来协同工作。

在 WCF 的世界中，你通常使用 CLR 接口类型来创建这些定义良好的接口（参见第 9 章）。然而，在更一般的意义上，服务的接口只是描述了可能被外部调用者调用的成员集合。

设计 WCF 的团队遵循了 SOA 设计原则的四个准则。虽然仅仅通过构建 WCF 应用程序通常就会自动遵循这些准则，但理解 SOA 的这四个基本设计规则可以帮助你更好地理解 WCF。以下各节简要概述了每个准则。

### 准则 1：边界是显式的

该准则重申，WCF 服务的功能是通过定义良好的接口（例如，每个成员、其参数及其返回值的描述）来表达的。外部调用者与 WCF 服务通信的唯一方式是通过该接口，并且外部调用者完全无需了解底层的实现细节。

### 准则 2：服务是自治的



# 自主实体与 WCF 服务原则

术语**自主实体**（*autonomous entities*）指的是给定的 WCF 服务（尽可能）是一个自包含的孤岛。自主服务应在版本、部署和安装问题上保持独立。为促进这一原则，你可以依赖基于接口编程的一个关键方面：一旦接口投入生产，就不应再更改（否则将面临破坏现有客户端的风险）。当你需要扩展 WCF 服务的功能时，应编写新的接口来建模所需的功能。

#### 原则 3：服务通过契约而非实现进行通信

第三条原则同样是基于接口编程的另一个副产品。WCF 服务的实现细节（例如，编写所用的语言、如何完成其工作等）与外部调用者无关。WCF 客户端仅通过其公开的公共接口与服务交互。

#### 原则 4：服务兼容性基于策略

由于 CLR 接口为所有 WCF 客户端提供了强类型契约（并且还可以根据你选择的绑定生成相关的 WSDL 文档），因此必须认识到，仅凭接口和 WSDL 不足以详细描述服务能力的所有方面。鉴于此，SOA 允许你定义**策略**（*policies*），进一步限定服务的语义（例如，与服务通信所需的预期安全要求）。利用这些策略，你基本上可以将服务的低级语法描述（公开的接口）与它们如何工作以及如何被调用的语义细节分离开来。

### WCF：核心要点

上述简短的历史课程解释了为什么 WCF 是构建分布式应用程序的首选方法。无论你是想使用 TCP 协议构建内部应用程序、使用命名管道在同一台机器上的程序之间移动数据，还是使用基于 HTTP 的协议向外界公开数据，WCF 都是推荐的 API。

这并不是说你不能在新的开发工作中使用原始的.NET 分布式核心命名空间（例如`System.Runtime.Remoting`、`System.Messaging`、`System.EnterpriseServices`和`System.Web.Services`）。在某些情况下（例如，如果你需要构建 COM+对象），你必须这样做。无论如何，如果你在之前的项目中使用过这些 API，你会发现学习 WCF 非常直接。与之前的这些技术一样，WCF 大量使用了基于 XML 的配置文件、.NET 属性和代理生成工具。

有了这个入门基础，你可以专注于构建 WCF 应用程序的主题。再次强调，你应该理解，全面覆盖 WCF 需要一整本书，因为每个受支持的服务（例如 MSMQ、COM+、P2P 和命名管道）本身就可以成为一章。在这里，你将学习使用基于 TCP 和 HTTP（例如 Web 服务）协议构建 WCF 程序的整体过程。这应该能让你处于一个有利的位置，以便根据需要进一步研究这些主题。

## 探究核心 WCF 程序集

正如你所料，WCF 的编程框架由一组安装到 GAC 中的.NET 程序集表示。表 25-1 描述了在任何 WCF 应用程序中都需要使用的核心 WCF 程序集的整体作用。

**表 25-1. 核心 WCF 程序集**

| 程序集 | 含义 |
| --- | --- |
| `System.Runtime.Serialization.dll` | 此核心程序集定义了在 WCF 框架中用于序列化和反序列化对象的命名空间和类型。 |
| `System.ServiceModel.dll` | 此核心程序集包含用于构建任何类型 WCF 应用程序的类型。 |

表 25-1 中列出的两个程序集定义了许多新的命名空间和类型。你应该查阅.NET Framework 4.6 SDK 文档以获取完整详细信息；然而，表 25-2 记录了一些重要命名空间的作用。

**表 25-2. 核心 WCF 命名空间**

| 命名空间 | 含义 |
| --- | --- |
| `System.Runtime.Serialization` | 定义了你在 WCF 框架中用于控制数据序列化和反序列化的许多类型。 |
| `System.ServiceModel` | 这个主要的 WCF 命名空间定义了绑定和宿主类型，以及基本的安全和事务类型。 |
| `System.ServiceModel.Configuration` | 定义了提供对 WCF 配置文件进行编程访问的众多类型。 |
| `System.ServiceModel.Description` | 定义了为 WCF 配置文件中定义的地址、绑定和契约提供对象模型的类型。 |
| `System.ServiceModel.MsmqIntegration` | 包含与 MSMQ 服务集成的类型。 |
| `System.ServiceModel.Security` | 定义了控制 WCF 安全层各个方面的众多类型。 |

## Visual Studio WCF 项目模板

正如本章后面将更详细解释的那样，WCF 应用程序通常由三个相互关联的程序集表示，其中之一是一个`*.dll`，包含外部调用者可以与之通信的类型（即 WCF 服务本身）。当你想要构建 WCF 服务时，完全可以选择一个标准的类库项目模板（参见第 14 章）作为起点，并手动引用 WCF 程序集。

或者，你可以通过选择 Visual Studio 的 WCF 服务库项目模板（参见图 25-2）来创建新的 WCF 服务。此项目类型会自动设置对所需 WCF 程序集的引用；然而，它也会生成大量你可能经常需要删除的起始代码。

![9781484213339_Fig25-02.jpg](img/image01856.jpeg)

**图 25-2. Visual Studio WCF 服务库项目模板**

选择 WCF 服务库项目模板的一个好处是，它还会为你提供一个`App.config`文件，这看起来可能很奇怪，因为你构建的是一个.NET `*.dll`，而不是.NET `*.exe`。然而，这个文件很有用，因为当你调试或运行 WCF 服务库项目时，Visual Studio IDE 会自动启动 WCF 测试客户端应用程序。此程序（`WcfTestClient.exe`）会查找`App.config`文件中的设置，以便它可以托管你的服务用于测试目的。你将在本章后面了解更多关于 WCF 测试客户端的信息。

![Image](img/image01664.jpeg) **注意** WCF 服务库项目的`App.config`文件也很有用，因为它向你展示了用于配置 WCF 宿主应用程序的基本设置。实际上，你可以将其中大部分代码复制并粘贴到生产服务的配置文件中。

除了基本的 WCF 服务库模板之外，新建项目对话框的 WCF 项目类别还定义了一个将 Windows Workflow Foundation（WF）功能集成到 WCF 服务中的 WCF 库项目，以及一个用于构建 RSS 库的模板（参见图 25-2）。

### WCF 服务网站项目模板

你可以在新建网站对话框中找到另一个 Visual Studio WCF 中心项目模板，该对话框通过文件 ![image](img/image01665.jpeg) 新建 ![image](img/image01665.jpeg) 网站菜单选项激活（参见图 25-3）。

![9781484213339_Fig25-03.jpg](img/image01857.jpeg)

**图 25-3. Visual Studio 基于 Web 的 WCF 服务项目模板**



当您从一开始就确定 WCF 服务将使用基于 HTTP 的协议（而非 TCP 或命名管道等）时，此 WCF 服务项目模板非常有用。此选项可以自动创建一个新的 Internet 信息服务 (IIS) 虚拟目录来包含您的 WCF 程序文件，创建一个合适的 `Web.config` 文件以通过 HTTP 公开服务，并编写必要的 `*.svc` 文件（您将在本章后面部分了解更多关于 `*.svc` 文件的信息）。因此，基于 Web 的 WCF 服务项目可以节省时间，因为 IDE 会自动设置所需的 IIS 基础设施。

相比之下，如果您使用 WCF 服务库选项构建新的 WCF 服务，则可以通过多种方式托管该服务（例如，自定义主机、Windows 服务或手动构建的 IIS 虚拟目录）。当您需要为 WCF 服务构建一个可与任意数量的 WCF 绑定配合使用的自定义主机时，此选项更为合适。

## WCF 应用程序的基本组成

当您构建 WCF 分布式系统时，通常需要创建以下三个相互关联的程序集：

- **WCF 服务程序集**：此 `*.dll` 包含代表您想要向外部调用者公开的整体功能的类和接口。
- **WCF 服务主机**：此软件模块是托管您的 WCF 服务程序集的实体。
- **WCF 客户端**：这是通过中间代理访问服务功能的应用程序。

如前所述，WCF 服务程序集是一个 .NET 类库，其中包含许多 WCF 协定及其实现。关键区别在于接口协定上装饰了各种属性，这些属性控制数据类型表示、WCF 运行时如何与公开的类型交互等。

第二个程序集，即 WCF 服务主机，实际上可以是任何 .NET 可执行文件。正如您将在本章后面看到的，WCF 的设置使得您可以轻松地从任何类型的应用程序（例如，Windows 窗体、Windows 服务和 WPF 应用程序）公开服务。当您构建自定义主机时，您需要使用 `ServiceHost` 类型以及可能相关的 `*.config` 文件。后者包含有关您要使用的服务器端管道的详细信息。但是，如果您使用 IIS 作为 WCF 服务的主机，则无需以编程方式构建自定义主机，因为 IIS 会在后台使用 `ServiceHost` 类型。

![Image](img/image01664.jpeg) **注意** 也可以使用 Windows 激活服务 (WAS) 来托管 WCF 服务；有关详细信息，请参阅 .NET Framework 4.6 SDK 文档。

最后一个程序集代表调用 WCF 服务的客户端。正如您所料，此客户端可以是任何类型的 .NET 应用程序。与主机类似，客户端应用程序通常使用客户端 `*.config` 文件来定义客户端管道。您还应该注意，如果您使用基于 HTTP 的绑定构建 WCF 服务，则可以轻松地让用其他框架（例如 Java）编写的客户端应用程序进行调用。

图 25-4 从高层次说明了这三个相互关联的 WCF 程序集之间的关系。在幕后，使用了一些较低级别的细节来表示所需的管道（例如，工厂、通道和侦听器）。这些低级别的细节通常对用户隐藏；但是，如果需要，可以扩展或自定义它们。在大多数情况下，默认管道足以满足需求。

![9781484213339_Fig25-04.jpg](img/image01858.jpeg)

图 25-4. 典型 WCF 应用程序的高层次概览

同样值得指出的是，从技术上讲，使用服务器端或客户端 `*.config` 文件是可选的。如果您愿意，可以对主机（以及客户端）进行硬编码，以指定必要的管道（例如，终结点、绑定和地址）。这种方法的一个明显问题是，如果您需要更改管道细节，则需要重新编码、重新编译和重新部署多个程序集。使用 `*.config` 文件可以使您的代码库更加灵活，因为更改管道就像更新文件内容和重新启动应用程序一样简单。另一方面，编程配置允许应用程序具有更大的动态灵活性——例如，它可以根据 *if 测试* 选择如何配置管道。

## WCF 的 ABC

主机和客户端通过就 ABC 达成一致来进行通信，ABC 是一个便于记忆的助记符，用于记住 WCF 应用程序的核心构建块：*地址*、*绑定*和*协定*，定义如下：

- **地址**：描述服务的位置。在代码中，您使用 `System.Uri` 类型来表示它；但是，您通常将该值存储在 `*.config` 文件中。
- **绑定**：WCF 附带了许多不同的绑定，用于指定网络协议、编码机制和传输层。
- **协定**：提供 WCF 服务公开的每个方法的描述。

您应该意识到，ABC 缩写并不意味着开发人员必须首先定义地址，然后是绑定，最后是协定。在许多情况下，WCF 开发人员首先为服务定义协定，然后建立地址和绑定（只要每个方面都考虑到了，任何顺序都可以）。在您开始构建第一个 WCF 应用程序之前，让我们更详细地了解一下 ABC。

### 理解 WCF 协定

理解*协定*的概念是构建 WCF 服务的关键。虽然不是强制性的，但绝大多数 WCF 应用程序都会从定义一组 .NET 接口类型开始，这些接口类型用于表示给定 WCF 服务将支持的成员集。具体来说，表示 WCF 协定的接口称为*服务协定*。实现它们的类（或结构）称为*服务类型*。

WCF 服务协定上装饰了各种属性，其中最常见的定义在 `System.ServiceModel` 命名空间中。当服务协定（接口中的方法）的成员仅包含简单数据类型（例如，数值数据、布尔值和字符串数据）时，您只需使用 `[ServiceContract]` 和 `[OperationContract]` 属性即可构建一个完整的 WCF 服务。

但是，如果您的成员公开自定义类型，您可能会使用 `System.Runtime.Serialization.dll` 程序集的 `System.Runtime.Serialization` 命名空间（参见图 25-5）中的各种类型。在这里，您将找到其他属性（例如，`[DataMember]` 和 `[DataContract]`），用于微调定义复合类型在传入和传出服务操作时如何序列化为 XML 以及从 XML 反序列化的过程。

![9781484213339_Fig25-05.jpg](img/image01859.jpeg)

图 25-5. `System.Runtime.Serialization` 定义了在构建 WCF 数据协定时使用的许多属性

严格来说，您不需要使用 CLR 接口来定义 WCF 协定。许多相同的属性可以应用于公共类（或结构）的公共成员上。但是，考虑到基于接口的编程的诸多好处（例如，多态性和优雅的版本控制），可以认为使用 CLR 接口来描述 WCF 协定是一种最佳实践。

### 理解 WCF 绑定



# WCF 绑定与地址

在服务库中定义并实现协定（或一组协定）后，下一步逻辑就是为 WCF 服务本身构建宿主代理。如前所述，有多种宿主可供选择，所有这些宿主都必须指定远程调用方用于访问服务类型功能的*绑定*。

WCF 提供了多种绑定选择，每种绑定都针对特定需求进行了定制。如果现成的绑定都不符合要求，你可以通过扩展 `CustomBinding` 类型来创建自己的绑定（本章不会涉及此操作）。WCF 绑定可以指定以下特性：

-   用于移动数据的传输层（HTTP、MSMQ、命名管道、REST、WebSocket 和 TCP）
-   传输所使用的通道（单向、请求-回复和双工）
-   用于处理数据本身的编码机制（例如 XML 和二进制）
-   任何受支持的 Web 服务协议（如果绑定允许），例如 WS-Security、WS-Transactions、WS-Reliability 等

让我们来看看你的基本选择。

#### 基于 HTTP 的绑定

`BasicHttpBinding`、`WSHttpBinding`、`WSDualHttpBinding` 和 `WSFederationHttpBinding` 选项专用于通过 HTTP/SOAP 协议公开协定类型。如果你希望服务具有最广泛的覆盖范围（例如，支持多种操作系统和多种编程架构），则应重点关注这些绑定，因为所有这些绑定类型都基于 XML 表示形式对数据进行编码，并在线路上使用 HTTP。

表 25-3 展示了如何在代码中（使用 `System.ServiceModel` 命名空间中的类类型）或作为 `*.config` 文件中定义的 XML 属性来表示 WCF 绑定。

**表 25-3.** 以 HTTP 为中心的 WCF 绑定

| 绑定类 | 绑定元素 | 含义 |
| --- | --- | --- |
| `BasicHttpBinding` | `<basicHttpBinding>` | 用于构建符合 WS-Basic Profile（WS-I Basic Profile 1.1）规范的 WCF 服务。此绑定使用 HTTP 作为传输协议，并使用 Text/XML 作为默认消息编码。 |
| `WSHttpBinding` | `<wsHttpBinding>` | 与 `BasicHttpBinding` 类似，但提供了更多的 Web 服务特性。此绑定增加了对事务、可靠消息传递和 WS-Addressing 的支持。 |
| `WSDualHttpBinding` | `<wsDualHttpBinding>` | 与 `WSHttpBinding` 类似，但专用于双工协定（例如，服务和客户端可以来回发送消息）。此绑定仅支持 SOAP 安全，并且需要可靠消息传递。 |
| `WSFederationHttpBinding` | `<wsFederationHttpBinding>` | 这是一种安全且可互操作的绑定，支持 WS-Federation 协议，使联合组织能够高效地验证和授权用户。 |

顾名思义，`BasicHttpBinding` 是所有以 Web 服务为中心的协议中最简单的一种。具体来说，此绑定确保你的 WCF 服务符合名为 WS-I Basic Profile 1.1（由 WS-I 定义）的规范。使用此绑定的主要原因是与以前为与 ASP.NET Web 服务（自 .NET 1.0 版本起就已成为 .NET 库的一部分）通信而构建的应用程序保持向后兼容性。

`WSHttpBinding` 协议不仅支持 WS-* 规范的一个子集（事务、安全和可靠会话），还支持使用消息传输优化机制（MTOM）处理二进制数据编码的能力。

`WSDualHttpBinding` 的主要优点是它增加了允许调用方和发送方使用*双工消息传递*进行通信的能力，通俗地说，就是它们可以进行双向对话。选择 `WSDualHttpBinding` 时，你可以接入 WCF 的发布/订阅事件模型。

最后，当一组组织之间的安全性至关重要时，`WSFederationHttpBinding` 是你可能需要考虑的基于 Web 服务的协议。此绑定支持 WS-Trust、WS-Security 和 WS-SecureConversation 规范，这些规范由 WCF CardSpace API 表示。

#### 基于 TCP 的绑定

如果你构建的分布式应用程序涉及配置了 .NET 4.5 库的机器（换句话说，所有机器都运行 Windows 操作系统），那么你可以通过绕过 Web 服务绑定并选择 TCP 绑定来获得性能优势，这确保所有数据都以紧凑的二进制格式（而非 XML）进行编码。同样，当你使用表 25-4 中所示的绑定时，客户端和宿主必须是 .NET 应用程序。

**表 25-4.** 以 TCP 为中心的 WCF 绑定

| 绑定类 | 绑定元素 | 含义 |
| --- | --- | --- |
| `NetNamedPipeBinding` | `<netNamedPipeBinding>` | 用于同一台机器上 .NET 应用程序之间通信的安全、可靠、优化的绑定 |
| `NetPeerTcpBinding` | `<netPeerTcpBinding>` | 为 P2P 网络应用程序提供安全绑定 |
| `NetTcpBinding` | `<netTcpBinding>` | 适用于 .NET 应用程序之间跨机器通信的安全且优化的绑定 |

`NetTcpBinding` 类使用 TCP 在客户端和 WCF 服务之间移动二进制数据。如前所述，这将比 Web 服务协议带来更高的性能，但会将你限制在内部 Windows 解决方案中。有利的一面是，`NetTcpBinding` 支持事务、可靠会话和安全通信。

与 `NetTcpBinding` 类似，`NetNamedPipeBinding` 支持事务、可靠会话和安全通信；但是，它无法进行跨机器调用。如果你想找到在同一台机器上的 WCF 应用程序之间（例如，跨应用程序域通信）推送数据的最快方式，`NetNamedPipeBinding` 是冠军之选。有关 `NetPeerTcpBinding` 的更多信息，请查阅 .NET Framework 4.6 SDK 文档中关于 P2P 网络的详细信息。

#### 基于 MSMQ 的绑定

最后，如果你想与 Microsoft MSMQ 服务器集成，`NetMsmqBinding` 和 `MsmqIntegrationBinding` 绑定会立即引起你的兴趣。本章不会详细讨论使用 MSMQ 绑定的细节，但表 25-5 记录了每个绑定的基本作用。

**表 25-5.** 以 MSMQ 为中心的 WCF 绑定

| 绑定类 | 绑定元素 | 含义 |
| --- | --- | --- |
| `MsmqIntegrationBinding` | `<msmqIntegrationBinding>` | 你可以使用此绑定使 WCF 应用程序能够与使用 COM、原生 C++ 或 `System.Messaging` 命名空间中定义的类型构建的现有 MSMQ 应用程序发送和接收消息。 |
| `NetMsmqBinding` | `<netMsmqBinding>` | 你可以将此排队绑定用于 .NET 应用程序之间的跨机器通信。这是在以 MSMQ 为中心的绑定中的首选方法。 |

### 理解 WCF 地址

一旦你确定了协定和绑定，最后一块拼图就是为 WCF 服务指定一个*地址*。这很重要，因为如果远程调用方找不到远程类型，他们将无法与之通信！与 WCF 的大多数方面一样，地址可以硬编码在程序集中（使用 `System.Uri` 类型），也可以卸载到 `*.config` 文件中。

无论哪种情况，WCF 地址的确切格式都会根据你选择的绑定（基于 HTTP、命名管道、基于 TCP 或基于 MSMQ）而有所不同。从高层次来看，WCF 地址可以指定以下信息：

-   `方案`：传输协议（例如 HTTP）
-   `机器名`：机器的完全限定域名
-   `端口`：在许多情况下是可选的；例如，HTTP 绑定的默认端口是 80。
-   `路径`：WCF 服务的路径



以下通用模板可表示此信息（`Port` 值是可选的，因为某些绑定不使用端口号）：

```
scheme://<MachineName>[:Port]/Path
```

当使用基于 HTTP 的绑定时（例如 `basicHttpBinding`、`wsHttpBinding`、`wsDualHttpBinding` 或 `wsFederationHttpBinding`），地址分解如下（请记住，如果未指定端口号，基于 HTTP 的协议默认使用端口 80）：

```
http://localhost:8080/MyWCFService
```

如果使用以 TCP 为中心的绑定（例如 `NetTcpBinding` 或 `NetPeerTcpBinding`），URI 采用以下格式：

```
net.tcp://localhost:8080/MyWCFService
```

以 MSMQ 为中心的绑定（`NetMsmqBinding` 和 `MsmqIntegrationBinding`）的 URI 格式是独特的，因为 MSMQ 可以使用公共或私有队列（仅可在本地机器上使用），并且端口号在以 MSMQ 为中心的 URI 中没有意义。考虑以下 URI，它描述了一个名为 `MyPrivateQ` 的私有队列：

```
net.msmq://localhost/private$/MyPrivateQ
```

最后但同样重要的是，用于命名管道绑定 `NetNamedPipeBinding` 的地址格式分解如下（请记住，命名管道允许同一物理机器上的应用程序进行进程间通信）：

```
net.pipe://localhost/MyWCFService
```

虽然单个 WCF 服务可能只公开一个地址（基于单个绑定），但也可以配置一组唯一的地址（使用不同的绑定）。你可以通过在 `*.config` 文件中定义多个 `<endpoint>` 元素来实现这一点。在这里，你可以为同一个服务指定任意数量的 ABC。当你希望允许调用者选择在与服务通信时使用哪种协议时，这种方法会很有帮助。

## 构建 WCF 服务

既然你已经对 WCF 应用程序的构建块有了更好的理解，是时候创建你的第一个示例应用程序，并了解 ABC 如何在代码和配置中体现出来了。第一个示例将避免使用 Visual Studio WCF 项目模板，以便你可以专注于创建 WCF 服务所涉及的具体步骤。

首先，创建一个名为 `MagicEightBallServiceLib` 的新 C# 类库项目。接下来，将初始文件从 `Class1.cs` 重命名为 `MagicEightBallService.cs`，然后添加对 `System.ServiceModel.dll` 程序集的引用。在初始代码文件中，指定你正在使用 `System.ServiceModel` 命名空间。此时，你的 C# 文件应如下所示（请注意，此时你有一个公共类）：

```
// 关键的 WCF 命名空间。
using System.ServiceModel;

namespace MagicEightBallServiceLib
{
  public class MagicEightBallService
  {
  }
}
```

你的类类型实现了一个单一的 WCF 服务契约，该契约由一个强类型的 CLR 接口 `IEightBall` 表示。你可能知道，Magic 8-Ball 是一种玩具，可以让你查看对你可能提出的问题的少数几个固定答案之一。你的接口将定义一个单一方法，允许调用者向 Magic 8-Ball 提出问题以获得随机答案。

WCF 服务接口使用 `[ServiceContract]` 属性进行修饰，而每个接口成员则使用 `[OperationContract]` 属性进行修饰（稍后你将了解有关这两个属性的更多细节）。以下是 `IEightBall` 接口的定义：

```
[ServiceContract]
public interface IEightBall
{
  // 提出问题，获得答案！
  [OperationContract]
  string ObtainAnswerToQuestion(string userQuestion);
}
```

![Image](img/image01664.jpeg) **注意** 定义一个包含未使用 `[OperationContract]` 属性修饰的方法的服务契约接口是允许的；但是，此类成员不会通过 WCF 运行时公开。

正如你从对接口类型的研究中所知（参见第 8 章），接口在被实现其功能的类或结构实现之前是毫无用处的。像真正的 Magic 8-Ball 一样，你的服务类型（`MagicEightBallService`）的实现将从一个字符串数组中随机返回一个预设答案。此外，你的默认构造函数将显示一条信息消息，该消息将（最终）显示在主机的控制台窗口中（用于诊断目的）。

```
public class MagicEightBallService : IEightBall
{
  // 仅用于在主机上显示。
  public MagicEightBallService()
  {
    Console.WriteLine("8-Ball 正在等待你的问题...");
  }

public string ObtainAnswerToQuestion(string userQuestion)
  {
    string[] answers = { "未来不确定", "是", "否",
      "模糊", "稍后再问", "确定无疑" };

// 返回一个随机响应。
    Random r = new Random();
    return answers[r.Next(answers.Length)];
  }
}
```

至此，你的 WCF 服务库已完成。但是，在为此服务构建主机之前，你需要检查 `[ServiceContract]` 和 `[OperationContract]` 属性的一些其他细节。

## [ServiceContract] 属性

要使 CLR 接口参与 WCF 提供的服务，必须使用 `[ServiceContract]` 属性对其进行修饰。与许多其他 .NET 属性一样，`ServiceContractAttribute` 类型支持许多属性，以进一步限定其预期用途。你可以设置 `Name` 和 `Namespace` 这两个属性，以控制服务类型的名称以及定义服务类型的 XML 命名空间的名称。如果你使用特定于 HTTP 的绑定，则可以使用这些值来定义相关 WSDL 文档的 `<portType>` 元素。

在这里，你无需费心分配 `Name` 值，因为服务类型的默认名称直接基于 C# 类名。但是，底层 XML 命名空间的默认名称只是 `http://tempuri.org`（你应该为所有 WCF 服务更改此设置）。

当你构建一个将发送和接收自定义数据类型的 WCF 服务时（你目前尚未这样做），为底层 XML 命名空间建立一个有意义的值非常重要，因为这可以确保你的自定义类型是唯一的。正如你可能从构建 XML Web 服务的经验中所知，XML 命名空间提供了一种将自定义类型包装在唯一容器中的方法，以确保你的类型不会与另一个组织中的类型冲突。

因此，你可以使用更合适的定义来更新你的接口定义，这类似于在 .NET Web 服务项目中定义 XML 命名空间的过程，通常是服务来源点的 URI，如下例所示：

```
[ServiceContract(Namespace = "http://MyCompany.com")]
public interface IEightBall
{
  ...
}
```

除了 `Namespace` 和 `Name` 之外，`[ServiceContract]` 属性还可以使用表 25-6 中显示的其他属性进行配置。请注意，其中一些设置将被忽略，具体取决于你选择的绑定。

表 25-6。[ServiceContract] 属性的各种命名属性

| 属性 | 含义 |
| --- | --- |
| `CallbackContract` | 确定此服务契约是否需要用于双向消息交换（例如，双工绑定）的回调功能。 |
| `ConfigurationName` | 在应用程序配置文件中定位 service 元素。默认值是服务实现类的名称。 |
| `ProtectionLevel` | 允许你指定契约绑定需要对公开该契约的端点进行加密、数字签名还是两者兼有的程度。 |
| `SessionMode` | 确定此服务契约是允许、不允许还是需要会话。 |

## [OperationContract] 属性



在 WCF 框架中，您打算使用的方法必须使用`[OperationContract]`特性进行标记，该特性还可以配置各种命名属性。您可以使用表 25-7 中显示的属性来声明给定方法是单向的、支持异步调用、需要加密消息数据等（同样，其中许多值可能会根据您选择的绑定而被忽略）。

表 25-7. `[OperationContract]`特性的各种命名属性

| 属性 | 含义 |
| --- | --- |
| `AsyncPattern` | 指示操作是否在服务上使用`Begin`/`End`方法对异步实现。这允许服务将处理卸载到另一个服务器端线程；这与客户端异步调用方法无关！ |
| `IsInitiating` | 指定此操作是否可以成为会话中的初始操作。 |
| `IsOneWay` | 指示操作是否仅包含单个输入消息（且没有关联的输出）。 |
| `IsTerminating` | 指定 WCF 运行时是否应在操作完成后尝试终止当前会话。 |

对于初始示例，您不需要为`ObtainAnswerToQuestion()`方法配置额外的特性；这意味着您可以按当前定义使用`[OperationContract]`特性。

服务类型作为操作契约

最后，请记住，在构建 WCF 服务类型时，并不要求使用接口。事实上，可以直接将`[ServiceContract]`和`[OperationContract]`特性应用于服务类型本身，如下所示：

```
// 这仅用于说明目的
// 不用于当前示例。
[ServiceContract(Namespace = "http://MyCompany.com")]
public class ServiceTypeAsContract
{
  [OperationContract]
  void SomeMethod() { }

  [OperationContract]
  void AnotherMethod() { }
}
```

您可以采用这种方法；但是，如果您显式定义一个接口类型来表示服务契约，则会获得许多好处。最明显的好处是，您可以将给定的接口应用于多个服务类型（以各种语言和架构编写），以实现高度的多态性。另一个好处是，您可以使用服务契约接口作为新契约的基础（使用接口继承），而无需携带任何实现负担。

无论如何，您的第一个 WCF 服务库现已完成。编译您的项目以确保没有任何拼写错误。

![Image](img/image01664.jpeg) **源代码** 您可以在第 25 章的`MagicEightBallServiceHTTP`子目录中找到`MagicEightBallServiceLib`项目。

托管 WCF 服务

现在您已准备好定义主机。虽然您通常会从 Windows 服务或 IIS 虚拟目录托管生产级服务，但您将把第一个主机设为一个名为`MagicEightBallServiceHost`的简单控制台应用程序。

创建此新控制台应用程序项目后，添加对`System.ServiceModel.dll`和`MagicEightBallServiceLib.dll`程序集的引用，然后通过导入`System.ServiceModel`和`MagicEightBallServiceLib`命名空间来更新您的初始代码文件，如下所示：

```
using System;
...

using System.ServiceModel;
using MagicEightBallServiceLib;

namespace MagicEightBallServiceHost
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** Console Based WCF Host *****");
      Console.ReadLine();
    }
  }
}
```

为 WCF 服务类型构建主机时，您必须采取的第一步是决定是完全在代码中定义必要的托管逻辑，还是将几个低级细节委托给应用程序配置文件。如前所述，`*.config`文件的好处是，主机可以更改底层管道，而无需您重新编译和重新部署可执行文件。但是，请始终记住，这是严格可选的，因为您可以使用`System.ServiceModel.dll`程序集中的类型硬编码托管逻辑。

此基于控制台的主机将使用应用程序配置文件，因此请通过使用“项目”![image](img/image01665.jpeg)“添加新项”菜单选项，然后选择“应用程序配置文件”，将此新文件（如果您的项目当前没有）插入到当前项目中。

在 App.config 文件中建立 ABC

当您为 WCF 服务类型构建主机时，您将遵循一组可预测的步骤——其中一些步骤依赖于配置，一些步骤依赖于代码。这些步骤如下：

*   在主机的配置文件中定义所托管 WCF 服务的*终结点*。
*   以编程方式使用`ServiceHost`类型来公开此终结点可用的服务类型。
*   确保主机保持运行以处理传入的客户端请求。显然，如果您使用 Windows 服务或 IIS 托管服务类型，则不需要此步骤。

在 WCF 世界中，术语*终结点*表示地址、绑定和契约打包在一个整洁的包中。在 XML 中，终结点使用`<endpoint>`元素以及`address`、`binding`和`contract`元素表示。更新您的`*.config`文件以指定此主机公开的单个终结点（可通过端口 8080 访问），如下所示：

```
<?xml version = "1.0" encoding = "utf-8" ?>
<configuration>
  <system.serviceModel>
    <services>
      <service name = "MagicEightBallServiceLib.MagicEightBallService">
        <endpoint address = "http://localhost:8080/MagicEightBallService"
                  binding = "basicHttpBinding"
                  contract = "MagicEightBallServiceLib.IEightBall"/>
      </service>
    </services>
  </system.serviceModel>
</configuration>
```

请注意，`<system.serviceModel>`元素是主机所有 WCF 设置的根。主机公开的每个服务都由一个`<service>`元素表示，该元素包裹在`<services>`基础元素中。在这里，您的单个`<service>`元素使用（可选的）`name`属性来指定服务类型的友好名称。

嵌套的`<endpoint>`元素负责定义地址、绑定模型（在此示例中为`basicHttpBinding`）以及定义 WCF 服务契约的接口类型的完全限定名称（`IEightBall`）。由于您使用的是基于 HTTP 的绑定，因此您使用`http://`方案，并指定一个任意端口 ID。

针对 ServiceHost 类型进行编码

有了当前的配置文件，完成主机所需的实际编程逻辑就很简单了。当您的可执行文件启动时，您将创建一个`ServiceHost`类的实例，并告知它负责托管哪个 WCF 服务。在运行时，此对象将自动读取主机`*.config`文件的`<system.serviceModel>`元素范围内的数据，以确定正确的地址、绑定和契约。然后，它将创建必要的管道。

```
static void Main(string[] args)
{
  Console.WriteLine("***** Console Based WCF Host *****");
  using (ServiceHost serviceHost = new ServiceHost(typeof(MagicEightBallService)))
  {
    // 打开主机并开始监听传入消息。
    serviceHost.Open();

    // 保持服务运行，直到按下 Enter 键。
    Console.WriteLine("The service is ready.");
    Console.WriteLine("Press the Enter key to terminate service.");
    Console.ReadLine();
  }
}
```



如果你现在运行这个应用程序，你会发现主机在内存中处于活动状态，随时准备接收来自远程客户端的传入请求。

![Image](img/image01664.jpeg) **注意** 请记住，你必须以管理员权限启动 Visual Studio 才能运行许多 WCF 项目类型！

### 指定基址

目前，你使用一个只需要服务类型信息的构造函数来创建`ServiceHost`。然而，也可以传入一个`System.Uri`类型的数组作为构造函数参数，以表示此服务可访问的地址集合。目前，你通过`*.config`文件查找地址。但是，假设你将`using`作用域更新如下：

```
using (ServiceHost serviceHost = new
  ServiceHost(typeof(MagicEightBallService),
  new Uri[]{new Uri("http://localhost:8080/MagicEightBallService")}))
{
  ...
}
```

如果这样做，你现在可以像这样定义你的终结点：

```
<endpoint address = ""
          binding = "basicHttpBinding"
          contract = "MagicEightBallServiceLib.IEightBall"/>
```

当然，在主机代码库中过度硬编码会降低灵活性。因此，当前的主机示例假设你像之前一样，仅通过提供以下类型信息来创建服务主机：

```
using (ServiceHost serviceHost = new ServiceHost(typeof(MagicEightBallService)))
{
  ...
}
```

编写主机`*.config`文件的一个（稍微令人沮丧的）方面是，根据代码库中的硬编码量（正如你在可选的`Uri`数组案例中看到的那样），你有多种方法来构造 XML 描述符。这里有一个重新编写，展示了编写`*.config`文件的另一种方法：

```
<?xml version = "1.0" encoding = "utf-8" ?>
<configuration>
  <system.serviceModel>
    <services>
      <service name = "MagicEightBallServiceLib.MagicEightBallService">

<!-- Address obtained from <baseAddresses> -->
       <endpoint address = ""
                 binding = "basicHttpBinding"
                 contract = "MagicEightBallServiceLib.IEightBall"/>

<!-- List all of the base addresses in a dedicated section -->
       <host>
         <baseAddresses>
           <add baseAddress = "http://localhost:8080/MagicEightBallService"/>
         </baseAddresses>
       </host>
      </service>
    </services>
  </system.serviceModel>
</configuration>
```

在这种情况下，`<endpoint>`元素的`address`属性仍然为空；尽管在创建`ServiceHost`时你没有在代码中指定`Uri`对象数组，但应用程序仍像以前一样运行，因为该值是从`baseAddresses`作用域中提取的。将基址存储在`<host>`的`<baseAddresses>`区域中的好处是，`*.config`文件的其他部分也需要知道服务终结点的地址。因此，你无需在单个`*.config`文件中复制和粘贴地址值，而是可以像前面的代码片段所示那样，隔离出单个值。

![Image](img/image01664.jpeg) **注意** 在后面的示例中，你将了解一个图形化配置工具，它允许你以不那么繁琐的方式编写配置文件。

无论如何，在构建客户端应用程序与你的服务进行通信之前，你还有一些工作要做。具体来说，你将更深入地探讨`ServiceHost`类类型和`<service.serviceModel>`元素的作用，以及元数据交换（MEX）服务的作用。

## ServiceHost 类型的详细信息

你使用`ServiceHost`类类型来配置和公开托管可执行文件中的 WCF 服务。但是，请注意，只有在构建自定义的`*.exe`来托管服务时，你才会直接使用此类型。如果你使用 IIS 来公开服务，`ServiceHost`对象会自动为你创建。

如你所见，此类型需要一个完整的服务描述，该描述通过主机的`*.config`文件的配置设置动态获取。虽然这在创建`ServiceHost`对象时自动发生，但也可以使用许多成员手动配置`ServiceHost`对象的状态。除了`Open()`和`Close()`（它们以同步方式与你的服务通信）之外，表 25-8 说明了一些其他值得关注的成员。

表 25-8. ServiceHost 类型的部分成员

| 成员 | 含义 |
| --- | --- |
| `Authorization` | 此属性获取所托管服务的授权级别。 |
| `AddDefaultEndpoints()` | 此方法用于以编程方式配置 WCF 服务主机，使其使用框架提供的任意数量的预构建终结点。 |
| `AddServiceEndpoint()` | 此方法允许你以编程方式向主机注册终结点。 |
| `BaseAddresses` | 此属性获取当前服务的已注册基址列表。 |
| `BeginOpen() BeginClose()` | 这些方法允许你使用标准的异步 .NET 委托语法，以异步方式打开和关闭`ServiceHost`对象。 |
| `CloseTimeout` | 此属性允许你设置和获取允许服务关闭的时间。 |
| `Credentials` | 此属性获取当前服务使用的安全凭据。 |
| `EndOpen() EndClose()` | 这些方法是`BeginOpen()`和`BeginClose()`的异步对应方法。 |
| `OpenTimeout` | 此属性允许你设置和获取允许服务启动的时间。 |
| `State` | 此属性获取一个值，该值指示通信对象的当前状态，由`CommunicationState`枚举表示（例如，`opened`、`closed`和`created`）。 |

你可以通过如下更新`Program`类，添加一个新的静态方法来打印主机使用的每个终结点的 ABC，从而看到`ServiceHost`的一些其他方面的实际应用：

```
static void DisplayHostInfo(ServiceHost host)
{
  Console.WriteLine();
  Console.WriteLine("***** Host Info *****");

foreach (System.ServiceModel.Description.ServiceEndpoint se
    in host.Description.Endpoints)
  {
    Console.WriteLine("Address: {0}", se.Address);
    Console.WriteLine("Binding: {0}", se.Binding.Name);
    Console.WriteLine("Contract: {0}", se.Contract.Name);
    Console.WriteLine();
  }
  Console.WriteLine("**********************");
}
```

现在，假设你在打开主机后，从`Main()`中调用这个新方法：

```
using (ServiceHost serviceHost = new ServiceHost(typeof(MagicEightBallService)))
{
  // Open the host and start listening for incoming messages.
  serviceHost.Open();
  DisplayHostInfo(serviceHost);
...
}
```

将显示以下统计信息作为输出：

```
***** Console Based WCF Host *****

***** Host Info *****
Address: http://localhost:8080/MagicEightBallService
Binding: BasicHttpBinding
Contract: IEightBall
**********************
The service is ready.
Press the Enter key to terminate service.
```

![Image](img/image01664.jpeg) **注意** 在本章中运行主机（或客户端）时，请确保在 Visual Studio 中真正“运行”程序（Ctrl+F5），而不是调试（F5）程序，以确保你的主机和客户端进程可以独立运行。

## <system.serviceModel> 元素的详细信息

像任何 XML 元素一样，`<system.serviceModel>`可以定义一组子元素，每个子元素都可以使用各种属性进行限定。虽然你应该查阅 .NET Framework 4.6 SDK 文档以了解可能的属性集的完整详细信息，但这里有一个骨架，列出了一些（但不是全部）有用的子元素：



```xml
<system.serviceModel>
  <behaviors>
  </behaviors>
  <client>
  </client>
  <commonBehaviors>
  </commonBehaviors>
  <diagnostics>
  </diagnostics>
  <comContracts>
  </comContracts>
  <services>
  </services>
  <bindings>
  </bindings>
</system.serviceModel>
```

随着本章内容的深入，你会看到更多特殊的配置文件；不过，你可以在表 25-9 中看到每个子元素的核心要点。

表 25-9. `<service.serviceModel>` 的子元素

| 子元素 | 含义 |
| --- | --- |
| `behaviors` | WCF 支持各种终结点和服务行为。简而言之，*行为*允许你进一步限定主机、服务或客户端的功能。 |
| `bindings` | 此元素允许你微调每个 WCF 提供的绑定（例如 `basicHttpBinding` 和 `netMsmqBinding`），并指定主机使用的任何自定义绑定。 |
| `client` | 此元素包含客户端用于连接到服务的终结点列表。显然，这在主机的 `*.config` 文件中不是特别有用。 |
| `comContracts` | 此元素定义启用 WCF 和 COM 互操作性的 COM 协定。 |
| `commonBehaviors` | 此元素只能在 `machine.config` 文件中设置。你可以使用它来定义给定计算机上每个 WCF 服务使用的所有行为。 |
| `diagnostics` | 此元素包含 WCF 诊断功能的设置。用户可以启用/禁用跟踪、性能计数器和 WMI 提供程序；用户还可以添加自定义消息筛选器。 |
| `services` | 此元素包含主机公开的 WCF 服务集合。 |

### 启用元数据交换

回顾一下，WCF 客户端应用程序通过一个中间的代理类型与 WCF 服务通信。虽然你可以完全手动编写代理代码，但这样做既繁琐又容易出错。理想情况下，你可以使用一个工具来生成必要的样板代码（包括客户端的 `*.config` 文件）。幸运的是，.NET Framework 4.6 SDK 为此提供了一个命令行工具（`svcutil.exe`）。此外，Visual Studio 通过其“项目”![image](img/image01665.jpeg)“添加服务引用”菜单选项提供了类似的功能。

然而，为了让这些工具生成必要的代理代码/`*.config` 文件，它们必须能够发现 WCF 服务接口和任何定义的数据协定（例如方法名称和参数类型）的格式。

元数据交换（MEX）是一种 WCF *服务行为*，你可以使用它来微调 WCF 运行时如何处理你的服务。简单来说，每个 `<behavior>` 元素都可以定义一组给定服务可以订阅的活动。WCF 提供了许多现成的行为，你也可以构建自己的行为。

MEX 行为（默认情况下禁用）会拦截通过 HTTP GET 发送的任何元数据请求。如果你想允许 `svcutil.exe` 或 Visual Studio 自动创建所需的客户端代理 `*.config` 文件，则必须启用 MEX。

启用 MEX 只需使用适当的设置调整主机的 `*.config` 文件（或编写相应的 C# 代码）。首先，你必须为 MEX 添加一个新的 `<endpoint>`。其次，你需要定义一个 WCF 行为以允许 HTTP GET 访问。第三，你需要使用 `<service>` 开始元素上的 `behaviorConfiguration` 属性，将此行为按名称关联到你的服务。最后，你需要添加一个 `<host>` 元素来定义此服务的基本地址（MEX 将在此处查找要描述的类型的位置）。

![Image](img/image01664.jpeg) **注意** 如果你将一个 `System.Uri` 对象作为参数传递给 `ServiceHost` 构造函数来表示基址，则可以跳过最后一步。

考虑以下更新后的主机 `*.config` 文件，它创建了一个自定义的 `<behavior>` 元素（名为 `EightBallServiceMEXBehavior`），并通过 `<service>` 定义中的 `behaviorConfiguration` 属性将其关联到你的服务：

```
<?xml version = "1.0" encoding = "utf-8" ?>
<configuration>
  <system.serviceModel>
    <services>
      <service name = "MagicEightBallServiceLib.MagicEightBallService"
               behaviorConfiguration="EightBallServiceMEXBehavior">
        <endpoint address = ""
                  binding = "basicHttpBinding"
                  contract = "MagicEightBallServiceLib.IEightBall"/>

<!-- 启用 MEX 终结点 -->
        <endpoint address = "mex"
                  binding = "mexHttpBinding"
                  contract = "IMetadataExchange" />

<!-- 需要添加此项，以便 MEX 知道我们服务的地址 -->
        <host>
          <baseAddresses>
            <add baseAddress = "http://localhost:8080/MagicEightBallService"/>
          </baseAddresses>
        </host>
      </service>
    </services>

<!-- MEX 的行为定义 -->
    <behaviors>
      <serviceBehaviors>
        <behavior name = "EightBallServiceMEXBehavior" >
          <serviceMetadata httpGetEnabled = "true" />
        </behavior>
      </serviceBehaviors>
    </behaviors>
  </system.serviceModel>
</configuration>
```

现在，你可以重新运行服务主机应用程序，并使用你选择的 Web 浏览器查看其元数据描述。为此，请在主机仍在运行时，将地址作为 URL 输入，如下所示：

```
http://localhost:8080/MagicEightBallService
```

一旦你进入 WCF 服务的主页（参见图 25-6），你将看到有关如何以编程方式与此服务交互的基本详细信息，以及通过单击页面顶部的超链接查看 WSDL 协定的方式。回顾一下，Web 服务描述语言（WSDL）是一种语法，用于描述给定终结点上 Web 服务的结构。

![9781484213339_Fig25-06.jpg](img/image01860.jpeg)

图 25-6. 使用 MEX 即可查看的元数据

你的主机现在公开了两个不同的终结点（一个用于服务，一个用于 MEX），因此主机的控制台输出将如下所示：

```
***** 基于控制台的 WCF 主机 *****

***** 主机信息 *****
地址: http://localhost:8080/MagicEightBallService
绑定: BasicHttpBinding
协定: IEightBall

地址: http://localhost:8080/MagicEightBallService/mex
绑定: MetadataExchangeHttpBinding
协定: IMetadataExchange
**********************

服务已就绪。
```

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 25 章` 的 `MagicEightBallServiceHTTP` 子目录中找到 `MagicEightBallServiceHost` 项目。

## 构建 WCF 客户端应用程序

现在主机已经就位，最后一项任务是构建一个软件来与此 WCF 服务类型通信。虽然你可以选择走一条漫长的道路，手动构建必要的基础设施（这是一项可行但劳动密集型的工作），但 .NET Framework 4.6 SDK 提供了几种快速生成客户端代理的方法。首先创建一个名为 `MagicEightBallServiceClient` 的新控制台应用程序项目。

### 使用 `svcutil.exe` 生成代理代码

构建客户端代理的第一种方法是使用 `svcutil.exe` 命令行工具。使用 `svcutil.exe`，你可以生成一个表示代理代码本身的新的 C# 语言文件，以及一个客户端配置文件。你可以通过将服务的终结点指定为第一个参数来实现这一点。使用 `/out:` 标志定义包含代理的 `*.cs` 文件的名称，并使用 `/config:` 选项指定生成的客户端 `*.config` 文件的名称。



假设您的服务正在运行，将以下命令集传递给 `svcutil.exe` 将在工作目录中生成两个新文件（当然，应在开发人员命令提示符中作为单行输入）：

```
svcutil http://localhost:8080/MagicEightBallService
        /out:myProxy.cs /config:app.config
```

如果打开 `myProxy.cs` 文件，您将找到 `IEightBall` 接口的客户端表示形式，以及一个名为 `EightBallClient` 的新类，该类本身就是代理类。此类派生自泛型类 `System.ServiceModel.ClientBase<T>`，其中 `T` 是已注册的服务接口。

除了多个自定义构造函数外，代理的每个方法（基于原始接口方法）都将实现为使用继承的 `Channel` 属性来调用正确的服务方法。以下是代理类型的部分快照：

```
[System.Diagnostics.DebuggerStepThroughAttribute()]
[System.CodeDom.Compiler.GeneratedCodeAttribute("System.ServiceModel",
  "4.0.0.0")]
public partial class EightBallClient :
  System.ServiceModel.ClientBase<IEightBall>, IEightBall
{
...
  public string ObtainAnswerToQuestion(string userQuestion)
  {
    return base.Channel.ObtainAnswerToQuestion(userQuestion);
  }
}
```

当您在客户端应用程序中创建代理类型的实例时，基类将使用客户端应用程序配置文件中指定的设置建立与终结点的连接。与服务器端配置文件非常相似，生成的客户端 `App.config` 文件包含一个 `<endpoint>` 元素以及用于与服务通信的 `basicHttpBinding` 的详细信息。

您还会发现以下 `<client>` 元素，它（再次）从客户端角度建立了 ABC：

```
<client>
  <endpoint
   address = "http://localhost:8080/MagicEightBallService"
   binding = "basicHttpBinding" bindingConfiguration = "BasicHttpBinding_IEightBall"
   contract = "IEightBall" name = "BasicHttpBinding_IEightBall" />
</client>
```

此时，您可以将这两个文件包含到客户端项目中（并引用 `System.ServiceModel.dll` 程序集），然后使用代理类型与远程 WCF 服务进行通信。但是，这里将采用不同的方法，探讨 Visual Studio 如何帮助您进一步自动化创建客户端代理文件的过程。

## 使用 Visual Studio 生成代理代码

与任何优秀的命令行工具一样，`svcutil.exe` 提供了大量选项，可用于控制客户端代理的生成方式。如果您不需要这些高级选项，可以使用 Visual Studio IDE 生成相同的两个文件。对于客户端项目，创建一个新的控制台应用程序项目，然后只需从“项目”菜单中选择“添加服务引用”选项。

激活此菜单选项后，系统将提示您输入服务 URI。此时，单击“转到”按钮以查看服务描述（参见图 25-7）。

![9781484213339_Fig25-07.jpg](img/image01861.jpeg)

图 25-7. 使用 Visual Studio 生成代理文件

除了创建代理文件并将其插入到当前项目中之外，此工具还会自动为您引用 WCF 程序集。按照命名约定，代理类定义在名为 `ServiceReference1` 的命名空间中，该命名空间嵌套在客户端的命名空间内（以避免可能的名称冲突）。以下是完整的客户端代码：

```
// 代理的位置。
using MagicEightBallServiceClient.ServiceReference1;

namespace MagicEightBallServiceClient
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** 向魔法八球提问 *****\n");

using (EightBallClient ball = new EightBallClient())
      {
        Console.Write("您的问题：");
        string question = Console.ReadLine();
        string answer =
          ball.ObtainAnswerToQuestion(question);
        Console.WriteLine("八球说：{0}", answer);
      }
      Console.ReadLine();
    }
  }
}
```

现在假设您的 WCF 控制台主机正在运行，以便您可以执行客户端。以下是可能的输出结果：

```
***** 向魔法八球提问 *****

您的问题：我什么时候能通关《辐射 4》？
八球说：不可能

按任意键继续...
```

![Image](img/image01664.jpeg) **源代码**  您可以在第 25 章的 `MagicEightBallServiceHTTP` 子目录中找到 `MagicEightBallServiceClient` 项目。

## 配置基于 TCP 的绑定

此时，主机和客户端应用程序都已配置为使用最简单的基于 HTTP 的绑定 `basicHttpBinding`。回想一下，将设置卸载到配置文件的好处是，您可以以声明方式更改底层管道，并为同一服务公开多个绑定。

为了说明这一点，您可以尝试一个小实验。在您的 `C:` 驱动器（或您保存代码的任何位置）上创建一个名为 `EightBallTCP` 的新文件夹；在此新文件夹中，创建两个名为 `Host` 和 `Client` 的子目录。

接下来，使用 Windows 资源管理器导航到主机项目的 `\bin\Debug` 文件夹（来自本章前面部分），并将 `MagicEightBallServiceHost.exe`、`MagicEightBallServiceHost.exe.config` 和 `MagicEightBallServiceLib.dll` 复制到 `C:\EightBallTCP\Host` 文件夹。现在使用简单的文本编辑器打开 `*.config` 文件进行编辑，并按如下方式修改现有内容：

```
<?xml version = "1.0" encoding = "utf-8" ?>
<configuration>
  <system.serviceModel>
    <services>
      <service name = "MagicEightBallServiceLib.MagicEightBallService">
        <endpoint address = ""
                  binding = "netTcpBinding"
                  contract = "MagicEightBallServiceLib.IEightBall"/>
        <host>
          <baseAddresses>
            <add baseAddress = "net.tcp://localhost:8090/MagicEightBallService"/>
          </baseAddresses>
        </host>
      </service>
    </services>
  </system.serviceModel>
</configuration>
```

本质上，此主机的 `*.config` 文件删除了所有 MEX 设置（因为您已经构建了代理），并确定它正在通过唯一端口使用 `netTcpBinding` 绑定类型。现在通过双击 `*.exe` 运行应用程序。如果一切顺利，您应该会看到如下所示的主机输出：

```
***** 基于控制台的 WCF 主机 *****

***** 主机信息 *****
地址：net.tcp://localhost:8090/MagicEightBallService
绑定：NetTcpBinding
协定：IEightBall

**********************
服务已就绪。
按 Enter 键终止服务。
```

为了完成测试，将 `MagicEightBallServiceClient.exe` 和 `MagicEightBallServiceClient.exe.config` 文件从客户端应用程序的 `\bin\Debug` 文件夹（来自本章前面部分）复制到 `C:\EightBallTCP\Client` 文件夹。像这样更新客户端配置文件：

```
<?xml version = "1.0" encoding = "utf-8" ?>
<configuration>
  <system.serviceModel>
    <client>
      <endpoint address = "net.tcp://localhost:8090/MagicEightBallService"
                binding = "netTcpBinding"
                contract = "ServiceReference1.IEightBall"
                name = "netTcpBinding_IEightBall" />
    </client>
  </system.serviceModel>
</configuration>
```

与 Visual Studio 代理生成器编写的配置相比，此客户端配置文件大大简化了。请注意，您已完全删除了现有的 `<bindings>` 元素。最初，`*.config` 文件包含一个带有 `<basicHttpBinding>` 子元素的 `<bindings>` 元素，该子元素提供了客户端绑定设置的许多详细信息（例如，超时）。



实际上，在这个示例中你并不需要那些细节，因为你会自动获得底层 `BasicHttpBinding` 对象的默认值。如果需要，你当然可以更新现有的 `<bindings>` 元素来定义 `<netTcpBinding>` 子元素的细节；不过，如果你对 `NetTcpBinding` 对象的默认值感到满意，则无需这样做。

无论如何，现在你应该能够运行客户端应用程序了。假设主机仍在后台运行，你将能够使用 TCP 在程序集之间传输数据。

![Image](img/image01664.jpeg) **源代码** 你可以在 `Chapter 25` 子目录中找到 MagicEightBallTCP 的配置文件。

## 简化配置设置

在完成本章第一个示例的过程中，你可能已经注意到，宿主配置逻辑相当冗长。例如，你的宿主 `*.config` 文件（针对原始的 basic HTTP 绑定）需要为服务定义一个 `<endpoint>` 元素，为 MEX 定义第二个 `<endpoint>` 元素，一个 `<baseAddresses>` 元素（技术上可选）以减少冗余的 URI，然后还需要一个 `<behaviors>` 部分来定义元数据交换的运行时特性。

可以肯定的是，学习如何编写宿主 `*.config` 文件是构建 WCF 服务时的一个主要障碍。更令人沮丧的是，大量 WCF 服务往往在宿主配置文件中需要相同的基本设置。例如，如果你要创建一个新的 WCF 服务和一个新的宿主，并希望使用支持 MEX 的 `<basicHttpBinding>` 来公开此服务，那么所需的 `*.config` 文件看起来几乎与你之前编写的完全相同。

幸运的是，自 .NET 4.0 发布以来，Windows Communication Foundation API 附带了许多简化功能，包括默认设置（以及其他快捷方式），这使得构建宿主配置文件的过程变得更加容易。

### 利用默认终结点

在支持默认终结点之前，如果你在 `ServiceHost` 对象上调用 `Open()`，但尚未在配置文件中指定至少一个 `<endpoint>` 元素，运行时将抛出异常。如果你在代码中调用 `AddServiceEndpoint()` 来指定终结点，也会得到类似的结果。然而，自 .NET 4.5 发布以来，每个 WCF 服务都会自动获得*默认终结点*，这些终结点捕获了每个受支持协议的常见配置细节。

如果你打开 .NET 4.5 的 `machine.config` 文件，会发现一个名为 `<protocolMapping>` 的新元素。该元素记录了如果你未指定任何内容，默认使用哪些 WCF 绑定。

```
<system.serviceModel>
...
  <protocolMapping>
    <add scheme = "http" binding="basicHttpBinding"/>
    <add scheme = "net.tcp" binding="netTcpBinding"/>
    <add scheme = "net.pipe" binding="netNamedPipeBinding"/>
    <add scheme = "net.msmq" binding="netMsmqBinding"/>
  </protocolMapping>
    ...
</system.serviceModel>
```

要使用这些默认绑定，你只需在宿主配置文件中指定基地址即可。要查看实际效果，请在 Visual Studio 中打开基于 HTTP 的 MagicEightBallServiceHost 项目。现在，通过完全删除 WCF 服务的 `<endpoint>` 元素以及所有 MEX 特定数据来更新你的宿主 `*.config` 文件。你的配置文件现在应该如下所示：

```
<configuration>
  <system.serviceModel>
    <services>
      <service name = "MagicEightBallServiceLib.MagicEightBallService" >
        <host>
          <baseAddresses>
            <add baseAddress = "http://localhost:8080/MagicEightBallService"/>
          </baseAddresses>
        </host>
      </service>
    </services>
  </system.serviceModel>
</configuration>
```

因为你指定了一个有效的 HTTP `<baseAddress>`，你的宿主将自动使用 `basicHttpBinding`。如果你再次运行宿主，你将看到相同的 ABC 数据列表。

```
***** Console Based WCF Host *****

***** Host Info *****
Address: http://localhost:8080/MagicEightBallService
Binding: BasicHttpBinding
Contract: IEightBall
**********************
The service is ready.
Press the Enter key to terminate service.
```

你尚未启用 MEX，但稍后将使用另一种称为*默认行为配置*的简化功能来启用它。不过，首先你将学习如何使用多个绑定来公开单个 WCF 服务。

### 使用多个绑定公开单个 WCF 服务

自首次发布以来，WCF 就具备允许单个宿主使用多个终结点公开 WCF 服务的能力。例如，你可以通过向配置文件添加新的终结点，使用 HTTP、TCP 和命名管道绑定来公开 `MagicEightBallService`。一旦你重新启动宿主，所有必要的管道都会自动创建。

出于多种原因，这是一个巨大的优势。在 WCF 之前，使用多个绑定公开单个服务很困难，因为每种绑定类型（例如 HTTP 和 TCP）都有自己的编程模型。

尽管如此，允许调用者选择最合适的绑定的能力非常有用。内部调用者可能喜欢使用 TCP 绑定，而面向外部的客户端（公司防火墙之外）则需要使用 HTTP 来访问，同一台机器上的客户端则可能选择使用命名管道。

在 .NET 4.5 之前，要做到这一点，你的宿主配置文件需要手动定义多个 `<endpoint>` 元素。它还必须为每个协议定义多个 `<baseAddress>` 元素。然而，现在你可以简单地编写以下配置文件：

```
<configuration>
  <system.serviceModel>
    <services>
      <service name = "MagicEightBallServiceLib.MagicEightBallService" >
        <host>
          <baseAddresses>
            <add baseAddress = "http://localhost:8080/MagicEightBallService"/>
            <add baseAddress =
                "net.tcp://localhost:8099/MagicEightBallService"/>
          </baseAddresses>
        </host>
      </service>
    </services>
  </system.serviceModel>
</configuration>
```

如果你编译项目（以刷新部署的 `*.config` 文件）并重新启动宿主，你现在将看到以下终结点数据：

```
***** Console Based WCF Host *****

***** Host Info *****
Address: http://localhost:8080/MagicEightBallService
Binding: BasicHttpBinding
Contract: IEightBall

Address: net.tcp://localhost:8099/MagicEightBallService
Binding: NetTcpBinding
Contract: IEightBall

**********************
The service is ready.
Press the Enter key to terminate service.
```

既然你的 WCF 服务可以通过两个不同的终结点访问，你可能想知道调用者如何在这两者之间进行选择。当你生成客户端代理时，“添加服务引用”工具会为客户端 `*.config` 文件中每个公开的终结点分配一个字符串名称。在代码中，你可以将正确的字符串名称传递给代理的构造函数，这样就会使用正确的绑定。然而，在此之前，你需要为此修改后的宿主配置文件重新建立 MEX，并学习如何调整默认绑定的设置。

### 更改 WCF 绑定的设置

如果你在 C# 代码中指定服务的 ABC（本章稍后将进行此操作），那么如何更改 WCF 绑定的默认设置就变得显而易见了；你只需更改对象的属性值即可！例如，如果你想使用 `BasicHttpBinding`，但同时想更改超时设置，可以按如下方式操作：

```
void ConfigureBindingInCode()
{
  BasicHttpBinding binding = new BasicHttpBinding();
  binding.OpenTimeout = TimeSpan.FromSeconds(30);
  ...
}
```

一直以来，都可以以声明方式配置绑定的设置。例如，.NET 3.5 允许你构建一个宿主配置文件来更改 `BasicHttpBinding` 的 `OpenTimeout` 属性，如下所示：



```xml
<configuration>
  <system.serviceModel>
    <bindings>
      <basicHttpBinding>
        <binding name="myCustomHttpBinding"
                 openTimeout="00:00:30" />
      </basicHttpBinding>
    </bindings>
    <services>
      <service name="WcfMathService.MyCalc">
        <endpoint address="http://localhost:8080/MyCalc"
                  binding="basicHttpBinding"
                  bindingConfiguration="myCustomHttpBinding"
                  contract="WcfMathService.IBasicMath" />
      </service>
    </services>
  </system.serviceModel>
</configuration>
```

这里，你有一个名为 `WcfMathService.MyCalc` 的服务的配置文件，该服务支持一个名为 `IBasicMath` 的单一接口。请注意，`<bindings>` 部分允许你定义一个命名的 `<binding>` 元素，用于调整给定绑定的设置。在服务的 `<endpoint>` 中，你可以使用 `bindingConfiguration` 属性来连接你的特定设置。

这种托管配置仍然可以按预期工作；但是，如果你利用默认终结点，则无法将 `<binding>` 连接到 `<endpoint>`！幸运的是，你可以通过简单地省略 `<binding>` 元素的 `name` 属性来控制默认终结点的设置。例如，以下代码片段更改了后台使用的默认 `BasicHttpBinding` 和 `NetTcpBinding` 对象的一些属性：

```xml
<configuration>
  <system.serviceModel>
    <services>
      <service name="MagicEightBallServiceLib.MagicEightBallService" >
        <host>
          <baseAddresses>
            <add baseAddress="http://localhost:8080/MagicEightBallService"/>
            <add baseAddress="net.tcp://localhost:8099/MagicEightBallService"/>
          </baseAddresses>
        </host>
      </service>
    </services>
    <bindings>
      <basicHttpBinding>
        <binding openTimeout="00:00:30" />
      </basicHttpBinding>
      <netTcpBinding>
        <binding closeTimeout="00:00:15" />
      </netTcpBinding>
    </bindings>
  </system.serviceModel>
</configuration>
```

## 利用默认的 MEX 行为配置

代理生成工具必须在运行时发现服务的构成才能执行其工作。在 WCF 中，你可以通过启用 MEX 来允许这种运行时发现。同样，大多数主机配置文件需要启用 MEX（至少在开发期间）；幸运的是，配置 MEX 的方式很少改变，因此 .NET 4.5 及以上版本提供了一些方便的快捷方式。

最有用的快捷方式是开箱即用的 MEX 支持。你不再需要添加 MEX 终结点、定义命名的 MEX 服务行为，然后将命名的绑定连接到服务（就像你在 `MagicEightBallServiceHost` 的 HTTP 版本中所做的那样）；相反，你现在可以简单地添加以下内容：

```xml
<configuration>
  <system.serviceModel>
    <services>
      <service name="MagicEightBallServiceLib.MagicEightBallService" >
        <host>
          <baseAddresses>
            <add baseAddress="http://localhost:8080/MagicEightBallService"/>
            <add baseAddress="net.tcp://localhost:8099/MagicEightBallService"/>
          </baseAddresses>
        </host>
      </service>
    </services>
    <bindings>
      <basicHttpBinding>
        <binding openTimeout="00:00:30" />
      </basicHttpBinding>
      <netTcpBinding>
        <binding closeTimeout="00:00:15" />
      </netTcpBinding>
    </bindings>
    <behaviors>
      <serviceBehaviors>
        <behavior>
          <!-- 要获取默认的 MEX，
               不要为 <serviceMetadata> 元素命名 -->
          <serviceMetadata httpGetEnabled="true"/>
        </behavior>
      </serviceBehaviors>
    </behaviors>
  </system.serviceModel>
</configuration>
```

诀窍在于 `<serviceMetadata>` 元素不再具有 `name` 属性（同时注意 `<service>` 元素也不再需要 `behaviorConfiguration` 属性）。通过此调整，你可以在运行时免费获得 MEX 支持。要测试这一点，你可以运行你的主机（在编译以刷新配置文件之后），然后在浏览器中输入以下 URL：

```
http://localhost:8080/MagicEightBallService
```

完成此操作后，你可以单击网页顶部的 `wsdl` 链接来查看服务的 WSDL 描述（有关复习，请参阅图 25-6）。请注意，你不会看到主机的控制台窗口打印 MEX 终结点的数据，因为你没有在配置文件中为 `IMetadataExchange` 显式定义终结点。尽管如此，MEX 已启用，你可以开始构建客户端代理。

## 刷新客户端代理并选择绑定

假设你更新的主机已编译并在后台运行，你现在需要打开客户端应用程序并刷新当前的服务引用。首先，在解决方案资源管理器中打开 `Service References` 文件夹。接下来，右键单击当前的 `ServiceReference1`，然后选择 `Update Service Reference` 菜单选项（参见图 25-8）。

![9781484213339_Fig25-08.jpg](img/image01862.jpeg)

图 25-8. 刷新代理和客户端 *.config 文件

完成此操作后，你将看到客户端的 `*.config` 文件有两个绑定可供选择：一个用于 HTTP，一个用于 TCP。如你所见，你为每个绑定都赋予了合适的名称。以下是刷新后的配置文件的部分列表：

```xml
<configuration>
  <system.serviceModel>
    <bindings>
      <basicHttpBinding>
        <binding name="BasicHttpBinding_IEightBall" ... />
      </basicHttpBinding>
      <netTcpBinding>
        <binding name="NetTcpBinding_IEightBall" ... />
      </netTcpBinding>
    </bindings>
    ...
  </system.serviceModel>
</configuration>
```

客户端在创建代理对象时可以使用这些名称来选择要使用的绑定。因此，如果你的客户端想要使用 TCP，你可以按如下方式更新客户端 C# 代码：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 向魔法 8 球提问 *****\n");

  using (EightBallClient ball = new EightBallClient("NetTcpBinding_IEightBall"))
  {
    ...
  }
  Console.ReadLine();
}
```

如果客户端更愿意使用 HTTP 绑定，你可以编写以下代码：

```csharp
using (EightBallClient ball = new
       EightBallClient("BasicHttpBinding_IEightBall"))
{
  ...
}
```

这就结束了当前的示例，该示例展示了许多有用的快捷方式。这些功能简化了你编写托管配置文件的方式。接下来，你将看到如何使用 WCF 服务库项目模板。

![Image](img/image01664.jpeg) **源代码** 你可以在 `Chapter 25` 子目录中找到 `MagicEightBallServiceHTTPDefaultBindings` 项目。

## 使用 WCF 服务库项目模板

在构建一个与你在第 21 章中创建的 `AutoLot` 数据库通信的更复杂的 WCF 服务之前，下一个示例将说明许多重要主题，包括 WCF 服务库项目模板的优势、WCF 测试客户端、WCF 配置编辑器、在 Windows 服务中托管 WCF 服务以及异步客户端调用。为了专注于这些新概念，这个 WCF 服务将故意保持简单。

### 构建一个简单的数学服务



# 开始

首先，创建一个名为`MathServiceLibrary`的新 WCF 服务库项目，确保在“新建项目”对话框的 WCF 节点下选择了正确的选项（如果需要提示，请参见图 25-2）。现在将初始的`IService1.cs`文件重命名为`IBasicMath.cs`。完成后，*删除*`MathServiceLibrary`命名空间中的所有示例代码，并将其替换为以下代码：

```
[ServiceContract(Namespace="http://MyCompany.com")]
public interface IBasicMath
{
  [OperationContract]
  int Add(int x, int y);
}
```

接下来，将`Service1.cs`文件重命名为`MathService.cs`，再次删除`MathServiceLibrary`命名空间中的所有示例代码，并按如下方式实现服务协定：

```
public class MathService : IBasicMath
{
  public int Add(int x, int y)
  {
    // 模拟一个耗时请求。
    System.Threading.Thread.Sleep(5000);
    return x + y;
  }
}
```

另请注意，此`*.config`文件已启用对 MEX 的支持；默认情况下，服务终结点使用`basicHttpBinding`协议。

## 使用 WcfTestClient.exe 测试 WCF 服务

使用 WCF 服务库项目的一个好处是，当调试或运行库时，它会读取`*.config`文件中的设置，并使用它们加载 WCF 测试客户端应用程序（`WcfTestClient.exe`）。这个基于 GUI 的应用程序允许您在构建 WCF 服务时测试服务接口的每个成员；这意味着您不必像之前那样为了测试目的而手动构建主机/客户端。

图 25-9 显示了`MathService`的测试环境。请注意，当双击接口方法时，可以指定输入参数并调用该成员。

![9781484213339_Fig25-09.jpg](img/image01863.jpeg)

图 25-9. 使用 WcfTestClient.exe 测试 WCF 服务

此工具在创建 WCF 服务库项目时即可直接使用；但请注意，您可以通过在命令行中指定 MEX 终结点来启动此工具，以测试任何 WCF 服务。例如，如果启动`MagicEightBallServiceHost.exe`应用程序，可以在开发人员命令提示符下指定以下命令：

```
wcftestclient http://localhost:8080/MagicEightBallService
```

执行此操作后，您可以类似地调用`ObtainAnswerToQuestion()`。

## 使用 SvcConfigEditor.exe 更改配置文件

使用 WCF 服务库项目的另一个好处是，您可以在解决方案资源管理器中右键单击`App.config`文件，以激活基于 GUI 的服务配置编辑器`SvcConfigEditor.exe`（参见图 25-10）。同样的技术也可以用于已引用 WCF 服务的客户端应用程序。

![9781484213339_Fig25-10.jpg](img/image01864.jpeg)

图 25-10. 基于 GUI 的*.config 文件编辑从此处开始

激活此工具后，您可以使用友好的用户界面更改基于 XML 的数据。使用此类工具维护`*.config`文件有许多好处。首先（也是最重要的），您可以确信生成的标记符合预期格式且没有拼写错误。其次，这是查看可分配给给定属性的有效值的好方法。最后，您不再需要手动编写繁琐的 XML 数据。

图 25-11 显示了服务配置编辑器的整体外观。说实话，可以用整整一章来描述`SvcConfigEditor.exe`支持的所有有趣选项。请务必花时间研究此工具；另请注意，按 F1 键可以访问相当详细的帮助系统。

![9781484213339_Fig25-11.jpg](img/image01865.jpeg)

图 25-11. 使用 WCF 服务配置编辑器



![Image](img/image01664.jpeg) **注意** `SvcConfigEditor.exe` 实用工具可以编辑（或创建）配置文件，即使你未选择初始的 WCF 服务库项目。请使用开发者命令窗口启动该工具，然后通过“文件”->“打开”菜单选项加载现有的 `*.config` 文件进行编辑。

你无需进一步配置 WCF `MathService`；此时，你可以继续执行构建自定义宿主程序的任务。

## 在 Windows 服务中托管 WCF 服务

在控制台应用程序（或 GUI 桌面应用程序）中托管 WCF 服务对于生产级服务器来说并非理想选择，因为宿主程序必须持续在后台可见运行才能为客户端提供服务。即使你将宿主应用程序最小化到 Windows 任务栏，仍然很容易意外关闭宿主程序，从而终止与所有客户端应用程序的连接。

![Image](img/image01664.jpeg) **注意** 虽然桌面 Windows 应用程序确实*不必*显示主窗口，但典型的 `*.exe` 文件需要用户交互才能加载可执行文件。不过，你可以配置一个 Windows 服务（下文将介绍），使其即使在没有用户登录到工作站的情况下也能运行。

如果你构建的是内部 WCF 应用程序，另一个选择是将 WCF 服务库托管在专用的 Windows 服务中。这样做的一个好处是，你可以将 Windows 服务配置为在目标机器启动时自动启动。另一个好处是，Windows 服务在后台静默运行（与控制台应用程序不同），并且不需要用户交互（并且宿主计算机上无需安装 IIS）。

接下来，你将学习如何构建这样的宿主程序。首先创建一个名为 `MathWindowsServiceHost` 的新 Windows 服务项目（参见图 25-12）。完成后，使用解决方案资源管理器将初始的 `Service1.cs` 文件重命名为 `MathWinService.cs`。

![9781484213339_Fig25-12.jpg](img/image01866.jpeg)

图 25-12. 创建用于托管 WCF 服务的 Windows 服务

## 在代码中指定 ABC

现在假设你已经引用了 `MathServiceLibrary.dll` 和 `System.ServiceModel.dll` 程序集。你只需在 Windows 服务类型的 `OnStart()` 和 `OnStop()` 方法中使用 `ServiceHost` 类型。打开服务宿主类的代码文件（右键点击设计器并选择“查看代码”），并添加以下逻辑：

```
// 务必导入这些命名空间：
using MathServiceLibrary;
using System.ServiceModel;

namespace MathWindowsServiceHost
{
  public partial class MathWinService: ServiceBase
  {
    // ServiceHost 类型的成员变量。
    private ServiceHost myHost;

    public MathWinService()
    {
      InitializeComponent();
    }

    protected override void OnStart(string[] args)
    {
      // 为了绝对安全。
      if (myHost != null)
      {
        myHost.Close();
        myHost = null;
      }

      // 创建宿主。
      myHost = new ServiceHost(typeof(MathService));

      // 代码中的 ABC！
      Uri address = new Uri("http://localhost:8080/MathServiceLibrary");
      WSHttpBinding binding = new WSHttpBinding();
      Type contract = typeof(IBasicMath);

      // 添加此终结点。
      myHost.AddServiceEndpoint(contract, binding, address);

      // 打开宿主。
      myHost.Open();
    }

    protected override void OnStop()
    {
      // 关闭宿主。
      if(myHost != null)
        myHost.Close();
    }
  }
}
```

虽然为 WCF 服务构建 Windows 服务宿主时，使用配置文件并无不可，但此处（为了改变一下节奏）你将使用 `Uri`、`WSHttpBinding` 和 `Type` 类以编程方式建立终结点，而不是使用 `*.config` 文件。创建好 ABC 的每个方面后，通过调用 `AddServiceEndpoint()` 以编程方式通知宿主。

如果你希望告知运行时你想访问存储在 .NET 4.6 `machine.config` 文件中的每个默认终结点绑定，你可以在调用 `ServiceHost` 构造函数时指定基址，从而简化编程逻辑。在这种情况下，你无需在代码中手动指定 ABC 或调用 `AddServiceEndpoint()`，而是调用 `AddDefaultEndpoints()`。请考虑以下更新：

```
protected override void OnStart(string[] args)
{
  if (myHost != null)
  {
    myHost.Close();
  }
  // 创建宿主并为 HTTP 绑定指定 URL。
  myHost = new ServiceHost(typeof(MathService),
           new Uri("http://localhost:8080/MathServiceLibrary"));

  // 选择使用默认终结点！
  myHost.AddDefaultEndpoints();

  // 打开宿主。
  myHost.Open();
}
```

## 启用 MEX

虽然你也可以通过编程方式启用 MEX，但此处你将选择使用配置文件。将包含以下默认 MEX 设置的 `App.config` 文件修改到你的 Windows 服务项目中：

```
<?xml version = "1.0" encoding = "utf-8" ?>
<configuration>
  <system.serviceModel>
    <services>
      <service name = "MathServiceLibrary.MathService">
    </service>
  </services>

  <behaviors>
    <serviceBehaviors>
      <behavior>
        <serviceMetadata httpGetEnabled = "true"/>
      </behavior>
    </serviceBehaviors>
  </behaviors>

</system.serviceModel>
</configuration>
```

## 创建 Windows 服务安装程序

要向操作系统注册你的 Windows 服务，你需要在项目中添加一个安装程序，其中包含允许你注册服务所需的代码。为此，请右键点击 Windows 服务设计器界面，然后选择“添加安装程序”（参见图 25-13）。

![9781484213339_Fig25-13.jpg](img/image01867.jpeg)

图 25-13. 为 Windows 服务添加安装程序

完成此操作后，你会看到两个组件已添加到代表安装程序的新设计器界面中。第一个组件（默认名为 `serviceProcessInstaller1`）代表一个可以在目标机器上安装新 Windows 服务的项目。在设计器中选择此项目，并使用属性窗口将 `Account` 属性设置为 `LocalSystem`（参见图 25-14）。

![9781484213339_Fig25-14.jpg](img/image01868.jpeg)

图 25-14. 确保以本地系统帐户运行 Windows 服务

第二个组件（默认名为 `serviceInstaller1`）代表一个将安装你的特定 Windows 服务的类型。再次使用属性窗口将 `ServiceName` 属性更改为 `MathService`，将 `StartType` 属性设置为 `Automatic`，并使用 `Description` 属性为你的 Windows 服务添加友好的描述（参见图 25-15）。

![9781484213339_Fig25-15.jpg](img/image01869.jpeg)

图 25-15. 配置安装程序详细信息

此时，你可以编译你的应用程序了。

## 安装 Windows 服务

可以使用传统的安装程序（例如 `*.msi` 安装程序）或通过 `installutil.exe` 命令行工具在宿主机器上安装 Windows 服务。

![Image](img/image01664.jpeg) **注意** 要使用 `installutil.exe` 安装 Windows 服务，你必须在管理员权限下启动开发者命令提示符。为此，请右键点击“开发者命令提示符”图标，然后选择“以管理员身份运行”。

使用命令提示符，切换到 `MathWindowsServiceHost` 项目的 `\bin\Debug` 文件夹。现在，输入以下命令（请确保你以管理员身份运行！）：

```
installutil MathWindowsServiceHost.exe
```



假设安装成功，现在可以打开控制面板“管理工具”文件夹下的“服务”小程序。你应该能看到你的 Windows 服务按字母顺序列出的友好名称。找到它后，请确保使用“启动”链接在本地计算机上启动该服务（参见图 25-16）。

![9781484213339_Fig25-16.jpg](img/image01870.jpeg)

图 25-16. 查看承载 WCF 服务的 Windows 服务

现在服务已正常运行，最后一步是构建一个客户端应用程序来使用其服务。

![Image](img/image01664.jpeg) **源代码** 你可以在 `Chapter 25` 子目录中找到 `MathWindowsServiceHost` 项目。

## 从客户端异步调用服务

创建一个名为 `MathClient` 的新控制台应用程序项目，并使用 Visual Studio 的“添加服务引用”选项，为正在运行的 WCF 服务（当前由后台运行的 Windows 服务承载）设置服务引用（你需要在“地址”框中输入 URL，应为 `http://localhost:8080/MathServiceLibrary`）。但是，先不要点击“确定”按钮！请注意，“添加服务引用”对话框左下角有一个“高级”按钮（参见图 25-17）。

![9781484213339_Fig25-17.jpg](img/image01871.jpeg)

图 25-17. 引用你的 `MathService` 并准备配置高级设置

现在点击此按钮以查看其他代理配置设置（参见图 25-18）。你可以使用此对话框生成代码，从而以异步方式调用远程方法，前提是勾选“生成异步操作”单选选项。现在请勾选此选项。

![9781484213339_Fig25-18.jpg](img/image01872.jpeg)

图 25-18. 高级客户端代理配置选项

此时，代理代码包含额外的方法，允许你使用第 19 章中描述的 `Begin`/`End` 异步调用模式来调用服务协定的每个成员。以下是一个简单的实现，它使用 lambda 表达式而不是强类型的 `AsyncCallback` 委托：

```
using System;
using MathClient.ServiceReference1;
...

namespace MathClient
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** 异步数学客户端 *****\n");

using (BasicMathClient proxy = new BasicMathClient())
      {
        proxy.Open();

// 以异步方式添加数字，使用 lambda 表达式。
        IAsyncResult result = proxy.BeginAdd(2, 3,
          ar =>
          {
            Console.WriteLine("2 + 3 = {0}", proxy.EndAdd(ar));
          },
          null);

while (!result.IsCompleted)
        {
          Thread.Sleep(200);
          Console.WriteLine("客户端工作中...");
        }
      }
      Console.ReadLine();
    }
  }
}
```

![Image](img/image01664.jpeg) **源代码** 你可以在 `Chapter 25` 子目录中找到 `MathClient` 项目。

## 设计 WCF 数据协定

本章的最后一个示例向你展示如何构造 WCF *数据协定*。之前的 WCF 服务定义了操作基本 CLR 数据类型的简单方法。当你使用任何 HTTP 绑定类型（例如 `basicHttpBinding` 和 `wsHttpBinding`）时，传入和传出的简单数据类型会自动格式化为 XML 元素。与此相关，如果你使用基于 TCP 的绑定（例如 `netTcpBinding`），简单数据类型的参数和返回值将使用紧凑的二进制格式进行传输。

![Image](img/image01664.jpeg) **注意** WCF 运行时也会自动编码任何标记有 `[Serializable]` 属性的类型；然而，这不是定义 WCF 协定的首选方式，仅出于向后兼容性而包含。

但是，当你定义使用自定义类作为参数或返回值的服务协定时，最佳实践是使用 WCF 数据协定对此类数据进行建模。简而言之，数据协定是使用 `[DataContract]` 属性修饰的类型。同样，你必须使用 `[DataMember]` 属性标记你期望用作提议协定一部分的每个字段。

![Image](img/image01664.jpeg) **注意** 在 .NET 平台的早期版本中，必须使用 `[DataContract]` 和 `[DataMember]` 来确保自定义数据类型被正确表示。微软后来放宽了这一要求；从技术上讲，你不必在自定义数据类型上使用这些属性；然而，这被认为是 .NET 的最佳实践。

### 使用以 Web 为中心的 WCF 服务项目模板

下一个 WCF 服务将允许外部调用者与你在第 21 章中创建的 `AutoLot` 数据库进行交互。此外，这个最终的 WCF 服务将使用基于 Web 的 WCF 服务模板创建，并托管在 IIS 下。

首先，以管理员权限启动 Visual Studio，然后访问“文件”![image](img/image01665.jpeg)“新建”![image](img/image01665.jpeg)“网站”菜单选项。选择“WCF 服务”项目类型，并确保“Web 位置”下拉列表设置为 HTTP（这会将服务安装在 IIS 下）。从以下 URI 公开服务：

```
http://localhost/AutoLotWCFService
```

图 25-19 显示了配置好的项目。

![9781484213339_Fig25-19.jpg](img/image01873.jpeg)

图 25-19. 创建以 Web 为中心的 WCF 服务

完成此操作后，设置对你在第 21 章中创建的 `AutoLotDAL.dll` 程序集的引用（使用“网站”![image](img/image01665.jpeg)“添加引用”菜单选项）。你会看到一些示例起始代码（位于 `App_Code` 文件夹下），你需要将其删除。首先将初始的 `IService.cs` 文件重命名为 `IAutoLotService.cs`，然后在新命名的文件中定义初始服务协定，如下所示：

```
[ServiceContract]
public interface IAutoLotService
{
  [OperationContract]
  void InsertCar(int id, string make, string color, string petname);

[OperationContract]
  void InsertCar(InventoryRecord car);

[OperationContract]
  InventoryRecord[] GetInventory();
}
```

此接口定义了三个方法，其中一个方法返回一个（尚未创建的）`InventoryRecord` 类型的数组。你可能还记得，`InventoryDAL` 的 `GetInventory()` 方法只是返回一个 `DataTable` 对象，这可能会让你疑惑为什么你的服务的 `GetInventory()` 方法不这样做。

虽然从 WCF 服务方法返回 `DataTable` 是可行的，但请记住，WCF 的构建是为了遵循 SOA 原则，其中之一是针对协定而非实现进行编程。

因此，你不会向外部调用者返回 .NET 特定的 `DataTable` 类型；相反，你将返回一个自定义数据协定（`InventoryRecord`），该协定将以与平台无关的方式在包含的 WSDL 文档中正确表达。

另请注意，前面列出的接口定义了一个名为 `InsertCar()` 的重载方法。第一个版本接受四个传入参数，而第二个版本接受一个 `InventoryRecord` 类型作为输入。你可以按如下方式定义 `InventoryRecord` 数据协定：

```
[DataContract]
public class InventoryRecord
{
  [DataMember]
  public int ID;

[DataMember]
  public string Make;

[DataMember]
  public string Color;

[DataMember]
  public string PetName;
}
```



如果你要实现当前的`IAutoLotService`接口，然后构建一个宿主并尝试从客户端调用这些方法，你可能会惊讶地发现会得到一个运行时异常。原因：WSDL 描述的要求之一是，从给定端点公开的每个方法必须具有**唯一名称**。因此，虽然方法重载在 C#中完全可行，但当前的 Web 服务规范不允许两个同名的`InsertCar()`方法。

幸运的是，`[OperationContract]`属性支持一个命名属性（`Name`），允许你指定 C#方法在 WSDL 描述中的表示方式。因此，你可以按如下方式更新第二个版本的`InsertCar()`：

```
public interface IAutoLotService
{
...
  [OperationContract(Name = "InsertCarWithDetails")]
  void InsertCar(InventoryRecord car);
}
```

## 实现服务协定

现在将`Service.cs`重命名为`AutoLotService.cs`。`AutoLotService`类型按如下方式实现`IAutoLotService`接口（确保将`AutoLotConnectedLayer`和`System.Data`命名空间导入到此代码文件中，并根据需要更新连接字符串）：

```
using AutoLotDAL.ConnectedLayer;
using System.Data;

public class AutoLotService : IAutoLotService
{
  private const string ConnString =
    @"Data Source=(local)\SQLEXPRESS;Initial Catalog=AutoLot"+
     ";Integrated Security=True";

public void InsertCar(int id, string make, string color, string petname)
  {
    InventoryDAL d = new InventoryDAL();
    d.OpenConnection(ConnString);
    d.InsertAuto(id, color, make, petname);
    d.CloseConnection();
  }

public void InsertCar(InventoryRecord car)
  {
    InventoryDAL d = new InventoryDAL();
    d.OpenConnection(ConnString);
    d.InsertAuto(car.ID, car.Color, car.Make, car.PetName);
    d.CloseConnection();
  }

public InventoryRecord[] GetInventory()
  {
    // First, get the DataTable from the database.
    InventoryDAL d = new InventoryDAL();
    d.OpenConnection(ConnString);
    DataTable dt = d.GetAllInventoryAsDataTable();
    d.CloseConnection();

// Now make a List<T> to contain the records.
    List<InventoryRecord> records = new List<InventoryRecord>();

// Copy the data table into List<> of custom contracts.
    DataTableReader reader = dt.CreateDataReader();
    while (reader.Read())
    {
      InventoryRecord r = new InventoryRecord();
      r.ID = (int)reader["CarID"];
      r.Color = ((string)reader["Color"]);
      r.Make = ((string)reader["Make"]);
      r.PetName = ((string)reader["PetName"]);
      records.Add(r);
    }

// Transform List<T> to array of InventoryRecord types.
    return (InventoryRecord[])records.ToArray();
  }
}
```

上述代码无需过多解释。为简单起见，我们硬编码了连接字符串值（你可能需要根据机器设置进行调整），而不是将其存储在`Web.config`文件中。由于数据访问库完成了与`AutoLot`数据库通信的所有实际工作，你只需将传入参数传递给`InventoryDAL`类类型的`InsertAuto()`方法即可。另一个值得注意的地方是将`DataTable`对象的值映射到`InventoryRecord`类型的泛型列表（使用`DataTableReader`），然后将`List<T>`转换为`InventoryRecord`类型的数组。

## `*.svc`文件的作用

创建面向 Web 的 WCF 服务时，你会发现项目中包含一个扩展名为`*.svc`的特定文件。此文件是 IIS 托管的任何 WCF 服务所必需的；它描述了安装点中服务实现的名称和位置。由于你已更改了起始文件和 WCF 类型的名称，现在必须按如下方式更新`Service.svc`文件的内容：

```
<%@ ServiceHost Language="C#" Debug="true"
  Service="AutoLotService" CodeBehind="~/App_Code/AutoLotService.cs" %>
```

## 检查`Web.config`文件

在 HTTP 下创建的 WCF 服务的`Web.config`文件将使用本章前面介绍的许多 WCF 简化功能。正如在本书后面学习 ASP.NET 时会更详细描述的那样，`Web.config`文件的作用类似于可执行文件的`*.config`文件；但它还控制许多特定于 Web 的设置。在此示例中，请注意 MEX 已启用，并且你无需手动指定自定义`<endpoint>`。

```
<configuration>
...

<system.serviceModel>
    <behaviors>
      <serviceBehaviors>
        <behavior>
          <!-- 为避免泄露元数据信息，
               请将以下值设置为 false，并在部署前移除上面的元数据终结点 -->
          <serviceMetadata httpGetEnabled="true" httpsGetEnabled="true" />
          <!-- 为调试目的接收错误中的异常详细信息，
               请将以下值设置为 true。
               在部署前设置为 false，以避免
               泄露异常信息 -->
          <serviceDebug includeExceptionDetailInFaults="false"/>
        </behavior>
      </serviceBehaviors>
    </behaviors>
    <serviceHostingEnvironment aspNetCompatibilityEnabled="true"
                               multipleSiteBindingsEnabled="true" />
  </system.serviceModel>

...
</configuration>
```

## 测试服务

现在，你可以构建任何类型的客户端来测试服务，包括将`*.svc`文件的终结点传递给`WcfTestClient.exe`应用程序。

```
WcfTestClient http://localhost/AutoLotWCFService/Service.svc
```

如果你想构建自定义客户端应用程序，可以使用“添加服务引用”对话框，就像本章前面为`MagicEightBallServiceClient`和`MathClient`项目示例所做的那样。

![Image](img/image01664.jpeg) **源代码** 你可以在第 25 章子目录中找到`AutoLotService`项目。

至此，我们对 Windows Communication Foundation API 的介绍就结束了。当然，WCF 的内容远不止本章入门所能涵盖的；但是，如果你理解了这里介绍的材料，你就具备了很好的基础，可以进一步根据需要探索更多细节。如果你想了解更多关于 WCF 的信息，请务必查阅.NET Framework 4.6 SDK 文档。

## 总结

本章向你介绍了 Windows Communication Foundation（WCF），它代表了.NET 平台下的核心分布式编程 API。正如本章所述，WCF 的主要动机是提供一个统一的对象模型，将许多（以前不相关的）分布式计算 API 整合到一个统一的框架下。此外，WCF 服务由指定的地址、绑定和协定表示（你可以通过友好的缩写 ABC 轻松记住）。

你还了解到，典型的 WCF 应用程序涉及三个相互关联的程序集。第一个程序集定义了表示服务功能的服务协定和服务类型。然后，该程序集由自定义可执行文件、IIS 虚拟目录或 Windows 服务托管。最后，客户端程序集使用生成的代码文件（定义了代理类型）以及应用程序配置文件中的设置来与远程类型通信。

本章还介绍了如何使用许多 WCF 编程工具，例如`SvcConfigEditor.exe`（允许你修改`*.config`文件）、`WcfTestClient.exe`应用程序（用于快速测试 WCF 服务）以及各种 Visual Studio WCF 项目模板。你还了解了许多配置简化功能，包括默认终结点和行为。

PART VII

![image](img/image01666.jpeg)

Windows Presentation Foundation

CHAPTER 26

![image](img/image01666.jpeg)



# 介绍 Windows Presentation Foundation 与 XAML

当 .NET 平台 1.0 版本发布时，需要构建图形桌面应用程序的程序员使用了名为 Windows Forms 和 GDI+ 的两个 API，它们主要封装在 `System.Windows.Forms.dll` 和 `System.Drawing.dll` 程序集中。虽然 Windows Forms/GDI+ 是构建传统桌面 GUI 的优秀 API，但微软从 .NET 3.0 开始，推出了一种替代性的 GUI 桌面 API，名为 Windows Presentation Foundation (WPF)。

本章作为 WPF 的入门章节，首先探讨了这个新 GUI 框架背后的动机，这将帮助你了解 Windows Forms/GDI+ 与 WPF 编程模型之间的差异。接着，你将了解该 API 支持的不同类型的 WPF 应用程序，并认识几个重要类的角色，包括 `Application`、`Window`、`ContentControl`、`Control`、`UIElement` 和 `FrameworkElement`。在此过程中，你将学习如何仅使用 C# 代码来拦截键盘和鼠标活动、定义应用程序范围内的数据以及执行其他常见的 WPF 任务。

然后，本章将向你介绍一种基于 XML 的语法，名为 *可扩展应用程序标记语言*（XAML；发音为 “zammel”）。在这里，你将学习 XAML 的语法和语义（包括附加属性语法、类型转换器和标记扩展的作用），并了解如何在运行时生成、加载和解析 XAML。此外，你还将学习如何将 XAML 数据集成到 C# WPF 代码库中（以及这样做的益处）。

本章最后将探讨 Visual Studio 中集成的 WPF 设计器。在这里，你将构建自己的自定义 XAML 编辑器/解析器，这将说明如何在运行时操作 XAML 以构建动态用户界面。

## WPF 背后的动机

多年来，微软创建了许多图形用户界面工具包（原始的 C/C++/Windows API 开发、VB6、MFC 等）来构建桌面可执行程序。这些 API 中的每一个都提供了一个代码库来表示 GUI 应用程序的基本方面，包括主窗口、对话框、控件、菜单系统和其他基本必需品。随着 .NET 平台的首次发布，Windows Forms API 凭借其简单而强大的对象模型，迅速成为 UI 开发的首选模型。

虽然许多功能齐全的桌面应用程序已使用 Windows Forms 成功创建，但事实是，这种编程模型相当*不对称*。简而言之，`System.Windows.Forms.dll` 和 `System.Drawing.dll` 并未直接支持构建功能丰富的桌面应用程序所需的许多附加技术。为了说明这一点，请考虑 WPF 发布之前 GUI 桌面开发的临时性质（参见表 26-1）。

表 26-1. 所需功能的 WPF 前解决方案

| 所需功能 | 技术 |
| --- | --- |
| 构建带控件的窗口 | Windows Forms |
| 2D 图形支持 | GDI+ (`System.Drawing.dll`) |
| 3D 图形支持 | DirectX API |
| 流媒体视频支持 | Windows Media Player API |
| 流式文档支持 | 对 PDF 文件的程序化操作 |

如你所见，Windows Forms 开发人员必须从许多不相关的 API 和对象模型中引入类型。虽然使用这些不同的 API 在语法上看起来可能相似（毕竟只是 C# 代码），但你可能也会同意，每种技术都需要截然不同的思维方式。例如，使用 DirectX 创建 3D 渲染动画所需的技能与将数据绑定到网格所需的技能完全不同。可以肯定的是，Windows Forms 程序员很难掌握每个 API 的不同特性。

### 统一不同的 API

WPF（随 .NET 3.0 引入）被特意创建出来，旨在将这些以前不相关的编程任务合并到一个统一的对象模型中。因此，如果你需要创作一个 3D 动画，则无需手动针对 DirectX API 进行编程（尽管你可以这样做），因为 3D 功能已直接内置于 WPF 中。为了了解事情变得多么清晰，请考虑表 26-2，该表展示了自 .NET 3.0 以来引入的桌面开发模型。

表 26-2. .NET 3.0 所需功能的解决方案

| 所需功能 | 技术 |
| --- | --- |
| 构建带控件的表单 | WPF |
| 2D 图形支持 | WPF |
| 3D 图形支持 | WPF |
| 流媒体视频支持 | WPF |
| 流式文档支持 | WPF |

这里显而易见的好处是，.NET 程序员现在拥有一个单一的、*对称的* API，可以满足所有常见的 GUI 桌面编程需求。一旦你熟悉了关键 WPF 程序集的功能和 XAML 的语法，你会惊讶于自己能够如此快速地创建非常复杂的用户界面。

### 通过 XAML 实现关注点分离

也许最引人注目的好处之一是，WPF 提供了一种方法，可以将 GUI 应用程序的外观与其驱动的编程逻辑清晰地分离开来。使用 XAML，可以通过 XML *标记*来定义应用程序的 UI。然后，可以将此标记（理想情况下使用 Microsoft Visual Studio 或 Microsoft Expression Blend 等工具生成）连接到相关的 C# 代码文件，以提供程序功能的核心部分。

![图片](img/image01664.jpeg) **注意** XAML 并不仅限于 WPF 应用程序。任何应用程序都可以使用 XAML 来描述 .NET 对象的树状结构，即使这些对象与可见的用户界面无关。例如，Windows Workflow Foundation API 使用基于 XAML 的语法来定义业务流程和自定义活动。同样，其他 .NET GUI 框架，如 Silverlight（虽在衰落，但至今仍广泛使用）、Windows Phone 和 Windows 10 应用程序，都使用了 XAML。

当你深入研究 WPF 时，你可能会惊讶于这种“桌面标记”所提供的灵活性。XAML 不仅允许你在标记中定义简单的 UI 元素（按钮、网格、列表框等），还可以定义交互式 2D 和 3D 图形、动画、数据绑定逻辑以及多媒体功能（例如视频播放）。

XAML 还使得自定义控件渲染其视觉外观变得非常容易。例如，定义一个显示公司徽标动画的圆形按钮控件只需要几行标记。如第 29 章所示，WPF 控件可以通过样式和模板进行修改，这使你可以轻松地更改应用程序的整体外观，而无需太多麻烦。与 Windows Forms 开发不同，从头开始构建自定义 WPF 控件的唯一令人信服的理由是，当你需要更改控件的*行为*时（例如，添加自定义方法、属性或事件；子类化现有控件以重写虚拟成员）。如果你只需要更改控件的*外观*（例如，一个圆形动画按钮），你可以完全通过标记来实现。

### 提供优化的渲染模型

诸如 Windows Forms、MFC 或 VB6 之类的 GUI 工具包，使用一种基于 C 的低级 API（GDI）来执行所有图形渲染请求（包括 UI 元素（如按钮和列表框）的渲染），该 API 多年来一直是 Windows 操作系统的一部分。GDI 为典型的业务应用程序或简单的图形程序提供了足够的性能；然而，如果 UI 应用程序需要利用高性能图形，则需要 DirectX。



# WPF 编程模型

WPF 编程模型与 GDI 截然不同，因为在渲染图形数据时**不**使用`GDI`。所有渲染操作（例如，2D 图形、3D 图形、动画、控件渲染等）现在都使用`DirectX` API。第一个明显的好处是，WPF 应用程序将自动利用硬件和软件优化。此外，WPF 应用程序可以利用非常丰富的图形服务（模糊效果、抗锯齿、透明度等），而无需直接针对`DirectX` API 进行复杂编程。

![Image](img/image01664.jpeg) **注意** 尽管 WPF 将所有渲染请求推送到`DirectX`层，但这并不意味着 WPF 应用程序的性能能与直接使用非托管 C++ 和`DirectX`构建的应用程序相媲美。虽然在 .NET 4.6 中 WPF 取得了显著进步，但如果您打算构建需要最快执行速度的桌面应用程序（例如 3D 视频游戏），非托管 C++ 和`DirectX`仍然是最佳方法。

## 简化复杂的 UI 编程

回顾一下，Windows Presentation Foundation (WPF) 是一个用于构建桌面应用程序的 API，它将各种桌面 API 集成到单个对象模型中，并通过 XAML 提供了清晰关注点分离。除了这些主要优点之外，WPF 应用程序还受益于一种非常简单的方式，可以将服务集成到程序中，而这些服务在历史上实现起来非常复杂。以下是核心 WPF 功能的快速概述：

- 大量的布局管理器（远多于 Windows Forms），提供对内容放置和重新定位的极其灵活的控制。
- 使用增强的数据绑定引擎，以多种方式将内容绑定到 UI 元素。
- 内置样式引擎，允许您为 WPF 应用程序定义“主题”。
- 使用矢量图形，允许内容自动调整大小以适应托管应用程序的屏幕尺寸和分辨率。
- 支持 2D 和 3D 图形、动画以及视频和音频播放。
- 丰富的排版 API，例如支持 XML 纸张规范 (XPS) 文档、固定文档 (WYSIWYG)、流文档和文档注释（例如，便签 API）。
- 支持与旧版 GUI 模型（例如，Windows Forms、ActiveX 和 Win32 HWND）互操作。例如，您可以将自定义 Windows Forms 控件合并到 WPF 应用程序中，反之亦然。

现在您已经了解了 WPF 带来的好处，让我们看看可以使用此 API 创建的各种类型的应用程序。其中许多功能将在后续章节中详细探讨。

## WPF 的各种风格

WPF API 可用于构建各种以 GUI 为中心的应用程序，这些应用程序主要在导航结构和部署模型上有所不同。以下各节对每个选项进行高级概述。

### 传统桌面应用程序

第一个（也是最熟悉的）选项是使用 WPF 构建在本地机器上运行的传统可执行程序集。例如，您可以使用 WPF 构建文本编辑器、绘图程序或多媒体程序，例如数字音乐播放器、照片查看器等。与任何其他桌面应用程序一样，这些`*.exe`文件可以通过传统方式（安装程序、Windows Installer 包等）或通过 ClickOnce 技术进行安装，以允许通过远程 Web 服务器分发和安装桌面应用程序。

从编程角度来说，这种类型的 WPF 应用程序将（至少）使用`Window`和`Application`类类型，以及预期的对话框、工具栏、状态栏、菜单系统和其他 UI 元素集。

当然，您可以使用 WPF 构建不支持任何花哨功能的基本业务应用程序，但 WPF 在您**确实**包含这些功能时才真正大放异彩。考虑图 26-1，它显示了一个用于在医疗环境中查看患者记录的 WPF 示例桌面应用程序。

![9781484213339_Fig26-01.jpg](img/image01874.jpeg)

图 26-1. 此 WPF 桌面应用程序使用了多个 WPF API

遗憾的是，印刷页面并未显示此程序的全部功能集。例如，如果您看到此应用程序正在运行，您会注意到主窗口的右上方正在显示患者窦性心律的实时图表。如果您单击右下角的“患者详细信息”按钮，会发生多个动画，将 UI 翻转、旋转和转换为图 26-2 所示的外观和感觉。

![9781484213339_Fig26-02.jpg](img/image01875.jpeg)

图 26-2. 在 WPF 下，变换和动画非常简单

没有 WPF 您能构建相同的应用程序吗？当然可以。但是，代码量以及代码的复杂性会高得多。

![Image](img/image01664.jpeg) **注意** 此示例应用程序以及许多其他应用程序可以从官方 WPF 网站`http://windowsclient.net`下载（包含源代码）。在这里，您将找到大量 WPF（和 Windows Forms）白皮书、示例项目、技术演练和论坛。不幸的是，在撰写本文时，只有极少数 .NET 4.6 示例。好消息是 XAML 团队致力于将示例更新到 .NET 4.6。

### 基于导航的 WPF 应用程序

WPF 应用程序可以选择使用基于导航的结构，这使得传统的桌面应用程序具有 Web 浏览器应用程序的基本行为。使用此模型，您可以构建一个桌面`*.exe`，它提供前进和后退按钮，允许最终用户在各种称为*页面*的 UI 显示之间来回移动。

这种类型的应用程序维护每个页面的列表，并提供必要的框架结构来在它们之间导航、跨页面传递数据（类似于基于 Web 的应用程序变量）以及维护历史记录列表。以一个具体示例来说，考虑 Windows 资源管理器（参见图 26-3），它使用了此类功能。请注意窗口左上角的导航按钮。

![9781484213339_Fig26-03.jpg](img/image01876.jpeg)

图 26-3. 基于导航的桌面程序

尽管 WPF 桌面应用程序可以采用类似 Web 的导航结构，但请理解这只是一个 UI 设计问题。应用程序本身仍然只是在桌面机器上运行的本地可执行文件，除了可以选择采用略微相似的外观和感觉之外，它与 Web 应用程序几乎没有关系。从编程角度来说，这种类型的 WPF 应用程序是使用诸如`Application`、`Page`、`NavigationWindow`和`Frame`等类构建的。

### XBAP 应用程序

WPF 还允许您构建可以托管在 Web 浏览器*内*的应用程序。这种风格的 WPF 应用程序称为 XAML *浏览器应用程序*，或 XBAP。在此模型下，最终用户导航到给定的 URL，此时 XBAP（本质上是一组`Page`对象的集合）会被透明地下载并安装到本地机器。然而，与可执行应用程序的传统 ClickOnce 安装不同，XBAP 程序直接托管在浏览器中，并采用浏览器固有的导航系统。图 26-4 展示了一个正在运行的 XBAP 程序（具体来说，是 ExpenseIt WPF 示例程序，可在`http://windowsclient.net`找到）。

![9781484213339_Fig26-04.jpg](img/image01877.jpeg)



图 26-4. XBAP 程序被下载到本地计算机，并在 Web 浏览器中托管运行

XBAP 的一个优点是，它允许你创建比使用 HTML 和 JavaScript 构建的典型网页更具表现力的复杂 UI（不过，HTML 5 确实改善了现状）。XBAP 的 `Page` 对象可以使用与桌面 WPF 应用程序相同的 WPF 服务，包括动画、2D 和 3D 图形、主题等等。实际上，Web 浏览器只是 WPF `Page` 对象的容器，而*不是*在显示 ASP.NET 网页。

然而，由于这些 `Page` 对象部署在远程 Web 服务器上，因此 XBAP 可以轻松地进行版本控制和更新，而无需将可执行文件重新部署到用户的桌面。就像传统的 Web 程序一样，你只需更新 Web 服务器上的 `Page` 对象，用户在访问 URL 时就会获得“最新最好的”版本。

这种 WPF 风格的一个缺点是，XBAP 必须托管在 Microsoft Internet Explorer 或 Firefox 浏览器中。请注意，新的 Windows 10 浏览器 Microsoft Edge 不支持 XBAP；你必须在 Windows 10 上使用 Internet Explorer。如果你在公司内部网中部署 XBAP，浏览器兼容性应该不是问题，因为系统管理员可以强制规定用户机器上应安装哪种浏览器。但是，如果你希望外部世界使用你的 XBAP，则无法确保每个最终用户都使用 Internet Explorer/Firefox，因此一些外部用户可能无法查看你的 WPF XBAP。

另一个需要注意的问题是，查看 XBAP 的机器必须本地安装有 .NET 框架，因为 `Page` 对象将使用与机器上本地运行的应用程序相同的 .NET 程序集。基于这一点，XBAP 仅限于 Windows 操作系统，因此无法在运行 Mac OS X 或 Linux 的系统上查看。

![Image](img/image01664.jpeg) **注意** 虽然你仍然可以在 Visual Studio 2015 中创建 XBAP 项目，但它们很大程度上已被基于 HTML5/JavaScript 的应用程序（如 ASP.NET MVC）所取代。

## WPF/Silverlight 的关系

WPF 和 XAML 也为名为 *Silverlight* 的跨平台、跨浏览器、基于 WPF 的技术提供了基础。从高层次来看，你可以将 Silverlight 视为 Adobe Flash 的竞争对手，其优势在于使用 C# 和 XAML，而不是一套新的工具和语言。Silverlight 是 WPF 功能的一个子集，用于为更大的基于 HTML 的网页构建高度交互的插件。然而，实际上，Silverlight 是 .NET 平台的一个完全独立的发行版，它附带了一个“迷你”CLR 和“迷你”版本的 .NET 基类库。

与 XBAP 不同，用户的机器不需要完整安装 .NET Framework。只要目标机器安装了 Silverlight 运行时，浏览器就会加载 Silverlight 运行时并自动显示 Silverlight 应用程序。最棒的是，Silverlight 插件不限于 Windows 操作系统。微软还为 Mac OS X 创建了 Silverlight 运行时。

使用 Silverlight，你能够构建功能极其丰富（且交互性强）的 Web 应用程序。例如，与 WPF 一样，Silverlight 拥有基于矢量的图形系统、动画支持和多媒体支持。此外，你还可以在应用程序中整合 .NET 基类库的一个子集。这个子集包括 LINQ API、泛型集合、对 WCF 的支持，以及 `mscorlib.dll` 的一个相当大的子集（文件 I/O、XML 操作等）。

![Image](img/image01664.jpeg) **注意** 微软正在逐步放弃将 Silverlight 作为开发平台。虽然你仍然可以在 Visual Studio 2015 中创建 Silverlight 项目，但 Silverlight 曾经填补的需求很大程度上已被基于 HTML5/JavaScript 的应用程序所取代。微软承诺在 Silverlight 正式生命周期结束后再提供 10 年的支持，这给了你大约另外 8 年（取决于你阅读本书的时间）的积极支持期。

## 探究 WPF 程序集

无论你想构建哪种类型的 WPF 应用程序，WPF 归根结底不过是一组打包在 .NET 程序集中的类型。表 26-3 描述了用于构建 WPF 应用程序的关键程序集，在创建新项目时必须引用这些程序集。正如你所期望的，Visual Studio WPF 项目会自动引用这些必需的程序集。

表 26-3. 核心 WPF 程序集

| 程序集 | 作用说明 |
| --- | --- |
| `PresentationCore.dll` | 该程序集定义了构成 WPF GUI 层基础的众多命名空间。例如，该程序集包含对 WPF Ink API（用于针对 Pocket PC 和 Tablet PC 的手写笔输入进行编程）、动画基元和众多图形渲染类型的支持。 |
| `PresentationFramework.dll` | 该程序集包含大部分 WPF 控件、`Application` 和 `Window` 类、对交互式 2D 图形的支持以及数据绑定中使用的众多类型。 |
| `System.Xaml.dll` | 该程序集提供的命名空间允许你在运行时针对 XAML 文档进行编程。总的来说，这个库只有在你要编写 WPF 支持工具或需要在运行时对 XAML 进行绝对控制时才有用。 |
| `WindowsBase.dll` | 该程序集定义了构成 WPF API 基础结构的类型，包括代表 WPF 线程类型、安全类型、各种类型转换器的类型，以及对*依赖属性*和*路由事件*（在第 27 章中描述）的支持。 |

这四个程序集共同定义了许多新的命名空间以及数百个新的 .NET 类、接口、结构、枚举和委托。虽然你应该查阅 .NET Framework 4.6 SDK 文档以获取完整详细信息，但表 26-4 描述了一些（当然不是全部）重要命名空间的作用。

表 26-4. 核心 WPF 命名空间



| 命名空间 | 作用说明 |
| --- | --- |
| `System.Windows` | 这是 WPF 的根命名空间。在此处，你将找到任何 WPF 桌面项目所需的核心类（例如 `Application` 和 `Window`）。 |
| `System.Windows.Controls` | 包含所有常见的 WPF 控件，包括用于构建菜单系统、工具提示和多种布局管理器的类型。 |
| `System.Windows.Data` | 包含用于处理 WPF 数据绑定引擎的类型，以及对数据绑定模板的支持。 |
| `System.Windows.Documents` | 包含用于处理文档 API 的类型，该 API 允许你通过 XML 纸张规范 (XPS) 协议将 PDF 风格的功能集成到 WPF 应用程序中。 |
| `System.Windows.Ink` | 提供对墨迹 API 的支持，该 API 允许你捕获来自触控笔或鼠标的输入、响应输入手势等。对于平板电脑编程非常有用；不过，任何 WPF 应用程序都可以使用此 API。 |
| `System.Windows.Markup` | 此命名空间定义了许多类型，允许以编程方式解析和处理 XAML 标记（及其等效的二进制格式 BAML）。 |
| `System.Windows.Media` | 这是多个以媒体为中心的命名空间的根命名空间。在这些命名空间中，你将找到用于处理动画、3D 渲染、文本渲染和其他多媒体基元的类型。 |
| `System.Windows.Navigation` | 此命名空间提供了用于处理 XAML 浏览器应用程序 (XBAP) 以及需要导航页面模型的标准桌面应用程序所采用的导航逻辑的类型。 |
| `System.Windows.Shapes` | 定义了允许你渲染能够自动响应鼠标输入的交互式 2D 图形的类。 |

要开始你的 WPF 编程模型之旅，你将研究 `System.Windows` 命名空间中两个在任何传统桌面开发工作中都很常见的成员：`Application` 和 `Window`。

![图片](img/image01664.jpeg) **注意** 如果你曾使用 Windows Forms API 创建过桌面 UI，请注意 `System.Windows.Forms.*` 和 `System.Drawing.*` 程序集与 WPF 无关。这些库代表原始的 .NET GUI 工具包，即 Windows Forms/GDI+。

## Application 类的作用

`System.Windows.Application` 类表示正在运行的 WPF 应用程序的全局实例。该类提供了一个 `Run()` 方法（用于启动应用程序）、一系列你可以处理以与应用程序生命周期交互的事件（例如 `Startup` 和 `Exit`），以及一些特定于 XAML 浏览器应用程序的事件（例如用户浏览页面时触发的事件）。表 26-5 详细介绍了其中一些关键属性。

表 26-5. Application 类型的关键属性

| 属性 | 作用说明 |
| --- | --- |
| `Current` | 此静态属性允许你从代码中的任何位置访问正在运行的 `Application` 对象。当窗口或对话框需要访问创建它的 `Application` 对象时（通常是为了访问应用程序范围的变量和功能），这会非常有用。 |
| `MainWindow` | 此属性允许你以编程方式获取或设置应用程序的主窗口。 |
| `Properties` | 此属性允许你建立和获取可在 WPF 应用程序的所有方面（窗口、对话框等）访问的数据。 |
| `StartupUri` | 此属性获取或设置一个 URI，该 URI 指定应用程序启动时要自动打开的窗口或页面。 |
| `Windows` | 此属性返回一个 `WindowCollection` 类型，该类型提供对从创建 `Application` 对象的线程创建的每个窗口的访问。当你想要遍历应用程序的每个打开的窗口并更改其状态（例如最小化所有窗口）时，这会非常有用。 |

### 构造 Application 类

任何 WPF 应用程序都需要定义一个继承自 `Application` 的类。在此类中，你将定义程序的入口点（`Main()` 方法），该方法创建此子类的实例，并通常处理 `Startup` 和 `Exit` 事件。稍后你将构建一个完整的示例项目，但这里有一个快速示例：

```
// 为此 WPF 程序定义全局应用程序对象。
class MyApp : Application
{
  [STAThread]
  static void Main(string[] args)
  {
    // 创建应用程序对象。
    MyApp app = new MyApp();

    // 注册 Startup/Exit 事件。
    app.Startup += (s, e) => { /* 启动应用程序 */ };
    app.Exit += (s, e) => { /* 退出应用程序 */ };
  }
}
```

在 `Startup` 处理程序中，你通常会处理任何传入的命令行参数并启动程序的主窗口。正如你所料，`Exit` 处理程序是你编写程序所需的任何关闭逻辑的地方（例如，保存用户首选项、写入 Windows 注册表）。

### 枚举 Windows 集合

`Application` 公开的另一个有趣的属性是 `Windows`，它提供对表示当前 WPF 应用程序加载到内存中的每个窗口的集合的访问。回想一下，当你创建新的 `Window` 对象时，它们会自动添加到 `Application.Windows` 集合中。以下是一个示例方法，它将最小化应用程序的每个窗口（可能是响应最终用户触发的给定键盘手势或菜单选项）：

```
static void MinimizeAllWindows()
{
  foreach (Window wnd in Application.Current.Windows)
  {
    wnd.WindowState = WindowState.Minimized;
  }
}
```

你将在接下来的示例中构建一个完整的 `Application` 派生类型。在此之前，让我们先了解一下 `Window` 类型的核心功能，并在此过程中了解一些重要的 WPF 基类。

## Window 类的作用

`System.Windows.Window` 类（位于 `PresentationFramework.dll` 程序集中）表示由 `Application` 派生类拥有的单个窗口，包括主窗口显示的任何对话框。毫不奇怪，`Window` 有一系列父类，每个父类都带来了更多的功能。请考虑图 26-5，它显示了通过 Visual Studio 对象浏览器看到的 `System.Windows.Window` 的继承链（和实现的接口）。

![9781484213339_Fig26-05.jpg](img/image01878.jpeg)

图 26-5. Window 类的层次结构

随着你逐步学习本章及后续章节，你将逐渐理解这些基类提供的许多功能。不过，为了吊起你的胃口，以下各节将介绍每个基类提供的功能分解（有关完整详细信息，请查阅 .NET Framework 4.6 SDK 文档）。

### System.Windows.Controls.ContentControl 的作用

`Window` 的直接父类是 `ContentControl`，它很可能是所有 WPF 类中最吸引人的一个。这个基类为派生类型提供了托管单个*内容*的能力，简单来说，内容指的是通过 `Content` 属性放置在控件表面区域内部的视觉数据。WPF 内容模型使得自定义内容控件的基本外观和感觉变得非常简单。

例如，当你想到一个典型的“按钮”控件时，你往往会认为其内容是一个简单的字符串文字（确定、取消、中止等）。如果你使用 XAML 来描述 WPF 控件，并且要分配给 `Content` 属性的值可以捕获为简单字符串，你可以在元素的开始定义中设置 `Content` 属性，如下所示（此时不必担心确切的标记）：

```
<!-- 在开始元素中设置 Content 值 -->
<Button Height="80" Width="100" Content="确定"/>
```



![Image](img/image01664.jpeg) **注意** `Content` 属性也可以在 C# 代码中设置，这允许你在运行时更改控件内部的内容。

然而，内容几乎可以是任何东西。例如，假设你想要一个“按钮”，其内容比简单的字符串更有趣，比如一个自定义图形和一段文字说明。在 Windows Forms 等其他 UI 框架中，你需要构建一个自定义控件，这可能需要相当多的代码和一个全新的类来维护。使用 WPF 内容模型，则无需如此。

当你想要将 `Content` 属性赋值为一个无法用简单字符数组表示的值时，你不能在控件的开始定义中使用属性来赋值。相反，你必须在元素的作用域内*隐式地*定义内容数据。例如，下面的 `<Button>` 包含一个 `<StackPanel>` 作为其内容，而该 `<StackPanel>` 本身又包含一些独特的数据（确切地说是 `<Ellipse>` 和 `<Label>`）：

```
<!-- 使用复杂数据隐式设置 Content 属性 -->
<Button Height="80" Width="100">
  <StackPanel>
    <Ellipse Fill="Red" Width="25" Height="25"/>
    <Label Content ="OK!"/>
  </StackPanel>
</Button>
```

你也可以利用 XAML 的*属性元素语法*来设置复杂内容。考虑以下功能等效的 `<Button>` 定义，它使用属性元素语法显式设置了 `Content` 属性（同样，你将在本章后面找到更多关于 XAML 的信息，所以现在不必纠结于细节）：

```
<!-- 使用属性元素语法设置 Content 属性 -->
<Button Height="80" Width="100">
  <Button.Content>
    <StackPanel>
      <Ellipse Fill="Red" Width="25" Height="25"/>
      <Label Content ="OK!"/>
    </StackPanel>
  </Button.Content>
</Button>
```

请注意，并非每个 WPF 元素都派生自 `ContentControl`，因此并非所有控件都支持这种独特的内容模型（不过大多数控件都支持）。同样，一些 WPF 控件对你刚刚了解的基本内容模型进行了一些改进。第 27 章 将更详细地探讨 WPF 内容的作用。

## System.Windows.Controls.Control 的作用

与 `ContentControl` 不同，所有 WPF 控件都共享 `Control` 基类作为公共父类。这个基类提供了许多核心成员，用于实现基本的 UI 功能。例如，`Control` 定义了用于建立控件大小、不透明度、Tab 键顺序逻辑、显示光标、背景颜色等的属性。此外，这个父类还提供了对*模板服务*的支持。如第 29 章所述，WPF 控件可以使用模板和样式完全改变其呈现外观的方式。表 26-6 按相关功能分组，记录了 `Control` 类型的一些关键成员。

表 26-6. Control 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `Background`, `Foreground`, `BorderBrush`, `BorderThickness`, `Padding`, `HorizontalContentAlignment`, `VerticalContentAlignment` | 这些属性允许你设置有关控件如何呈现和定位的基本设置。 |
| `FontFamily`, `FontSize`, `FontStretch`, `FontWeight` | 这些属性控制各种与字体相关的设置。 |
| `IsTabStop`, `TabIndex` | 这些属性用于在窗口上的控件之间建立 Tab 键顺序。 |
| `MouseDoubleClick`, `PreviewMouseDoubleClick` | 这些事件处理双击控件的行为。 |
| `Template` | 此属性允许你获取和设置控件的模板，该模板可用于更改控件的呈现输出。 |

## System.Windows.FrameworkElement 的作用

这个基类提供了许多在 WPF 框架中使用的成员，例如对情节提要（用于动画）的支持、对数据绑定的支持，以及命名成员（通过 `Name` 属性）、获取派生类型定义的任何资源以及建立派生类型的整体尺寸的能力。表 26-7 突出了要点。

表 26-7. FrameworkElement 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `ActualHeight`, `ActualWidth`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `Height`, `Width` | 这些属性控制派生类型的大小。 |
| `ContextMenu` | 获取或设置与派生类型关联的弹出菜单。 |
| `Cursor` | 获取或设置与派生类型关联的鼠标光标。 |
| `HorizontalAlignment`, `VerticalAlignment` | 获取或设置类型在容器（如面板或列表框）中的定位方式。 |
| `Name` | 允许你为类型分配名称，以便在代码文件中访问其功能。 |
| `Resources` | 提供对类型定义的任何资源的访问（有关 WPF 资源系统的介绍，请参见第 29 章）。 |
| `ToolTip` | 获取或设置与派生类型关联的工具提示。 |

## System.Windows.UIElement 的作用

在 `Window` 的继承链中的所有类型中，`UIElement` 基类提供的功能最多。`UIElement` 的关键任务是为派生类型提供大量事件，以允许派生类型接收焦点并处理输入请求。例如，此类提供了许多事件来处理拖放操作、鼠标移动、键盘输入和手写笔输入（适用于 Pocket PC 和 Tablet PC）。

第 27 章 将深入探讨 WPF 事件模型；然而，许多核心事件看起来会非常熟悉（`MouseMove`、`KeyUp`、`MouseDown`、`MouseEnter`、`MouseLeave` 等）。除了定义数十个事件之外，这个父类还提供了许多属性来处理控件焦点、启用状态、可见性和命中测试逻辑，如表 26-8 所示。

表 26-8. UIElement 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `Focusable`, `IsFocused` | 这些属性允许你在给定的派生类型上设置焦点。 |
| `IsEnabled` | 此属性允许你控制给定的派生类型是启用还是禁用。 |
| `IsMouseDirectlyOver`, `IsMouseOver` | 这些属性提供了一种执行命中测试逻辑的简单方法。 |
| `IsVisible`, `Visibility` | 这些属性允许你处理派生类型的可见性设置。 |
| `RenderTransform` | 此属性允许你建立一个将用于呈现派生类型的变换。 |

## System.Windows.Media.Visual 的作用

`Visual` 类类型在 WPF 中提供核心呈现支持，包括图形数据的命中测试、坐标变换和边界框计算。实际上，`Visual` 类与底层 DirectX 子系统交互以在屏幕上实际绘制数据。正如你将在第 28 章 中研究的那样，WPF 提供了三种可能的方式来呈现图形数据，每种方式在功能和性能方面都不同。使用 `Visual` 类型（及其子类型，如 `DrawingVisual`）提供了呈现图形数据的最轻量级方式，但它也需要最多的人工代码来处理所有必需的服务。同样，更多细节将在第 28 章 中介绍。

## System.Windows.DependencyObject 的作用



WPF 支持一种特定风格的 .NET 属性，称为*依赖属性*。简单来说，这种属性风格提供了额外的代码，使属性能够响应多种 WPF 技术，例如样式、数据绑定、动画等。为了使类型支持这种新的属性方案，它需要派生自`DependencyObject`基类。虽然依赖属性是 WPF 开发的一个关键方面，但很多时候它们的细节对开发者是隐藏的。第 27 章将进一步深入探讨依赖属性的细节。

### `System.Windows.Threading.DispatcherObject` 的作用

`Window`类型的最后一个基类（除了`System.Object`，我认为在本书的这个阶段无需进一步解释）是`DispatcherObject`。该类型提供了一个感兴趣的属性`Dispatcher`，它返回关联的`System.Windows.Threading.Dispatcher`对象。`Dispatcher`类是 WPF 应用程序事件队列的入口点，并提供了处理并发和线程的基本构造。

### 不使用 XAML 构建 WPF 应用程序

鉴于`Window`类型的父类提供的所有功能，可以通过直接创建`Window`对象或使用此类作为强类型子类的父类来在应用程序中表示一个窗口。让我们在以下代码示例中探讨这两种方法。尽管大多数 WPF 应用程序会使用 XAML，但这样做在技术上并非强制。任何可以在 XAML 中表达的内容都可以在代码中表达，并且（在大多数情况下）反之亦然。如果你愿意，完全可以使用底层对象模型和过程化 C# 代码构建一个完整的 WPF 项目。

为了说明这一点，让我们创建一个最小但完整的应用程序，*不*使用 XAML，直接使用`Application`和`Window`类。首先，创建一个名为`WpfAppAllCode`的新控制台应用程序（别担心；本章后面你将使用 Visual Studio WPF 项目模板）。进入项目属性，将输出类型更改为 Windows 应用程序（这将阻止控制台窗口弹出）。接下来，访问“项目”->“添加引用”对话框，并添加对`WindowsBase.dll`、`PresentationCore.dll`、`System.Xaml.dll`和`PresentationFramework.dll`的引用。

现在，用以下代码更新你的初始 C# 文件，该代码创建了一个功能适中的窗口（这里，我只展示了*必须*导入才能编译代码的命名空间；请随意保留任何自动包含的`using`语句）：

```
// A simple WPF application, written without XAML.
using System;
using System.Windows;
using System.Windows.Controls;

namespace WpfAppAllCode
{
  // In this first example, you are defining a single class type to
  // represent the application itself and the main window.
  class Program : Application
    {
    [STAThread]
    static void Main(string[] args)
    {
      // Handle the Startup and Exit events, and then run the application.
      Program app = new Program();
      app.Startup += AppStartUp;
      app.Exit += AppExit;
      app.Run(); // Fires the Startup event.
    }

static void AppExit(object sender, ExitEventArgs e)
    {
      MessageBox.Show("App has exited");
    }

static void AppStartUp(object sender, StartupEventArgs e)
    {
      // Create a Window object and set some basic properties.
      Window mainWindow = new Window();
      mainWindow.Title = "My First WPF App!";
      mainWindow.Height = 200;
      mainWindow.Width = 300;
      mainWindow.WindowStartupLocation = WindowStartupLocation.CenterScreen;
      mainWindow.Show();
    }
  }
}
```

![Image](img/image01664.jpeg) **注意** WPF 应用程序的`Main()`方法必须使用`[STAThread]`属性进行标记，这确保了应用程序使用的任何旧版 COM 对象都是线程安全的。如果你不这样注释`Main()`，将会遇到运行时异常。

请注意，`Program`类扩展了`System.Windows.Application`类。在`Main()`方法中，你创建了应用程序对象的一个实例，并使用方法组转换语法处理了`Startup`和`Exit`事件。回顾第 10 章，这种简写符号消除了手动指定特定事件使用的底层委托的需要。当然，如果你愿意，也可以直接按名称指定底层委托。

在以下修改后的`Main()`方法中，请注意`Startup`事件与`StartupEventHandler`委托协同工作，该委托只能指向将`Object`作为第一个参数、`StartupEventArgs`作为第二个参数的方法。另一方面，`Exit`事件与`ExitEventHandler`委托协同工作，该委托要求指向的方法将`ExitEventArgs`类型作为第二个参数。

```
[STAThread]
static void Main(string[] args)
{
  // This time, specify the underlying delegates.
  Program app = new Program();
  app.Startup += new StartupEventHandler(AppStartUp);
  app.Exit += new ExitEventHandler(AppExit);
  app.Run(); // Fires the Startup event.
}
```

无论如何，`AppStartUp()`方法已被配置为创建一个`Window`对象，设置一些非常基本的属性设置，并调用`Show()`以无模式方式在屏幕上显示窗口（`ShowDialog()`方法可用于启动模态对话框）。`AppExit()`方法简单地使用 WPF `MessageBox`类在应用程序终止时显示一条诊断消息。

编译并运行项目后，你将看到一个非常简单的、可以最小化、最大化和关闭的主窗口。为了增加一些趣味，你需要添加一些用户界面元素。然而，在此之前，你应该重构代码库，以创建一个强类型且封装良好的、派生自`Window`的类。

### 创建强类型窗口

目前，派生自`Application`的类在应用程序启动时直接创建`Window`类型的实例。理想情况下，你应该创建一个派生自`Window`的类，以封装其外观和功能。向你的项目添加另一个名为`MainWindow`的类，并添加以下类定义（确保导入`System.Windows`命名空间）：

```
class MainWindow : Window
{
  public MainWindow(string windowTitle, int height, int width)
  {
    this.Title = windowTitle;
    this.WindowStartupLocation = WindowStartupLocation.CenterScreen;
    this.Height = height;
    this.Width = width;
  }
}
```

你现在可以更新`Startup`事件处理程序，直接创建`MainWindow`的实例，如下所示：

```
static void AppStartUp(object sender, StartupEventArgs e)
{
  // Create a MainWindow object.
  var main = new MainWindow("My better WPF App!", 200, 300);
  main.Show();
}
```

重新编译并执行程序后，输出是相同的。显而易见的好处是，你现在有了一个强类型的类来表示主窗口，可以在此基础上进行构建。

![Image](img/image01664.jpeg) **注意** 当你创建一个`Window`（或派生自`Window`的）对象时，它将自动被添加到`Application`类的窗口集合中（通过`Window`类本身中的一些构造函数逻辑）。你可以使用`Application.Windows`属性来遍历当前内存中的`Window`对象列表。

### 创建简单的用户界面

在 C# 代码中向`Window`添加 UI 元素（例如`Button`）将涉及以下基本步骤：

1.  定义一个成员变量来表示该控件。
2.  在`Window`构造时配置控件的外观。
3.  将控件赋值给继承的`Content`属性，或者作为参数传递给继承的`AddChild()`方法。



回忆一下，WPF 控件内容模型要求`Content`属性必须设置为单个元素。当然，一个只包含单个 UI 控件的`Window`几乎毫无用处。因此，在绝大多数情况下，赋给`Content`属性的“单个内容”实际上是一个布局管理器，例如`DockPanel`、`Grid`、`Canvas`或`StackPanel`。在布局管理器内部，你可以放置任意组合的内部控件，包括其他嵌套的布局管理器。（更多关于 WPF 开发的这方面内容，请参阅第 27 章。）

现在，你将向`Window`派生类中添加一个`Button`控件。当你点击该按钮时，将关闭当前窗口，由于内存中没有其他窗口，这将间接终止应用程序。请思考以下对`MainWindow`类的更新（确保已导入`System.Windows.Controls`以访问`Button`类）：

```
class MainWindow : Window
{
  // Our UI element.
  private Button btnExitApp = new Button();

public MainWindow(string windowTitle, int height, int width)
  {
    // Configure button and set the child control.
    btnExitApp.Click += new RoutedEventHandler(btnExitApp_Clicked);
    btnExitApp.Content = "Exit Application";
    btnExitApp.Height = 25;
    btnExitApp.Width = 100;

// Set the content of this window to a single button.
    this.Content = btnExitApp;

// Configure the window.
    this.Title = windowTitle;
    this.WindowStartupLocation = WindowStartupLocation.CenterScreen;
    this.Height = height;
    this.Width = width;
    this.Show();
  }

private void btnExitApp_Clicked(object sender, RoutedEventArgs e)
  {
    // Close the window.
    this.Close();
  }
}
```

请注意，WPF `Button`的`Click`事件与一个名为`RoutedEventHandler`的委托协同工作，这引出了一个问题：什么是路由事件？你将在下一章中详细研究 WPF 事件模型；目前，只需理解`RoutedEventHandler`委托的目标必须提供`object`作为第一个参数，`RoutedEventArgs`作为第二个参数。

无论如何，重新编译并运行此应用程序后，你将看到如图 26-6 所示的自定义窗口。请注意，你的按钮会自动放置在窗口客户区的正中央；当内容未放置在 WPF 面板类型中时，这是默认行为。

![9781484213339_Fig26-06.jpg](img/image01879.jpeg)

图 26-6. 完全用 C# 代码编写的简单 WPF 应用程序

## 与应用程序级数据交互

回想一下，`Application`类定义了一个名为`Properties`的属性，它允许你通过类型索引器定义一组名称/值对。由于此索引器被定义为操作`System.Object`类型，因此你可以在该集合中存储任何类型的项（包括自定义类），并在以后使用友好的名称进行检索。使用这种方法，可以轻松地在 WPF 应用程序的所有窗口之间共享数据。

为了说明这一点，你将更新当前的`Startup`事件处理程序，以检查传入的命令行参数中是否包含名为`/GODMODE`的值（这是许多 PC 视频游戏中常见的作弊码）。如果找到此标记，你将在同名的属性集合中建立一个设置为`true`的`bool`值（否则，将该值设置为`false`）。

听起来很简单，但如何将传入的命令行参数（通常从`Main()`方法获取）传递给你的`Startup`事件处理程序呢？一种方法是调用静态的`Environment.GetCommandLineArgs()`方法。然而，这些相同的参数会自动添加到传入的`StartupEventArgs`参数中，并可以通过`Args`属性访问。话虽如此，以下是对当前代码库的第一次更新：

```
private static void AppStartUp(object sender, StartupEventArgs e)
{
  // Check the incoming command-line arguments and see if they
  // specified a flag for /GODMODE.
  Application.Current.Properties["GodMode"] = false;
  foreach(string arg in e.Args)
  {
    if (arg.ToLower() == "/godmode")
    {
      Application.Current.Properties["GodMode"] = true;
      break;
    }
  }
  // Create a MainWindow object.
  MainWindow wnd = new MainWindow("My better WPF App!", 200, 300);
}
```

应用程序范围内的数据可以从 WPF 应用程序中的任何位置访问。你只需要获取全局应用程序对象的访问点（通过`Application.Current`）并检查该集合。例如，你可以像这样更新`Button`的`Click`事件处理程序：

```
private void btnExitApp_Clicked(object sender, RoutedEventArgs e)
{
  // Did user enable /godmode?
  if((bool)Application.Current.Properties["GodMode"])
    {
      MessageBox.Show("Cheater!");
    }
  this.Close();
}
```

这样，如果最终用户通过以下方式启动你的程序：

```
WpfAppAllCode.exe /godmode
```

他或她将在终止应用程序时看到显示的可耻消息框。

![Image](img/image01664.jpeg) **注意** 回想一下，你可以在 Visual Studio 中提供命令行参数。只需在解决方案资源管理器中双击“属性”图标，在生成的编辑器中单击“调试”选项卡，然后在“命令行参数”编辑器中输入`/godmode`。

## 处理窗口对象的关闭

最终用户可以使用多种内置的系统级技术（例如，单击窗口框架上的“X”关闭按钮）或通过响应某些用户交互元素（例如，文件 ![image](img/image01665.jpeg) 退出）间接调用`Close()`方法来关闭窗口。无论哪种情况，WPF 都提供了两个事件，你可以拦截它们以确定用户是否*真正*准备好关闭窗口并将其从内存中移除。第一个触发的事件是`Closing`，它与`CancelEventHandler`委托协同工作。

此委托期望目标方法将`System.ComponentModel.CancelEventArgs`作为第二个参数。`CancelEventArgs`提供了`Cancel`属性，当设置为`true`时，将阻止窗口实际关闭（当你询问用户是否真的想关闭窗口，或者他是否想先保存工作时，这很方便）。

如果用户确实希望关闭窗口，可以将`CancelEventArgs.Cancel`设置为`false`（这是默认设置）。这将导致`Closed`事件触发（该事件与`System.EventHandler`委托协同工作），使其成为窗口即将永久关闭的时刻。

通过向当前构造函数添加以下代码语句来更新`MainWindow`类以处理这两个事件，如下所示：

```
public MainWindow(string windowTitle, int height, int width)
{
...
  this.Closing += MainWindow_Closing;
  this.Closed += MainWindow_Closed;
}
```

现在，像这样实现相应的事件处理程序：

```
private void MainWindow_Closing(object sender,
  System.ComponentModel.CancelEventArgs e)
{
  // See if the user really wants to shut down this window.
  string msg = "Do you want to close without saving?";
  MessageBoxResult result = MessageBox.Show(msg,
    "My App", MessageBoxButton.YesNo, MessageBoxImage.Warning);

if (result == MessageBoxResult.No)
  {
    // If user doesn't want to close, cancel closure.
    e.Cancel = true;
  }
}

private void MainWindow_Closed(object sender, EventArgs e)
{
  MessageBox.Show("See ya!");
}
```

现在，运行你的程序并尝试关闭窗口，可以通过单击窗口右上角的“X”图标或单击按钮控件。你应该会看到如图 26-7 所示的确认对话框。

![9781484213339_Fig26-07.jpg](img/image01880.jpeg)

图 26-7. 捕获窗口的关闭事件



如果你点击`Yes`按钮，应用程序将终止；然而，点击`No`按钮则会保持窗口在内存中。

## 拦截鼠标事件

WPF API 提供了许多可捕获的事件，以便与鼠标进行交互。具体来说，`UIElement`基类定义了许多以鼠标为中心的事件，例如`MouseMove`、`MouseUp`、`MouseDown`、`MouseEnter`、`MouseLeave`等。

例如，考虑处理`MouseMove`事件。此事件与`System.Windows.Input.MouseEventHandler`委托配合使用，该委托要求其目标将`System.Windows.Input.MouseEventArgs`类型作为第二个参数。通过`MouseEventArgs`，你可以提取鼠标的 (x, y) 位置和其他相关细节。请参考以下部分定义：

```
public class MouseEventArgs : InputEventArgs
{
...
  public Point GetPosition(IInputElement relativeTo);
  public MouseButtonState LeftButton { get; }
  public MouseButtonState MiddleButton { get; }
  public MouseDevice MouseDevice { get; }
  public MouseButtonState RightButton { get; }
  public StylusDevice StylusDevice { get; }
  public MouseButtonState XButton1 { get; }
  public MouseButtonState XButton2 { get; }
}
```

![Image](img/image01664.jpeg) **注意** `XButton1`和`XButton2`属性允许你与“扩展鼠标按钮”（例如某些鼠标控件上的“下一页”和“上一页”按钮）进行交互。这些按钮通常用于与浏览器的历史记录列表交互，以在已访问页面之间导航。

`GetPosition()`方法允许你获取相对于窗口上某个 UI 元素的 (x, y) 值。如果你希望捕获相对于活动窗口的位置，只需传入`this`。在`MainWindow`类的构造函数中处理`MouseMove`事件，如下所示：

```
public MainWindow(string windowTitle, int height, int width)
{
...
  this.MouseMove += MainWindow_MouseMove;
}
```

以下是`MouseMove`的事件处理程序，它将在窗口标题区域显示鼠标的位置（注意，你通过`ToString()`将返回的`Point`类型转换为文本值）：

```
private void MainWindow_MouseMove(object sender,
  System.Windows.Input.MouseEventArgs e)
{
  // 将窗口标题设置为鼠标当前的 (x,y) 位置。
  this.Title = e.GetPosition(this).ToString();
}
```

## 拦截键盘事件

处理焦点窗口的键盘输入也非常直接。`UIElement`定义了许多你可以捕获的事件，以拦截活动元素上的键盘按键（例如`KeyUp`、`KeyDown`）。`KeyUp`和`KeyDown`事件都与`System.Windows.Input.KeyEventHandler`委托配合使用，该委托要求目标的第二个事件处理程序类型为`KeyEventArgs`，它定义了几个相关的公共属性，如下所示：

```
public class KeyEventArgs : KeyboardEventArgs
{
...
  public bool IsDown { get; }
  public bool IsRepeat { get; }
  public bool IsToggled { get; }
  public bool IsUp { get; }
  public Key Key { get; }
  public KeyStates KeyStates { get; }
  public Key SystemKey { get; }
}
```

为了说明在`MainWindow`的构造函数中处理`KeyDown`事件（就像你对之前的事件所做的那样），请实现以下事件处理程序，该处理程序将按钮的内容更改为当前按下的键：

```
private void MainWindow_KeyDown(object sender, System.Windows.Input.KeyEventArgs e)
{
  // 在按钮上显示按键信息。
  btnExitApp.Content = e.Key.ToString();
}
```

图 26-8 展示了你的第一个 WPF 程序的最终成果。

![9781484213339_Fig26-08.jpg](img/image01881.jpeg)

图 26-8. 你的第一个 WPF 程序，100% 不含 XAML

在本章的这个阶段，WPF 可能看起来不过是另一个 GUI 框架，它（或多或少）提供了与 Windows Forms、MFC 或 VB6 相同的服务。如果事实确实如此，你可能会质疑是否需要另一个 UI 工具包。要真正了解 WPF 的独特之处，需要理解基于 XML 的语法——XAML。

![Image](img/image01664.jpeg) **源代码** `WpfAppAllCode`项目包含在第 26 章子目录中。

## 仅使用 XAML 构建 WPF 应用程序

一个典型的 WPF 应用程序*不会*像你在第一个示例中那样完全由代码组成。相反，你的 C# 代码文件将与相关的 XAML 源文件配对，它们共同代表给定的`Window`或`Application`，以及你尚未检查的其他类类型，例如`UserControl`和`Page`。

这种方法被称为构建 WPF 应用程序的*代码文件方法*，你将在本书剩余部分的 WPF 内容中广泛使用此技术。然而，在此之前，下一个示例将说明如何仅使用 XAML 文件来构建 WPF 应用程序。虽然不推荐这种 100% XAML 的方法，但它将帮助你清楚地理解标记块如何转换为相应的 C# 代码库，并最终转换为 .NET 程序集。

![Image](img/image01664.jpeg) **注意** 下一个示例将使用许多你尚未正式学习的 XAML 技术，因此如果遇到一些不熟悉的语法，不必担心。你可能只想将解决方案文件加载到文本编辑器中并跟着操作；但是，不要使用 Visual Studio 来这样做！Visual Studio 会自动更改内容，并干扰本节的目标。你将有*充足*的时间使用 VS2015 创建 WPF 应用程序。只是现在还不是时候。

通常，XAML 文件将包含描述窗口外观和感觉的标记，而相关的 C# 代码文件则包含实现逻辑。例如，`Window`的 XAML 文件可能描述整体布局系统、该布局系统中的控件，并指定各种事件处理程序的名称。相关的 C# 文件将包含这些事件处理程序的实现逻辑以及应用程序所需的任何自定义代码。

XAML 是一种基于 XML 的语法，它允许你通过标记定义 .NET 对象树的状态（以及在某种程度上，功能）。虽然 XAML 在使用 WPF 构建 UI 时经常使用，但实际上它可以用于描述任何*非抽象* .NET 类型的树（包括你在自定义 .NET 程序集中定义的自定义类型），前提是每个类型都支持默认构造函数。正如你将看到的，`*.xaml`文件中的标记将被转换为一个完整的对象模型。

由于 XAML 是一种基于 XML 的语法，我们获得了 XML 提供的所有优点（和缺点）。从好的方面来看，XAML 文件非常具有自描述性（任何 XML 文档都应如此）。总的来说，XAML 文件中的每个元素都代表给定 .NET 命名空间中的类型名称（例如`Button`、`Window`或`Application`）。开始元素范围内的属性映射到指定类型的属性（`Height`、`Width`等）和事件（`Startup`、`Click`等）。

鉴于 XAML 只是一种定义对象状态的声明性方式，因此可以通过标记或过程代码来定义 WPF 控件。例如，这个 XAML

```
<!-- 在 XAML 中定义一个 WPF 按钮 -->
<Button Name = "btnClickMe" Height = "40" Width = "100" Content = "点击我" />
```

可以用程序方式表示为

```
// 在 C# 代码中定义相同的 WPF 按钮。
Button btnClickMe = new Button();
btnClickMe.Height = 40;
btnClickMe.Width = 100;
btnClickMe.Content = "点击我";
```



# XAML 的缺点与基础

## XAML 的缺点

从缺点来看，XAML 可能显得冗长，并且（像任何 XML 文档一样）区分大小写。因此，复杂的 XAML 定义可能会导致大量的标记。大多数开发者不需要手动编写其 WPF 应用程序的完整 XAML 描述。相反，这部分工作（幸运地）将交由开发工具（如 Visual Studio、Microsoft Expression Blend 或任何数量的第三方产品）来完成。工具生成基本标记后，如有必要，你可以手动进入并微调 XAML 定义。

## 在 XAML 中定义 Window 对象

虽然工具可以为你生成大量 XAML，但理解 XAML 语法的基础知识以及这些标记最终如何转换为有效的 .NET 程序集仍然很重要。为了演示 XAML 的实际应用，在下一个示例中，你将仅使用一对`*.xaml`文件来构建一个 WPF 应用程序。

第一个`Window`派生类（`MainWindow`）在 C# 中被定义为一个扩展了`System.Windows.Window`基类的类类型。该类包含一个单一的`Button`对象，该对象在被点击时会调用一个已注册的事件处理程序。使用 XAML 语法定义相同的`Window`类型可以按如下方式实现。首先，使用一个简单的文本编辑器（如记事本）创建一个名为`MainWindow.xaml`的新文件，并确保将其保存在`C:`驱动器上一个易于访问的子目录中，因为你将在命令行中处理此文件。现在，添加以下 XAML：

```
<!-- Here is your Window definition -->
<Window x:Class="WpfAppAllXaml.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  Title="A Window built using 100% XAML"
  Height="200" Width="300"
  WindowStartupLocation ="CenterScreen">
  <Windows.Content>
    <!-- This window has a single button as content -->
    <Button x:Name="btnExitApp" Width="133" Height="24"
          Content = "Close Window" Click ="btnExitApp_Clicked"/>
  </Window.Content>

<!-- The implementation of your button’s Click event handler! -->
<x:Code>
  <![CDATA[
    private void btnExitApp_Clicked(object sender, RoutedEventArgs e)
    {
      this.Close();
    }
  ]]>
 </x:Code>
</Window>
```

首先，请注意根元素`<Window>`使用了`Class`属性，该属性用于指定处理此 XAML 文件时将生成的 C# 类的名称。还要注意，`Class`属性以`x:`标签前缀作为前缀。如果你查看开头的`<Window>`元素，你会看到这个 XML 标签前缀被赋值为字符串"`http://schemas.microsoft.com/winfx/2006/xaml`"，以构建一个 XML 命名空间声明。你将在本章稍后理解这些 XML 命名空间定义的细节，但现在只需知道，任何时候你想引用由"`http://schemas.microsoft.com/winfx/2006/xaml`" XAML 命名空间定义的项，都必须加上`x:`前缀。

在`<Window>`开始标签的范围内，你为`Title`、`Height`、`Width`和`WindowStartupLocation`属性指定了值，这些属性直接映射到`PresentationFramework.dll`程序集中`System.Windows.Window`类支持的相同名称的属性。

接下来，请注意在窗口定义的范围内，你编写了标记来描述一个`Button`对象的外观和感觉，该对象将用于隐式设置窗口的`Content`属性。除了设置变量名（使用`x:Name` XAML 标记）及其整体尺寸外，你还通过为`Click`事件发生时委托的方法赋值，处理了`Button`类型的`Click`事件。

此 XAML 文件的最后一个方面是`<x:Code>`元素，它允许你直接在`*.xaml`文件中编写事件处理程序以及该类的其他方法。作为一种安全措施，代码本身被包裹在`CDATA`范围内，以防止 XML 解析器尝试直接解释数据（尽管对于当前示例，这并不是严格必需的）。

需要指出的是，不推荐在`<Code>`元素内编写功能代码。尽管这种“单文件方法”将所有操作集中在一个位置，但内联代码并未在 UI 标记和编程逻辑之间提供清晰的关注点分离。在大多数 WPF 应用程序中，实现代码将位于相关的 C# 文件中（你最终会这样做）。

## 在 XAML 中定义 Application 对象

请记住，XAML 可用于在标记中定义任何支持默认构造函数的非抽象 .NET 类。鉴于此，你当然也可以在标记中定义你的应用程序对象。考虑新文件`MyApp.xaml`中的以下内容：

```
<!-- The Main() method seems to be missing!
     However, the StartupUri attribute is the
     functional equivalent -->
<Application x:Class="WpfAppAllXaml.MyApp"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  StartupUri="MainWindow.xaml">
</Application>
```

在这里，你可能会同意，`Application`派生的 C# 类类型与其 XAML 描述之间的映射并不像`MainWindow`的 XAML 定义那样清晰。具体来说，似乎没有任何`Main()`方法的踪迹。鉴于任何 .NET 可执行文件都必须有一个程序入口点，你正确地假设它是在编译时生成的，部分基于`StartupUri`属性。分配给`StartupUri`的值表示应用程序启动时要加载哪个 XAML 资源。在此示例中，你将`StartupUri`属性设置为定义初始`Window`对象的 XAML 资源的名称，即`MainWindow.xaml`。

尽管`Main()`方法是在编译时自动创建的，但你仍然可以使用`<x:Code>`元素来捕获其他 C# 代码块。例如，如果你想在程序关闭时显示一条消息，你可以处理`Exit`事件并像这样实现它（请注意，开头的`<Application>`元素现在设置了`Exit`属性以捕获`Application`类的`Exit`事件）：

```
<Application x:Class="WpfAppAllXaml.MyApp"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  StartupUri="MainWindow.xaml" Exit ="AppExit">
  <x:Code>
    <![CDATA[
    private void AppExit(object sender, ExitEventArgs e)
    {
      MessageBox.Show("App has exited");
    }
  ]]>
 </x:Code>
</Application>
```

## 使用 msbuild.exe 处理 XAML 文件

此时，你已准备好将你的标记转换为有效的 .NET 程序集。但是，你不能直接使用 C# 编译器来做到这一点。到目前为止，C# 编译器并不原生理解 XAML 标记。然而，`msbuild.exe`命令行实用程序确实理解如何将 XAML 转换为 C# 代码，并在被告知正确的`*.targets`文件时即时编译此代码。

`Msbuild.exe`是一个工具，它将根据基于 XML 的构建脚本中包含的指令来编译 .NET 代码。事实证明，这些构建脚本文件包含与 Visual Studio 生成的`*.csproj`文件中完全相同的数据。因此，可以在命令行中使用`msbuild.exe`或使用 Visual Studio 本身来编译 .NET 程序。

![Image](img/image01664.jpeg) **注意** 对`msbuild.exe`实用程序的全面考察超出了本章的范围。如果你想了解更多信息，请在 .NET Framework 4.6 SDK 文档中搜索“MSBuild”主题。



以下是一个非常简单的构建脚本 `WpfAppAllXaml.csproj`，它仅包含足够的信息来告知 `msbuild.exe` 如何将你的 XAML 文件转换为相关的 C# 代码库：

```
<Project DefaultTargets="Build"
  xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <RootNamespace>WpfAppAllXaml</RootNamespace>
    <AssemblyName>WpfAppAllXaml</AssemblyName>
    <OutputType>winexe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="System" />
    <Reference Include="System.XAML" />
    <Reference Include="WindowsBase" />
    <Reference Include="PresentationCore" />
    <Reference Include="PresentationFramework" />
  </ItemGroup>
  <ItemGroup>
    <ApplicationDefinition Include="MyApp.xaml" />
    <Page Include="MainWindow.xaml" />
  </ItemGroup>
  <Import Project="$(MSBuildBinPath)\Microsoft.CSharp.targets" />
</Project>
```

![Image](img/image01664.jpeg) **注意** 此 `*.csproj` 文件无法直接加载到 Visual Studio 中，因为它仅包含在命令行构建应用程序所需的最少指令。

`<PropertyGroup>` 元素用于指定构建的一些基本方面，例如根命名空间、生成的程序集名称以及输出类型（相当于 `csc.exe` 的 `/target:winexe` 选项）。

第一个 `<ItemGroup>` 指定了当前构建要引用的外部程序集集合，正如你所见，这些正是本章前面介绍的核心 WPF 程序集。

第二个 `<ItemGroup>` 则有趣得多。请注意，`<ApplicationDefinition>` 元素的 `Include` 属性被赋值为定义应用程序对象的 `*.xaml` 文件。`<Page>` 的 `Include` 属性可用于列出所有剩余的 `*.xaml` 文件，这些文件定义了由应用程序对象处理的窗口（以及页面，页面通常在构建 XAML 浏览器应用程序时使用）。

然而，这个构建脚本的魔力在于最后的 `<Import>` 元素。在这里，你引用了 `Microsoft.CSharp.Targets`，其中包含与 C# 编译器本身交互的数据。

无论如何，此时你可以使用开发者命令提示符，通过 `msbuild.exe` 处理你的 XAML 数据。为此，请切换到包含 `MainWindow.xaml`、`MyApp.xaml` 和 `WpfAppAllXaml.csproj` 文件的目录，然后输入以下命令：

```
msbuild WpfAppAllXaml.csproj
```

构建过程完成后，你会发现工作目录中现在包含 `\bin` 和 `\obj` 子目录（就像 Visual Studio 项目一样）。如果你打开 `\bin\Debug` 文件夹，会找到一个名为 `WpfAppAllXaml.exe` 的新 .NET 程序集。如果你用 `ildasm.exe` 打开这个程序集，可以看到你的 XAML 已被转换为一个有效的可执行应用程序（参见图 26-9）。

![9781484213339_Fig26-09.jpg](img/image01882.jpeg)

图 26-9. 将 XAML 转换为 .NET 可执行文件？有趣……

如果你通过双击可执行文件来运行程序，你会看到主窗口在屏幕上启动。

## 将标记转换为 .NET 程序集

要准确理解你的标记是如何被转换为 .NET 程序集的，你需要更深入地研究 `msbuild.exe` 过程，并检查许多编译器生成的文件，包括一个在编译时嵌入到程序集中的特定二进制资源。首要任务是了解你的 `*.xaml` 文件是如何被转换为相应的 C# 代码库的。

### 将窗口 XAML 标记映射到 C# 代码

msbuild 脚本中指定的 `*.targets` 文件包含大量指令，用于将 XAML 元素转换为 C# 代码。当 `msbuild.exe` 处理你的 `*.csproj` 文件时，它生成了两个形式为 `*.g.cs` 的文件（其中 `g` 表示自动*生成*），这些文件被保存到 `\obj\Debug` 目录中。根据你的 `*.xaml` 文件名，相关的 C# 文件是 `MainWindow.g.cs` 和 `MyApp.g.cs`。

如果你用文本编辑器打开 `MainWindow.g.cs` 文件，你会发现一个名为 `MainWindow` 的类，它继承自 `Window` 基类。这个类的名称直接来源于 `<Window>` 开始标签中的 `x:Class` 属性。该类还包含一个类型为 `System.Windows.Controls.Button` 的成员变量，名为 `btnExitApp`。在这种情况下，控件的名称基于 `<Button>` 开始声明中的 `x:Name` 属性值。该类还包含了按钮 `Click` 事件的处理程序 `btnExitApp_Clicked()`。以下是这个编译器生成的 `MainWindow.g.cs` 文件的部分列表：

```
public partial class MainWindow :
  System.Windows.Window, System.Windows.Markup.IComponentConnector
{
  internal System.Windows.Controls.Button btnExitApp;

private void btnExitApp_Clicked(object sender, RoutedEventArgs e)
  {
    this.Close();
  }
...
}
```

这个类定义了一个类型为 `bool` 的私有成员变量（名为 `_contentLoaded`），该变量在 XAML 标记中并未直接体现。这个数据成员用于确定（并确保）窗口的内容只被赋值一次。

```
public partial class MainWindow :
  System.Windows.Window, System.Windows.Markup.IComponentConnector
{
  // 这个成员变量很快就会解释。
  private bool _contentLoaded;
...
}
```

请注意，编译器生成的类还显式实现了定义在 `System.Windows.Markup` 命名空间中的 WPF `IComponentConnector` 接口。该接口定义了一个名为 `Connect()` 的方法，该方法已被实现，用于准备标记中定义的每个控件，并按照原始 `MainWindow.xaml` 文件中的指定来搭建事件逻辑。在该方法完成之前，`_contentLoaded` 成员变量被设置为 `true`。以下是该方法的要点：

```
void System.Windows.Markup.IComponentConnector.Connect(int connectionId, object target)
{
  switch (connectionId)
  {
    case 1:
      this.btnExitApp = ((System.Windows.Controls.Button)(target));
      this.btnExitApp.Click += new
        System.Windows.RoutedEventHandler(this.btnExitApp_Clicked);
    return;
  }
  this._contentLoaded = true;
}
```

最后但同样重要的是，`MainWindow` 类还定义并实现了一个名为 `InitializeComponent()` 的方法。你可能会认为该方法包含通过设置各种属性（`Height`、`Width`、`Content` 等）来设置每个控件外观的代码。然而，事实并非如此！那么控件是如何获得正确的 UI 的呢？`InitializeComponent()` 中的逻辑解析了一个嵌入的程序集资源的位置，该资源的名称与原始 `*.xaml` 文件相同，如下所示：

```
public void InitializeComponent()
{
  if (_contentLoaded)
  {
    return;
  }
  _contentLoaded = true;
  System.Uri resourceLocater = new
    System.Uri("/WpfAppAllXaml;component/mainwindow.xaml",
                System.UriKind.Relative);
  System.Windows.Application.LoadComponent(this, resourceLocater);
}
```

此时，问题就变成了：*这个嵌入的资源到底是什么？*

### BAML 的作用

当 `msbuild.exe` 处理你的 `*.csproj` 文件时，它生成了一个扩展名为 `*.baml` 的文件。该文件的完整名称基于最初的 `MainWindow.xaml` 文件。因此，你应该会在 `\obj\Debug` 文件夹中看到一个名为 `MainWindow.baml` 的文件（参见图 26-10）。

![9781484213339_Fig26-10.jpg](img/image01883.jpeg)

图 26-10. BAML 只是 XAML 的一种紧凑的二进制版本



正如你可能从名称中猜到的那样，二进制应用程序标记语言（BAML）是原始 XAML 数据的一种紧凑的二进制表示形式。这个 `*.baml` 文件会作为资源（通过生成的 `*.g.resources` 文件）嵌入到编译后的程序集中。

这个 BAML 资源包含了建立 UI 控件外观和感觉所需的所有数据（同样，例如 `Height` 和 `Width` 属性）。

这里需要理解的关键点是，一个 WPF 应用程序在其内部包含了标记语言的二进制表示形式（即 BAML）。在运行时，这个 BAML 会从资源容器中被提取出来，用于确保所有窗口和控件都被初始化为正确的外观和感觉。

另外，请记住，这些二进制资源的名称与你编写的独立 `*.xaml` 文件的名称*完全相同*。然而，这绝不意味着你必须将松散的 `*.xaml` 文件与编译后的 WPF 程序一起分发。除非你构建的 WPF 应用程序会在运行时动态加载并解析 `*.xaml` 文件，否则你永远不需要分发原始的标记语言。

## 将应用程序 XAML 标记映射到 C# 代码

自动生成代码中需要检查的最后一部分是 `MyApp.g.cs` 文件。在这里，你会看到你的 `Application` 派生类，其中包含一个正确的 `Main()` 入口点方法。该方法的实现调用了 `Application` 派生类型上的 `InitializeComponent()`，而后者又会设置 `StartupUri` 属性，从而允许每个对象基于二进制 XAML 定义建立其正确的属性设置。

```
namespace WpfAppAllXaml
{
  public partial class MyApp : System.Windows.Application
  {
    void AppExit(object sender, ExitEventArgs e)
    {
      MessageBox.Show("App has exited");
    }
    [System.Diagnostics.DebuggerNonUserCodeAttribute()]
    public void InitializeComponent()
    {
      this.Exit += new System.Windows.ExitEventHandler(this.AppExit);
      this.StartupUri = new System.Uri("MainWindow.xaml", System.UriKind.Relative);
    }

    [System.STAThreadAttribute()]
    [System.Diagnostics.DebuggerNonUserCodeAttribute()]
    public static void Main() {
      WpfAppAllXaml.MyApp app = new WpfAppAllXaml.MyApp();
      app.InitializeComponent();
      app.Run();
    }
  }
}
```

## XAML 到程序集的处理过程总结

至此，在本章中，你仅使用两个 XAML 文件和一个相关的构建脚本就创建了一个完整的 WPF 程序。正如你所见，`msbuild.exe` 利用 `*.targets` 文件中定义的辅助设置来处理 XAML 文件（并生成 `*.baml`）以完成构建过程。图 26-11 展示了 `*.xaml` 文件在编译时处理的整体概览。

![9781484213339_Fig26-11.jpg](img/image01884.jpeg)

图 26-11. XAML 到程序集的编译时处理过程

希望你现在对如何使用 XAML 数据构建 .NET 应用程序有了更好的理解。至此，你已经准备好学习 XAML 本身的语法和语义了。

![Image](img/image01664.jpeg) **源代码**  `WpfAppAllXaml` 项目可以在 `第 26 章` 子目录中找到。

## 理解 WPF XAML 的语法

生产级的 WPF 应用程序通常会使用专用工具来生成必要的 XAML。尽管这些工具非常有用，但了解 XAML 标记的整体结构仍然是一个非常好的主意。为了帮助你学习，请允许我介绍一个非常流行（且免费）的工具，它可以让你轻松地试验 XAML。

### 介绍 Kaxaml

当你初次学习 XAML 语法时，使用一个名为 *Kaxaml* 的免费工具会非常有帮助。你可以从以下网站获取这个流行的 XAML 编辑器/解析器：

```
http://www.kaxaml.com
```

Kaxaml 很有用，因为它完全不涉及 C# 源代码、事件处理程序或实现逻辑。与使用完整的 Visual Studio WPF 项目模板相比，这是一种更直接的方式来测试 XAML 片段。此外，Kaxaml 还包含许多集成工具，例如颜色选择器、XAML 片段管理器，甚至还有一个“XAML 清理器”选项，可以根据你的设置格式化 XAML。当你首次打开 Kaxaml 时，你会看到一个 `<Page>` 控件的简单标记，如下所示：

```
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <Grid>

</Grid>
</Page>
```

与 `Window` 类似，`Page` 包含各种布局管理器和控件。然而，与 `Window` 不同的是，`Page` 对象不能作为独立实体运行。相反，它们必须放置在合适的宿主中，例如 `NavigationWindow`、`Frame` 或 Web 浏览器（在这种情况下，你就创建了一个 XBAP！）。好消息是，你可以在 `<Page>` 或 `<Window>` 作用域内输入相同的标记。

![Image](img/image01664.jpeg) **注意**  如果你将 Kaxaml 标记窗口中的 `<Page>` 和 `</Page>` 元素更改为 `<Window>` 和 `</Window>`，则可以按 F5 键在屏幕上加载一个新窗口。

作为初步测试，将以下标记输入到工具底部的 XAML 窗格中：

```
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <Grid>
    <!-- 一个带有自定义内容的按钮 -->
    <Button Height="100" Width="100">
      <Ellipse Fill="Green" Height="50" Width="50"/>
    </Button>
  </Grid>
</Page>
```

你现在应该会在 Kaxaml 编辑器的上部看到你的页面渲染效果（参见图 26-12）。

![9781484213339_Fig26-12.jpg](img/image01885.jpeg)

图 26-12. Kaxaml 是一个非常有用的（且免费的）工具，用于学习 XAML 语法

在使用 Kaxaml 时，请记住，此工具不允许你编写任何需要代码编译的标记（但是，允许使用 `x:Name`）。这包括定义 `x:Class` 属性（用于指定代码文件）、在标记中输入事件处理程序名称，或使用任何也需要代码编译的 XAML 关键字（例如 `FieldModifier` 或 `ClassModifier`）。任何此类尝试都会导致标记错误。

### XAML XML 命名空间和 XAML “关键字”

WPF XAML 文档的根元素（例如 `<Window>`、`<Page>`、`<UserControl>` 或 `<Application>` 定义）几乎总是会引用以下两个预定义的 XML 命名空间：

```
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <Grid>

</Grid>
</Page>
```

第一个 XML 命名空间 `http://schemas.microsoft.com/winfx/2006/xaml/presentation` 将大量 WPF .NET 命名空间映射到当前的 `*.xaml` 文件中使用（`System.Windows`、`System.Windows.Controls`、`System.Windows.Data`、`System.Windows.Ink`、`System.Windows.Media`、`System.Windows.Navigation` 等）。

这种一对多的映射实际上是使用程序集级别的 `[XmlnsDefinition]` 属性硬编码在 WPF 程序集（`WindowsBase.dll`、`PresentationCore.dll` 和 `PresentationFramework.dll`）中的。例如，如果你打开 Visual Studio 对象浏览器并选择 `PresentationCore.dll` 程序集，你会看到类似下面的列表，它本质上导入了 `System.Windows`：

```
[assembly: XmlnsDefinition("http://schemas.microsoft.com/winfx/2006/xaml/presentation",
                           "System.Windows")]
```

第二个 XML 命名空间 `http://schemas.microsoft.com/winfx/2006/xaml` 用于包含 XAML 特定的“关键字”（由于缺乏更好的术语），以及包含 `System.Windows.Markup` 命名空间，如下所示：


```xml
[assembly: XmlnsDefinition("http://schemas.microsoft.com/winfx/2006/xaml",
                           "System.Windows.Markup")]
```

任何格式良好的 XML 文档（请记住，XAML 是一种基于 XML 的语法）都有一条规则：根元素的开始标签会指定一个 XML 命名空间作为*主命名空间*，该命名空间通常包含最常用的项。如果根元素需要包含额外的辅助命名空间（如此处所示），则必须使用唯一的标签前缀来定义它们（以解决任何可能的名称冲突）。按照惯例，前缀通常为 `x`；但也可以是您需要的任何唯一标记，例如 `XamlSpecificStuff`。

```xml
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:XamlSpecificStuff="http://schemas.microsoft.com/winfx/2006/xaml">
  <Grid>
    <!-- 一个带有自定义内容的按钮 -->
    <Button XamlSpecificStuff:Name="button1" Height="100" Width="100">
      <Ellipse Fill="Green" Height="50" Width="50"/>
    </Button>
  </Grid>
</Page>
```

定义冗长的 XML 命名空间前缀的明显缺点是，每次 XAML 文件需要引用此 XAML 核心命名空间中定义的某个项时，您都必须输入 `XamlSpecificStuff`。鉴于 `XamlSpecificStuff` 需要多次额外的按键输入，还是坚持使用 `x` 吧。

无论如何，除了 `x:Name`、`x:Class` 和 `x:Code` 关键字之外，`http://schemas.microsoft.com/winfx/2006/xaml` XML 命名空间还提供了对其他 XAML 关键字的访问，其中最常用的关键字如表 26-9 所示。

表 26-9. XAML 关键字

| XAML 关键字 | 含义 |
| --- | --- |
| `x:Array` | 在 XAML 中表示 .NET 数组类型。 |
| `x:ClassModifier` | 允许您定义由 `Class` 关键字表示的 C# 类的可见性（`internal` 或 `public`）。 |
| `x:FieldModifier` | 允许您为根元素的任何命名子元素（例如，`<Window>` 元素内的 `<Button>`）定义类型成员的可见性（`internal`、`public`、`private` 或 `protected`）。*命名元素*使用 `Name` XAML 关键字定义。 |
| `x:Key` | 允许您为将要放入字典元素的 XAML 项建立键值。 |
| `x:Name` | 允许您指定给定 XAML 元素生成的 C# 名称。 |
| `x:Null` | 表示 `null` 引用。 |
| `x:Static` | 允许您引用类型的静态成员。 |
| `x:Type` | 相当于 C# `typeof` 运算符的 XAML 版本（它将根据提供的名称生成一个 `System.Type`）。 |
| `x:TypeArguments` | 允许您将一个元素建立为具有特定类型参数的泛型类型（例如，`List<int>` 与 `List<bool>`）。 |

除了这两个必要的 XML 命名空间声明之外，有时还需要在 XAML 文档的开始元素中定义额外的标签前缀。当您需要在 XAML 中描述外部程序集中定义的 .NET 类时，通常需要这样做。

例如，假设您构建了几个自定义 WPF 控件，并将它们打包到一个名为 `MyControls.dll` 的库中。现在，如果您想创建一个使用这些控件的新 `Window`，您可以使用 `clr-namespace` 和 `assembly` 标记建立一个映射到您的库的自定义 XML 命名空间。以下是一些示例标记，它创建了一个名为 `myCtrls` 的标签前缀，可用于访问您库中的控件：

```xml
<Window x:Class="WpfApplication1.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:myCtrls="clr-namespace:MyControls;assembly=MyControls"
  Title="MainWindow" Height="350" Width="525">
  <Grid>
    <myCtrls:MyCustomControl />
  </Grid>
</Window>
```

`clr-namespace` 标记被赋值为程序集中 .NET 命名空间的名称，而 `assembly` 标记被设置为外部 `*.dll` 程序集的友好名称。您可以将此语法用于任何希望在标记中操作的外部 .NET 库。虽然目前还没有必要这样做，但后续章节将要求您定义自定义 XML 命名空间声明，以在标记中描述类型。

![Image](img/image01664.jpeg) **注意** 如果您需要在标记中定义一个属于当前程序集但位于不同 .NET 命名空间中的类，您的 `xmlns` 标签前缀的定义可以省略 `assembly=` 属性，如下所示：

```xml
 xmlns:myCtrls="clr-namespace:SomeNamespaceInMyApp"
```

## 控制类和成员变量的可见性

在接下来的章节中，您将看到许多这些关键字在需要时发挥作用；然而，通过一个简单的示例，考虑以下 XAML `<Window>` 定义，它使用了 `ClassModifier` 和 `FieldModifier` 关键字，以及 `x:Name` 和 `x:Class`（请记住，`kaxaml.exe` 不允许您使用任何涉及代码编译的 XAML 关键字，例如 `x:Code`、`x:FieldModifier` 或 `x:ClassModifier`）：

```xml
<!-- 此类现在将在 *.g.cs 文件中被声明为 internal -->
<Window x:Class="MyWPFApp.MainWindow" x:ClassModifier ="internal"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

<!-- 此按钮在 *.g.cs 文件中将是 public 的 -->
  <Button x:Name ="myButton" x:FieldModifier ="public" Content = "OK"/>
</Window>
```

默认情况下，所有 C#/XAML 类型定义都是 `public` 的，而成员默认为 `internal`。但是，根据您的 XAML 定义，生成的自动文件包含一个内部类类型，其中包含一个公共的 `Button` 变量。

```csharp
internal partial class MainWindow : System.Windows.Window,
  System.Windows.Markup.IComponentConnector
{
  public System.Windows.Controls.Button myButton;
...
}
```

## XAML 元素、XAML 属性和类型转换器

在您建立了根元素和任何必需的 XML 命名空间之后，下一步是使用一个*子元素*填充根元素。在真实的 WPF 应用程序中，子元素将是一个布局管理器（例如 `Grid` 或 `StackPanel`），它依次包含描述用户界面的任意数量的其他 UI 元素。下一章将详细讨论这些布局管理器，所以现在只需假设您的 `<Window>` 类型将包含一个单独的 `Button` 元素。

正如您在本章中已经看到的，XAML *元素*映射到给定 .NET 命名空间中的类或结构类型，而开始元素标签中的*属性*则映射到该类型的属性或事件。为了说明这一点，请在 Kaxaml 中输入以下 `<Button>` 定义：

```xml
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <Grid>
    <!-- 配置 Button 的外观 -->
    <Button Height="50" Width="100" Content="OK!"
            FontSize="20" Background="Green" Foreground="Yellow"/>
  </Grid>
</Page>
```

请注意，分配给每个属性的值都被捕获为简单的文本值。这看起来可能是一种完全的数据类型不匹配，因为如果您用 C# 代码创建这个 `Button`，您*不会*将字符串对象分配给这些属性，而是会使用特定的数据类型。例如，以下是用代码编写的同一个按钮：

```csharp
public void MakeAButton()
{
  Button myBtn = new Button();
  myBtn.Height = 50;
  myBtn.Width = 100;
  myBtn.FontSize = 20;
  myBtn.Content = "OK!";
  myBtn.Background = new SolidColorBrush(Colors.Green);
  myBtn.Foreground = new SolidColorBrush(Colors.Yellow);
}
```


事实证明，WPF 自带了许多*类型转换器*类，这些类用于将简单的文本值转换为正确的底层数据类型。这个过程是透明（且自动）发生的。

虽然这很好，但很多时候你需要为 XAML 属性分配一个更复杂的值，而该值无法用简单的字符串表示。例如，假设你想构建一个自定义画刷来设置`Button`的`Background`属性。如果你在代码中构建画刷，这非常简单，如下所示：

```
public void MakeAButton()
{
...
  // A fancy brush for the background.
  LinearGradientBrush fancyBruch =
    new LinearGradientBrush(Colors.DarkGreen, Colors.LightGreen, 45);
  myBtn.Background = fancyBruch;
  myBtn.Foreground = new SolidColorBrush(Colors.Yellow);
}
```

但是，如何用字符串表示复杂的画刷呢？嗯，你做不到！幸运的是，XAML 提供了一种特殊的语法，可以在需要为复杂对象分配属性值时使用，这种语法称为**属性元素语法**。

## 理解 XAML 属性元素语法

*属性元素语法*允许你为属性分配复杂对象。以下是一个`Button`的 XAML 描述，它使用`LinearGradientBrush`来设置其`Background`属性：

```
<Button Height="50" Width="100" Content="OK!"
        FontSize="20" Foreground="Yellow">
  <Button.Background>
    <LinearGradientBrush>
      <GradientStop Color="DarkGreen" Offset="0"/>
      <GradientStop Color="LightGreen" Offset="1"/>
    </LinearGradientBrush>
  </Button.Background>
</Button>
```

请注意，在`<Button>`和`</Button>`标签的范围内，你定义了一个名为`<Button.Background>`的子范围。在此范围内，你定义了一个自定义的`<LinearGradientBrush>`。（不必担心画刷的确切代码；你将在第 28 章中了解 WPF 图形。）

一般来说，任何属性都可以使用属性元素语法来设置，该语法总是遵循以下模式：

```
<DefiningClass>
  <DefiningClass.PropertyOnDefiningClass>
    <!-- 在此处设置属性的值！ -->
  </DefiningClass.PropertyOnDefiningClass>
</DefiningClass>
```

虽然任何属性*都*可以使用此语法设置，但如果你能将值表示为简单的字符串，则可以节省打字时间。例如，以下是一种更冗长的方式来设置`Button`的`Width`属性：

```
<Button Height="50" Content="OK!"
        FontSize="20" Foreground="Yellow">
...
  <Button.Width>

</Button.Width>
</Button>
```

## 理解 XAML 附加属性

除了属性元素语法之外，XAML 还定义了一种特殊语法，用于为*附加属性*设置值。本质上，附加属性允许子元素设置实际定义在父元素中的属性的值。要遵循的通用模板如下所示：

```
<ParentElement>
  <ChildElement ParentElement.PropertyOnParent = "Value">
</ParentElement>
```

附加属性语法最常见的用途是在 WPF 布局管理器类（`Grid`、`DockPanel`等）中定位 UI 元素。下一章将详细介绍这些面板；现在，请在 Kaxaml 中输入以下内容：

```
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <Canvas Height="200" Width="200" Background="LightBlue">
    <Ellipse Canvas.Top="40" Canvas.Left="40" Height="20" Width="20" Fill="DarkBlue"/>
  </Canvas>
</Page>
```

在这里，你定义了一个包含`Ellipse`的`Canvas`布局管理器。请注意，`Ellipse`能够使用附加属性语法通知其父级（`Canvas`）将其顶部/左侧位置定位在哪里。

关于附加属性，有几点需要注意。首先也是最重要的，这不是一种可以应用于*任何*父级的*任何*属性的通用语法。例如，以下 XAML 无法无错误地解析：

```
<!-- 错误！通过附加属性在 Canvas 上设置 Background 属性？ -->
<Canvas Height="200" Width="200">
  <Ellipse Canvas.Background="LightBlue"
           Canvas.Top="40" Canvas.Left="90"
           Height="20" Width="20" Fill="DarkBlue"/>
</Canvas>
```

实际上，附加属性是 WPF 特定概念（称为*依赖属性*）的一种特殊形式。除非属性是以非常特定的方式实现的，否则你不能使用附加属性语法设置其值。你将在第 27 章中详细探讨依赖属性。

![Image](img/image01664.jpeg) **注意** Kaxaml、Visual Studio 和 Expression Blend（一个随 Visual Studio 2015 附带的免费配套工具，用于编辑基于 XAML 的应用程序）都具有 IntelliSense，它会显示给定元素可以设置的有效附加属性。

## 理解 XAML 标记扩展

如前所述，属性值通常使用简单字符串或通过属性元素语法表示。然而，还有另一种指定 XAML 属性值的方法，即使用*标记扩展*。标记扩展允许 XAML 解析器从专用的外部类获取属性的值。这可能非常有用，因为某些属性值需要执行许多代码语句才能计算出值。

标记扩展提供了一种用新功能干净地扩展 XAML 语法的方法。标记扩展在内部表示为派生自`MarkupExtension`的类。请注意，你需要构建自定义标记扩展的可能性微乎其微。然而，XAML 关键字的一个子集（例如`x:Array`、`x:Null`、`x:Static`和`x:Type`）实际上是伪装的标记扩展！

标记扩展被包裹在花括号中，如下所示：

```
<Element PropertyToSet = "{MarkUpExtension}"/>
```

要查看一些标记扩展的实际应用，请在 Kaxaml 中编写以下内容：

```
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:CorLib="clr-namespace:System;assembly=mscorlib">

<StackPanel>
    <!-- Static 标记扩展让我们能够从类的静态成员获取值 -->
    <Label Content ="{x:Static CorLib:Environment.OSVersion}"/>
    <Label Content ="{x:Static CorLib:Environment.ProcessorCount}"/>

<!-- Type 标记扩展是 C# typeof 运算符的 XAML 版本 -->
    <Label Content ="{x:Type Button}" />
    <Label Content ="{x:Type CorLib:Boolean}" />

<!-- 用字符串数组填充 ListBox！ -->
    <ListBox Width="200" Height="50">
      <ListBox.ItemsSource>
        <x:Array Type="CorLib:String">
          <CorLib:String>Sun Kil Moon</CorLib:String>
          <CorLib:String>Red House Painters</CorLib:String>
          <CorLib:String>Besnard Lakes</CorLib:String>
        </x:Array>
      </ListBox.ItemsSource>
    </ListBox>
  </StackPanel>
</Page>
```

首先，请注意`<Page>`定义有一个新的 XML 命名空间声明，它允许你访问`mscorlib.dll`的`System`命名空间。建立了这个 XML 命名空间后，你首先使用`x:Static`标记扩展，并从`System.Environment`类中获取`OSVersion`和`ProcessorCount`的值。

`x:Type`标记扩展允许你访问指定项的元数据描述。在这里，你只是分配了 WPF `Button`和`System.Boolean`类型的完全限定名称。



这个标记中最有趣的部分是 `ListBox`。在这里，你将 `ItemsSource` 属性设置为一个完全在标记中声明的字符串数组！请注意，`x:Array` 标记扩展如何允许你在其作用域内指定一组子项：

```
<x:Array Type="CorLib:String">
  <CorLib:String>Sun Kil Moon</CorLib:String>
  <CorLib:String>Red House Painters</CorLib:String>
  <CorLib:String>Besnard Lakes</CorLib:String>
</x:Array>
```

![Image](img/image01664.jpeg) **注意** 上述 XAML 示例仅用于说明标记扩展的实际应用。正如你将在第 27 章中看到的，有更简单的方法来填充 `ListBox` 控件！

图 26-13 展示了 Kaxaml 中此 `<Page>` 的标记。

![9781484213339_Fig26-13.jpg](img/image01886.jpeg)

图 26-13. 标记扩展允许你通过专用类的功能来设置值

现在你已经看到了许多示例，展示了 XAML 语法的每个核心方面。正如你可能认同的那样，XAML 非常有趣，因为它允许你以声明方式描述 .NET 对象的树形结构。虽然这在配置图形用户界面时极其有用，但请记住，XAML 可以描述*任何*程序集中的*任何*类型，只要它是一个包含默认构造函数的非抽象类型。

## 使用代码隐藏文件构建 WPF 应用程序

本章的前两个示例展示了构建 WPF 应用程序的两个极端：全部使用代码或全部使用 XAML。然而，构建任何 WPF 应用程序的推荐方式是使用*代码文件*方法。在这种模型下，项目的 XAML 文件仅包含描述类一般状态的标记，而代码文件则包含实现细节。

### 为 MainWindow 类添加代码文件

为了说明这一点，你将更新 `WpfAppAllXaml` 示例以使用代码文件。如果你在跟着操作，请复制整个文件夹并将其命名为 `WpfAppCodeFiles`。然后，在此文件夹中创建一个名为 `MainWindow.xaml.cs` 的新 C# 代码文件（按照惯例，C# 代码隐藏文件的名称采用 `*.xaml.cs` 的形式）。将以下代码添加到此新文件中：

```
// MainWindow.xaml.cs
using System;
using System.Windows;
using System.Windows.Controls;

namespace WpfAppAllXaml
{
  public partial class MainWindow : Window
  {
    public MainWindow()
    {
      // 记住！此方法定义在
      // 生成的 MainWindow.g.cs 文件中。
      InitializeComponent();
    }

    private void btnExitApp_Clicked(object sender, RoutedEventArgs e)
    {
      this.Close();
    }
  }
}
```

在这里，你定义了一个分部类来包含事件处理逻辑，该逻辑将与 `*.g.cs` 文件中相同类型的分部类定义合并。由于 `InitializeComponent()` 是在 `MainWindow.g.cs` 文件中定义的，因此窗口的构造函数会调用它来加载和处理嵌入的 BAML 资源。

`MainWindow.xaml` 文件也需要更新；这只需删除之前所有 C# 代码的痕迹即可。

```
<Window x:Class="WpfAppAllXaml.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  Title="使用代码文件构建的窗口！"
  Height="200" Width="300"
  WindowStartupLocation ="CenterScreen">

<Window.Content>
    <!-- 事件处理程序现在位于你的代码文件中 -->
    <Button x:Name="btnExitApp" Width="133" Height="24"
          Content = "关闭窗口" Click ="btnExitApp_Clicked"/>
  </Window.Content>

</Window>
```

### 为 MyApp 类添加代码文件

如果需要，你也可以为你的 `Application` 派生类型构建一个代码隐藏文件。由于大部分操作发生在 `MyApp.g.cs` 文件中，因此 `MyApp.xaml.cs` 中的代码几乎只有以下内容：

```
// MyApp.xaml.cs
using System;
using System.Windows;
using System.Windows.Controls;
namespace WpfAppAllXaml
{
  public partial class MyApp : Application
  {
    private void AppExit(object sender, ExitEventArgs e)
    {
      MessageBox.Show("应用程序已退出");
    }
  }
}
```

`MyApp.xaml` 文件现在看起来像这样：

```
<Application x:Class="WpfAppAllXaml.MyApp"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  StartupUri="MainWindow.xaml"
  Exit ="AppExit">
</Application>
```

### 使用 msbuild.exe 处理代码文件

在使用 `msbuild.exe` 重新编译文件之前，你需要更新 `*.csproj` 文件，通过 `<Compile>` 元素（此处以粗体显示）来包含编译过程中需要的新 C# 文件：

```
<Project DefaultTargets="Build" xmlns=
  "http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <RootNamespace>WpfAppAllXaml</RootNamespace>
    <AssemblyName>WpfAppAllXaml</AssemblyName>
    <OutputType>winexe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="System" />
    <Reference Include="WindowsBase" />
    <Reference Include="PresentationCore" />
    <Reference Include="PresentationFramework" />
    <Reference Include="System.Xaml" />
  </ItemGroup>
  <ItemGroup>
    <ApplicationDefinition Include="MyApp.xaml" />
    <Compile Include = "MainWindow.xaml.cs" />
    <Compile Include = "MyApp.xaml.cs" />
    <Page Include="MainWindow.xaml" />
  </ItemGroup>
  <Import Project="$(MSBuildBinPath)\Microsoft.CSharp.targets" />
</Project>
```

一旦你通过以下命令将构建脚本传递给 `msbuild.exe`：

```
msbuild WpfAppAllXaml.csproj
```

你会发现，再次得到了与 `WpfAppAllXaml` 应用程序相同的可执行程序集（记得吗？位于 `bin\Debug` 文件夹中）。然而，就开发而言，你现在已经将表示层（XAML）与编程逻辑（C#）清晰地分开了。

鉴于这是 WPF 开发的首选方法，你会很高兴地知道，使用 Visual Studio（或 Expression Blend）创建的 WPF 应用程序始终使用刚刚介绍的代码隐藏模型。

![Image](img/image01664.jpeg) **源代码** `WpfAppCodeFiles` 项目可以在第 26 章子目录中找到。

## 使用 Visual Studio 构建 WPF 应用程序

在本章中，你使用简单的文本编辑器、命令行编译器和 Kaxaml 创建了示例。这样做的原因当然是为了专注于 WPF 应用程序的核心语法，而不被图形设计器的花哨功能分散注意力。既然你已经了解了如何从头开始构建 WPF 应用程序，那么让我们来看看 Visual Studio 如何简化 WPF 程序的构建。

![Image](img/image01664.jpeg) **注意** 在这里，我将指出使用 Visual Studio 构建 WPF 应用程序的一些关键特性。后续章节将在必要时说明 IDE 的其他方面。

### WPF 项目模板

Visual Studio 的“新建项目”对话框定义了一组 WPF 项目工作区，所有这些工作区都位于 Visual C# 根节点下的 Windows 节点中。在这里，你可以选择 WPF 应用程序、WPF 用户控件库、WPF 自定义控件库和 WPF 浏览器应用程序（即 XBAP）。首先，创建一个名为 `WpfTesterApp` 的新 WPF 应用程序（参见图 26-14）。

![9781484213339_Fig26-14.jpg](img/image01887.jpeg)

图 26-14. Visual Studio 的 WPF 项目模板可以在 Windows 节点下找到



除了设置对每个 WPF 程序集（`PresentationCore.dll`、`PresentationFramework.dll`、`System.Xaml.dll`和`WindowsBase.dll`）的引用之外，你还会获得初始的`Window`和`Application`派生类，每个类都使用 XAML 和 C# 代码文件表示。请参考图 26-15，它展示了这个新 WPF 项目的解决方案资源管理器。

![9781484213339_Fig26-15.jpg](img/image01888.jpeg)

图 26-15. WPF 应用程序项目的初始文件

### 工具箱和 XAML 设计器/编辑器

Visual Studio 提供了一个工具箱（可以通过“视图”菜单打开），其中包含大量 WPF 控件（参见图 26-16）。

![9781484213339_Fig26-16.jpg](img/image01889.jpeg)

图 26-16. 工具箱包含可以放置在设计器图面上的 WPF 控件

使用标准的鼠标拖放操作，你可以将这些控件中的任何一个放置到窗口的设计器图面上，或者将控件拖放到设计器底部的 XAML 标记编辑器中。当你这样做时，初始的 XAML 会自动为你生成。使用鼠标将`Button`和`Calendar`控件拖放到设计器图面上。完成此操作后，请注意如何重新定位和调整控件大小（并务必检查根据你的编辑生成的 XAML）。

除了通过鼠标和工具箱构建 UI 之外，你还可以使用集成的 XAML 编辑器手动输入标记。如图 26-17 所示，你会获得 IntelliSense 支持，这有助于简化标记的编写。例如，尝试将`Background`属性添加到开头的`<Window>`元素中。

![9781484213339_Fig26-17.jpg](img/image01890.jpeg)

图 26-17. WPF 窗口设计器

花一些时间直接在 XAML 编辑器中添加一些属性值。请务必花时间熟悉 WPF 设计器的这一方面。

### 使用属性窗口设置属性

将一些控件放置到设计器上（或在编辑器中手动定义它们）后，你可以使用属性窗口为选定的控件设置属性值，并为选定的控件连接事件处理程序。做一个简单的测试，在设计器上选择你的`Button`控件。现在，使用属性窗口通过集成的画笔编辑器更改`Button`的`Background`颜色（参见图 26-18；在第 28 章中研究 WPF 图形时，你将了解更多关于画笔编辑器的信息）。

![Image](img/image01664.jpeg) **注意** 属性窗口顶部提供了一个搜索文本区域。输入你想要设置的属性名称，可以快速找到相关项。

![9781484213339_Fig26-18.jpg](img/image01891.jpeg)

图 26-18. 属性窗口可用于配置 WPF 控件的 UI

在完成对画笔编辑器的调整后，检查生成的标记。它可能看起来像这样：

```xml
<Button x:Name="button" Content="Button" HorizontalAlignment="Left" Margin="10,10,0,0"
      VerticalAlignment="Top" Width="75">
  <Button.Background>
    <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
      <GradientStop Color="#FF80EB4F" Offset="0"/>
      <GradientStop Color="#FFCE3058" Offset="1"/>
      <GradientStop Color="#FF8293DD" Offset="0.5"/>
    </LinearGradientBrush>
  </Button.Background>
</Button>
```

### 使用属性窗口处理事件

如果你想处理给定控件的事件，也可以使用属性窗口，但这次需要点击属性窗口右上角的“事件”按钮（寻找闪电图标）。确保在设计器上选中了按钮，并找到`Click`事件。找到后，直接双击`Click`事件条目。这将导致 Visual Studio 自动构建一个事件处理程序，其形式如下：

```
NameOfControl_NameOfEvent
```

由于你没有重命名按钮，属性窗口显示它生成了一个名为`Button_Click`的事件处理程序（参见图 26-19）。

![9781484213339_Fig26-19.jpg](img/image01892.jpeg)

图 26-19. 使用属性窗口处理事件

同时，Visual Studio 在你的窗口代码文件中生成了相应的 C# 事件处理程序。在这里，你可以添加任何需要在按钮被点击时执行的代码。作为一个快速测试，只需输入以下代码语句：

```csharp
public partial class MainWindow : Window
{
  public MainWindow()
  {
    InitializeComponent();
  }

  private void Button_Click(object sender, RoutedEventArgs e)
  {
    MessageBox.Show("You clicked the button!");
  }
}
```

### 在 XAML 编辑器中处理事件

你也可以直接在 XAML 编辑器中处理事件。举个例子，将鼠标放在`<Window>`元素内，输入`MouseMove`事件，后跟等号。完成后，你会看到 Visual Studio 会显示代码文件中任何兼容的处理程序（如果存在），以及“创建方法”选项（参见图 26-20）。

![9781484213339_Fig26-20.jpg](img/image01893.jpeg)

图 26-20. 使用 XAML 编辑器处理事件

让 IDE 创建`MouseMove`事件处理程序，输入以下代码，然后运行应用程序以查看最终结果：

```csharp
private void MainWindow_MouseMove (object sender, MouseEventArgs e)
{
  this.Title = e.GetPosition(this).ToString();
}
```

### 文档大纲窗口

当你处理任何基于 XAML 的项目（WPF、Silverlight、Windows Phone/Windows 10 Mobile 或 Windows 10 应用程序）时，你肯定会使用大量的标记来表示你的 UI。当你开始处理更复杂的 XAML 时，可视化标记以便快速选择要在 Visual Studio 设计器上编辑的项会非常有用。

目前，你的标记非常简单，因为你只在初始的`<Grid>`中定义了几个控件。尽管如此，请在 IDE 中找到“文档大纲”窗口，它默认位于 IDE 的左下角（如果找不到，只需使用“视图”->“其他窗口”菜单选项激活它）。现在，确保你的 XAML 设计器是 IDE 中的活动窗口（而不是 C# 代码文件），你会注意到文档大纲显示了嵌套的元素（参见图 26-21）。

![9781484213339_Fig26-21.jpg](img/image01894.jpeg)

图 26-21. 通过文档大纲窗口可视化你的 XAML

此工具还提供了一种在设计器上临时隐藏给定项（或一组项）以及锁定项以防止进一步编辑的方法。在下一章中，你将看到文档大纲窗口还提供了许多其他功能，例如将选定的项分组到新的布局管理器中（以及其他功能）。

### 查看自动生成的代码文件

在构建本章最后一个示例之前，找到解决方案资源管理器窗口，并点击“显示所有文件”按钮（参见图 26-22）。注意，BAML 和`*.g.cs`文件已经存在（在`obj\Debug`文件夹中）。我不建议你将自己的代码添加到这些自动生成的文件中，但本章前面的示例应该有助于阐明你的 XAML 是如何被处理的。

![9781484213339_Fig26-22.jpg](img/image01895.jpeg)



图 26-22. 使用解决方案资源管理器查看 WPF 项目的输出文件

## 使用 Visual Studio 构建自定义 XAML 编辑器

现在你已经了解了 Visual Studio 中用于设计 WPF 窗口的基本工具，本章的最后一个示例将引导你构建一个允许在运行时操作 XAML 的应用程序。关闭当前项目，创建一个名为`MyXamlPad`的新 WPF 应用程序。这个项目（完成后）的功能将类似于 Kaxaml，但不会包含那些花哨的附加功能。具体来说，该应用程序将允许你输入任何格式良好的标记，并点击按钮将 XAML 动态渲染到一个新的`Window`对象中。

### 设计窗口的图形用户界面

WPF API 支持以编程方式加载、解析和保存 XAML 描述。这在多种情况下都非常有用。例如，假设你有五个不同的 XAML 文件，它们描述了某个`Window`类型的外观。只要每个文件中每个控件（以及任何必要的事件处理程序）的名称相同，就可以动态地为窗口应用"皮肤"（可能基于传递给应用程序的启动参数）。

在运行时与 XAML 交互主要围绕`XamlReader`和`XamlWriter`类型展开，这两个类型都定义在`System.Windows.Markup`命名空间中。为了演示如何从外部的`*.xaml`文件以编程方式实例化一个`Window`对象，你将构建一个模拟 Kaxaml 基本功能的应用程序。

![图片](img/image01664.jpeg) **注意** `XamlReader`和`XamlWriter`类提供了在运行时操作 XAML 的基本功能。如果你需要完全控制 XAML 对象模型，则需要探索`System.Xaml.dll`程序集。

虽然你的应用程序肯定不如 Kaxaml 功能丰富，但它将提供输入有效 XAML 标记、查看结果以及将 XAML 保存到外部文件的能力。首先，更新`<Window>`的初始 XAML 定义，如下所示（我建议此时手动输入 XAML；但请像之前展示的那样使用 IDE 生成事件处理程序）。

![图片](img/image01664.jpeg) **注意** 下一章将深入探讨控件和面板的使用细节，所以不必为控件声明的细节而烦恼。

```
<Window x:Class="MyXamlPad.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  Title="我的自定义 XAML 编辑器"
  Height="338" Width="1041"
  Loaded="Window_Loaded" Closed="Window_Closed"
  WindowStartupLocation="CenterScreen">

<!-- 你将使用 DockPanel，而不是 Grid -->
  <DockPanel LastChildFill="True" >

<!-- 此按钮将启动一个包含已定义 XAML 的窗口 -->
    <Button DockPanel.Dock="Top" Name = "btnViewXaml" Width="100" Height="40"
            Content ="查看 XAML" Click="btnViewXaml_Click" />

<!-- 这是输入区域 -->
    <TextBox AcceptsReturn ="True" Name ="txtXamlData"
             FontSize ="14" Background="Black" Foreground="Yellow"
             BorderBrush ="Blue" VerticalScrollBarVisibility="Auto"
             AcceptsTab="True"/>
  </DockPanel>
</Window>
```

首先，注意你已经将初始的`<Grid>`替换为包含一个`Button`（名为`btnViewXaml`）和一个`TextBox`（名为`txtXamlData`）的`<DockPanel>`布局管理器，并且已经处理了`Button`类型的`Click`事件。

还要注意，在开始的`<Window>`元素中已经处理了`Window`本身的`Loaded`和`Closed`事件（再次强调，请像本章前面部分描述的那样使用 IDE 生成事件处理程序）。如果你使用设计器处理了事件，你应该在`MainWindow.xaml.cs`文件中找到以下代码：

```
public partial class MainWindow : Window
{
  public MainWindow()
  {
    InitializeComponent();
  }
```


```csharp
private void btnViewXaml_Click(object sender, RoutedEventArgs e)
{
}

private void Window_Closed(object sender, EventArgs e)
{
}

private void Window_Loaded(object sender, RoutedEventArgs e)
{
}
```

在继续之前，请确保将以下命名空间导入到你的 `MainWindow.xaml.cs` 文件中：

```csharp
using System.IO;
using System.Windows.Markup;
```

## 实现加载事件

主窗口的 `Loaded` 事件负责判断应用程序所在文件夹中是否存在名为 `YourXaml.xaml` 的文件。如果该文件存在，你将读取其中的数据并放入主窗口的 `TextBox` 中。如果不存在，你将用一段初始的默认 XAML 描述（一个空窗口）填充 `TextBox`（这段描述与初始窗口定义完全相同的标记，只是使用了 `<StackPanel>` 而非 `<Grid>`）。

![图片](img/image01664.jpeg) **注意**：由于嵌入引号所需的转义字符，构建用于表示编辑器中初始标记的字符串输入起来有些繁琐，请仔细输入。

```csharp
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // 当应用程序的主窗口加载时，
    // 将一些基本的 XAML 文本放入文本块中。
    if (File.Exists("YourXaml.xaml"))
    {
        txtXamlData.Text = File.ReadAllText("YourXaml.xaml");
    }
    else
    {
        txtXamlData.Text =
        "<Window xmlns=\"http://schemas.microsoft.com/winfx/2006/xaml/presentation\"\n"
        + "xmlns:x=\"http://schemas.microsoft.com/winfx/2006/xaml\"\n"
        + "Height =\"400\" Width =\"500\" WindowStartupLocation=\"CenterScreen\">\n"
        + "<StackPanel>\n"
        + "</StackPanel>\n"
        + "</Window>";
    }
}
```

通过这种方法，你的应用程序将能够加载之前会话中输入的 XAML，或者在必要时提供一段默认的标记块。此时，你应该能够运行程序，并在 `TextBox` 类型中看到如图 26-23 所示的显示内容。

![9781484213339_Fig26-23.jpg](img/image01896.jpeg)

图 26-23. `MyXamlPad.exe` 的首次运行

## 实现按钮的点击事件

当你点击 `Button` 时，首先会将 `TextBox` 中的当前数据保存到 `YourXaml.xaml` 文件中。此时，你将通过 `File.Open()` 读取持久化数据以获得一个 `FileStream`。这是必要的，因为 `XamlReader.Load()` 方法需要一个 `Stream` 派生类型（而非简单的 `System.String`）来表示要解析的 XAML。

在加载了你想要构建的 `<Window>` 的 XAML 描述后，基于内存中的 XAML 创建一个 `System.Windows.Window` 实例，并将该 `Window` 显示为模态对话框，如下所示：

```csharp
private void btnViewXaml_Click(object sender, RoutedEventArgs e)
{
    // 将文本块中的数据写入本地 *.xaml 文件。
    File.WriteAllText("YourXaml.xaml", txtXamlData.Text);
    // 这是将被动态 XAML 化的窗口。
    Window myWindow = null;
    // 打开本地 *.xaml 文件。
    try
    {
        using (Stream sr = File.Open("YourXaml.xaml", FileMode.Open))
        {
            // 将 XAML 连接到 Window 对象。
            myWindow = (Window)XamlReader.Load(sr);

            // 将窗口显示为对话框并清理。
            myWindow.ShowDialog();
            myWindow.Close();
            myWindow = null;
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

请注意，你将大部分逻辑包裹在 `try`/`catch` 块中。这样，如果 `YourXaml.xaml` 文件包含格式错误的标记，你可以在弹出的消息框中看到错误信息。例如，运行你的程序，故意在 `<StackPanel>` 的起始元素中多加一个字母 P 或其他拼写错误。如果你点击按钮，将会看到类似图 26-24 的错误提示。

![9781484213339_Fig26-24.jpg](img/image01897.jpeg)

图 26-24. 捕获标记错误

## 实现关闭事件

最后，`Window` 类型的 `Closed` 事件将确保 `TextBox` 中的最新数据被持久化到 `YourXaml.xaml` 文件中。

```csharp
private void Window_Closed(object sender, EventArgs e)
{
    // 将文本块中的数据写入本地 *.xaml 文件。
    File.WriteAllText("YourXaml.xaml", txtXamlData.Text);
    Application.Current.Shutdown();
}
```

## 测试你的应用程序

现在启动你的程序，并在文本区域中输入一些 XAML。请注意（与 Kaxaml 类似），此程序不允许你指定任何与代码生成相关的 XAML 属性（例如 `Class` 或任何事件处理程序）。作为第一次测试，请在 `<StackPanel>` 范围内输入以下 XAML：

```xml
<Button Height = "100" Width = "100" Content = "Click Me!">
    <Button.Background>
        <LinearGradientBrush StartPoint = "0,0" EndPoint = "1,1">
            <GradientStop Color = "Blue" Offset = "0" />
            <GradientStop Color = "Yellow" Offset = "0.25" />
            <GradientStop Color = "Green" Offset = "0.75" />
            <GradientStop Color = "Pink" Offset = "0.50" />
        </LinearGradientBrush>
    </Button.Background>
</Button>
```

当你点击按钮时，将会看到一个窗口出现，并渲染你的 XAML 定义（或者你可能会在消息框中看到解析错误——注意你的输入！）。图 26-25 显示了可能的输出结果。

![9781484213339_Fig26-25.jpg](img/image01898.jpeg)

图 26-25. `MyXamlPad.exe` 运行中

现在，在当前 `<Button>` 定义之后直接输入以下 XAML 标记：

```xml
<Label Content = "Interesting...">
    <Label.Triggers>
        <EventTrigger RoutedEvent = "Label.Loaded">
            <EventTrigger.Actions>
                <BeginStoryboard>
                    <Storyboard TargetProperty = "FontSize">
                        <DoubleAnimation From = "12" To = "100" Duration = "0:0:4"
                            RepeatBehavior = "Forever"/>
                    </Storyboard>
                </BeginStoryboard>
            </EventTrigger.Actions>
        </EventTrigger>
    </Label.Triggers>
</Label>
```

这段标记很好地展示了 XAML 的强大之处。当你测试这段标记时，你会注意到你创建了一个简单的动画序列。动画服务（以及图形渲染）将在后续章节中详细探讨；不过，你可以随意调整 XAML 并查看最终结果。

## 探索 WPF 文档

作为本章的结尾，我想指出 .NET 4.6 Framework SDK 文档中有一个专门介绍 WPF 的完整章节。当你探索这个 API 并阅读剩余的 WPF 相关章节时，如果尽早并经常查阅帮助系统，将会对你大有裨益。在这里，你将找到大量的 XAML 示例以及关于各种主题的详细教程，从 3D 图形编程到复杂的数据绑定操作。

WPF 文档位于 .NET Framework 4.6 ![image](img/image01665.jpeg) .NET Framework 开发指南 ![image](img/image01665.jpeg) 开发客户端应用程序路径下，网址为 `https://msdn.microsoft.com/en-us/library/vstudio/54xbah2z(v=vs.110)`。


# 排版后的内容

当您深入探索帮助系统的这一部分时，会遇到许多可以直接复制到剪贴板并粘贴到自定义 XAML 编辑器中的 XAML 示例。但是，在测试之前，您需要确保根元素已从`<Page>`更改为`<Window>`（如果示例使用了`<Page>`元素），因为您的应用程序未编程为显示`Page`对象，仅显示完整的`Window`对象。在进入下一章之前，请花时间深入研究您感兴趣的主题，并在自定义工具中测试更多标记。

![Image](img/image01664.jpeg)

**源代码**：`MyXamlPad`项目可以在`第 26 章`子目录中找到。

## 总结

Windows Presentation Foundation (WPF) 是自 .NET 3.0 发布以来引入的用户界面工具包。WPF 的主要目标是将多个先前不相关的桌面技术（2D 图形、3D 图形、窗口和控件开发等）集成并统一到一个统一的编程模型中。除此之外，WPF 程序通常使用可扩展应用程序标记语言 (XAML)，它允许您通过标记声明 WPF 元素的外观和感觉。

回顾一下，XAML 允许您使用声明性语法描述 .NET 对象的树。在本章对 XAML 的研究中，您接触到了几种新的语法，包括属性元素语法和附加属性，以及类型转换器和 XAML 标记扩展的作用。

虽然 XAML 是任何生产级 WPF 应用程序的关键方面，但本章的第一个示例说明了如何仅使用 C# 代码构建 WPF 程序。接下来，您发现了如何仅使用 XAML 构建 WPF 程序（不推荐这样做，但这是一个有用的学习练习！）。最后，您了解了代码隐藏文件的使用，它允许您将外观与功能分离。

本章的最后一个示例让您有机会构建一个 WPF 应用程序，该应用程序允许您使用`XamlReader`和`XamlWriter`类以编程方式与 XAML 定义进行交互。在此过程中，您参观了 Visual Studio 的核心 WPF 设计器。您将在接下来的章节中了解更多关于 WPF 设计器的信息。

## 第 27 章

![image](img/image01666.jpeg)

# 使用 WPF 控件编程

第 26 章为 WPF 编程模型奠定了基础，包括对`Window`和`Application`类、XAML 语法以及代码文件使用的介绍。第 26 章还向您介绍了使用 Visual Studio 设计器构建 WPF 应用程序的过程。在本章中，您将使用几个新的控件和布局管理器深入构建更复杂的图形用户界面，并在此过程中了解 Visual Studio 的 WPF 设计器的其他功能。

本章还将探讨一些重要的相关 WPF 控件主题，例如数据绑定编程模型和控件命令的使用。您还将学习如何使用 Ink 和 Documents API，它们分别允许您捕获触笔（或鼠标）输入以及使用 XML 纸张规范构建富文本文档。

![Image](img/image01664.jpeg)

**注意**：本书的先前版本使用了名为 Microsoft Expression Blend 的产品来促进使用 WPF API 构建 GUI。但是，最新版本的 Visual Studio 提供了足够的功能来为本书中讨论的主题构建 WPF UI。如果您想了解使用 Expression Blend 的详细信息，请查看 Andrew 的著作 *Pro Expression Blend 4*（2011 年，Apress）。

## 核心 WPF 控件概览

除非您不熟悉构建图形用户界面的概念（这没关系），否则主要 WPF 控件的一般用途应该不会引起太多问题。

无论您过去使用过哪种 GUI 工具包（例如 VB 6.0、MFC、Java AWT/Swing、Windows Forms、Mac OS X [Cocoa] 或 GTK+/GTK# 等），表 27-1 中列出的核心 WPF 控件可能看起来很熟悉。

**表 27-1**：核心 WPF 控件

| WPF 控件类别 | 示例成员 | 含义 |
| --- | --- | --- |
| 核心用户输入控件 | `Button`、`RadioButton`、`ComboBox`、`CheckBox`、`Calendar`、`DatePicker`、`Expander`、`DataGrid`、`ListBox`、`ListView`、`ToggleButton`、`TreeView`、`ContextMenu`、`ScrollBar`、`Slider`、`TabControl`、`TextBlock`、`TextBox`、`RepeatButton`、`RichTextBox`、`Label` | WPF 提供了整个控件系列，您可以使用它们来构建用户界面的核心部分。 |
| 窗口和控件装饰 | `Menu`、`ToolBar`、`StatusBar`、`ToolTip`、`ProgressBar` | 您可以使用这些 UI 元素来装饰`Window`对象的框架，包括输入设备（例如`Menu`）和用户信息元素（例如`StatusBar`和`ToolTip`）。 |
| 媒体控件 | `Image`、`MediaElement`、`SoundPlayerAction` | 这些控件提供对音频/视频播放和图像显示的支持。 |
| 布局控件 | `Border`、`Canvas`、`DockPanel`、`Grid`、`GridView`、`GridSplitter`、`GroupBox`、`Panel`、`TabControl`、`StackPanel`、`Viewbox`、`WrapPanel` | WPF 提供了许多控件，允许您为了布局管理而对其他控件进行分组和组织。 |

## WPF Ink 控件

除了表 27-1 中列出的常见 WPF 控件之外，WPF 还定义了用于处理数字 Ink API 的附加控件。WPF 开发的这一方面在 Tablet PC 开发中非常有用，因为它允许您捕获来自触笔的输入。但这并不是说标准桌面应用程序不能利用 Ink API，因为相同的控件可以使用鼠标捕获输入。

`PresentationCore.dll`中的`System.Windows.Ink`命名空间包含各种 Ink API 支持类型（例如`Stroke`和`StrokeCollection`）；然而，大多数 Ink API 控件（例如`InkCanvas`和`InkPresenter`）与常见的 WPF 控件一起打包在`PresentationFramework.dll`程序集的`System.Windows.Controls`命名空间中。您将在本章后面使用 Ink API。

## WPF 文档控件

WPF 还提供了用于高级文档处理的控件，允许您构建包含类似 Adobe PDF 功能的应用程序。使用`System.Windows.Documents`命名空间（也在`PresentationFramework.dll`程序集中）中的类型，您可以创建支持缩放、搜索、用户注释（便签）和其他富文本服务的打印就绪文档。

然而，在底层，文档控件不使用 Adobe PDF API；而是使用 XML 纸张规范 (XPS) API。对于最终用户来说，实际上看起来没有区别，因为 PDF 文档和 XPS 文档具有几乎相同的外观和感觉。事实上，您可以找到许多免费实用程序，允许您即时在两种文件格式之间进行转换。您将在即将到来的示例中使用文档控件的某些方面。

## WPF 通用对话框

WPF 还为您提供了一些通用对话框，例如`OpenFileDialog`和`SaveFileDialog`。这些对话框定义在`PresentationFramework.dll`程序集的`Microsoft.Win32`命名空间中。使用这两个对话框中的任何一个，都需要创建一个对象并调用`ShowDialog()`方法，如下所示：

```
using Microsoft.Win32;

namespace WpfControls
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void btnShowDlg_Click(object sender, RoutedEventArgs e)
        {
            // 显示一个文件保存对话框。
            SaveFileDialog saveDlg = new SaveFileDialog();
            saveDlg.
```



`ShowDialog();`  
`}`  
`}`  

正如你所期望的，这些类支持各种成员，允许你建立文件过滤器和目录路径，并访问用户选择的文件。你将在后续示例中使用这些文件对话框；你还将学习如何构建自定义对话框来收集用户输入。

## 细节尽在文档中

尽管你可能有所想法，但本章的目的*并非*逐一讲解每个 WPF 控件的每个成员。相反，你将获得对各种控件的概述，重点在于底层编程模型和大多数 WPF 控件共有的关键服务。

为了全面理解特定控件的具体功能，请务必查阅 .NET Framework 4.6 SDK 文档——特别是帮助系统中的控件库部分，你可以在 `https://msdn.microsoft.com/en-us/library/bb613551(v=vs.100).aspx` 找到它。

![Image](img/image01664.jpeg)

**注意** 在撰写本文时，WPF 文档有些欠缺，当你导航到上述链接时会发现这一点。当前文档是针对 .NET 4.5 的。好消息是，WPF 在 .NET 4.5 和 .NET 4.6 之间变化很少（主要是性能改进）。

在这里，你将找到每个控件的完整细节、各种代码示例（包括 XAML 和 C#），以及关于控件继承链、实现的接口和应用的属性的信息。请务必花时间查阅本章中介绍的控件，以获取完整细节。

## Visual Studio WPF 设计器简要回顾

这些标准 WPF 控件中的大部分都打包在 `PresentationFramework.dll` 程序集的 `System.Windows.Controls` 命名空间中。当你使用 Visual Studio 构建 WPF 应用程序时，只要 WPF 设计器作为活动窗口打开，你就会在工具箱中找到这些常见控件（参见图 27-1）。

![9781484213339_Fig27-01.jpg](img/image01899.jpeg)

图 27-1. Visual Studio 工具箱展示了许多常用的 WPF 控件

与使用 Visual Studio 创建的其他 UI 框架类似，你可以将这些控件拖放到 WPF 窗口设计器上，并使用属性窗口进行配置（你在第 26 章中已了解）。虽然 Visual Studio 会为你生成大量 XAML，但手动编辑标记也并不罕见。让我们回顾一下基础知识。

## 使用 Visual Studio 处理 WPF 控件

你可能还记得第 26 章中提到，当你将 WPF 控件放置到 Visual Studio 设计器上时，你想通过属性窗口设置 `x:Name` 属性，因为这允许你在相关的 C# 代码文件中访问该对象。你可能还记得，你可以使用属性窗口的事件选项卡为选中的控件生成事件处理程序。因此，你可以使用 Visual Studio 为一个简单的 `Button` 控件生成以下标记：

```  
<Button x:Name="btnMyButton" Content="Click Me!" Height="23" Width="140"  
        Click="btnMyButton_Click" />  
```  

在这里，你将 `Button` 的 `Content` 属性设置为一个简单的字符串，值为 `"Click Me!"`。然而，得益于 WPF 控件内容模型，你可以制作一个包含以下复杂内容的 `Button`：

```  
<Button x:Name="btnMyButton" Height="121" Width="156" Click="btnMyButton_Click">  
  <Button.Content>  
    <StackPanel Height="95" Width="128" Orientation="Vertical">  
      <Ellipse Fill="Red" Width="52" Height="45" Margin="5"/>  
      <Label Width="59" FontSize="20" Content="Click!" Height="36" />  
    </StackPanel>  
  </Button.Content>  
</Button>  
```  

你可能还记得，`ContentControl` 派生类的直接子元素就是隐含的内容；因此，在指定复杂内容时，你不需要显式定义 `<Button.Content>` 范围。你可以简单地编写如下代码：

```  
<Button x:Name="btnMyButton" Height="121" Width="156" Click="btnMyButton_Click">  
  <StackPanel Height="95" Width="128" Orientation="Vertical">  
    <Ellipse Fill="Red" Width="52" Height="45" Margin="5"/>  
    <Label Width="59" FontSize="20" Content="Click!" Height="36" />  
  </StackPanel>  
</Button>  
```  

无论哪种情况，你都将按钮的 `Content` 属性设置为一个包含相关项的 `<StackPanel>`。你也可以使用 Visual Studio 设计器编写这种复杂内容。在为内容控件定义了布局管理器之后，你可以在设计器上选择它，作为内部控件的放置目标。此时，你可以使用属性窗口编辑每个控件。如果你使用属性窗口处理 `Button` 控件的 `Click` 事件（如之前的 XAML 声明所示），IDE 将生成一个空的事件处理程序，你可以向其中添加自己的自定义代码，如下所示：

```  
private void btnMyButton_Click(object sender, RoutedEventArgs e)  
{  
  MessageBox.Show("You clicked the button!");  
}  
```  

## 使用文档大纲编辑器

你还应该知道，Visual Studio 的文档大纲窗口（你可以通过“视图”![image](img/image01665.jpeg)“其他窗口”菜单打开）在设计具有复杂内容的 WPF 控件时非常有用。请注意图 27-2 中，正在构建的 `Window` 的 XAML 逻辑树是如何显示的。如果你单击其中任何一个节点，它将在设计器中自动被选中以进行编辑。

![9781484213339_Fig27-02.jpg](img/image01900.jpeg)

图 27-2. Visual Studio 文档大纲窗口可以帮助你导航复杂内容

在当前版本的 Visual Studio 中，文档大纲编辑器还有一些你可能觉得有用的附加功能。在任何节点的右侧，你会发现一个看起来像眼球的图标。当你切换此按钮时，你可以选择在设计器上隐藏或显示某个项目，这在你想专注于编辑特定部分时非常有用（请注意，这*不会*在运行时隐藏该项目；它仅在设计图面上隐藏项目）。

紧挨着“眼球图标”的是第二个切换按钮，它允许你在设计器上“锁定”一个项目。正如你可能猜到的，当你希望确保你（或你的同事）不会意外更改某个项目的 XAML 时，这非常有用。实际上，锁定项目使其在设计时变为只读（但是，你显然可以在运行时更改对象的状态）。

## 使用面板控制内容布局

WPF 应用程序通常包含大量 UI 元素（例如，用户输入控件、图形内容、菜单系统和状态栏），这些元素需要在各个窗口中良好地组织。放置好 UI 元素后，你需要确保它们在最终用户调整窗口大小或窗口的某一部分（例如在拆分窗口的情况下）时按预期行为。为了确保你的 WPF 控件在宿主窗口中保持其位置，你可以利用许多*面板类型*（也称为*布局管理器*）。

默认情况下，使用 Visual Studio 创建的新 WPF `Window` 将使用 `<Grid>` 类型的布局管理器（稍后会详细介绍）。然而，现在，假设一个没有声明布局管理器的 `Window`，如下所示：

```  
<Window x:Class="MyWPFApp.MainWindow"  
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"  
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" ...  
  Title="Fun with Panels!"  
```



`Height="285" Width="325">  </Window>`

当你直接在窗口内声明控件而不使用面板时，该控件会位于容器的正中心。考虑以下简单的窗口声明，其中包含一个`Button`控件。无论你如何调整窗口大小，该 UI 控件始终与客户区的四边保持等距。`Button`的大小由为其分配的`Height`和`Width`属性决定。

```
<!-- 此按钮始终位于窗口中心 -->
<Window x:Class="MyWPFApp.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" ...
  Title="Fun with Panels!" Height="285" Width="325">
  <Button x:Name="btnOK" Height="100"
          Width="80" Content="OK"/>
</Window>
```

你可能还记得，如果尝试在`<Window>`范围内直接放置多个元素，将会收到标记和编译时错误。出现这些错误的原因是，窗口（或`ContentControl`的任何后代）只能将单个对象分配给其`Content`属性。因此，以下 XAML 会产生标记和编译时错误：

```
<!-- 错误！Content 属性被隐式设置了多次！ -->
<Window x:Class="MyWPFApp.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" ...
  Title="Fun with Panels!" Height="285" Width="325">
  <!-- 错误！<Window>的两个直接子元素！ -->
  <Label x:Name="lblInstructions" Width="328" Height="27"
         FontSize="15" Content="Enter Information"/>
  <Button x:Name="btnOK" Height="100" Width="80" Content="OK"/>
</Window>
```

显然，一个只能包含单个控件的窗口用途不大。当窗口需要包含多个元素时，这些元素必须被安排在任何数量的面板内。面板将包含代表窗口的所有 UI 元素，然后面板本身作为单个对象分配给`Content`属性。

`System.Windows.Controls`命名空间提供了许多面板，每个面板都控制着子元素的维护方式。你可以使用面板来建立控件在最终用户调整窗口大小时的行为方式：控件是否保持在设计时放置的确切位置，控件是否从左到右水平流动或从上到下垂直流动，等等。

你也可以在其他面板内混合使用面板控件（例如，一个包含其他项目`StackPanel`的`DockPanel`），以提供极大的灵活性和控制力。表 27-2 记录了一些常用 WPF 面板控件的作用。

表 27-2. 核心 WPF 面板控件

| 面板控件 | 作用 |
| --- | --- |
| `Canvas` | 提供经典的内容放置模式。项目在设计时放置在哪里，它们就精确地停留在哪里。 |
| `DockPanel` | 将内容锁定到面板的指定侧（`Top`、`Bottom`、`Left`或`Right`）。 |
| `Grid` | 在由表格网格维护的一系列单元格中排列内容。 |
| `StackPanel` | 以垂直或水平方式堆叠内容，具体由`Orientation`属性决定。 |
| `WrapPanel` | 从左到右定位内容，在包含框的边缘处将内容换行到下一行。后续排序从上到下或从右到左依次进行，具体取决于`Orientation`属性的值。 |

在接下来的几节中，你将通过将一些预定义的 XAML 数据复制到你之前在第 26 章创建的`MyXamlPad.exe`应用程序中（如果你愿意，也可以将这些数据加载到`kaxaml.exe`中），来学习如何使用这些常用的面板类型。

你可以在第 27 章代码下载文件夹的`PanelMarkup`子文件夹中找到所有这些松散的 XAML 文件（参见图 27-3）。

![9781484213339_Fig27-03.jpg](img/image01901.jpeg)

图 27-3. 你将把提供的 XAML 数据加载到`MyXamlPad.exe`应用程序中，以测试各种布局

## 在 Canvas 面板中定位内容

你可能会对`Canvas`面板感到最熟悉，因为它允许对 UI 内容进行绝对定位。如果最终用户将窗口调整到比`Canvas`面板维护的布局更小的区域，则内部内容将不可见，直到容器被拉伸到等于或大于`Canvas`区域的大小。

要向`Canvas`添加内容，你首先在开头的`<Canvas>`和结尾的`</Canvas>`标签范围内定义所需的控件。接下来，为每个控件指定左上角；这是使用`Canvas.Top`和`Canvas.Left`属性开始渲染的位置。你可以通过设置每个控件的`Height`和`Width`属性间接指定右下角区域，或者直接使用`Canvas.Right`和`Canvas.Bottom`属性。

要查看`Canvas`的实际效果，请使用文本编辑器打开提供的`SimpleCanvas.xaml`文件，并将内容复制到`MyXamlPad.exe`（或`kaxaml.exe`）中。你应该会看到以下`Canvas`定义：

```
<Window
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" ...
  Title="Fun with Panels!" Height="285" Width="325">
  <Canvas Background="LightSteelBlue">
    <Button x:Name="btnOK" Canvas.Left="212" Canvas.Top="203"
            Width="80" Content="OK"/>
    <Label x:Name="lblInstructions" Canvas.Left="17" Canvas.Top="14"
          Width="328" Height="27" FontSize="15"
          Content="Enter Car Information"/>
    <Label x:Name="lblMake" Canvas.Left="17" Canvas.Top="60"
          Content="Make"/>
    <TextBox x:Name="txtMake" Canvas.Left="94" Canvas.Top="60"
             Width="193" Height="25"/>
    <Label x:Name="lblColor" Canvas.Left="17" Canvas.Top="109"
             Content="Color"/>
    <TextBox x:Name="txtColor" Canvas.Left="94" Canvas.Top="107"
             Width="193" Height="25"/>
    <Label x:Name="lblPetName" Canvas.Left="17" Canvas.Top="155"
          Content="Pet Name"/>
    <TextBox x:Name="txtPetName" Canvas.Left="94" Canvas.Top="153"
             Width="193" Height="25"/>
  </Canvas>
</Window>
```

点击“View Xaml”按钮后，屏幕上将显示如图图 27-4 所示的窗口。

![9781484213339_Fig27-04.jpg](img/image01902.jpeg)

图 27-4. `Canvas`布局管理器允许对内容进行绝对定位

请注意，在`Canvas`中声明内容的顺序不用于计算位置；相反，位置是基于控件的大小以及`Canvas.Top`、`Canvas.Bottom`、`Canvas.Left`和`Canvas.Right`属性来确定的。

![Image](img/image01664.jpeg) **注意** 如果`Canvas`内的子元素没有使用附加属性语法（例如`Canvas.Left`和`Canvas.Top`）定义特定位置，它们会自动附加到`Canvas`的最左上角。

使用`Canvas`类型可能看起来是排列内容的首选方式（因为它感觉非常熟悉），但这种方法确实有一些局限性。首先，`Canvas`内的项目在应用样式或模板时不会动态调整自身大小（例如，它们的字体大小不受影响）。其次，当最终用户将窗口调整到更小的表面时，`Canvas`不会尝试保持元素可见。

也许`Canvas`类型的最佳用途是定位*图形内容*。



例如，如果你正在使用 XAML 构建自定义图像，你肯定希望线条、形状和文本保持在相同位置，而不是随着用户调整窗口大小而动态重新定位！你将在第 28 章中再次回顾 `Canvas`，届时我们将探讨 WPF 的图形渲染服务。

## 在 `WrapPanel` 面板中定位内容

`WrapPanel` 允许你定义内容，这些内容会随着窗口大小的调整而流动排列。在 `WrapPanel` 中定位元素时，你不需要像通常使用 `Canvas` 那样指定上、下、左、右的停靠值。然而，每个子元素都可以自由定义 `Height` 和 `Width` 值（以及其他属性值），以控制其在容器中的整体大小。

由于 `WrapPanel` 中的内容不会停靠到面板的某一侧，因此声明元素的顺序很重要（内容从第一个元素渲染到最后一个元素）。如果你加载 `SimpleWrapPanel.xaml` 文件中的 XAML 数据，你会发现它包含以下标记（包含在 `<Window>` 定义中）：

```
<WrapPanel Background="LightSteelBlue">
  <Label x:Name="lblInstruction" Width="328"
         Height="27" FontSize="15" Content="Enter Car Information"/>
  <Label x:Name="lblMake" Content="Make"/>
  <TextBox x:Name="txtMake" Width="193" Height="25"/>
  <Label x:Name="lblColor" Content="Color"/>
  <TextBox x:Name="txtColor" Width="193" Height="25"/>
  <Label x:Name="lblPetName" Content="Pet Name"/>
  <TextBox x:Name="txtPetName" Width="193" Height="25"/>
  <Button x:Name="btnOK" Width="80" Content="OK"/>
</WrapPanel>
```

当你加载此标记时，随着你调整宽度，内容看起来会有些混乱，因为它会在窗口中从左到右流动（参见图 27-5）。

![9781484213339_Fig27-05a.jpg](img/image01903.jpeg)

![9781484213339_Fig27-05b.jpg](img/image01904.jpeg)

图 27-5。`WrapPanel` 中的内容行为类似于传统的 HTML 页面

默认情况下，`WrapPanel` 中的内容从左到右流动。但是，如果你将 `Orientation` 属性的值更改为 `Vertical`，则内容可以自上而下地换行排列。

```
<WrapPanel Background="LightSteelBlue" Orientation ="Vertical">
```

你可以通过指定 `ItemWidth` 和 `ItemHeight` 值来声明 `WrapPanel`（以及其他一些面板类型），这些值控制每个项目的默认大小。如果子元素提供了自己的 `Height` 和/或 `Width` 值，它将相对于面板建立的大小进行定位。考虑以下标记：

```
<WrapPanel Background="LightSteelBlue" Orientation ="Horizontal" ItemWidth ="200" ItemHeight ="30">
  <Label x:Name="lblInstruction"
         FontSize="15" Content="Enter Car Information"/>
  <Label x:Name="lblMake" Content="Make"/>
  <TextBox x:Name="txtMake"/>
  <Label x:Name="lblColor" Content="Color"/>
  <TextBox x:Name="txtColor"/>
  <Label x:Name="lblPetName" Content="Pet Name"/>
  <TextBox x:Name="txtPetName"/>
  <Button x:Name="btnOK" Width ="80" Content="OK"/>
</WrapPanel>
```

渲染后的代码如图 图 27-6 所示（注意 `Button` 控件的大小和位置，它指定了唯一的 `Width` 值）。

![9781484213339_Fig27-06.jpg](img/image01905.jpeg)

图 27-6。`WrapPanel` 可以设置给定项目的宽度和高度

在查看图 27-6 之后，你可能会同意，`WrapPanel` 通常不是直接在窗口中排列内容的最佳选择，因为当用户调整窗口大小时，其元素可能会变得混乱。在大多数情况下，`WrapPanel` 会作为另一个面板类型的子元素，允许窗口的一小部分在调整大小时换行排列其内容（例如，`ToolBar` 控件）。

## 在 `StackPanel` 面板中定位内容

与 `WrapPanel` 类似，`StackPanel` 控件将内容排列成一行，该行可以根据分配给 `Orientation` 属性的值水平或垂直（默认）定向。然而，区别在于，`StackPanel` *不会*在用户调整窗口大小时尝试换行内容。相反，`StackPanel` 中的项目只会拉伸（基于其方向）以适应 `StackPanel` 本身的大小。例如，`SimpleStackPanel.xaml` 文件包含以下标记，其输出结果如图 图 27-7 所示：

```
<StackPanel Background="LightSteelBlue">
  <Label x:Name="lblInstruction"
         FontSize="15" Content="Enter Car Information"/>
  <Label x:Name="lblMake" Content="Make"/>
  <TextBox Name="txtMake"/>
  <Label x:Name="lblColor" Content="Color"/>
  <TextBox x:Name="txtColor"/>
  <Label x:Name="lblPetName" Content="Pet Name"/>
  <TextBox x:Name="txtPetName"/>
  <Button x:Name="btnOK" Width ="80" Content="OK"/>
</StackPanel>
```

![9781484213339_Fig27-07.jpg](img/image01906.jpeg)

图 27-7。内容的垂直堆叠

如果你将 `Orientation` 属性赋值为 `Horizontal`，如下所示，渲染后的输出将与图 27-8 所示匹配：

```
<StackPanel Background="LightSteelBlue" Orientation="Horizontal">
```

![9781484213339_Fig27-08.jpg](img/image01907.jpeg)

图 27-8。内容的水平堆叠

同样，与 `WrapPanel` 的情况一样，你很少会想使用 `StackPanel` 直接在窗口中排列内容。相反，你应该将 `StackPanel` 用作主面板的子面板。

## 在 `Grid` 面板中定位内容

在 WPF API 提供的所有面板中，`Grid` 无疑是最灵活的。类似于 HTML 表格，`Grid` 可以被划分成一组单元格，每个单元格提供内容。在定义 `Grid` 时，你需要执行三个步骤。

1.  定义并配置每一列。
2.  定义并配置每一行。
3.  使用附加属性语法将内容分配给网格的每个单元格。

![Image](img/image01664.jpeg) **注意** 如果你没有定义任何行或列，`<Grid>` 默认为一个填充整个窗口表面的单元格。此外，如果你没有为 `<Grid>` 内的子元素分配单元格值，它会自动附加到第 0 列、第 0 行。

前两个步骤（定义列和行）通过使用 `<Grid.ColumnDefinitions>` 和 `<Grid.RowDefinitions>` 元素来实现，它们分别包含 `<ColumnDefinition>` 和 `<RowDefinition>` 元素的集合。网格中的每个单元格确实是一个真正的 .NET 对象，因此你可以根据需要配置每个单元格的外观和行为。

以下是一个 `<Grid>` 定义（你可以在 `SimpleGrid.xaml` 文件中找到），它将你的 UI 内容排列成如图 图 27-9 所示：

```
<Grid ShowGridLines ="True" Background ="LightSteelBlue">
  <!-- 定义行/列 -->
  <Grid.ColumnDefinitions>
    <ColumnDefinition/>
    <ColumnDefinition/>
  </Grid.ColumnDefinitions>
  <Grid.RowDefinitions>
    <RowDefinition/>
    <RowDefinition/>
  </Grid.RowDefinitions>

  <!-- 现在将元素添加到网格的单元格中 -->
  <Label x:Name="lblInstruction" Grid.Column ="0" Grid.Row ="0"
         FontSize="15" Content="Enter Car Information"/>
  <Button x:Name="btnOK" Height ="30" Grid.Column ="0"
          Grid.Row ="0" Content="OK"/>
  <Label x:Name="lblMake" Grid.Column ="1"
         Grid.Row ="0" Content="Make"/>
  <TextBox x:Name="txtMake" Grid.Column ="1"
           Grid.Row ="0" Width="193" Height="25"/>
  <Label x:Name="lblColor" Grid.Column ="0"
         Grid.Row ="1" Content="Color"/>
  <TextBox x:Name="txtColor" Width="193" Height="25"
           Grid.Column ="0" Grid.Row ="1" />
</Grid>
```



- 为了让界面更有趣，给宠物名称单元格添加一些颜色 ->  
  `<Rectangle Fill="LightGreen" Grid.Column="1" Grid.Row="1" />`  
  `<Label x:Name="lblPetName" Grid.Column="1" Grid.Row="1" Content="Pet Name"/>`  
  `<TextBox x:Name="txtPetName" Grid.Column="1" Grid.Row="1" Width="193" Height="25"/>`  
</Grid>

![9781484213339_Fig27-09.jpg](img/image01908.jpeg)

图 27-9。`Grid` 面板的实际效果

请注意，每个元素（包括为了美观而添加的浅绿色 `Rectangle` 元素）都使用 `Grid.Row` 和 `Grid.Column` 附加属性将自己连接到网格中的某个单元格。默认情况下，网格中单元格的排序从左上角开始，你可以使用 `Grid.Column="0" Grid.Row="0"` 来指定。鉴于你的网格总共定义了四个单元格，你可以使用 `Grid.Column="1" Grid.Row="1"` 来标识右下角的单元格。

## 带有 GridSplitter 类型的 Grid

`Grid` 对象也可以支持*拆分器*。你可能知道，拆分器允许最终用户调整网格类型的行或列的大小。当进行此操作时，每个可调整大小的单元格中的内容将根据其包含项的方式重新调整自身形状。向 `Grid` 添加拆分器很容易；你只需定义 `<GridSplitter>` 控件，并使用附加属性语法来指定它影响的行或列。

请注意，你必须为拆分器指定 `Width` 或 `Height` 值（取决于垂直或水平拆分），以便它在屏幕上可见。考虑以下简单的 `Grid` 类型，它在第一列（`Grid.Column = "0"`）上有一个拆分器。提供的 `GridWithSplitter.xaml` 文件内容如下：

```
<Grid Background="LightSteelBlue">
  <!-- 定义列 -->
  <Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto"/>
    <ColumnDefinition/>
  </Grid.ColumnDefinitions>

  <!-- 将此标签添加到单元格 0 -->
  <Label x:Name="lblLeft" Background="GreenYellow"
         Grid.Column="0" Content="Left!"/>

  <!-- 定义拆分器 -->
  <GridSplitter Grid.Column="0" Width="5"/>

  <!-- 将此标签添加到单元格 1 -->
  <Label x:Name="lblRight" Grid.Column="1" Content="Right!"/>
</Grid>
```

首先，请注意支持拆分器的列的 `Width` 属性为 `Auto`。其次，请注意 `<GridSplitter>` 使用附加属性语法来指定它正在处理哪一列。如果你查看此输出，会发现一个五像素宽的拆分器，允许你调整每个 `Label` 的大小（用红色箭头标记）。请注意，内容会填满整个单元格，因为你没有为任一 `Label` 指定 `Height` 或 `Width` 属性（参见图 27-10）。

![9781484213339_Fig27-10a.jpg](img/image01909.jpeg)
![9781484213339_Fig27-10b.jpg](img/image01910.jpeg)

图 27-10。包含拆分器的 `Grid` 类型

## 在 DockPanel 面板中定位内容

`DockPanel` 通常用作一个容器，可以容纳任意数量的其他面板来对相关内容进行分组。`DockPanel` 使用附加属性语法（如 `Canvas` 或 `Grid` 类型所示）来控制每个项在 `DockPanel` 中的停靠位置。

`SimpleDockPanel.xaml` 文件定义了以下简单的 `DockPanel` 定义，其输出结果如图 27-11 所示：

```
<DockPanel LastChildFill="True">
  <!-- 将项停靠到面板 -->
  <Label x:Name="lblInstruction" DockPanel.Dock="Top"
         FontSize="15" Content="Enter Car Information"/>
  <Label x:Name="lblMake" DockPanel.Dock="Left" Content="Make"/>
  <Label x:Name="lblColor" DockPanel.Dock="Right" Content="Color"/>
  <Label x:Name="lblPetName" DockPanel.Dock="Bottom" Content="Pet Name"/>
  <Button x:Name="btnOK" Content="OK"/>
</DockPanel>
```

![9781484213339_Fig27-11a.jpg](img/image01911.jpeg)
![9781484213339_Fig27-11b.jpg](img/image01912.jpeg)

图 27-11。一个简单的 `DockPanel`

![Image](img/image01664.jpeg) **注意** 如果你将多个元素添加到 `DockPanel` 的同一侧，它们将按照声明的顺序沿指定边缘堆叠。

使用 `DockPanel` 类型的好处是，当用户调整窗口大小时，每个元素仍然连接到面板的指定侧（通过 `DockPanel.Dock`）。还要注意，此示例中的起始 `<DockPanel>` 标签将 `LastChildFill` 属性设置为 `true`。由于 `Button` 控件确实是容器中的“最后一个子元素”，因此它将在剩余空间内被拉伸。

## 为面板类型启用滚动

值得指出的是，WPF 提供了一个 `ScrollViewer` 类，它为面板对象中的数据提供自动滚动行为。`ScrollViewer.xaml` 文件定义了以下内容：

```
<ScrollViewer>
  <StackPanel>
    <Button Content="First" Background="Green" Height="40"/>
    <Button Content="Second" Background="Red" Height="40"/>
    <Button Content="Third" Background="Pink" Height="40"/>
    <Button Content="Fourth" Background="Yellow" Height="40"/>
    <Button Content="Fifth" Background="Blue" Height="40"/>
  </StackPanel>
</ScrollViewer>
```

你可以在图 27-12 中看到上述 XAML 定义的结果（注意右侧的滚动条，因为窗口大小不足以显示所有五个按钮）。

![9781484213339_Fig27-12.jpg](img/image01913.jpeg)

图 27-12。使用 `ScrollViewer` 类型

正如你所料，每个面板都提供了许多成员，允许你微调内容的位置。与此相关的是，许多 WPF 控件支持两个有用的属性（`Padding` 和 `Margin`），允许控件本身告知面板它希望如何处理。具体来说，`Padding` 属性控制内部控件周围应有多少额外空间，而 `Margin` 控制控件外部的额外空间。

本章对 WPF 主要面板类型及其定位内容的各种方式的介绍到此结束。接下来，你将学习如何使用 Visual Studio 设计器创建布局。

## 使用 Visual Studio 设计器配置面板

现在你已经了解了用于定义一些常见布局管理器的 XAML，你会很高兴地知道 Visual Studio 为构建布局提供了非常好的设计时支持。关键在于本章前面描述的“文档大纲”窗口。为了说明一些基础知识，创建一个名为 `VisualLayoutTesterApp` 的新 WPF 应用程序项目。

请注意，你的初始 `Window` 默认使用 `Grid` 布局：

```
<Window x:Class="VisualLayoutTesterApp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:VisualLayoutTesterApp"
    mc:Ignorable="d"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
    </Grid>
</Window>
```

如果你乐于使用 `Grid` 布局系统，请注意在图 27-13 中，你可以使用可视化布局轻松地划分和调整网格的单元格。为此，首先在“文档大纲”窗口中选择 `Grid` 组件，然后单击网格的边框以创建新的行和列。

![9781484213339_Fig27-13.jpg](img/image01914.jpeg)

图 27-13。可以使用 IDE 的设计器将 `Grid` 控件可视地切割成单元格

现在，假设你已经定义了一个包含若干单元格的网格。



然后，您可以将控件拖放到布局系统的指定单元格中，IDE 会自动设置该控件的 `Grid.Row` 和 `Grid.Column` 属性。以下是将 `Button` 拖入预定义单元格后，IDE 可能生成的标记代码：

```
<Button x:Name="button" Content="Button" Grid.Column="1" HorizontalAlignment="Left" Margin="21,21.4,0,0" Grid.Row="1" VerticalAlignment="Top" Width="75"/>
```

现在，假设您根本不想使用 `Grid`。如果您在“文档大纲”窗口中右键单击任意布局节点，会发现一个菜单选项，允许您将当前容器更改为其他容器（请参见图 27-14）。请注意，当您这样做时，很可能会彻底改变控件的位置，因为控件将遵循新面板类型的规则。

![9781484213339_Fig27-14.jpg](img/image01915.jpeg)

图 27-14. “文档大纲”窗口允许您转换为新的面板类型

另一个便捷技巧是，可以在可视化设计器中选择一组控件，并将它们分组到一个新的嵌套布局管理器中。假设您有一个 `Canvas`，其中定义了一组随机对象（如果您想尝试，可以使用图 27-14 中所示的技术，将初始的 `Grid` 转换为 `Canvas`）。现在，按住 CTRL 键并用鼠标左键单击每个项目，在设计器中选择一组项目。然后右键单击所选内容，可以将所选项目分组到一个新的子面板中（请参见图 27-15）。

![9781484213339_Fig27-15.jpg](img/image01916.jpeg)

图 27-15. 将项目分组到新的子面板中

完成此操作后，再次检查“文档大纲”窗口以验证嵌套布局系统。在构建功能齐全的 WPF 窗口时，您很可能总是需要使用嵌套布局系统，而不是简单地选择一个面板来处理所有 UI 显示（事实上，本文中剩余的 WPF 示例通常都会这样做）。最后一点，“文档大纲”窗口中的节点都是可拖放的。例如，如果您想将当前位于 `Canvas` 中的控件移动到父面板中，可以按照图 27-16 中的建议进行操作。

![9781484213339_Fig27-16.jpg](img/image01917.jpeg)

图 27-16. 通过“文档大纲”窗口重新定位项目

在您学习剩余 WPF 章节的过程中，我会在可能的情况下指出其他布局快捷方式。不过，您自己花时间试验和测试各种功能绝对是值得的。为了让我们朝着正确的方向前进，本章的下一个示例将演示如何为自定义文本处理应用程序（包含拼写检查功能！）构建嵌套布局管理器。

## 使用嵌套面板构建窗口框架

如前所述，典型的 WPF 窗口不会使用单个面板控件，而是将面板嵌套在其他面板中，以获得所需的布局系统。首先创建一个名为 `MyWordPad` 的新 WPF 应用程序。

您的目标是构建一个布局，使主窗口具有顶部的菜单系统、菜单系统下方的工具栏以及固定在窗口底部的状态栏。状态栏将包含一个窗格，用于显示用户选择菜单项（或工具栏按钮）时出现的文本提示，而菜单系统和工具栏将提供 UI 触发器，用于关闭应用程序并在 `Expander` 控件中显示拼写建议。图 27-17 显示了您要实现的初始布局；它还显示了“XAML”的拼写建议。

![9781484213339_Fig27-17.jpg](img/image01918.jpeg)

图 27-17. 使用嵌套面板建立窗口的 UI

请注意，两个工具栏按钮没有显示预期的图像，而是显示简单的文本值。这对于生产级应用程序来说是不够的，但为工具栏按钮分配图像通常涉及使用嵌入式资源，这是您将在第 28 章 中探讨的主题（所以现在先用文本数据）。另外请注意，当鼠标指针悬停在“检查”按钮上时，鼠标光标会发生变化，并且状态栏的单个窗格会显示有用的 UI 消息。

要开始构建此 UI，请更新 `Window` 类型的初始 XAML 定义，使其使用 `<DockPanel>` 子元素，而不是默认的 `<Grid>`，如下所示：

```
<Window x:Class="MyWordPad.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:MyWordPad"
    mc:Ignorable="d"
    Title="我的拼写检查器" Height="350" Width="525">
  <!-- 此面板为窗口建立内容 -->
  <DockPanel>
  </DockPanel>
</Window>
```

### 构建菜单系统

WPF 中的菜单系统由 `Menu` 类表示，该类维护一个 `MenuItem` 对象的集合。在 XAML 中构建菜单系统时，可以让每个 `MenuItem` 处理各种事件。其中最值得注意的是 `Click` 事件，当最终用户选择子项时会发生该事件。在此示例中，您首先构建两个最顶层的菜单项（“文件”和“工具”；您将在本示例稍后构建“编辑”菜单），它们分别公开“退出”和“拼写提示”子项。

除了处理每个子项的 `Click` 事件外，您还需要处理 `MouseEnter` 和 `MouseExit` 事件，稍后将使用这些事件来设置状态栏文本。在您的 `<DockPanel>` 范围内添加以下标记（可以随意使用 Visual Studio 的“属性”窗口来处理每个事件；有关如何操作的演练，请参见第 26 章）：

```
<!-- 将菜单系统停靠在顶部 -->
<Menu DockPanel.Dock ="Top"
      HorizontalAlignment="Left" Background="White" BorderBrush ="Black">
  <MenuItem Header="_ 文件">
    <Separator/>
    <MenuItem Header ="_ 退出" MouseEnter ="MouseEnterExitArea"
              MouseLeave ="MouseLeaveArea" Click ="FileExit_Click"/>
    </MenuItem>
    <MenuItem Header="_ 工具">
      <MenuItem Header ="_ 拼写提示"
          MouseEnter ="MouseEnterToolsHintsArea"
          MouseLeave ="MouseLeaveArea" Click ="ToolsSpellingHints_Click"/>
  </MenuItem>
</Menu>
```

请注意，您将菜单系统停靠到 `DockPanel` 的顶部。此外，您使用 `<Separator>` 元素在菜单系统中插入一条细的水平线，正好位于“退出”选项之前。还要注意，每个 `MenuItem` 的 `Header` 值都包含一个嵌入的下划线标记（例如 `_ 退出`）。您使用此标记来指定当最终用户按下 Alt 键时，哪个字母会带有下划线（用于键盘快捷键）。这与 Windows Forms 中使用的 & 字符不同，因为 XAML 基于 XML，而 & 字符在 XML 中有特殊含义。

到目前为止，您已经完成了菜单系统定义的实现；接下来，您需要实现各种事件处理程序。首先，您有“文件退出”处理程序 `FileExit_Click()`，它只是关闭窗口，由于这是您的顶层窗口，因此会终止应用程序。每个子项的 `MouseEnter` 和 `MouseExit` 事件处理程序最终将更新您的状态栏；但是，目前您只需提供空壳。最后，“工具拼写提示”菜单项的 `ToolsSpellingHints_Click()` 处理程序暂时也保持为空壳。



以下是代码隐藏文件的当前更新：

```csharp
public partial class MainWindow : Window {
    public MainWindow() {
        InitializeComponent();
    }

    protected void FileExit_Click(object sender, RoutedEventArgs args) {
        // 关闭此窗口。
        this.Close();
    }

    protected void ToolsSpellingHints_Click(object sender, RoutedEventArgs args) {
    }
    protected void MouseEnterExitArea(object sender, RoutedEventArgs args) {
    }
    protected void MouseEnterToolsHintsArea(object sender, RoutedEventArgs args) {
    }
    protected void MouseLeaveArea(object sender, RoutedEventArgs args) {
    }
}
```

## 可视化构建菜单

虽然了解如何在 XAML 中手动定义项总是好的，但这可能有点繁琐。Visual Studio 为菜单系统、工具栏、状态栏和许多其他 UI 控件提供了可视化设计支持。通过一个快速示例，假设您在一个新的 `Window` 上有一个全新的 `Menu` 控件（您可能想通过“项目”![image](img/image01665.jpeg)“添加窗口”菜单选项插入一个测试窗口并跟着操作）。现在，如果您右键单击 `Menu` 控件，您会注意到一个“添加 MenuItem”选项（参见图 27-18）。

![9781484213339_Fig27-18.jpg](img/image01919.jpeg)

图 27-18。向 `Menu` 对象可视化添加项

添加一组顶层项后，您可以通过再次右键单击来添加子菜单项、分隔符、展开或折叠菜单本身，以及执行其他以菜单为中心的操作。图 27-19 展示了可视化设计简单菜单系统的一种可能方式（请务必检查生成的 XAML）。

![9781484213339_Fig27-19.jpg](img/image01920.jpeg)

图 27-19。向 `MenuItem` 对象可视化添加项

在您阅读当前 MyWordPad 示例的其余部分时，我通常会向您展示最终生成的 XAML；不过，请花时间尝试使用可视化设计器来简化手头的任务。

## 构建工具栏

工具栏（在 WPF 中由 `ToolBar` 类表示）通常提供激活菜单选项的替代方式。在 `<Menu>` 定义的结束范围之后直接添加以下标记：

```xml
<!-- 将工具栏放在菜单下方 -->
<ToolBar DockPanel.Dock ="Top" >
    <Button Content ="退出" MouseEnter ="MouseEnterExitArea"
            MouseLeave ="MouseLeaveArea" Click ="FileExit_Click"/>
    <Separator/>
    <Button Content ="检查" MouseEnter ="MouseEnterToolsHintsArea"
            MouseLeave ="MouseLeaveArea" Click ="ToolsSpellingHints_Click"
            Cursor="Help" />
</ToolBar>
```

您的 `ToolBar` 控件包含两个 `Button` 控件，它们恰好处理相同的事件，并由代码文件中的相同方法处理。使用此技术，您可以重复使用处理程序来同时服务于菜单项和工具栏按钮。尽管此工具栏使用典型的按钮，但您应该理解 `ToolBar` 类型“是一个”`ContentControl`；因此，您可以自由地将任何类型嵌入到其表面（例如，下拉列表、图像和图形）。这里唯一值得注意的另一点是，“检查”按钮通过 `Cursor` 属性支持自定义鼠标光标。

![Image](img/image01664.jpeg) **注意** 您可以选择将 `ToolBar` 元素包装在 `<ToolBarTray>` 元素中，该元素控制一组 `ToolBar` 对象的布局、停靠和拖放操作。有关详细信息，请参阅 .NET Framework 4.6 SDK 文档。

## 构建状态栏

`StatusBar` 控件将停靠到 `<DockPanel>` 的底部，并包含一个 `<TextBlock>` 控件，您在本章之前尚未使用过该控件。您可以使用 `TextBlock` 来保存支持多种文本注释的文本，例如粗体文本、下划线文本、换行等。

在前面的 `ToolBar` 定义之后直接添加以下标记：

```xml
<!-- 将状态栏放在底部 -->
<StatusBar DockPanel.Dock ="Bottom" Background="Beige" >
    <StatusBarItem>
        <TextBlock Name="statBarText" Text="就绪"/>
    </StatusBarItem>
</StatusBar>
```

## 完成 UI 设计

UI 设计的最后一方面是定义一个可拆分的 `Grid`，它定义了两列。在左侧，放置一个 `Expander` 控件，该控件将显示拼写建议列表，并包裹在 `<StackPanel>` 中。在右侧，放置一个 `TextBox` 控件，该控件支持多行和滚动条，并启用了拼写检查。您将整个 `<Grid>` 挂载到父级 `<DockPanel>` 的左侧。在描述 `StatusBar` 的标记下方直接添加以下 XAML 标记，以完成窗口 UI 的定义：

```xml
<Grid DockPanel.Dock ="Left" Background ="AliceBlue">
    <!-- 定义行和列 -->
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>

    <GridSplitter Grid.Column ="0" Width ="5" Background ="Gray" />
    <StackPanel Grid.Column="0" VerticalAlignment ="Stretch" >
        <Label Name="lblSpellingInstructions" FontSize="14" Margin="10,10,0,0">
         拼写提示
        </Label>

        <Expander Name="expanderSpelling" Header ="试试这些！"
                  Margin="10,10,10,10">
            <!-- 这将以编程方式填充 -->
            <Label Name ="lblSpellingHints" FontSize ="12"/>
        </Expander>
    </StackPanel>

    <!-- 这是输入文本的区域 -->
    <TextBox  Grid.Column ="1"
              SpellCheck.IsEnabled ="True"
              AcceptsReturn ="True"
              Name ="txtData" FontSize ="14"
              BorderBrush ="Blue"
              VerticalScrollBarVisibility="Auto"
              HorizontalScrollBarVisibility="Auto">
    </TextBox>
</Grid>
```

## 实现 MouseEnter/MouseLeave 事件处理程序

此时，窗口的 UI 已完成。剩下的唯一任务是为其余的事件处理程序提供实现。首先更新您的 C# 代码文件，以便每个 `MouseEnter`、`MouseLeave` 和 `MouseExit` 处理程序都设置状态栏的文本窗格，以显示适合的消息来帮助最终用户，如下所示：

```csharp
public partial class MainWindow : System.Windows.Window {
    ...
    protected void MouseEnterExitArea(object sender, RoutedEventArgs args) {
        statBarText.Text = "退出应用程序";
    }
    protected void MouseEnterToolsHintsArea(object sender, RoutedEventArgs args) {
        statBarText.Text = "显示拼写建议";
    }
    protected void MouseLeaveArea(object sender, RoutedEventArgs args) {
        statBarText.Text = "就绪";
    }
}
```

此时，您可以运行应用程序。您应该会看到状态栏根据您鼠标悬停的菜单项/工具栏按钮更改其文本。

## 实现拼写检查逻辑

WPF API 内置了拼写检查器支持，该支持独立于 Microsoft Office 产品。这意味着您无需使用 COM 互操作层即可使用 Microsoft Word 的拼写检查器；相反，您只需几行代码即可轻松添加相同类型的支持。

您可能还记得，在定义 `<TextBox>` 控件时，您将 `SpellCheck.IsEnabled` 属性设置为 `true`。执行此操作后，拼写错误的单词会像在 Microsoft Office 中一样用红色波浪线标出。更好的是，底层编程模型允许您访问拼写检查器引擎，从而获取拼写错误单词的建议列表。将以下代码添加到您的 `ToolsSpellingHints_Click()` 方法中：

```csharp
protected void ToolsSpellingHints_Click(object sender, RoutedEventArgs args) {
    string spellingHints = string.Empty;

    // 尝试获取当前光标位置处的拼写错误。
    SpellingError error = txtData.GetSpellingError(txtData.CaretIndex);
    if (error !
```


```csharp
if (error != null)
{
    // 构建拼写建议字符串。
    foreach (string s in error.Suggestions)
    {
        spellingHints += $"{s}\n";
    }

    // 显示建议并展开扩展器。
    lblSpellingHints.Content = spellingHints;
    expanderSpelling.IsExpanded = true;
}
```

上述代码相当简单。你只需通过 `CaretIndex` 属性确定文本框中光标当前的位置，从而提取一个 `SpellingError` 对象。如果该位置存在错误（即值不为 `null`），则使用命名恰当的 `Suggestions` 属性遍历建议列表。收集完拼写错误单词的所有建议后，将数据连接到 `Expander` 中的 `Label`。

就是这样！仅需几行过程式代码（以及适量的 XAML），你就拥有了一个功能型文字处理器的雏形。理解*控制命令*能帮你为其增添更多亮点。

## 理解 WPF 命令

Windows Presentation Foundation 通过*命令架构*提供了可被视为*控件无关事件*的支持。典型的 .NET 事件定义在特定的基类中，且只能由该类或其派生类使用。因此，常规的 .NET 事件与其定义的类紧密耦合。

相比之下，WPF 命令是独立于特定控件的事件类实体，并且在许多情况下可以成功应用于多种（看似无关的）控件类型。举例来说，WPF 支持复制、粘贴和剪切命令，你可以将这些命令应用于各种 UI 元素（例如菜单项、工具栏按钮和自定义按钮），以及键盘快捷键（例如 Ctrl+C 和 Ctrl+V）。

虽然其他 UI 工具包（如 Windows Forms）为此类目的提供了标准事件，但使用它们通常会留下冗余且难以维护的代码。在 WPF 模型下，你可以使用命令作为替代方案。最终结果通常会产生更小、更灵活的代码库。

## 内置命令对象

WPF 内置了大量控制命令，所有这些命令都可以配置关联的键盘快捷键（或其他输入手势）。从编程角度讲，WPF 命令是任何支持返回实现 `ICommand` 接口的对象的属性（通常称为 `Command`）的对象，如下所示：

```csharp
public interface ICommand
{
    // 当发生影响命令是否应执行的变化时发生。
    event EventHandler CanExecuteChanged;

    // 定义确定命令在其当前状态下是否可以执行的方法。
    bool CanExecute(object parameter);

    // 定义在调用命令时要调用的方法。
    void Execute(object parameter);
}
```

WPF 提供了各种命令类，这些类开箱即用地公开了近 100 个命令对象。这些类定义了众多公开特定命令对象的属性，每个对象都实现了 `ICommand`。表 27-3 记录了一些可用的标准命令对象（请务必查阅 .NET Framework 4.6 SDK 文档以获取完整详细信息）。

表 27-3. 内置 WPF 控制命令对象

| WPF 类 | 命令对象 | 用途说明 |
| --- | --- | --- |
| `ApplicationCommands` | `Close`、`Copy`、`Cut`、`Delete`、`Find`、`Open`、`Paste`、`Save`、`SaveAs`、`Redo`、`Undo` | 各种应用程序级命令 |
| `ComponentCommands` | `MoveDown`、`MoveFocusBack`、`MoveLeft`、`MoveRight`、`ScrollToEnd`、`ScrollToHome` | UI 组件通用的各种命令 |
| `MediaCommands` | `BoostBase`、`ChannelUp`、`ChannelDown`、`FastForward`、`NextTrack`、`Play`、`Rewind`、`Select`、`Stop` | 各种媒体中心命令 |
| `NavigationCommands` | `BrowseBack`、`BrowseForward`、`Favorites`、`LastPage`、`NextPage`、`Zoom` | 与 WPF 导航模型相关的各种命令 |
| `EditingCommands` | `AlignCenter`、`CorrectSpellingError`、`DecreaseFontSize`、`EnterLineBreak`、`EnterParagraphBreak`、`MoveDownByLine`、`MoveRightByWord` | 与 WPF 文档 API 相关的各种命令 |

## 将命令连接到 Command 属性

如果你想将任何 WPF 命令属性连接到支持 `Command` 属性的 UI 元素（例如 `Button` 或 `MenuItem`），你几乎不需要做什么工作。你可以通过更新当前菜单系统来了解如何操作，使其支持一个名为 Edit 的新顶级菜单项和三个子项，用于处理文本数据的复制、粘贴和剪切，如下所示：

```xml
<Menu DockPanel.Dock ="Top"
      HorizontalAlignment="Left"
      Background="White" BorderBrush ="Black">
  <MenuItem Header="_File" Click ="FileExit_Click" >
    <MenuItem Header ="_Exit" MouseEnter ="MouseEnterExitArea"
              MouseLeave ="MouseLeaveArea" Click ="FileExit_Click"/>
  </MenuItem>

  <!-- 带有命令的新菜单项！ -->
  <MenuItem Header="_Edit">
    <MenuItem Command ="ApplicationCommands.Copy"/>
    <MenuItem Command ="ApplicationCommands.Cut"/>
    <MenuItem Command ="ApplicationCommands.Paste"/>
  </MenuItem>

  <MenuItem Header="_Tools">
    <MenuItem Header ="_Spelling Hints"
              MouseEnter ="MouseEnterToolsHintsArea"
              MouseLeave ="MouseLeaveArea"
              Click ="ToolsSpellingHints_Click"/>
  </MenuItem>
</Menu>
```

请注意，Edit 菜单上的每个子项都为 `Command` 属性分配了一个值。这样做意味着菜单项会自动在菜单项 UI 中获得正确的名称和快捷键（例如，剪切操作为 Ctrl+C）；这也意味着应用程序现在无需任何过程式代码即可*感知复制、剪切和粘贴*操作！

如果你运行应用程序并选择一些文本，你可以直接使用新的菜单项。作为额外的好处，你的应用程序还能够响应标准的右键单击操作，向用户呈现相同的选项（参见图 27-20）。

![9781484213339_Fig27-20a.jpg](img/image01921.jpeg)
![9781484213339_Fig27-20b.jpg](img/image01922.jpeg)

图 27-20. 命令对象免费提供了大量内置功能

## 将命令连接到任意操作

如果你想将命令对象连接到任意（特定于应用程序的）事件，则需要使用过程式代码。这样做并不复杂，但确实比你在 XAML 中看到的逻辑要多一些。例如，假设你想让整个窗口响应 F1 键，以便当最终用户按下此键时，他将激活关联的帮助系统。另外，假设主窗口的代码文件定义了一个名为 `SetF1CommandBinding()` 的新方法，你在构造函数中调用 `InitializeComponent()` 之后调用该方法。

```csharp
public MainWindow()
{
    InitializeComponent();
    SetF1CommandBinding();
}
```

这个新方法将以编程方式创建一个新的 `CommandBinding` 对象，当你需要将命令对象绑定到应用程序中的给定事件处理程序时，可以使用该对象。



在这里，你配置 `CommandBinding` 对象以操作 `ApplicationCommands.Help` 命令，该命令会自动感知 F1 键：

```
private void SetF1CommandBinding() {
    CommandBinding helpBinding = new CommandBinding(ApplicationCommands.Help);
    helpBinding.CanExecute += CanHelpExecute;
    helpBinding.Executed += HelpExecuted;
    CommandBindings.Add(helpBinding);
}
```

大多数 `CommandBinding` 对象需要处理 `CanExecute` 事件（允许你根据程序运行情况指定命令是否发生）和 `Executed` 事件（你可以在此编写命令发生后应执行的内容）。将以下事件处理程序添加到你的 `Window` 派生类型中（注意每个方法的格式，需符合相关委托的要求）：

```
private void CanHelpExecute(object sender, CanExecuteRoutedEventArgs e) {
    // 如果你想阻止命令执行，可以在此将 CanExecute 设为 false。
    e.CanExecute = true;
}

private void HelpExecuted(object sender, ExecutedRoutedEventArgs e) {
    MessageBox.Show("看，这没那么难。只需输入一些内容！",
                    "帮助！");
}
```

在前面的代码片段中，你实现了 `CanHelpExecute()`，使其始终允许 F1 帮助启动；你只需返回 `true` 即可。但是，如果你在某些情况下不希望显示帮助系统，可以考虑到这一点，并在必要时返回 `false`。你在 `HelpExecuted()` 中显示的“帮助系统”不过是一个消息框。此时，你可以运行应用程序。当你按下键盘上的 F1 键时，你将看到你的（如果不说有点冒犯，至少是不太有用的）用户指导系统（参见图 27-21）。

![9781484213339_Fig27-21.jpg](img/image01923.jpeg)

图 27-21. 你的自定义帮助系统（可能没有用户期望的那么有用）

## 使用打开和保存命令

为了完成当前示例，你将添加功能，将文本数据保存到外部文件，并打开 `*.txt` 文件进行编辑。如果你想走一条更长的路，你可以手动添加编程逻辑，根据你的 `TextBox` 中是否有数据来启用或禁用新的菜单项。然而，你可以再次使用命令来减轻你的负担。

首先，通过添加两个使用 `Save` 和 `Open` `ApplicationCommands` 对象的新子菜单，更新代表最顶层“文件”菜单的 `<MenuItem>` 元素：

```
<MenuItem Header="_ 文件">
    <MenuItem Command ="ApplicationCommands.Open"/>
    <MenuItem Command ="ApplicationCommands.Save"/>
    <Separator/>
    <MenuItem Header ="_ 退出"
              MouseEnter ="MouseEnterExitArea"
              MouseLeave ="MouseLeaveArea" Click ="FileExit_Click"/>
</MenuItem>
```

再次记住，所有命令对象都实现了 `ICommand` 接口，该接口定义了两个事件（`CanExecute` 和 `Executed`）。现在你需要启用整个窗口，以便它可以检查当前是否可以触发这些命令；如果可以，你可以定义一个事件处理程序来执行自定义代码。

你通过填充窗口维护的 `CommandBindings` 集合来实现这一点。要在 XAML 中做到这一点，你需要使用属性元素语法来定义一个 `<Window.CommandBindings>` 范围，在其中放置两个 `<CommandBinding>` 定义。像这样更新你的 `<Window>`：

```
<Window x:Class="MyWordPad.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MySpellChecker" Height="331" Width="508"
    WindowStartupLocation ="CenterScreen" >

    <!-- 这将通知窗口在测试打开和保存命令时应调用哪些处理程序。 -->
    <Window.CommandBindings>
        <CommandBinding Command="ApplicationCommands.Open"
                        Executed="OpenCmdExecuted"
                        CanExecute="OpenCmdCanExecute"/>
        <CommandBinding Command="ApplicationCommands.Save"
                        Executed="SaveCmdExecuted"
                        CanExecute="SaveCmdCanExecute"/>
    </Window.CommandBindings>

    <!-- 此面板建立窗口的内容 -->
    <DockPanel>
    ...
    </DockPanel>
</Window>
```

现在，在 XAML 编辑器中右键单击每个 `Executed` 和 `CanExecute` 属性，然后选择“导航到事件处理程序”菜单选项。正如你可能从第 26 章中回忆的那样，这将自动为事件生成存根代码。此时，你应该在窗口的 C# 代码文件中有四个空处理程序。

`CanExecute` 事件处理程序的实现将通过设置传入的 `CanExecuteRoutedEventArgs` 对象的 `CanExecute` 属性，告诉窗口可以随时触发相应的 `Executed` 事件。

```
private void OpenCmdCanExecute(object sender, CanExecuteRoutedEventArgs e) {
    e.CanExecute = true;
}

private void SaveCmdCanExecute(object sender, CanExecuteRoutedEventArgs e) {
    e.CanExecute = true;
}
```

相应的 `Executed` 处理程序执行显示打开和保存对话框的实际工作；它们还将 `TextBox` 中的数据发送到文件。首先，确保将 `System.IO` 和 `Microsoft.Win32` 命名空间导入到你的代码文件中。以下完成的代码很直接：

```
private void OpenCmdExecuted(object sender, ExecutedRoutedEventArgs e) {
    // 创建一个打开文件对话框，并仅显示文本文件。
    var openDlg = new OpenFileDialog { Filter = "文本文件 |*.txt"};

    // 他们点击了“确定”按钮吗？
    if (true == openDlg.ShowDialog())
    {
        // 加载所选文件的所有文本。
        string dataFromFile = File.ReadAllText(openDlg.FileName);

        // 在 TextBox 中显示字符串。
        txtData.Text = dataFromFile;
    }
}

private void SaveCmdExecuted(object sender, ExecutedRoutedEventArgs e) {
    var saveDlg = new SaveFileDialog { Filter = "文本文件 |*.txt"};

    // 他们点击了“确定”按钮吗？
    if (true == saveDlg.ShowDialog())
    {
        // 将 TextBox 中的数据保存到指定文件。
        File.WriteAllText(saveDlg.FileName, txtData.Text);
    }
}
```

![Image](img/image01664.jpeg) **注意** 第 30 章 将更深入地探讨 WPF 命令系统。在其中，你将基于 `ICommand` 以及 `RelayCommands` 创建自定义命令。

至此，这个示例以及你对 WPF 控件的初步了解就结束了。在这里，你学习了如何使用基本命令、菜单系统、状态栏、工具栏、嵌套面板以及一些基本的 UI 控件，例如 `TextBox` 和 `Expander`。下一个示例将使用一些更奇特的控件，同时研究几个重要的 WPF 服务。

![Image](img/image01664.jpeg) **源代码** 你可以在 `Chapter27` 子目录中找到 `MyWordPad` 项目。

## 理解路由事件

你可能注意到了前面代码示例中的 `RoutedEventArgs` 参数，而不是 `EventArgs`。路由事件模型是对标准 CLR 事件模型的改进，旨在确保事件能够以适合 XAML 描述对象树的方式进行处理。假设你有一个名为 `WPFRoutedEvents` 的新 WPF 应用程序项目。现在，通过添加以下定义了复杂内容的 `<Button>` 控件，更新初始窗口的 XAML 描述：

```
<Button Name="btnClickMe" Height="75" Width = "250"
        Click ="btnClickMe_Clicked">
    <StackPanel Orientation ="Horizontal">
        <Label Height="50" FontSize ="20">花哨按钮！</Label>
        <Canvas Height ="50" Width ="100" >
        <Ellipse Name = "outerEllipse" Fill ="Green" Height ="25"
                 Width ="50" Cursor="Hand" Canvas.Left="25" Canvas.
```



```xml
Top="12"/>     <Ellipse Name = "innerEllipse" Fill ="Yellow" Height = "15" Width ="36"              Canvas.Top="17" Canvas.Left="32"/>     </Canvas>   </StackPanel> </Button>
```

请注意，在 `<Button>` 的起始定义中，你通过指定事件触发时要调用的方法名称来处理了 `Click` 事件。`Click` 事件与 `RoutedEventHandler` 委托配合使用，该委托需要一个事件处理程序，该处理程序将 `object` 作为第一个参数，将 `System.Windows.RoutedEventArgs` 作为第二个参数。按如下方式实现此处理程序：

```csharp
public void btnClickMe_Clicked(object sender, RoutedEventArgs e) {
  // 点击按钮时执行某些操作。
  MessageBox.Show("点击了按钮");
}
```

如果你运行应用程序，无论点击按钮内容的哪个部分（绿色的 `Ellipse`、黄色的 `Ellipse`、`Label` 或 `Button` 的表面），都会看到此消息框显示。这是一件好事。想象一下，如果你必须为这些子元素中的每一个都处理一个 `Click` 事件，WPF 事件处理将会变得多么繁琐。不仅为 `Button` 的每个方面创建单独的事件处理程序需要耗费大量精力，而且最终还会导致代码难以维护。

值得庆幸的是，WPF 的*路由事件*负责确保无论点击按钮的哪个部分，都会自动调用你的单个 `Click` 事件处理程序。简而言之，路由事件模型会自动将事件在对象树中向上（或向下）传播，以寻找合适的处理程序。

具体来说，路由事件可以利用三种*路由策略*。如果事件从起源点向上移动到对象树中的其他定义范围，则该事件被称为*冒泡事件*。相反，如果事件从最外层的元素（例如，一个 `Window`）向下移动到起源点，则该事件被称为*隧道事件*。最后，如果事件被引发并仅由发起元素处理（这可以描述为普通的 CLR 事件），则被称为*直接事件*。

## 路由冒泡事件的作用

在当前示例中，如果用户点击内部的黄色椭圆，`Click` 事件会冒泡到下一级范围（`Canvas`），然后到 `StackPanel`，最后到达处理 `Click` 事件处理程序的 `Button`。类似地，如果用户点击 `Label`，事件会冒泡到 `StackPanel`，然后最终到达 `Button` 元素。

鉴于这种冒泡路由事件模式，你无需担心为复合控件的所有成员注册特定的 `Click` 事件处理程序。但是，如果你想为同一对象树中的多个元素执行自定义的点击逻辑，也是可以的。

举例来说，假设你需要以独特的方式处理 `outerEllipse` 控件的点击。首先，为此子元素处理 `MouseDown` 事件（图形化渲染的类型，如 `Ellipse`，不支持 `Click` 事件；但是，它们可以通过 `MouseDown`、`MouseUp` 等来监控鼠标按钮活动）。

```xml
<Button Name="btnClickMe" Height="75" Width = "250"
        Click ="btnClickMe_Clicked">
  <StackPanel Orientation ="Horizontal">
    <Label Height="50" FontSize ="20">花哨按钮！</Label>
    <Canvas Height ="50" Width ="100" >
    <Ellipse Name = "outerEllipse" Fill ="Green"
             Height ="25" MouseDown ="outerEllipse_MouseDown"
             Width ="50" Cursor="Hand" Canvas.Left="25" Canvas.Top="12"/>
    <Ellipse Name = "innerEllipse" Fill ="Yellow" Height = "15" Width ="36"
             Canvas.Top="17" Canvas.Left="32"/>
    </Canvas>
  </StackPanel>
</Button>
```

然后实现一个适当的事件处理程序，为了说明目的，该处理程序将简单地更改主窗口的 `Title` 属性，如下所示：

```csharp
public void outerEllipse_MouseDown(object sender, MouseButtonEventArgs e) {
  // 更改窗口标题。
  this.Title = "你点击了外部椭圆！";
}
```

这样，你现在可以根据最终用户点击的位置（归结为外部椭圆和按钮范围内的其他所有位置）采取不同的操作。

![图片](img/image01664.jpeg)

**注意**  路由冒泡事件总是从起源点移动到*下一个定义范围*。因此，在此示例中，如果你点击 `innerEllipse` 对象，事件将冒泡到 `Canvas`，*而不是* `outerEllipse`，因为它们都是 `Canvas` 范围内的 `Ellipse` 类型。

## 继续或停止冒泡

目前，如果用户点击 `outerEllipse` 对象，它将触发为此 `Ellipse` 对象注册的 `MouseDown` 事件处理程序，此时事件会冒泡到按钮的 `Click` 事件。如果你想通知 WPF 停止在对象树中向上冒泡，可以将 `EventArgs` 参数的 `Handled` 属性设置为 `true`，如下所示：

```csharp
public void outerEllipse_MouseDown(object sender, MouseButtonEventArgs e) {
  // 更改窗口标题。
  this.Title = "你点击了外部椭圆！";

  // 停止冒泡！
  e.Handled = true;
}
```

在这种情况下，你会发现窗口的标题被更改了，但不会看到由 `Button` 的 `Click` 事件处理程序显示的 `MessageBox`。简而言之，路由冒泡事件使得一组复杂的内容既可以作为一个单一的逻辑元素（例如，一个 `Button`）来操作，也可以作为离散的项目（例如，`Button` 内的一个 `Ellipse`）来操作。

## 路由隧道事件的作用

严格来说，路由事件本质上可以是*冒泡*（如上所述）或*隧道*。隧道事件（所有都以 `Preview` 前缀开头——例如，`PreviewMouseDown`）从最顶层的元素向下深入到对象树的内部范围。总的来说，WPF 基类库中的每个冒泡事件都与一个相关的隧道事件配对，该隧道事件在冒泡事件*之前*触发。例如，在冒泡 `MouseDown` 事件触发之前，隧道 `PreviewMouseDown` 事件会首先触发。

处理隧道事件看起来就像处理任何其他事件一样；只需在 XAML 中分配事件处理程序名称（或者，如果需要，在代码文件中使用相应的 C# 事件处理语法）并在代码文件中实现该处理程序。为了说明隧道事件和冒泡事件的相互作用，首先处理 `outerEllipse` 对象的 `PreviewMouseDown` 事件，如下所示：

```xml
<Ellipse Name = "outerEllipse" Fill ="Green" Height ="25"
         MouseDown ="outerEllipse_MouseDown"
         PreviewMouseDown ="outerEllipse_PreviewMouseDown"
         Width ="50" Cursor="Hand" Canvas.Left="25" Canvas.Top="12"/>
```

接下来，通过更新每个事件处理程序（针对所有对象），使用传入的事件 `args` 对象将当前事件的相关数据追加到一个名为 `mouseActivity` 的 `string` 成员变量中，来改造当前的 C# 类定义。这将使你能够观察到后台触发的事件流。

```csharp
public partial class MainWindow : Window {
  string _mouseActivity = string.Empty;
  public MainWindow()
  {
    InitializeComponent();
  }

  public void btnClickMe_Clicked(object sender, RoutedEventArgs e)
  {
    AddEventInfo(sender, e);
    MessageBox.Show(_mouseActivity, "你的事件信息");

    // 为下一轮清除字符串。
    _mouseActivity = "";
  }

  private void AddEventInfo(object sender, RoutedEventArgs e)
  {
    _mouseActivity += string.Format(
      "{0} 发送了一个 {1} 事件，名为 {2}。\n", sender,
      e.RoutedEvent.RoutingStrategy,
      e.
```


```csharp
RoutedEvent.Name);
}
private void outerEllipse_MouseDown(object sender, MouseButtonEventArgs e)
{
    AddEventInfo(sender, e);
}
private void outerEllipse_PreviewMouseDown(object sender, MouseButtonEventArgs e)
{
    AddEventInfo(sender, e);
}
```

请注意，你并没有在任何事件处理程序中阻止事件的冒泡。如果运行此应用程序，你会看到根据点击按钮的位置显示不同的消息框。图 27-22 展示了点击外部 `Ellipse` 对象的结果。

![9781484213339_Fig27-22.jpg](img/image01924.jpeg)

图 27-22. 先隧道，后冒泡

那么，为什么 WPF 事件通常成对出现（一个隧道事件和一个冒泡事件）？答案是，通过预览事件，你可以在冒泡事件触发之前执行任何特殊逻辑（数据验证、禁用冒泡操作等）。例如，假设你有一个只应包含数字数据的 `TextBox`。你可以处理 `PreviewKeyDown` 事件，如果发现用户输入了非数字数据，可以通过将 `Handled` 属性设置为 `true` 来取消冒泡事件。

正如你所料，当构建包含自定义事件的自定义控件时，你可以将事件设计为在 XAML 元素树中冒泡（或隧道）。就本章而言，我不会探讨如何构建自定义路由事件（不过，这个过程与构建自定义依赖属性并无太大区别）。如果你感兴趣，可以查阅 .NET Framework 4.5 SDK 文档中的“路由事件概述”主题。其中包含许多教程，可以帮助你入门。

![Image](img/image01664.jpeg) **源代码**  `WPFRoutedEvents` 项目包含在 `Chapter27` 子目录中。

## 深入探讨 WPF API 和控件

本章的剩余部分将让你有机会使用 Visual Studio 构建一个全新的 WPF 应用程序。目标是创建一个包含 `TabControl` 小部件的用户界面，该小部件包含一组选项卡。每个选项卡将展示一些你可能希望在软件项目中使用的新的 WPF 控件和有趣的 API。在此过程中，你还将了解 Visual Studio WPF 设计器的其他功能。

### 使用 TabControl

首先，创建一个名为 `WpfControlsAndAPIs` 的新 WPF 应用程序。如前所述，你的初始窗口将包含一个带有四个不同选项卡的 `TabControl`，每个选项卡展示一组相关的控件和/或 WPF API。在 Visual Studio 工具箱中找到 `TabControl` 控件，将其拖放到设计器上，调整组件大小以占据显示区域的大部分，并将此 UI 元素重命名为 `myTabSystem`。

你会注意到，系统会自动提供两个选项卡项。要添加其他选项卡，只需右键单击“文档大纲”窗口中的 `TabControl` 节点，然后选择“添加 `TabItem`”菜单选项（你也可以右键单击设计器上的 `TabControl` 来激活相同的菜单选项）。使用任一方法再添加两个选项卡（图 27-23 展示了设计器方法）。

![9781484213339_Fig27-23.jpg](img/image01925.jpeg)

图 27-23. 可视化添加 `TabItems`

现在，选择每个 `TabItem` 控件（在设计器上或通过“文档大纲”窗口），并将每个选项卡的 `Header` 属性分别更改为 `Ink API`、`Documents`、`Data Binding` 和 `DataGrid`。此时，你的窗口设计器应类似于图 27-24 所示。

![9781484213339_Fig27-24.jpg](img/image01926.jpeg)

图 27-24. 选项卡系统的初始布局

现在再次单击每个选项卡，并使用“属性”窗口为每个选项卡指定一个唯一的、合适的名称。

请注意，当你选择某个选项卡进行编辑时，该选项卡将成为活动选项卡，你可以通过从工具箱窗口拖放控件来设计该选项卡。在开始设计每个选项卡之前，先查看一下 IDE 为你生成的 XAML。你应该会看到类似于以下的标记（你的标记可能因设置的属性而异）：

```xml
<TabControl x:Name="myTabControl" HorizontalAlignment="Left" Height="280"
            Margin="10,10,0,0" VerticalAlignment="Top" Width="489">
    <TabItem Header="Ink API">
        <Grid Background="#FFE5E5E5"/>
    </TabItem>
    <TabItem Header="Documents">
        <Grid Background="#FFE5E5E5"/>
    </TabItem>
    <TabItem Header="Data Binding" HorizontalAlignment="Left" Height="20"
             VerticalAlignment="Top" Width="95" Margin="-2,-2,-36,0">
        <Grid Background="#FFE5E5E5"/>
    </TabItem>
    <TabItem Header="DataGrid" HorizontalAlignment="Left" Height="20"
             VerticalAlignment="Top" Width="74" Margin="-2,-2,-15,0">
        <Grid Background="#FFE5E5E5"/>
    </TabItem>
</TabControl>
```

现在你已经定义了核心的 `TabControl`，可以逐个选项卡地处理细节，并在此过程中了解 WPF API 的更多功能。

### 构建 Ink API 选项卡

第一个选项卡展示了 WPF 数字 Ink API 的整体作用，它允许你轻松地将绘图功能集成到程序中。当然，应用程序不一定非得是绘图应用程序；你可以将此 API 用于各种目的，包括在平板电脑上使用触控笔捕获手写输入。

首先，在“文档大纲”区域中找到代表 Ink API 选项卡的节点并展开它。你应该会看到此 `TabItem` 的默认布局管理器是 `<Grid>`。右键单击它并将其更改为 `StackPanel`（参见图 27-25）。

![9781484213339_Fig27-25.jpg](img/image01927.jpeg)

图 27-25. 更改第一个选项卡项的布局管理器

#### 设计 ToolBar

确保“文档大纲”编辑器中当前选中的节点是 `StackPanel`，然后插入一个名为 `inkToolbar` 的新 `ToolBar` 控件。接下来，选择 `inkToolbar` 进行编辑，并将 `Toolbar` 控件的 `Height` 设置为 `60`（当前的 `Width` 值应该没问题）。现在，找到“属性”窗口的“公共”部分，并单击 `Items`（`Collection`）属性的椭圆按钮（参见图 27-26）。

![9781484213339_Fig27-26.jpg](img/image01928.jpeg)

图 27-26. 从此处开始向 `ToolBar` 填充项

单击此按钮后，会弹出一个对话框，允许你选择要添加到 `ToolBar` 的控件。单击对话框底部中央的下拉列表框，然后添加三个 `RadioButton` 控件。你可以使用此对话框的内置属性编辑器，将每个 `RadioButton` 的 `Height` 设置为 `50`，`Width` 设置为 `100`（同样，你可以在“布局”区域中找到这些属性）。此外，将每个 `RadioButton` 的 `Content` 属性（位于“公共”区域）分别设置为 `Ink Mode!`、`Erase Mode!` 和 `Select Mode!`（参见图 27-27）。

![9781484213339_Fig27-27.jpg](img/image01929.jpeg)

图 27-27. 配置每个 `RadioButton`

添加完三个 `RadioButton` 控件后，使用项编辑器的下拉列表添加一个 `Separator` 控件。现在，你需要添加下拉列表中列出的最后一个 `ComboBox`（而不是 `ComboBoxItem`）控件。当你需要使用“项”对话框插入非标准控件时，只需从下拉列表中选择 `<other type>` 选项。这将打开“选择对象”编辑器，你可以在其中输入所需控件的名称。


确保选中“显示所有程序集”选项，然后搜索你感兴趣的控件（参见图 27-28）。

![9781484213339_Fig27-28.jpg](img/image01930.jpeg)

图 27-28. 使用“选择对象”编辑器向工具栏添加唯一项

将`ComboBox`的`Width`属性设置为`100`，并使用`Items`（`Collection`）属性（同样在属性编辑器的“公共”部分）向`ComboBox`添加三个`ComboBoxItem`对象。将每个`ComboBoxItem`的`Content`属性设置为字符串`Red`、`Green`和`Blue`。

完成此操作后，关闭编辑器返回窗口设计器。本节的最后一项任务是使用`Name`属性为新项分配变量名。将三个`RadioButton`控件分别命名为`inkRadio`、`selectRadio`和`eraseRadio`。同时，将`ComboBox`控件命名为`comboColors`。完成所有操作后，第一个`TabItem`控件的 XAML 应类似于以下内容（你可能需要调整宽度和高度）：

```
<TabItem Header="Ink API">
  <StackPanel Background="#FFE5E5E5">
    <ToolBar x:Name="inkToolbar" HorizontalAlignment="Left" Width="479" Height="60">
      <RadioButton x:Name="inkRadio" Content="Ink Mode!" Height="50" Width="100"/>
      <RadioButton x:Name="selectRadio" Content="Erase Mode!" Height="50" Width="100"/>
      <RadioButton x:Name="eraseRadio" Content="Select Mode!" Height="50" Width="100"/>
      <Separator/>
      <ComboBox x:Name="comboColors" Width="100">
        <ComboBoxItem Content="Red"/>
        <ComboBoxItem Content="Green"/>
        <ComboBoxItem Content="Blue"/>
      </ComboBox>
    </ToolBar>
  </StackPanel>
</TabItem>
```

![Image](img/image01664.jpeg) **注意** 在使用 IDE 构建工具栏时，你可能会想，如果可以直接手动编辑 XAML，任务会快多少。如果你习惯直接输入标记，当然可以这样做。不过，我鼓励你花时间熟悉 Visual Studio WPF 属性编辑器。正如你将看到的，该编辑器公开了许多高级功能。

## RadioButton 控件

在此示例中，你需要这三个`RadioButton`控件互斥。在其他 GUI 框架中，要确保一组相关控件（如单选按钮）互斥，需要将它们放在同一个组框中。在 WPF 中则无需如此。相反，你可以简单地将它们全部分配给同一个*组名*。这很有用，因为相关项不需要物理上集中在同一区域，而是可以位于窗口的任何位置。

为此，在设计器中选择每个`RadioButton`（可以使用 Shift+单击操作选择全部三个），然后将`GroupName`属性（位于属性窗口的“公共属性”区域）设置为`InkMode`。

当`RadioButton`控件未放置在父面板控件中时，其 UI 将与`Button`控件完全相同！但是，与`Button`不同，`RadioButton`类包含一个`IsChecked`属性，当最终用户单击 UI 元素时，该属性会在`true`和`false`之间切换。此外，`RadioButton`提供了两个事件（`Checked`和`Unchecked`），你可以使用它们来拦截此状态更改。

要将`RadioButton`控件配置为看起来像典型的单选按钮，请在设计器中使用 Shift+单击操作选择每个控件，然后右键单击所选内容并选择“分组到边框”菜单选项（参见图 27-29）。

![9781484213339_Fig27-29.jpg](img/image01931.jpeg)

图 27-29. 在边框控件中对项进行分组

此时，你可以按 F5 键测试程序。

你现在应该看到三个互斥的单选按钮和一个包含三个选项的组合框（参见图 27-30）。

![9781484213339_Fig27-30.jpg](img/image01932.jpeg)

图 27-30. 完成的工具栏系统

## 处理 Ink API 选项卡的事件

Ink API 选项卡的下一步是处理每个`RadioButton`控件的`Click`事件。正如你在本书的其他 WPF 项目中所做的那样，只需选择 Visual Studio 属性编辑器的闪电按钮即可输入事件处理程序的名称。使用此方法，将每个按钮的`Click`事件路由到同一个处理程序，命名为`RadioButtonClicked`。处理完所有三个`Click`事件后，使用名为`ColorChanged`的处理程序处理`ComboBox`的`SelectionChanged`事件。完成后，你应该得到以下 C#代码：

```
public partial class MainWindow : Window
{
  public MainWindow()
  {
    this.InitializeComponent();

    // Insert code required on object creation below this point.
  }
  private void RadioButtonClicked(object sender, RoutedEventArgs e)
  {
    // TODO: Add event handler implementation here.
  }

  private void ColorChanged(object sender, SelectionChangedEventArgs e)
  {
    // TODO: Add event handler implementation here.
  }
}
```

你将在后续步骤中实现这些处理程序，因此暂时将它们留空。

## InkCanvas 控件

要完成此选项卡的 UI，你需要将一个`InkCanvas`控件放入`StackPanel`中，使其位于刚创建的`Toolbar`下方。不幸的是，Visual Studio 工具箱默认*不会*显示所有可能的 WPF 组件。虽然你可以直接输入必要的 XAML，但你应该知道，你确实可以更新工具箱中显示的项。

为此，右键单击工具箱区域中的任意位置，然后选择“选择项”菜单选项。稍等片刻后，你将看到可以添加到工具箱的组件列表。对于你的目的，你需要添加`InkCanvas`控件（参见图 27-31）。

![9781484213339_Fig27-31.jpg](img/image01933.jpeg)

图 27-31. 向 Visual Studio 工具箱添加新组件

在文档大纲编辑器中选择`tabInk`对象的`StackPanel`，然后添加一个名为`myInkCanvas`的`InkCanvas`。调整此新控件的大小，使其占据选项卡区域的大部分。此外，你可以选择使用画笔编辑器为`InkCanvas`设置独特的背景色（你将在下一章中详细了解画笔编辑器）。完成此操作后，按 F5 键运行程序。你将看到，当你单击并拖动鼠标左键时，画布已经能够绘制数据（参见图 27-32）。

![9781484213339_Fig27-32.jpg](img/image01934.jpeg)

图 27-32. `InkCanvas`的实际效果

`InkCanvas`不仅能绘制鼠标（或触控笔）笔划，还支持多种独特的编辑模式，这些模式由`EditingMode`属性控制。你可以将`EditingMode`属性设置为`InkCanvasEditingMode`枚举中的任何值。在此示例中，你感兴趣的是`Ink`模式（这是你刚刚看到的默认选项）、`Select`模式（允许用户用鼠标选择一个区域以移动或调整大小）以及`EraseByStoke`模式（将删除之前的鼠标笔划）。

![Image](img/image01664.jpeg) **注意** *笔划*是在单次鼠标按下/鼠标释放操作期间进行的渲染。`InkCanvas`将所有笔划存储在`StrokeCollection`对象中，你可以使用`Strokes`属性访问该对象。



# 更新 `RadioButtonClicked()` 处理程序

使用以下逻辑更新 `RadioButtonClicked()` 处理程序，该逻辑根据选中的 `RadioButton` 将 `InkCanvas` 置于正确的模式：

```csharp
private void RadioButtonClicked(object sender,RoutedEventArgs e) {
  // 根据发送事件的按钮，将 InkCanvas 置于独特的操作模式。
  switch((sender as RadioButton)?.Content.ToString())
  {
    // 这些字符串必须与每个 RadioButton 的 Content 值相同。
    case "Ink Mode!":
      this.myInkCanvas.EditingMode = InkCanvasEditingMode.Ink;
    break;

    case "Erase Mode!":
      this.myInkCanvas.EditingMode = InkCanvasEditingMode.EraseByStroke;
    break;

    case "Select Mode!":
      this.myInkCanvas.EditingMode = InkCanvasEditingMode.Select;
    break;
  }
}
```

此外，在窗口的构造函数中将模式默认设置为 `Ink`。同时，为 `ComboBox` 设置一个默认选项（关于此控件的更多细节将在下一节介绍），如下所示：

```csharp
public MainWindow() {
  this.InitializeComponent();

  // 默认处于 Ink 模式。
  this.myInkCanvas.EditingMode = InkCanvasEditingMode.Ink;
  this.inkRadio.IsChecked = true;
  this.comboColors.SelectedIndex = 0;
}
```

现在按 `F5` 再次运行程序。进入 `Ink` 模式并绘制一些数据。接着，进入 `Erase` 模式并移除之前输入的鼠标笔划（你会注意到鼠标图标自动看起来像一块橡皮擦）。最后，进入 `Select` 模式，使用鼠标作为套索选择一些笔划。

圈选项目后，你可以在画布上移动它并调整其尺寸。图 27-33 展示了你的编辑模式在运行中的效果。

![9781484213339_Fig27-33.jpg](img/image01935.jpeg)

图 27-33. 运行中的 `InkCanvas`，带有编辑模式！

# ComboBox 控件

在填充 `ComboBox` 控件（或 `ListBox`）后，你有三种方法来确定选中的项目。首先，如果你想找到选中项目的数值索引，可以使用 `SelectedIndex` 属性（该属性从零开始；值为 `-1` 表示未选中）。其次，如果你想获取列表中已被选中的对象，`SelectedItem` 属性可以满足需求。第三，`SelectedValue` 允许你获取选中对象的值（通常通过调用 `ToString()` 获得）。

你需要为此选项卡添加最后一段代码，以更改在 `InkCanvas` 上输入的笔划颜色。`InkCanvas` 的 `DefaultDrawingAttributes` 属性返回一个 `DrawingAttributes` 对象，该对象允许你配置笔尖的多个方面，包括其大小和颜色（以及其他设置）。使用 `ColorChanged()` 方法的以下实现更新你的 C# 代码：

```csharp
private void ColorChanged(object sender, SelectionChangedEventArgs e) {
  // 获取组合框中选中的值。
  string colorToUse =
    (this.comboColors.SelectedItem as ComboBoxItem)?.Content.ToString();

  // 更改用于渲染笔划的颜色。
  this.myInkCanvas.DefaultDrawingAttributes.Color =
    (Color)ColorConverter.ConvertFromString(colorToUse);
}
```

现在回想一下，`ComboBox` 包含一个 `ComboBoxItems` 集合。如果你查看生成的 XAML，会看到以下定义：

```xml
<ComboBox x:Name="comboColors" Width="100" SelectionChanged="ColorChanged">
  <ComboBoxItem Content="Red"/>
  <ComboBoxItem Content="Green"/>
  <ComboBoxItem Content="Blue"/>
</ComboBox>
```

当你调用 `SelectedItem` 时，会获取选中的 `ComboBoxItem`，它被存储为一个通用的 `Object`。将 `Object` 转换为 `ComboBoxItem` 后，你提取出 `Content` 的值，该值将是字符串 `Red`、`Green` 或 `Blue`。然后使用方便的 `ColorConverter` 工具类将此 `string` 转换为 `Color` 对象。现在再次运行程序。你应该能够在渲染图像时切换颜色。

请注意，`ComboBox` 和 `ListBox` 控件也可以包含复杂内容，而不仅仅是文本数据列表。你可以通过打开窗口的 XAML 编辑器并更改 `ComboBox` 的定义来了解一些可能的功能，使其包含一组 `<StackPanel>` 元素，每个元素包含一个 `<Ellipse>` 和一个 `<Label>`（注意 `ComboBox` 的 `Width` 为 `200`）。

```xml
<ComboBox x:Name="comboColors" Width="200" SelectionChanged="ColorChanged">
  <StackPanel Orientation ="Horizontal" Tag="Red">
    <Ellipse Fill ="Red" Height ="50" Width ="50"/>
    <Label FontSize ="20" HorizontalAlignment="Center"
           VerticalAlignment="Center" Content="Red"/>
  </StackPanel>

  <StackPanel Orientation ="Horizontal" Tag="Green">
    <Ellipse Fill ="Green" Height ="50" Width ="50"/>
    <Label FontSize ="20" HorizontalAlignment="Center"
           VerticalAlignment="Center" Content="Green"/>
  </StackPanel>

  <StackPanel Orientation ="Horizontal" Tag="Blue">
    <Ellipse Fill ="Blue" Height ="50" Width ="50"/>
    <Label FontSize ="20" HorizontalAlignment="Center"
           VerticalAlignment="Center" Content="Blue"/>
  </StackPanel>
</ComboBox>
```

请注意，每个 `StackPanel` 都为其 `Tag` 属性分配了一个值，这是一种简单、快速且方便的方法来发现用户选中了哪一组项目（有更好的方法，但目前这样就可以了）。通过此调整，你需要更改 `ColorChanged()` 方法的实现，如下所示：

```csharp
private void ColorChanged(object sender, SelectionChangedEventArgs e) {
  // 获取选中 StackPanel 的 Tag。
  string colorToUse = (this.comboColors.SelectedItem
      as StackPanel).Tag.ToString();
  ...
}
```

现在再次运行程序，并留意你独特的 `ComboBox`（参见图 27-34）。

![9781484213339_Fig27-34.jpg](img/image01936.jpeg)

图 27-34. 得益于 WPF 内容模型的自定义 `ComboBox`

# 保存、加载和清除 InkCanvas 数据

此选项卡的最后一部分将使你能够保存和加载画布数据，以及清除所有内容。在本书的这一阶段，你可能对设计 UI 感到更得心应手了，因此说明将简短明了。

首先将 `System.IO` 和 `System.Windows.Ink` 命名空间导入到你的代码文件中。现在向你的 `ToolBar` 添加三个名为 `btnSave`、`btnLoad` 和 `btnClear` 的 `Button` 控件。接下来，处理每个控件的 `Click` 事件，然后实现处理程序，如下所示：

```csharp
private void SaveData(object sender, RoutedEventArgs e) {
  // 将 InkCanvas 上的所有数据保存到本地文件。
  using (FileStream fs = new FileStream("StrokeData.bin", FileMode.Create))
  {
    this.myInkCanvas.Strokes.Save(fs);
    fs.Close();
  }
}

private void LoadData(object sender, RoutedEventArgs e) {
  // 从文件填充 StrokeCollection。
  using(FileStream fs = new FileStream("StrokeData.bin",
    FileMode.Open, FileAccess.Read))
  {
    StrokeCollection strokes = new StrokeCollection(fs);
    this.myInkCanvas.Strokes = strokes;
  }
}

private void Clear(object sender, RoutedEventArgs e) {
  // 清除所有笔划。
  this.myInkCanvas.Strokes.Clear();
}
```

你现在应该能够将数据保存到文件、从文件加载数据以及清除 `InkCanvas` 上的所有数据。这结束了 `TabControl` 的第一个选项卡，也结束了我对 WPF 数字墨迹 API 的探讨。可以肯定的是，关于这项技术还有更多内容可讲；但是，如果你对此感兴趣，你现在应该处于一个很好的位置来进一步深入研究这个主题。接下来，你将学习如何使用 WPF 文档 API。

# 文档 API 简介

WPF 附带了许多控件，允许你捕获或显示简单的文本数据片段，包括 `Label`、`TextBox`、`TextBlock` 和 `PasswordBox`。



# WPF Documents API 概述

这些控件非常有用，但某些 WPF 应用程序需要使用复杂、高度格式化的文本数据，类似于在 Adobe PDF 文件中可能找到的内容。WPF 的 Documents API 提供了此类功能；然而，它使用的是 XML Paper Specification (XPS) 格式，而非 PDF 文件格式。

你可以利用 `System.Windows.Documents` 命名空间中的多个类，通过 Documents API 构建一个可直接打印的文档。在这里，你将找到许多表示丰富 XPS 文档片段的类型，例如 `List`、`Paragraph`、`Section`、`Table`、`LineBreak`、`Figure`、`Floater` 和 `Span`。

## 块级元素和内联元素

从形式上讲，添加到 XPS 文档中的项目属于两大类之一：*块级元素*和*内联元素*。第一类，块级元素，由扩展 `System.Windows.Documents.Block` 基类的类组成。块级元素的示例包括 `List`、`Paragraph`、`BlockUIContainer`、`Section` 和 `Table`。你使用此类别中的类来将其他内容分组（例如，包含段落数据的列表，以及包含用于不同文本格式的子段落的段落）。

第二类，内联元素，由扩展 `System.Windows.Documents.Inline` 基类的类组成。你将内联元素嵌套在另一个块级元素中（或者可能嵌套在块级元素内的另一个内联元素中）。一些常见的内联元素包括 `Run`、`Span`、`LineBreak`、`Figure` 和 `Floater`。

这些类的名称与你在使用专业编辑器构建富文档时可能遇到的名称相同。与任何其他 WPF 控件一样，你可以通过 XAML 或代码配置这些类。因此，你可以声明一个空的 `<Paragraph>` 元素，在运行时填充它（你将在本示例中了解如何执行此类任务），或者定义一个包含静态文本的已填充的 `<Paragraph>` 元素。

## 文档布局管理器

你可能认为可以直接将内联元素和块级元素放入面板容器（例如 `Grid`）中；但是，你需要将它们包装在 `<FlowDocument>` 元素或 `<FixedDocument>` 元素中。

当你希望让最终用户更改数据在计算机屏幕上的呈现方式时，最好将项目放入 `FlowDocument` 中。用户可以通过缩放文本或更改数据的呈现方式（例如，单个长页面或双列布局）来实现这一点。对于真正的打印就绪（所见即所得）、不可更改的文档数据，最好使用 `FixedDocument`。

在本示例中，你只需关注 `FlowDocument` 容器。在将内联元素和块级元素插入到 `FlowDocument` 后，`FlowDocument` 对象会被放置到四个专门的 XPS 感知布局管理器之一中，如表 27-4 所列。

表 27-4. XPS 控件布局管理器

| 面板控件 | 用途 |
| --- | --- |
| `FlowDocumentReader` | 显示 `FlowDocument` 中的数据，并支持以各种形式进行缩放、搜索和内容布局。 |
| `FlowDocumentScrollViewer` | 显示 `FlowDocument` 中的数据；但是，数据以带有滚动条的单个文档形式呈现。此容器不支持缩放、搜索或替代布局模式。 |
| `RichTextBox` | 显示 `FlowDocument` 中的数据，并支持用户编辑。 |
| `FlowDocumentPageViewer` | 逐页显示文档，一次一页。数据也可以缩放，但不能搜索。 |

显示 `FlowDocument` 功能最丰富的方式是将其包装在 `FlowDocumentReader` 管理器中。执行此操作后，用户可以使用提供的 UI 更改布局、在文档中搜索单词以及缩放数据。此容器（以及 `FlowDocumentScrollViewer` 和 `FlowDocumentPageViewer`）的一个限制是，用它显示的内容是只读的。

但是，如果你确实希望允许最终用户向 `FlowDocument` 输入新信息，则可以将其包装在 `RichTextBox` 控件中。

## 构建 Documents 选项卡

单击 `TabItem` 的 Documents 选项卡，并使用设计器打开此控件进行编辑。你应该已经有一个默认的 `<Grid>` 控件作为 `TabItem` 控件的直接子元素；但是，在此处使用 Document Outline 窗口将其更改为 `StackPanel`。此选项卡将用于显示一个 `FlowDocument`，该文档允许用户高亮显示选中的文本，以及使用 Sticky Notes API 添加注释。

首先定义以下 `ToolBar` 控件，它包含三个简单（且未命名！）的 `Button` 控件。稍后你将向这些控件绑定一些新命令，因此无需在代码中引用它们（可以直接输入 XAML，或者如果你愿意，也可以使用 IDE）。

```xml
<TabItem x:Name="tabDocuments" Header="Documents" VerticalAlignment="Bottom" 
         Height="20">
  <StackPanel>
    <ToolBar>
      <Button BorderBrush="Green" Content="添加便签"/>
      <Button BorderBrush="Green" Content="删除便签"/>
      <Button BorderBrush="Green" Content="高亮文本"/>
    </ToolBar>
  </StackPanel>
</TabItem>
```

如果你愿意，可以更新 Visual Studio 的工具箱以包含 `FlowDocumentReader` 控件（使用与添加 `InkCanvas` 时相同的技术），或者使用 XAML 编辑器手动更新当前的 `TabItem`。

无论采用哪种方式，都将 `FlowDocumentReader` 添加到 `StackPanel` 中，将其重命名为 `myDocumentReader`，并将其拉伸以覆盖 `StackPanel` 的表面。在此新组件中，添加一个空的 `<FlowDocument>`。

```xml
<FlowDocumentReader x:Name="myDocumentReader" Height="269.4">
  <FlowDocument/>
</FlowDocumentReader>
```

此时，你可以将文档类（例如 `List`、`Paragraph`、`Section`、`Table`、`LineBreak`、`Figure`、`Floater` 和 `Span`）添加到 `<FlowDocument>` 元素中。以下是配置 `FlowDocument` 的一种可能方式：

```xml
<FlowDocumentReader x:Name="myDocumentReader" Height="269.4">
  <FlowDocument>
    <Section Foreground = "Yellow" Background = "Black">
      <Paragraph FontSize = "20">
        以下是关于 WPF Documents API 的一些有趣事实！
      </Paragraph>
    </Section>
  <List/>
  <Paragraph/>
</FlowDocument>
</FlowDocumentReader>
```

如果现在运行程序（按 F5 键），你应该已经能够缩放文档（使用右下角的滑块）、搜索关键字（使用左下角的搜索编辑器）以及以三种方式之一显示数据（使用布局按钮）。

在进入下一步之前，你可能希望编辑 XAML 以使用不同的 `FlowDocument` 容器，例如 `FlowDocumentScrollViewer` 或 `RichTextBox`，而不是 `FlowDocumentReader`。完成此操作后，再次运行应用程序，并注意文档数据处理方式的不同。完成此任务后，请务必回滚到 `FlowDocumentReader` 类型。

## 使用代码填充 FlowDocument

现在，让我们在代码中构建 `List` 块和剩余的 `Paragraph` 块。这很重要，因为你可能需要根据用户输入、外部文件、数据库信息等来填充 `FlowDocument`。在执行此操作之前，请使用 XAML 编辑器为 `List` 和 `Paragraph` 元素指定适当的名称，以便你可以在代码中访问它们。

```xml
<List x:Name="listOfFunFacts"/>
<Paragraph x:Name="paraBodyText"/>
```

在你的代码文件中，定义一个名为 `PopulateDocument()` 的新私有方法。此方法首先向 `List` 添加一组新的 `ListItem`，每个 `ListItem` 都包含一个带有单个 `Run` 的 `Paragraph`。此外，你的辅助方法使用三个独立的 `Run` 对象动态构建一个格式化的段落，如下例所示：

```csharp
private void PopulateDocument() 
{
  // 向 List 项添加一些数据。
  this.listOfFunFacts.FontSize = 14;
  this.listOfFunFacts.
```



`MarkerStyle = TextMarkerStyle.Circle;`  
`this.listOfFunFacts.ListItems.Add(new ListItem( new Paragraph(new Run("固定文档适用于所见即所得的打印就绪文档！"))));`  
`this.listOfFunFacts.ListItems.Add(new ListItem( new Paragraph(new Run("API 支持表格和内嵌图形！"))));`  
`this.listOfFunFacts.ListItems.Add(new ListItem( new Paragraph(new Run("流文档是只读的！"))));`  
`this.listOfFunFacts.ListItems.Add(new ListItem(new Paragraph(new Run ("BlockUIContainer 允许你在文档中嵌入 WPF 控件！"))));`  

```csharp
// Now add some data to the Paragraph.
// First part of sentence.
Run prefix = new Run("This paragraph was generated ");

// Middle of paragraph.
Bold b = new Bold();
Run infix = new Run("dynamically");
infix.Foreground = Brushes.Red;
infix.FontSize = 30;
b.Inlines.Add(infix);

// Last part of paragraph.
Run suffix = new Run(" at runtime!");

// Now add each piece to the collection of inline elements
// of the Paragraph.
this.paraBodyText.Inlines.Add(prefix);
this.paraBodyText.Inlines.Add(infix);
this.paraBodyText.Inlines.Add(suffix);
```

请确保从窗口的构造函数中调用此方法。完成此操作后，即可运行应用程序，查看新的动态生成的文档内容，如图 27-35 所示。

![9781484213339_Fig27-35.jpg](img/image01937.jpeg)

图 27-35. 文档阅读器控件

## 启用批注与便签

到目前为止，一切顺利。现在你可以使用 XAML 和 C# 代码构建包含有趣数据的文档；然而，你还需要处理“文档”选项卡工具栏上的三个按钮。WPF 附带了一组专门用于文档 API 的命令。你可以使用这些命令让用户选择文档的一部分进行高亮显示或添加便签批注。最棒的是，你只需几行代码（以及少量标记）即可实现所有这些功能。

文档 API 的命令对象位于 `PresentationFramework.dll` 的 `System.Windows.Annotations` 命名空间中。因此，你需要在 `<Window>` 的起始元素中定义一个自定义 XML 命名空间，以便在 XAML 中使用这些对象（注意标签前缀为 `a`），如下所示：

```xml
<Window ...
  xmlns:a=
  "clr-namespace:System.Windows.Annotations;assembly=PresentationFramework"
  x:Class="WpfControlsAndAPIs.MainWindow"
  x:Name="Window"
  Title="MainWindow"
  Width="856" Height="383" mc:Ignorable="d"
    WindowStartupLocation="CenterScreen" >
...
</Window>
```

现在更新你的三个 `<Button>` 定义，将 `Command` 属性设置为三个提供的批注命令，如下所示：

```xml
<ToolBar>
  <Button BorderBrush="Green" Content="添加便签"
          Command="a:AnnotationService.CreateTextStickyNoteCommand"/>
  <Button BorderBrush="Green" Content="删除便签"
          Command="a:AnnotationService.DeleteStickyNotesCommand"/>
  <Button BorderBrush="Green" Content="高亮文本"
          Command="a:AnnotationService.CreateHighlightCommand"/>
</ToolBar>
```

最后需要做的是为 `FlowDocumentReader` 对象（你将其命名为 `myDocumentReader`）启用批注服务。在你的类中添加另一个名为 `EnableAnnotations()` 的私有方法，并从窗口的构造函数中调用它。然后导入以下命名空间：

```csharp
using System.Windows.Annotations;
using System.Windows.Annotations.Storage;
```

接下来，实现此方法：

```csharp
private void EnableAnnotations()
{
  // 创建与 FlowDocumentReader 配合使用的 AnnotationService 对象。
  AnnotationService anoService = new AnnotationService(myDocumentReader);

  // 创建一个用于保存批注的 MemoryStream。
  MemoryStream anoStream = new MemoryStream();

  // 现在，基于 MemoryStream 创建一个基于 XML 的存储。
  // 你可以使用此对象以编程方式添加、删除或查找批注。
  AnnotationStore store = new XmlStreamStore(anoStream);

  // 启用批注服务。
  anoService.Enable(store);
}
```

`AnnotationService` 类允许给定的文档布局管理器选择加入批注支持。在调用此对象的 `Enable()` 方法之前，你需要为对象提供一个存储批注数据的位置，在本例中是由 `MemoryStream` 对象表示的一块内存。请注意，你使用 `AnnotationStore` 将 `AnnotationService` 对象与 `Stream` 连接起来。

现在，运行你的应用程序。当你选择一些文本时，可以单击“添加便签”按钮并输入一些信息。此外，当你选择一些文本时，可以高亮显示数据（默认颜色为黄色）。最后，你可以通过选择创建的便签并单击“删除便签”按钮来删除它们。图 27-36 显示了一次测试运行。

![9781484213339_Fig27-36.jpg](img/image01938.jpeg)

图 27-36. 便签！

## 保存和加载流文档

让我们通过了解将文档保存到文件和从文件读取文档是多么简单，来结束对文档 API 的探讨。回想一下，除非你将 `FlowDocument` 对象包装在 `RichTextBox` 中，否则最终用户无法编辑文档；但是，部分文档是在运行时动态创建的，因此你可能希望将其保存以备后用。加载 XPS 样式文档的能力在许多 WPF 应用程序中也很有用，因为你可能希望定义一个空白文档并动态加载它。

接下来的代码片段假设你将在“文档”选项卡的工具栏中添加两个新的 `Button`，声明如下（请注意，你没有在标记中处理任何事件）：

```xml
<Button x:Name="btnSaveDoc" HorizontalAlignment="Stretch"
        VerticalAlignment="Stretch" Width="75" Content="保存文档"/>
<Button x:Name="btnLoadDoc" HorizontalAlignment="Stretch"
        VerticalAlignment="Stretch" Width="75" Content="加载文档"/>
```

现在，在窗口的构造函数中，编写以下 lambda 表达式来保存和加载 `FlowDocument` 数据（你需要导入 `System.Windows.Markup` 命名空间以访问 `XamlReader` 和 `XamlWriter` 类）：

```csharp
public MainWindow()
{
  ...
  // 为保存/加载流文档设置一些 Click 处理程序。
  btnSaveDoc.Click += (o, s) =>
  {
    using(FileStream fStream = File.Open(
      "documentData.xaml", FileMode.Create))
    {
      XamlWriter.Save(this.myDocumentReader.Document, fStream);
    }
  };

  btnLoadDoc.Click += (o, s) =>
  {
    using(FileStream fStream = File.Open("documentData.xaml", FileMode.Open))
    {
      try
      {
        FlowDocument doc = XamlReader.Load(fStream) as FlowDocument;
        this.myDocumentReader.Document = doc;
      }
      catch(Exception ex) {MessageBox.Show(ex.Message, "加载文档时出错！");}
    }
  };
}
```

保存文档所需做的就是这些（请注意，你没有保存任何批注；但是，你也可以使用批注服务来实现这一点）。如果你单击“保存”按钮，你将在 `\bin\Debug` 文件夹中看到一个 `*.xaml` 文件。此文件包含你的文档数据。

至此，我们对 WPF 文档 API 的探讨就结束了。可以肯定的是，此 API 的内容远不止你在这里看到的这些；但此时，你已经掌握了相当多的基础知识。为了结束本章，你将了解一些数据绑定主题，并完成当前的应用程序。

## 介绍 WPF 数据绑定模型

控件通常是各种数据绑定操作的目标。简单来说，*数据绑定*是将控件属性连接到可能在应用程序生命周期内发生变化的数据值的行为。这样做可以让用户界面元素显示代码中变量的状态。



# 数据绑定

例如，你可以使用数据绑定来完成以下任务：
- 基于给定对象的布尔属性选中`CheckBox`控件。
- 在`DataGrid`对象中显示来自关系数据库表的数据。
- 将`Label`连接到表示文件夹中文件数量的整数。

当你使用 WPF 内置的数据绑定引擎时，必须注意绑定操作的*源*和*目标*之间的区别。正如你所料，数据绑定操作的源是数据本身（例如，布尔属性或关系数据），而目标（目的地）是使用数据内容的 UI 控件属性（例如，`CheckBox`或`TextBox`控件上的属性）。

说实话，使用 WPF 数据绑定基础结构始终是可选的。如果你要自己实现数据绑定逻辑，源和目标之间的连接通常涉及处理各种事件并编写过程代码来连接源和目标。例如，如果你有一个`ScrollBar`需要将其值显示在`Label`类型上，你可能会处理`ScrollBar`的`ValueChanged`事件并相应地更新`Label`的内容。

但是，你可以使用 WPF 数据绑定直接在 XAML 中（或在代码文件中使用 C#代码）连接源和目标，而无需处理各种事件或硬编码源和目标之间的连接。此外，根据你设置数据绑定逻辑的方式，你可以确保如果源或目标的值发生变化，它们会保持同步。

## 构建数据绑定选项卡

使用文档大纲编辑器，将第三个选项卡的`Grid`更改为`StackPanel`。现在，使用 Visual Studio 的工具箱和属性编辑器构建以下初始布局：

```xml
<TabItem x:Name="tabDataBinding" Header="Data Binding">
  <StackPanel Width="250">
    <Label Content="Move the scroll bar to see the current value"/>
    <!-- 滚动条的值是此数据绑定的源。 -->
    <ScrollBar x:Name="mySB" Orientation="Horizontal" Height="30"
          Minimum = "1" Maximum = "100" LargeChange="1" SmallChange="1"/>
    <!-- 标签的内容将绑定到滚动条！ -->
    <Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue"
          BorderThickness="2" Content = "0"/>
  </StackPanel>
</TabItem>
```

请注意，`<ScrollBar>`对象（此处命名为`mySB`）已配置为范围在`1`到`100`之间。目标是确保当你重新定位滚动条的滑块（或单击左/右箭头）时，`Label`会自动更新为当前值。目前，`Label`控件的`Content`属性设置为值`"0"`；但是，你将通过数据绑定操作更改此设置。

## 使用 Visual Studio 建立数据绑定

在 XAML 中定义绑定的粘合剂是`{Binding}`标记扩展。如果你想使用 Visual Studio 在控件之间建立绑定，可以轻松完成。对于此示例，找到`labelSBThumb` `Label`对象的`Content`属性（在属性窗口的“公共”区域），然后单击属性旁边的小方块以打开上下文菜单。在此处，选择“创建数据绑定”（参见图 27-37）。

![9781484213339_Fig27-37.jpg](img/image01939.jpeg)

图 27-37. 配置数据绑定操作

接下来，从“绑定类型”下拉列表中选择`ElementName`选项，这将为你提供 XAML 文件中所有可作为数据绑定操作源的项的列表。在“元素名称”树控件中，找到你的`ScrollBar`对象（命名为`mySB`）。在“路径”树中，找到`Value`属性（参见图 27-38）。完成后单击“确定”按钮。

![9781484213339_Fig27-38.jpg](img/image01940.jpeg)

图 27-38. 选择源对象和对象上的属性

如果你再次运行程序，你会发现当你移动滑块时，标签的内容会根据滚动条值更新！现在，查看数据绑定工具为你生成的以下 XAML：

```xml
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue" BorderThickness="2"
       Content = "{Binding Value, ElementName=mySB}"/>
```

注意分配给`Label`的`Content`属性的值。此处，`ElementName`值表示数据绑定操作的源（`ScrollBar`对象），而`Binding`关键字后的第一项（`Value`）表示（在此情况下）要获取的元素的属性。

如果你以前使用过 WPF 数据绑定，你可能会期望看到使用`Path`标记来设置要观察的对象上的属性。例如，以下标记也会正确更新`Label`：

```xml
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue"
       BorderThickness="2" Content = "{Binding Path=Value, ElementName=mySB }"/>
```

默认情况下，除非属性是另一个对象的子属性（例如，`myObject.MyProperty.Object2.Property2`），否则会省略数据绑定操作的`Path=`部分。

## DataContext 属性

你可以使用另一种格式在 XAML 中定义数据绑定操作，通过显式将`DataContext`属性设置为绑定操作的源来分解`{Binding}`标记扩展指定的值，如下所示：

```xml
<!-- 通过 DataContext 分解对象/值 -->
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue"
       BorderThickness="2"
       DataContext = "{Binding ElementName=mySB}"
       Content = "{Binding Path=Value}" />
```

在当前示例中，如果你以这种方式修改标记，输出将是相同的。鉴于此，你可能想知道何时需要显式设置`DataContext`属性。这样做很有用，因为子元素可以在标记树中继承其值。

通过这种方式，你可以轻松地将相同的数据源设置给一组控件，而不必向多个控件重复一堆冗余的`"{Binding ElementName=X, Path=Y}"` XAML 值。例如，假设你向此选项卡的`<StackPanel>`添加了以下新的`Button`（稍后你会明白为什么它这么大）：

```xml
<Button Content="Click" Height="140"/>
```

你可以使用 Visual Studio 为多个控件生成数据绑定，但不如尝试使用 XAML 编辑器手动输入修改后的标记，如下所示：

```xml
<!-- 注意 StackPanel 设置了 DataContext 属性。 -->
<StackPanel Width="250" DataContext = "{Binding ElementName=mySB}">
  <Label Content="Move the scroll bar to see the current value"/>
  
  <ScrollBar Orientation="Horizontal" Height="30" Name="mySB"
             Maximum = "100" LargeChange="1" SmallChange="1"/>
  
  <!-- 现在两个 UI 元素都以独特的方式使用滚动条的值。 -->
  <Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue" BorderThickness="2"
         Content = "{Binding Path=Value}"/>
  
  <Button Content="Click" Height="200"
          FontSize = "{Binding Path=Value}"/>
</StackPanel>
```

此处，你直接在`<StackPanel>`上设置了`DataContext`属性。因此，当你移动滑块时，你不仅会看到`Label`上的当前值，还会看到`Button`的字体大小根据相同的值相应地增大和缩小（参见图 27-39 显示了一种可能的输出）。

![9781484213339_Fig27-39.jpg](img/image01941.jpeg)

图 27-39. 将`ScrollBar`值绑定到`Label`和`Button`

## 使用 IValueConverter 进行数据转换

`ScrollBar`类型使用`double`来表示滑块的值，而不是预期的整数（例如）。



，一个整数）。因此，当你拖动滑块时，会发现`Label`中显示各种浮点数（例如 61.0576923076923）。最终用户会觉得这相当不直观，因为他们很可能期望看到整数（例如 61、62 和 63）。

如果你希望将数据绑定操作的值转换为另一种格式，可以创建一个自定义类，实现`System.Windows.Data`命名空间中的`IValueConverter`接口。该接口定义了两个成员，允许你在目标和源之间执行转换（在双向数据绑定的情况下）。定义此类后，你可以用它来进一步限定数据绑定操作的处理过程。

假设你希望在`Label`控件中显示整数，可以构建以下自定义转换类。激活“项目”菜单中的“添加类”命令，插入一个名为`MyDoubleConverter`的类。然后，添加以下代码：

```
class MyDoubleConverter : IValueConverter {
  public object Convert(object value, Type targetType, object parameter,
                        System.Globalization.CultureInfo culture)
  {
    // 将 double 转换为 int。
    double v = (double)value;
    return (int)v;
  }

  public object ConvertBack(object value, Type targetType, object parameter,
                            System.Globalization.CultureInfo culture)
  {
    // 此处无需关心“双向”绑定，
    // 因此直接返回值。
    return value;
  }
}
```

当值从源（`ScrollBar`）传输到目标（`TextBox`的`Text`属性）时，会调用`Convert()`方法。你会收到许多传入参数，但对于此转换，你只需要操作传入的`object`，即当前的`double`值。你可以使用此类型将值强制转换为整数并返回新数字。

当值从目标传递回源时（如果启用了双向绑定模式），会调用`ConvertBack()`方法。在这里，你只需直接返回值。这样做可以让你在`TextBox`中输入浮点数（例如`99.9`），当用户通过 Tab 键移出该控件时，它会自动转换为整数值（例如`99`）。这种“免费”转换之所以发生，是因为在调用`ConvertBack()`之后，`Convert()`方法会再次被调用。如果你只是从`ConvertBack()`返回`null`，你的绑定就会看起来不同步，因为文本框仍然会显示浮点数。

## 在代码中建立数据绑定

有了这个类，你就可以将自定义转换器注册到任何希望使用它的控件上。你完全可以只在 XAML 中完成此操作；但这样做需要定义一些自定义对象资源，而这要到下一章才会学习。现在，你可以在代码中注册数据转换类。首先，清理数据绑定选项卡中`<Label>`控件的当前定义，使其不再使用`{Binding}`标记扩展。

```
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue"
       BorderThickness="2" Content = "0"/>
```

在窗口的构造函数中，调用一个名为`SetBindings()`的新私有辅助函数。在此方法中，添加以下代码（并确保在构造函数中调用它）：

```
private void SetBindings() {
  // 创建一个 Binding 对象。
  Binding b = new Binding();

  // 注册转换器、源和路径。
  b.Converter = new MyDoubleConverter();
  b.Source = this.mySB;
  b.Path = new PropertyPath("Value");

  // 在 Label 上调用 SetBinding 方法。
  this.labelSBThumb.SetBinding(Label.ContentProperty, b);
}
```

这个函数中看起来可能有点奇怪的部分是对`SetBinding()`的调用。

注意，第一个参数调用了`Label`类的一个名为`ContentProperty`的静态只读字段。正如你将在本章后面学到的，你正在指定一个所谓的*依赖属性*。目前，你只需要知道，当你在代码中设置绑定时，第一个参数几乎总是要求你指定需要绑定的类名（此处是`Label`），然后调用带有`Property`后缀的基础属性。无论如何，运行应用程序会显示`Label`只输出整数。

## 构建 DataGrid 选项卡

前面的数据绑定示例演示了如何配置两个（或更多）控件参与数据绑定操作。虽然这很有帮助，但也可以绑定来自 XML 文件、数据库数据和内存中对象的数据。为了完成此示例，你将设计选项卡控件的最后一个选项卡，使其显示从`AutoLot`数据库的`Inventory`表中获取的数据。

与其他选项卡一样，你首先将当前的`Grid`更改为`StackPanel`。通过使用 Visual Studio 直接更新 XAML 来执行此操作。现在，在新的`StackPanel`中定义一个名为`gridInventory`的`DataGrid`控件，如下所示：

```
<TabItem x:Name="tabDataGrid" Header="DataGrid">
  <StackPanel>
    <DataGrid x:Name="gridInventory" Height="288"/>
  </StackPanel>
</TabItem>
```

使用 NuGet 包管理器将 Entity Framework 添加到你的项目中。接下来，引用你在第 23 章（你使用 Entity Framework 的地方）中创建的`AutoLotDAL.dll`程序集。这将更新 Entity Framework 的`app.config`文件，但连接字符串除外。你需要手动添加它。这里列出我机器上的连接字符串供你参考：

```
<connectionStrings>
  <add name="AutoLotConnection" connectionString="data source=.\SQLEXPRESS2014;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
</connectionStrings>
```

打开窗口的代码文件，添加一个名为`ConfigureGrid()`的最终辅助函数；确保在构造函数中调用它。假设你已经导入了`AutoLotDAL`命名空间，你只需要添加几行代码，如下所示：

```
private void ConfigureGrid() {
  using (var repo = new InventoryRepo())
  {
    // 构建一个 LINQ 查询，从 Inventory 表中获取一些数据。
    gridInventory.ItemsSource =
      repo.GetAll().Select(x=>new { x.CarId,x.Make,x.Color,x.PetName});
  }
}
```

请注意，你没有直接将`context.Inventories`绑定到网格的`ItemsSource`集合；而是构建了一个 LINQ 查询，该查询似乎请求实体中的相同数据。采用这种方法的原因是：`Inventory`对象集还包含额外的 EF（Entity Framework）属性，这些属性会显示在网格上，但不对应于物理数据库。

如果你按原样运行项目，你会看到一个极其朴素的网格。为了让网格不那么碍眼，请使用 Visual Studio 属性窗口编辑`DataGrid`的`Rows`类别。至少，将`AlternationCount`属性设置为`2`，并使用集成编辑器为`AlternatingRowBackground`和`RowBackground`属性选择自定义画笔。你可以在图 27-40 中看到此示例的最终选项卡。

![9781484213339_Fig27-40.jpg](img/image01942.jpeg)

图 27-40. 项目的最终选项卡

当前示例到此结束。在后续章节中，你将实际操作其他一些控件；但此时，你应该已经熟悉了在 Visual Studio 中构建 UI 以及手动使用 XAML 和 C# 代码的过程。

![Image](img/image01664.jpeg) **源代码** 你可以在`Chapter27`子目录中找到`WpfControlsAndAPIs`项目。



# 理解依赖属性的作用

与任何 .NET API 一样，WPF 在其实现中使用了 .NET 类型系统（类、结构、接口、委托、枚举）的每个成员以及每个类型成员（属性、方法、事件、常量数据、只读字段等）。然而，WPF 还支持一种独特的编程概念，称为*依赖属性*。

与“普通”的 .NET 属性（在 WPF 文献中通常称为 *CLR 属性*）类似，依赖属性可以使用 XAML 声明式地设置，也可以在代码文件中以编程方式设置。此外，依赖属性（像 CLR 属性一样）最终是为了封装类的数据字段而存在，并且可以配置为只读、只写或读写。

更有趣的是，在几乎所有情况下，你都不会意识到自己实际上设置（或访问）的是一个依赖属性，而不是一个 CLR 属性！例如，WPF 控件从 `FrameworkElement` 继承的 `Height` 和 `Width` 属性，以及从 `ControlContent` 继承的 `Content` 成员，实际上都是依赖属性。

```xml
<!-- 设置三个依赖属性！ -->
<Button x:Name="btnMyButton" Height="50" Width="100" Content="OK"/>
```

鉴于所有这些相似之处，为什么 WPF 要为这样一个熟悉的概念定义一个新术语呢？答案在于依赖属性在类内部是如何实现的。稍后你将看到一个编码示例；但从高层次来看，所有依赖属性都是按以下方式创建的：

- 首先，定义依赖属性的类必须在其继承链中包含 `DependencyObject`。
- 单个依赖属性在类中表示为 `DependencyProperty` 类型的公共、静态、只读字段。按照惯例，该字段的命名方式是在 CLR 包装器名称后加上 `Property` 后缀（见最后一点）。
- `DependencyProperty` 变量通过静态调用 `DependencyProperty.Register()` 进行注册，这通常发生在静态构造函数中，或者在声明变量时内联进行。
- 最后，该类将定义一个对 XAML 友好的 CLR 属性，该属性调用 `DependencyObject` 提供的方法来获取和设置值。

一旦实现，依赖属性就提供了许多强大的功能，这些功能被各种 WPF 技术所使用，包括数据绑定、动画服务、样式、模板等。简而言之，依赖属性的动机是提供一种基于其他输入值来计算属性值的方法。以下是其中一些关键优势的列表，这些优势远远超出了 CLR 属性中简单的数据封装：

- 依赖属性可以从父元素的 XAML 定义中继承其值。例如，如果你在 `<Window>` 的开始标签中为 `FontSize` 属性定义了一个值，那么该 `Window` 中的所有控件默认都将具有相同的字体大小。
- 依赖属性支持其值由其 XAML 作用域内的元素设置，例如 `Button` 设置父级 `DockPanel` 的 `Dock` 属性。（回想一下第 28 章中的内容，*附加属性*正是这样做的，因为附加属性是依赖属性的一种形式。）
- 依赖属性允许 WPF 基于多个外部值计算一个值，这对于动画和数据绑定服务非常重要。
- 依赖属性为 WPF 触发器提供基础设施支持（在处理动画和数据绑定时也经常使用）。

现在请记住，在许多情况下，你将以与普通 CLR 属性相同的方式与现有的依赖属性进行交互（多亏了 XAML 包装器）。

在上一节关于数据绑定的内容中，你看到如果需要在代码中建立数据绑定，必须在作为操作目标的对象上调用 `SetBinding()` 方法，并指定它将操作的*依赖属性*，如下所示：

```csharp
private void SetBindings()
{
  Binding b = new Binding();
  b.Converter = new MyDoubleConverter();
  b.Source = this.mySB;
  b.Path = new PropertyPath("Value");

  // 指定依赖属性！
  this.labelSBThumb.SetBinding(Label.ContentProperty, b);
}
```

当你在第 29 章中学习如何在代码中启动动画时，你将看到类似的代码。

```csharp
// 指定依赖属性！
rt.BeginAnimation(RotateTransform.AngleProperty, dblAnim);
```

只有在编写自定义 WPF 控件时，才需要构建自己的自定义依赖属性。例如，如果你正在构建一个定义了四个自定义属性的 `UserControl`，并且希望这些属性能够很好地集成到 WPF API 中，那么你应该使用依赖属性逻辑来编写它们。

具体来说，如果你的属性需要成为数据绑定或动画操作的目标，如果属性必须在更改时广播，如果它必须能够作为 WPF 样式中的 `Setter` 工作，或者如果它必须能够从父元素接收其值，那么普通的 CLR 属性是*不够*的。如果你使用普通的 CLR 属性，其他程序员确实可以获取和设置值；但是，如果他们尝试在 WPF 服务的上下文中使用你的属性，事情将不会按预期工作。因为你永远无法知道其他人可能希望如何与你自定义的 `UserControl` 类的属性进行交互，所以你应该养成在构建自定义控件时*始终*定义依赖属性的习惯。

## 检查现有的依赖属性

在了解如何构建自定义依赖属性之前，让我们先看看 `FrameworkElement` 类的 `Height` 属性在内部是如何实现的。相关代码如下所示（附有我的注释）：

```csharp
// FrameworkElement 是 DependencyObject 的子类。
public class FrameworkElement : UIElement, IFrameworkInputElement,
  IInputElement, ISupportInitialize, IHaveResources, IQueryAmbient
{
  ...
  // 一个类型为 DependencyProperty 的静态只读字段。
  public static readonly DependencyProperty HeightProperty;

  // DependencyProperty 字段通常在类的静态构造函数中注册。
  static FrameworkElement()
  {
    ...
    HeightProperty = DependencyProperty.Register(
      "Height",
      typeof(double),
      typeof(FrameworkElement),
      new FrameworkPropertyMetadata((double) 1.0 / (double) 0.0,
        FrameworkPropertyMetadataOptions.AffectsMeasure,
        new PropertyChangedCallback(FrameworkElement.OnTransformDirty)),
      new ValidateValueCallback(FrameworkElement.IsWidthHeightValid));
    }

    // CLR 包装器，使用继承的 GetValue()/SetValue() 方法实现。
    public double Height
    {
      get { return (double) base.GetValue(HeightProperty); }
      set { base.SetValue(HeightProperty, value); }
    }
}
```

正如你所看到的，依赖属性比普通的 CLR 属性需要更多的额外代码！实际上，依赖属性可能比这里看到的还要复杂（值得庆幸的是，许多实现比 `Height` 简单）。

首先，请记住，如果一个类想要定义依赖属性，它必须在其继承链中包含 `DependencyObject`，因为该类定义了 CLR 包装器中使用的 `GetValue()` 和 `SetValue()` 方法。由于 `FrameworkElement` 是 `DependencyObject` 的子类，因此满足了这一要求。



接下来，回忆一下，持有属性实际值的实体（在`Height`的情况下是一个`double`）被表示为一个类型为`DependencyProperty`的公共、静态、只读字段。按照约定，该字段的名称应始终通过在相关 CLR 包装器的名称后添加`Property`后缀来命名，如下所示：

```csharp
public static readonly DependencyProperty HeightProperty;
```

鉴于依赖属性被声明为静态字段，它们通常是在类的静态构造函数中创建（并注册）的。`DependencyProperty`对象是通过调用静态方法`DependencyProperty.Register()`创建的。该方法已被多次重载；然而，在`Height`的情况下，`DependencyProperty.Register()`的调用方式如下：

```csharp
HeightProperty = DependencyProperty.Register(
  "Height",
  typeof(double),
  typeof(FrameworkElement),
  new FrameworkPropertyMetadata((double)0.0,
    FrameworkPropertyMetadataOptions.AffectsMeasure,
    new PropertyChangedCallback(FrameworkElement.OnTransformDirty)),
  new ValidateValueCallback(FrameworkElement.IsWidthHeightValid));
```

`DependencyProperty.Register()`的第一个参数是类上普通 CLR 属性的名称（此处为`Height`），第二个参数是其封装的底层数据类型（`double`）的类型信息。第三个参数指定了该属性所属类的类型信息（此处为`FrameworkElement`）。虽然这看起来可能有些多余（毕竟`HeightProperty`字段已经定义在`FrameworkElement`类中），但这是 WPF 非常巧妙的一个方面，它允许一个类在另一个类上注册属性（即使该类定义已被密封！）。

在此示例中，传递给`DependencyProperty.Register()`的第四个参数才是真正赋予依赖属性独特风味的东西。这里传递了一个`FrameworkPropertyMetadata`对象，它描述了关于 WPF 应如何处理此属性的各种细节，涉及回调通知（如果属性值更改时需要通知其他对象）以及各种选项（由`FrameworkPropertyMetadataOptions`枚举表示），这些选项控制该属性会影响什么（它是否支持数据绑定？它能否被继承？等等）。在此例中，`FrameworkPropertyMetadata`的构造函数参数分解如下：

```csharp
new FrameworkPropertyMetadata(
  // 属性的默认值。
  (double)0.0,
  // 元数据选项。
  FrameworkPropertyMetadataOptions.AffectsMeasure,
  // 指向属性更改时调用的方法的委托。
  new PropertyChangedCallback(FrameworkElement.OnTransformDirty)
)
```

因为`FrameworkPropertyMetadata`构造函数的最后一个参数是一个委托，请注意其构造函数参数指向了`FrameworkElement`类上一个名为`OnTransformDirty()`的静态方法。我不打算展示此方法背后的代码，但请注意，任何时候你构建自定义依赖属性时，都可以指定一个`PropertyChangedCallback`委托，使其指向一个在属性值被更改时调用的方法。

这引出了传递给`DependencyProperty.Register()`方法的最后一个参数，即第二个类型为`ValidateValueCallback`的委托，它指向`FrameworkElement`类上的一个方法，该方法被调用来确保分配给属性的值是有效的。

```csharp
new ValidateValueCallback(FrameworkElement.IsWidthHeightValid)
```

此方法包含了你通常期望在属性的`set`块中找到的逻辑（关于这一点，下一节会有更多信息）。

```csharp
private static bool IsWidthHeightValid(object value) {
  double num = (double) value;
  return ((!DoubleUtil.IsNaN(num) && (num >= 0.0))
    && !double.IsPositiveInfinity(num));
}
```

在`DependencyProperty`对象注册之后，最后一项任务是将该字段包装在一个普通的 CLR 属性中（此处为`Height`）。然而，请注意，`get`和`set`作用域并非简单地返回或设置一个类级别的`double`成员变量，而是通过`System.Windows.DependencyObject`基类中的`GetValue()`和`SetValue()`方法间接完成，如下所示：

```csharp
public double Height {
  get { return (double) base.GetValue(HeightProperty); }
  set { base.SetValue(HeightProperty, value); }
}
```

### 关于 CLR 属性包装器的重要说明

那么，简单回顾一下到目前为止的故事：当你在 XAML 或代码中获取或设置依赖属性的值时，它们看起来就像普通的日常属性，但在幕后，它们是通过更复杂的编码技术实现的。请记住，经历这个过程的所有原因是为了构建一个自定义控件，该控件具有需要与 WPF 服务（例如动画、数据绑定和样式）集成的自定义属性，而这些服务要求与依赖属性通信。

尽管实现依赖属性的一部分包括定义一个 CLR 包装器，但**你绝不应将验证逻辑放在`set`块中**。就此而言，依赖属性的 CLR 包装器**除了调用`GetValue()`或`SetValue()`之外，不应做任何其他事情**。

原因是 WPF 运行时的构建方式使得当你编写看似设置属性的 XAML 时，例如：

```xml
<Button x:Name="myButton" Height="100" .../>
```

运行时将完全绕过`Height`属性的`set`块，并**直接**调用`SetValue()`！这种奇怪行为的原因与一个简单的优化技术有关。如果 WPF 运行时调用`Height`属性的`set`块，它将不得不执行运行时反射来找出`DependencyProperty`字段（由`SetValue()`的第一个参数指定）的位置，在内存中引用它，等等。如果你编写 XAML 来检索`Height`属性的值，情况也是如此——`GetValue()`将被直接调用。

既然如此，为什么还需要构建这个 CLR 包装器呢？嗯，WPF XAML 不允许你在标记中调用函数，因此以下标记将是一个错误：

```xml
<!-- 不行！不能在 WPF XAML 中调用方法！ -->
<Button x:Name="myButton" this.SetValue("100") .../>
```

实际上，当你在标记中使用 CLR 包装器设置或获取值时，可以将其视为告诉 WPF 运行时的一种方式：“嘿！去帮我调用`GetValue()`/`SetValue()`，因为我不能直接在标记中做到这一点！”那么，如果你像这样在代码中调用 CLR 包装器呢：

```csharp
Button b = new Button();
b.Height = 10;
```

在这种情况下，如果`Height`属性的`set`块包含除调用`SetValue()`之外的代码，它**将会**执行，因为 WPF XAML 解析器的优化并未涉及。

要记住的基本规则是，在注册依赖属性时，使用`ValidateValueCallback`委托指向执行数据验证的方法。这确保了无论你是使用 XAML 还是代码来获取/设置依赖属性，都会发生正确的行为。

### 构建自定义依赖属性

如果你在阅读本章节时感到有点头疼，这是完全正常的反应。构建依赖属性可能需要一些时间来适应。然而，无论好坏，这是构建许多自定义 WPF 控件过程的一部分，所以让我们来看看如何构建一个依赖属性。

首先，创建一个名为`CustomDepPropApp`的新 WPF 应用程序。现在，使用“项目”菜单，激活“添加用户控件”菜单选项，并创建一个名为`ShowNumberControl.xaml`的控件（参见图 27-41）。

![9781484213339_Fig27-41.jpg](img/image01943.jpeg)

图 27-41。



# 插入新的自定义 `UserControl`

![Image](img/image01664.jpeg)

**注意**：你将在第 29 章中了解更多关于 WPF `UserControl`的详细信息，所以现在只需按照所示步骤操作即可。

与窗口一样，WPF `UserControl`类型包含一个 XAML 文件和一个相关的代码文件。更新用户控件的 XAML，在`Grid`中定义一个单独的`Label`控件，如下所示：

```xml
<UserControl x:Class="CustomDepPropApp.ShowNumberControl"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
  xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
  xmlns:local="clr-namespace:CustomDepPropApp"
  mc:Ignorable="d"
  d:DesignHeight="300" d:DesignWidth="300">
  <Grid>
    <Label x:Name="numberDisplay" Height="50" Width="200" Background="LightBlue"/>
  </Grid>
</UserControl>
```

在这个自定义控件的代码文件中，创建一个普通的.NET 属性，该属性包装一个`int`，并用新值设置`Label`的`Content`属性，如下所示：

```csharp
public partial class ShowNumberControl : UserControl
{
  public ShowNumberControl()
  {
    InitializeComponent();
  }

  // 一个普通的.NET 属性。
  private int _currNumber = 0;
  public int CurrentNumber
  {
    get { return _currNumber; }
    set
    {
      _currNumber = value;
      numberDisplay.Content = CurrentNumber.ToString();
    }
  }
}
```

现在，更新窗口的 XAML 定义，在`StackPanel`布局管理器中声明自定义控件的一个实例。由于你的自定义控件不属于核心 WPF 程序集栈，你需要定义一个映射到控件的自定义 XML 命名空间。以下是所需的标记：

```xml
<Window x:Class="CustomDepPropApp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:myCtrls="clr-namespace:CustomDepPropApp"
    xmlns:local="clr-namespace:CustomDepPropApp"
    mc:Ignorable="d"
    Title="简单依赖属性应用" Height="150" Width="250"
    WindowStartupLocation="CenterScreen">
  <StackPanel>
    <myCtrls:ShowNumberControl x:Name="myShowNumberCtrl" CurrentNumber="100"/>
  </StackPanel>
</Window>
```

如你所见，Visual Studio 设计器似乎正确显示了你在`CurrentNumber`属性中设置的值（参见图 27-42）。

![9781484213339_Fig27-42.jpg](img/image01944.jpeg)

图 27-42 你的属性似乎按预期工作

然而，如果你想对`CurrentNumber`属性应用动画对象，使其值在`10`秒内从`100`变为`200`，该怎么办？如果你想在标记中这样做，可以更新`<myCtrls:ShowNumberControl>`的作用域，如下所示：

```xml
<myCtrls:ShowNumberControl x:Name="myShowNumberCtrl" CurrentNumber="100">
  <myCtrls:ShowNumberControl.Triggers>
    <EventTrigger RoutedEvent = "myCtrls:ShowNumberControl.Loaded">
      <EventTrigger.Actions>
        <BeginStoryboard>
          <Storyboard TargetProperty = "CurrentNumber">
            <Int32Animation From = "100" To = "200" Duration = "0:0:10"/>
          </Storyboard>
        </BeginStoryboard>
      </EventTrigger.Actions>
    </EventTrigger>
  </myCtrls:ShowNumberControl.Triggers>
</myCtrls:ShowNumberControl>
```

如果你运行应用程序，动画对象找不到合适的目标，因此会被忽略。原因是`CurrentNumber`属性尚未注册为依赖属性！要解决这个问题，请返回自定义控件的代码文件，并完全注释掉当前的属性逻辑（包括私有支持字段）。

现在，将鼠标光标定位在类的作用域内，输入`propdp`代码片段。输入`propdp`后，按两次 Tab 键。你会发现代码片段展开，为你提供依赖属性的基本骨架，如下所示：

```csharp
public int MyProperty {
  get { return (int)GetValue(MyPropertyProperty); }
  set { SetValue(MyPropertyProperty, value); }
}

// 使用 DependencyProperty 作为 MyProperty 的支持存储。这支持动画、样式、绑定等。
public static readonly DependencyProperty MyPropertyProperty =
  DependencyProperty.Register("MyProperty", typeof(int), typeof(ownerclass), new PropertyMetadata(0));
```

将输入的模板更新为以下代码：

```csharp
public partial class ShowNumberControl : UserControl
{
  public int CurrentNumber
  {
    get { return (int)GetValue(CurrentNumberProperty); }
    set { SetValue(CurrentNumberProperty, value); }
  }

  public static readonly DependencyProperty CurrentNumberProperty =
    DependencyProperty.Register("CurrentNumber",
    typeof(int),
    typeof(ShowNumberControl),
    new UIPropertyMetadata(0));
  ...
}
```

这与你在`Height`属性实现中看到的类似；但是，代码片段是内联注册属性，而不是在静态构造函数中（这没问题）。还要注意，使用`UIPropertyMetadata`对象来定义整数的默认值（`0`），而不是更复杂的`FrameworkPropertyMetadata`对象。这是`CurrentNumber`作为依赖属性的最简单版本。

## 添加数据验证例程

虽然你现在有了一个名为`CurrentNumber`的依赖属性，但仍然看不到动画生效。你可能想要进行的下一个调整是指定一个要调用的函数，以执行一些数据验证逻辑。对于此示例，假设你需要确保`CurrentNumber`的值在`0`到`500`之间。

为此，向`DependencyProperty.Register()`方法添加一个`ValidateValueCallback`类型的最终参数，该参数指向一个名为`ValidateCurrentNumber`的方法。

`ValidateValueCallback`是一个委托，只能指向返回`bool`且仅接受一个`object`作为参数的方法。这个`object`表示正在分配的新值。实现`ValidateCurrentNumber`，如果传入的值在预期范围内，则返回`true`或`false`。

```csharp
public static readonly DependencyProperty CurrentNumberProperty =
  DependencyProperty.Register("CurrentNumber",
    typeof(int),
    typeof(ShowNumberControl),
    new UIPropertyMetadata(100),
    new ValidateValueCallback(ValidateCurrentNumber));

public static bool ValidateCurrentNumber(object value)
{
  // 只是一个简单的业务规则。值必须在 0 到 500 之间。
  if (Convert.ToInt32(value) >= 0 && Convert.ToInt32(value) <= 500)
    return true;
  else
    return false;
}
```

## 响应属性更改

好的，现在你有了一个有效的数字，但仍然没有动画。你需要做的最后更改是指定`UIPropertyMetadata`构造函数的第二个参数，即一个`PropertyChangedCallback`对象。这个委托可以指向任何以`DependencyObject`作为第一个参数、以`DependencyPropertyChangedEventArgs`作为第二个参数的方法。首先，按如下方式更新代码：

```csharp
// 注意 UIPropertyMetadata 构造函数的第二个参数。
public static readonly DependencyProperty CurrentNumberProperty =
  DependencyProperty.Register("CurrentNumber", typeof(int), typeof(ShowNumberControl),
  new UIPropertyMetadata(100,
                         new PropertyChangedCallback(CurrentNumberChanged)),
  new ValidateValueCallback(ValidateCurrentNumber));
```

在`CurrentNumberChanged()`方法中，你的最终目标是将`Label`的`Content`更改为由`CurrentNumber`属性分配的新值。



# 排版后的内容

然而，你面临一个大问题：`CurrentNumberChanged()` 方法是静态的，因为它必须与静态的 `DependencyProperty` 对象配合使用。那么，你该如何获取当前 `ShowNumberControl` 实例的 `Label` 引用呢？该引用包含在第一个 `DependencyObject` 参数中。你可以通过传入的事件参数找到新值。以下是修改 `Label` 的 `Content` 属性所需的代码：

```
private static void CurrentNumberChanged(DependencyObject depObj, 
    DependencyPropertyChangedEventArgs args) {
  // 将 DependencyObject 转换为 ShowNumberControl。
  ShowNumberControl c = (ShowNumberControl)depObj;

  // 获取 ShowNumberControl 中的 Label 控件。
  Label theLabel = c.numberDisplay;

  // 使用新值设置 Label。
  theLabel.Content = args.NewValue.ToString();
}
```

呼！仅仅为了修改一个标签的输出，就绕了这么大一圈。好处在于，你的 `CurrentNumber` 依赖属性现在可以成为 WPF 样式、动画对象、数据绑定操作等的目标。如果你再次运行应用程序，现在应该能在执行过程中看到值的变化。

至此，我们对 WPF 依赖属性的介绍就告一段落了。虽然我希望你现在对这些构造能做什么有了更好的理解，并且对如何创建自己的依赖属性也有了更清晰的认识，但请注意，这里还有很多细节我没有涉及。

如果你发现自己需要构建大量支持自定义属性的自定义控件，请查阅 .NET Framework 4.6 SDK 文档中“WPF 基础”节点下的“属性”主题。你会在其中找到更多关于构建依赖属性、附加属性、配置属性元数据的各种方法以及其他许多细节的示例。

![Image](img/image01664.jpeg) **源代码** `CustomDepPropApp` 项目包含在 `Chapter27` 子目录中。

## 总结

本章探讨了 WPF 控件的几个方面，首先概述了控件工具包和布局管理器（面板）的作用。第一个示例让你有机会构建一个简单的文字处理应用程序，该程序展示了 WPF 集成的拼写检查功能，以及如何构建带有菜单系统、状态栏和工具栏的主窗口。

更重要的是，你学习了如何使用 WPF 命令。回顾一下，你可以将这些与控件无关的事件附加到 UI 元素或输入手势上，从而自动继承开箱即用的服务（例如，剪贴板操作）。

你还学到了不少关于使用 Visual Studio 通过集成的可视化设计器构建 UI 的知识。具体来说，你使用该工具的众多功能构建了一个复杂的用户界面，同时学习了 WPF 墨迹和文档 API。你还初步了解了 WPF 数据绑定操作，包括如何使用 WPF `DataGrid` 类来显示自定义 `AutoLot` 数据库中的数据。

最后，你探究了 WPF 如何为传统的 .NET 编程基元（特别是属性和事件）赋予独特的含义。正如你所见，*依赖属性*允许你构建一个能够集成到 WPF 服务集（动画、数据绑定、样式等）中的属性。与此相关的是，*路由事件*提供了一种让事件在标记树中向上或向下流动的方式。

## 第 28 章

![image](img/image01666.jpeg)

# WPF 图形渲染服务

在本章中，我们将探讨 WPF 的图形渲染能力。你将看到，WPF 提供了三种不同的方式来渲染图形数据：形状、图形和视觉对象。在了解了每种方法的优缺点之后，你将开始使用 `System.Windows.Shapes` 中的类来学习交互式 2D 图形世界。

之后，你将看到图形和几何图形如何允许你以更轻量级的方式渲染 2D 数据。最后但同样重要的是，你将学习视觉层如何为你提供最高级别的能力和性能。

在此过程中，你将探索许多相关主题，例如创建自定义画刷和画笔、如何将图形变换应用于渲染，以及如何执行命中测试操作。特别是，你将看到 Visual Studio 的集成工具以及另一个名为 Inkscape 的工具如何简化你的图形编码工作。

![Image](img/image01664.jpeg) **注意** 图形是 WPF 开发的一个关键方面。即使你不是在构建图形密集型应用程序（例如视频游戏或多媒体应用程序），本章中的主题在处理控件模板、动画和数据绑定自定义等服务时也至关重要。

## 理解 WPF 的图形渲染服务

WPF 使用一种称为*保留模式图形*的特定图形渲染风格。简单来说，这意味着由于你使用 XAML 或过程代码来生成图形渲染，因此 WPF 有责任持久化这些视觉项目，并确保它们以最佳方式被正确重绘和刷新。因此，当你渲染图形数据时，它始终存在，即使最终用户通过调整大小或最小化窗口，或用另一个窗口覆盖该窗口等方式隐藏了图像。

与此形成鲜明对比的是，以前的 Microsoft 图形渲染 API（包括 Windows Forms 的 GDI+）是*即时模式*图形系统。在这种模型中，程序员有责任确保渲染的视觉对象在应用程序的生命周期内被正确“记住”和更新。例如，在 Windows Forms 应用程序中，渲染一个矩形这样的形状涉及处理 `Paint` 事件（或重写虚拟的 `OnPaint()` 方法），获取一个 `Graphics` 对象来绘制矩形，并且最重要的是，添加基础设施以确保当用户调整窗口大小时图像得以持久化（例如，创建成员变量来表示矩形的位置，并在整个程序中调用 `Invalidate()`）。

从即时模式图形到保留模式图形的转变确实是一件好事，因为程序员需要编写和维护的底层图形代码大大减少了。然而，我并不是说 WPF 图形 API 与早期的渲染工具包*完全*不同。例如，与 GDI+ 一样，WPF 支持各种画刷类型和画笔对象、命中测试技术、裁剪区域、图形变换等。因此，如果你目前有 GDI+（或基于 C/C++ 的 GDI）背景，那么你已经对如何在 WPF 下执行基本渲染有了相当多的了解。

## WPF 图形渲染选项

与 WPF 开发的其他方面一样，除了决定是通过 XAML 还是过程式 C# 代码（或者两者结合）来执行图形渲染之外，你还有多种选择。具体来说，WPF 提供了以下三种不同的方式来渲染图形数据：

* **形状**：WPF 提供了 `System.Windows.Shapes` 命名空间，该命名空间定义了一小部分用于渲染 2D 几何对象（矩形、椭圆、多边形等）的类。虽然这些类型使用起来非常简单且功能强大，但如果滥用，它们会带来相当大的内存开销。
* **图形和几何图形**：WPF API 提供了第二种渲染图形数据的方式，即使用 `System.Windows.Media.Drawing` 抽象类的派生类。通过使用诸如 `GeometryDrawing` 或 `ImageDrawing` 之类的类（以及各种*几何对象*），你可以以更轻量级（但功能较少）的方式渲染图形数据。



# 使用 Visuals 渲染图形数据

**Visuals**：在 WPF 下渲染图形数据最快且最轻量的方式是使用视觉层（visual layer），该层只能通过 C# 代码访问。通过使用 `System.Windows.Media.Visual` 的后代类，你可以直接与 WPF 图形子系统通信。

提供多种方式来完成完全相同的事情（即渲染图形数据）的原因与内存使用以及最终的应用程序性能有关。由于 WPF 是一个图形密集型系统，应用程序在窗口表面上渲染数百甚至数千张不同的图像并不罕见，而实现方式（形状、绘图或视觉对象）的选择可能会产生巨大影响。

需要理解的是，当你构建 WPF 应用程序时，你很可能会使用所有这三种选项。一般来说，如果你需要少量可由用户操作的*交互式*图形数据（接收鼠标输入、显示工具提示等），则应使用 `System.Windows.Shapes` 命名空间中的成员。

相比之下，当你需要使用 XAML 或 C# 来建模复杂的、通常是非交互式的、基于矢量的图形数据时，绘图（drawings）和几何图形（geometries）更为合适。虽然绘图和几何图形仍然可以响应鼠标事件、命中测试和拖放操作，但通常需要编写更多代码才能实现。

最后但同样重要的是，如果你需要以最快的方式渲染大量图形数据，视觉层是最佳选择。例如，假设你正在使用 WPF 构建一个可以绘制数千个数据点的科学应用程序。使用视觉层，你可以以最优的方式渲染这些绘图点。正如你将在本章后面看到的，视觉层只能通过 C# 代码访问，并且不兼容 XAML。

无论你采用哪种方法（形状、绘图和几何图形，或视觉对象），你都将使用常见的图形基元，例如画笔（填充内部）、钢笔（绘制外部）和变换对象（用于变换数据）。在开始探索之前，你将首先使用 `System.Windows.Shapes` 中的类。

![Image](img/image01664.jpeg)

**注意**：WPF 还附带了一个完整的 API，可用于渲染和操作 3D 图形，但本版文本中不涉及此内容。如果你有兴趣将 3D 图形集成到你的应用程序中，请查阅 .NET Framework 4.6 SDK 文档。

## 使用形状渲染图形数据

`System.Windows.Shapes` 命名空间的成员提供了最直接、最交互式但也是最耗内存的方式来渲染二维图像。这个命名空间（定义在 `PresentationFramework.dll` 程序集中）非常小，只包含六个继承自抽象基类 `Shape` 的密封类：`Ellipse`、`Rectangle`、`Line`、`Polygon`、`Polyline` 和 `Path`。

创建一个名为 `RenderingWithShapes` 的新 WPF 应用程序，并将 `MainWindow.xaml` 的标题更改为“Fun with Shapes!”。现在，如果你在 Visual Studio 对象浏览器中定位到抽象类 `Shape`（参见图 28-1）并展开每个父节点，你可以看到 `Shape` 的每个后代类都从继承链中获得了大量功能。

![9781484213339_Fig28-01.jpg](img/image01945.jpeg)

图 28-1。`Shape` 基类从其父类获得了大量功能

鉴于你在前两章中的工作，其中一些父类可能会让你想起什么。例如，回想一下，`UIElement` 定义了接收鼠标输入和处理拖放事件的多种方法，而 `FrameworkElement` 定义了处理大小、工具提示、鼠标光标等的成员。

鉴于这种继承链，请注意，当你使用 `Shape` 派生类渲染图形数据时，这些对象在用户交互性方面几乎与 WPF 控件一样功能强大！

例如，确定用户是否点击了渲染图像并不比处理 `MouseDown` 事件更复杂。举个简单的例子，如果你在初始 `Window` 的 `Grid` 中编写了以下 `Rectangle` 对象的 XAML：

```xml
<Rectangle x:Name="myRect" Height="30" Width="30" 
           Fill="Green" MouseDown="myRect_MouseDown"/>
```

你可以为 `MouseDown` 事件实现一个 C# 事件处理程序，当点击矩形时更改其背景颜色，如下所示：

```csharp
private void myRect_MouseDown(object sender, MouseButtonEventArgs e)
{
   // 点击时更改矩形的颜色。
   myRect.Fill = Brushes.Pink;
}
```

与你可能使用过的其他图形工具包不同，你*不需要*编写大量基础设施代码来手动将鼠标坐标映射到几何图形、手动计算命中测试、渲染到离屏缓冲区等。`System.Windows.Shapes` 的成员只是响应你注册的事件，就像典型的 WPF 控件（例如 `Button` 等）一样。

所有这些开箱即用功能的缺点是形状确实会占用相当多的内存。再次强调，如果你正在构建一个在屏幕上绘制数千个点的科学应用程序，使用形状将是一个糟糕的选择（本质上，它大约与渲染数千个 `Button` 对象一样耗内存！）。然而，当你需要生成交互式 2D 矢量图像时，形状是一个绝佳的选择。

除了从 `UIElement` 和 `FrameworkElement` 父类继承的功能之外，`Shape` 还为每个子类定义了许多成员；其中一些更有用的成员如表 28-1 所示。

表 28-1。`Shape` 基类的关键属性

| 属性 | 含义 |
| --- | --- |
| `DefiningGeometry` | 返回一个 `Geometry` 对象，表示当前形状的整体尺寸。该对象*仅*包含用于渲染数据的绘图点，并且没有 `UIElement` 或 `FrameworkElement` 的任何功能痕迹。 |
| `Fill` | 允许你指定一个“画笔对象”来渲染形状的内部部分。 |
| `GeometryTransform` | 允许你在形状渲染到屏幕*之前*对其应用变换。继承的 `RenderTransform` 属性（来自 `UIElement`）在形状渲染到屏幕*之后*应用变换。 |
| `Stretch` | 描述如何在分配的空间内填充形状，例如在布局管理器中的位置。这是通过相应的 `System.Windows.Media.Stretch` 枚举来控制的。 |
| `Stroke` | 定义一个画笔对象，或者在某些情况下定义一个钢笔对象（实际上是伪装的画笔），用于绘制形状的边框。 |
| `StrokeDashArray`、`StrokeEndLineCap`、`StrokeStartLineCap`、`StrokeThickness` | 这些（以及其他）与描边相关的属性控制在绘制形状边框时如何配置线条。在大多数情况下，这些属性将配置用于绘制边框或线条的画笔。 |

![Image](img/image01664.jpeg)

**注意**：如果你忘记设置 `Fill` 和 `Stroke` 属性，WPF 将为你提供“不可见”的画笔，因此形状将不会在屏幕上可见！

## 向 Canvas 添加矩形、椭圆和线条

在本章后面，你将学习使用 Expression Design 来生成图形数据的 XAML 描述。现在，你将构建一个可以使用 XAML 和 C# 渲染形状的 WPF 应用程序，并在此过程中了解一些关于命中测试的过程。首先，删除当前的 `Rectangle` 描述和 C# 事件处理程序逻辑。



现在，更新 `<Window>` 的初始 XAML，定义一个包含（目前为空的）`<ToolBar>` 和 `<Canvas>` 的 `<DockPanel>`。请注意，每个包含的子项都通过 `Name` 属性设置了合适的名称。

```
<DockPanel LastChildFill="True">
  <ToolBar DockPanel.Dock="Top" Name="mainToolBar" Height="50">
  </ToolBar>
  <Canvas Background="LightBlue" Name="canvasDrawingArea"/>
</DockPanel>
```

现在，用一组 `<RadioButton>` 对象填充 `<ToolBar>`，每个对象都包含一个特定的 `Shape` 派生类作为内容。请注意，每个 `<RadioButton>` 都被分配到同一个 `GroupName`（以确保互斥性），并且也赋予了合适的名称。

```
<ToolBar DockPanel.Dock="Top" Name="mainToolBar" Height="50">
  <RadioButton Name="circleOption" GroupName="shapeSelection">
    <Ellipse Fill="Green" Height="35" Width="35" />
  </RadioButton>
  <RadioButton Name="rectOption" GroupName="shapeSelection">
    <Rectangle Fill="Red" Height="35"
               Width="35" RadiusY="10" RadiusX="10" />
  </RadioButton>
  <RadioButton Name="lineOption" GroupName="shapeSelection">
    <Line Height="35" Width="35"
          StrokeThickness="10" Stroke="Blue"
          X1="10" Y1="10" Y2="25" X2="25"
          StrokeStartLineCap="Triangle" StrokeEndLineCap="Round" />
  </RadioButton>
</ToolBar>
```

如你所见，在 XAML 中声明 `Rectangle`、`Ellipse` 和 `Line` 对象相当直接，几乎无需额外说明。回想一下，`Fill` 属性用于指定一个*画刷*来绘制形状的内部。当你需要一个纯色画刷时，只需指定一个已知值的硬编码字符串，底层的类型转换器就会生成正确的对象。`Rectangle` 类型的一个有趣特性是，它定义了 `RadiusX` 和 `RadiusY` 属性，允许你渲染圆角。

`Line` 使用 `X1`、`X2`、`Y1` 和 `Y2` 属性来表示其起点和终点（因为描述一条线时，*高度*和*宽度*意义不大）。这里你设置了一些额外的属性，用于控制如何渲染 `Line` 的起点和终点，以及如何配置描边设置。图 28-2 展示了通过 Visual Studio WPF 设计器看到的渲染后的工具栏。

![9781484213339_Fig28-02.jpg](img/image01946.jpeg)

图 28-2. 使用 `Shapes` 作为一组 `RadioButtons` 的内容

现在，使用 Visual Studio 的“属性”窗口，为 `Canvas` 处理 `MouseLeftButtonDown` 事件，并为每个 `RadioButton` 处理 `Click` 事件。在你的 C# 文件中，目标是在用户点击 `Canvas` 内部时，渲染出选中的形状（圆形、正方形或线条）。首先，在你的 `Window` 派生类中定义以下嵌套的 `enum`（以及相应的成员变量）：

```
public partial class MainWindow : Window
{
  private enum SelectedShape
  { Circle, Rectangle, Line }

  private SelectedShape _currentShape;
  ...
}
```

在每个 `Click` 事件处理程序中，将 `currentShape` 成员变量设置为正确的 `SelectedShape` 值。例如，以下是 `circleOption RadioButton` 的 `Click` 事件的实现代码。以类似的方式实现其余两个 `Click` 处理程序。

```
private void circleOption_Click(object sender, RoutedEventArgs e)
{
  _currentShape = SelectedShape.Circle;
}

private void rectOption_Click(object sender, RoutedEventArgs e)
{
  _currentShape = SelectedShape.Rectangle;
}

private void lineOption_Click(object sender, RoutedEventArgs e)
{
  _currentShape = SelectedShape.Line;
}
```

在 `Canvas` 的 `MouseLeftButtonDown` 事件处理程序中，你将使用鼠标光标的 X、Y 位置作为起点，渲染出正确的形状（具有预定义的大小）。

以下是完整的实现，后续将进行分析：

```
private void canvasDrawingArea_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
  Shape shapeToRender = null;

  // 配置要绘制的正确形状。
  switch (_currentShape)
  {
    case SelectedShape.Circle:
      shapeToRender = new Ellipse() { Fill = Brushes.Green, Height = 35, Width = 35 };
      break;
    case SelectedShape.Rectangle:
      shapeToRender = new Rectangle()
        { Fill = Brushes.Red, Height = 35, Width = 35, RadiusX = 10, RadiusY = 10 };
      break;

    case SelectedShape.Line:
      shapeToRender = new Line()
      {
        Stroke = Brushes.Blue,
        StrokeThickness = 10,
        X1 = 0, X2 = 50, Y1 = 0, Y2 = 50,
        StrokeStartLineCap= PenLineCap.Triangle,
        StrokeEndLineCap = PenLineCap.Round
      };
      break;
    default:
      return;
  }

  // 设置在画布中绘制的顶部/左侧位置。
  Canvas.SetLeft(shapeToRender, e.GetPosition(canvasDrawingArea).X);
  Canvas.SetTop(shapeToRender, e.GetPosition(canvasDrawingArea).Y);

  // 绘制形状！
  canvasDrawingArea.Children.Add(shapeToRender);
}
```

![Image](img/image01664.jpeg) **注意** 你可能会注意到，此方法中创建的 `Ellipse`、`Rectangle` 和 `Line` 对象具有与相应 XAML 定义相同的属性设置！正如你所期望的，你可以简化此代码，但这需要理解 WPF 对象资源，你将在第 29 章中学习。

如你所见，你正在测试 `currentShape` 成员变量，以创建正确的 `Shape` 派生对象。之后，你使用传入的 `MouseButtonEventArgs` 在 `Canvas` 中设置左上角的值。最后但同样重要的是，你将新的 `Shape` 派生类型添加到由 `Canvas` 维护的 `UIElement` 对象集合中。如果你现在运行程序，应该能够点击画布中的任意位置，并看到选中的形状在鼠标左键点击的位置渲染出来。

## 从 Canvas 中移除矩形、椭圆和线条

由于 `Canvas` 维护着一个对象集合，你可能想知道如何动态移除一个项目，例如响应用户右键点击某个形状。你当然可以使用 `System.Windows.Media` 命名空间中的一个名为 `VisualTreeHelper` 的类来实现这一点。第 29 章 将详细解释“可视化树”和“逻辑树”的作用。在此之前，你可以在 `Canvas` 对象上处理 `MouseRightButtonDown` 事件，并像这样实现相应的事件处理程序：

```
private void canvasDrawingArea_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
{
  // 首先，获取用户点击位置的 X,Y 坐标。
  Point pt = e.GetPosition((Canvas)sender);

  // 使用 VisualTreeHelper 的 HitTest() 方法检查用户是否点击了
  // 画布上的某个项目。
  HitTestResult result = VisualTreeHelper.HitTest(canvasDrawingArea, pt);

  // 如果结果不为 null，则他们确实点击了一个形状！
  if (result != null)
  {
      // 获取被点击的底层形状，并将其从
      // 画布中移除。
      canvasDrawingArea.Children.Remove(result.VisualHit as Shape);
  }
}
```

此方法首先获取用户在 `Canvas` 中点击的确切 X、Y 位置，并通过静态的 `VisualTreeHelper.HitTest()` 方法执行命中测试操作。如果用户没有点击 `Canvas` 内的 `UIElement`，返回值（一个 `HitTestResult` 对象）将被设置为 null。如果 `HitTestResult` *不*为 `null`，你可以通过 `VisualHit` 属性获取被点击的底层 `UIElement`，并将其转换为 `Shape` 派生对象（请记住，`Canvas` 可以容纳任何 `UIElement`，而不仅仅是形状！）。同样，你将在下一章中更详细地了解什么是“可视化树”。

![Image](img/image01664.jpeg) **注意** 默认情况下，`VisualTreeHelper`。



`HitTest()`返回被点击的最顶层`UIElement`，并且不提供该元素下方其他对象的信息（例如，按 Z 顺序重叠的对象）。通过此修改，您应该能够通过鼠标左键单击向画布添加形状，并通过鼠标右键单击从画布中删除项目！图 28-3 显示了当前示例的功能。

![9781484213339_Fig28-03.jpg](img/image01947.jpeg)

图 28-3. 形状的乐趣

到目前为止，一切顺利。此时，您已经使用`Shape`派生对象通过 XAML 在`RadioButtons`上渲染内容，并使用 C# 填充了`Canvas`。当您研究画笔和图形变换的作用时，您将为此示例添加更多功能。顺便提一下，本章中的另一个示例将演示`UIElement`对象上的拖放技术。在此之前，让我们检查`System.Windows.Shapes`的其余成员。

## 使用折线和多边形

当前示例仅使用了三个`Shape`派生类。其余的子类（`Polyline`、`Polygon`和`Path`）在没有工具支持（例如 Expression Blend 或其他可以创建矢量图形的工具）的情况下，正确渲染起来极其繁琐，仅仅是因为它们需要大量的绘图点来表示其输出。您稍后将了解 Expression Design 的作用，但在此之前，这里是对其余`Shapes`类型的概述。

`Polyline`类型允许您定义一组 (x, y) 坐标（通过`Points`属性）来绘制一系列不需要连接端点的线段。`Polygon`类型类似；然而，它的编程方式使其始终会连接起点和终点，并使用指定的画笔填充内部。假设您在 Kaxaml 编辑器中，或者更好的是，在您在第 26 章中创建的自定义 XAML 编辑器中编写了以下`<StackPanel>`：

```xml
<!-- 折线不会自动连接端点。 -->
<Polyline Stroke ="Red" StrokeThickness ="20" StrokeLineJoin ="Round"
          Points ="10,10 40,40 10,90 300,50"/>

<!-- 多边形始终会连接端点。 -->
<Polygon Fill ="AliceBlue" StrokeThickness ="5" Stroke ="Green"
         Points ="40,10 70,80 10,50" />
```

图 28-4 显示了在 MyXAMLPad 中的渲染输出。

![9781484213339_Fig28-04.jpg](img/image01948.jpeg)

图 28-4. 多边形和折线

## 使用路径

仅使用`Rectangle`、`Ellipse`、`Polygon`、`Polyline`和`Line`类型来绘制详细的 2D 矢量图像将极其复杂，因为这些基本元素不允许您轻松捕获曲线、重叠数据的并集等图形数据。最后一个`Shape`派生类`Path`提供了定义复杂 2D 图形数据的能力，这些数据表示为独立*几何图形*的集合。在定义了这样一个几何图形集合之后，您可以将它们分配给`Path`类的`Data`属性，这些信息将用于渲染您的复杂 2D 图像。

`Data`属性接受一个`System.Windows.Media.Geometry`派生类，该类包含表 28-2 中描述的关键成员。

表 28-2. `System.Windows.Media.Geometry`类型的选择成员

| 成员 | 含义 |
| --- | --- |
| `Bounds` | 建立包含几何图形的当前边界矩形。 |
| `FillContains()` | 确定给定的`Point`（或其他`Geometry`对象）是否在特定`Geometry`派生类的边界内。这对于命中测试计算很有用。 |
| `GetArea()` | 返回`Geometry`派生类型占据的整个区域。 |
| `GetRenderBounds()` | 返回一个`Rect`，其中包含可用于渲染`Geometry`派生类的最小可能矩形。 |
| `Transform` | 为几何图形分配一个`Transform`对象以改变渲染效果。 |

扩展`Geometry`的类（参见表 28-3）看起来非常像它们对应的`Shape`派生类。例如，`EllipseGeometry`具有与`Ellipse`相似的成员。最大的区别在于`Geometry`派生类*不知道*如何直接渲染自己，因为它们不是`UIElement`。相反，`Geometry`派生类仅仅代表一个绘图点数据的集合，这实际上是在说“如果`Path`使用我的数据，我将这样渲染自己。”

表 28-3. `Geometry`派生类

| Geometry 类 | 含义 |
| --- | --- |
| `LineGeometry` | 表示一条直线 |
| `RectangleGeometry` | 表示一个矩形 |
| `EllipseGeometry` | 表示一个椭圆 |
| `GeometryGroup` | 允许您将多个`Geometry`对象组合在一起 |
| `CombinedGeometry` | 允许您将两个不同的`Geometry`对象合并成一个形状 |
| `PathGeometry` | 表示由线条和曲线组成的图形 |

![Image](img/image01664.jpeg) **注意** `Path`并不是 WPF 中唯一可以使用几何图形集合的类。例如，`DoubleAnimationUsingPath`、`DrawingGroup`、`GeometryDrawing`，甚至`UIElement`都可以分别使用`PathGeometry`、`ClipGeometry`、`Geometry`和`Clip`属性来使用几何图形进行渲染。

以下是一个使用了几个`Geometry`派生类型的`Path`。请注意，您将`Path`的`Data`属性设置为一个`GeometryGroup`对象，该对象包含其他`Geometry`派生对象，例如`EllipseGeometry`、`RectangleGeometry`和`LineGeometry`。图 28-5 显示了输出。

```xml
<!-- Path 包含一组几何图形对象，
     通过 Data 属性设置。 -->
<Path Fill = "Orange" Stroke = "Blue" StrokeThickness = "3">
  <Path.Data>
    <GeometryGroup>
      <EllipseGeometry Center = "75,70"
      RadiusX = "30" RadiusY = "30" />
    <RectangleGeometry Rect = "25,55 100 30" />
    <LineGeometry StartPoint="0,0" EndPoint="70,30" />
    <LineGeometry StartPoint="70,30" EndPoint="0,30" />
  </GeometryGroup>
  </Path.Data>
</Path>
```

![9781484213339_Fig28-05.jpg](img/image01949.jpeg)

图 28-5. 包含各种`Geometry`对象的`Path`

图 28-5 中的图像本可以使用前面介绍的`Line`、`Ellipse`和`Rectangle`类来渲染。然而，这会将各种`UIElement`对象放入内存中。当您使用几何图形来建模要绘制内容的绘图点，然后将几何图形集合放入一个可以渲染数据的容器（此处为`Path`）中时，您就减少了内存开销。

现在回想一下，`Path`与`System.Windows.Shapes`的任何其他成员具有相同的继承链，因此能够发送与其他`UIElement`相同的事件通知。因此，如果您在 Visual Studio 项目中定义相同的`<Path>`元素，您只需处理鼠标事件即可确定用户是否单击了扫描线中的任何位置（请记住，Kaxaml 不允许您为您编写的标记处理事件）。

## 路径建模“迷你语言”

在表 28-3 列出的所有类中，`PathGeometry`在 XAML 或代码方面配置起来最为复杂。这是因为`PathGeometry`的每个*段*都由包含各种段和图形的对象组成（例如，`ArcSegment`、`BezierSegment`、`LineSegment`、`PolyBezierSegment`、`PolyLineSegment`、`PolyQuadraticBezierSegment`等）。



以下是一个 `Path` 对象的示例，其 `Data` 属性已设置为由各种图形和线段组成的 `<PathGeometry>`：

```
<Path Stroke="Black" StrokeThickness="1" >
  <Path.Data>
    <PathGeometry>
      <PathGeometry.Figures>
        <PathFigure StartPoint="10,50">
          <PathFigure.Segments>
            <BezierSegment
               Point1="100,0"
               Point2="200,200"
               Point3="300,100"/>
            <LineSegment Point="400,100" />
            <ArcSegment
               Size="50,50" RotationAngle="45"
               IsLargeArc="True" SweepDirection="Clockwise"
               Point="200,100"/>
          </PathFigure.Segments>
        </PathFigure>
      </PathGeometry.Figures>
    </PathGeometry>
  </Path.Data>
</Path>
```

说实话，很少有程序员需要通过直接描述 `Geometry` 或 `PathSegment` 派生类来手动构建复杂的二维图像。在本章后面，你将学习如何将矢量图形转换为可在 XAML 中使用的路径语句。

即使借助这些工具，定义复杂 `Path` 对象所需的 XAML 量也会非常庞大，因为数据包含各种 `Geometry` 或 `PathSegment` 派生类的完整描述。为了生成更简洁紧凑的标记，`Path` 类被设计为能够理解一种专门的“迷你语言”。

例如，你可以将 `Path` 的 `Data` 属性设置为一个字符串字面量，其中包含一系列已知符号和定义要渲染形状的各种值，而不是将其设置为 `Geometry` 和 `PathSegment` 派生类型的集合。以下是一个简单示例，其输出结果如图 28-6 所示：

```
<Path Stroke="Black" StrokeThickness="3"
      Data="M 10,75 C 70,15 250,270 300,175 H 240" />
```

![9781484213339_Fig28-06.jpg](img/image01950.jpeg)

图 28-6。路径迷你语言允许你紧凑地描述 `Geometry`/`PathSegment` 对象模型

`M` 命令（*move* 的缩写）接受一个表示绘图起点的 X,Y 位置。`C` 命令接受一系列绘图点来渲染一条*曲线*（准确来说是三次贝塞尔曲线），而 `H` 则绘制一条*水平*线。

说实话，你需要手动构建或解析包含路径迷你语言指令的字符串字面量的可能性微乎其微。但至少，当你查看 XAML 生成的专用工具时，不会再感到惊讶。如果你有兴趣研究这种特定语法的细节，可以在 .NET Framework 4.6 SDK 文档中查找“路径标记语法”。

## WPF 画刷与画笔

WPF 的每种图形渲染选项（形状、绘图与几何图形以及视觉对象）都广泛使用了*画刷*，它允许你控制二维表面内部的填充方式。WPF 提供了六种不同的画刷类型，它们都继承自 `System.Windows.Media.Brush`。虽然 `Brush` 是抽象类，但表 28-4 中描述的子类几乎可以用于填充任何你能想到的区域。

表 28-4。WPF `Brush` 派生类型

| 画刷类型 | 用途说明 |
| --- | --- |
| `DrawingBrush` | 使用 `Drawing` 派生对象（`GeometryDrawing`、`ImageDrawing` 或 `VideoDrawing`）绘制区域 |
| `ImageBrush` | 使用图像（由 `ImageSource` 对象表示）绘制区域 |
| `LinearGradientBrush` | 使用线性渐变绘制区域 |
| `RadialGradientBrush` | 使用径向渐变绘制区域 |
| `SolidColorBrush` | 绘制单一颜色，通过 `Color` 属性设置 |
| `VisualBrush` | 使用 `Visual` 派生对象（`DrawingVisual`、`Viewport3DVisual` 和 `ContainerVisual`）绘制区域 |

`DrawingBrush` 和 `VisualBrush` 类允许你基于现有的 `Drawing` 或 `Visual` 派生类构建画刷。这些画刷类在你使用 WPF 的其他两种图形选项（绘图或视觉对象）时使用，将在本章后面介绍。

顾名思义，`ImageBrush` 允许你通过设置 `ImageSource` 属性，构建一个显示外部文件或嵌入应用程序资源中图像数据的画刷。其余的画刷类型（`LinearGradientBrush` 和 `RadialGradientBrush`）使用起来相当直接，尽管输入所需的 XAML 可能略显冗长。幸运的是，Visual Studio 支持集成的画刷编辑器，可以轻松生成样式化的画刷。

## 使用 Visual Studio 配置画刷

让我们更新你的 WPF 绘图程序 `RenderingWithShapes`，使用一些更有趣的画刷。到目前为止，你在工具栏上用于渲染数据的三个形状使用的是简单的纯色，因此你可以使用简单的字符串字面量来捕获它们的值。为了增加一点趣味，你现在将使用集成的画刷编辑器。确保初始窗口的 XAML 编辑器是 IDE 中打开的窗口，然后选择 `Ellipse` 元素。现在，在属性窗口中，找到“画刷”类别，然后点击顶部列出的 `Fill` 属性（见图 28-7）。

![9781484213339_Fig28-07.jpg](img/image01951.jpeg)

图 28-7。任何需要画刷的属性都可以使用集成的画刷编辑器进行配置

在画刷编辑器的顶部，你会看到一组所选项目“兼容画刷”的属性（即 `Fill`、`Stroke` 和 `OpacityMask`）。在此之下，你会看到一系列选项卡，允许你配置不同类型的画刷，包括当前的纯色画刷。你可以使用颜色选择器工具以及 ARGB（Alpha、红、绿、蓝，其中“Alpha”控制透明度）编辑器来控制当前画刷的颜色。使用这些滑块和相关的颜色选择区域，你可以创建任何类型的纯色。使用这些工具更改 `Ellipse` 的 `Fill` 颜色，并查看生成的 XAML。你会注意到颜色以十六进制值存储，例如：

```
<Ellipse Fill="#FF47CE47" Height="35" Width="35" />
```

更有趣的是，同一个编辑器允许你配置渐变画刷，用于定义一系列颜色和过渡点。回想一下，这个画刷编辑器提供了一组选项卡，第一个选项卡允许你设置*空画刷*以不渲染输出。其他四个选项卡允许你设置纯色画刷（你刚刚检查过的）、渐变画刷、平铺画刷或图像画刷。

点击渐变画刷按钮，编辑器将显示一些新选项（见图 28-8）。左下角的三个按钮允许你选择线性渐变、径向渐变或反转渐变停止点。最底部的条带会显示每个渐变停止点的当前颜色，每个停止点由条带上的一个“滑块”标记。当你沿着渐变条拖动这些滑块时，可以控制渐变偏移量。


此外，当你点击某个滑块时，可以通过颜色选择器更改该特定渐变停止点的颜色。最后，如果直接点击渐变条，则可以添加额外的渐变停止点。花几分钟时间试用此编辑器，构建一个包含三个渐变停止点的径向渐变画笔，并将其设置为你选择的颜色。图 28-8 展示了你刚刚构建的画笔，使用了三种不同深浅的绿色。

![9781484213339_Fig28-08.jpg](img/image01952.jpeg)

图 28-8。Visual Studio 画笔编辑器允许你构建基本的渐变画笔

完成后，IDE 将使用属性元素语法，用自定义画笔更新你的 XAML，并将其设置到支持画笔的属性上（本例中为 `Ellipse` 的 `Fill` 属性），例如：

```
<Ellipse Height="35" Width="35">
  <Ellipse.Fill>
    <RadialGradientBrush>
      <GradientStop Color="#FF87E71B" Offset="0.589" />
      <GradientStop Color="#FF2BA92B" Offset="0.013" />
      <GradientStop Color="#FF34B71B" Offset="1" />
    </RadialGradientBrush>
  </Ellipse.Fill>
</Ellipse>
```

## 在代码中配置画笔

既然你已经为 `Ellipse` 的 XAML 定义构建了自定义画笔，那么相应的 C# 代码就过时了，因为它仍然会渲染一个纯绿色的圆形。为了同步更新，请修改正确的 `case` 语句，使用你刚刚创建的同一个画笔。以下是必要的更新，它看起来比你预期的要复杂，只是因为你需要通过 `System.Windows.Media.ColorConverter` 类将十六进制值转换为正确的 `Color` 对象（修改后的输出见图 28-9）：

```
case SelectedShape.Circle:
  shapeToRender = new Ellipse() { Height = 35, Width = 35 };

  // 在代码中创建 RadialGradientBrush！
  RadialGradientBrush brush = new RadialGradientBrush();
  brush.GradientStops.Add(new GradientStop(
    (Color)ColorConverter.ConvertFromString("#FF87E71B"), 0.589));
  brush.GradientStops.Add(new GradientStop(
    (Color)ColorConverter.ConvertFromString("#FF2BA92B"), 0.013));
  brush.GradientStops.Add(new GradientStop(
    (Color)ColorConverter.ConvertFromString("#FF34B71B"), 1));

  shapeToRender.Fill = brush;
  break;
```

![9781484213339_Fig28-09.jpg](img/image01953.jpeg)

图 28-9。绘制更具魅力的圆形！

顺便提一下，你可以通过使用 `Colors` 枚举（它会返回一个配置好的 `Color` 对象）将简单的颜色作为第一个构造函数参数来构建 `GradientStop` 对象。

```
GradientStop g = new GradientStop(Colors.Aquamarine, 1);
```

或者，如果你需要更精细的控制，可以传入一个配置好的 `Color` 对象，如下所示：

```
Color myColor = new Color() { R = 200, G = 100, B = 20, A = 40 };
GradientStop g = new GradientStop(myColor, 34);
```

当然，`Colors` 枚举和 `Color` 类并不仅限于渐变画笔。任何时候你需要在代码中表示颜色值时，都可以使用它们。

## 配置钢笔

与画笔相比，*钢笔*是一种用于绘制几何图形边框的对象，或者对于 `Line` 或 `PolyLine` 类而言，是用于绘制线条几何图形本身的对象。具体来说，`Pen` 类允许你绘制指定粗细的线条，该粗细由 `double` 值表示。此外，`Pen` 可以配置与 `Shape` 类中类似的属性，例如起点和终点笔帽、点划线图案等。例如，你可以将以下标记添加到形状中，以定义钢笔属性：

```
<Pen Thickness="10" LineJoin="Round" EndLineCap="Triangle" StartLineCap="Round" />
```

在许多情况下，你不需要直接创建 `Pen` 对象，因为当你为 `Shape` 派生类型（以及其他 `UIElements`）的属性（如 `StrokeThickness`）赋值时，这会间接完成。

然而，在处理 `Drawing` 派生类型（本章稍后介绍）时，构建自定义 `Pen` 对象非常方便。Visual Studio 本身没有钢笔编辑器，但它允许你使用“属性”窗口配置所选项目的所有与描边相关的属性。

## 应用图形变换

为了结束关于使用形状的讨论，我们来谈谈*变换*这个主题。WPF 提供了许多扩展 `System.Windows.Media.Transform` 抽象基类的类。表 28-5 记录了许多关键的现成 `Transform` 派生类。

表 28-5。`System.Windows.Media.Transform` 类型的关键派生类

| 类型 | 含义 |
| --- | --- |
| `MatrixTransform` | 创建一个任意矩阵变换，用于在二维平面上操作对象或坐标系 |
| `RotateTransform` | 在二维 (x, y) 坐标系中，绕指定点顺时针旋转对象 |
| `ScaleTransform` | 在二维 (x, y) 坐标系中缩放对象 |
| `SkewTransform` | 在二维 (x, y) 坐标系中倾斜对象 |
| `TranslateTransform` | 在二维 (x, y) 坐标系中平移（移动）对象 |
| `TransformGroup` | 表示由其他 `Transform` 对象组成的复合 `Transform` |

变换可以应用于任何 `UIElement`（例如，`Shape` 的后代以及 `Button`、`TextBox` 等控件）。使用这些变换类，你可以按给定角度渲染图形数据、在表面上倾斜图像，以及以多种方式展开、收缩或翻转目标项。

![Image](img/image01664.jpeg)

**注意** 虽然变换对象可以在任何地方使用，但在处理 WPF 动画和自定义控件模板时，你会发现它们最为有用。正如你将在本章后面看到的，你可以使用 WPF 动画为自定义控件向最终用户提供视觉提示。

变换（或一组变换）可以通过两个常用属性 `LayoutTransform` 和 `RenderTransform` 分配给目标对象（例如 `Button`、`Path` 等）。

`LayoutTransform` 属性很有用，因为变换发生在元素被渲染到布局管理器*之前*，因此变换不会影响 z 轴排序操作（换句话说，变换后的图像数据不会重叠）。

另一方面，`RenderTransform` 属性发生在项目进入其容器之后，因此元素很可能以相互重叠的方式进行变换，具体取决于它们在容器中的排列方式。

### 初识变换

稍后你将向 `RenderingWithShapes` 项目添加一些变换逻辑。但是，要查看变换对象的实际效果，请打开 Kaxaml（或你的自定义 XAML 编辑器），在根 `<Page>` 或 `<Window>` 中定义一个简单的 `<StackPanel>`，并将 `Orientation` 属性设置为 `Horizontal`。现在，添加以下 `<Rectangle>`，它将使用 `RotateTransform` 对象以 45 度角绘制：

```
<!-- 应用旋转变换的矩形。 -->
<Rectangle Height ="100" Width ="40" Fill ="Red">
  <Rectangle.LayoutTransform>
    <RotateTransform Angle ="45"/>
  </Rectangle.LayoutTransform>
</Rectangle>
```

这是一个使用 `<SkewTransform>` 在表面上倾斜 20 度的 `<Button>`：

```
<!-- 应用倾斜变换的按钮。 -->
<Button Content ="Click Me!" Width="95" Height="40">
  <Button.LayoutTransform>
   <SkewTransform AngleX ="20" AngleY ="20"/>
  </Button.LayoutTransform>
</Button>
```

同样，这里有一个使用 `ScaleTransform` 缩放 20 度的 `<Ellipse>`（注意设置给初始 `Height` 和 `Width` 的值），以及一个应用了一组变换对象的 `<TextBox>`：

```
<



```xml
<!-- 一个缩放至 20%的椭圆。 -->
<Ellipse Fill="Blue" Width="5" Height="5">
  <Ellipse.LayoutTransform>
    <ScaleTransform ScaleX="20" ScaleY="20"/>
  </Ellipse.LayoutTransform>
</Ellipse>

<!-- 一个经过旋转和倾斜的文本框。 -->
<TextBox Text="我也是！" Width="50" Height="40">
  <TextBox.LayoutTransform>
    <TransformGroup>
      <RotateTransform Angle="45"/>
      <SkewTransform AngleX="5" AngleY="20"/>
    </TransformGroup>
  </TextBox.LayoutTransform>
</TextBox>

注意，当应用变换时，你无需手动计算来正确响应命中测试、输入焦点等。WPF 图形引擎会为你处理这些任务。例如，在图 28-10 中，你可以看到`TextBox`仍然对键盘输入有响应。

![9781484213339_Fig28-10.jpg](img/image01954.jpeg)

图 28-10. 图形变换对象的结果

## 变换你的画布数据

现在，让我们将一些变换逻辑整合到你的`RenderingWithShapes`示例中。除了将变换对象应用于单个元素（例如`Rectangle`、`TextBox`等）之外，你还可以将变换对象应用于布局管理器，以变换所有内部数据。例如，你可以将主窗口的整个`<DockPanel>`渲染成一个角度：

```xml
<DockPanel LastChildFill="True">
  <DockPanel.LayoutTransform>
    <RotateTransform Angle="45"/>
  </DockPanel.LayoutTransform>
  ...
</DockPanel>
```

对于这个示例来说，这有点极端，所以让我们添加一个最终的（不那么激进的）功能，允许用户翻转整个`Canvas`及其包含的所有图形。首先，在你的`<ToolBar>`中添加一个最终的`<ToggleButton>`，定义如下：

```xml
<ToggleButton Name="flipCanvas" Click="flipCanvas_Click" Content="翻转画布！"/>
```

在`Click`事件处理程序中，如果这个新的`ToggleButton`被点击，则创建一个`RotateTransform`对象并通过`LayoutTransform`属性将其连接到`Canvas`对象。如果`ToggleButton`未被点击，则通过将该属性设置为`null`来移除变换。

```csharp
private void flipCanvas_Click(object sender, RoutedEventArgs e)
{
  if (flipCanvas.IsChecked == true)
  {
    RotateTransform rotate = new RotateTransform(-180);
    canvasDrawingArea.LayoutTransform = rotate;
  }
  else
  {
    canvasDrawingArea.LayoutTransform = null;
  }
}
```

运行你的应用程序，并在画布区域添加一堆图形。如果你点击新按钮，你会发现形状数据会流出画布的边界！这是因为你还没有定义裁剪区域（参见图 28-11）。

![9781484213339_Fig28-11.jpg](img/image01955.jpeg)

图 28-11. 哎呀！变换后你的数据流到了画布之外！

修复这个问题很简单。无需手动编写复杂的裁剪逻辑代码，只需将`<Canvas>`的`ClipToBounds`属性设置为`true`，这可以防止子元素在父元素的边界之外渲染。如果你再次运行程序，你会发现数据不会溢出画布边界。

```xml
<Canvas ClipToBounds="True" ... >
```

最后需要做的一个小修改是：当你按下切换按钮翻转画布，然后点击画布绘制新形状时，你点击的点*不是*图形数据应用的点。相反，数据会渲染在鼠标光标上方。

要解决这个问题，请查看此示例的解决方案代码。关键在于添加一个最终的布尔成员变量（`isFlipped`），它会在渲染发生之前（通过`RenderTransform`）将相同的变换对象应用于正在绘制的形状。

以下是代码的核心部分：

```csharp
private bool _isFlipped = false;

private void canvasDrawingArea_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
  Shape shapeToRender = null;
  ...

  // isFlipped 是一个私有布尔字段。当切换按钮被点击时，此字段会被切换。
  if (_isFlipped)
  {
    RotateTransform rotate = new RotateTransform(-180);
    shapeToRender.RenderTransform = rotate;
  }

  // 设置 top/left 以在画布中绘制。
  Canvas.SetLeft(shapeToRender, e.GetPosition(canvasDrawingArea).X);
  Canvas.SetTop(shapeToRender, e.GetPosition(canvasDrawingArea).Y);

  // 绘制形状！
  canvasDrawingArea.Children.Add(shapeToRender);
}

private void flipCanvas_Click(object sender, RoutedEventArgs e)
{
  if (flipCanvas.IsChecked == true)
  {
    RotateTransform rotate = new RotateTransform(-180);
    canvasDrawingArea.LayoutTransform = rotate;
  }
  else
  {
    canvasDrawingArea.LayoutTransform = null;
  }
}
```

至此，我们对`System.Windows.Shapes`、画刷和变换的探讨就结束了。在了解如何使用绘图和几何体渲染图形之前，让我们看看如何使用 Visual Studio 来简化处理基本图形的工作。

![Image](img/image01664.jpeg) **源代码** `RenderingWithShapes`项目可以在第 28 章子目录中找到。

## 使用 Visual Studio 变换编辑器

在前面的示例中，你通过手动输入标记和编写一些 C#代码来应用各种变换。虽然这确实很有用，但你会很高兴地知道，最新版本的 Visual Studio 内置了一个集成的变换编辑器。它不如 Expression Blend 中的工具强大，但它确实允许你使用集成工具轻松生成必要的变换标记。回想一下，任何 UI 元素都可以成为变换服务的接收者，包括包含各种 UI 元素的布局系统。为了说明 Visual Studio 变换编辑器的使用，创建一个名为`FunWithTransforms`的新 WPF 应用程序。

### 构建初始布局

首先，使用集成的网格编辑器将你的初始`Grid`分成两列（具体大小无关紧要）。现在，在你的工具箱中找到`StackPanel`控件，并将此元素添加到`Grid`的第一列中，使其占据整个空间，如下所示：

```xml
<Grid>
  <Grid.ColumnDefinitions>
    <ColumnDefinition Width="*"/>
    <ColumnDefinition Width="*"/>
  </Grid.ColumnDefinitions>
  <StackPanel Grid.Row="0" Grid.Column="0"></StackPanel>
</Grid>
```

接下来，在文档大纲面板中选择你的新`StackPanel`，并向`StackPanel`容器中添加三个`Button`控件（参见图 28-12）。

![9781484213339_Fig28-12.jpg](img/image01956.jpeg)

图 28-12. 一个包含`Button`控件的`StackPanel`

现在，一次选择一个`Button`，并将`Content`属性（位于属性窗口的“公共属性”部分）分别更改为`倾斜`、`旋转`和`翻转`。同时，使用属性面板的“名称”区域为每个按钮指定一个合适的名称，例如`btnSkew`、`btnRotate`和`btnFlip`；并使用属性面板的“事件”选项卡，为每个`Button`处理`Click`事件。稍后你将实现这些处理程序。

为了完成 UI，在`Grid`的第二列中创建一个你选择的图形（使用本章中看到的任何技术）。图 28-13 显示了最终布局。这里，有两个`Ellipse`控件被分组到一个名为`myCanvas`的`Canvas`控件中。

![9781484213339_Fig28-13.jpg](img/image01957.jpeg)

图 28-13. 你的变换示例的布局

示例中使用的标记如下所示：

```xml
<Canvas x:Name="myCanvas" Grid.Column="1" Grid.Row="0" Background="AliceBlue">
  <Ellipse Fill="Red" Width="50" Height="50" Canvas.Left="10" Canvas.Top="10"/>
  <Ellipse Fill="Green" Width="50" Height="50" Canvas.Left="70" Canvas.Top="10"/>
</Canvas>
```



```xml
<Canvas>
  <Ellipse HorizontalAlignment="Left" VerticalAlignment="Top" Height="186" Width="92" Stroke="Black" Canvas.Left="20" Canvas.Top="31">
    <Ellipse.Fill>
      <RadialGradientBrush>
        <GradientStop Color="#FF951ED8" Offset="0.215"/>
        <GradientStop Color="#FF2FECB0" Offset="1"/>
      </RadialGradientBrush>
    </Ellipse.Fill>
  </Ellipse>
  <Ellipse HorizontalAlignment="Left" VerticalAlignment="Top" Height="101" Width="110" Stroke="Black" Canvas.Left="122" Canvas.Top="126">
    <Ellipse.Fill>
      <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
        <GradientStop Color="#FFB91DDC" Offset="0.355"/>
        <GradientStop Color="#FFB0381D" Offset="1"/>
      </LinearGradientBrush>
    </Ellipse.Fill>
  </Ellipse>
</Canvas>

## 在设计时应用变换

如前所述，Visual Studio 提供了一个集成的变换编辑器，可以在“属性”面板中找到。找到该区域，并确保展开“变换”部分以查看编辑器的 `RenderTransform` 和 `LayoutTransform` 部分（参见图 28-14）。

![9781484213339_Fig28-14.jpg](img/image01958.jpeg)

图 28-14. 变换编辑器

与“画笔”部分类似，“变换”部分提供了多个选项卡，用于为当前选中的项目配置各种类型的图形变换。表 28-6 描述了每个变换选项，按从左到右评估每个选项卡的顺序列出。

表 28-6. Blend 变换选项

| 变换选项 | 含义 |
| --- | --- |
| 平移 | 允许你在 X、Y 位置上偏移项目的位置。 |
| 旋转 | 允许你在 360 度角度上旋转项目。 |
| 缩放 | 允许你在 X 和 Y 方向上按比例放大或缩小项目。 |
| 倾斜 | 允许你在 X 和 Y 方向上按比例倾斜包含所选项目的边界框。 |
| 中心点 | 当你旋转或翻转对象时，项目会相对于一个固定点移动，该点称为对象的中心点。默认情况下，对象的中心点位于对象的中心；但此变换允许你更改对象的中心点，以便围绕不同的点旋转或翻转对象。 |
| 翻转 | 基于 X 或 Y 中心点翻转所选项目。 |

我建议你以自定义形状为目标，测试每种变换（只需按 `Ctrl+Z` 即可撤销上一步操作）。与“变换属性”面板的许多其他方面一样，每个变换部分都有一组独特的配置选项，随着你的尝试，这些选项会变得相当容易理解。例如，倾斜变换编辑器允许你设置 X 和 Y 的倾斜值，翻转变换编辑器允许你在 X 轴或 Y 轴上翻转，等等。

## 在代码中变换 Canvas

每个 `Click` 事件处理程序的实现将大致相同。你将配置一个变换对象并将其分配给 `myCanvas` 对象。然后，当你运行应用程序时，可以单击按钮以查看应用变换的结果。以下是每个事件处理程序的完整代码（请注意，你正在设置 `LayoutTransform` 属性，以便形状数据保持相对于父容器的位置）：

```csharp
private void btnFlip_Click(object sender, System.Windows.RoutedEventArgs e) {
  myCanvas.LayoutTransform = new ScaleTransform(-1, 1);
}

private void btnRotate_Click(object sender, System.Windows.RoutedEventArgs e) {
  myCanvas.LayoutTransform = new RotateTransform(180);
}

private void btnSkew_Click(object sender, System.Windows.RoutedEventArgs e) {
  myCanvas.LayoutTransform = new SkewTransform(40, -20);
}
```

![Image](img/image01664.jpeg) **源代码** `FunWithTransformations` 项目可以在第 28 章子目录中找到。

## 使用 Drawing 和 Geometry 渲染图形数据

虽然 `Shape` 类型允许你生成任何类型的交互式二维表面，但由于其丰富的继承链，它们会占用相当多的内存开销。尽管 `Path` 类可以通过使用包含的几何图形（而不是大量其他形状的集合）来帮助消除部分开销，但 WPF 提供了一个复杂的绘图和几何编程接口，可以渲染更轻量级的 2D 矢量图像。

此 API 的入口点是抽象的 `System.Windows.Media.Drawing` 类（位于 `PresentationCore.dll` 中），它本身除了定义一个用于保存渲染内容的边界矩形外，几乎不做其他事情。图 28-15 显示，`Drawing` 类的继承链比 `Shape` 轻量得多，因为 `UIElement` 和 `FrameworkElement` 都不在其继承链中。

![9781484213339_Fig28-15.jpg](img/image01959.jpeg)

图 28-15. `Drawing` 类比 `Shape` 更轻量级

WPF 提供了各种扩展 `Drawing` 的类，每个类都代表一种特定的内容绘制方式，如表 28-7 所述。

表 28-7. WPF `Drawing` 派生类型

| 类型 | 含义 |
| --- | --- |
| `DrawingGroup` | 用于将一组独立的 `Drawing` 派生对象组合成单个复合渲染。 |
| `GeometryDrawing` | 用于以非常轻量级的方式渲染 2D 形状。 |
| `GlyphRunDrawing` | 用于使用 WPF 图形渲染服务渲染文本数据。 |
| `ImageDrawing` | 用于将图像文件或几何图形集渲染到边界矩形中。 |
| `VideoDrawing` | 用于播放音频文件或视频文件。此类型只能通过过程代码充分利用。如果你想通过 XAML 播放视频，`MediaPlayer` 类型是更好的选择。 |

由于更轻量级，`Drawing` 派生类型本身不支持处理输入事件，因为它们不是 `UIElement` 或 `FrameworkElement`（尽管可以通过编程方式执行命中测试逻辑）。

`Drawing` 派生类型与 `Shape` 派生类型的另一个关键区别在于，`Drawing` 派生类型没有自我渲染的能力，因为它们并非派生自 `UIElement`！相反，派生类型必须放置在宿主对象（具体来说是 `DrawingImage`、`DrawingBrush` 或 `DrawingVisual`）中才能显示其内容。

`DrawingImage` 允许你将绘图和几何图形放置在 WPF Image 控件中，该控件通常用于显示来自外部文件的数据。`DrawingBrush` 允许你基于绘图及其几何图形构建画笔，以便设置需要画笔的属性。最后，`DrawingVisual` 仅用于图形渲染的“视觉”层，完全由 C# 代码驱动。

虽然使用绘图比使用简单形状稍微复杂一些，但这种将图形组合与图形渲染解耦的方式使得 `Drawing` 派生类型比 `Shape` 派生类型轻量得多，同时仍然保留了关键服务。

## 使用几何图形构建 DrawingBrush

在本章前面，你使用一组几何图形填充了一个 `Path`，如下所示：

```xml
<Path Fill = "Orange" Stroke = "Blue" StrokeThickness = "3">
  <Path.Data>
     <GeometryGroup>
       <EllipseGeometry Center = "75,70" RadiusX = "30" RadiusY = "30" />
       <RectangleGeometry Rect = "25,55 100 30" />
       <LineGeometry StartPoint="0,0" EndPoint="70,30" />
       <LineGeometry StartPoint="70,30" EndPoint="0,30" />
     </GeometryGroup>
    </Path.Data>
</Path>
```

通过这样做，你从 `Path` 获得了交互性，但由于使用了几何图形，它仍然相当轻量级。
```


然而，如果你希望渲染相同的输出，且无需任何（开箱即用的）交互功能，可以将同一个 `<GeometryGroup>` 放入 `DrawingBrush` 中，如下所示：

```
<DrawingBrush>
  <DrawingBrush.Drawing>
    <GeometryDrawing>
      <GeometryDrawing.Geometry>
        <GeometryGroup>
            <EllipseGeometry Center = "75,70"
                             RadiusX = "30" RadiusY = "30" />
            <RectangleGeometry Rect = "25,55 100 30" />
            <LineGeometry StartPoint="0,0" EndPoint="70,30" />
            <LineGeometry StartPoint="70,30" EndPoint="0,30" />
          </GeometryGroup>
        </GeometryDrawing.Geometry>
        <!-- 用于绘制边框的自定义画笔。 -->
        <GeometryDrawing.Pen>
          <Pen Brush="Blue" Thickness="3"/>
        </GeometryDrawing.Pen>
        <!-- 用于填充内部的自定义画刷。 -->
        <GeometryDrawing.Brush>
          <SolidColorBrush Color="Orange"/>
        </GeometryDrawing.Brush>
      </GeometryDrawing>
    </DrawingBrush.Drawing>
</DrawingBrush>
```

当你将一组几何图形放入 `DrawingBrush` 时，还需要建立用于绘制边界的 `Pen` 对象，因为你不再从 `Shape` 基类继承 `Stroke` 属性。此处，你创建了一个 `<Pen>`，其设置与之前 `Path` 示例中的 `Stroke` 和 `StrokeThickness` 值相同。

此外，由于你不再从 `Shape` 继承 `Fill` 属性，你还需要使用属性元素语法来定义一个画刷对象，用于 `<DrawingGeometry>`，此处是一个纯橙色画刷，与之前的 `Path` 设置相同。

## 使用 DrawingBrush 进行绘制

现在你有了一个 `DrawingBrush`，就可以用它来设置任何需要画刷对象的属性值。例如，如果你在 Kaxaml 中编写此标记，可以使用属性元素语法将你的绘图绘制到整个 `Page` 表面，如下所示：

```
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <Page.Background>
    <!-- 与上面相同的 DrawingBrush。 -->
    <DrawingBrush>
      ...
    </DrawingBrush>
  </Page.Background>
</Page>
```

或者，你可以使用这个 `<DrawingBrush>` 来设置其他兼容画刷的属性，例如 `Button` 的 `Background` 属性：

```
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <Button Height="100" Width="100">
  <Button.Background>
    <!-- 与上面相同的 DrawingBrush。 -->
    <DrawingBrush>
        ...
    </DrawingBrush>
  </Button.Background>
  </Button>
</Page>
```

无论你用自定义的 `<DrawingBrush>` 设置哪个兼容画刷的属性，关键在于，你渲染的二维矢量图像比使用形状渲染的相同二维图像开销要小得多。

## 在 DrawingImage 中包含绘图类型

`DrawingImage` 类型允许你将绘图几何图形插入到 WPF 的 `<Image>` 控件中。请看以下示例：

```
<Page
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <Image Height="100" Width="100">
    <Image.Source>
      <DrawingImage>
        <DrawingImage.Drawing>
          <GeometryDrawing>
            <GeometryDrawing.Geometry>
              <GeometryGroup>
                  <EllipseGeometry Center = "75,70"
                                   RadiusX = "30" RadiusY = "30" />
                  <RectangleGeometry Rect = "25,55 100 30" />
                  <LineGeometry StartPoint="0,0" EndPoint="70,30" />
                  <LineGeometry StartPoint="70,30" EndPoint="0,30" />
                </GeometryGroup>
              </GeometryDrawing.Geometry>

              <!-- 用于绘制边框的自定义画笔。 -->
              <GeometryDrawing.Pen>
                <Pen Brush="Blue" Thickness="3"/>
              </GeometryDrawing.Pen>

              <!-- 用于填充内部的自定义画刷。 -->
              <GeometryDrawing.Brush>
                <SolidColorBrush Color="Orange"/>
              </GeometryDrawing.Brush>
            </GeometryDrawing>
          </DrawingImage.Drawing>
        </DrawingImage>
     </Image.Source>
    </Image>
</Page>
```

在这种情况下，你的 `<GeometryDrawing>` 被放入了一个 `<DrawingImage>` 中，而不是 `<DrawingBrush>`。使用这个 `<DrawingImage>`，你可以设置 `Image` 控件的 `Source` 属性。

## 处理矢量图像

你可能会同意，让图形艺术家使用 Visual Studio 提供的工具和技术来创建复杂的基于矢量的图像是相当具有挑战性的。图形艺术家有自己的工具集，可以生成令人惊叹的矢量图形。无论是 Visual Studio 还是其配套的 Expression Blend for Visual Studio，都不具备那种设计能力。在将矢量图像导入 WPF 应用程序之前，必须将它们转换为 `Path` 表达式。此时，你可以使用 Visual Studio 针对生成的对象模型进行编程。

![Image](img/image01664.jpeg) **注意** 本书之前的版本演示了一个名为 Expression Design 的软件包。Expression Design 是 Expression Studio 中的产品之一，遗憾的是整个套件已不再更新。虽然如果你有 MSDN 订阅仍然可以访问该软件，但在本书的这一版中，我使用开源软件和一个打印机技巧将矢量图形转换为 XAML 渲染所需的路径信息。所使用的图像（`laser_sign.svg`）以及导出的路径（`laser_sign.xaml`）数据都包含在下载文件的 `第 28 章` 文件夹中。该图像最初来自维基百科，位于此文章：`https://en.wikipedia.org/wiki/Hazard_symbol`。

### 将示例矢量图形文件转换为 XAML

在将复杂的图形数据（例如矢量图形）导入 WPF 应用程序之前，你需要将图形转换为路径数据。作为如何执行此操作的示例，从一个示例 `.svg` 图像文件开始，例如前面注释中提到的激光标志。然后下载并安装一个名为 Inkscape 的开源工具（位于 `www.inkscape.org`）。使用 Inkscape，从章节下载文件中打开 `laser_sign.svg` 文件。你应该会看到类似于图 28-16 的内容。

![9781484213339_Fig28-16.jpg](img/image01960.jpeg)

图 28-16。InkScape 中的激光标志示例图形

![Image](img/image01664.jpeg) **注意** ImageMagick（`www.ImageMagick.org`）也是一个非常好的免费图像处理工具。不幸的是，你即将学到的技巧在 Windows 10 上无法与 ImageMagick 配合使用。

接下来的步骤起初看起来有点奇怪，但一旦你习惯了这种奇怪之处，就会发现这是一种将矢量图像转换为 XAML 的简单方法。当你将图像调整到满意状态后，选择“文件”![image](img/image01665.jpeg) “打印”菜单选项。接下来，选择 Microsoft XPS Document Writer 作为打印机目标，然后点击“打印”（参见图 28-17）。在下一个屏幕上，输入文件名并选择文件保存位置，然后点击“保存”。现在你有了一个完整的 `*.xps`（或 `*.oxps`）文件。

![Image](img/image01664.jpeg) **注意** 根据系统配置的多个变量，生成的文件将具有 `.xps` 或 `.oxps` 扩展名。无论哪种方式，处理过程都是相同的。

![9781484213339_Fig28-17.jpg](img/image01961.jpeg)

图 28-17。将图形打印到 Microsoft XPS Document Writer

`*.xps` 和 `*.oxps` 格式实际上是一个 zip 文件。将文件的扩展名重命名为 `.zip`。



使用 `zip` 解压后，你可以在文件资源管理器（或 7-zip，或你喜欢的归档工具）中打开该文件。你会看到它包含如图 28-18 所示的层级结构。

![9781484213339_Fig28-18.jpg](img/image01962.jpeg)

图 28-18. 打印的 XPS 文件的文件夹层级

你需要的文件位于 `Pages` 目录（`Documents/1/Pages`）中，名为 `1.fpage`。用文本编辑器打开该文件，复制除 `<FixedPage>` 开始和结束标签之外的所有内容。然后可以将路径数据复制到你之前编写的 `MyXAMLPad` 中，并放置在主窗口的 `Canvas` 内。点击 `View XAML` 按钮，你将看到矢量图形在 XAML 中重现！图 28-19 展示了使用 `MyXamlPad` 渲染后的图像。

![9781484213339_Fig28-19.jpg](img/image01963.jpeg)

图 28-19. 在 XAML 中渲染的矢量图形

## 将图形数据导入 WPF 项目

此时，创建一个名为 `InteractiveLaserSign` 的新 WPF 应用程序。将窗口的尺寸调整为以下 `height` 和 `width`，删除初始的 `Grid` 控件，并将其替换为 `Canvas`：

```xml
<Window x:Class="InteractiveTeddyBear.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="625" Width="675">
  <Canvas>
  </Canvas>
</Window>
```

从 `MyXamlPad` 复制整个 XAML（不包括外层的 `Canvas`），然后粘贴到 `MainWindow Canvas` 控件中。在设计模式下查看窗口，你将看到标志在你的应用程序中重现！

如果查看文档大纲，你会发现每个 XAML 元素都存在且已计入。这里的目标是定位其中的几条线，并为每个项目命名。虽然你可以手动查找正确的对象（这会非常繁琐），但更好的方法是使用可视化设计器点击这些项目。这将自动在文档大纲编辑器中高亮显示正确的节点。这个特定的图形使用两个对象来构成每条线，因此点击图形中的一条线，查看它在文档编辑器中的位置。检查上下方的对象，找出哪一对是匹配的，然后将它们命名为 `Line1_1` 和 `Line1_2`。对另一条线重复此过程，并将这对线命名为 `Line2_1` 和 `Line2_2`。为了使交互更容易，通过在文档大纲中选择对象，在属性中选择 `Brush`，并更改颜色（就像本章前面所做的那样），将 `Line1_1` 和 `Line2_1` 的 `Brush` 更改为黑色以外的另一种颜色。

## 与标志交互

现在，你将处理对象的点击事件。在设计器上选择 `Line1_1` 和 `Line2_1`，激活属性窗口的事件区域，并根据需要输入事件处理程序名称。对于当前示例，为每个对象处理 `MouseLeftButtonDown` 事件，每次指定一个唯一的方法名称。

以下是一些简单的 C# 代码，当点击每个对象时，这些代码将改变其外观和感觉（如果你不想输入此处看到的所有代码，可以简单地为每个处理程序添加一个 `MessageBox.Show()` 语句，并显示一条合适的消息）：

```csharp
private void Line1_1_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
  // 点击时更改颜色。
  Line1_2.Fill = new SolidColorBrush(Colors.Red);
}

private void Line2_1_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
  // 点击时模糊。
  System.Windows.Media.Effects.BlurEffect blur =
    new System.Windows.Media.Effects.BlurEffect();
  blur.Radius = 10;
  Line2_1.Effect = blur;
}
```

现在，运行你的应用程序。点击线条以查看效果。结果应类似于图 28-20。

![9781484213339_Fig28-20.jpg](img/image01964.jpeg)

图 28-20. 与复杂图形数据交互

你现在了解了为复杂图形生成路径数据的过程，以及如何在代码中与图形数据交互。你可能会同意，专业图形设计师生成复杂图形数据并将其导出为 XAML 的能力非常强大。一旦生成了图形数据，开发人员就可以导入标记并针对对象模型进行编程。

![Image](img/image01664.jpeg) **源代码** `InteractiveLaserSign` 项目可以在 `Chapter 28` 子目录中找到。

## 使用视觉层渲染图形数据

使用 WPF 渲染图形数据的最后一种选择称为*视觉层*。如前所述，你只能通过代码访问此层（它不适用于 XAML）。虽然绝大多数 WPF 应用程序使用形状、图形和几何体就能很好地工作，但视觉层确实提供了渲染大量图形数据的最快可能方式。奇怪的是，当你需要在非常大的区域上渲染单个图像时，这个非常底层的图形层也很有用。例如，如果你需要用纯静态图像填充窗口的背景，视觉层是最快的方法。如果你需要根据用户输入或其他因素非常快速地切换窗口背景，它也可能很有用。

我们不会花太多时间深入探讨 WPF 编程这一方面的细节，但让我们构建一个小示例程序来说明基础知识。

### Visual 基类及其派生子类

抽象的 `System.Windows.Media.Visual` 类类型提供了一组最小的服务（渲染、命中测试、变换）来渲染图形，但它不支持额外的非视觉服务，这可能导致代码膨胀（输入事件、布局服务、样式和数据绑定）。请注意 图 28-21 中所示的 `Visual` 类型的简单继承链。

![9781484213339_Fig28-21.jpg](img/image01965.jpeg)

图 28-21. `Visual` 类型提供基本的命中测试、坐标变换和边界框计算

鉴于 `Visual` 是一个抽象基类，你需要使用其中一个派生类型来执行实际的渲染操作。WPF 提供了几个子类，包括 `DrawingVisual`、`Viewport3DVisual` 和 `ContainerVisual`。

在此示例中，你将只关注 `DrawingVisual`，这是一个轻量级的绘图类，用于渲染形状、图像或文本。

### 初步了解 DrawingVisual 类的使用

要使用 `DrawingVisual` 将数据渲染到表面上，你需要执行以下基本步骤：

*   从 `DrawingVisual` 类获取一个 `DrawingContext` 对象。
*   使用 `DrawingContext` 渲染图形数据。

这两个步骤是将一些数据渲染到表面所需的最低要求。但是，如果你希望渲染的图形数据能够响应命中测试计算（这对于添加用户交互性很重要），你还需要执行以下额外步骤：

*   更新你正在其上渲染的容器所维护的逻辑树和可视化树。
*   重写 `FrameworkElement` 类中的两个虚方法，允许容器获取你已创建的可视化数据。

稍后你将检查这最后两个步骤。首先，为了说明如何使用 `DrawingVisual` 类渲染 2D 数据，请使用 Visual Studio 创建一个名为 `RenderingWithVisuals` 的新 WPF 应用程序。你的第一个目标是使用 `DrawingVisual` 动态地将数据分配给 WPF `Image` 控件。首先更新窗口的 XAML，如下所示：

```xml
<Window x:Class="RenderingWithVisuals.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.
```



```xml
<Window x:Class="RenderingWithVisuals.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="视觉层趣味示例" Height="350" Width="525"
        Loaded="Window_Loaded" WindowStartupLocation="CenterScreen">
    <StackPanel Background="AliceBlue" Name="myStackPanel">
        <Image Name="myImage" Height="80"/>
    </StackPanel>
</Window>
```

请注意，你的 `<Image>` 控件尚未设置 `Source` 值，因为该操作将在运行时进行。同时，你正在处理窗口的 `Loaded` 事件，该事件将使用 `DrawingBrush` 对象来构建内存中的图形数据。以下是 `Loaded` 事件处理程序的实现：

```csharp
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    const int TextFontSize = 30;

    // 创建一个 System.Windows.Media.FormattedText 对象。
    FormattedText text = new FormattedText("你好，视觉层！",
        new System.Globalization.CultureInfo("en-us"),
        FlowDirection.LeftToRight,
        new Typeface(this.FontFamily, FontStyles.Italic,
                      FontWeights.DemiBold, FontStretches.UltraExpanded),
        TextFontSize,
        Brushes.Green);

    // 创建一个 DrawingVisual，并获取 DrawingContext。
    DrawingVisual drawingVisual = new DrawingVisual();
    using(DrawingContext drawingContext = drawingVisual.RenderOpen())
    {
        // 现在，调用 DrawingContext 的任何方法来渲染数据。
        drawingContext.DrawRoundedRectangle(Brushes.Yellow, new Pen(Brushes.Black, 5),
            new Rect(5, 5, 450, 100), 20, 20);
        drawingContext.DrawText(text, new Point(20, 20));
    }

    // 使用 DrawingVisual 中的数据动态生成位图。
    RenderTargetBitmap bmp = new RenderTargetBitmap(500, 100, 100, 90,
        PixelFormats.Pbgra32);
    bmp.Render(drawingVisual);

    // 设置 Image 控件的 Source！
    myImage.Source = bmp;
}
```

这段代码引入了许多新的 WPF 类，我将在此简要说明（如果你感兴趣，请务必查阅 .NET Framework 4.6 SDK 文档以获取完整细节）。该方法首先创建一个新的 `FormattedText` 对象，该对象表示你正在构建的内存图像中的文本部分。如你所见，构造函数允许你指定许多属性，例如字体大小、字体系列、前景色以及文本本身。

接下来，你通过对 `DrawingVisual` 实例调用 `RenderOpen()` 来获取必要的 `DrawingContext` 对象。在这里，你将一个带颜色的圆角矩形渲染到 `DrawingVisual` 中，然后渲染格式化文本。在这两种情况下，你都是使用硬编码值将图形数据放入 `DrawingVisual` 中，这对于生产环境来说未必是个好主意，但对于这个简单的测试来说已经足够了。

![图像](img/image01664.jpeg)

**注意** 请务必查阅 .NET Framework 4.6 SDK 文档中的 `DrawingContext` 类，以查看所有渲染成员。如果你以前使用过 Windows Forms 的 `Graphics` 对象，那么 `DrawingContext` 看起来应该非常相似。

最后几条语句将 `DrawingVisual` 映射到 `RenderTargetBitmap` 对象，该对象是 `System.Windows.Media.Imaging` 命名空间的成员。这个类会接收一个视觉对象并将其转换为内存中的位图图像。在此之后，你设置 `Image` 控件的 `Source` 属性，果然，你将在图 28-22 中看到输出。

![9781484213339_Fig28-22.jpg](img/image01966.jpeg)

图 28-22. 使用视觉层渲染内存中的位图

![图像](img/image01664.jpeg)

**注意** `System.Windows.Media.Imaging` 命名空间包含许多额外的编码类，这些类允许你将内存中的 `RenderTargetBitmap` 对象以多种格式保存到物理文件中。请查看 `JpegBitmapEncoder` 类（及其同类）以获取更多信息。

## 将视觉数据渲染到自定义布局管理器

虽然使用 `DrawingVisual` 在 WPF 控件的背景上绘制很有趣，但更常见的做法是构建一个自定义布局管理器（如 `Grid`、`StackPanel`、`Canvas` 等），该管理器在内部使用视觉层来渲染其内容。创建了这样的自定义布局管理器后，你可以将其插入到普通的 `Window`（或 `Page`、`UserControl`）中，使 UI 的一部分使用高度优化的渲染代理，而宿主 `Window` 的非关键部分则使用形状和绘图来处理剩余的图形数据。

如果你不需要专用布局管理器提供的额外功能，你可以选择简单地扩展 `FrameworkElement`，它确实具有包含视觉项的必要基础结构。为了说明如何实现这一点，在你的项目中插入一个名为 `CustomVisualFrameworkElement` 的新类。让此类继承自 `FrameworkElement`，并导入 `System.Windows`、`System.Windows.Input` 和 `System.Windows.Media` 命名空间。

该类将维护一个 `VisualCollection` 类型的成员变量，其中包含两个固定的 `DrawingVisual` 对象（当然，你可以通过鼠标操作向此集合添加新成员，但本示例将保持简单）。使用以下新功能更新你的类：

```csharp
class CustomVisualFrameworkElement : FrameworkElement
{
    // 我们正在构建的所有视觉对象的集合。
    VisualCollection theVisuals;

    public CustomVisualFrameworkElement()
    {
        // 用几个 DrawingVisual 对象填充 VisualCollection。
        // 构造函数参数表示视觉对象的所有者。
        theVisuals = new VisualCollection(this);
        theVisuals.Add(AddRect());
        theVisuals.Add(AddCircle());
    }
    private Visual AddCircle()
    {
        DrawingVisual drawingVisual = new DrawingVisual();

        // 获取 DrawingContext 以创建新的绘图内容。
        using (DrawingContext drawingContext = drawingVisual.RenderOpen())
        {
            // 创建一个圆形并在 DrawingContext 中绘制它。
            Rect rect = new Rect(new Point(160, 100), new Size(320, 80));
            drawingContext.DrawEllipse(Brushes.DarkBlue, null, new Point(70, 90), 40, 50);
        }
        return drawingVisual;
    }
    private Visual AddRect()
    {
        DrawingVisual drawingVisual = new DrawingVisual();
        using (DrawingContext drawingContext = drawingVisual.RenderOpen())
        {
            Rect rect = new Rect(new Point(160, 100), new Size(320, 80));
            drawingContext.DrawRectangle(Brushes.Tomato, null, rect);
        }
        return drawingVisual;
    }
}
```

现在，在你可以将此自定义 `FrameworkElement` 用于 `Window` 之前，你必须重写前面提到的两个关键虚方法，WPF 在渲染过程中会在内部调用这两个方法。`GetVisualChild()` 方法从子元素集合中返回指定索引处的子元素。只读属性 `VisualChildrenCount` 返回此视觉集合中视觉子元素的数量。这两个方法都很容易实现，因为你可以将实际工作委托给 `VisualCollection` 成员变量。

```csharp
protected override int VisualChildrenCount
{
    get { return theVisuals.Count; }
}

protected override Visual GetVisualChild(int index)
{
    // 值必须大于零，因此进行合理性检查。
    if (index < 0 || index >= theVisuals.Count)
    {
        throw new ArgumentOutOfRangeException();
    }
    return theVisuals[index];
}
```

你现在已经具备了测试自定义类所需的功能。更新 `Window` 的 XAML 描述，将一个 `CustomVisualFrameworkElement` 对象添加到现有的 `StackPanel` 中。这样做需要你构建一个自定义的 XML 命名空间，该命名空间映射到你的 .NET 命名空间。

```xml
<Window x:Class="RenderingWithVisuals.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.
```



```xml
<Window x:Class="BinaryResourcesApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:custom="clr-namespace:RenderingWithVisuals"
        Title="视觉层趣味编程" Height="350" Width="525"
        Loaded="Window_Loaded" WindowStartupLocation="CenterScreen">
    <StackPanel Background="AliceBlue" Name="myStackPanel">
        <Image Name="myImage" Height="80"/>
        <custom:CustomVisualFrameworkElement/>
    </StackPanel>
</Window>
```

如果一切顺利，运行程序时你应该会看到类似图 28-23 的内容。

![9781484213339_Fig28-23.jpg](img/image01967.jpeg)

图 28-23. 使用视觉层将数据渲染到自定义的 `FrameworkElement`

## 响应命中测试操作

由于 `DrawingVisual` 不具备 `UIElement` 或 `FrameworkElement` 的任何基础设施，你需要通过编程方式添加计算命中测试操作的能力。幸运的是，由于*逻辑树*和*可视化树*的概念，这在视觉层中相当容易实现。事实证明，当你编写一段 XAML 时，本质上是在构建一个元素的逻辑树。然而，每个逻辑树背后都有一个更丰富的描述，称为可视化树，其中包含更低级的渲染指令。

第 29 章将更详细地探讨这些树，但目前只需理解，在你将这些自定义视觉对象注册到这些数据结构之前，你将无法执行命中测试操作。幸运的是，`VisualCollection` 容器会代你完成这项工作（这也解释了为什么需要将自定义 `FrameworkElement` 的引用作为构造函数参数传入）。

首先，更新 `CustomVisualFrameworkElement` 类，使用标准 C# 语法在类构造函数中处理 `MouseDown` 事件，如下所示：

```csharp
this.MouseDown += MyVisualHost_MouseDown;
```

该处理程序的实现将调用 `VisualTreeHelper.HitTest()` 方法来检查鼠标是否位于某个渲染视觉对象的边界内。为此，你需要将一个 `HitTestResultCallback` 委托作为参数传递给 `HitTest()`，该委托将执行计算。如果你点击一个视觉对象，它将在倾斜渲染和原始渲染之间切换。将以下方法添加到你的 `CustomVisualFrameworkElement` 类中：

```csharp
void MyVisualHost_MouseDown(object sender, MouseButtonEventArgs e)
{
    // 确定用户点击的位置。
    Point pt = e.GetPosition((UIElement)sender);

    // 通过委托调用辅助函数，检查是否点击了某个视觉对象。
    VisualTreeHelper.HitTest(this, null,
        new HitTestResultCallback(myCallback), new PointHitTestParameters(pt));
}

public HitTestResultBehavior myCallback(HitTestResult result)
{
    // 如果点击了视觉对象，则在倾斜渲染和正常渲染之间切换。
    if (result.VisualHit.GetType() == typeof(DrawingVisual))
    {
        if (((DrawingVisual)result.VisualHit).Transform == null)
        {
            ((DrawingVisual)result.VisualHit).Transform = new SkewTransform(7, 7);
        }
        else
        {
            ((DrawingVisual)result.VisualHit).Transform = null;
        }
    }

    // 告诉 HitTest() 停止深入可视化树。
    return HitTestResultBehavior.Stop;
}
```

现在，再次运行你的程序。你应该能够点击任一渲染的视觉对象，并看到变换效果！虽然这只是一个使用 WPF 视觉层的非常简单的例子，但请记住，你可以像使用 XAML 时一样，使用相同的画笔、变换、钢笔和布局管理器。因此，你已经对使用这些 `Visual` 派生类有了相当的了解。

![Image](img/image01664.jpeg) **源代码** `RenderingWithVisuals` 项目可以在第 28 章子目录中找到。

至此，我们对 Windows Presentation Foundation 图形渲染服务的研究就告一段落了。

虽然你学到了许多有趣的主题，但事实上，你仅仅触及了 WPF 图形能力的皮毛。我将把深入探索形状、绘图、画笔、变换和视觉对象（当然，在剩余的 WPF 章节中，你还会看到这些主题的一些额外细节）的任务交给你。

## 总结

由于 Windows Presentation Foundation 是一个图形密集型的 GUI API，因此我们拥有多种渲染图形输出的方式也就不足为奇了。本章首先探讨了 WPF 应用程序实现这一目标的三种方式（形状、绘图和视觉对象），并讨论了各种渲染基元，如画笔、钢笔和变换。

请记住，当你需要构建交互式 2D 渲染时，形状使过程变得非常简单。然而，静态、非交互式的渲染可以通过使用绘图和几何图形以更优化的方式进行渲染，而视觉层（仅在代码中可访问）则为你提供了最大的控制和性能。

# 第 29 章

![image](img/image01666.jpeg)

## WPF 资源、动画、样式和模板

本章将向你介绍三个重要且相互关联的主题，这些主题将加深你对 Windows Presentation Foundation (WPF) API 的理解。首先要了解的是*逻辑资源*的作用。你将看到，逻辑资源（也称为*对象资源*）系统是一种在 WPF 应用程序中命名和引用常用对象的方式。虽然逻辑资源通常用 XAML 编写，但也可以在过程代码中定义。

接下来，你将学习如何定义、执行和控制动画序列。与你可能认为的不同，WPF 动画并不仅限于视频游戏或多媒体应用程序。在 WPF API 下，动画可以微妙到让按钮在获得焦点时发光，也可以扩展到放大 `DataGrid` 中选定行的大小。理解动画是构建自定义控件模板的关键方面（正如你将在本章后面看到的）。

然后，你将探索 WPF 样式和模板的作用。与使用 CSS 或 ASP.NET 主题引擎的网页非常相似，WPF 应用程序可以为一系列控件定义通用的外观和感觉。你可以在标记中定义这些样式，并将其存储为对象资源以供以后使用，还可以在运行时动态应用它们。最后的示例将教你如何构建自定义控件模板。

## 理解 WPF 资源系统

你的第一个任务是研究嵌入和访问应用程序资源的主题。WPF 支持两种类型的资源。第一种是*二进制资源*，这类资源通常包括大多数程序员在传统意义上认为是资源的项目（嵌入的图像文件或声音剪辑、应用程序使用的图标等）。

第二种类型称为*对象资源*或*逻辑资源*，它表示一个命名的 .NET 对象，可以在整个应用程序中打包和重用。虽然任何 .NET 对象都可以打包为对象资源，但逻辑资源在处理任何类型的图形数据时特别有用，因为你可以定义常用的图形基元（画笔、钢笔、动画等），并在需要时引用它们。

## 使用二进制资源

在我们讨论对象资源之前，让我们快速了解一下如何将*二进制资源*（如图标或图像文件，例如公司徽标或用于动画的图像）打包到你的应用程序中。如果你想跟着操作，请使用 Visual Studio 创建一个名为 `BinaryResourcesApp` 的新 WPF 应用程序。更新初始窗口的标记以处理 Window 的 `Loaded` 事件，并使用 `DockPanel` 作为布局根，如下所示：

```xml
<Window x:Class="BinaryResourcesApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="BinaryResourcesApp" Height="350" Width="525">
    <DockPanel>
        <!-- 窗口内容放在这里 -->
    </DockPanel>
</Window>
```



`microsoft.com/winfx/2006/xaml" xmlns:d="http://schemas.microsoft.com/expression/blend/2008" xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" xmlns:local="clr-namespace:BinaryResourcesApp" mc:Ignorable="d" Title="Fun with Binary Resources" Height="500" Width="649" Loaded="MainWindow_OnLoaded"> <DockPanel LastChildFill="True"> </DockPanel> </Window>`

现在，假设你的应用程序需要根据用户输入，在窗口的某个部分显示三个图像文件之一。WPF 的 `Image` 控件不仅可以显示典型的图像文件（`*.bmp`、`*.gif`、`*.ico`、`*.jpg`、`*.png`、`*.wdp` 或 `*.tiff`），还可以显示 `DrawingImage` 中的数据（如第 28 章所述）。你可以为窗口构建一个 UI，其中包含一个 `DockPanel`，里面有一个带有“上一张”和“下一张”按钮的简单工具栏。在此工具栏下方，你可以放置一个 `Image` 控件，该控件当前未设置 `Source` 属性值，如下所示：

```
<Window x:Class="BinaryResourcesApp.MainWindow"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:BinaryResourcesApp"
    mc:Ignorable="d"
  Title="Fun with Binary Resources" Height="500" Width="649">
  Loaded="MainWindow_OnLoaded">

  <DockPanel LastChildFill="True">
    <ToolBar Height="60" Name="picturePickerToolbar" DockPanel.Dock="Top">
      <Button x:Name="btnPreviousImage" Height="40" Width="100" BorderBrush="Black"
              Margin="5" Content="Previous" Click="btnPreviousImage_Click"/>
      <Button x:Name="btnNextImage" Height="40" Width="100" BorderBrush="Black"
              Margin="5" Content="Next" Click="btnNextImage_Click"/>
    </ToolBar>

    <!-- 我们将在代码中填充此 Image 控件。 -->
    <Border BorderThickness="2" BorderBrush="Green">
      <Image x:Name="imageHolder" Stretch="Fill" />
    </Border>
  </DockPanel>
</Window>
```

请注意，每个 `Button` 对象的 `Click` 事件都已处理。假设你已使用 IDE 处理了这些事件，那么你的 C# 代码文件中将有三个空方法。那么，如何编写 `Click` 事件处理程序来循环显示图像数据呢？更重要的是，你是希望将图像数据放在用户的硬盘上，还是嵌入到编译后的程序集中？让我们来探讨一下你的选择。

## 在项目中包含松散资源文件

假设你想将图像文件作为松散文件集，放置在应用程序安装路径的子目录中。使用 Visual Studio 的解决方案资源管理器，你可以右键单击项目节点，然后选择“添加”![image](img/image01665.jpeg)“新建文件夹”菜单选项来创建这样一个子目录，并将其命名为 `Images`。

现在，右键单击此文件夹，选择“添加”![image](img/image01665.jpeg)“现有项”菜单选项，将图像文件复制到新的子目录中。在本项目的可下载源代码中，你会找到三个图像文件，分别名为 `Deer.jpg`、`Dogs.jpg` 和 `Welcome.jpg`，你可以将它们包含在此项目中，也可以添加你选择的三个图像文件。图 29-1 显示了当前的设置。

![9781484213339_Fig29-01.jpg](img/image01968.jpeg)

图 29-1。WPF 项目中包含图像数据的新子目录

### 配置松散资源

当你希望 Visual Studio 将项目内容复制到输出目录时，需要使用“属性”窗口调整一些设置。为了确保 `\Images` 文件夹的内容被复制到 `\bin\Debug` 文件夹，首先在解决方案资源管理器中选择每个图像。

现在，在仍选中这些图像的情况下，使用“属性”窗口将“生成操作”属性设置为 `Content`，并将“复制到输出目录”属性设置为 `Copy always`（参见图 29-2）。

![Image](img/image01664.jpeg) **注意** 你也可以选择 `Copy if Newer`，如果你正在构建包含大量内容的大型项目，这将节省时间。对于此示例，`Copy always` 完全可行。

![9781484213339_Fig29-02.jpg](img/image01969.jpeg)

图 29-2。配置图像数据以复制到输出目录

如果重新编译程序，现在可以单击解决方案资源管理器的“显示所有文件”按钮，并在 `\bin\Debug` 目录下查看复制的 `Image` 文件夹（你可能需要单击“刷新”按钮）。参见图 29-3。

![9781484213339_Fig29-03.jpg](img/image01970.jpeg)

图 29-3。复制的数据

### 以编程方式加载图像

WPF 提供了一个名为 `BitmapImage` 的类，它属于 `System.Windows.Media.Imaging` 命名空间。此类允许你从图像文件加载数据，该文件的位置由 `System.Uri` 对象表示。现在是时候处理窗口的 `Loaded` 事件了，用一个 `List<T>` 填充 `BitmapImages`，如下所示：

```
public partial class MainWindow : Window
{
    // BitmapImage 文件的列表。
    List<BitmapImage> _images = new List<BitmapImage>();

    // 列表中的当前位置。
    private int _currImage = 0;
    private const int MAX_IMAGES = 2;
    private void MainWindow_OnLoaded(object sender, RoutedEventArgs e)
    {
        try
        {
            string path = Environment.CurrentDirectory;

            // 在窗口加载时加载这些图像。
            _images.Add(new BitmapImage(new Uri($@"{path}\Images\Deer.jpg")));
            _images.Add(new BitmapImage(new Uri($@"{path}\Images\Dogs.jpg")));
            _images.Add(new BitmapImage(new Uri($@"{path}\Images\Welcome.jpg")));

            // 显示 List<> 中的第一张图像。
            imageHolder.Source = _images[_currImage];
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
        }
    }
...
}
```

请注意，此类还定义了一个 `int` 成员变量（`_currImage`），它将允许 `Click` 事件处理程序循环遍历 `List<T>` 中的每个项，并通过设置 `Source` 属性将其显示在 `Image` 控件中。（此处，你的 `Loaded` 事件处理程序将 `Source` 属性设置为 `List<T>` 中的第一张图像。）此外，你的 `MAX_IMAGES` 常量将允许你在遍历列表时测试上限和下限。以下是实现此功能的 `Click` 处理程序：

```
private void btnPreviousImage_Click(object sender, RoutedEventArgs e)
{
    if (--_currImage < 0)
        _currImage = MAX_IMAGES;
    imageHolder.Source = _images[_currImage];
}

private void btnNextImage_Click(object sender, RoutedEventArgs e)
{
    if (++_currImage > MAX_IMAGES)
        _currImage = 0;
    imageHolder.Source = _images[_currImage];
}
```

此时，你可以运行程序并浏览每张图片。

## 嵌入应用程序资源

如果你更希望将图像文件作为二进制资源直接编译到 .NET 程序集中，请在解决方案资源管理器中选择图像文件（位于 `\Images` 文件夹中，而不是 `\bin\Debug\Images` 文件夹中）。然后将“生成操作”属性更改为 `Resource`，并将“复制到输出目录”属性更改为 `Do not copy`（参见图 29-4）。

![9781484213339_Fig29-04.jpg](img/image01971.jpeg)

图 29-4。将图像配置为嵌入资源

现在，使用 Visual Studio 的“生成”菜单，选择“清理解决方案”选项以清除 `\bin\Debug\Images` 的当前内容，然后重新生成项目。刷新解决方案资源管理器，并观察 `\bin\Debug\Images` 目录中数据的缺失情况。



根据当前的生成选项，你的图形数据不再复制到输出文件夹，而是嵌入到程序集本身。经过这一调整，你现在需要修改代码，通过从编译后的程序集中提取来加载这些图像：

```
private void MainWindow_OnLoaded(object sender, RoutedEventArgs e)
{
    try
    {
        _images.Add(new BitmapImage(new Uri(@"/Images/Deer.jpg", UriKind.Relative)));
        _images.Add(new BitmapImage(new Uri(@"/Images/Dogs.jpg", UriKind.Relative)));
        _images.Add(new BitmapImage(new Uri(@"/Images/Welcome.jpg", UriKind.Relative)));
        imageHolder.Source = _images[_currImage];
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

在这种情况下，你不再需要确定安装路径，只需按名称列出资源即可，这考虑了原始子目录的名称。另外请注意，当你创建 `Uri` 对象时，你指定了 `UriKind` 值为 `Relative`。无论如何，此时你的可执行文件是一个独立的实体，可以从机器上的任何位置运行，因为所有编译后的数据都在二进制文件中。图 29-5 显示了完成的应用程序。

![9781484213339_Fig29-05.jpg](img/image01972.jpeg)

图 29-5. 你的简单图片查看器

![Image](img/image01664.jpeg) **源代码** `BinaryResourcesApp` 可以在 `第 29 章` 子目录中找到。

## 使用对象（逻辑）资源

在构建 WPF 应用程序时，通常需要定义一段 XAML 代码，以便在窗口内的多个位置使用，或者跨多个窗口或项目使用。例如，假设你创建了一个*完美*的线性渐变画笔，它由十行标记组成。现在，你想将该画笔用作项目中（包含八个窗口）每个 `Button` 控件的背景颜色，总共 16 个 `Button`。

最糟糕的做法是将 XAML 复制并粘贴到每个控件中。显然，这将是一场维护噩梦，因为每当你想调整画笔的外观和感觉时，都需要进行大量更改。

幸运的是，*对象资源*允许你定义一段 XAML，为其命名，并将其存储在合适的字典中供以后使用。与二进制资源一样，对象资源通常会被编译到需要它们的程序集中。但是，你不需要为此修改生成操作属性。只要将 XAML 放在正确的位置，编译器就会处理其余的事情。

使用对象资源是 WPF 开发的重要组成部分。你将看到，对象资源可能比自定义画笔复杂得多。你可以定义基于 XAML 的动画、3D 渲染、自定义控件样式、数据模板、控件模板等，并将每个都打包为可重用的资源。

### Resources 属性的作用

如前所述，对象资源必须放置在合适的字典对象中，才能在应用程序中使用。目前，`FrameworkElement` 的每个后代都支持 `Resources` 属性。此属性封装了一个 `ResourceDictionary` 对象，其中包含定义的对象资源。`ResourceDictionary` 可以容纳任何类型的项，因为它基于 `System.Object` 类型操作，并且可以通过 XAML 或过程代码进行操作。

在 WPF 中，所有控件、`Window`、`Page`（在构建导航应用程序或 XBAP 程序时使用）和 `UserControl` 都扩展了 `FrameworkElement`，因此几乎所有小部件都提供对 `ResourceDictionary` 的访问。此外，`Application` 类虽然不扩展 `FrameworkElement`，但也支持同名的 `Resources` 属性用于相同目的。

### 定义窗口级资源

为了开始探索对象资源的作用，使用 Visual Studio 创建一个名为 `ObjectResourcesApp` 的新 WPF 应用程序，并将初始的 `Grid` 更改为水平对齐的 `StackPanel` 布局管理器。在此 `StackPanel` 中，定义两个 `Button` 控件，如下所示（你实际上不需要太多内容来说明对象资源的作用，所以这样就可以了）：

```
<Window x:Class="ObjectResourcesApp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:ObjectResourcesApp"
    mc:Ignorable="d"
  Title="对象资源乐趣" Height="350" Width="525">

  <StackPanel Orientation="Horizontal">
    <Button Margin="25" Height="200" Width="200" Content="确定" FontSize="20"/>
    <Button Margin="25" Height="200" Width="200" Content="取消" FontSize="20"/>
  </StackPanel>
</Window>
```

现在，选择“确定”按钮，并使用集成的画笔编辑器（在第 28 章中讨论）将 `Background` 颜色属性设置为自定义画笔类型。完成后，请注意画笔是如何嵌入在 `<Button>` 和 `</Button>` 标签范围内的，如下所示：

```
<Button Margin="25" Height="200" Width="200" Content="确定" FontSize="20">
  <Button.Background>
    <RadialGradientBrush>
      <GradientStop Color="#FFC44EC4" Offset="0" />
      <GradientStop Color="#FF829CEB" Offset="1" />
      <GradientStop Color="#FF793879" Offset="0.669" />
    </RadialGradientBrush>
  </Button.Background>
</Button>
```

为了让“取消”按钮也能使用此画笔，你应该将 `<RadialGradientBrush>` 的作用域提升到父元素的资源字典中。例如，如果将其移动到 `<StackPanel>`，则两个按钮都可以使用相同的画笔，因为它们是布局管理器的子元素。更好的是，你可以将画笔打包到窗口本身的资源字典中，这样窗口内容的所有方面（嵌套面板等）都可以自由使用它。

当需要定义资源时，你使用属性元素语法来设置所有者的 `Resources` 属性。你还需要为资源项指定一个 `x:Key` 值，窗口的其他部分在引用该对象资源时将使用此值。请注意，`x:Key` 和 `x:Name` 是不同的！`x:Name` 属性允许你在代码文件中将对象作为成员变量访问，而 `x:Key` 属性允许你引用资源字典中的项。

Visual Studio 允许你使用其相应的属性窗口将资源提升到更高作用域。为此，首先找到包含要打包为资源的复杂对象的属性（在此示例中为 `Background` 属性）。属性旁边有一个白色小方块，单击它会打开一个弹出菜单。从中选择“转换为新资源”选项（参见图 29-6）。

![9781484213339_Fig29-06.jpg](img/image01973.jpeg)

图 29-6. 将复杂对象移动到资源容器中

系统会要求你为资源命名（`myBrush`）并指定放置位置。在此示例中，保留当前文档的默认选择（参见图 29-7）。

![9781484213339_Fig29-07.jpg](img/image01974.jpeg)

图 29-7. 命名对象资源

完成后，标记将重新组织如下：

```
<Window x:Class="ObjectResourcesApp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:ObjectResourcesApp"
    mc:Ignorable="d"
```



```xml
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:ObjectResourcesApp"
        mc:Ignorable="d"
        Title="对象资源趣味实践" Height="350" Width="525">
    <Window.Resources>
        <RadialGradientBrush x:Key="myBrush">
            <GradientStop Color="#FFC44EC4" Offset="0" />
            <GradientStop Color="#FF829CEB" Offset="1" />
            <GradientStop Color="#FF793879" Offset="0.669" />
        </RadialGradientBrush>
    </Window.Resources>
    <StackPanel Orientation="Horizontal">
        <Button Margin="25" Height="200" Width="200" Content="确定"
                FontSize="20" Background="{DynamicResource myBrush}"/>
        <Button Margin="25" Height="200" Width="200" Content="取消" FontSize="20"/>
    </StackPanel>
</Window>
```

请注意新的 `<Window.Resources>` 作用域，其中现在包含了一个键值为 `myBrush` 的 `RadialGradientBrush` 对象。创建资源向导会将新资源创建为 `DynamicResource`。你将在后文了解 `DynamicResources`，但现在请将其改为 `StaticResource`，如下所示：

```xml
<Button Margin="25" Height="200" Width="200" Content="确定"
        FontSize="20" Background="{StaticResource myBrush}"/>
<Button Margin="25" Height="200" Width="200" Content="取消" FontSize="20"/>
```

### `{StaticResource}` 标记扩展

提取对象资源时发生的另一个变化是，作为提取目标的属性（此处仍为 `Background`）现在使用了 `{StaticResource}` 标记扩展。如你所见，键名作为参数指定。现在，如果取消按钮选择使用相同的画笔绘制其背景，它完全可以这样做。或者，如果取消按钮包含一些复杂内容，该 `Button` 的任何子元素也可以使用窗口级别的资源，例如 `Ellipse` 的 `Fill` 属性。

```xml
<StackPanel Orientation="Horizontal">
    <Button Margin="25" Height="200" Width="200" Content="确定" FontSize="20"
            Background="{StaticResource myBrush}">
    </Button>
    <Button Margin="25" Height="200" Width="200" FontSize="20">
        <StackPanel>
            <Label HorizontalAlignment="Center" Content= "没门！"/>
            <Ellipse Height="100" Width="100" Fill="{StaticResource myBrush}"/>
        </StackPanel>
    </Button>
</StackPanel>
```

### `{DynamicResource}` 标记扩展

属性在连接到键控资源时也可以使用 `{DynamicResource}` 标记扩展。为了理解两者的区别，请将确定按钮命名为 `btnOK` 并处理 `Click` 事件。在此事件处理程序中，使用 `Resources` 属性获取自定义画笔，然后更改其某些方面，如下所示：

```csharp
private void btnOK_Click(object sender, RoutedEventArgs e)
{
    // 获取画笔并进行更改。
    var b = (RadialGradientBrush)Resources["myBrush"];
    b.GradientStops[1] = new GradientStop(Colors.Black, 0.0);
}
```

![Image](img/image01664.jpeg) **注意** 此处你使用 `Resources` 索引器按名称定位资源。但请注意，如果找不到该资源，这将引发运行时异常。你也可以使用 `TryFindResource()` 方法，该方法不会引发运行时错误；如果找不到指定资源，它只会返回 `null`。

如果你运行此应用程序并单击确定按钮，你将看到画笔的更改生效，并且每个按钮都会更新以呈现修改后的画笔。但是，如果你完全更改了 `myBrush` 键指定的画笔类型呢？例如：

```csharp
private void btnOK_Click(object sender, RoutedEventArgs e)
{
    // 将一个全新的画笔放入 myBrush 槽中。
    Resources["myBrush"] = new SolidColorBrush(Colors.Red);
}
```

这次，当你单击按钮时，两者都没有按预期更新。这是因为 `{StaticResource}` 标记扩展仅应用资源一次，并在应用程序的生命周期内保持与原始对象的“连接”。

但是，如果你在标记中将每个 `{StaticResource}` 出现位置都改为 `{DynamicResource}`，你会发现自定义画笔已被替换为预期的纯红色画笔。

本质上，`{DynamicResource}` 标记扩展能够检测到底层键控对象是否已被新对象替换。正如你可能猜到的，这需要一些额外的运行时基础设施，因此通常应坚持使用 `{StaticResource}`，除非你确定有一个对象资源将在运行时被替换为不同的对象，并且你希望所有使用该资源的项都得到通知。

### 应用程序级资源

当你在窗口的资源字典中拥有对象资源时，窗口中的所有项都可以自由使用它，但应用程序中的其他窗口则不能。将取消按钮命名为 `btnCancel` 并处理 `Click` 事件。在当前项目中插入一个新窗口（命名为 `TestWindow.xaml`），其中包含一个 `Button`，单击该按钮将关闭窗口。

```csharp
public partial class TestWindow : Window
{
    public TestWindow()
    {
        InitializeComponent();
    }

    private void btnClose_Click(object sender, RoutedEventArgs e)
    {
        Close();
    }
}
```

现在，在第一个窗口上取消按钮的 `Click` 处理程序中，只需加载并显示这个新窗口，如下所示：

```csharp
private void btnCancel_Click(object sender, RoutedEventArgs e)
{
    var w = new TestWindow();
    w.Owner = this;
    w.WindowStartupLocation = WindowStartupLocation.CenterOwner;
    w.ShowDialog();
}
```

因此，如果新窗口想要使用 `myBrush`，它目前无法做到，因为它不在正确的“作用域”内。解决方案是在应用程序级别定义对象资源，而不是在特定窗口级别。在 Visual Studio 中无法自动执行此操作，因此只需将当前画笔对象从 `<Windows.Resources>` 作用域中剪切出来，并将其放入 `App.xaml` 文件的 `<Application.Resources>` 作用域中。

```xml
<Application x:Class="ObjectResourcesApp.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:ObjectResourcesApp"
    StartupUri="MainWindow.xaml">
    <Application.Resources>
        <RadialGradientBrush x:Key="myBrush">
            <GradientStop Color="#FFC44EC4" Offset="0" />
            <GradientStop Color="#FF829CEB" Offset="1" />
            <GradientStop Color="#FF793879" Offset="0.669" />
        </RadialGradientBrush>
    </Application.Resources>
</Application>
```

现在你的 `TestWindow` 可以自由使用此画笔来绘制其背景。如果你想查找这个新 `Window` 的 `Background` 属性，请单击“画笔资源”选项卡（最右侧）以查看你的应用程序级资源（参见图 29-8）。

![9781484213339_Fig29-08.jpg](img/image01975.jpeg)

图 29-8. 应用应用程序级资源

### 定义合并资源字典

应用程序级资源是一个很好的起点，但如果你需要定义一组复杂（或不太复杂）的资源，并且这些资源需要在多个 WPF 项目中重用，该怎么办？在这种情况下，你需要定义所谓的*合并资源字典*。这只不过是一个包含对象资源集合的 `.xaml` 文件。单个项目可以根据需要拥有任意数量的此类文件（一个用于画笔，一个用于动画，等等），每个文件都可以通过“项目”菜单激活的“添加新项”对话框插入（参见图 29-9）。

![9781484213339_Fig29-09.jpg](img/image01976.jpeg)

图 29-9. 插入新的合并资源字典

在新的 `MyBrushes.xaml` 文件中，剪切 `Application.Resources` 作用域中的当前资源，并将它们移动到你的字典中，如下所示：

```xml
<ResourceDictionary xmlns="http://schemas.
```



```xml
<microsoft.com/winfx/2006/xaml/presentation
  xmlns:local="clr-namespace:ObjectResourcesApp"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <RadialGradientBrush x:Key="myBrush">
    <GradientStop Color="#FFC44EC4" Offset="0" />
    <GradientStop Color="#FF829CEB" Offset="1" />
    <GradientStop Color="#FF793879" Offset="0.669" />
  </RadialGradientBrush>
</ResourceDictionary>
```

现在，即使这个资源字典是你的项目的一部分，你也会遇到运行时错误。原因在于所有资源字典都必须合并（通常在应用程序级别）到一个现有的资源字典中。为此，请在 `App.xaml` 文件中使用以下格式（注意，可以通过在 `<ResourceDictionary.MergedDictionaries>` 作用域内添加多个 `<ResourceDictionary>` 元素来合并多个资源字典）：

```xml
<Application x:Class="ObjectResourcesApp.App"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:local="clr-namespace:ObjectResourcesApp"
  StartupUri="MainWindow.xaml">

  <!-- 从 MyBrushes.xaml 文件中引入逻辑资源 -->
  <Application.Resources>
    <ResourceDictionary>
      <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary Source = "MyBrushes.xaml"/>
      </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
  </Application.Resources>
</Application>
```

## 定义纯资源程序集

最后但同样重要的是，可以创建仅包含对象资源字典的 .NET 类库。如果你定义了一组需要在机器级别使用的主题，这会非常有用。你可以将对象资源打包到一个专用程序集中，然后需要使用它们的应用程序可以将其加载到内存中。

构建纯资源程序集最简单的方法是从一个 WPF 用户控件库项目开始。通过 Visual Studio 的“添加”![image](img/image01665.jpeg) “新建项目”菜单选项（参见图 29-10），将这样一个项目（命名为 `MyBrushesLibrary`）添加到当前解决方案中。

![9781484213339_Fig29-10.jpg](img/image01977.jpeg)

图 29-10. 添加用户控件库作为纯资源库的起点

现在，从项目中完全删除 `UserControl1.xaml` 文件（你真正需要的只有引用的 WPF 程序集）。接下来，将 `MyBrushes.xaml` 文件拖放到你的 `MyBrushesLibrary` 项目中，并从 `ObjectResourcesApp` 项目中删除它。最后，在 `MyBrushesLibrary` 项目中打开 `MyBrushes.xaml`，并将文件中的 `x:local` 命名空间更改为 `clr-namespace:MyBrushesLibrary`。此时你的解决方案资源管理器应如图 29-11 所示。

![9781484213339_Fig29-11.jpg](img/image01978.jpeg)

图 29-11. 将 `MyBrushes.xaml` 文件移动到新的库项目中

编译你的用户控件库项目。接下来，使用“添加引用”对话框从 `ObjectResourcesApp` 项目中引用此库。现在，将这些二进制资源合并到 `ObjectResourcesApp` 项目的应用程序级资源字典中。然而，这样做需要一些相当奇特的语法，如下所示：

```xml
<Application.Resources>
  <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
      <!-- 语法为 /程序集名称;Component/程序集中 Xaml 文件的名称.xaml -->
      <ResourceDictionary Source = "/MyBrushesLibrary;Component/MyBrushes.xaml"/>
    </ResourceDictionary.MergedDictionaries>
  </ResourceDictionary>
</Application.Resources>
```

首先，请注意此字符串对空格敏感。如果分号或正斜杠周围有多余的空格，将会产生运行时错误。

字符串的第一部分是外部库的友好名称（不带文件扩展名）。在分号之后，键入单词 `Component`，后跟已编译二进制资源的名称，该名称将与原始 XAML 资源字典的名称相同。

至此，我们对 WPF 资源管理系统的探讨就结束了。在大多数应用程序中，你都会很好地运用这些技术。接下来，让我们研究一下 Windows Presentation Foundation 的集成动画 API。

![Image](img/image01664.jpeg) **源代码** `ObjectResourcesApp` 项目位于 `第 29 章` 子目录中。

# 理解 WPF 的动画服务

除了你在第 28 章中研究的图形渲染服务之外，WPF 还提供了一个编程接口来支持动画服务。*动画*一词可能会让你联想到旋转的公司标志、一系列旋转的图像资源（以提供运动的错觉）、在屏幕上弹跳的文本，或者视频游戏或多媒体应用程序等特定类型的程序。

虽然 WPF 的动画 API 当然可以用于此类目的，但任何时候你想为应用程序增添额外的亮点时，都可以使用动画。例如，你可以为屏幕上的按钮构建一个动画，当鼠标光标悬停在其边界内时，按钮会稍微放大（一旦鼠标光标移出边界，按钮就会缩小）。或者，你可以为窗口设置动画，使其以特定的视觉效果关闭，例如缓慢淡出至透明。事实上，无论何时你想提供更具吸引力的用户体验，WPF 的动画支持都可以用于任何类型的应用程序（商业应用程序、多媒体程序、视频游戏等）。

与 WPF 的许多其他方面一样，构建动画的概念并非新鲜事物。新颖之处在于，与你过去可能使用过的其他 API（包括 Windows Forms）不同，开发人员无需手动编写必要的基础设施。在 WPF 下，无需创建用于推进动画序列的后台线程或计时器，无需定义自定义类型来表示动画，无需擦除和重绘图像，也无需处理繁琐的数学计算。与 WPF 的其他方面一样，我们可以完全使用 XAML、完全使用 C# 代码，或两者结合来构建动画。

![Image](img/image01664.jpeg) **注意** Visual Studio 不支持使用 GUI 动画工具来创作动画。如果你使用 Visual Studio 创作动画，则需要直接键入 XAML。然而，Blend for Visual Studio（随 Visual Studio 2015 一起提供的配套产品）确实内置了一个动画编辑器，可以大大简化你的工作。

## 动画类类型的作用

要理解 WPF 的动画支持，你必须首先研究 `PresentationCore.dll` 中 `System.Windows.Media.Animation` 命名空间内的动画类。在这里，你会发现超过 100 种不同的类类型，它们都使用 `Animation` 标记命名。

所有这些类都可以归为三大类之一。首先，任何遵循命名约定 *DataType*`Animation` 的类（如 `ByteAnimation`、`ColorAnimation`、`DoubleAnimation`、`Int32Animation` 等）都允许你使用线性插值动画。这使你能够随时间平滑地将值从起始值更改为最终值。

其次，遵循命名约定 *DataType*`AnimationUsingKeyFrames` 的类（如 `StringAnimationUsingKeyFrames`、`DoubleAnimationUsingKeyFrames`、`PointAnimationUsingKeyFrames` 等）代表“关键帧动画”，它允许你在一段时间内循环遍历一组定义的值。例如，你可以使用关键帧通过循环遍历一系列单个字符来更改按钮的标题。



# 排版后的文本

最后，遵循 `*DataType*AnimationUsingPath` 命名约定的类（如 `DoubleAnimationUsingPath`、`PointAnimationUsingPath` 等）是基于路径的动画，允许你让对象沿着你定义的路径移动。举例来说，如果你正在构建一个 GPS 应用程序，你可以使用基于路径的动画让一个项目沿着到达用户目的地的最快旅行路线移动。

现在，显然，这些类*并非*用于以某种方式直接将动画序列提供给特定数据类型的变量（毕竟，你究竟如何能用 `Int32Animation` 来动画化数值“9”呢？）。例如，考虑 `Label` 类型的 `Height` 和 `Width` 属性，这两个属性都是包装了 `double` 的依赖属性。如果你想定义一个动画，让标签的高度在一段时间内增加，你可以将一个 `DoubleAnimation` 对象连接到 `Height` 属性，并让 WPF 处理执行实际动画的细节。再举一个例子，如果你想在五秒内将画笔类型的颜色从绿色过渡到黄色，你可以使用 `ColorAnimation` 类型来实现。

需要明确的是，这些 `Animation` 类可以连接到给定对象的任何与底层类型匹配的*依赖属性*。正如第 27 章中所解释的，依赖属性是一种特殊形式的属性，是许多 WPF 服务（包括动画、数据绑定和样式）所必需的。按照惯例，依赖属性被定义为类的静态只读字段，并通过在常规属性名后添加 `Property` 后缀来命名。例如，`Button` 的 `Height` 属性的依赖属性在代码中可以通过 `Button.HeightProperty` 来访问。

## `To`、`From` 和 `By` 属性

所有 `Animation` 类都定义了以下几个关键属性，用于控制执行动画的起始值和结束值：

*   `To`：此属性表示动画的结束值。
*   `From`：此属性表示动画的起始值。
*   `By`：此属性表示动画改变其起始值的总量。

尽管所有 `Animation` 类都支持 `To`、`From` 和 `By` 属性，但它们并非通过基类的虚拟成员来接收这些属性。原因是这些属性所包装的底层类型差异很大（整数、颜色、`Thickness` 对象等），使用单个基类来表示所有可能性会导致非常复杂的编码结构。

与此相关，你可能还会想为什么没有使用 .NET 泛型来定义一个带有单个类型参数的泛型动画类（例如 `Animate<T>`）。同样，由于有如此多的底层数据类型（颜色、向量、整数、字符串等）用于动画化依赖属性，这并不会像你期望的那样成为一个干净的解决方案（更不用说 XAML 对泛型类型的支持有限）。

## `Timeline` 基类的作用

尽管没有使用单个基类来定义虚拟的 `To`、`From` 和 `By` 属性，但 `Animation` 类确实共享一个公共基类：`System.Windows.Media.Animation.Timeline`。此类型提供了许多额外的属性来控制动画的节奏，如表 29-1 所述。

表 29-1. `Timeline` 基类的关键成员

| 属性 | 含义 |
| --- | --- |
| `AccelerationRatio`、`DecelerationRatio`、`SpeedRatio` | 这些属性可用于控制动画序列的整体节奏。 |
| `AutoReverse` | 此属性获取或设置一个值，该值指示时间线在完成一次正向迭代后是否反向播放（默认值为 `false`）。 |
| `BeginTime` | 此属性获取或设置此时间线应开始的时间。默认值为 0，表示动画立即开始。 |
| `Duration` | 此属性允许你设置播放时间线的持续时间。 |
| `FillBehavior`、`RepeatBehavior` | 这些属性用于控制时间线完成后应发生什么（重复动画、不执行任何操作等）。 |

## 在 C# 代码中编写动画

具体来说，你将构建一个包含 `Button` 的 `Window`，该按钮有一个奇特的行为：每当鼠标进入其表面区域时，它就会（基于左上角）旋转一圈。首先，使用 Visual Studio 创建一个名为 `SpinningButtonAnimationApp` 的新 WPF 应用程序。将初始标记更新为以下内容（注意你正在处理按钮的 `MouseEnter` 事件）：

```xml
<Window x:Class="SpinningButtonAnimationApp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:SpinningButtonanimationApp"
    mc:Ignorable="d"
  Title="C# 代码中的动画" Height="350"
  Width="525" WindowStartupLocation="CenterScreen">
  <Grid>
    <Button x:Name="btnSpinner" Height="50" Width="100" Content="我旋转！"
            MouseEnter="btnSpinner_MouseEnter"/>
  </Grid>
</Window>
```

现在，导入 `System.Windows.Media.Animation` 命名空间，并在窗口的 C# 代码文件中添加以下代码：

```csharp
public partial class MainWindow : Window
{
  private bool _isSpinning = false;

  private void btnSpinner_MouseEnter(object sender, MouseEventArgs e)
  {
    if (!_isSpinning)
    {
      _isSpinning = true;
      // 创建一个 double 动画对象，并注册
      // Completed 事件。
      var dblAnim = new DoubleAnimation();
      dblAnim.Completed += (o, s) => { _isSpinning = false; };

      // 设置起始值和结束值。
      dblAnim.From = 0;
      dblAnim.To = 360;

      // 现在，创建一个 RotateTransform 对象，并将其
      // 设置到按钮的 RenderTransform 属性。
      var rt = new RotateTransform();
      btnSpinner.RenderTransform = rt;

      // 现在，对 RotateTransform 对象进行动画处理。
      rt.BeginAnimation(RotateTransform.AngleProperty, dblAnim);
    }
  }
}
```

此方法的第一个主要任务是配置一个 `DoubleAnimation` 对象，该对象将从值 `0` 开始，到值 `360` 结束。请注意，你也在处理此对象上的 `Completed` 事件，以切换一个类级别的 `bool` 变量，该变量用于确保如果当前正在执行动画，你不会“重置”它并重新开始。

接下来，你创建一个 `RotateTransform` 对象，并将其连接到 `Button` 控件（`btnSpinner`）的 `RenderTransform` 属性。最后但同样重要的是，你通知 `RenderTransform` 对象使用你的 `DoubleAnimation` 对象开始对其 `Angle` 属性进行动画处理。当你在代码中编写动画时，通常通过调用 `BeginAnimation()` 来实现，并传入你想要动画化的底层*依赖属性*（记住，按照惯例，这是类上的一个静态字段），然后传入一个相关的动画对象。

让我们向程序添加另一个动画，该动画将在点击按钮时使其淡出至不可见。首先，处理 `btnSpinner` 对象的 `Click` 事件，然后在生成的事件处理程序中添加以下代码：

```csharp
private void btnSpinner_Click(object sender, RoutedEventArgs e)
{
  var dblAnim = new DoubleAnimation
  {
    From = 1.0,
    To = 0.0
  };
  btnSpinner.BeginAnimation(Button.OpacityProperty, dblAnim);
}
```

在这里，你正在更改 `Opacity` 属性值，以使按钮淡出视野。



# 控制动画节奏

目前，这很难做到，因为按钮旋转得非常快！那么，你如何才能控制动画的节奏呢？很高兴你问到这个问题。

## 控制动画的节奏

默认情况下，动画大约需要一秒钟的时间在分配给`From`和`To`属性的值之间进行过渡。因此，你的按钮有一秒钟的时间旋转完整 360 度，而按钮（在被点击时）将在一秒钟内逐渐淡出至不可见。

如果你想为动画的过渡定义自定义时间，可以通过动画对象的`Duration`属性来实现，该属性可以设置为一个`Duration`对象的实例。通常，时间跨度是通过将一个`TimeSpan`对象传递给`Duration`的构造函数来建立的。考虑以下更新，它将给按钮整整四秒钟的时间来旋转：

```csharp
private void btnSpinner_MouseEnter(object sender, MouseEventArgs e)
{
    if (!_isSpinning)
    {
        _isSpinning = true;

        // 创建一个双精度动画对象，并注册
        // 到 Completed 事件。
        var dblAnim = new DoubleAnimation();
        dblAnim.Completed += (o, s) => { _isSpinning = false; };

        // 按钮有四秒钟的时间完成旋转！
        dblAnim.Duration = new Duration(TimeSpan.FromSeconds(4));
        ...
    }
}
```

通过这个调整，你应该有机会在按钮旋转时点击它，点击后它将淡出。

![Image](img/image01664.jpeg) **注意** `Animation`类的`BeginTime`属性也接受一个`TimeSpan`对象。回想一下，可以设置此属性来建立开始动画序列之前的等待时间。

## 反转和循环动画

你还可以通过将`AutoReverse`属性设置为`true`，告诉`Animation`对象在动画序列完成时反向播放动画。例如，如果你希望按钮在淡出后重新出现，可以编写以下代码：

```csharp
private void btnSpinner_Click(object sender, RoutedEventArgs e)
{
    DoubleAnimation dblAnim = new DoubleAnimation
    {
        From = 1.0,
        To = 0.0
    };
    // 完成后反转。
    dblAnim.AutoReverse = true;
    btnSpinner.BeginAnimation(Button.OpacityProperty, dblAnim);
}
```

如果你希望动画重复一定次数（或激活后永不停止），可以使用`RepeatBehavior`属性，该属性是所有`Animation`类共有的。如果你向构造函数传递一个简单的数值，可以指定一个硬编码的重复次数。另一方面，如果你向构造函数传递一个`TimeSpan`对象，则可以设定动画应重复的时间长度。最后，如果你希望动画无限循环，只需指定`RepeatBehavior.Forever`。考虑以下更改此示例中使用的任一`DoubleAnimation`对象重复行为的方式：

```csharp
// 永远循环。
dblAnim.RepeatBehavior = RepeatBehavior.Forever;

// 循环三次。
dblAnim.RepeatBehavior = new RepeatBehavior(3);

// 循环 30 秒。
dblAnim.RepeatBehavior = new RepeatBehavior(TimeSpan.FromSeconds(30));
```

至此，你关于如何使用 C#代码和 WPF 动画 API 对对象各个方面进行动画处理的研究就结束了。接下来，你将学习如何使用 XAML 完成同样的操作。

![Image](img/image01664.jpeg) **源代码** `SpinningButtonAnimationApp`项目可以在`Chapter 29`子目录中找到。

## 在 XAML 中编写动画

在标记中编写动画与在代码中编写动画类似，至少对于简单直接的动画序列是如此。当你需要捕获更复杂的动画（可能涉及同时更改多个属性的值）时，标记的数量可能会显著增加。

即使你使用工具生成基于 XAML 的动画，了解动画在 XAML 中的表示方式的基础知识也很重要，因为这将使你更容易修改和调整工具生成的内容。

![Image](img/image01664.jpeg) **注意** 你将在可下载源代码的`XamlAnimations`文件夹中找到许多 XAML 文件。在阅读接下来的几页时，将这些标记文件复制到你的自定义 XAML 编辑器或 Kaxaml 编辑器中以查看结果。

在很大程度上，创建动画与你已经看到的类似。你仍然需要配置一个`Animation`对象并将其关联到对象的属性。然而，一个很大的区别是，WPF 对函数调用并不友好。因此，你不再调用`BeginAnimation()`，而是使用*情节提要*作为间接层。

让我们逐步完成一个完整的示例，该示例以 XAML 形式定义动画，然后进行详细分解。以下 XAML 定义将显示一个包含单个标签的窗口。一旦`Label`对象加载到内存中，它就会开始一个动画序列，其中字体大小在四秒钟内从 12 点增加到 100 点。只要`Window`对象加载在内存中，动画就会重复。你可以在`GrowLabelFont.xaml`文件中找到此标记，因此将其复制到你的`MyXamlPad.exe`应用程序（或 Kaxaml）中并观察行为：

```xml
<Window
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  Height="200" Width="600" WindowStartupLocation="CenterScreen" Title="Growing Label Font!">
  <StackPanel>
    <Label Content = "Interesting...">
      <Label.Triggers>
        <EventTrigger RoutedEvent = "Label.Loaded">
          <EventTrigger.Actions>
            <BeginStoryboard>
              <Storyboard TargetProperty = "FontSize">
                <DoubleAnimation From = "12" To = "100" Duration = "0:0:4"
                  RepeatBehavior = "Forever"/>
              </Storyboard>
            </BeginStoryboard>
          </EventTrigger.Actions>
        </EventTrigger>
      </Label.Triggers>
    </Label>
  </StackPanel>
</Window>
```

现在，让我们一点一点地分解这个示例。

## 情节提要的作用

从最内层的元素向外看，你首先遇到`<DoubleAnimation>`元素，它使用了你在过程代码中设置的相同属性（`From`、`To`、`Duration`和`RepeatBehavior`）。

```xml
<DoubleAnimation From = "12" To = "100" Duration = "0:0:4"
                 RepeatBehavior = "Forever"/>
```

如前所述，`Animation`元素被放置在`<Storyboard>`元素内，该元素通过`TargetProperty`属性（在本例中为`FontSize`）将动画对象映射到父类型上的给定属性。`<Storyboard>`总是被包裹在一个名为`<BeginStoryboard>`的父元素中。

```xml
<BeginStoryboard>
  <Storyboard TargetProperty = "FontSize">
    <DoubleAnimation From = "12" To = "100" Duration = "0:0:4"
                     RepeatBehavior = "Forever"/>
  </Storyboard>
</BeginStoryboard>
```

## 事件触发器的作用

在定义了`<BeginStoryboard>`元素之后，你需要指定某种动作来触发动画开始执行。WPF 有几种不同的方式可以在标记中响应运行时条件，其中一种称为*触发器*。从高层次来看，你可以将触发器视为一种在 XAML 中响应事件条件的方式，而无需过程代码。

通常，当你在 C#中响应事件时，你会编写在事件发生时执行的自定义代码。然而，触发器只是一种被通知某个事件条件已发生的方式（“我已加载到内存中”、“鼠标悬停在我身上！”、“我获得了焦点！”）。

一旦你被通知某个事件条件已发生，你就可以启动情节提要。



在此示例中，你正在响应 `Label` 被加载到内存这一事件。由于你感兴趣的是 `Label` 的 `Loaded` 事件，因此 `<EventTrigger>` 被放置在 `Label` 的触发器集合中。

```
<Label Content = "Interesting...">
  <Label.Triggers>
    <EventTrigger RoutedEvent = "Label.Loaded">
      <EventTrigger.Actions>
        <BeginStoryboard>
          <Storyboard TargetProperty = "FontSize">
            <DoubleAnimation From = "12" To = "100" Duration = "0:0:4"
                             RepeatBehavior = "Forever"/>
          </Storyboard>
        </BeginStoryboard>
      </EventTrigger.Actions>
    </EventTrigger>
  </Label.Triggers>
</Label>
```

让我们再看一个在 XAML 中定义动画的示例，这次使用的是*关键帧*动画。

## 使用离散关键帧的动画

与线性插值动画对象（只能在起点和终点之间移动）不同，*关键帧*动画对象允许你为动画创建一组特定值，这些值应在特定时间点生效。

为了说明离散关键帧类型的用法，假设你要构建一个 `Button` 控件，使其内容以动画方式呈现，在三秒内逐字显示值“OK!”。你可以在 `AnimateString.xaml` 文件中找到以下标记。将此标记复制到你的 `MyXamlPad.exe` 程序（或 Kaxaml）中并查看结果：

```
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  Height="100" Width="300"
  WindowStartupLocation="CenterScreen" Title="Animate String Data!">
  <StackPanel>
     <Button Name="myButton" Height="40"
             FontSize="16pt" FontFamily="Verdana" Width = "100">
      <Button.Triggers>
        <EventTrigger RoutedEvent="Button.Loaded">
          <BeginStoryboard>
            <Storyboard>
              <StringAnimationUsingKeyFrames RepeatBehavior = "Forever"
                Storyboard.TargetProperty="Content"
                Duration="0:0:3">
                <DiscreteStringKeyFrame Value="" KeyTime="0:0:0" />
                <DiscreteStringKeyFrame Value="O" KeyTime="0:0:1" />
                <DiscreteStringKeyFrame Value="OK" KeyTime="0:0:1.5" />
                <DiscreteStringKeyFrame Value="OK!" KeyTime="0:0:2" />
              </StringAnimationUsingKeyFrames>
            </Storyboard>
          </BeginStoryboard>
        </EventTrigger>
      </Button.Triggers>
    </Button>
  </StackPanel>
</Window>
```

首先，请注意你为按钮定义了一个事件触发器，以确保当按钮加载到内存时，你的情节提要能够执行。`StringAnimationUsingKeyFrames` 类负责通过 `Storyboard.TargetProperty` 值更改按钮的内容。

在 `<StringAnimationUsingKeyFrames>` 元素范围内，你定义了四个 `DiscreteStringKeyFrame` 元素，它们会在两秒内更改按钮的 `Content` 属性（请注意，`StringAnimationUsingKeyFrames` 设定的总持续时间为三秒，因此你会在最终的“!”和循环的“O”之间看到短暂的停顿）。

现在你已经对如何在 C# 代码和 XAML 中构建动画有了更好的理解，接下来让我们看看 WPF 样式的角色，这些样式大量使用了图形、对象资源和动画。

![Image](img/image01664.jpeg) **源代码** 这些松散的 XAML 文件可以在第 29 章的 `XamlAnimations` 子目录中找到。

## 理解 WPF 样式的作用

在构建 WPF 应用程序的 UI 时，一组控件通常需要共享相同的外观和感觉。例如，你可能希望所有按钮类型都具有相同的高度、宽度、背景颜色和字体大小来显示其字符串内容。

虽然你可以通过将每个按钮的各个属性设置为相同的值来处理此问题，但这种方法会使后续的更改变得困难，因为每次更改都需要在多个对象上重置相同的属性集。

幸运的是，WPF 提供了一种简单的方法，可以使用*样式*来约束相关控件的外观和感觉。简而言之，WPF 样式是一个维护属性/值对集合的对象。从编程角度来说，单个样式使用 `System.Windows.Style` 类表示。该类有一个名为 `Setters` 的属性，它公开了一个 `Setter` 对象的强类型集合。正是 `Setter` 对象允许你定义属性/值对。

除了 `Setters` 集合之外，`Style` 类还定义了一些其他重要成员，允许你合并触发器、限制样式的应用位置，甚至基于现有样式创建新样式（可以将其视为“样式继承”）。特别要注意 `Style` 类的以下成员：

*   `Triggers`：公开一个触发器对象集合，允许你在样式内捕获各种事件条件。
*   `BasedOn`：允许你基于现有样式构建新样式。
*   `TargetType`：允许你限制样式的应用位置。

## 定义和应用样式

在几乎所有情况下，`Style` 对象都将作为对象资源打包。与任何对象资源一样，你可以将其打包在窗口或应用程序级别，也可以打包在专用的资源字典中（这很棒，因为它使 `Style` 对象在整个应用程序中易于访问）。现在回想一下，目标是定义一个 `Style` 对象，该对象（至少）用一组属性/值对填充 `Setters` 集合。

使用 Visual Studio 创建一个名为 `WpfStyles` 的新 WPF 应用程序。让我们构建一个样式，该样式捕获应用程序中控件的基本字体特征。打开你的 `App.xaml` 文件并定义以下命名样式：

```
<Application x:Class="WpfStyles.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:WpfStyles"
    mc:Ignorable="d"
  StartupUri="MainWindow.xaml">

  <Application.Resources>
    <Style x:Key ="BasicControlStyle">
      <Setter Property = "Control.FontSize" Value ="14"/>
      <Setter Property = "Control.Height" Value = "40"/>
      <Setter Property = "Control.Cursor" Value = "Hand"/>
    </Style>
  </Application.Resources>
</Application>
```

请注意，你的 `BasicControlStyle` 向内部集合添加了三个 `Setter` 对象。现在，让我们将此样式应用于主窗口中的几个控件。由于此样式是一个对象资源，想要使用它的控件仍然需要使用 `{StaticResource}` 或 `{DynamicResource}` 标记扩展来定位该样式。（正如你从之前关于静态与动态资源的讨论中所知，静态资源效率稍高，但在更新方式上有限制，因此请选择最适合你需求的一种。）当它们找到该样式时，会将资源项设置为同名的 `Style` 属性。请考虑以下 `<Window>` 定义：

```
<Window x:Class="WpfStyles.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:WpfStyles"
    mc:Ignorable="d"
  Title="有样式的窗口！
```



```xml
<Window Height="229" Width="525" WindowStartupLocation="CenterScreen">
  <StackPanel>
    <Label x:Name="lblInfo" Content="这种样式很无聊..."
           Style="{StaticResource BasicControlStyle}" Width="150"/>
    <Button x:Name="btnTestButton" Content="是的，但我们正在复用设置！"
            Style="{StaticResource BasicControlStyle}" Width="250"/>
  </StackPanel>
</Window>
```

如果运行此应用程序，你会发现这两个控件都支持相同的光标、高度和字号。

## 覆盖样式设置

这里有一个`Button`和一个`Label`，它们都选择遵循样式所施加的约束。当然，如果某个控件想要应用一种样式，然后更改其中某些已定义的设置，这也是可以的。例如，下面的`Button`将使用`Help`光标（而不是样式中定义的`Hand`光标）：

```xml
<Button x:Name="btnTestButton" Content="是的，但我们正在复用设置！"
        Cursor="Help" Style="{StaticResource BasicControlStyle}" Width="250" />
```

样式会在使用该样式的控件的各个属性设置之前被处理；因此，控件可以逐个案例地“覆盖”这些设置。

## 使用 TargetType 限制样式的应用范围

目前，你的样式定义方式使得任何控件都可以采用它（并且必须通过设置控件的`Style`属性来显式地这样做），因为每个属性都由`Control`类限定。对于一个定义了数十个设置的程序来说，这将导致大量重复代码。清理这种样式的一种方法是使用`TargetType`属性。当你将此属性添加到`Style`的起始元素时，你可以一次性标记出它可以在何处应用（在此示例中，是在`App.XAML`中）。

```xml
<Style x:Key ="BasicControlStyle" TargetType="Control">
  <Setter Property = "FontSize" Value ="14"/>
  <Setter Property = "Height" Value = "40"/>
  <Setter Property = "Cursor" Value = "Hand"/>
</Style>
```

![Image](img/image01664.jpeg) **注意** 当你构建一个使用基类类型的样式时，无需担心为派生类型不支持的依赖项属性赋值。如果派生类型不支持某个给定的依赖项属性，该属性将被忽略。

这有一定帮助，但你的样式仍然可以应用于任何控件。当你想要定义一个只能应用于特定类型控件的样式时，`TargetType`属性会更有用。将以下新样式添加到应用程序的资源字典中：

```xml
<Style x:Key ="BigGreenButton" TargetType="Button">
  <Setter Property = "FontSize" Value ="20"/>
  <Setter Property = "Height" Value = "100"/>
  <Setter Property = "Width" Value = "100"/>
  <Setter Property = "Background" Value = "DarkGreen"/>
  <Setter Property = "Foreground" Value = "Yellow"/>
</Style>
```

此样式仅适用于`Button`控件（或`Button`的子类）。如果你将其应用于不兼容的元素，将会出现标记和编译器错误。如果`Button`使用这个新样式，

```xml
<Button x:Name="btnTestButton" Content="确定！"
        Cursor="Help" Style="{StaticResource BigGreenButton}" Width="250" />
```

你将看到如图 Figure 29-12 所示的输出。

![9781484213339_Fig29-12.jpg](img/image01979.jpeg)

图 29-12. 具有不同样式的控件

`TargetType`的另一个效果是，只要`x:Key`属性*不存在*，该样式就会应用于样式定义作用域内该类型的所有元素。稍后会详细介绍这一点。

## 使用 TargetType 自动应用样式

假设你需要确保所有`TextBox`控件都具有相同的外观。现在假设你已将样式定义为应用程序级资源，因此程序中的所有窗口都可以访问它。

虽然这是朝着正确方向迈出的一步，但如果你有多个窗口，每个窗口都有多个`TextBox`控件，你将需要多次设置`Style`属性！

WPF 样式可以隐式地应用于给定 XAML 作用域内的所有控件。要创建这样的样式，你需要使用`TargetType`属性，但不要为`Style`资源分配`x:Key`值。这个“未命名样式”现在将应用于所有正确类型的控件。以下是另一个应用程序级样式，它将自动应用于当前应用程序中的所有`TextBox`控件：

```xml
<!-- 所有文本框的默认样式。 -->
<Style TargetType="TextBox">
  <Setter Property = "FontSize" Value ="14"/>
  <Setter Property = "Width" Value = "100"/>
  <Setter Property = "Height" Value = "30"/>
  <Setter Property = "BorderThickness" Value = "5"/>
  <Setter Property = "BorderBrush" Value = "Red"/>
  <Setter Property = "FontStyle" Value = "Italic"/>
</Style>
```

现在你可以定义任意数量的`TextBox`控件，它们将自动获得定义好的外观。如果某个`TextBox`不想要这种默认外观，它可以通过将`Style`属性设置为`{x:Null}`来选择退出。例如，`txtTest`将获得默认的未命名样式，而`txtTest2`则自行其是：

```xml
<TextBox x:Name="txtTest"/>
<TextBox x:Name="txtTest2" Style="{x:Null}" BorderBrush="Black"
                 BorderThickness="5" Height="60" Width="100" Text="哈！"/>
```

## 对现有样式进行子类化

你还可以通过`BasedOn`属性，基于现有样式构建新样式。被扩展的样式必须在字典中有一个合适的`x:Key`，因为派生样式将通过`{StaticResource} 或 {DynamicResource}`标记扩展按名称引用它。以下是一个基于`BigGreenButton`的新样式，它将按钮元素旋转了 20 度：

```xml
<!-- 此样式基于 BigGreenButton。 -->
 <Style x:Key ="TiltButton" TargetType="Button" BasedOn = "{StaticResource BigGreenButton}">
  <Setter Property = "Foreground" Value = "White"/>
  <Setter Property = "RenderTransform">
    <Setter.Value>
      <RotateTransform Angle = "20"/>
    </Setter.Value>
  </Setter>
</Style>
```

这次输出如图 Figure 29-13 所示。

![9781484213339_Fig29-13.jpg](img/image01980.jpeg)

图 29-13. 使用派生样式

## 使用触发器定义样式

WPF 样式还可以通过将`Trigger`对象封装在`Style`对象的`Triggers`集合中来包含触发器。在样式中使用触发器，你可以定义某些`<Setter>`元素，使其仅在给定的触发器条件为`true`时才被应用。例如，你可能希望在鼠标悬停在按钮上时增大字体大小。或者，你可能希望确保当前获得焦点的文本框以特定颜色高亮显示。触发器在这些情况下非常有用，因为它们允许你在属性更改时采取特定操作，而无需在代码隐藏文件中编写显式的 C# 代码。

以下是对`TextBox`样式的更新，确保当`TextBox`获得输入焦点时，其背景变为黄色：

```xml
<!-- 所有文本框的默认样式。 -->
 <Style TargetType="TextBox">
  <Setter Property = "FontSize" Value ="14"/>
  <Setter Property = "Width" Value = "100"/>
  <Setter Property = "Height" Value = "30"/>
  <Setter Property = "BorderThickness" Value = "5"/>
  <Setter Property = "BorderBrush" Value = "Red"/>
  <Setter Property = "FontStyle" Value = "Italic"/>
  <!-- 以下设置器仅在文本框获得焦点时应用。 -->
  <Style.Triggers>
    <Trigger Property = "IsFocused" Value = "True">
      <Setter Property = "Background" Value = "Yellow"/>
    </Trigger>
  </Style.Triggers>
</Style>
```



`Triggers> </Style>` 如果你测试这个样式，你会发现当你在各个`TextBox`对象之间切换焦点时，当前选中的`TextBox`会有一个亮黄色的背景（前提是它没有通过将`{x:Null}`赋值给`Style`属性来选择退出）。属性触发器也非常智能，当触发器的条件*不成立*时，属性会自动恢复为默认的赋值。因此，一旦`TextBox`失去焦点，它也会自动恢复为默认颜色，无需你做任何额外工作。相比之下，事件触发器（你在学习 WPF 动画时了解过）不会自动恢复到之前的状态。

## 使用多个触发器定义样式

触发器也可以这样设计：当*多个条件*同时成立时，定义的`<Setter>`元素才会被应用。假设你希望仅当`TextBox`拥有活动焦点且鼠标悬停在其边界内时，才将其背景设置为`Yellow`。为此，你可以使用`<MultiTrigger>`元素来定义每个条件，如下所示：

```
<!-- 所有文本框的默认样式。 -->
<Style TargetType="TextBox">
  <Setter Property = "FontSize" Value ="14"/>
  <Setter Property = "Width" Value = "100"/>
  <Setter Property = "Height" Value = "30"/>
  <Setter Property = "BorderThickness" Value = "5"/>
  <Setter Property = "BorderBrush" Value = "Red"/>
  <Setter Property = "FontStyle" Value = "Italic"/>
  <!-- 以下 setter 仅当文本框获得焦点且鼠标悬停在其上时才会被应用。 -->
  <Style.Triggers>
    <MultiTrigger>
      <MultiTrigger.Conditions>
            <Condition Property = "IsFocused" Value = "True"/>
            <Condition Property = "IsMouseOver" Value = "True"/>
        </MultiTrigger.Conditions>
      <Setter Property = "Background" Value = "Yellow"/>
    </MultiTrigger>
  </Style.Triggers>
</Style>
```

## 带动画的样式

样式也可以包含触发动画序列的触发器。下面是最后一个样式，当应用于`Button`控件时，当鼠标位于按钮表面区域内时，会导致控件放大和缩小：

```
<!-- 增长按钮样式！ -->
 <Style x:Key = "GrowingButtonStyle" TargetType="Button">
  <Setter Property = "Height" Value = "40"/>
  <Setter Property = "Width" Value = "100"/>
  <Style.Triggers>
    <Trigger Property = "IsMouseOver" Value = "True">
      <Trigger.EnterActions>
        <BeginStoryboard>
          <Storyboard TargetProperty = "Height">
            <DoubleAnimation From = "40" To = "200"
                             Duration = "0:0:2" AutoReverse="True"/>
          </Storyboard>
        </BeginStoryboard>
      </Trigger.EnterActions>
    </Trigger>
  </Style.Triggers>
</Style>
```

在这里，触发器集合会监视`IsMouseOver`属性是否返回`true`。当这种情况发生时，你定义一个`<Trigger.EnterActions>`元素来执行一个简单的故事板，该故事板强制按钮在两秒内增长到`Height`值`200`（然后返回到`Height`值`40`）。如果你想执行其他属性更改，你还可以定义一个`<Trigger.ExitActions>`作用域，以定义当`IsMouseOver`变为`false`时要执行的任何自定义操作。

## 以编程方式分配样式

回想一下，样式也可以在运行时应用。如果你想允许最终用户选择他们 UI 的外观和感觉，或者你需要根据安全设置（例如`DisableAllButton`样式）等来强制执行外观和感觉，这会很有帮助。

在这个项目中，你定义了许多样式，其中许多可以应用于`Button`控件。因此，让我们重新设计主窗口的 UI，允许用户通过在`ListBox`中选择名称来挑选其中一些样式。根据用户的选择，你将应用相应的样式。

以下是`<Window>`元素的新（最终）标记：

```
<Window x:Class="WpfStyles.MainWindow"
  xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
  xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
  xmlns:local="clr-namespace:WpfStyles"
  mc:Ignorable="d"
  Height="350" Title="A Window with Style!"
  Width="525" WindowStartupLocation="CenterScreen">

  <DockPanel >
    <StackPanel Orientation="Horizontal" DockPanel.Dock="Top">
      <Label Content="Please Pick a Style for this Button" Height="50"/>
      <ListBox x:Name ="lstStyles" Height ="80" Width ="150" Background="LightBlue"
               SelectionChanged ="comboStyles_Changed" />
    </StackPanel>
    <Button x:Name="btnStyle" Height="40" Width="100" Content="OK!"/>
  </DockPanel>
 </Window>
```

`ListBox`控件（名为`lstStyles`）将在窗口的构造函数中动态填充，如下所示：

```
public MainWindow() {
  InitializeComponent();

  // 用所有按钮样式填充列表框。
  lstStyles.Items.Add("GrowingButtonStyle");
  lstStyles.Items.Add("TiltButton");
  lstStyles.Items.Add("BigGreenButton");
  lstStyles.Items.Add("BasicControlStyle");}
}
```

最后一项任务是在相关的代码文件中处理`SelectionChanged`事件。在下面的代码中，请注意如何使用继承的`TryFindResource()`方法按名称提取当前资源：

```
private void comboStyles_Changed(object sender, SelectionChangedEventArgs e) {
  // 从列表框中获取选定的样式名称。
  var currStyle = (Style)TryFindResource(lstStyles.SelectedValue);
  if (currStyle == null) return;
  // 设置按钮类型的样式。
  this.btnStyle.Style = currStyle;
}
```

当你运行此应用程序时，你可以即时从这四种按钮样式中选择一种。图 29-14 展示了你完成的应用程序。

![9781484213339_Fig29-14.jpg](img/image01981.jpeg)

图 29-14. 具有不同样式的控件

![Image](img/image01664.jpeg) **源代码** `WpfStyles`项目可以在`Chapter 29`子目录中找到。

## 逻辑树、可视化树和默认模板

既然你已经了解了样式和资源，那么在开始学习如何构建自定义控件之前，还需要研究几个预备主题。具体来说，你需要了解*逻辑树*、*可视化树*和*默认模板*之间的区别。当你在 Visual Studio 或`kaxaml.exe`等工具中输入 XAML 时，你的标记是 XAML 文档的*逻辑视图*。同样，如果你编写 C#代码向`StackPanel`控件添加新项，你就是在向逻辑树中插入新项。本质上，逻辑视图表示你的内容将如何在主`Window`（或其他根元素，如`Page`或`NavigationWindow`）的各种布局管理器中进行定位。

然而，在每个逻辑树背后，都有一个更为详细的表示形式，称为*可视化树*，WPF 在内部使用它来正确地将元素渲染到屏幕上。在任何可视化树中，都会有用于渲染每个对象的模板和样式的完整细节，包括任何必要的绘图、形状、视觉对象和动画。

理解逻辑树和可视化树之间的区别很有用，因为当你构建自定义控件模板时，你本质上是在替换控件默认可视化树的全部或部分，并插入你自己的内容。因此，如果你希望一个`Button`控件被渲染成星形，你可以定义一个新的星形模板并将其插入到`Button`的可视化树中。从逻辑上讲，`Button`仍然是`Button`类型，并且它按预期支持所有属性、方法和事件。但从视觉上看，它呈现出了一个全新的外观。



# 仅凭这一点，WPF 就是一个极其有用的 API

仅凭这一点，WPF 就是一个极其有用的 API，因为其他工具包需要你构建一个全新的类才能制作星形按钮。而使用 WPF，你只需定义新的标记即可。

![Image](img/image01664.jpeg)

**注意** WPF 控件通常被描述为*无外观*的。这指的是 WPF 控件的外观和感觉与其行为完全独立（且可自定义）。

## 以编程方式检查逻辑树

虽然在运行时分析窗口的逻辑树并不是一项非常常见的 WPF 编程活动，但值得一提的是，`System.Windows` 命名空间定义了一个名为 `LogicalTreeHelper` 的类，它允许你在运行时检查逻辑树的结构。为了说明逻辑树、可视化树和控件模板之间的联系，创建一个名为 `TreesAndTemplatesApp` 的新 WPF 应用程序。

更新窗口的标记，使其包含两个 `Button` 控件和一个启用了滚动条的大型只读 `TextBox`。确保使用 IDE 处理每个按钮的 `Click` 事件。以下 XAML 代码可以很好地实现这一点：

```xml
<Window x:Class="TreesAndTemplatesApp.MainWindow"
  xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
  xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
  xmlns:local="clr-namespace:TreesAndTemplatesApp"
  mc:Ignorable="d"
  Title="Fun with Trees and Templates" Height="518"
  Width="836" WindowStartupLocation="CenterScreen">
  <DockPanel LastChildFill="True">
    <Border Height="50" DockPanel.Dock="Top" BorderBrush="Blue">
      <StackPanel Orientation="Horizontal">
        <Button x:Name="btnShowLogicalTree" Content="Logical Tree of Window"
                Margin="4" BorderBrush="Blue" Height="40" Click="btnShowLogicalTree_Click"/>
        <Button x:Name="btnShowVisualTree" Content="Visual Tree of Window"
                BorderBrush="Blue" Height="40" Click="btnShowVisualTree_Click"/>
      </StackPanel>
    </Border>
    <TextBox x:Name="txtDisplayArea" Margin="10" Background="AliceBlue" IsReadOnly="True"
             BorderBrush="Red" VerticalScrollBarVisibility="Auto"
             HorizontalScrollBarVisibility="Auto" />
  </DockPanel>
</Window>
```

在你的 C# 代码文件中，定义一个名为 `_dataToShow` 的 `string` 成员变量。现在，在 `btnShowLogicalTree` 对象的 `Click` 处理程序中，调用一个递归调用自身的辅助函数，以便用 `Window` 的逻辑树填充该字符串变量。为此，你将调用 `LogicalTreeHelper` 的静态 `GetChildren()` 方法。代码如下：

```csharp
private string _dataToShow = string.Empty;

private void btnShowLogicalTree_Click(object sender, RoutedEventArgs e)
{
  _dataToShow = "";
  BuildLogicalTree(0, this);
  txtDisplayArea.Text = _dataToShow;
}

void BuildLogicalTree(int depth, object obj)
{
  // 将类型名称添加到 dataToShow 成员变量中。
  _dataToShow += new string(' ', depth) + obj.GetType().Name + "\n";

  // 如果某个项不是 DependencyObject，则跳过它。
  if (!(obj is DependencyObject))
    return;

  // 为每个逻辑子项进行递归调用。
  foreach (var child in LogicalTreeHelper.GetChildren(
    (DependencyObject)obj))
  {
      BuildLogicalTree(depth + 5, child);
  }
}
```

如果你运行应用程序并单击第一个按钮，你将在文本区域看到打印出的树，它几乎就是原始 XAML 的精确副本（参见图 29-15）。

![9781484213339_Fig29-15.jpg](img/image01982.jpeg)

图 29-15. 在运行时查看逻辑树

## 以编程方式检查可视化树

也可以使用 `System.Windows.Media` 命名空间中的 `VisualTreeHelper` 类在运行时检查 `Window` 的可视化树。

以下是第二个 `Button` 控件（`btnShowVisualTree`）的 `Click` 实现，它执行类似的递归逻辑来构建可视化树的文本表示：

```csharp
private void btnShowVisualTree_Click(object sender, RoutedEventArgs e)
{
  _dataToShow = "";
  BuildVisualTree(0, this);
  txtDisplayArea.Text = _dataToShow;
}

void BuildVisualTree(int depth, DependencyObject obj)
{
  // 将类型名称添加到 dataToShow 成员变量中。
  _dataToShow += new string(' ', depth) + obj.GetType().Name + "\n";
  // 为每个可视化子项进行递归调用。
  for (int i = 0; i < VisualTreeHelper.GetChildrenCount(obj); i++)
  {
    BuildVisualTree(depth + 1, VisualTreeHelper.GetChild(obj, i));
  }
}
```

如图 29-16 所示，可视化树公开了许多较低级别的渲染代理，例如 `ContentPresenter`、`AdornerDecorator`、`TextBoxLineDrawingVisual` 等。

![9781484213339_Fig29-16.jpg](img/image01983.jpeg)

图 29-16. 在运行时查看可视化树

## 以编程方式检查控件的默认模板

回想一下，WPF 使用可视化树来理解如何渲染 `Window` 及其包含的所有元素。每个 WPF 控件都将其自身的渲染命令集存储在其默认模板中。从编程角度讲，任何模板都可以表示为 `ControlTemplate` 类的实例。同样，你可以通过使用名称恰当的 `Template` 属性来获取控件的默认模板，如下所示：

```csharp
// 获取 Button 的默认模板。
Button myBtn = new Button();
ControlTemplate template = myBtn.Template;
```

同样，你可以在代码中创建一个新的 `ControlTemplate` 对象，并将其插入到控件的 `Template` 属性中，如下所示：

```csharp
// 为按钮插入一个新模板。
Button myBtn = new Button();
ControlTemplate customTemplate = new ControlTemplate();

// 假设此方法添加了星形模板的所有代码。
MakeStarTemplate(customTemplate);
myBtn.Template = customTemplate;
```

虽然你可以在代码中构建新模板，但更常见的做法是在 XAML 中构建。然而，在开始构建自己的模板之前，让我们先完成当前示例，并添加在运行时查看 WPF 控件默认模板的功能。这可能是查看模板整体组成的一种非常实用的方法。首先，使用一个新的 `StackPanel` 控件更新窗口的标记，该控件停靠在主 `DockPanel` 的左侧，定义如下（放置在 `<TextBox>` 元素之前）：

```xml
<Border DockPanel.Dock="Left" Margin="10" BorderBrush="DarkGreen"
        BorderThickness="4" Width="358">
  <StackPanel>
    <Label Content="Enter Full Name of WPF Control" Width="340" FontWeight="DemiBold" />
    <TextBox x:Name="txtFullName" Width="340" BorderBrush="Green"
             Background="BlanchedAlmond" Height="22"
             Text="System.Windows.Controls.Button" />
    <Button x:Name="btnTemplate" Content="See Template" BorderBrush="Green"
            Height="40" Width="100" Margin="5"
            Click="btnTemplate_Click" HorizontalAlignment="Left" />
    <Border BorderBrush="DarkGreen" BorderThickness="2" Height="260"
            Width="301" Margin="10" Background="LightGreen" >
      <StackPanel x:Name="stackTemplatePanel" />
    </Border>
  </StackPanel>
</Border>
```

请务必注意空的 `StackPanel`，即 `stackTemplatePanel`，因为你将在代码中引用它。为 `btnTemplate_Click` 事件添加一个空的事件处理函数，如下所示：

```csharp
private void btnTemplate_Click(object sender, RoutedEventArgs e) { }
```

现在你的窗口应该看起来像图 29-17。

![9781484213339_Fig29-17.jpg](img/image01984.jpeg)

图 29-17.



# 更新后的窗口 UI

左上角的文本区域允许您输入位于`PresentationFramework.dll`程序集中的 WPF 控件的完全限定名称。加载库后，您将动态创建对象的实例，并将其显示在左下角的大方块中。最后但同样重要的是，控件的默认模板将显示在右侧的文本区域中。

首先，向您的 C# 类中添加一个类型为 `Control` 的新成员变量，如下所示：

```
private Control _ctrlToExamine = null;
```

以下是其余代码，需要您导入 `System.Reflection`、`System.Xml` 和 `System.Windows.Markup` 命名空间：

```
private void btnTemplate_Click(object sender, RoutedEventArgs e)
{
    _dataToShow = "";
    ShowTemplate();
    txtDisplayArea.Text = _dataToShow;
}

private void ShowTemplate()
{
    // 移除预览区域中当前显示的控件。
    if (_ctrlToExamine != null)
        stackTemplatePanel.Children.Remove(_ctrlToExamine);
    try
    {
        // 加载 PresentationFramework，并创建指定控件的实例。
        // 为显示目的设置大小，然后添加到空的 StackPanel 中。
        Assembly asm = Assembly.Load("PresentationFramework, Version=4.0.0.0," +
            "Culture=neutral, PublicKeyToken=31bf3856ad364e35");
        _ctrlToExamine = (Control)asm.CreateInstance(txtFullName.Text);
        _ctrlToExamine.Height = 200;
        _ctrlToExamine.Width = 200;
        _ctrlToExamine.Margin = new Thickness(5);
        stackTemplatePanel.Children.Add(_ctrlToExamine);

        // 定义一些 XML 设置以保留缩进。
        var xmlSettings = new XmlWriterSettings{Indent = true};

        // 创建一个 StringBuilder 来保存 XAML。
        var strBuilder = new StringBuilder();

        // 基于我们的设置创建一个 XmlWriter。
        var xWriter = XmlWriter.Create(strBuilder, xmlSettings);

        // 现在将 XAML 保存到基于 ControlTemplate 的 XmlWriter 对象中。
        XamlWriter.Save(_ctrlToExamine.Template, xWriter);

        // 在文本框中显示 XAML。
        _dataToShow = strBuilder.ToString();
    }
    catch (Exception ex)
    {
        _dataToShow = ex.Message;
    }
}
```

大部分工作只是调整编译后的 BAML 资源，将其映射为 XAML `string`。图 29-18 展示了您的最终应用程序，显示了 `System.Windows.Controls.DatePicker` 控件的默认模板。该图像显示了日历，通过单击控件右侧的按钮即可访问。

![9781484213339_Fig29-18.jpg](img/image01985.jpeg)

图 29-18. 在运行时调查 `ControlTemplate`

太好了！希望您对逻辑树、可视化树和控件默认模板如何协同工作有了更好的理解。现在，您可以用本章剩余的时间学习如何构建自定义模板和用户控件。

![Image](img/image01664.jpeg) **源代码** `TreesAndTemplatesApp` 项目包含在 `Chapter 29` 子目录中。

## 使用触发器框架构建控件模板

当您为控件构建自定义模板时，可以完全使用 C# 代码来实现。使用这种方法，您可以将数据添加到 `ControlTemplate` 对象，然后将其分配给控件的 `Template` 属性。然而，大多数情况下，您将使用 XAML 定义 `ControlTemplate` 的外观，并添加少量代码（或可能相当多的代码）来驱动运行时行为。

在本章的剩余部分，您将学习如何使用 Visual Studio 构建自定义模板。在此过程中，您将了解 WPF 触发器框架和可视化状态管理器（VSM），并了解如何使用动画为用户合并视觉提示。仅使用 Visual Studio 构建复杂模板可能需要大量的输入和一定的工作量。

可以肯定的是，生产级模板将受益于使用 Expression Blend for Visual Studio（现在是 Visual Studio 的免费配套安装）。然而，鉴于本版文本未包含对 Blend 的覆盖，是时候卷起袖子，敲出一些标记了。

首先，创建一个名为 `ButtonTemplate` 的新 WPF 应用程序。对于此项目，您更感兴趣的是创建和使用模板的机制，因此主窗口的标记非常简单。

```
<Window x:Class="ButtonTemplate.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:ButtonTemplate"
    mc:Ignorable="d"
    Title="Fun with Templates" Height="350" Width="525">
    <StackPanel>
        <Button x:Name="myButton" Width="100" Height="100"
                Click="myButton_Click"/>
    </StackPanel>
</Window>
```

在 `Click` 事件处理程序中，只需显示一个消息框（通过 `MessageBox.Show()`），显示确认单击控件的消息。请记住，当您构建自定义模板时，控件的*行为*是恒定的，但*外观*可能会变化。

目前，此 `Button` 使用默认模板渲染，正如上一个示例所示，该模板是给定 WPF 程序集中的 BAML 资源。当您想定义自己的模板时，您基本上是用自己的创建替换这个默认的可视化树。首先，更新 `<Button>` 元素的定义，使用属性元素语法指定一个新模板。此模板将为控件赋予圆形外观。

```
<Button x:Name="myButton" Width="100" Height="100"
        Click="myButton_Click">
    <Button.Template>
        <ControlTemplate>
            <Grid x:Name="controlLayout">
                <Ellipse x:Name="buttonSurface" Fill = "LightBlue"/>
                <Label x:Name="buttonCaption" VerticalAlignment = "Center"
                     HorizontalAlignment = "Center"
                     FontWeight = "Bold" FontSize = "20" Content = "OK!"/>
            </Grid>
        </ControlTemplate>
    </Button.Template>
</Button>
```

在这里，您定义了一个模板，其中包含一个命名的 `Grid` 控件，该控件包含一个命名的 `Ellipse` 和一个 `Label`。因为您的 `Grid` 没有定义行或列，每个子控件堆叠在前一个控件之上，允许您居中内容。如果您现在运行应用程序，您会注意到 `Click` 事件*仅*在鼠标光标位于 `Ellipse` 边界内时触发（即，不在椭圆边缘周围的角落中）！这是 WPF 模板架构的一个伟大特性：您不需要重新计算命中测试、边界检查或任何其他低级细节。因此，如果您的模板使用 `Polygon` 对象渲染一些古怪的几何形状，您可以放心，鼠标命中测试细节是相对于控件的形状，而不是更大的边界矩形。

## 模板作为资源

目前，您的模板嵌入到特定的 `Button` 控件中，这限制了您的重用选项。理想情况下，您应该将模板放入资源字典中，以便在项目之间重用圆形按钮模板，或者至少将其移动到应用程序资源容器中，以便在此项目内重用。让我们将本地 `Button` 资源移动到应用程序级别。

首先，在属性编辑器中找到 `Button` 的 `Template` 属性（您会在“杂项”部分下找到它）。现在，单击小黑方块图标，选择“转换为新资源”。

从出现的对话框中，定义一个名为 `RoundButtonTemplate` 的新模板，该模板存储在 `Application` 级别（即，在 `App.xaml` 中；参见图 29-19）。

![9781484213339_Fig29-19.jpg](Images/image01986.



# 使用触发器添加视觉提示

## 将资源放入 `App.xaml`

此时，您将在 `Application` 对象的标记中找到以下数据：

```xml
<Application x:Class="ButtonTemplate.App"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:local="clr-namespace:ButtonTemplate"
  StartupUri="MainWindow.xaml">
  <Application.Resources>
    <ControlTemplate x:Key="RoundButtonTemplate" TargetType="{x:Type Button}">
      <Grid x:Name="controlLayout">
        <Ellipse x:Name="buttonSurface" Fill="LightBlue"/>
        <Label x:Name="buttonCaption" VerticalAlignment="Center"
               HorizontalAlignment="Center"
               FontWeight="Bold" FontSize="20" Content="OK!"/>
      </Grid>
    </ControlTemplate>
  </Application.Resources>
</Application>
```

现在，由于此资源对整个应用程序可用，您可以定义任意数量的圆形按钮。创建两个额外的 `Button` 控件，使用此模板进行测试（无需处理这些新项的 `Click` 事件）：

```xml
<StackPanel>
  <Button x:Name="myButton" Width="100" Height="100"
          Click="myButton_Click"
          Template="{StaticResource RoundButtonTemplate}"></Button>
  <Button x:Name="myButton2" Width="100" Height="100"
          Template="{StaticResource RoundButtonTemplate}"></Button>
  <Button x:Name="myButton3" Width="100" Height="100"
          Template="{StaticResource RoundButtonTemplate}"></Button>
</StackPanel>
```

Visual Studio 2015 和 .NET 4.6 默认使用 `DynamicResources`。我更喜欢将 `StaticResources` 作为默认值；在需要时再改用 `DynamicResources`。对于这些示例，请确保将默认的 `DynamicResources` 更改为 `StaticResources`。

## 使用触发器添加视觉提示

当您定义自定义模板时，默认模板的所有视觉提示也会被移除。例如，默认按钮模板包含的标记会告知控件在某些 UI 事件发生时如何显示，例如当它获得焦点、被鼠标点击、启用（或禁用）时等。用户非常习惯这类视觉提示，因为它给控件带来了一种触觉响应。然而，您的 `RoundButtonTemplate` 没有定义任何此类标记，因此无论鼠标活动如何，控件的外观都是相同的。理想情况下，您的控件在被点击时应略有不同（例如通过颜色变化或投影），以让用户知道视觉状态已改变。

当 WPF 首次发布时，添加此类视觉提示的方式是在模板中添加任意数量的触发器，这些触发器通常会在触发条件为真时更改对象属性的值或启动情节提要动画（或两者兼有）。例如，使用以下标记更新您的 `RoundButtonTemplate`，当鼠标悬停在表面上时，控件颜色将变为蓝色，前景色变为黄色：

```xml
<ControlTemplate x:Key="RoundButtonTemplate" TargetType="Button">
  <Grid x:Name="controlLayout">
    <Ellipse x:Name="buttonSurface" Fill="LightBlue" />
    <Label x:Name="buttonCaption" Content="OK!" FontSize="20" FontWeight="Bold"
           HorizontalAlignment="Center" VerticalAlignment="Center" />
  </Grid>
  <ControlTemplate.Triggers>
    <Trigger Property="IsMouseOver" Value="True">
      <Setter TargetName="buttonSurface" Property="Fill" Value="Blue"/>
      <Setter TargetName="buttonCaption" Property="Foreground"
              Value="Yellow"/>
    </Trigger>
  </ControlTemplate.Triggers>
</ControlTemplate>
```

如果再次运行程序，您会发现颜色会根据鼠标是否在 `Ellipse` 区域内而切换。

这是另一个触发器，当控件被鼠标按下时，它会缩小 `Grid`（以及所有子元素）的大小。将其添加到您的 `<ControlTemplate.Triggers>` 集合中：

```xml
<Trigger Property="IsPressed" Value="True">
  <Setter TargetName="controlLayout"
          Property="RenderTransformOrigin" Value="0.5,0.5"/>
  <Setter TargetName="controlLayout" Property="RenderTransform">
    <Setter.Value>
      <ScaleTransform ScaleX="0.8" ScaleY="0.8"/>
    </Setter.Value>
  </Setter>
</Trigger>
```

## `{TemplateBinding}` 标记扩展的作用

您的模板只能应用于 `Button` 控件，因此，按理说您可以在 `<Button>` 元素上设置属性，使模板以独特的方式呈现自身。例如，目前 `Ellipse` 的 `Fill` 属性被硬编码为蓝色，`Label` 的 `Content` 始终设置为字符串值“OK”。如果您想要不同颜色和文本值的按钮，可以在主窗口中定义以下按钮：

```xml
<StackPanel>
  <Button x:Name="myButton" Width="100" Height="100"
          Background="Red" Content="Howdy!"
          Click="myButton_Click"
          Template="{StaticResource RoundButtonTemplate}" />
  <Button x:Name="myButton2" Width="100" Height="100"
          Background="LightGreen" Content="Cancel!"
          Template="{StaticResource RoundButtonTemplate}" />
  <Button x:Name="myButton3" Width="100" Height="100"
          Background="Yellow" Content="Format"
          Template="{StaticResource RoundButtonTemplate}" />
</StackPanel>
```

然而，尽管每个 `Button` 都设置了唯一的 `Background` 和 `Content` 值，您仍然会得到三个包含文本“OK”的蓝色按钮。问题在于，使用模板的控件（`Button`）的属性与模板上的项（例如 `Ellipse` 的 `Fill` 属性）并不完全匹配。同样，尽管 `Label` 确实有 `Content` 属性，但在 `<Button>` 范围内定义的值不会自动路由到模板的内部子元素。

您可以通过在构建模板时使用 `{TemplateBinding}` 标记扩展来解决这些问题。这允许您捕获使用模板的控件所定义的属性设置，并将它们用于设置模板本身的值。以下是 `RoundButtonTemplate` 的重新设计版本，它现在使用此标记扩展将 `Button` 的 `Background` 属性映射到 `Ellipse` 的 `Fill` 属性；它还确保 `Button` 的 `Content` 确实传递给 `Label` 的 `Content` 属性：

```xml
<ControlTemplate x:Key="RoundButtonTemplate" TargetType="Button">
  <Grid x:Name="controlLayout">
    <Ellipse x:Name="buttonSurface" Fill="{TemplateBinding Background}"/>
    <Label x:Name="buttonCaption" Content="{TemplateBinding Content}"
           FontSize="20" FontWeight="Bold"
           HorizontalAlignment="Center" VerticalAlignment="Center" />
  </Grid>
  <ControlTemplate.Triggers>
   ...
  </ControlTemplate.Triggers>
</ControlTemplate>
```

通过此更新，您现在可以创建各种颜色和文本值的按钮（参见图 29-20）。示例 XAML 如下所示：

```xml
<Button x:Name="myButton" Width="100" Height="100" Background="Red" Content="Howdy!"
  Click="myButton_Click" Style="{StaticResource RoundButtonStyle}" />
<Button x:Name="myButton2" Width="100" Height="100" Background="LightGreen" Content="Cancel!"
  Style="{StaticResource RoundButtonStyle}" />
<Button x:Name="myButton3" Width="100" Height="100" Background="Yellow" Content="Format"
  Style="{StaticResource RoundButtonStyle}" />
```

![9781484213339_Fig29-20.jpg](img/image01987.jpeg)

图 29-20



# 模板绑定与高级 WPF 概念

模板绑定允许值传递到内部控件。

## `ContentPresenter` 的作用

在设计模板时，你使用了一个 `Label` 来显示控件的文本值。与 `Button` 类似，`Label` 也支持 `Content` 属性。因此，通过使用 `{TemplateBinding}`，你可以定义一个包含复杂内容（而非简单字符串）的 `Button`。例如：

```
<Button x:Name="myButton4" Width="100" Height="100" Background="Yellow"
        Template="{StaticResource RoundButtonTemplate}">
  <Button.Content>
    <ListBox Height="50" Width="75">
      <ListBoxItem>Hello</ListBoxItem>
      <ListBoxItem>Hello</ListBoxItem>
      <ListBoxItem>Hello</ListBoxItem>
    </ListBox>
  </Button.Content>
</Button>
```

对于这个特定的控件，一切按预期工作。但是，如果你需要将复杂内容传递给一个*没有* `Content` 属性的模板成员，该怎么办？当你想在模板中定义一个通用的*内容显示区域*时，可以使用 `ContentPresenter` 类，而不是特定类型的控件（如 `Label` 或 `TextBlock`）。本示例中无需这样做；不过，以下是一些简单的标记，展示了如何构建一个使用 `ContentPresenter` 来显示控件 `Content` 属性值的自定义模板：

```
<!-- 此按钮模板将显示宿主按钮的 Content 属性所设置的任何内容。 -->
<ControlTemplate x:Key="NewRoundButtonTemplate" TargetType="Button">
  <Grid>
    <Ellipse Fill="{TemplateBinding Background}"/>
    <ContentPresenter HorizontalAlignment="Center"
                      VerticalAlignment="Center"/>
  </Grid>
</ControlTemplate>
```

## 将模板融入样式

目前，你的模板仅定义了 `Button` 控件的基本外观。然而，建立控件基本属性（内容、字号、字重等）的过程是 `Button` 自身的职责。

```
<!-- 目前 Button 必须设置基本属性值，而非模板。 -->
<Button x:Name ="myButton" Foreground ="Black" FontSize ="20" FontWeight ="Bold"
        Template ="{StaticResource RoundButtonTemplate}" Click ="myButton_Click"/>
```

如果你愿意，可以在*模板中*建立这些值。通过这样做，你可以有效地创建默认外观。你可能已经意识到，这是 WPF 样式的职责。当你构建一个样式（用于处理基本属性设置）时，你可以在*样式内部*定义一个模板！以下是 `App.xaml` 中更新后的应用程序资源，已重新命名为 `RoundButtonStyle`：

```
<!-- 包含模板的样式。 -->
<Style x:Key ="RoundButtonStyle" TargetType ="Button">
  <Setter Property ="Foreground" Value ="Black"/>
  <Setter Property ="FontSize" Value ="14"/>
  <Setter Property ="FontWeight" Value ="Bold"/>
  <Setter Property="Width" Value="100"/>
  <Setter Property="Height" Value="100"/>
  <!-- 这里是模板！ -->
  <Setter Property ="Template">
    <Setter.Value>
      <ControlTemplate TargetType ="Button">
        <Grid x:Name="controlLayout">
          <Ellipse x:Name="buttonSurface" Fill="{TemplateBinding Background}"/>
          <Label x:Name="buttonCaption" Content ="{TemplateBinding Content}"
                 HorizontalAlignment="Center" VerticalAlignment="Center" />
        </Grid>
        <ControlTemplate.Triggers>
          <Trigger Property = "IsMouseOver" Value = "True">
            <Setter TargetName = "buttonSurface" Property = "Fill" Value = "Blue"/>
            <Setter TargetName = "buttonCaption" Property = "Foreground" Value = "Yellow"/>
          </Trigger>
          <Trigger Property = "IsPressed" Value="True">
            <Setter TargetName="controlLayout"
                    Property="RenderTransformOrigin" Value="0.5,0.5"/>
            <Setter TargetName="controlLayout" Property="RenderTransform">
              <Setter.Value>
                <ScaleTransform ScaleX="0.8" ScaleY="0.8"/>
              </Setter.Value>
            </Setter>
          </Trigger>
        </ControlTemplate.Triggers>
      </ControlTemplate>
    </Setter.Value>
  </Setter>
</Style>
```

通过此更新，你现在可以通过设置 `Style` 属性来创建按钮控件，如下所示：

```
<Button x:Name="myButton" Background="Red" Content="Howdy!"
        Click="myButton_Click" Style="{StaticResource RoundButtonStyle}"/>
```

虽然按钮的呈现和行为完全相同，但将模板嵌套在样式中的好处是，你可以为常见属性提供一组预设值。至此，关于如何使用 Visual Studio 和触发器框架为控件构建自定义模板的介绍就结束了。虽然 Windows Presentation Foundation API 还有很多内容未在此处探讨，但你应该已经具备了进一步学习的坚实基础。

![Image](img/image01664.jpeg) **源代码** `ButtonTemplate` 项目位于 `第 29 章` 子目录中。

## 总结

本章第一部分探讨了 WPF 的资源管理系统。你首先了解了如何使用二进制资源，然后研究了对象资源的作用。正如你所了解的，对象资源是命名的 XAML 数据块，可以存储在不同位置以便重用内容。

接下来，你学习了 WPF 的动画框架。在这里，你有机会使用 C# 代码以及 XAML 创建一些动画。你了解到，如果在标记中定义动画，需要使用 `<Storyboard>` 元素和触发器来控制执行。然后，你研究了大量使用图形、对象资源和动画的 WPF 样式机制。

你考察了*逻辑树*和*可视化树*之间的关系。逻辑树基本上与你编写的用于描述 WPF 根元素的标记一一对应。在这个逻辑树背后，是一个更深的可视化树，其中包含详细的呈现指令。

接着，研究了*默认模板*的作用。请记住，在构建自定义模板时，你本质上是在移除控件可视化树的全部（或部分）内容，并用你自己的自定义实现来替换它。

# 第 30 章

![image](img/image01666.jpeg)

## 通知、命令、验证与 MVVM

本章将通过介绍 Observable 模式以及 WPF 内置的通知系统，来结束你对 WPF 编程模型的探讨。你还将扩展关于命令和验证的知识。这三项内容是 WPF 中实现 Model-View-ViewModel（MVVM）模式的基础。

第一部分涵盖可观察模型和可观察集合。当类和集合分别实现 `INotifyPropertyChanged` 和 `INotifyCollectionChanged` 时，绑定管理器会使 UI 中的值与绑定的数据保持同步。让 UI 中的数据准确反映数据的当前状态，能显著改善用户体验，并减少在旧技术（如 WinForms）中为实现相同效果所需的手动编码。

基于 Observable 模式，你将研究向应用程序添加验证的机制。验证是任何应用程序的关键部分——不仅要让用户知道出了问题，还要让他们知道*哪里*出了问题。为了告知用户错误是什么，你还将学习如何将验证集成到视图标记中。

接下来，你将更深入地研究 WPF 命令系统，并创建自定义命令来封装程序逻辑，就像你在第 27 章中使用内置命令所做的那样。



# 创建自定义命令与 MVVM

创建自定义命令有诸多优势，包括（但不限于）实现代码复用、逻辑封装以及更清晰的代码结构。最后，你将学习模型-视图-视图模型（MVVM）模式，并了解所有这些内容如何协同支持该模式。图 30-1 展示了本章将要构建的应用程序。

![9781484213339_Fig30-01.jpg](img/image01988.jpeg)

图 30-1. MVVM 的乐趣！

## 模型-视图-视图模型简介

在深入探讨 WPF 中的通知、验证和命令之前，最好先理解本章的最终目标——模型-视图-视图模型（MVVM）模式。

MVVM 源自 Martin Fowler 的表示模型模式，它利用本章讨论的 XAML 特定功能，使 WPF 开发更快速、更清晰。该名称本身描述了模式的三个主要组件：模型、视图、视图模型。

### 模型

模型是数据的对象表示。在本章的示例中，模型是`Inventory`类。这并不意味着实际的数据存储（如 SQL Server），而是*表示*持久层中存储数据的类。

模型通常内置验证功能（你将在本章后面的验证部分看到），并配置为可观察对象，本章后面也会介绍这一点。

### 视图

视图是应用程序的用户界面，设计得非常轻量。可以把它想象成汽车餐厅的菜单板。菜单板显示菜单项和价格，并提供一个机制让用户与后端系统通信。然而，菜单板本身没有任何智能功能，除非它与餐厅本身隔离——在这种情况下，它可能有一个光传感器，在天黑时自动开灯。

MVVM 视图的开发应遵循同样的目标。任何智能功能都应构建在应用程序的其他部分。代码隐藏文件（例如`MainWindow.xaml.cs`）中的唯一代码应直接与操作 UI 相关。它不应基于业务规则或任何需要持久化以供将来使用的内容。虽然这不是 MVVM 的目标，但代码隐藏中代码极少（如果有的话）是一个令人愉快的附带效果。

### 视图模型

在 WPF 和其他 XAML 技术中，视图模型有两个用途：

*   视图模型为视图所需的所有数据提供单一入口。这并不意味着视图模型负责获取实际数据；相反，它调用相关代码（如 EF 存储库）将所有数据整合在一起，使其易于访问。因此，在我的代码中，窗口和视图模型之间通常存在一对一的对应关系，但架构差异可能存在，你的情况可能有所不同。
*   第二个作用是充当视图的控制器。就像菜单板一样，视图模型接收用户的指令，并调用代码确保执行正确的操作。这些代码通常以命令的形式存在。

### 贫血模型或贫血视图模型

在 WPF 早期，当开发者仍在摸索如何最佳实现 MVVM 模式时，关于*在哪里*实现验证和可观察模式等问题曾有过激烈（有时甚至激烈）的讨论。一方（贫血模型派）认为所有内容都应放在视图模型中，因为将这些功能添加到模型会破坏关注点分离。另一方（贫血视图模型派）则认为所有内容都应放在模型中，因为这减少了代码重复。

当然，真正的答案是：视情况而定。

当`INotifyPropertyChanged`、`IDataErrorInfo`和`INotifyDataErrorInfo`在`模型`类上实现时，这确保了相关代码靠近代码的目标（正如你将在本章中看到的），并且每个模型只实现一次。话虽如此，有时你的`视图模型`类本身也需要开发为可观察对象。归根结底，你需要在不使代码过于复杂或不牺牲 MVVM 优势的前提下，确定最合理的方案。

![Image](img/image01664.jpeg) **注意** WPF 有多个可用的 MVVM 框架，例如 MVVMLite、Caliburn.Micro 和 Prism（尽管 Prism 远不止是一个 MVVM 框架）。每个框架都有其优点和（某种程度上）缺点。本章讨论 MVVM 模式以及 WPF 中支持实现该模式的功能。我将选择权留给你——读者——去研究不同的框架，并选择最符合你应用需求的框架。

### WPF 绑定通知系统

WinForms 绑定系统的一个显著缺点是缺乏通知机制。如果数据源中的数据发生变化，UI 不会自动更新。相反，开发者需要在控件上调用`Refresh`方法，控件才会从数据源重新加载数据。这可能导致比实际需要更多的`Refresh`调用，因为大多数开发者希望确保 UI 和数据不会不同步。虽然调用过多不会造成显著的性能问题，但如果调用不足，可能会对用户体验产生负面影响。

基于 XAML 的应用程序中内置的绑定系统通过允许你将数据对象连接到通知系统来纠正这个问题。连接到该系统的类和集合被称为可观察模型和可观察集合，统称为可观察对象。每当可观察模型上的属性值发生变化，或可观察集合发生更改（例如添加、删除或重新排序项）时，它们会引发一个事件（`NotifyPropertyChanged`或`NotifyCollectionChanged`）。绑定框架会自动监听这些事件的发生，并在事件触发时更新绑定的控件。更棒的是，作为开发者，你可以控制哪些属性引发通知。听起来很完美，对吧？嗯，它并*不*完全完美，你很快就会看到。如果完全手动设置可观察模型，涉及相当多的代码。幸运的是，有一个开源框架可以大大简化这个过程，你很快就会看到。

### 可观察模型和集合

在本节中，你将创建一个使用可观察模型和集合的应用程序。首先，创建一个名为`Notifications`的新 WPF 应用程序。该窗体将是一个主从窗体，允许用户使用`ComboBox`选择特定汽车，然后该汽车的详细信息将显示在下面的`TextBox`中。将`MainWindow.xaml`更新为以下标记：

```
<Window x:Class="Notifications.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:Notifications"
    mc:Ignorable="d"
    Title="通知的乐趣！" Height="225" Width="325"
    WindowStartupLocation="CenterOwner">
  <Grid IsSharedSizeScope="True" Margin="5,0,5,5">
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto"/>
      <RowDefinition Height="Auto"/>
    </Grid.RowDefinitions>
    <Grid Grid.Row="0">
      <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" SharedSizeGroup="CarLabels"/>
        <ColumnDefinition Width="*"/>
      </Grid.
```

```xml
<Grid Grid.Row="1">
  <Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto" SharedSizeGroup="CarLabels"/>
    <ColumnDefinition Width="*"/>
  </Grid.ColumnDefinitions>
  <Grid.RowDefinitions>
    <RowDefinition Height="Auto"/>
    <RowDefinition Height="Auto"/>
    <RowDefinition Height="Auto"/>
    <RowDefinition Height="Auto"/>
  </Grid.RowDefinitions>
  <Label Grid.Column="0" Grid.Row="0" Content="品牌"/>
  <TextBox Grid.Column="1" Grid.Row="0" />
  <Label Grid.Column="0" Grid.Row="1" Content="颜色"/>
  <TextBox Grid.Column="1" Grid.Row="1" />
  <Label Grid.Column="0" Grid.Row="2" Content="昵称"/>
  <TextBox Grid.Column="1" Grid.Row="2" />
  <StackPanel Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="3"
      HorizontalAlignment="Right" Orientation="Horizontal" Margin="0,5,0,5">
    <Button x:Name="btnAddCar" Content="添加车辆" Margin="5,0,5,0" Padding="4, 2" />
    <Button x:Name="btnChangeColor" Content="更改颜色" Margin="5,0,5,0"
      Padding="4, 2"/>
  </StackPanel>
</Grid>
```

您的窗口将类似于图 30-2。

![9781484213339_Fig30-02.jpg](img/image01989.jpeg)

图 30-2. 显示库存详细信息的主从窗口

接下来，在解决方案资源管理器中右键单击项目名称，选择“添加”![image](img/image01665.jpeg)“新建文件夹”，命名为`Models`，然后在此新文件夹中创建一个名为`Inventory`的类。初始类如下所示：

```csharp
public class Inventory {
  public int CarId { get; set; }
  public string Make { get; set; }
  public string Color { get; set; }
  public string PetName { get; set; }
}
```

### 添加绑定和数据

下一步是为控件添加绑定语句。为此，请向包含文本框和标签的`Grid`添加一个`DataContext`。将`DataContext`设置为`ComboBox`的`SelectedItem`属性。将包含详细信息控件的`Grid`更新为以下内容：

```xml
<Grid Grid.Row="1" DataContext="{Binding ElementName=cboCars, Path=SelectedItem}">
```

提醒一下，如果未指定`DataContext`，控件将沿着元素树*向上*查找。这使您只需在`TextBox`中指定绑定的路径即可。向`TextBox`添加适当的文本属性和相关绑定，如下所示：

```xml
<TextBox Grid.Column="1" Grid.Row="0" Text="{Binding Path=Make}" />
<TextBox Grid.Column="1" Grid.Row="1" Text="{Binding Path=Color}" />
<TextBox Grid.Column="1" Grid.Row="2" Text="{Binding Path=PetName}" />
```

最后，向`ComboBox`添加数据。在`MainWindow.xaml.cs`中，创建一个新的`Inventory`记录列表，并将`ComboBox`的`ItemsSource`设置为该列表。同时添加`Notifications.Models`命名空间的`using`语句。

```csharp
using Notifications.Models;

public class MainWindow : Window
{
  readonly IList<Inventory> _cars;

  public MainWindow()
  {
    InitializeComponent();
    _cars = new List<Inventory>
    {
      new Inventory {CarId=1,Color="Blue",Make="Chevy",PetName="Kit" },
      new Inventory {CarId=2,Color="Red",Make="Ford",PetName="Red Rider" },
    };
    cboCars.ItemsSource = _cars;
  }
}
```

运行应用程序。您会看到车辆选择器中有两辆车可供选择。选择其中一辆，文本框将自动填充车辆详细信息，如图 30-3 所示。更改其中一辆车的颜色，选择另一辆车，然后返回您编辑过的车辆。您会看到新颜色确实仍然与该车辆关联。这并不稀奇；您已经在之前的示例中见识过 XAML 数据绑定的强大功能。

![9781484213339_Fig30-03.jpg](img/image01990.jpeg)

图 30-3. 包含数据的窗口

### 以编程方式更改车辆数据

虽然前面的示例按预期工作，但如果通过编程方式更改数据，UI 将*不会*反映这些更改，除非您对应用程序进行编程以刷新数据。为了演示这一点，为`btnChangeColor`按钮添加一个事件处理程序，如下所示：

```xml
<Button x:Name="btnAddCar" Content="添加车辆" Margin="5,0,5,0" Padding="4, 2" Click="btnAddCar_Click"/>
```

为`btnChangeColor_Click`事件创建（或让 Visual Studio 为您创建）事件处理程序，如下所示：

```csharp
private void btnChangeColor_Click(object sender, RoutedEventArgs e)
{
}
```

在事件处理程序中，使用`ComboBox`的`SelectedItem`属性从车辆列表中定位选中的记录。如果找到匹配项，则将颜色更改为粉色。代码如下所示：

```csharp
private void btnChangeColor_Click(object sender, RoutedEventArgs e)
{
  var car = _cars.FirstOrDefault(x => x.CarId == ((Inventory)cboCars.SelectedItem)?.CarId);
  if (car != null)
  {
      car.Color = "Pink";
  }
}
```

运行应用程序，选择一辆车，然后单击“更改颜色”按钮。界面上没有任何可见变化。选择另一辆车，然后返回最初选择的车辆。现在您会看到更新后的值。这对用户来说体验非常糟糕！

现在为`btnAddCar`按钮添加一个事件处理程序，如下所示：

```xml
<Button x:Name="btnAddCar" Content="添加车辆" Margin="5,0,5,0" Padding="4,2" Click="btnAddCar_Click"/>
```

为`btnAddCar_Click`事件处理程序添加事件处理程序（或让 Visual Studio 为您创建），如下所示：

```csharp
private void btnAddCar_Click(object sender, RoutedEventArgs e)
{
}
```

在`btnAddCar_Click`事件处理程序中，向`Inventory`列表添加一条新记录。

```csharp
private void btnAddCar_Click(object sender, RoutedEventArgs e)
{
  var maxCount = _cars?.Max(x => x.CarId) ?? 0;
  _cars?.Add(new Inventory { CarId=++maxCount,Color="Yellow",Make="VW",PetName="Birdie"});
}
```

运行应用程序，单击“添加车辆”按钮，然后检查`ComboBox`的内容。即使您知道列表中有三辆车，但只显示了两辆！

要纠正这两个问题，您将使用可观察模型和可观察集合。这些更改将在接下来的章节中介绍。

### 可观察模型

模型属性数据更改后未在 UI 中显示的问题，可以通过在`Inventory`模型类上实现`INotifyPropertyChanged`接口来解决。`INotifyPropertyChanged`接口仅公开一个事件：`PropertyChangedEvent`。只要类实现了`INotifyPropertyChanged`接口，XAML 绑定引擎就会监听每个绑定属性的此事件。该接口如下所示：

```csharp
public interface INotifyPropertyChanged
{
  event PropertyChangedEventHandler PropertyChanged;
}
```

`PropertyChanged`事件接受一个对象引用和一个`PropertyChangedEventArgs`类的新实例，如下所示：

```csharp
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs("Model"));
```

第一个参数是引发事件的对象实例。`PropertyChangedEventArgs`构造函数接受一个字符串，该字符串指示已更改且需要更新的属性。当事件被引发时，绑定引擎会查找绑定到该实例上命名属性的任何控件。如果您将`string.Empty`传递给`PropertyChangedEventArgs`，则该实例的所有绑定属性都将被更新。

通过在您希望自动更新的属性的 setter 中引发`PropertyChanged`事件，您可以控制哪些属性参与自动更新。这通常是模型类上的所有属性，但您可以根据应用程序的要求选择省略某些属性。
```


与其在每个已列举属性的 setter 中直接触发事件，一种常见的模式是创建一个辅助方法（通常命名为 `OnPropertyChanged()`），由该方法代表这些属性触发事件，通常放在模型的基类中。在 .NET 4.5 之前的版本中，你必须将属性的字符串名称传递给辅助方法。如果类的属性名发生了更改，你必须记得更新传递给辅助方法的字符串，否则更新将无法生效。从 .NET 4.5 开始，你可以利用 `[CallerMemberName]` 特性。该特性会将调用辅助方法的方法（即你的属性 setter）的名称赋值给 `propertyName` 参数。在 `Inventory` 类中添加一个方法（命名为 `OnPropertyChanged()`），并像这样触发 `PropertyChangedEvent`：

```
internal void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

接下来，更新 `Inventory` 类中的每一个自动属性，使其拥有完整的 getter 和 setter 以及一个支持字段。当值发生更改时，调用 `OnPropertyChanged` 辅助方法。以下是更新后的 `CarId` 属性：

```
private int _carId;
public int CarId
{
    get { return _carId; }
    set
    {
        if (value == _carId) return;
        _carId = value;
        OnPropertyChanged();
    }
}
```

`Inventory` 类经历了几处更改，包括实现 `INotifyPropertyChanged` 事件、触发 `PropertyChanged` 事件，以及将所有自动属性转换为带有支持字段的显式属性。更新后的类如下所示：

```
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace Notifications.Models
{
    public class Inventory : INotifyPropertyChanged
    {
        private int _carId;
        public int CarId
        {
            get { return _carId; }
            set
            {
                if (value == _carId) return;
                _carId = value;
                OnPropertyChanged();
            }
        }

        private string _make;
        public string Make
        {
            get { return _make; }
            set
            {
                if (value == _make) return;
                _make = value;
                OnPropertyChanged();
            }
        }

        private string _color;
        public string Color
        {
            get { return _color; }
            set
            {
                if (value == _color) return;
                _color = value;
                OnPropertyChanged();
            }
        }

        private string _petName;
        public string PetName
        {
            get { return _petName; }
            set
            {
                if (value == _petName) return;
                _petName = value;
                OnPropertyChanged();
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        internal void OnPropertyChanged([CallerMemberName] string propertyName = "")
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

再次运行应用程序。选择一辆车并点击“更改颜色”按钮。你将立即在 UI 中看到更改。第一个问题解决了！

### 使用 `nameof`

C# 6 的一个新特性是 `nameof` 运算符，它提供传递给 `nameof` 方法的项的字符串名称。你可以在 setter 中调用 `OnPropertyChanged` 时使用它，如下所示：

```
private string _color;
public string Color
{
    get { return _color; }
    set
    {
        if (value == _color) return;
        _color = value;
        OnPropertyChanged(nameof(Color));
    }
}
```

请注意，当你使用 `nameof` 方法时，不必从 `OnPropertyChanged` 中移除 `[CallerMemberName]` 特性（尽管它变得不再必要）。最终，是使用 `nameof` 方法还是 `[CallerMemberName]` 特性，取决于个人选择。

### 可观察集合

下一个要解决的问题是当集合内容发生更改时更新 UI。

这通过实现 `INotifyCollectionChanged` 接口来完成。与 `INotifyPropertyChanged` 接口类似，该接口暴露一个事件，即 `CollectionChanged` 事件。与 `INotifyPropertyChanged` 事件不同，手动实现此接口不仅仅是调用 setter 中的一个方法。你需要创建一个完整的 `List` 实现，并在列表发生任何更改时触发 `CollectionChanged` 事件。

`CollectionChanged` 事件接受一个参数，即 `CollectionChangedEventArgs` 的一个新实例。`CollectionChangedEventArgs` 的构造函数根据操作接受一个或多个参数。第一个参数始终是 `NotifyCollectionChangedAction` 枚举值之一，它通知绑定引擎列表发生了什么变化。`NotifyCollectionChangedAction` 枚举的值如表 30-1 所示。

**表 30-1.** `NotifyCollectionChangedAction` 枚举值

| 成员 | 含义 |
| --- | --- |
| `Add` | 一个或多个项被添加到集合中。 |
| `Move` | 一个或多个项在集合中移动。 |
| `Remove` | 一个或多个项从集合中移除。 |
| `Replace` | 一个或多个项在集合中被替换。 |
| `Reset` | 变化太大，最佳选择是重新开始并重新绑定与集合相关的所有内容。 |

`NotifyCollectionChangedEventArgs` 构造函数的选项根据所声明的操作而变化。表 30-2 列出了操作以及传递给构造函数的附加参数。

**表 30-2.** `NotifyCollectionChangedEventArgs` 构造函数选项

| 操作 | 附加参数 |
| --- | --- |
| `Reset` | 无 |
| `Add (单个)` | 要添加的项，[可选] 添加位置的索引 |
| `Add (列表)` | 要添加的项，[可选] 添加位置的索引 |
| `Remove (单个)` | 要移除的项，[可选] 要移除项的索引 |
| `Remove (列表)` | 要移除的项，[可选] 移除位置的起始索引 |
| `Move (单个)` | 要移动的项，原始索引，目标索引 |
| `Move (列表)` | 要移动的项，原始起始索引，目标索引 |
| `Replace (单个)` | 要添加的项，要移除的项，[可选] 更改的索引 |
| `Replace (列表)` | 要添加的项，要移除的项，[可选] 更改的起始索引 |

这里有很多变化。下一节将展示适用于 `IList<T>` 的选项。

### 构建自定义 `IList<Inventory>`

为了看一个示例，在你的 `Models` 目录中创建一个新类，并将其命名为 `InventoryList`。实现 `IList<Inventory>` 和 `INotifyCollectionChanged` 接口，当这些接口被存根化后，将产生以下代码：

```
public class InventoryList : IList<Inventory>, INotifyCollectionChanged
{
    public IEnumerator<Inventory> GetEnumerator()
    {
        throw new System.NotImplementedException();
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }

    public void Add(Inventory item)
    {
        throw new System.NotImplementedException();
    }

    public void Clear()
    {
        throw new System.NotImplementedException();
    }

    public bool Contains(Inventory item)
    {
        throw new System.NotImplementedException();
    }

    public void CopyTo(Inventory[] array, int arrayIndex)
    {
        throw new System.NotImplementedException();
    }

    public bool Remove(Inventory item)
    {
        throw new System.NotImplementedException();
    }

    public int Count { get; }
    public bool IsReadOnly { get; }
    public int IndexOf(Inventory item)
    {
        throw new System.NotImplementedException();
    }

    public void Insert(int index, Inventory item)
    {
        throw new System.NotImplementedException();
    }

    public void RemoveAt(int index)
    {
        throw new System.NotImplementedException();
    }
}
```


```csharp
NotImplementedException();   }    public Inventory this[int index]   {     get { throw new System.NotImplementedException(); }     set { throw new System.NotImplementedException(); }   }    public event NotifyCollectionChangedEventHandler CollectionChanged; }
```

首先，通过为 `CollectionChanged` 事件添加一个名为 `OnCollectionChanged` 的辅助方法来更新此类。在此方法中，如果 `CollectionChanged` 不为 null，则调用它，如下所示：

```csharp
public event OnCollectionChangedEventHandler CollectionChanged;
private void OnCollectionChanged(NotifyCollectionChangedEventArgs args)
{
    CollectionChanged?.Invoke(this, args);
}
```

接下来，添加一个类型为 `IList<Inventory>` 的私有字段 `_inventories`，以及一个接受 `IList<Inventory>` 并初始化该字段的新构造函数，如下所示：

```csharp
private readonly IList<Inventory> _inventories;
public InventoryList(IList<Inventory> inventories)
{
  _inventories = inventories;
}
```

接下来，添加一些列表的基础方法。这些方法不会改变列表的状态，但对于实现 `IList<T>` 是必需的，如下所示：

```csharp
public IEnumerator<Inventory> GetEnumerator() => _inventories.GetEnumerator();

IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();

public bool Contains(Inventory item) => _inventories.Contains(item);

public void CopyTo(Inventory[] array, int arrayIndex)
{
    _inventories.CopyTo(array, arrayIndex);
}

public int Count => _inventories.Count;

public bool IsReadOnly => _inventories.IsReadOnly;

public int IndexOf(Inventory item) => _inventories.IndexOf(item);
```

第一个需要完善的方法是 `Add` 方法。将项目添加到 `_inventories` 列表中，并调用 `OnCollectionChanged` 方法，传入 `NotificationCollectionChangedAction.Add` 值和要添加的新项目。更新后的代码如下所示：

```csharp
public void Add(Inventory item)
{
  _inventories.Add(item);
  OnCollectionChanged(new NotifyCollectionChangedEventArgs(NotifyCollectionChangedAction.Add, item));
}
```

`Insert` 方法在指定索引处添加一条记录。在该方法中，将项目插入到 `_inventories` 列表的正确索引处。然后调用 `OnCollectionChanged` 方法，传入 `NotificationCollectionChangedAction.Add` 值、要添加的新项目以及更改的索引。更新后的代码如下所示：

```csharp
public void Insert(int index, Inventory item)
{
  _inventories.Insert(index, item);
  OnCollectionChanged(new NotifyCollectionChangedEventArgs(NotifyCollectionChangedAction.Add, item, index));
}
```

要执行替换（使用索引器）方法，请在 `OnCollectionChanged` 调用中传入 `NotifyCollectionChangedAction.Replace` 值和更新后的项目：

```csharp
public Inventory this[int index]
{
  get { return _inventories?[index]; }
  set
  {
    _inventories[index] = value;
    OnCollectionChanged(new NotifyCollectionChangedEventArgs(
        NotifyCollectionChangedAction.Replace, _inventories[index]));
  }
}
```

接下来，更新 `Remove` 方法。从 `_inventories` 列表中移除项目，并调用 `OnCollectionChanged` 方法，传入 `NotificationCollectionChangedAction.Remove` 值和要移除的项目。更新后的代码如下所示：

```csharp
public bool Remove(Inventory item)
{
    var removed = _inventories.Remove(item);
    if (removed)
    {
        OnCollectionChanged(new NotifyCollectionChangedEventArgs(
            NotifyCollectionChangedAction.Remove, item));
    }
    return removed;
}
```

接下来，更新 `RemoveAt` 方法。`IList<T>` 接口上的 `RemoveAt` 方法只接受一个索引，而 `NotifyCollectionEventArgs` 构造函数没有只接受索引的版本。因此，在从列表中移除对象之前，需要先从 `_inventories` 列表中获取对正确对象的引用。然后，使用提供的索引值从 `_inventories` 列表中移除项目。

最后，调用 `OnCollectionChanged` 方法，传入 `NotificationCollectionChangedAction.Remove` 值、要移除的项目以及索引。

![Image](img/image01664.jpeg) **注意** 如果没有获取到正确对象的引用，则必须将 `NotifyCollectionChangedEventArgs.Reset` 传递给事件，这可能会影响性能，因为它会刷新 UI 中绑定到此列表的所有内容。

更新后的代码如下所示：

```csharp
public void RemoveAt(int index)
{
  var itm = _inventories[index];
  _inventories.RemoveAt(index);
  OnCollectionChanged(new NotifyCollectionChangedEventArgs(
    NotifyCollectionChangedAction.Remove,itm,index));
}
```

最后，更新 `Clear` 方法。由于这会完全更改列表，因此传入 `NotifyCollectionChangedAction.Reset`，如下所示：

```csharp
public void Clear()
{
  _inventories.Clear();
  OnCollectionChanged(new NotifyCollectionChangedEventArgs(NotifyCollectionChangedAction.Reset));
}
```

现在，你已经创建了一个同时实现 `INotifyCollectionChanged` 的自定义 `IList<Inventory>`，是时候在应用程序中使用它了。打开 `MainForm.xaml.cs`，将 `_cars` 变量的类型更改为 `InventoryList`，并更新构造函数以创建一个新的 `InventoryList`，如下所示：

```csharp
private readonly InventoryList _cars;
public MainWindow()
{
    InitializeComponent();
    _cars = new InventoryList(new List<Inventory>
    {
        //IsChanged 必须位于列表末尾
        new Inventory {CarId=1,Color="Blue",Make="Chevy",PetName="Kit", IsChanged = false},
        new Inventory {CarId=2,Color="Red",Make="Ford",PetName="Red Rider", IsChanged = false },
    });
    cboCars.ItemsSource = _cars;
}
```

运行应用程序，单击“添加汽车”按钮，并验证组合框中的汽车数量确实增加了。现在，通过在“更改颜色”按钮后添加一个新按钮来测试删除记录。将新按钮命名为 `btnRemoveCar`，将内容设置为“移除汽车”，并将 `Click` 事件设置为 `btnRemoveCar_Click`，如下所示：

```xml
<Button x:Name="btnRemoveCar" Content="移除汽车" Margin="5,0,5,0" Padding="4,2" Click="btnRemoveCar_Click"/>
```

创建事件处理程序（或让 Visual Studio 为你创建），并添加一个调用以从 `_cars` 列表中移除第一条记录。代码如下所示：

```csharp
private void btnRemoveCar_Click(object sender, RoutedEventArgs e)
{
  _cars.RemoveAt(0);
}
```

运行应用程序，单击“移除汽车”按钮，并验证组合框中的汽车数量确实减少了。集合更改但 UI 未更新的问题确实已解决，但这需要编写相当多的代码。

## 使用 ObservableCollections

幸运的是，有一种比创建自己的集合简单得多的方法。`ObservableCollection<T>` 类实现了 `INotifyCollectionChanged`、`INotifyPropertyChanged` 和 `Collection<T>`，并且它是框架的一部分。无需额外工作！为了演示这一点，为 `System.Collections.ObjectModel` 添加一个 `using` 语句，然后将 `MainWindow.xaml.cs` 中 `_cars` 的私有字段和构造函数更新为以下内容：

```csharp
readonly ObservableCollection<Inventory> _cars;
public MainWindow()
{
  InitializeComponent();
  _cars = new ObservableCollection<Inventory>
  {
    new Inventory {CarId=1,Color="Blue",Make="Chevy",PetName="Kit" },
    new Inventory {CarId=2,Color="Red",Make="Ford",PetName="Red Rider" },
  };
  cboCars.ItemsSource = _cars;
}
```

再次运行应用程序，并单击“添加汽车”和“移除汽车”按钮。你将看到新记录正确地出现（和消失）。

## 实现脏标记

可观察模型的另一个优点是跟踪状态更改。虽然某些对象关系映射器（ORM，如 Entity Framework）提供了一些基本的状态跟踪，但使用可观察模型时，脏跟踪（跟踪对象的一个或多个值何时发生更改）变得非常简单。


向`Inventory`类添加一个名为`IsChanged`的布尔属性。确保像`Inventory`类中的其他属性一样调用`OnPropertyChanged`。

```csharp
private bool _isChanged;
public bool IsChanged
{
    get { return _isChanged; }
    set
    {
        if (value == _isChanged) return;
        _isChanged = value;
        OnPropertyChanged();
    }
}
```

打开`MainWindows.xaml`，并在包含详细信息`TextBox`的`Grid`中添加一个额外的`RowDefinition`。该`Grid`的起始部分如下所示：

```xml
<Grid Grid.Row="1" DataContext="{Binding ElementName=cboCars, Path=SelectedItem}">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" SharedSizeGroup="CarLabels"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
    </Grid.RowDefinitions>
```

在该`Grid`的末尾，添加一个`Label`和一个`CheckBox`，然后将`CheckBox`绑定到`IsChanged`属性，如下所示：

```xml
<Label Grid.Column="0" Grid.Row="4" Content="Is Changed"/>
<CheckBox Grid.Column="1" Grid.Row="4" VerticalAlignment="Center"
    Margin="10,0,0,0" IsEnabled="False" IsChecked="{Binding Path=IsChanged}" />
```

每当其他属性发生变化时，都需要将`IsChanged`属性设置为`true`。最佳实现位置是在`OnPropertyChanged`辅助方法中，因为每当属性发生变化时都会调用它。还需要确保在`IsChanged`本身发生变化时不要将其设置为`true`，否则会导致堆栈溢出异常！打开`Inventory.cs`并将`OnPropertyChanged`方法更新为以下内容（使用了前面讨论过的`nameof`方法）：

```csharp
protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
    if (propertyName != nameof(IsChanged))
    {
        IsChanged = true;
    }
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

如果现在运行应用程序，你会发现每条记录都显示为已更改，即使你实际上没有更改任何内容！这是因为对象创建时会设置属性值，而设置任何值都会调用`OnPropertyChanged`。这会将对象的`IsChanged`属性设置为`true`。要纠正此问题，请在对象初始化代码中将`IsChanged`属性作为最后一个属性设置为`false`。打开`MainWindow.xaml.cs`并将创建列表的代码更改为以下内容：

```csharp
_cars = new ObservableCollection<Inventory>
{
    //IsChanged must be last in the list
    new Inventory {CarId=1,Color="Blue",Make="Chevy",PetName="Kit", IsChanged = false},
    new Inventory {CarId=2,Color="Red",Make="Ford",PetName="Red Rider", IsChanged = false },
};
```

再次运行应用程序，选择一个车辆，然后单击“Change Color”按钮。你会看到复选框随着新颜色一起被选中，如图 Figure 30-4 所示。

![9781484213339_Fig30-04.jpg](img/image01991.jpeg)

Figure 30-4. 显示`IsDirty`标志

## 通过 UI 交互更新源

你可能会注意到，如果在 UI 中输入文本，“Is Changed”复选框实际上直到你从正在编辑的控件中跳出（Tab 键移出）时才会被选中。这是由于`TextBox`绑定上的`UpdateSourceTrigger`属性所致。`UpdateSourceTrigger`决定了什么事件（例如值更改、跳出等）会导致 UI 更新底层数据。有四个选项，如表 Table 30-3 所示。

Table 30-3. `UpdateSourceTrigger`值

| 成员 | 含义 |
| --- | --- |
| `Default` | 设置为控件的默认值（例如，`TextBox`的`LostFocus`）。 |
| `Explicit` | 仅在调用`UpdateSource`方法时更新源对象。 |
| `LostFocus` | 当控件失去焦点时更新。`TextBox`的默认值。 |
| `PropertyChanged` | 一旦属性更改就立即更新。`CheckBox`的默认值。 |

`TextBox`的默认值是`LostFocus`。通过将 Color `TextBox`的绑定更新为以下 XAML，将其更改为`PropertyChanged`：

```xml
<TextBox Grid.Column="1" Grid.Row="1"
    Text="{Binding Path=Color, UpdateSourceTrigger=PropertyChanged}" />
```

现在，当你运行应用程序并开始在 Color 文本框中输入时，“Is Changed”复选框会立即被选中。你可能会问为什么`TextBox`的默认值设置为`LostFocus`。模型的任何验证（将在下一节中介绍）都会在每次引发`PropertyChanged`事件时触发。对于`TextBox`，这可能会导致错误持续闪烁，直到用户输入正确的值。例如，如果验证规则不允许`TextBox`中的字符少于五个，那么每次按键都会显示错误，直到用户输入五个或更多字符。在这种情况下，最好等待用户跳出`TextBox`（完成文本更改后）再触发`PropertyChanged`事件。

## 最终总结

使用`INotifyPropertyChanged`和`INotifyCollectionChanged`可以通过保持数据和 UI 同步来改善应用程序的用户体验。虽然这两个接口都不复杂，但它们确实需要对代码进行更新。幸运的是，微软包含了`ObservableCollection`类来处理创建可观察集合的所有底层工作。不幸的是，你必须自己为可观察模型提供所有底层实现。虽然这不是一项困难的任务，但这意味着你需要触及模型中的每个 setter。如果你从现有数据库创建模型，并使用 ORM（如 Entity Framework），这可能会出现问题，因为重新生成模型类时，你的模型将被覆盖。幸运的是，通过一个开源库可以解决这个问题，你将在本章后面使用它。

![Image](img/image01664.jpeg) **源代码** Notifications 项目可以在`Chapter 30`子目录中找到。

## 验证

现在你已经实现了`INotifyPropertyChanged`并使用了`ObservableCollection`，是时候为应用程序添加验证了。应用程序需要验证用户输入，并在输入的数据不正确时向用户提供反馈。本节涵盖了现代 WPF 应用程序中最常见的验证机制，但这些仍然只是 WPF 内置功能的一部分。

![Image](img/image01664.jpeg) **注意** 有关 WPF 中所有验证方法的完整说明，请参阅 Matthew McDonald 的《Pro WPF in C# 4.5》，可从 Apress 获取，网址为`www.apress.com/9781430243656`。

验证发生在数据绑定尝试更新数据源时。除了内置验证（例如属性 setter 中的异常）之外，你还可以创建自定义验证规则。如果*任何*验证规则（内置或自定义）失败，`Validation`类（稍后讨论）就会发挥作用。

### 为验证示例更新示例

对于验证示例，你可以继续在同一个项目中工作。更新`MainWindow.xaml`，添加一个额外的行来包含`CarId`属性的`Label`和`TextBox`。最好的方法是打开窗口的设计器，使用鼠标添加另一行。确保在文档大纲中选择底部的`Grid`，并将鼠标悬停在其左侧附近。在黄色线条显示时，尽可能靠近顶部单击鼠标（Figure 30-5）。

![9781484213339_Fig30-05.jpg](img/image01992.jpeg)

Figure 30-5. 使用设计器添加新的 Grid 行

这将在`Grid`中创建一个新行，并将较高行中每个元素的行号增加一。



你需要清理标记，移除设计师插入的边距和其他值，但这是在`Grid`中早期添加新行的最简单方法。在新行中，添加一个内容设置为“Id”的`Label`，以及一个绑定到`CarId`属性的`TextBox`。新控件的标记如下所示：

```
<Label Grid.Column="0" Grid.Row="0" Content="Id"/>
<TextBox Grid.Column="1" Grid.Row="0" Text="{Binding Path=CarId}" />
```

当你运行应用并选择一条记录时，Id 文本框会自动填入主键值（如预期）。更新后的窗口应如图图 30-6 所示。

![9781484213339_Fig30-06.jpg](img/image01993.jpeg)

图 30-6. 更新后显示 CarId

现在你已经更新了核心应用程序，是时候探索 WPF 中的验证了。

## Validation 类

在向项目添加验证之前，理解`Validation`类非常重要。该类是验证框架的一部分，提供了可用于显示验证结果的方法和附加属性。在处理验证错误时，`Validation`类有三个常用主要属性（如表 30-4 所示）。在本章接下来的部分中，你将使用到这些属性。

表 30-4. `Validation`类的关键成员

| 成员 | 含义 |
| --- | --- |
| `HasError` | 附加属性，指示验证规则在流程中某处失败 |
| `Errors` | 所有活动`ValidationError`对象的集合 |
| `ErrorTemplate` | 当`HasError`设置为 true 时，变得可见并装饰绑定元素的控件模板 |

### 验证选项

如前所述，XAML 技术提供了多种将验证逻辑集成到应用程序中的机制。在接下来的章节中，你将研究三种最常用的验证选择。

### 异常通知

虽然不应使用异常来强制执行业务逻辑，但异常确实可能发生，并且应该得到适当处理。如果代码中未处理异常，用户应收到问题的视觉反馈。WPF 与 WinForms 的一个变化是，绑定异常（默认情况下）不会显示给用户，而是被“吞没”。作为开发者，你必须选择显示错误。

要测试这一点，请运行应用，从`ComboBox`中选择一条记录，然后清除`Id`值。回想一下你之前添加的`CarId`属性定义，它被定义为`int`（而不是`nullable int`），因此需要数值。当你从 Id 字段移开焦点时，绑定框架会将空字符串发送到`CarId`属性，由于空字符串无法转换为`int`，setter 中会抛出异常。但是，由于你尚未选择显示异常，用户不会得到任何提示。

这样做很容易；你只需在绑定语句中添加`ValidatesOnExceptions = true`。更新`MainWindow.xaml`中的绑定语句，包含`ValidatesOnExceptions = true`，如下所示：

```
<TextBox Grid.Column="1" Grid.Row="0"
  Text="{Binding Path=CarId, ValidatesOnExceptions=True}" />
<TextBox Grid.Column="1" Grid.Row="1"
  Text="{Binding Path=Make, ValidatesOnExceptions=True}" />
<TextBox Grid.Column="1" Grid.Row="2"
  Text="{Binding Path=Color, ValidatesOnExceptions=True}" />
<TextBox Grid.Column="1" Grid.Row="3"
  Text="{Binding Path=PetName, ValidatesOnExceptions=True}" />
```

再次运行应用，选择一辆车，然后再次清除 Id 文本框。当你从 Id 文本框移开焦点时，一个红色框会包围它。由于你已更新绑定语句以验证异常，错误会通过装饰 Id 文本框的红色框显示出来（如图 30-7 所示）。

![9781484213339_Fig30-07.jpg](img/image01994.jpeg)

图 30-7. 默认错误模板

红色框是`Validation`对象的`ErrorTemplate`属性，充当绑定控件的装饰器。虽然默认外观表明确实存在错误，但没有任何指示说明*哪里*出了问题。好消息是，`ErrorTemplate`是完全可定制的，你将在本章后面看到。

### IDataErrorInfo

`IDataErrorInfo`接口提供了一种向模型类添加验证的机制。由于你直接将接口添加到模型类中，并且验证代码放在模型类（或分部类）中，这有助于减少项目中重复的验证代码。例如，在 WinForms 中，验证通常在 UI 本身中进行，这意味着每个使用`Inventory`类（在此示例中）的表单都必须添加相同的验证代码。如果规则发生变化，每个这样的表单都必须更新。实现可以放在单独的文件中作为分部类，这一事实可以防止在从现有数据库反向工程模型时覆盖你的代码（如第 23 章所示）。

如下所示的`IDataErrorInfo`接口包含两个属性：一个索引器和一个名为`Error`的字符串属性。请注意，WPF 绑定引擎不使用`Error`属性。

```
public interface IDataErrorInfo {
  string this[string columnName] { get; }
  string Error { get; }
}
```

你很快就会添加`Inventory`分部类，但首先需要更新`Inventory.cs`类并将其标记为分部。接下来，在`Models`目录中添加另一个名为`InventoryPartial.cs`的类。将此类重命名为`Inventory`，确保该类标记为`partial`，并添加`IDataErrorInfo`接口。最后，实现接口的 API。初始代码如下所示：

```
public partial class Inventory : IDataErrorInfo {
  public string this[string columnName]
  {
    get { return string.Empty; }
  }

  public string Error { get; }
}
```

每次在对象上引发`PropertyChanged`事件时，都会调用索引器。事件中的属性名称用作索引器中的`columnName`参数。如果索引器返回`string.Empty`，框架会假定所有验证都通过，并且不存在错误条件。如果索引器返回除`string.Empty`之外的任何内容，则假定该对象实例的属性上存在错误，并且绑定到此属性（以及此类的特定实例）的每个控件都被认为有错误。一个注意事项是，只有在绑定语句中将`ValidatesOnDataErrors`设置为`true`时，控件才会启用`Validation`类。如果没有（就像上一个示例中 setter 中的异常一样），验证错误会被吞没，用户不会收到通知。如果`ValidatesOnDataErrors`设置为 true，则`Validation`对象的`HasError`属性会设置为 true，并且`ErrorTemplate`装饰器会被激活。

接下来，你将在`InventoryPartial.cs`的索引器中添加一些简单的验证逻辑。验证规则很简单：

*   如果`Make`等于 ModelT，则将错误设置为“Too Old”。
*   如果`Make`等于 Chevy 且`Color`等于 Pink，则将错误设置为$”{Make}’s don’t come in {Color}”。

首先为每个属性添加一个 switch 语句。为了避免在 case 语句中使用魔术字符串，你将再次使用`nameof`方法。如果代码贯穿 switch 语句，则返回`string.Empty`。代码如下所示：

```
public string this[string columnName] {
  get
  {
    switch (columnName)
    {
      case nameof(CarId):
        break;
      case nameof(Make):
        break;
      case nameof(Color):
        break;
      case nameof(PetName):
        break;
    }
    return string.Empty;
  }
}
```

接下来，添加验证规则。



在合适的 `case` 语句中，根据上述规则添加对属性值的检查。在 `Make` 属性的 `case` 语句中，首先检查确保值不是 `ModelT`。如果是，则返回错误。如果通过检查，下一行将调用一个辅助方法，如果违反第二条规则则返回错误，否则返回 `string.Empty`。在 `Color` 属性的 `case` 语句中，同样调用该辅助方法。代码如下：

```csharp
public string this[string columnName] {
  get
  {
    switch (columnName)
    {
      case nameof(CarId):
        break;
      case nameof(Make):
        if (Make == "ModelT")
        {
          return "Too Old";
        }
        return CheckMakeAndColor();
      case nameof(Color):
        return CheckMakeAndColor();
      case nameof(PetName):
        break;
    }
    return string.Empty;
  }
}

internal string CheckMakeAndColor() {
    if (Make == "Chevy" && Color == "Pink")
    {
        return $"{Make}’s don’t come in {Color}";
        //AddError(nameof(Color), $"{Make}’s don’t come in {Color}");
        //hasError = true;
    }
    return string.Empty;
}
```

作为最后一步，更新 `Binding` 语句，添加 `ValidatesOnDataErrors = true`，如下代码所示：

```xml
<TextBox Grid.Column="1" Grid.Row="0"
    Text="{Binding Path=CarId, ValidatesOnExceptions=True, ValidatesOnDataErrors=True}" />
<TextBox Grid.Column="1" Grid.Row="1"
    Text="{Binding Path=Make, ValidatesOnExceptions=True, ValidatesOnDataErrors=True}" />
<TextBox Grid.Column="1" Grid.Row="2"
    Text="{Binding Path=Color, ValidatesOnExceptions=True, ValidatesOnDataErrors=True}" />
<TextBox Grid.Column="1" Grid.Row="3"
    Text="{Binding Path=PetName, ValidatesOnExceptions=True, ValidatesOnDataErrors=True}" />
```

运行应用，选择 Red Rider 车辆（福特），并将 `Make` 改为 `ModelT`。一旦你离开该字段，红色错误装饰器就会出现。现在从下拉列表中选择 Kit（雪佛兰），点击 Change Color 按钮将颜色改为 Pink。`Color` 字段上会立即出现红色错误装饰器，但 `Make` 文本框上不会出现。现在，将 `Make` 改为 Ford，离开文本框，注意红色装饰器并*没有*消失！

这是因为索引器仅在某个属性触发 `PropertyChanged` 事件时运行。正如“通知”部分所讨论的，`PropertyChanged` 事件在源对象的属性发生变化时触发，这要么通过代码（例如点击 Change Color 按钮），要么通过用户交互（其时机由 `UpdateSourceTrigger` 控制）。当你更改颜色时，`Make` 属性并未改变，因此 `Make` 属性的事件没有触发。由于事件未触发，索引器未被调用，因此 `Make` 属性的验证没有运行。

有两种方法可以解决这个问题。第一种是将 `PropertyChangedEventArgs` 改为通过传递 `string.Empty` 而不是字段名来更新所有绑定的属性。如前所述，这会导致绑定引擎更新该实例上的*每个*属性。将 `OnPropertyChanged` 方法更新为：

```csharp
protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
  if (propertyName != nameof(IsChanged))
  {
    IsChanged = true;
  }
  //PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
  PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(string.Empty));
}
```

现在，当你运行相同的测试时，你会看到当 `Make` 或 `Color` 其中一个被更新时，两个文本框都会显示错误模板。那么为什么不总是以这种方式触发事件呢？这主要是性能问题。刷新对象上的每个属性*可能*会影响性能。当然，不经过测试无法得知，你的实际效果可能（而且很可能）会有所不同。

另一种解决方案是在一个属性发生变化时，为其他依赖字段触发 `PropertyChanged` 事件。使用这种机制的缺点是你（或维护你应用的其他开发者）必须知道在 `InventoryPartial.cs` 类中，`Make` 和 `Color` 属性通过验证代码相关联。要实现此更改，请在 `Make` 和 `Color` 的 setter 中的 `OnPropertyChanged` 方法中添加以下调用：

```csharp
private string _make;
public string Make {
  get { return _make; }
  set
  {
    if (value == _make) return;
    _make = value;
    OnPropertyChanged(nameof(Make));
    OnPropertyChanged(nameof(Color));
  }
}

private string _color;
public string Color {
  get { return _color; }
  set
  {
    if (value == _color) return;
    _color = value;
    OnPropertyChanged(nameof(Color));
    OnPropertyChanged(nameof(Make));
  }
}
```

再次运行应用，选择一辆雪佛兰，点击 Change Color 按钮。现在，`Make` 和 `Color` 都会显示错误装饰器。将 `Make` 改为非雪佛兰的车型，当你离开 `Make` 文本框时，两个文本框的装饰器都会消失。

## `INotifyDataErrorInfo`

.NET 4.5 中引入的 `INotifyDataErrorInfo` 接口建立在 `IDataErrorInfo` 接口之上，并增加了额外的验证功能。当然，功能越强大，工作量也越大！与之前需要你主动选择的验证技术相比，这是一个巨大的转变，`ValidatesOnNotifyDataErrors` 绑定属性默认为 `true`，因此在绑定语句中添加该属性是可选的。

`INotifyDataErrorInfo` 接口非常小，但正如你即将看到的，它需要大量的管道代码。该接口如下所示：

```csharp
public interface INotifyDataErrorInfo {
  bool HasErrors { get; }
  event EventHandler<DataErrorsChangedEventArgs> ErrorsChanged;
  IEnumerable GetErrors(string propertyName);
}
```

`HasErrors` 属性由绑定引擎用于确定实例中作为绑定源的任何属性是否存在*任何*错误。如果 `GetErrors` 方法被调用时 `propertyName` 参数为 null 或空字符串，它将返回实例中存在的所有错误。如果向该方法传递了 `propertyName`，则仅返回该特定属性的错误。`ErrorsChanged` 事件（类似于 `PropertyChanged` 和 `CollectionChanged` 事件）通知绑定引擎更新 UI。

## 实现支持代码

要实现这一点，需要相当多的管道代码。好消息是所有这些代码都可以推送到一个基模型类中，并且只需编写一次。首先，将 `InventoryPartial.cs` 类中的 `IDataErrorInfo` 替换为 `INotifyDataErrorInfo`（你可以将 `IDataErrorInfo` 的代码保留在类中；它不会造成干扰）。

添加接口成员后，添加一个私有变量来保存任何错误。当前代码状态如下所示：

```csharp
private readonly Dictionary<string,List<string>> _errors =   new Dictionary<string, List<string>>();
public IEnumerable GetErrors(string propertyName) {
  throw new NotImplementedException();
}

public bool HasErrors {
  get
  {
    throw new NotImplementedException();
  }
}
public event EventHandler<DataErrorsChangedEventArgs> ErrorsChanged;
```

`HasErrors` 属性应在字典中存在*任何*错误时返回 `true`。这可以轻松实现如下：

```csharp
public bool HasErrors => _errors.Count != 0;
```

接下来，创建一个辅助方法来触发 `ErrorsChanged` 事件（就像触发 `PropertyChanged` 事件一样），如下所示：

```csharp
private void OnErrorsChanged(string propertyName) {
  ErrorsChanged?.Invoke(this, new DataErrorsChangedEventArgs(propertyName));
}
```

如果参数为空或 null，`GetErrors` 方法应返回字典中的所有错误。



如果传入了有效的`propertyName`，它将返回该属性发现的任何错误。如果参数不匹配（或该属性没有任何错误），则该方法将返回`null`。

```csharp
public IEnumerable GetErrors(string propertyName) 
{   
    if (string.IsNullOrEmpty(propertyName))   
    {   
        return _errors.Values;   
    }   
    return _errors.ContainsKey(propertyName) ? _errors[propertyName] : null; 
}
```

最后一组辅助方法将为某个属性添加一个或多个错误，或清除某个属性的所有错误。每当字典发生变化时，记得调用`OnErrorsChanged`辅助方法：

```csharp
protected void ClearErrors(string propertyName = "") 
{   
    _errors.Remove(propertyName);   
    OnErrorsChanged(propertyName); 
}  

private void AddError(string propertyName, string error) 
{   
    AddErrors(propertyName, new List<string> {error}); 
}  

private void AddErrors(string propertyName, IList<string> errors) 
{   
    var changed = false;   
    if (!_errors.ContainsKey(propertyName))   
    {   
        _errors.Add(propertyName, new List<string>());   
        changed = true;   
    }   
    errors.ToList().ForEach(x =>   
    {   
        if (_errors[propertyName].Contains(x)) return;   
        _errors[propertyName].Add(x);   
        changed = true;   
    });   
    if (changed)   
    {   
        OnErrorsChanged(propertyName);   
    } 
}
```

绑定引擎会监听`ErrorsChanged`事件，如果绑定语句的错误集合发生变化，它将更新 UI。这消除了像实现`IDataErrorInfo`时那样，仅为了用错误条件更新 UI 而调用`PropertyChanged`或`CollectionChanged`的需要。这意味着在`Make`和`Color`设置器中为了确保其他属性变化时错误能显示而额外调用的`PropertyChanged`不再需要。当然，你仍然需要为 UI 响应*数据*变化而触发`PropertyChanged`和`CollectionChanged`，但不需要为*错误*变化而触发。移除`Make`和`Color`设置器中额外的`OnPropertyChanged`调用，如下所示：

```csharp
private string _make; 
public string Make 
{   
    get { return _make; }   
    set   
    {   
        if (value == _make) return;   
        _make = value;   
        OnPropertyChanged(nameof(Make));   
    } 
}  

private string _color; 
public string Color 
{   
    get { return _color; }   
    set   
    {   
        if (value == _color) return;   
        _color = value;   
        OnPropertyChanged(nameof(Color));   
    } 
}
```

## 使用`INotifyDataErrorInfo`进行验证

现在你已经有了所有支持代码，是时候使用`INotifyDataErrorInfo`将验证逻辑重新添加到你的应用程序中了。即使你已经实现了支持`INotifyDataErrorInfo`的代码，你仍然需要确定在何处以及何时检查错误并将错误添加到错误列表中。检查错误的一个位置是在属性设置器中，如下例所示，简化为仅检查`ModelT`验证：

```csharp
public string Make 
{   
    get { return _make; }   
    set   
    {   
        if (value == _make) return;   
        _make = value;   
        if (Make == "ModelT")   
        {   
            AddError(nameof(Make), "Too Old");   
        }   
        else   
        {   
            ClearErrors(nameof(Make));   
        }   
        OnPropertyChanged(nameof(Make));   
        //OnPropertyChanged(nameof(Color));   
    } 
}
```

这种方法的一个问题是，如果你从现有数据库更新模型，该类将被覆盖，导致你丢失所有验证代码。即使你使用代码优先的方法来生成和更新数据库，你仍然将模型代码与验证代码混杂在一起，使代码更难维护。

你在上一节中看到，`IDataErrorInfo`可以添加到分部类中，这意味着你不必更新设置器。这清理了你的模型代码，只在设置器中保留触发`PropertyChanged`的调用。

结合`IDataErrorInfo`和`INotifyDataErrorInfo`，你获得了`INotifyDataErrorInfo`提供的额外验证功能，以及`IDataErrorInfo`提供的与设置器的分离。

将`IDataErrorInfo`接口重新添加到`InventoryPartial.cs`中的`Inventory`类上。

```csharp
public partial class Inventory : IDataErrorInfo, INotifyDataErrorInfo
```

使用`IDataErrorInfo`的目的不是为了运行验证，而是为了确保你的利用`INotifyDataErrorInfo`的验证代码在每次对象上触发`PropertyChanged`时都能被调用。由于你不使用`IDataErrorInfo`进行验证，始终返回`string.Empty`，因为现在由`ErrorsChanged`事件负责在出现错误时通知绑定引擎。将索引器和`CheckMakeAndColor`辅助方法更新为以下代码：

```csharp
public string this[string columnName] 
{   
    get   
    {   
        bool hasError = false;   
        switch (columnName)   
        {   
            case nameof(CarId):   
                break;   
            case nameof(Make):   
                hasError = CheckMakeAndColor();   
                if (Make == "ModelT")   
                {   
                    AddError(nameof(Make), "Too Old");   
                    hasError = true;   
                }   
                if (!hasError) ClearErrors(nameof(Make));   
                break;   
            case nameof(Color):   
                hasError = CheckMakeAndColor();   
                if (!hasError) ClearErrors(nameof(Color));   
                break;   
            case nameof(PetName):   
                break;   
        }   
        return string.Empty;   
    } 
}  

internal bool CheckMakeAndColor() 
{   
    if (Make == "Chevy" && Color == "Pink")   
    {   
        //return $"{Make}’s don’t come in {Color}";   
        AddError(nameof(Make), $"{Make}’s don’t come in {Color}");   
        AddError(nameof(Color), $"{Make}’s don’t come in {Color}");   
        return true;   
    }   
    return false; 
}
```

运行应用程序，选择`Chevy`，并将颜色更改为`Pink`。除了`Make`和`Model`文本框周围的红色装饰器外，你还会看到整个包含库存详细信息字段的网格周围出现一个红色框装饰器（如图 30-8 所示）。这是使用`INotifyDataErrorInfo`的另一个优势。提醒一下，数据上下文设置为`ComboBox`中选中的项。这将设置`Grid`及其所有子控件的数据源。当触发`PropertyChanged`时，数据上下文调用`GetErrors`方法来检查对象实例上是否存在*任何*错误，如果存在，则激活`Validation`类。

![9781484213339_Fig30-08.jpg](img/image01995.jpeg)

**图 30-8** 更新后的错误装饰器

## 显示所有错误

`Validation`类上的`Errors`属性返回特定对象上的所有验证错误。该属性返回一个`ValidationError`对象列表，每个`ValidationError`对象都有一个`ErrorContent`属性，其中包含每个属性的错误消息列表。由于你想要显示的实际错误消息位于这个列表中的列表内，你需要在一个`ListBox`上创建一个`DataTemplate`，该`ListBox`包含另一个`ListBox`。这听起来有点递归，但一旦你看到它，就会明白。

首先，向`Grid`添加另一行，并将`Window`的`Height`增加到 300。在最后一行添加一个`ListBox`，并将`ListBox`的`ItemsSource`绑定到`Grid`，使用`Validation.Errors`作为路径，如下所示：

```xml
<ListBox Grid.Row="6" Grid.Column="0" Grid.ColumnSpan="2"   
    ItemsSource="{Binding ElementName=testGrid, Path=(Validation.Errors)}"> 
</ListBox>
```

添加一个`DataTemplate`，并在`DataTemplate`中添加一个绑定到`ErrorContent`属性的`ListBox`。在这种情况下，每个`ListBoxItem`的数据上下文是一个`ValidationError`对象，因此你不需要设置数据上下文，只需设置路径。将绑定路径设置为`ErrorContent`，如下所示：

```xml
<ListBox.ItemTemplate>   
    <DataTemplate>   
        <ListBox ItemsSource="{Binding Path=ErrorContent}"/>   
    </DataTemplate> 
</ListBox>
```



```xml
<ItemTemplate>
    最终标记如下所示：
    ```xml
    <ListBox Grid.Row="6" Grid.Column="0" Grid.ColumnSpan="2"
        ItemsSource="{Binding ElementName=testGrid, Path=(Validation.Errors)}">
      <ListBox.ItemTemplate>
        <DataTemplate>
          <ListBox ItemsSource="{Binding Path=ErrorContent}"/>
        </DataTemplate>
      </ListBox.ItemTemplate>
    </ListBox>
    ```
    运行应用程序，选择 Chevy，并将颜色设置为 Pink。你将看到错误显示在图 30-9 中。

    ![9781484213339_Fig30-09.jpg](img/image01996.jpeg)

    图 30-9. 显示错误集合
</ItemTemplate>

## 将支持代码移至基类

你可能已经注意到，`InventoryPartial.cs` 类中现在包含大量代码。由于此示例只有一个模型类，这还不算太糟。但是，当你在实际应用程序中添加模型时，你肯定不希望为每个模型的局部类都添加所有这些基础代码。最好的做法是将所有支持代码下移到基类中。现在就来完成这项工作。

在 `Models` 文件夹中添加一个名为 `EntityBase.cs` 的新类文件。为 `System.Collections` 和 `System.ComponentModel` 添加 `using` 指令。将类设为公共类，并添加 `INotifyDataErrorInfo` 接口，如下所示：

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.ComponentModel;
using System.Linq;

namespace Validations.Models
{
    public class EntityBase : INotifyDataErrorInfo
    {
    }
}
```

将 `InventoryPartial.cs` 中所有与 `INotifyDataErrorInfo` 相关的代码移至新类。任何私有方法都需要改为受保护方法。更新后的代码如下所示：

```csharp
public class EntityBase : INotifyDataErrorInfo
{
    //INotifyDataErrorInfo
    protected readonly Dictionary<string, List<string>> _errors = new Dictionary<string, List<string>>();

    protected void ClearErrors(string propertyName = "")
    {
        _errors.Remove(propertyName);
        OnErrorsChanged(propertyName);
    }

    protected void AddError(string propertyName, string error)
    {
        AddErrors(propertyName, new List<string> { error });
    }

    protected void AddErrors(string propertyName, IList<string> errors)
    {
        var changed = false;
        if (!_errors.ContainsKey(propertyName))
        {
            _errors.Add(propertyName, new List<string>());
            changed = true;
        }
        errors.ToList().ForEach(x =>
        {
            if (_errors[propertyName].Contains(x)) return;
            _errors[propertyName].Add(x);
            changed = true;
        });
        if (changed)
        {
            OnErrorsChanged(propertyName);
        }
    }

    public IEnumerable GetErrors(string propertyName)
    {
        if (string.IsNullOrEmpty(propertyName))
        {
            return _errors.Values;
        }
        return _errors.ContainsKey(propertyName) ? _errors[propertyName] : null;
    }

    public bool HasErrors => _errors.Count != 0;

    public event EventHandler<DataErrorsChangedEventArgs> ErrorsChanged;

    protected void OnErrorsChanged(string propertyName)
    {
        ErrorsChanged?.Invoke(this, new DataErrorsChangedEventArgs(propertyName));
    }
}
```

接下来，从 `InventoryPartial.cs` 类中移除 `INotifyDataErrorInfo` 接口，并将 `EntityBase` 添加为基类，如下所示：

```csharp
public partial class Inventory : EntityBase, IDataErrorInfo
{
    //为简洁起见已移除
}
```

现在，你创建的任何其他模型类都将继承所有 `INotifyDataErrorInfo` 基础代码。你还可以将更多代码下移到基类中，最值得注意的是 `INotifyPropertyChanged` 代码，但将在本章后面部分完成此操作。

### 使用数据注解

正如你在第 23 章中学到的，EF 大量使用了数据注解。WPF 也可以利用这些注解进行 UI 验证。让我们向 `Inventory` 模型添加一些数据注解。

### 添加数据注解

添加对 `System.ComponentModel.DataAnnotations` 的项目引用，然后打开 `Inventory.cs` 并为 `System.ComponentModel.DataAnnotations` 添加 `using` 指令。将 `[Required]` 特性添加到 `CarId`、`Make` 和 `Color` 属性，并将 `[StringLength(50)]` 添加到 `Make`、`Color` 和 `PetName`。`Required` 特性添加了一条验证规则，要求属性不能为 null（诚然，这对于 `CarId` 属性来说是多余的，因为它不是 `nullable int`）。`StringLength` 特性添加了一条验证规则，要求属性长度不能超过 30 个字符。代码的简化视图如下所示：

```csharp
[Required]
public int CarId

[Required, StringLength(50)]
public string Make

[Required, StringLength(50)]
public string Color

[StringLength(50)]
public string PetName
```

### 检查基于数据注解的验证错误

现在已添加了额外的验证规则，需要将它们纳入验证过程。与 ASP.NET MVC 和 ASP.NET Web Forms（两者都可以根据数据注解自动检查模型的验证错误）不同，在 WPF 中，你必须以编程方式检查基于数据注解的验证错误。

在添加检查验证错误的代码之前，需要讨论几个对象。第一个是 `ValidationContext`。它提供了一个上下文，用于使用 `Validator` 类检查类的验证错误。`Validator` 类允许你在 `ValidationContext` 中检查对象的基于特性的错误。

打开 `EntityBase.cs`，并为 `System.ComponentModel.DataAnnotations` 添加 `using` 指令。接下来，创建一个名为 `GetErrorsFromAnnotations` 的新方法。此方法是泛型方法，接受一个字符串属性名称和一个 `T` 类型的值作为参数，并返回一个字符串数组。确保该方法标记为受保护方法。签名如下所示：

```csharp
protected string[] GetErrorsFromAnnotations<T>(string propertyName, T value)
```

在该方法中，创建一个 `List<ValidationResult>` 变量，用于保存验证检查的结果。接下来，创建一个 `ValidationContext`，其作用域限定为传递给方法的属性名称。当这两个元素就位后，调用 `Validate.TryValidateProperty`，该方法返回一个 `bool` 值。如果所有检查都通过（就数据注解验证而言），则返回 `true`。否则返回 `false`，并将错误填充到 `List<ValidationResult>` 中。完整代码如下所示：

```csharp
protected string[] GetErrorsFromAnnotations<T>(string propertyName, T value)
{
    var results = new List<ValidationResult>();
    var vc = new ValidationContext(this, null, null) { MemberName = propertyName };
    var isValid = Validator.TryValidateProperty(value, vc, results);
    return (isValid) ? null : Array.ConvertAll(results.ToArray(), o => o.ErrorMessage);
}
```

现在，你可以更新索引器方法，以检查基于数据注解的任何错误。如果发现任何错误，将它们添加到支持 `INotifyDataErrorInfo` 的错误集合中。更新后的索引器代码如下所示：

```csharp
public string this[string columnName]
{
    get
    {
        string[] errors = null;
        bool hasError = false;
        switch (columnName)
        {
            case nameof(CarId):
                errors = GetErrorsFromAnnotations(nameof(CarId), CarId);
                break;
            case nameof(Make):
                hasError = CheckMakeAndColor();
                if (Make == "ModelT")
                {
                    AddError(nameof(Make), "Too Old");
                    hasError = true;
                }
                errors = GetErrorsFromAnnotations(nameof(Make), Make);
                break;
            case nameof(Color):
                hasError = CheckMakeAndColor();
                errors = GetErrorsFromAnnotations(nameof(Color), Color);
                break;
            case nameof(PetName):
                errors = GetErrorsFromAnnotations(nameof(PetName), PetName);
                break;
        }
        if (errors != null && errors.Length != 0)
        {
            AddErrors(columnName, errors);
            hasError = true;
        }
        if (!hasError) ClearErrors(columnName);
        return string.
```



运行应用，选择一辆车，并为模型添加超过 50 个字符的文本。当您跳出输入框时，`StringLength`数据注解会通过`GetErrorsFromAnnotations`方法报告验证错误。这些错误由`INotifyDataErrorInfo`报告，并导致错误模板装饰器出现，同时`ListBox`也会显示该消息（如图 30-10 所示）。

![9781484213339_Fig30-10.jpg](img/image01997.jpeg)

图 30-10. 验证必需的数据注解

## 自定义 ErrorTemplate

最后一个主题是更新`ErrorTemplate`，以便控件能够显示关于数据错误的更有意义的信息。正如您在第 29 章中学到的，控件可以通过其控件模板进行自定义。正如您在本章前面所学到的，`Validation`类有一个`ErrorTemplate`，用于装饰存在绑定错误的控件。

首先，在`MainWindow.xaml`的`Windows.Resources`部分添加一个目标类型为`TextBox`的新样式，如下所示：

```xml
<Window.Resources>
  <Style TargetType="{x:Type TextBox}">
  </Style>
</Window.Resources>
```

接下来，在样式中添加一个触发器，当`Validation.HasError`设置为`true`时设置属性。要设置的属性和值分别是`Background`（`Pink`）、`Foreground`（`Black`）和`Tooltip`（设置为`ErrorContent`）。`Background`和`Foreground`的设置器并不新鲜，但`ToolTip`需要一些解释。绑定将执行此样式的`TextBox`作为数据源。路径是`Validation.Errors`集合中的第一个`ErrorContent`值。标记如下：

```xml
<Style TargetType="{x:Type TextBox}">
  <Style.Triggers>
    <Trigger Property="Validation.HasError" Value="true">
      <Setter Property="Background" Value="Pink" />
      <Setter Property="Foreground" Value="Black" />
      <Setter Property="ToolTip"
        Value="{Binding RelativeSource={RelativeSource Self},
        Path=(Validation.Errors)[0].ErrorContent}"/>
    </Trigger>
  </Style.Triggers>
</Style>
```

接下来，您将更新`Validation`类的`ErrorTemplate`，以显示一个红色的感叹号，并为该感叹号设置`ToolTips`。在您刚刚创建的样式中，紧跟在`Style.Triggers`结束标签之后放置一个设置器。您将创建一个控件模板，该模板包含一个`TextBlock`（用于显示感叹号）和一个`BorderBrush`（用于包围包含错误的`TextBox`）。在 XAML 中有一个特殊的标签，用于表示正在被`ErrorTemplate`装饰的控件，名为`AdornedElementPlaceholder`。通过为此控件添加名称，您可以访问与该控件关联的错误。在此示例中，您希望访问`Validation.Errors`属性，以便获取`ErrorContent`（就像您在`Style.Trigger`中所做的那样）。以下是该设置器的完整标记：

```xml
<Setter Property="Validation.ErrorTemplate">
  <Setter.Value>
    <ControlTemplate>
      <DockPanel LastChildFill="True">
        <TextBlock Foreground="Red" FontSize="20" Text="!"
          ToolTip="{Binding ElementName=controlWithError,
          Path=AdornedElement.(Validation.Errors)[0].ErrorContent}"/>
        <Border BorderBrush="Red" BorderThickness="1">
          <AdornedElementPlaceholder Name="controlWithError" />
        </Border>
      </DockPanel>
    </ControlTemplate>
  </Setter.Value>
</Setter>
```

运行应用，并创建一个错误条件。结果将类似于图 30-11。

![9781484213339_Fig30-11.jpg](img/image01998.jpeg)

图 30-11. 显示自定义的 ErrorTemplate

![Image](img/image01664.jpeg) **源代码** Validations 项目可以在`Chapter 30`子目录中找到。

### 创建自定义命令

正如您在第 27 章中学到的，命令是 WPF 的一个组成部分。命令可以连接到 WPF 控件（例如`Buttons`和`MenuItems`）以处理用户事件，例如点击。无需直接创建事件处理程序，当事件触发时，会执行命令的`Execute`方法。`CanExecute`方法用于根据您的自定义代码启用或禁用控件。除了您在第 27 章中使用的内置命令之外，您还可以通过实现`ICommand`接口来创建自己的自定义命令。通过使用命令而不是事件处理程序，您可以获得封装应用程序代码的好处，以及根据业务逻辑自动启用和禁用控件的好处。

## 实现 ICommand 接口

作为对第 27 章的快速回顾，`ICommand`接口如下所示：

```csharp
public interface ICommand
{
  event EventHandler CanExecuteChanged;
  bool CanExecute(object parameter);
  void Execute(object parameter);
}
```

现在，您将创建一个更改`Inventory`对象颜色的命令。首先，在解决方案资源管理器中右键单击项目名称，并创建一个名为`Cmds`的新文件夹。添加一个名为`ChangeColorCommand.cs`的新类。将`ICommand`接口添加到该类，实现其成员，并添加`using Validations.Models;`。您的代码应如下所示：

```csharp
public class ChangeColorCommand : ICommand
{
  public bool CanExecute(object parameter)
  {
    throw new NotImplementedException();
  }
  public void Execute(object parameter)
  {
    throw new NotImplementedException();
  }
  public event EventHandler CanExecuteChanged;
}
```

传递给`CanExecute`和`Execute`方法的参数是通过绑定语句上的`CommandParameter`属性从 UI 发送的。您将在本节稍后进行此更改。目前，您只需要知道，在此示例中，该对象预期为`Inventory`类型。如果对象为 null 或不是`Inventory`对象，则`CanExecute`方法必须返回`false`，并且任何绑定到该命令的控件都将被禁用。如果它不为 null，并且*是*一个`Inventory`对象，则该方法必须返回`true`，并且任何绑定到该命令的控件都将被启用。将`CanExecute`方法更新为以下内容：

```csharp
public override bool CanExecute(object parameter) => (parameter as Inventory) != null;
```

`Execute`方法的参数与`CanExecute`方法的参数完全相同。`Execute`方法仅在用户点击绑定到该命令的控件时触发，并且用户只有在`CanExecute`方法返回`true`时才能点击该控件。其类型为`object`，因此您仍然需要将参数转换为`Inventory`对象。转换参数后，将汽车的颜色更改为 Pink。将`Execute`方法更新为以下内容：

```csharp
public override void Execute(object parameter)
{
  ((Inventory)parameter).Color="Pink";
}
```

## 更新 MainWindow.xaml.cs

下一个更改是创建此类的一个实例，以便`Button`可以访问它。现在，您将把它放在`MainWindow`的代码隐藏文件中（在本章后面，您将把它移入`ViewModel`）。打开`MainWindow.xaml.cs`并删除 Change Color 按钮的点击事件处理程序，因为您将用命令实现替换此功能。

接下来，添加一个类型为`ICommand`的公共属性`ChangeColorCmd`，并带有一个支持字段。在属性的表达式主体中，返回支持属性（如果支持字段为 null，请确保实例化一个新的`ChangeColorCommand`实例）。

```csharp
private ICommand _changeColorCommand = null;
public ICommand ChangeColorCmd => _changeColorCommand ?? (_changeColorCommand = new ChangeColorCommand());
```

## 更新 MainWindow.xaml

正如您在[第 27 章](#part0042.


```markdown

在 WPF 中，可点击控件（如 `Buttons`）具有 `Command` 属性，允许你将命令对象分配给该控件。一旦命令对象连接到控件，`CanExecute` 方法将决定控件是否启用，而点击事件则附加到 `Execute` 方法。首先，将你在代码隐藏中实例化的命令连接到 `btnChangeColor` 按钮。由于该命令的属性位于 `MainWindow` 类上，因此你使用 `RelativeSourceMode` 绑定语法来访问包含该 `Button` 的窗口，如下所示：

```
Command="{Binding Path=ChangeColorCmd, RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
```

`Button` 仍然需要将一个 `Inventory` 对象作为参数发送给 `CanExecute` 和 `Execute` 方法。可点击控件上还有另一个名为 `CommandParameter` 的属性。你将其设置为 `cboCars ComboBox` 的 `SelectedItem`，如下所示：

```
CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"
```

按钮的完整标记如下所示：

```
<Button x:Name="btnhangeColor" Content="Change Color" Margin="5,0,5,0" Padding="4,2"
  Command="{Binding Path=ChangeColorCmd,
    RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
  CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"/>
```

### 将命令附加到 CommandManager

如果你现在运行应用程序，你会看到“Change Color”按钮在窗口首次加载时未启用。这是我们所预期的，因为组合框的 `SelectedItem` 为 `null`。由于这是传递给 `CanExecute` 和 `Execute` 方法的值，因此控件被禁用。如果你从组合框中选择一条记录，你期望按钮会启用，因为 `SelectedItem` 属性不再是 `null`。然而，你会看到按钮仍然处于禁用状态。

这是因为 `CanExecute` 方法在窗口首次加载时触发，然后在命令管理器指示它触发时再次触发。每个命令类都必须选择加入命令管理器。这是通过 `CanExecuteChanged` 事件完成的，只需将以下代码添加到你的 `ChangeColorCommand.cs` 类中即可：

```
public event EventHandler CanExecuteChanged {
  add { CommandManager.RequerySuggested += value; }
  remove { CommandManager.RequerySuggested -= value; }
}
```

### 创建 CommandBase 类

这段代码需要出现在你构建的每个自定义命令中，因此最好创建一个抽象基类来容纳它。在 `Cmds` 文件夹中创建一个名为 `CommandBase` 的新类，将类设置为抽象，添加 `ICommand` 接口，并实现该接口。添加 `System.Windows.Input` 命名空间的 `using` 指令，并将 `Execute` 和 `CanExecute` 方法更改为抽象方法。最后，添加你刚刚编写的 `CanExecuteChanged` 事件。完整实现如下所示：

```
public abstract class CommandBase : ICommand {
  public abstract void Execute(object parameter);
  public abstract bool CanExecute(object parameter);

  public event EventHandler CanExecuteChanged
  {
    add { CommandManager.RequerySuggested += value; }
    remove { CommandManager.RequerySuggested -= value; }
  }
}
```

### 更新 ChangeColorCommand 类

打开 `ChangeColorCommand.cs`，并将 `CommandBase` 添加为基类。删除 `CanExecuteChanged` 代码，并为 `CanExecute` 和 `Execute` 方法添加 `override` 关键字，如下所示：

```
internal class ChangeColorCommand : CommandBase {
    public override void Execute(object parameter)
    {
        ((Inventory)parameter).Color="Pink";
    }

    public override bool CanExecute(object parameter) =>
        (parameter as Inventory) != null;
}
```

### 测试应用程序

运行应用程序。你会看到“Change Color”命令未启用，如图 Figure 30-12 所示，因为没有选择车辆。

![9781484213339_Fig30-12.jpg](img/image01999.jpeg)

Figure 30-12. 未选择任何内容的窗口

现在，选择一辆车，按钮将变为启用状态，如图 Figure 30-13 所示。

![9781484213339_Fig30-13.jpg](img/image02000.jpeg)

Figure 30-13. 选择了车辆的窗口

### 添加剩余的命令

现在你已经理解了命令，你将用命令替换剩余的两个按钮点击事件。

#### 添加 RemoveCarCommand

与 `ChangeColorCommand` 类似，`RemoveCarCommand` 既有 C# 组件也有 XAML 组件。首先，删除 `MainWindow.xaml.cs` 类中的 `btnRemoveCar_Click` 事件处理程序。

##### 添加命令类

接下来，在 `Cmds` 文件夹中添加另一个名为 `RemoveCarCommand` 的类，将类设置为 `internal`，并从 `CommandBase` 派生。此命令将作用于视图中的 Inventory 记录列表，因此创建一个名为 `_cars` 的 `IList<Inventory>` 字段和一个接受现有列表的构造函数。代码应如下所示：

```
internal class RemoveCarCommand : CommandBase {
  private readonly IList<Inventory> _cars;

  public RemoveCarCommand(IList<Inventory> cars)
  {
      _cars = cars;
  }
}
```

与 `ChangeColorCommand` 的 `Execute` 方法类似，此方法接收一个 `Inventory` 记录作为参数。重写 `Execute` 方法，将参数转换为 `Inventory` 对象，然后将其从列表中移除，如下所示：

```
public override void Execute(object parameter) {
  _cars.Remove((Inventory)parameter);
}
```

最后，重写 `CanExecute` 方法，并添加与 `ChangeColorCommand` 相同的代码：如果参数为 `null` 或不是 inventory 对象，则返回 `false`，否则返回 `true`。代码如下所示：

```
public override bool CanExecute(object parameter) =>
   (parameter as Inventory) != null && _cars != null && _cars.Count != 0;
}
```

##### 更新 XAML

从 `btnRemoveCar` 按钮中移除 `Click` 属性，并添加 `Command` 和 `CommandParameter` 属性，如下所示：

```
<Button x:Name="btnRemoveCar" Content="Remove Car" Margin="5,0,5,0" Padding="4,2"
  Command="{Binding Path=RemoveCarCmd,
     RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
  CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"/>
```

#### 添加 AddCarCommand

删除 `MainWindow.xaml.cs` 文件中的 `AddCar_Click` 事件处理程序。

##### 添加命令类

首先，在 `Cmds` 文件夹中添加另一个名为 `AddCarCommand` 的类，将类设置为 `internal`，并从 `CommandBase` 派生。此命令也将作用于视图中的 Inventory 记录列表，因此创建一个名为 `_cars` 的 `IList<Inventory>` 字段和一个接受现有列表的构造函数。代码应如下所示：

```
internal class AddCarCommand : CommandBase {
  private readonly IList<Inventory> _cars;

  public RemoveCarCommand(IList<Inventory> cars)
  {
      _cars = cars;
  }
}
```

与你创建的其他命令不同，你不会从视图接收任何值。这意味着你可以在 `CanExecute` 和 `Execute` 方法中忽略参数。在 `Execute` 方法中，向 `_cars` 列表添加另一个条目。

```
public override void Execute(object parameter) {
  var maxCount = _cars?.Max(x => x.CarId) ?? 0;
  _cars?.
```

```


`Add(new Inventory { CarId = ++maxCount, Color = "Yellow", Make = "VW", PetName = "Birdie", IsChanged = false });`

重写 `CanExecute` 方法并直接返回 `true`，如下所示：

```csharp
public override bool CanExecute(object parameter) => true;
```

**更新 XAML**

最后，更新 XAML，移除 `Click` 属性并添加 `Command` 属性，如下所示：

```xml
<Button x:Name="btnAddCar" Content="Add Car" Margin="5,0,5,0" Padding="4,2"
    Command="{Binding Path=AddCarCmd,
       RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"/>
```

![Image](img/image01664.jpeg) **源代码**  Commands 项目位于 `Chapter 30` 子目录中。

**完全实现 MVVM**

本示例的最后一项练习是完成其向 MVVM 的转换。你可能会问，为什么我选择说“完成”转换。原因是本章中你所做的一切都与 MVVM 在 WPF 中的工作方式有关，并且它们都交织在该模式中。首先，添加一个名为 `ViewModels` 的新文件夹。在此文件夹中，添加一个名为 `MainWindowViewModel` 的类。

![Image](img/image01664.jpeg) **注意**  一种常见的约定是根据视图模型所支持的窗口来命名。然而，与任何模式或约定一样，这并非硬性规则，你会发现对此有各种各样的观点。

**将数据源移出视图**

如果你还记得 MVVM 模式的解释，那么代码隐藏中的唯一代码应该直接与 UI 相关。视图所需的任何数据都应由 ViewModel 暴露给视图（并且最好通过存储库提供给 ViewModel）。在当前项目中，数据是硬编码在代码隐藏中的，因此第一步是将 `Cars` 集合从代码隐藏移动到 View Model。

首先，添加一个类型为 `IList<Inventory>` 且名为 `Cars` 的公共属性。在 `ViewModel` 的构造函数中，将 `Cars` 属性设置为一个新的 `ObservableCollection<Inventory>`。

![Image](img/image01664.jpeg) **注意**  在实际应用程序中，这通常是对存储库类或 Web 服务的调用，以获取数据。

你的类应如下所示：

```csharp
public class MainWindowViewModel
{
  public IList<Inventory> Cars { get; set; }
  public MainWindowViewModel()
  {
    Cars = new ObservableCollection<Inventory>
    {
      new Inventory {CarId=1,Color="Blue",Make="Chevy",PetName="Kit", IsChanged = false},
      new Inventory {CarId=2,Color="Red",Make="Ford",PetName="Red Rider", IsChanged = false },
    };
  }
}
```

在 `MainWindow.xaml.cs` 中，删除旧的列表创建代码（在构造函数中），以及将 `ComboBox` 的 `ItemSource` 设置为该列表的那行代码。暂时保留后备字段 (`_cars`)；你不需要它，但有两个命令需要它，现在删除它会导致编译失败。构造函数中剩下的唯一代码应该是 `InitializeComponent`，如下所示：

```csharp
public MainWindow()
{
  InitializeComponent();
}
```

回想一下，如果绑定表达式未指定数据上下文，它会沿着元素树向上查找，直到找到数据上下文。在 MVVM 中，`ViewModel` 类充当整个 Window 的数据上下文，因此在构造函数中将 Window 的数据上下文设置为 ViewModel。为 `MVVM.ViewModels` 添加一个 `using` 语句，如下所示：

```csharp
using MVVM.ViewModels;
public partial class MainWindow:Window
{
  public MainWindow()
  {
    InitializeComponent();
    this.DataContext = new MainWindowViewModel();
  }
}
```

对 Window 的最终更改是将 `ItemSource` 添加回 `ComboBox`。打开 `MainWindow.xaml`，为 `ComboBox` 添加 `ItemsSource` 属性，并将其绑定到 ViewModel 上的 `Cars` 属性。你无需指定数据源，因为 ViewModel 就是 Window 的数据上下文。你的标记应如下所示：

```xml
<ComboBox Name="cboCars" Grid.Column="1" DisplayMemberPath="PetName"
    ItemsSource="{Binding Path=Cars}"/>
```

运行应用程序，可以看到组合框确实填充了初始的 `Cars` 集合。测试完应用程序后，从 `MainWindow.xaml.cs` 中删除 `_cars` 字段。接下来，你将把命令和相关代码移动到 ViewModel。

**将命令移动到 ViewModel**

将命令从 `MainWindow.xaml.cs` 剪切并粘贴到 `MainWindowViewModel.cs` 中。你需要更新 `AddCarCommand` 和 `RemoveCarCommand` 的构造函数，使其使用 `Cars` 属性而不是 `_cars` 字段。为 `MVVM.Cmds` 添加一个 `using` 语句。`MainWindowViewModel` 中的代码将如下所示：

```csharp
private ICommand _changeColorCommand = null;
public ICommand ChangeColorCmd =>
    _changeColorCommand ?? (_changeColorCommand = new ChangeColorCommand());

private ICommand _addCarCommand = null;
public ICommand AddCarCmd =>
    _addCarCommand ?? (_addCarCommand = new AddCarCommand(Cars));

private ICommand _removeCarCommand = null;
public ICommand RemoveCarCmd =>
    _removeCarCommand ?? (_removeCarCommand = new RemoveCarCommand(Cars));
private bool CanAddCar() => Cars != null;
```

最后，打开 `MainWindow.xaml`，为每个 `Button Command` 绑定语句的 Path 添加 `DataContext`。

```xml
<Button x:Name="cmdAddCar" Content="Add Car" Margin="5,0,5,0" Padding="4,2"
    Command="{Binding Path=DataContext.AddCarCmd,
    RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"/>
<Button x:Name="cmdChangeColor" Content="Change Color" Margin="5,0,5,0"  Padding="4,2"
    Command="{Binding Path=DataContext.ChangeColorCmd,
    RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
    CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"/>
<Button x:Name="btnRemoveCar" Content="Remove Car" Margin="5,0,5,0"  Padding="4,2"
    Command="{Binding Path=DataContext.RemoveCarCmd,
    RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
        CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"/>
```

运行应用程序，你会看到按钮按预期工作。代码隐藏文件现在只有两行代码，分别用于 `InitializeComponent` 和设置 `DataContext`。

![Image](img/image01664.jpeg) **源代码**  MVVM 项目位于 `Chapter 30` 子目录中。

**为 MVVM 更新 AutoLotDAL**

此时你可能会想：“太好了，如果将来我需要构建一个只有一个模型和假数据的应用程序，我完全知道该怎么做了！” 那么，是时候将真实数据重新引入进来了。在将 AutoLotDAL 接入 MVVM 应用程序之前，需要进行一些优化。

**更新 AutoLotDAL 模型**

你需要做的第一件事是使用你创建的、支持 `IDataErrorInfo` 和 `INotifyDataErrorInfo` 的验证代码来更新所有模型。由于这些代码大部分已经在基类中，因此只需进行少量更改。

**更新基类**

在前面的示例中，你已经创建了一个基类。你将把这个基类添加到 AutoLotDAL 中，并对其进行一些更改。但是，首先将第 23 章（或 `Chapter 30` 下载中的 MVVMFinal 项目）中的最终 AutoLotDAL 项目复制到你的 WPF 示例中。在解决方案资源管理器中右键单击 `Models` 文件夹，选择“添加”![image](img/image01665.jpeg)“现有项”，然后从上一节的示例中选择 `EntityBase` 文件。确保将命名空间更改为 `AutoLotDAL.Models`，并为 `System.ComponentModel.DataAnnotations` 和 `System.ComponentModel.DataAnnotations.Schema` 添加 `using` 语句。



接下来，添加 `TimeStamp` 属性，如下所示：

```
[Timestamp] public byte[] Timestamp { get; set; }
```

接下来，添加 `IsChanged` 属性，如下所示（请记得添加 `NotMapped` 特性，因为此属性不会存储在数据库中）：

```
[NotMapped] public bool IsChanged { get; set; }
```

对 `EntityBase.cs` 类的最后一项修改是添加 `IDataErrorInfo` 接口并实现该接口。请确保将索引器方法标记为 `virtual`，因为实际实现将在 `Model` 类中完成：

```
public virtual string this[string columnName] { get { throw new NotImplementedException(); } } public string Error { get; }
```

接下来，打开每个模型类（`Inventory`、`Customer`、`Order` 和 `CreditRisk`），删除 `TimeStamp` 字段，并将 `EntityBase` 添加为所有这些类的基类。在实际应用程序中，你通常会为每个模型类创建分部类，并在其中添加 `EntityBase` 基类。为简单起见，在此示例中，你直接将它们添加到模型类中，而不是创建分部类。

## 更新 Inventory 分部类

将 Commands 示例中 `InventoryPartial.cs` 类的字符串索引器复制到 AutoLotDAL 的 `InventoryPartial.cs` 类中。它应如下所示：

```
public string this[string columnName] 
{ 
    get 
    { 
        string[] errors = null; 
        bool hasError = false; 
        switch (columnName) 
        { 
            case nameof(CarId): 
                errors = GetErrorsFromAnnotations(nameof(CarId), CarId); 
                break; 
            case nameof(Make): 
                hasError = CheckMakeAndColor(); 
                if (Make == "ModelT") 
                { 
                    AddError(nameof(Make), "Too Old"); 
                    hasError = true; 
                } 
                errors = GetErrorsFromAnnotations(nameof(Make), Make); 
                break; 
            case nameof(Color): 
                hasError = CheckMakeAndColor(); 
                errors = GetErrorsFromAnnotations(nameof(Color), Color); 
                break; 
            case nameof(PetName): 
                errors = GetErrorsFromAnnotations(nameof(PetName), PetName); 
                break; 
        } 
        if (errors != null && errors.Length != 0) 
        { 
            AddErrors(columnName, errors); 
            hasError = true; 
        } 
        if (!hasError) ClearErrors(columnName); 
        return string.Empty; 
    } 
}
```

这（在很大程度上）将你在本章中学到的功能引入了 AutoLotDAL。唯一缺少的是 `INotifyPropertyChanged`，你将在下一步添加它。

## 实现 INotifyPropertyChanged

你可能已经注意到，你并未将 `INotifyPropertyChanged` 添加到 `EntityBase` 类或任何模型类中。如果将 `INotifyPropertyChanged` 添加到模型中，则必须更新每个 setter 以引发 `PropertyChangedEvent`（或调用 `OnPropertyChanged` 事件）。对于像这样的小型项目来说，这并非一项艰巨的任务，但在任何规模较大的项目中，这都会成为一个主要痛点。此外，如果你的模型类是由 ORM 生成的并且需要重新生成，你可能会面临丢失所有工作的风险。

幸运的是，一些非常聪明的人已经解决了这个难题。有一个名为 `PropertyChanged.Fody` 的开源项目正是为了解决这个问题。该项目是 Fody（`https://github.com/Fody/Fody/`）的一个扩展，Fody 是一个用于编织 .NET 程序集的开源工具。编织是在构建过程中操作生成的 IL 的过程。`PropertyChanged.Fody` 会为你添加 `INotifyPropertyChanged` 的所有管道代码，并且如果你有一个名为 `IsChanged` 的属性，当另一个属性发生更改时，它也会被更新，就像你在本章前面的示例中手动操作一样。

![Image](img/image01664.jpeg) **注意** 你可以在 `https://github.com/Fody/PropertyChanged` 找到有关 `PropertyChanged` 项目的更多信息。

要安装必要的包，请右键单击项目名称，选择“管理 NuGet 包”，然后搜索“propertychanged.fody”。你将看到类似于图 30-14 的内容（版本可能因你阅读本文的时间而异）。

![9781484213339_Fig30-14.jpg](img/image02001.jpeg)

图 30-14. 安装 PropertyChanged.Fody

完成后，打开 `ModelBase`，并在类级别添加特性 `[ImplementPropertyChanged]`。这就是你需要做的全部工作！

### 完整的 MVVM 示例

现在你已经更新了 AutoLotDAL，你将把真实数据集成到上一个示例中。将“完全实现 MVVM”部分中的项目复制到一个新位置。打开该项目，并通过在解决方案资源管理器中右键单击项目名称并选择“添加”![image](img/image01665.jpeg) “现有项目”来添加 AutoLotDAL。

从你的 WPF 项目中添加对 AutoLotDAL 的引用。通过右键单击解决方案并选择“为解决方案管理 NuGet 包”来将 EntityFramework 添加到 WPF 项目。选择 EntityFramework（如有必要，通过筛选“已安装”），然后选择要安装的 WPF 项目。更新 `app.config` 以添加 `ConnectionStrings` 节点和数据库的 `ConnectString`。你的确切字符串可能有所不同，但应类似于以下内容：

```
<connectionStrings> 
    <add name="AutoLotConnection" connectionString="data source=.\SQLEXPRESS2014;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" /> 
</connectionStrings>
```

打开 `MainWindowViewModel.cs` 文件，并为 `AutoLotDAL.Models` 和 `AutoLotDAL.Repos` 添加 `using` 指令。更新构造函数以从 `InventoryRepo` 类获取所有 `Inventory` 记录，而不是手动创建列表。新的构造函数应如下所示：

```
public MainWindowViewModel() 
{ 
    Cars = new ObservableCollection<Inventory>(new InventoryRepo().GetAll()); 
}
```

打开所有命令类，更新命名空间以使用 `AutoLotDAL.Models`，并删除 `MVVM.Models` 命名空间（或示例中的任何命名空间）。最后，删除 WPF 项目 `Models` 目录中的所有类。

运行应用程序，你将看到下拉列表中显示所有记录，如图 30-15 所示。

![9781484213339_Fig30-15.jpg](img/image02002.jpeg)

图 30-15. 从数据库提取数据

你可能注意到的一个问题是，每辆车的 `IsChanged` 复选框都被选中了。这是因为 EF 通过设置属性来具体化每条记录，这当然会触发 `PropertyChanged` 代码并设置 `IsChanged` 标志。在下一节中，你将学习如何在 EF 中优雅地处理这个问题。

## 在 Entity Framework 中使用 ObjectMaterialized

如果你还记得第 23 章，每当 EF 完成从数据库重构对象时，都会触发 `ObjectMaterialized` 事件。打开 `AutoLotEntities.cs`，在 `OnObjectMaterialized` 事件处理程序中，检查 `ObjectMaterializedEventArgs` 的 `Entity` 属性是否为 `EntityBase` 类型。如果是，则将 `IsChanged` 属性设置为 false。代码如下所示：

```
private void OnObjectMaterialized(object sender, ObjectMaterializedEventArgs e) 
{ 
    var model = (e.Entity as EntityBase); 
    if (model != null) 
    { 
        model.IsChanged = false; 
    } 
}
```

运行应用程序。从下拉列表中选择一条记录，你将看到表单首次加载时不再设置 `IsChanged` 标志。如果你编辑某个字段，`IsChanged` 标志仍会正确设置。

## 总结

本章研究了支持模型-视图-视图模型（MVVM）模式的 WPF 主题。你首先学习了如何将模型类和集合绑定到绑定管理器中的通知系统。你实现了 `INotifyPropertyChanged`，并使用 `ObservableCollections` 来保持 UI 与绑定数据的同步。



在本章后续部分，你将学习如何使用`PropertyChanged.Fody`自动完成这项工作。接着，你使用`IDataErrorInfo`、`INotifyDataErrorInfo`为模型添加了验证代码，并检查了数据注解错误。然后，你在用户界面中显示所有验证错误，以便用户了解问题所在及如何修复。最后，你通过添加`ViewModel`将所有内容整合在一起，并清理了 UI 标记和代码隐藏文件，以增强关注点分离。你更新了`AutoLotDAL`以添加验证和通知，并使用`ObjectMaterialized`在对象具体化时进行清理。

# 第八部分

![image](img/image01666.jpeg)

# ASP.NET

## 第 31 章

![image](img/image01666.jpeg)

# 介绍 ASP.NET Web Forms

到目前为止，本书中的所有示例都集中在基于控制台和使用 WPF 平台创建的桌面图形用户界面上。本书的其余部分将探讨.NET 平台如何利用名为 ASP.NET 的技术来构建基于互联网的应用程序。本章和接下来的两章将介绍 ASP.NET Web Forms，而第 34 章将介绍 ASP.NET MVC 和 ASP.NET Web API。首先，你将快速了解一些关键的 Web 开发概念（HTTP、HTML、客户端脚本、回发），并考察微软商业级 Web 服务器（IIS）以及 IIS Express 的作用。

![Image](img/image01664.jpeg) **注意** 本章和接下来的两章介绍 ASP.NET Web Forms，这是.NET 中最初的 Web 开发框架。第 34 章介绍 ASP.NET MVC 和 ASP.NET Web API，它们是 ASP.NET 框架家族中（相对较新的）成员。

在简要介绍 Web 基础知识之后，本章剩余部分将重点介绍 ASP.NET Web 表单编程模型的结构（包括单页面模型和代码隐藏模型），并考察`Page`基类的功能。在此过程中，你将了解 ASP.NET Web 控件的作用、ASP.NET 网站的目录结构，以及如何使用`Web.config`文件来控制网站的运行时操作。

## HTTP 的作用

Web 应用程序与图形桌面应用程序截然不同。第一个明显的区别是，生产级别的 Web 应用程序至少涉及两台联网的机器：一台托管网站，另一台在 Web 浏览器中查看数据。当然，在开发过程中，完全可以让一台机器同时扮演基于浏览器的客户端和提供内容的托管 Web 服务器。鉴于 Web 应用程序的性质，相关的联网机器必须就特定的线路协议达成一致，以确定如何发送和接收数据。连接这些计算机的线路协议是超文本传输协议（HTTP）。

### HTTP 请求/响应周期

当客户端机器启动 Web 浏览器（如 Google Chrome、Opera、Mozilla Firefox、Apple Safari 或 Microsoft Internet Explorer/Edge）时，会发出一个 HTTP *请求*，以访问远程服务器上的特定资源（通常是网页）。HTTP 是一种基于文本的协议，建立在标准的请求/响应范式之上。例如，如果你导航到`http://www.facebook.com`，浏览器软件会利用一种称为*域名服务*（DNS）的 Web 技术，将注册的 URL 转换为一个称为*IP 地址*的数值。此时，浏览器打开一个套接字连接（对于非安全连接，通常通过端口 80），并将 HTTP 请求发送到目标站点进行处理。

Web 服务器接收传入的 HTTP 请求，并可能选择解析任何客户端提供的输入值（例如文本框、复选框或列表框中的值），以便格式化适当的 HTTP *响应*。Web 程序员可以利用多种服务器端技术（PHP、ASP.NET、JSP 等）来动态生成要发送到 HTTP 响应中的内容。此时，客户端浏览器会渲染从 Web 服务器返回的 HTML。图 31-1 说明了基本的 HTTP 请求/响应周期。

![9781484213339_Fig31-01.jpg](img/image02003.jpeg)

图 31-1. HTTP 请求/响应周期

### HTTP 是一种无状态协议

Web 开发与传统桌面编程的另一个显著不同之处在于，HTTP 本质上是一种*无状态*的线路协议。一旦 Web 服务器向客户端浏览器发送响应，关于先前交互的一切都会被遗忘。传统的桌面应用程序绝非如此，在桌面应用程序中，可执行文件的状态通常一直保持活跃，直到用户关闭应用程序的主窗口。

鉴于此，作为 Web 开发者，你需要采取特定步骤来“记住”当前登录到你网站的用户的信息（例如购物车中的商品、信用卡号码和家庭住址）。正如你将在第 33 章中看到的，Web Forms 提供了多种处理状态的方法，使用了诸如会话变量、Cookie、应用程序缓存以及 Web Forms 配置文件管理 API 等技术。

## 理解 Web 应用程序和 Web 服务器

*Web 应用程序*可以理解为存储在 Web 服务器上特定目录集中的一组文件（例如`*.html`、`*.aspx`、图像文件、基于 XML 的文件数据）和相关组件（例如.NET 代码库）。如第 33 章所示，Web Forms 应用程序具有特定的生命周期，并提供了许多事件（例如初始启动或最终关闭），你可以在网站运行期间挂钩这些事件以执行专门的处理。

*Web 服务器*是负责托管你的 Web 应用程序的软件产品；它通常提供许多相关服务，例如集成安全性、文件传输协议（FTP）支持、邮件交换服务等。Internet 信息服务（IIS）是微软的企业级 Web 服务器产品，它为 Web Forms 应用程序提供了内在支持。

假设你已在工作站上正确安装了 IIS，你可以通过双击“管理工具”文件夹（位于控制面板文件夹中）中的“Internet 信息服务(IIS)管理器”小程序来与 IIS 进行交互。图 31-2 显示了 IIS 的“默认网站”节点，大部分配置细节都在此进行（如果你运行的是早期版本的 IIS，你的用户界面会有所不同）。

![9781484213339_Fig31-02.jpg](img/image02004.jpeg)

图 31-2. IIS 小程序可用于配置 Microsoft IIS 的运行时行为

### IIS 虚拟目录的作用

单个 IIS 安装能够托管多个 Web 应用程序，每个应用程序都驻留在一个*虚拟目录*中。每个虚拟目录都映射到机器硬盘上的一个物理目录。例如，如果你创建了一个名为`CarsAreUs`的新虚拟目录，外部世界就可以使用诸如`http://www.MyDomain.com/CarsAreUs`这样的 URL 导航到该站点（假设你的站点 IP 地址已注册到`www.MyDomain.com`的 DNS）。在底层，这个虚拟目录映射到 Web 服务器上的一个物理根目录，该目录包含`CarsAreUs` Web 应用程序的内容。

正如你将在本章后面看到的，当你使用 Visual Studio 创建 Web Forms 应用程序时，你可以选择让 IDE 自动为当前网站生成一个新的虚拟目录。但是，如果需要，你当然也可以通过右键单击 IIS 的“默认网站”节点并从上下文菜单中选择“添加虚拟目录”来手动创建虚拟目录。



# IIS Express

在早期版本的.NET 平台中，ASP.NET 开发人员在开发和测试 Web 应用程序时，必须使用 IIS 虚拟目录。在许多情况下，这种对 IIS 的紧密依赖使得团队开发变得比必要更复杂，更不用说许多网络管理员不赞成在每台开发人员的机器上安装 IIS。

幸运的是，有一个名为`IIS Express`的轻量级 Web 服务器选项。该实用程序允许开发人员在 IIS 边界之外托管 Web Forms 应用程序。使用此工具，您可以从计算机上的任何文件夹构建和测试网页。这对于团队开发场景以及在不支持 IIS 安装的 Windows 版本上构建 Web Forms 应用程序非常有帮助。

本书中的大多数示例将使用`IIS Express`（通过正确的 Visual Studio 项目选项），而不是在 IIS 虚拟目录下托管 Web 内容。虽然这种方法可以简化 Web 应用程序的开发，但请注意，此 Web 服务器*不*用于托管生产级 Web 应用程序。它纯粹用于开发和测试目的。当您的 Web 应用程序准备就绪时，您的站点需要复制到 IIS 虚拟目录。

![Image](img/image01664.jpeg) **注意** Visual Studio 提供了一个内置工具，用于将本地 Web 应用程序复制到生产级 Web 服务器。这样做只需点击一两次按钮即可。要开始此过程，您需要在 Visual Studio 解决方案资源管理器中选择您的 Web 项目，右键单击，然后选择`Publish`。此时，您可以选择部署的目标位置，包括 Microsoft Azure。

# HTML 的作用

在配置好托管 Web 应用程序的目录并选择好作为主机的 Web 服务器后，您需要创建内容本身。回想一下，Web 应用程序只是一组构成站点功能的文件。可以肯定的是，许多文件将包含超文本标记语言（HTML）语句。HTML 是一种标准标记语言，用于描述文字文本、图像、外部链接以及各种 HTML 控件如何在客户端浏览器中呈现。

虽然现代 IDE（包括 Visual Studio）和 Web 开发平台（如 ASP.NET）会自动生成大量 HTML，但在使用 ASP.NET 时，您应该具备 HTML 的工作知识。

![Image](img/image01664.jpeg) **注意** 回顾第 2 章，Microsoft 在 Express 系列产品以及 Visual Studio Community Edition 中发布了许多免费的 IDE，后者将所有 Express 版本整合到一个包中。要学习接下来的关于 WebForms、MVC 和 Web API 的章节，您可以下载`Visual Studio Express for Web`或`Community Edition`。

虽然本节肯定不会涵盖 HTML 的所有方面，但会涉及一些基础知识。这将帮助您更好地理解 Web Forms 编程模型为您生成的标记。

# HTML 文档结构

一个典型的 HTML 文件由一组描述给定网页外观的标签组成。HTML 文档的基本结构往往保持不变。例如，`*.html`文件以`<html>`和`</html>`标签开头和结尾，通常定义一个`<body>`部分，等等。

首先，打开 Visual Studio 并选择新建![image](img/image01665.jpeg)项目。在其他项目类型下，选择 Visual Studio 解决方案，然后选择空白解决方案，如图 31-3 所示（请注意，此时您不是在创建 Web 项目，只是创建一个空白解决方案来保存您的文件）。

![9781484213339_Fig31-03.jpg](img/image02005.jpeg)

图 31-3. 从新建项目对话框中选择空白 Visual Studio 解决方案

接下来，通过项目![image](img/image01665.jpeg)添加新项菜单选择，添加一个空的 HTML 页面文件，在左侧栏中选择 Visual C#/Web，在中间窗格中选择 HTML 页面。将文件命名为`HtmlPage1.html`。您应该会看到一些初始标记，如下所示（确切的 HTML 可能因 Visual Studio 的配置方式而异）：

```html
<!DOCTYPE html>
<html lang="en" xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title> </title>
    <meta charset="utf-8" />
</head>
<body>
</body>
</html>
```

首先，请注意此 HTML 文件以`DOCTYPE`处理指令开头。这与开头的`<html>`标签一起，确立了包含的 HTML 标签应针对 HTML 5.0 标准进行验证。HTML 5.0 标准是一个 W3C 规范，为普通标记添加了许多新功能。

![Image](img/image01664.jpeg) **注意** 默认情况下，Visual Studio 会针对 HTML 5.0 验证方案验证所有 HTML 文档，以确保标记与 HTML 5 标准同步。如果您需要指定替代验证方案，请激活工具![image](img/image01665.jpeg)选项对话框，展开文本编辑器节点，展开 HTML（Web Forms）节点，然后选择验证节点。相关地，如果您不想看到验证警告，只需取消选中同一位置中的显示错误复选框。

为了稍微美化一下，像这样更新页面的标题：

```html
<head>
  <title>This is my simple web page</title>
</head>
```

毫不奇怪，`<title>`标签用于指定应放置在宿主浏览器标题栏中的文本字符串。

# HTML 表单的作用

*HTML 表单*只是一个相关 UI 元素的命名组，通常用于收集用户输入。不要将 HTML 表单与给定浏览器显示的整个显示区域混淆。实际上，HTML 表单更像是放置在`<form>`和`</form>`标签集中的小部件的*逻辑分组*，例如：

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title>This is my simple web page</title>
</head>
<body>
  <form id="defaultPage">
    <!-- Insert web UI content here -->
  </form>
</body>
</html>
```

此表单被分配了`"defaultPage"`的`id`。通常，开头的`<form>`标签提供一个`action`属性，该属性指定用于提交表单数据的 URL，以及传输该数据本身的方法（`POST`或`GET`）。您将在下一节中了解更多相关信息。目前，让我们看看可以放置在 HTML 表单中的项目类型（除了简单的文字文本之外）。

# Visual Studio HTML 设计器工具

Visual Studio 在工具箱上提供了一个 HTML 选项卡（可通过视图![image](img/image01665.jpeg)工具箱菜单选项访问），允许您选择可以放置在 HTML 设计器上的 HTML 控件（参见图 31-4）。与构建 WPF 应用程序的过程类似，这些 HTML 控件可以拖放到设计器表面或直接拖放到页面的标记中。

![9781484213339_Fig31-04.jpg](img/image02006.jpeg)

图 31-4. 工具箱的 HTML 选项卡

![Image](img/image01664.jpeg) **注意** 当您使用 Web Forms 编程模型构建 Web Forms 页面时，通常不会使用这些 HTML 控件来创建用户界面。相反，您将使用 Web Forms 控件，这些控件会为您渲染回正确的 HTML。您将在本章稍后部分了解 Web 控件的作用。

HTML 编辑器没有设计器表面。为了使用设计器（或拆分模式），您需要使用 Web Forms HTML 编辑器。为此，请关闭`HtmlPage1.html`的编辑器。



在`*.html`文件中，在解决方案中，右键单击该文件，选择“打开方式”，您将看到一个对话框，允许您选择编辑器（如图 Figure 31-5 所示）。如果您单击“设为默认值”，则无需像我们这样创建解决方案，因为 Web Forms HTML 编辑器将始终被使用。

![9781484213339_Fig31-05.jpg](img/image02007.jpeg)

Figure 31-5. 选择 WebForms 编辑器

如果您单击 HTML 编辑器底部的“拆分”按钮，HTML 编辑器的底部窗格将显示 HTML 可视化布局，上部窗格将显示相关的标记。此编辑器的另一个好处是，当您选择标记或 HTML UI 元素时，相应的表示形式会高亮显示。Figure 31-6 展示了拆分视图的示例。

![9781484213339_Fig31-06.jpg](img/image02008.jpeg)

Figure 31-6. Visual Studio Web Forms HTML 设计器

Visual Studio 还允许您使用“属性”窗口编辑`*.html`文件或`<form>`中给定 HTML 控件的整体外观。例如，如果您从“属性”窗口的下拉列表中选择`DOCUMENT`，则可以配置 HTML 页面的各个方面（参见 Figure 31-7）。

![9781484213339_Fig31-07.jpg](img/image02009.jpeg)

Figure 31-7. Visual Studio 的“属性”窗口可用于配置 HTML 标记

当您使用“属性”窗口配置网页的某个方面时，IDE 将相应地更新 HTML。在阅读本书剩余章节时，请随意使用 IDE 来帮助编辑您的 HTML 页面。

## 构建 HTML 表单

更新初始文件的`<body>`，以显示一些提示用户输入消息的文本。请注意，您可以直接在 HTML 设计器中输入和格式化文本内容。这里，您使用`<h1>`标签设置标题权重，`<p>`用于段落块，`<i>`用于斜体文本：

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <title>This is my simple web page</title>
</head>
<body>
  <!-- Prompt for user input. -->
  <h1>Simple HTML Page</h1>
  <p>
    <br/>
    <i>Please enter a message</i>.
  </p>

  <form id="defaultPage">
  </form>

</body>
</html>
```

现在让我们构建表单的输入区域。通常，每个 HTML 控件都使用`id`属性（用于以编程方式标识项目）和`type`属性（用于指定您希望在`<form>`声明中放置哪个输入控件）来描述。

您将要构建的 UI 将包含一个文本字段和两个按钮类型。第一个按钮用于运行客户端脚本，另一个按钮用于将表单输入字段重置为默认值。像这样更新您的 HTML 表单：

```html
<!-- Build a form to get user info. -->
<form id="defaultPage">
  <p>
    Your Message:
    <input id="txtUserMessage" type="text"/></p>
  <p>
    <input id="btnShow" type="button" value="Show!"/>
    <input id="btnReset" type="reset" value="Reset"/>
  </p>
</form>
```

请注意，您已为每个控件分配了相关的`id`（`txtUserMessage`、`btnShow`和`btnReset`）。还要注意，每个输入项都有一个名为`type`的额外属性，这些属性将这些输入控件标记为：自动将所有字段清除为初始值的 UI 项（`type="reset"`）、接收文本输入的 UI 项（`type="text"`），或作为不向 Web 服务器回发的简单客户端按钮的 UI 项（`type="button"`）。

保存您的文件，然后右键单击设计器，选择“在浏览器中查看”菜单选项。Figure 31-8 显示了当前页面在全新的 Microsoft Edge Web 浏览器中的效果。

![9781484213339_Fig31-08.jpg](img/image02010.jpeg)

Figure 31-8. 您的简单 HTML 页面

![Image](img/image01664.jpeg) **注意** 当您为 HTML 文件选择“在浏览器中查看”选项时，Visual Studio 将自动启动 IIS Express 来托管您的内容。

## 客户端脚本的作用

除了 GUI 元素之外，给定的`*.html`文件可能包含将由请求浏览器处理的脚本代码块。以下是使用客户端脚本的两个主要原因：

*   在回发到 Web 服务器之前，在浏览器中验证用户输入
*   与浏览器的文档对象模型（DOM）进行交互

关于第一点，需要理解的是，Web 应用程序固有的弊端是需要频繁地进行往返（称为*回发*）到服务器机器，以更新要在浏览器中呈现的 HTML。虽然回发是不可避免的，但您应始终注意尽量减少网络传输的方法。一种节省回发的技术是在将表单数据提交到 Web 服务器之前，使用客户端脚本验证用户输入。如果发现错误，例如未在必填字段中提供数据，您可以在不产生回发成本的情况下向用户发出错误警报。（毕竟，没有什么比在慢速连接上回发，却只收到处理输入错误的指示更让用户恼火的了！）

![Image](img/image01664.jpeg) **注意** 请注意，即使执行客户端验证（以提高响应时间），验证*也*应在 Web 服务器本身上进行。这将确保数据在通过网络发送时未被篡改。ASP.NET 验证控件会自动执行客户端和服务器端验证（更多内容请参见第 32 章）。

客户端脚本还可用于与 Web 浏览器本身的底层对象模型（文档对象模型，即 DOM）进行交互。大多数商业浏览器都公开一组对象，这些对象可用于控制浏览器的行为方式。

当浏览器解析 HTML 页面时，它会在内存中构建一个对象树，代表网页的所有内容（表单、输入控件等）。浏览器提供了一个名为 DOM 的 API，该 API 公开了对象树，并允许您以编程方式修改其内容。例如，您可以编写在浏览器中执行的 JavaScript，以获取特定控件的值、更改控件的颜色、动态地向页面添加新控件等。

一个主要的烦恼是，不同的浏览器倾向于公开相似*但不完全相同*的对象模型。因此，如果您发出一个与 DOM 交互的客户端脚本代码块，它可能无法在所有浏览器上完全相同地工作（因此，测试始终是必须的！）。

ASP.NET 提供了`HttpRequest.Browser`属性，该属性允许您在运行时确定发送当前请求的浏览器和设备的能力。您可以使用此信息来设计如何以最佳方式返回 HTTP 响应。但除非您正在实现自定义控件，否则很少需要担心这一点，因为 ASP.NET 中的所有标准 Web 控件都会根据浏览器类型自动知道如何适当地呈现自身。这种卓越的能力被称为*自适应呈现*，并且它是为所有标准 ASP.NET 控件开箱即用地实现的。

有多种脚本语言可用于编写客户端脚本代码，但迄今为止最流行的是 JavaScript。需要注意的是，JavaScript 与 Java 语言在形式、方式或本质上都不相同。虽然 JavaScript 和 Java 具有某种相似的语法，但 JavaScript 不如 Java 强大。好消息是，所有现代 Web 浏览器都支持 JavaScript，这使其成为客户端脚本逻辑的自然选择。



# 客户端脚本示例

为了说明客户端脚本的作用，我们首先来看如何拦截来自客户端 GUI 控件的事件。要捕获 Show 按钮的 `click` 事件，请更新 `btnShow` 控件的定义，使其支持 `onclick` 属性，该属性被赋值为一个名为 `btnShow_onclick()` 的 JavaScript 方法。

```
<input id="btnShow" type="button" value="Show!"
       onclick="return btnShow_onclick()" />
```

现在，在开头的 `<head>` 元素之后直接添加以下 JavaScript 函数，该函数将在用户点击按钮时被调用。使用 `alert()` 方法通过 `value` 属性显示一个包含文本框值的客户端消息框。

```
<script type="text/javascript">
// <![CDATA[
  function btnShow_onclick() {
    alert(window.txtUserMessage.value);
  }
// ]]>
</script>
```

请注意，脚本块已被包裹在 `CDATA` 部分中。原因很简单：如果你的页面最终运行在不支持 JavaScript 的浏览器上，这段代码将被视为注释块而被忽略。当然，你的页面功能可能会减少，但好处是页面在浏览器渲染时不会崩溃。无论如何，如果你再次在浏览器中查看页面，你应该能够输入一条消息，并看到它弹出在客户端消息框中（参见图 31-9）。

![9781484213339_Fig31-09.jpg](img/image02011.jpeg)

图 31-9. 调用客户端 JavaScript 函数

此外，当你点击 Reset 按钮时，你应该会发现文本区域中的数据被清空，因为这个特定按钮是通过指定 `type="reset"` 创建的。

# 回传到 Web 服务器

这个简单的 HTML 页面在宿主浏览器中执行所有功能。一个*真正的*网页需要回传到 Web 服务器上的某个资源，同时传递所有输入数据。一旦服务器端资源接收到这些数据，它就可以利用这些数据构建一个合适的、动态生成的 HTTP 响应。

开头的 `<form>` 标签上的 `action` 属性指定了传入表单数据的接收方。可能的接收方包括邮件服务器、Web 服务器上的其他 HTML 文件、RESTful Web 服务、Web Forms 页面等。

除了 `action` 属性之外，你通常还会有一个 `submit` 按钮，点击该按钮将通过 HTTP 请求将表单数据传输到 Web 应用程序。对于这个示例，没有必要这样做；不过，这里是对文件的一个更新，在开头的 `<form>` 标签中指定了以下属性：

```
<form id="defaultPage"
      action="http://localhost/Cars/MyAspNetPage.aspx" method="GET">
  <input id="btnPostBack" type="submit" value="Post to Server!"/>
...
</form>
```

当点击此表单的 `submit` 按钮时，表单数据将被发送到指定 URL 的 `MyAspNetPage.aspx`。当你指定 `method="GET"` 作为传输模式时，表单数据会以一组由 & 符号分隔的名称/值对的形式附加到查询字符串中。你可能以前在浏览器中见过这种数据；它看起来像下面这样：

```
http://www.google.com/search?hl=en&source=hp&q=vikings&cts=1264370773666&aq=f&aql=&aqi=g1g-z1g1g-z1g1g-z1g4&oq=
```

另一种将表单数据传输到 Web 服务器的方法是指定 `method="POST"`，如下所示：

```
<form id="defaultPage"
      action="http://localhost/Cars/MyAspNetPage.aspx" method = "POST">
...
</form>
```

在这种情况下，表单数据不会附加到查询字符串中。使用 `POST`，表单数据对外部世界不直接可见。更重要的是，`POST` 数据没有字符长度限制；许多浏览器对 `GET` 查询都有限制。

# Web Forms 下的回传

当你构建基于 Web Forms 的网站时，框架会替你处理回传机制。

使用 ASP.NET Web Forms 构建网站的众多好处之一是，其编程模型层叠在标准 HTTP 请求/响应协议之上，形成一个事件驱动系统。因此，你无需手动设置 `action` 属性并定义 HTML `submit` 按钮，只需使用标准 C# 语法处理 Web Forms 控件上的事件即可。

使用这种事件驱动模型，你可以通过大量控件非常轻松地回传到 Web 服务器。如果需要，当用户点击单选按钮、列表框中的某个项、日历控件上的某一天等时，你都可以回传到 Web 服务器。在每种情况下，你只需处理正确的事件，ASP.NET 运行时就会自动发出正确的 HTML 回传数据。

![Image](img/image01664.jpeg) **源代码**  SimpleWebPage 网站包含在 `第 31 章` 子目录中。

# Web Forms API 概述

至此，你对经典 Web 应用程序开发的快速回顾已经完成，现在可以深入探讨 Web Forms 了。正如你所料，.NET 平台的每个版本都为 Web 编程 API 增加了更多功能，.NET 4.6 也不例外。无论你针对的是哪个版本的 .NET，以下特性对于基于 ASP.NET Web Forms 的应用程序来说都是常见的：

- ASP.NET 提供了一种称为*代码隐藏*的模型，它允许你将表示逻辑（HTML）与业务逻辑（C# 代码）分离。
- ASP.NET 页面使用 .NET 编程语言编写，而不是服务器端脚本语言。代码文件被编译成有效的 .NET `*.dll` 程序集（这转化为更快的执行速度）。
- Web Forms 控件可用于构建 Web UI，其模型类似于构建桌面 Windows 应用程序。
- Web Forms 应用程序可以使用 .NET 基类库中的任何程序集，并使用本书中介绍的面相对象技术（类、接口、结构、枚举和委托）来构建。
- Web Forms 应用程序可以通过 Web 应用程序配置文件（`Web.config`）轻松配置。

我在这里想详细说明的第一点是，Web Forms 网页的 UI 可以使用各种 *Web 控件* 来构建。与典型的 HTML 控件不同，Web 控件在 Web 服务器上执行，并将正确的 HTML 标签回传到 HTTP 响应中。仅此一点就是 Web Forms 的巨大优势，因为它大大减少了你必须手动编写的 HTML 数量。举个简单的例子，假设你在一个 Web Forms 页面中定义了以下 Web Forms Web 控件（我很快就会介绍如何创建它的细节）：

```
<asp:Button ID="btnMyButton" runat="server" Text="Button" BorderColor="Blue"
            BorderStyle="Solid" BorderWidth="5px" />
```

你很快就会了解声明 Web Forms 控件的细节，但现在请注意，`<asp:Button>` 控件的许多属性看起来与你在 WPF 示例中遇到的属性非常相似。所有 Web Forms 控件都是如此，因为当微软构建 Web 控件工具包时，这些控件被特意设计成在外观和感觉上与其桌面版对应物相似。

现在，如果浏览器调用包含此控件的 `*.aspx` 文件，该控件会通过向输出流中发出以下 HTML 声明来响应：

```
<input type="submit" name="btnMyButton" value="Button" id="btnMyButton"
       style="border-color:Blue;border-width:5px;border-style:Solid;" />
```

请注意 Web 控件如何回传标准的 HTML，这些 HTML 可以在任何浏览器中渲染。因此，要明白使用 Web Forms 控件绝不会将你束缚在微软操作系统家族或微软 Internet Explorer 上。



任何操作系统或浏览器（包括手持设备，如 Apple iPhone、Android 或 Windows Phone 设备）都可以查看 Web Forms 页面。接下来，请注意之前列出的功能特性中，Web Forms 应用程序将被编译成一个 .NET 程序集。因此，你的 Web 项目与本书中构建的任何 .NET `*.dll` 并无不同。编译后的 Web 应用程序将由 CIL 代码、程序集清单和类型元数据组成。这带来了许多巨大的好处，最显著的是性能提升、强类型化以及能够被 CLR 精细管理（例如，垃圾回收等）。最后，Web Forms 应用程序提供了一种编程模型，你可以通过使用*代码文件*将页面的标记与其相关的 C# 代码库分离开来。使用代码文件，你输入的标记将映射到一个完整的对象模型，该模型通过分部类声明与你的 C# 代码文件合并。

## Web Forms 2.0 及更高版本的主要特性

ASP.NET 1.0 是朝着正确方向迈出的重要一步，而 ASP.NET 2.0 则提供了许多额外的功能，帮助 ASP.NET 从构建动态*网页*的方式转变为构建功能丰富的*网站*的方式。请考虑以下关键特性的部分列表：

- 引入了 ASP.NET 开发 Web 服务器（这意味着开发人员不再需要在其开发计算机上安装完整版的 IIS）。现在它已被 IIS Express 取代。
- 大量新的 Web 控件，用于处理许多复杂情况（导航控件、安全控件、新的数据绑定控件等）。
- 引入了*母版页*，允许开发人员将通用的 UI 框架附加到一组相关页面上。
- 支持*主题*，提供了一种声明式的方法来更改整个 Web 应用程序在 Web 服务器上的外观和感觉。
- 支持*Web 部件*，允许最终用户自定义网页的外观和感觉，并存储其设置以供以后使用（类似于门户）。
- 引入了一个基于 Web 的配置和管理实用程序，用于维护各种`Web.config`文件。

除了 ASP.NET 开发 Web 服务器之外，ASP.NET 2.0 带来的最大新增功能之一就是引入了*母版页*。如你所知，大多数网站都有一个对所有页面都通用的外观和感觉。考虑一个商业网站，例如`www.amazon.com`。每个页面都有相同的元素，例如通用的页眉、通用的页脚、通用的导航菜单等。

使用母版页，你可以建模这种通用功能，并定义其他`*.aspx`文件可以插入的*占位符*。这使得通过简单地更改母版页，而保持其他`*.aspx`文件不变，就能非常容易地快速重塑网站的整体外观和感觉（重新定位导航栏、更改页眉徽标等）。

![Image](img/image01664.jpeg)

**注意** 母版页非常有用，以至于从 Visual Studio 2010 开始，所有新的 Web Forms Web 项目默认都包含一个母版页。

ASP.NET 2.0 还向其中添加了许多新的 Web 控件，包括自动合并常见安全功能的控件（登录控件、密码恢复控件等）、允许你在相关`*.aspx`文件集之上分层导航结构的控件，以及更多用于执行复杂数据绑定操作的控件，其中必要的 SQL 查询可以使用一组 Web Forms 控件生成。

## Web Forms 3.5（及 .NET 3.5 SP1）及更高版本的主要特性

请注意，.NET 3.5 为 Web Forms 应用程序增加了使用 LINQ 编程模型（也在 .NET 3.5 中引入）的能力，以及以下以 Web 为中心的特性：

- 支持针对 ADO.NET Entity Framework 类的数据绑定（参见第 23 章）。
- 支持 ASP.NET Dynamic Data。

这是一个受 Ruby on Rails 启发的 Web 框架，可用于构建数据驱动的 Web 应用程序。它通过将数据库中的表编码到 ASP.NET Web 服务的 URI 中来暴露这些表，并且表中的数据会自动渲染为 HTML。

- 集成了对 Ajax 风格开发的支持，这本质上允许微回发以尽可能快地刷新网页的一部分。

.NET 3.5 Service Pack 1 中引入的 ASP.NET Dynamic Data 项目模板提供了一种新模型，用于构建严重依赖关系数据库的网站。当然，大多数网站在某种程度上都需要与数据库通信，但 ASP.NET Dynamic Data 项目与 ADO.NET Entity Framework 紧密相连，并专注于数据驱动网站的快速开发（类似于使用 Ruby 构建的网站）。

## Web Forms 4.0 的主要特性

.NET 4.0 为 Microsoft Web 开发平台增加了更多特性。以下是部分关键的以 Web 为中心的特性列表：

- 能够使用 GZIP 标准压缩“视图状态”数据。
- JQuery 包含在 Web Forms 和 MVC 中。
- 更新的浏览器定义，以确保 ASP.NET 页面在新浏览器和设备（Google Chrome、Apple iPhone、Windows Phone、Android 设备等）上正确渲染。
- 能够使用层叠样式表（CSS）自定义验证控件的输出。
- 包含了 ASP.NET 图表控件，允许构建包含直观图表的 ASP.NET 页面，用于复杂的统计或财务分析。
- 支持 ASP.NET Model View Controller 项目模板，该模板通过使用模型-视图-控制器（MVC）模式来降低应用程序层之间的依赖关系。这是一种完全不同的网站开发方法，与本书此版本中研究的 Web Forms 编程模型几乎没有相似之处。

虽然这个列表确实令人印象深刻（而且这只是新特性的一个子集），但微软在 ASP.NET 4.5 的 Web Forms 上所做的工作，使许多开发人员从 ASP.NET MVC 回到了 Web Forms（在第 34 章中介绍）。

## Web Forms 4.5 和 4.6 的主要特性

.NET 4.5 的两个主要关注领域是性能改进以及将许多 ASP.NET MVC 特性移植回 Web Forms。以下是 Web Forms 4.5 和 Web Forms 4.6 中所有新特性的部分列表。

### Web Forms 4.5 中新增的特性

- 大量更新以支持 HTML 5.0。
- 与 C# 和 VB 的新异步语言特性集成。
- 你可以通过使用新的`ItemType`属性来声明控件将要绑定到哪种数据类型，从而支持强类型控件、IntelliSense 支持等。
- 模型绑定，这意味着你可以将页面中的数据直接映射到方法类型参数。
- 客户端验证现在与 JQuery 集成，允许更简洁的验证代码。
- 通过数据注解（模型类上的属性）提供额外的验证。
- 通过默认包含 AntiXSS 库，增强了针对跨站点脚本攻击的安全性。
- 通过缩小（通过压缩文件文本来减小文件大小）来减小文件大小（针对 JavaScript 和 CSS）。
- 通过将文件合并为单个文件（捆绑）来减少浏览器调用次数。
- 你可以延迟请求验证，允许发布*潜在*不安全的内容（请谨慎使用）。
- 应用程序在编译 Web Forms 应用程序时可以使用多个服务器代码。

### Web Forms 4.6 中新增的特性



6. * 支持新型高速 HTTP2 协议（目前仅适用于 IIS 上的安全应用程序）
   * 使用 Roslyn Code DOM 编译器启用新的 C# 6 特性
   * 能够在模型绑定函数上使用 `async`/`await`

你可能也同意，Web Forms 的功能集相当丰富（而且这个 API 拥有的功能远比我在此简要列举的要多）。说实话，如果我要涵盖 Web Forms 的每一个可能特性，这本书的篇幅很容易就会翻倍（甚至可能是三倍）。既然这不现实，那么本文剩余部分的目标是研究你日常工作中可能用到的 Web Forms 核心功能。对于此处未涵盖的功能，请查阅 .NET Framework 4.6 SDK 文档。

![Image](img/image01664.jpeg) **注意** 如果你需要全面了解如何使用 ASP.NET 构建 Web 应用程序，我建议你阅读 Adam Freeman 和 Matthew MacDonald 合著的 *Pro ASP.NET 4.5 in C#, Fifth Edition*（Apress 出版）。

## 构建单文件 Web Forms Web 应用

Web Forms 页面可以通过两种主要方法之一来构建，第一种方法是构建一个包含服务器端代码和 HTML 混合内容的单一 `*.aspx` 文件。使用这种*单文件页面模型*方法，服务器端代码被放置在 `<script>` 作用域内，但代码本身*并非*真正的脚本代码（例如 VBScript/JavaScript）。相反，`<script>` 块中的代码是用你选择的 .NET 语言（C#、Visual Basic 等）编写的。

如果你正在构建一个包含很少代码（但包含大量静态 HTML）的网页，单文件页面模型可能更容易处理，因为你可以在一个统一的 `*.aspx` 文件中同时看到代码和标记。此外，将过程代码和 HTML 标记放在一个单一的 `*.aspx` 文件中还提供了其他一些优势：

* 使用单文件模型编写的页面稍微更容易部署或发送给其他开发者。
* 由于多个文件之间没有依赖关系，单文件页面更容易重命名。
* 在源代码控制系统中管理文件稍微更容易，因为所有操作都发生在一个文件中。

不利的一面是，单文件页面模型可能导致一些复杂的文件，因为 UI 标记和编程逻辑都集中在一个位置。尽管如此，你将通过研究单文件页面模型来开始你的 Web Forms 之旅。

你的目标是构建一个 `*.aspx` 文件，该文件使用 Entity Framework 显示 `AutoLot` 数据库（在第 21 章中创建）的 `Inventory` 表。首先，启动 Visual Studio 并创建一个名为 `SinglePageModel` 的新空 ASP.NET Web 应用程序。选择“文件”![image](img/image01665.jpeg) “新建项目”，然后从左侧栏中选择“Visual C#/Web”，在中间窗格中选择“ASP.NET Web 应用程序”，并输入名称 `SinglePageModel`，如图 31-10 所示。

![9781484213339_Fig31-10.jpg](img/image02012.jpeg)

图 31-10。从“新建项目”对话框中选择“ASP.NET Web 应用程序”

单击“确定”后，你将看到更新后的“新建 ASP.NET 项目”对话框。确保选择“ASP.NET 4.6 模板”和“空”项目模板。取消选中“添加文件夹和核心引用：”下方的“Web Forms”、“MVC”和“Web API”复选框；取消选中“添加单元测试”复选框；并取消选中 Microsoft Azure 下的“托管在云中”选项（如果已选中），如图 31-11 所示。

![9781484213339_Fig31-11.jpg](img/image02013.jpeg)

图 31-11。选择空项目模板

![Image](img/image01664.jpeg) **注意** .NET 4.6 Framework（本书涵盖）是 .NET Framework 的当前完整版本。ASP.NET 5 构建于 .NET Core 之上，后者是 .NET 4.6 的子集。请注意，.NET Core 用于跨平台网站，并且从 Web 开发角度来看，仅支持 ASP.NET MVC 和 Web API。

接下来，通过选择“项目”![image](img/image01665.jpeg) “添加新项”向项目添加一个新的 Web Form。确保在左侧栏中选择“Web”![image](img/image01665.jpeg) “Web Forms”。将此文件命名为 `Default.aspx`。

### 引用 AutoLotDAL.dll

接下来，使用 Windows 资源管理器从第 23 章（或本章的下载目录）复制 `AutoLotDAL` 目录。右键单击解决方案，选择“添加”![image](img/image01665.jpeg) “现有项目”，然后选择 `AutoLotDAL` 项目，将其添加到解决方案中。接下来，右键单击 `SinglePageModel` 项目中的“引用”节点，从“项目/解决方案”选项中选择 `AutoLotDAL`，添加对 `AutoLotDAL` 项目的引用。

你需要对 `AutoLotDAL` 项目进行一些小的更改。首先，添加对 `System.Web` 的引用。`DatabaseLogger` 的构造函数没有指定目录，由于权限不足，这会导致代码在网站中失败。必须将其更新为指向网站的物理目录。在 `System.Web` 命名空间中，有一个名为 `HttpRuntime.AppDomainAppPath` 的服务器变量，它包含网站的物理目录。在 EF 文件夹中，打开 `AutoLotEntities.cs`，添加对 `System.Web` 的 using 指令，并将 `DatabaseLogger` 初始化器更改为以下内容：

```csharp
static readonly DatabaseLogger DatabaseLogger = 
    new DatabaseLogger($"{HttpRuntime.AppDomainAppPath}/sqllog.txt");
```

此更改确保日志文件创建在与网站相同的目录中，从而解决了权限问题。

接下来，右键单击解决方案资源管理器中的解决方案，选择“为解决方案管理 NuGet 包”，并添加 Entity Framework，从而将 Entity Framework 添加到 Web 项目。你还需要更新 `web.config` 文件（这类似于你在前几章中已经使用过的 `App.config` 文件），使其与以下内容匹配（你可能需要根据 SQL Server 安装的实例名称更改连接字符串）：

```xml
<configuration>
  <configSections>
        <!-- 有关 Entity Framework 配置的更多信息，请访问 http://go.microsoft.com/fwlink/?LinkID=237468 -->
    <section name="entityFramework"
      type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"
      requirePermission="false"/>
  </configSections>
  <system.web>
    <compilation debug="true" targetFramework="4.6"/>
    <httpRuntime targetFramework="4.6"/>
  </system.web>
  <entityFramework>
    <defaultConnectionFactory type="System.Data.Entity.Infrastructure.LocalDbConnectionFactory, EntityFramework">
      <parameters>
        <parameter value="mssqllocaldb"/>
      </parameters>
    </defaultConnectionFactory>
    <providers>
      <provider invariantName="System.Data.SqlClient" type="System.Data.Entity.SqlServer.SqlProviderServices, EntityFramework.SqlServer"/>
    </providers>
  </entityFramework>
  <connectionStrings>
    <add name="AutoLotConnection"
      connectionString="data source=.\SQLEXPRESS2014;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework"
      providerName="System.Data.SqlClient"/>
  </connectionStrings>
</configuration>
```

### 设计 UI

现在，打开 `Default.aspx`，单击“设计”选项卡，使用 Visual Studio 工具箱，选择“标准”选项卡，将 `GridView` 控件（`GridView` 小部件可以在工具箱的“数据”选项卡下找到）拖放到页面设计器中位于开始和结束 `form` 元素之间的位置。请注意，设计器会在 `GridView` 中填充随机数据，让你了解页面的外观。你可以随意使用“属性”窗口来设置你选择的各种视觉属性设置。现在，找到页面的 `<form>` 部分。



注意观察 Web 控件是如何使用 `<asp>` 标签定义的。在此标签前缀之后，你会看到 Web Forms 控件的名称（`GridView`）。在给定元素的结束标签之前，你会看到一系列名称/值对，它们对应于“属性”窗口中可用的设置，如下所示：

```html
<form id="form1" runat="server">
  <div>
    <asp:GridView ID="carsGridView" runat="server">
    </asp:GridView>
  </div>
</form>
```

你将在后面的第 32 章中深入了解 Web Forms 控件的全部细节（包括 `runat="server"`）。在此之前，请记住，Web 控件是在 Web 服务器上处理的对象，它们会自动将其 HTML 表示形式发送到传出的 HTTP 响应中。除了这一主要优势之外，Web Forms 控件还模拟了类似桌面的编程模型，其属性、方法和事件的名称通常与等效的 Windows Forms/WPF 控件相似。

### 添加数据访问逻辑

现在，切换到源代码，并向 `asp:GridView` 标签添加一个 `ItemType` 属性，其值为 `"AutoLotDAL.Models.Inventory"`。这个在 .NET 4.5 中引入的新功能为 ASP.NET Web Forms 提供了强类型的列表控件，并且 IntelliSense 支持识别解决方案中可用的类。

接下来，添加一个 `SelectMethod` 属性，其值为 `"GetData"`。`SelectMethod` 属性也是在 .NET 4.5 中引入的，它设置了在控件呈现时执行的方法，以获取将填充列表控件的数据。更新后的标记如下所示：

```html
<asp:GridView ID="carsGridView" runat="server"
    ItemType="AutoLotDAL.Models.Inventory"
    SelectMethod="GetData" >
</asp:GridView>
```

在页面内的 `<script>` 标签中创建 `GetData` 方法。在该方法中，调用 `InventoryRepo.GetAll` 方法。使用 `<%@ Import ... %>` 导入 `AutoLotDAL.Models` 和 `AutoLotDAL.Repos`。你的代码应类似于以下内容：

```html
<!--At the top of the file, after the Page directive -->
<%@ Import Namespace="AutoLotDAL.Models" %>
<%@ Import Namespace="AutoLotDAL.Repos" %>

<!--Anywhere in the file, before the GridView control -->
<script runat="server">
    public IEnumerable<Inventory> GetData()
    {
        return new InventoryRepo().GetAll();
    }
</script>
```

![Image](img/image01664.jpeg)  
**注意**：只有在使用单文件代码模型构建页面时，才需要使用 `<%@ Import %>` 指令。如果你使用的是默认的代码文件方法，请使用 C# 的 `using` 关键字在代码文件中包含命名空间。对于接下来描述的 `<%@ Assembly %>` 指令也是如此。

在深入了解此 `*.aspx` 文件格式的细节之前，让我们先进行测试运行。首先，保存你的 `*.aspx` 文件。单击“运行”或按 F5，这将启动 IIS Express 并托管你的页面。

当页面被提供时，`Select` 方法被执行，将数据加载到 `GridView` 中。图 31-12 显示了输出。

![9781484213339_Fig31-12.jpg](img/image02014.jpeg)

图 31-12. ASP.NET 提供声明式数据绑定模型

诚然，当前的 UI 相当平淡。为了给当前示例增添趣味，请在 Visual Studio 设计器中选择 `GridView` 控件，并使用上下文菜单（控件右上角的小箭头），选择“自动套用格式”选项（参见图 31-13）。

![9781484213339_Fig31-13.jpg](img/image02015.jpeg)

图 31-13. 配置 ASP.NET `GridView` 控件

在出现的对话框中，选择一个你喜欢的模板（我选择了“石板”）。单击“确定”后，查看生成的控件声明，它比以前丰富得多。

```html
<asp:GridView ID="carsGridView" runat="server"
    ItemType="AutoLotDAL.Models.Inventory"
    SelectMethod="GetData" BackColor="White" BorderColor="#E7E7FF"
    BorderStyle="None" BorderWidth="1px" CellPadding="3" GridLines="Horizontal" >
  <AlternatingRowStyle BackColor="#F7F7F7" />
  <FooterStyle BackColor="#B5C7DE" ForeColor="#4A3C8C" />
  <HeaderStyle BackColor="#4A3C8C" Font-Bold="True" ForeColor="#F7F7F7" />
  <PagerStyle BackColor="#E7E7FF" ForeColor="#4A3C8C" HorizontalAlign="Right" />
  <RowStyle BackColor="#E7E7FF" ForeColor="#4A3C8C" />
  <SelectedRowStyle BackColor="#738A9C" Font-Bold="True" ForeColor="#F7F7F7" />
  <SortedAscendingCellStyle BackColor="#F4F4FD" />
  <SortedAscendingHeaderStyle BackColor="#5A4C9D" />
  <SortedDescendingCellStyle BackColor="#D8D8F0" />
  <SortedDescendingHeaderStyle BackColor="#3E3277" />
</asp:GridView>
```

如果你再次查看应用程序并单击按钮，现在将看到一个更有趣的 UI（参见图 31-14）。

![9781484213339_Fig31-14.jpg](img/image02016.jpeg)

图 31-14. 测试页面的更丰富显示

这相当简单，对吧？当然，正如他们所说，细节决定成败，所以让我们更深入地探讨这个 `*.aspx` 文件的组成，首先从检查 `<%@Page... %>` 指令的作用开始。请注意，你将要研究的主题将直接应用于接下来要检查的更受欢迎的*代码文件*模型。

## ASP.NET 指令的作用

一个给定的 `*.aspx` 文件通常以一组*指令*开头。ASP.NET 指令始终用 `<%@ ... %>` 标记表示，并且可以使用各种属性进行限定，以告知 ASP.NET 运行时如何处理该属性。

每个 `*.aspx` 文件至少会有一个 `<%@Page%>` 指令，用于定义页面中使用的托管语言（通过 `language` 属性）。此外，`<%@Page%>` 指令可以定义相关代码隐藏文件的名称（稍后将介绍），等等。表 31-1 记录了一些更有趣的 `<%@Page%>` 中心属性。

表 31-1. `<%@Page%>` 指令的精选属性

| 属性 | 含义 |
| --- | --- |
| `CodePage` | 指定相关代码隐藏文件的名称 |
| `EnableTheming` | 确定 `*.aspx` 页面上的控件是否支持 ASP.NET 主题 |
| `EnableViewState` | 指示是否在页面请求之间维护视图状态（有关此属性的更多详细信息，请参见第 33 章） |
| `Inherits` | 定义 `*.aspx` 文件所派生的代码隐藏页面中的类，该类可以是任何派生自 `System.Web.UI.Page` 的类 |
| `MasterPageFile` | 设置与当前 `*.aspx` 页面一起使用的母版页 |
| `Trace` | 指示是否启用跟踪 |

除了 `<%@Page%>` 指令之外，给定的 `*.aspx` 文件还可以指定各种 `<%@Import%>` 指令来显式声明当前页面所需的命名空间，以及 `<%@Assembly%>` 指令来指定站点使用的外部代码库（通常放置在网站的 `\bin` 文件夹中）。

在此示例中，你指定了 `AutoLotDAL.dll` 程序集中 `Models` 和 `Repos` 命名空间内的类型。如果你需要使用其他 .NET 命名空间，只需指定多个 `<%@Import%>`/`<%@Assembly%>` 指令即可。

可以肯定的是，ASP.NET 确实定义了许多其他可能出现在 `*.aspx` 文件中的指令，除了 `<%@Page%>`、`<%@Import%>` 和 `<%@Assembly%>` 之外；不过，我暂时保留对这些指令的评论。你将在后续章节中看到其他指令的示例。

## 分析“脚本”块

在单文件页面模型下，`*.aspx` 文件可能包含在 Web 服务器上执行的服务器端脚本逻辑。



在本文中，*关键*的是，所有服务器端代码块都必须使用`runat="server"`属性定义为在服务器上执行。如果未提供`runat="server"`属性，运行时将假定你编写了一个*客户端*脚本块，该脚本块将被发送到出站 HTTP 响应中，并且会抛出异常。话虽如此，下面是一个正确的服务器端`<script>`块：

```
<script runat="server">
    public IEnumerable<Inventory> GetData()
    {
        return new InventoryRepo().GetAll();
    }
</script>
```

![Image](img/image01664.jpeg)

**注意**：所有 Web Forms 控件都需要在其开始声明中包含`runat="server"`属性。否则，它们不会将其 HTML 渲染到出站 HTTP 响应中。

### 分析 ASP.NET 控件声明

在这个第一个示例中，最后一个关注点是`GridView` Web 控件的声明。与经典 ASP 和原始 HTML 一样，Web Forms 小部件的作用域在`<form>`元素内。然而，这次开头的`<form>`元素标记了`runat="server"`属性。此外，控件使用`asp:`标签前缀进行限定。任何采用此前缀的控件都是 ASP.NET 控件库的成员，并且在.NET 基类库的给定.NET 命名空间中具有对应的 C#类表示。你可以在下面找到：

```
<form id="form1" runat="server">
    <div>
        <asp:GridView ID="carsGridView" runat="server"
            ItemType="AutoLotDAL.Models.Inventory"
            SelectMethod="GetData" >
        </asp:GridView>
    </div>
</form>
```

`System.Web.dll`程序集中的`System.Web.UI.WebControls`命名空间包含了大多数 Web Forms 控件。如果你打开 Visual Studio 对象浏览器，可以找到`DataGrid`控件（参见图 31-15）。

![9781484213339_Fig31-15.jpg](img/image02017.jpeg)

图 31-15. 所有 ASP.NET 控件声明都映射到一个.NET 类类型

如你所见，Web Forms 控件有一个继承链，其顶层是`System.Object`。`WebControl`父类是所有 ASP.NET 控件的公共基类，并定义了所有你期望的通用 UI 属性（`BackColor`、`Height`等）。`Control`类在框架中也非常常见；然而，它定义了更多基础设施相关的成员（数据绑定、视图状态等），而不是子元素的图形外观。你将在第 33 章中了解更多关于这些类的信息。

![Image](img/image01664.jpeg)

**源代码**：`SinglePageModel`网站包含在`Chapter 31`子目录中。

## 使用代码文件构建 ASP.NET 网页

虽然单文件代码模型有时很有用，但 Visual Studio（在创建新 Web 项目时）采用的默认方法是使用一种称为*代码隐藏*的技术，该技术允许你使用两个不同的文件将服务器端编程代码与 HTML 表示逻辑分开。当页面包含大量代码或多个开发人员在同一网站上工作时，此模型非常有效。代码隐藏模型还提供了其他好处，例如：

- 由于代码隐藏页面提供了 HTML 标记和代码的清晰分离，设计人员可以处理标记，而程序员可以编写 C#代码。
- 代码不会暴露给页面设计人员或仅处理页面标记的其他人员（正如你可能猜到的，HTML 人员并不总是对查看大量 C#代码感兴趣）。
- 代码文件可以在多个`*.aspx`文件中使用。

无论采用哪种方法，在性能方面都*没有*差异。实际上，许多 Web Forms 应用程序通过构建同时使用这两种方法的网站而受益。

为了说明代码隐藏页面模型，让我们再次使用空白 Visual Studio 网站模板重新创建前面的示例。激活“文件”![image](img/image01665.jpeg) “新建”![image](img/image01665.jpeg) “项目”菜单选项，然后选择“ASP.NET Web 应用程序”，然后选择“空 ASP.NET 4.6 模板”。

现在，使用“项目”![image](img/image01665.jpeg) “添加新项”菜单选项，插入一个名为`Default.aspx`的新 Web 窗体项。再次使用设计器构建一个由单个`GridView`组成的 UI，并使用“属性”窗口构建你喜欢的 UI。如果你愿意，可以将前面示例中的 ASP.NET 控件声明直接复制到新的`*.aspx`文件中。鉴于这是完全相同的标记，我在此不再赘述（只需确保将控件声明粘贴在`<form>`和`</form>`标签之间）。

现在，请注意代码文件模型中使用的`<%@Page%>`指令具有一些属性：

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="CodeBehindPageModel.Default" %>
```

`CodeFile`属性用于指定包含此页面编码逻辑的相关外部文件。默认情况下，这些代码隐藏文件的命名方式是在`*.aspx`文件名后添加`.cs`后缀（在此示例中为`Default.aspx.cs`）。如果你检查解决方案资源管理器，你会看到此代码隐藏文件通过 Web 窗体图标上的子节点可见（参见图 31-16）。

![9781484213339_Fig31-16.jpg](img/image02018.jpeg)

图 31-16. 给定`*.aspx`文件的关联代码隐藏文件

如果你打开代码隐藏文件，你会发现一个派生自`System.Web.UI.Page`的局部类，并支持处理`Load`事件。请注意，此类的完全限定名称（`CodeBehindPageModel.Default`）与`<%@Page%>`指令中的`Inherits`属性相同。

```
public partial class Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {

    }
}
```

### 引用 AutoLotDAL 项目

你将需要上一个练习中更新的`AutoLotDAL`项目（或编译后的`AutoLotDAL.dll`）。如果将`AutoLotDAL`项目添加到解决方案中，则需要从 Web 项目添加对`AutoLotDAL`的引用。如果要引用编译后的`AutoLotDAL.dll`程序集，则需要将该文件添加到解决方案资源管理器中的`\bin`文件夹中，如图 31-17 所示（你可能需要切换“显示所有文件”按钮）。

![9781484213339_Fig31-17.jpg](img/image02019.jpeg)

图 31-17. Visual Studio Web 项目使用特殊的 ASP.NET 文件夹

就像在前面的示例中一样，通过右键单击项目，选择“管理 NuGet 包”，然后安装`EF`，将 Entity Framework 添加到 Web 项目中。最后，将`<connectionStrings>`节点复制到`Web.config`文件中。

### 更新代码文件

如果你检查前面示例中的`Default.aspx`文件，你会看到每个 Web Forms 页面由三个文件组成：`*.aspx`文件（用于标记）、`*.designer.cs`文件（用于设计器生成的 C#代码）和主要的 C#代码文件（用于你的事件处理程序、自定义方法等）。参见图 31-18。

![9781484213339_Fig31-18.jpg](img/image02020.jpeg)

图 31-18. 在 Web 应用程序模型下，每个网页由三个文件组成

如果你复制了前面示例中的标记，那么你现在需要做的就是在`Default.aspx.cs`代码隐藏文件中创建`GetData`方法。首先，为`AutoLotDAL.Models`和`AutoLotDAL.Repos`添加`using`语句。然后，按如下方式添加`GetData`方法：

```
using AutoLotDAL.Models;
using AutoLotDAL.Repos;

public IEnumerable<Inventory> GetData()
{
    return new InventoryRepo().GetAll();
}
```



```csharp
namespace CodeBehindPageModel 
{   
    public partial class Default : System.Web.UI.Page   
    {   
        protected void Page_Load(object sender, EventArgs e)   
        {   
        }   
        public IEnumerable<Inventory> GetData()   
        {   
            return new InventoryRepo().GetAll();   
        }   
    } 
}
```

此时，你可以按下 `Ctrl+F5`（或 `F5`）组合键来运行 Web 应用程序。IIS Express 将再次启动，并将页面呈现到托管浏览器中。

## 调试和跟踪 ASP.NET 页面

要调试 Web Forms 应用程序，你的站点必须包含一个正确配置的 `Web.config` 文件。当你启动调试会话时，如果 IDE 询问是否要修改 `Web.config` 文件以启用调试，请回答“是”。这意味着你的 `Web.config` 缺少以下标记（其中最重要的是 `debug="true"` 属性）：

```xml
<compilation debug="true" targetFramework="4.6"/>
```

与此相关，你可以通过在 `<%@Page%>` 指令中将 `Trace` 属性设置为 `true` 来为 `*.aspx` 文件启用*跟踪支持*（也可以通过修改 `Web.config` 文件为整个站点启用跟踪）。

```aspx
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Default.aspx.cs" Inherits="CodeBehindPageModel.Default" 
    Trace="true" %>
```

![Image](img/image01664.jpeg) **注意** Web 应用程序页面继承自类的完全限定名称，在本例中为 `CodeBehindPageModel.Default`。网站页面继承自页面名称（前面加下划线），例如 `_Default`。

完成此操作后，生成的 HTML 将包含有关先前 HTTP 请求/响应的详细信息（服务器变量、会话和应用程序变量、请求/响应等）。要插入你自己的跟踪消息，可以使用从 `System.Web.UI.Page` 继承的 `Trace` 属性。无论何时你想记录自定义消息（从脚本块或 C# 源代码文件中），只需调用静态方法 `Trace.Write()`。第一个参数表示自定义类别的名称；第二个参数指定跟踪消息。为了说明这一点，用以下代码语句更新 `GetData` 方法：

```csharp
public IEnumerable<Inventory> GetData() 
{ 
    Trace.Write("Default.aspx","Getting Data"); 
    return new InventoryRepo().GetAll(); 
}
```

再次运行你的项目。你会发现自定义类别和自定义消息已存在并被记录。在图 31-19 中，请注意显示跟踪信息的高亮消息。

![9781484213339_Fig31-19.jpg](img/image02021.jpeg)

图 31-19. 记录自定义跟踪消息

现在你已经知道如何使用单文件和代码文件方法构建单个 Web Forms 页面。本章的其余部分将更深入地探讨 Web Forms 项目的组成，以及与 HTTP 请求/响应交互的方式和 `Page` 派生类的生命周期。

![Image](img/image01664.jpeg) **源代码** CodeBehindPageModel 网站包含在第 31 章子目录中。

## ASP.NET 网站与 ASP.NET Web 应用程序

当你准备构建一个新的 Web Forms 项目时，需要选择使用两种项目格式中的哪一种：*ASP.NET 网站*或 *ASP.NET Web 应用程序*。你对 Web 项目的选择将控制 Visual Studio 组织和处理 Web 应用程序起始文件的方式、创建的初始项目文件类型，以及你对编译后的 .NET 程序集最终组成的控制程度。

当 ASP.NET 首次随 .NET 1.0 发布时，唯一的选项是构建现在所谓的 *Web 应用程序*。在这种模型下，你可以直接控制编译输出程序集的名称和位置。

当你将较旧的 .NET 1.1 网站迁移到 .NET 2.0 及更高版本的项目时，Web 应用程序非常有用。当你想要构建一个可以包含多个项目的单个 Visual Studio 解决方案时（例如，Web 应用程序和任何相关的 .NET 代码库），Web 应用程序也很有帮助。前面的两个示例都使用 ASP.NET Web 应用程序作为起点。

![Image](img/image01664.jpeg) **注意** 由于 Visual Studio ASP.NET 项目模板可以生成大量起始代码（母版页、内容页、脚本库、登录页面等），本书将选择使用空白网站模板。但是，在阅读完本书的 ASP.NET 章节后，请务必创建一个新的 ASP.NET 网站项目并亲自检查这些起始代码。

与此形成鲜明对比的是，Visual Studio ASP.NET 网站项目模板（位于“文件”![image](img/image01665.jpeg)“新建网站”菜单选项下）隐藏了 `*.designer.cs` 文件，转而使用内存中的分部类。此外，ASP.NET 网站项目支持许多特殊命名的文件夹，例如 `App_Code`。在此文件夹中，你可以放置任何未直接映射到网页的 C#（或 VB）代码文件，运行时编译器将根据需要动态编译它们。这大大简化了构建专用 .NET 代码库并在新项目中引用它的常规操作。

与此相关，网站项目可以原样推送到生产 Web 服务器，而无需像 ASP.NET Web 应用程序那样预编译站点。

在本书中，我们将使用 ASP.NET 网站项目类型，因为它们确实简化了在 .NET 平台下构建 Web 应用程序的过程。但是，无论你采用哪种方法，都可以使用相同的整体编程模型。

## 为 ASP.NET 网站启用 C# 6

默认情况下，ASP.NET 网站未启用 C# 6（Web Forms 项目在默认项目模板中启用了 C#）。要启用新的 C# 6 语言功能，你必须安装 CodeDom Providers NuGet 包。要为网站安装此包，请在解决方案资源管理器中右键单击网站名称，选择“管理 NuGet 包”，然后搜索“CodeDom”。这将显示 `Microsoft.CodeDom.Providers.DotNetCompilerPlatform`。单击“安装”。

## ASP.NET 网站目录结构

当你创建一个新的 ASP.NET 网站项目时，你的项目可能包含任意数量的特定命名子目录，每个子目录对 ASP.NET 运行时都有特殊含义。表 31-2 记录了这些特殊的子目录。

表 31-2. 特殊的 ASP.NET 子目录

| 子文件夹 | 含义 |
| --- | --- |
| `App_Browsers` | 用于存储浏览器定义文件的文件夹，这些文件用于识别各个浏览器并确定其功能。 |
| `App_Code` | 用于存储组件或类的源代码的文件夹，这些组件或类希望作为应用程序的一部分进行编译。当请求页面时，ASP.NET 会编译此文件夹中的代码。`App_Code` 文件夹中的代码可由应用程序自动访问。 |
| `App_Data` | 用于存储 Access `*.mdb` 文件、SQL Express `*.mdf` 文件、XML 文件或其他数据存储的文件夹。 |
| `App_GlobalResources` | 用于存储可从应用程序代码以编程方式访问的 `*.resx` 文件的文件夹。 |
| `App_LocalResources` | 用于存储绑定到特定页面的 `*.resx` 文件的文件夹。 |
| `App_Themes` | 包含定义 Web Forms 页面和控件外观的文件集合的文件夹。 |
| `App_WebReferences` | 用于存储代理类、架构以及与在应用程序中使用 Web 服务相关的其他文件的文件夹。 |
| `Bin` | 用于存储已编译的私有程序集（`*.dll` 文件）的文件夹。`Bin` 文件夹中的程序集由应用程序自动引用。 |



# ASP.NET 特殊子目录与页面类型继承链

## 添加已知子目录

如果您有兴趣将任何这些已知子文件夹添加到当前 Web 应用程序中，可以使用 **网站** `添加 ASP.NET 文件夹` 菜单选项显式执行此操作。然而，在许多情况下，当您自然地将相关文件插入到站点中时，IDE 会自动执行此操作。例如，向项目中插入一个新的类文件时，如果当前目录结构中不存在 `App_Code` 文件夹，则会自动添加该文件夹。

## 引用程序集

尽管网站模板确实会生成一个 `*.sln` 文件来将您的 `*.aspx` 文件加载到 IDE 中，但不再有相关的 `*.csproj` 文件。然而，ASP.NET Web 应用程序项目会在 `*.csproj` 中记录所有外部程序集。那么，在 ASP.NET 下，外部程序集记录在哪里呢？

如您所见，当您引用私有程序集时，Visual Studio 会自动在目录结构中创建一个 `\bin` 目录，以存储二进制文件的本地副本。当您的代码库使用这些代码库中的类型时，它们会按需自动加载。

如果您引用位于全局程序集缓存中的共享程序集，Visual Studio 会自动在当前 Web 解决方案中插入一个 `Web.config` 文件（如果当前不存在），并在 `<assemblies>` 元素中记录外部引用。例如，如果您再次激活 **网站** `添加引用` 菜单选项，并这次选择一个共享程序集（例如 `System.Security.dll`），您会发现您的 `Web.config` 文件已更新如下：

```
<assemblies>
  <add assembly="System.Security, Version=4.0.0.0,
       Culture=neutral, PublicKeyToken=B03F5F7F11D50A3A"/>
</assemblies>
```

如您所见，每个程序集都使用与通过 `Assembly.Load()` 方法进行动态加载所需相同的信息进行描述（参见第 15 章）。

## App_Code 文件夹的作用

`App_Code` 文件夹用于存储不直接绑定到特定网页（如代码隐藏文件）但需要编译以供网站使用的源代码文件。`App_Code` 文件夹中的代码将根据需要自动即时编译。此后，该程序集可供网站中的任何其他代码访问。因此，`App_Code` 文件夹与 `Bin` 文件夹非常相似，区别在于您可以存储源代码而不是编译后的代码。这种方法的主要好处是，您可以为 Web 应用程序定义自定义类型，而无需单独编译它们。

单个 `App_Code` 文件夹可以包含多种语言的代码文件。在运行时，适当的编译器会启动以生成相应的程序集。但是，如果您希望划分代码，可以定义多个子目录来存放任意数量的托管代码文件（`*.vb`、`*.cs` 等）。

例如，假设您向网站应用程序的根目录添加了一个 `App_Code` 文件夹，该文件夹包含两个子文件夹 `MyCSharpCode` 和 `MyVbNetCode`，其中包含特定于语言的文件。完成此操作后，您可以更新 `Web.config` 文件，使用嵌套在 `<configuration>` 元素中的 `<codeSubDirectories>` 元素来指定这些子目录，如下所示：

```
<compilation debug="true" strict="false" explicit="true">
  <codeSubDirectories>
    <add directoryName="MyCSharpCode" />
    <add directoryName="MyVbNetCode" />
  </codeSubDirectories>
</compilation>
```

**注意**：`App_Code` 目录也将用于包含非语言文件但仍有用的文件（`*.xsd` 文件、`*.wsdl` 文件等）。

除了 `Bin` 和 `App_Code` 之外，`App_Data` 和 `App_Themes` 文件夹是您应该熟悉的另外两个特殊子目录，这两个文件夹将在接下来的几章中详细介绍。

如有需要，请始终查阅 .NET Framework 4.6 SDK 文档，以获取有关其余 ASP.NET 子目录的完整详细信息。

## 页面类型的继承链

所有 .NET 网页最终都派生自 `System.Web.UI.Page`。与任何基类一样，此类型为所有派生类型提供了多态接口。然而，`Page` 类型并不是继承层次结构中的唯一成员。如果您使用 Visual Studio 对象浏览器定位 `System.Web.UI.Page` 类（位于 `System.Web.dll` 程序集中），您会发现 `Page` 是一种 `TemplateControl`，而 `TemplateControl` 是一种 `Control`，`Control` 是一种 `Object`（参见图 31-20）。

![9781484213339_Fig31-20.jpg](img/image02022.jpeg)

图 31-20. `Page` 的继承链

这些基类中的每一个都为每个 `*.aspx` 文件带来了大量功能。对于大多数项目，您将使用 `Page` 和 `Control` 父类中定义的成员。从 `System.Web.UI.TemplateControl` 类获得的功能仅在您构建自定义 Web 窗体控件或与渲染过程交互时才有意义。

第一个值得关注的父类是 `Page` 本身。在这里，您将找到许多属性，使您能够与各种 Web 基元（如应用程序和会话变量、HTTP 请求/响应支持等）进行交互。表 31-3 描述了一些（但绝不是全部）核心属性。

表 31-3. `Page` 类型的选择性属性

| 属性 | 含义 |
| --- | --- |
| `Application` | 允许您与可在整个网站中跨所有用户访问的数据进行交互 |
| `Cache` | 允许您与当前网站的缓存对象进行交互 |
| `ClientTarget` | 允许您根据请求浏览器指定此页面的渲染方式 |
| `IsPostBack` | 获取一个值，指示页面是响应客户端回发而加载，还是首次加载和访问 |
| `MasterPageFile` | 为当前页面建立母版页 |
| `Request` | 提供对当前 HTTP 请求的访问 |
| `Response` | 允许您与传出的 HTTP 响应进行交互 |
| `Server` | 提供对 `HttpServerUtility` 对象的访问，该对象包含各种服务器端辅助函数 |
| `Session` | 允许您与当前调用者的会话数据进行交互 |
| `Theme` | 获取或设置用于当前页面的主题名称 |
| `Trace` | 提供对 `TraceContext` 对象的访问，该对象允许您在调试会话期间记录自定义消息 |

## 与传入的 HTTP 请求交互

正如您在本章前面所看到的，Web 应用程序的基本流程始于客户端请求网页，可能填写用户信息，然后单击“提交按钮”将 HTML 表单数据回发到给定的网页进行处理。在大多数情况下，`form` 语句的起始标签指定了一个 `action` 属性和一个 `method` 属性，这些属性指示将接收各种 HTML 小部件中数据的 Web 服务器上的文件，以及发送此数据的方法（`GET` 或 `POST`）。

```
<form name="defaultPage" id="defaultPage"
      action="http://localhost/Cars/ClassicAspPage.asp" method="GET">
...
</form>
```

所有 ASP.NET 页面都支持 `System.Web.UI.Page.Request` 属性，该属性提供对 `HttpRequest` 类类型实例的访问（参见表 31-4 以了解此类的一些常见成员）。

表 31-4. `HttpRequest` 类的成员

| 成员 | 含义 |
| --- | --- |
| `ApplicationPath` | 获取 ASP. |



# 服务器上 .NET 应用程序的虚拟应用程序根路径

| 属性 | 说明 |
|------|------|
| `Browser` | 提供有关客户端浏览器功能的信息 |
| `Cookies` | 获取客户端浏览器发送的 Cookie 集合 |
| `FilePath` | 指示当前请求的虚拟路径 |
| `Form` | 获取 HTTP 表单变量集合 |
| `Headers` | 获取 HTTP 标头集合 |
| `HttpMethod` | 指示客户端使用的 HTTP 数据传输方法（`GET`、`POST`） |
| `IsSecureConnection` | 指示 HTTP 连接是否安全（即 `HTTPS`） |
| `QueryString` | 获取 HTTP 查询字符串变量集合 |
| `RawUrl` | 获取当前请求的原始 URL |
| `RequestType` | 指示客户端使用的 HTTP 数据传输方法（`GET`、`POST`） |
| `ServerVariables` | 获取 Web 服务器变量集合 |
| `UserHostAddress` | 获取远程客户端的 IP 主机地址 |
| `UserHostName` | 获取远程客户端的 DNS 名称 |

除了这些属性之外，`HttpRequest` 类型还包含许多有用的方法，包括以下内容：

- `MapPath()`：将请求 URL 中的虚拟路径映射到当前请求的服务器物理路径。
- `SaveAs`：将当前 HTTP 请求的详细信息保存到 Web 服务器上的一个文件中，这对调试目的很有帮助。
- `ValidateInput()`：如果通过 `Page` 指令的 `Validate` 属性启用了验证功能，则可以调用此方法，根据预定义的潜在危险输入数据列表检查所有用户输入数据（包括 Cookie 数据）。

## 获取浏览器统计信息

`HttpRequest` 类型第一个有趣的方面是 `Browser` 属性，它提供了对底层 `HttpBrowserCapabilities` 对象的访问。而 `HttpBrowserCapabilities` 又公开了许多成员，允许你以编程方式调查有关发送传入 HTTP 请求的浏览器的统计信息。

通过选择“文件”![image](img/image01665.jpeg)“新建网站”菜单选项，创建一个新的 ASP.NET 空网站（命名为 `FunWithPageMembers`）。你将看到一个类似于图 31-21 的屏幕。

![9781484213339_Fig31-21.jpg](img/image02023.jpeg)

图 31-21. 创建一个新的空白网站

请注意，在图 31-21 中，你可以选择新网站的位置。如果选择“文件系统”，你的内容文件将放置在本地目录中，页面将通过 IIS Express 提供服务。如果选择 FTP 或 HTTP，你的网站将托管在由 IIS 维护的新虚拟目录中。对于此示例，选择哪个选项无关紧要，但为简单起见，我建议选择“文件系统”选项。

如果你选择的目录中已存在一个网站（或任何文件），系统将通过图 31-22 中显示的对话框提示你输入新名称（这将创建一个新目录）。

![9781484213339_Fig31-22.jpg](img/image02024.jpeg)

图 31-22. 指定新的空白网站的名称

设置好网站后，使用“网站”![image](img/image01665.jpeg)“添加新项”菜单选项，将一个新的 Web Forms 文件插入到你的项目中。在左侧窗格中选择“Visual C#”，并将文件命名为 `Default.aspx`。你的第一个任务是构建一个用户界面，允许用户单击一个 `Button` Web 控件（命名为 `btnGetBrowserStats`）来查看有关调用浏览器的各种统计信息。这些统计信息将动态生成并附加到一个 `Label` 类型（命名为 `lblOutput`）上。将这两个控件添加到 Web 页面设计器中你喜欢的任何位置。接下来，通过在源视图中添加 `OnClick` 属性并命名方法为 `btnGetBrowserStats` 来处理按钮的 `Click` 事件。

你的标记应如下所示：

```
<strong style="font-weight: 700">基本请求/响应信息<br /> <br /> <asp:Button ID="btnGetBrowserStats" runat="server" OnClick="btnGetBrowserStats_Click" Text="获取统计信息" /> <br /> <br /> <asp:Label ID="lblOutput" runat="server"></asp:Label> </strong>
```

在 Web Forms 页面的代码隐藏文件中，按如下所示实现处理程序（注意使用了字符串插值，你在本书前面已经学过）：

```
protected void btnGetBrowserStats_Click(object sender, EventArgs e) {
  string theInfo = "";
  theInfo += $"<li>客户端是 AOL 吗？{Request.Browser.AOL}</li>";
  theInfo += $"<li>客户端支持 ActiveX 吗？{Request.Browser.ActiveXControls}</li>";
  theInfo += $"<li>客户端是 Beta 版吗？{Request.Browser.Beta}</li>";
  theInfo += $"<li>客户端支持 Java Applet 吗？{Request.Browser.JavaApplets}</li>";
  theInfo += $"<li>客户端支持 Cookie 吗？{Request.Browser.Cookies}</li>";
  theInfo += $"<li>客户端支持 VBScript 吗？{Request.Browser.VBScript}</li>";
  lblOutput.Text = theInfo;
}
```

这里你正在测试许多浏览器功能。正如你所料，发现浏览器对 ActiveX 控件、Java Applet 和客户端 VBScript 代码的支持非常有用。如果调用浏览器不支持给定的 Web 技术，你的 `*.aspx` 页面将能够采取替代操作方案。

## 访问传入的表单数据

`HttpRequest` 类型的其他方面是 `Form` 和 `QueryString` 属性。这两个属性允许你使用名称/值对检查传入的表单数据。虽然你可以使用 `HttpRequest.Form` 和 `HttpRequest.QueryString` 属性来访问 Web 服务器上客户端提供的表单数据，但 ASP.NET 提供了一种更优雅、面向对象的方法。鉴于 ASP.NET 为你提供了服务器端 Web 控件，你可以将 HTML UI 元素视为真正的对象。因此，无需像下面这样获取文本框中的值：

```
protected void btnGetFormData_Click(object sender, System.EventArgs e) {
  // 获取 ID 为 txtFirstName 的控件的值。
  string firstName = Request.Form("txtFirstName");
  // 在页面中使用此值...
}
```

你可以直接通过服务器端控件的 `Text` 属性来获取值，以便在程序中使用，如下所示：

```
protected void btnGetFormData_Click(object sender, System.EventArgs e) {
  // 获取 ID 为 txtFirstName 的控件的值。
  string firstName = txtFirstName.Text;
  // 在页面中使用此值...
}
```

为了演示这一点，向你的表单添加一个 `TextBox` 和一个 `Button`。将 `TextBox` 的 `Id` 设置为 `txtFirstName`，将 `Button` 的 `Id` 设置为 `btnGetFormData`。添加 `OnClick` 属性，并将其值设置为 `btnGetFormData_OnClick`，如下所示：

```
<br/>
<label>名字</label>
<asp:TextBox runat="server" Id="txtFirstName"/>
<asp:Button runat="server" Id="btnGetFormData"
    OnClick="btnGetFormData_Click" Text="获取名字"/>
```

按上述方式实现 `btnGetFormData_Click` 事件处理程序。运行应用程序，在 `TextBox` 中输入你的名字，然后单击“获取名字”按钮。你将看到 `Label` 中显示你输入的名字。

这种方法不仅符合面向对象的原则，而且你无需在获取值之前关心表单数据是如何提交的（`GET` 或 `POST`）。此外，直接使用控件更加类型安全，因为输入错误会在编译时而不是运行时被发现。当然，这并不是说你在 ASP.NET 中*永远*不需要使用 `Form` 或 `QueryString` 属性；而是说这种需求已经大大减少，并且通常是可选的。

## IsPostBack 属性

`Page` 的另一个非常重要的成员是 `IsPostBack` 属性。回想一下，“回发”指的是网页回发到 Web 服务器上的同一个 URL。



根据这一定义，需要理解的是：如果当前 HTTP 请求是由当前会话中的用户发送的，则 `IsPostBack` 属性将返回 `true`；如果这是用户首次与页面交互，则返回 `false`。通常，当你需要在用户首次访问某个页面时仅执行一段代码时，判断当前 HTTP 请求是否为回发最为有用。例如，你可能希望在用户首次访问 `*.aspx` 文件时填充一个 ADO.NET `DataSet`，并将该对象缓存起来供后续使用。当调用者再次访问该页面时，就可以避免不必要地访问数据库（当然，某些页面可能要求每次请求都更新 `DataSet`，但那是另一个问题了）。假设你的 `*.aspx` 文件已处理了页面的 `Load` 事件（本章稍后会详细描述），你可以通过编程方式测试回发条件，如下所示：

```
protected void Page_Load(object sender, EventArgs e)
{
  // 仅在用户首次访问此页面时填充数据
  if (!IsPostBack)
  {
    // 填充数据并缓存！
  }
  // 使用缓存的数据
}
```

## 与传出 HTTP 响应交互

现在你已经更好地理解了 `Page` 类型如何让你与传入的 HTTP 请求交互，下一步是了解如何与传出的 HTTP 响应交互。在 ASP.NET 中，`Page` 类的 `Response` 属性提供了对 `HttpResponse` 类型实例的访问。该类型定义了许多属性，允许你格式化发送回客户端浏览器的 HTTP 响应。表 31-5 列出了一些核心属性。

表 31-5。`HttpResponse` 类型的属性

| 属性 | 含义 |
| --- | --- |
| `Cache` | 返回网页的缓存语义（参见第 34 章） |
| `ContentEncoding` | 获取或设置输出流的 HTTP 字符集 |
| `ContentType` | 获取或设置输出流的 HTTP MIME 类型 |
| `Cookies` | 获取将返回给浏览器的 `HttpCookie` 集合 |
| `Output` | 启用向传出 HTTP 内容主体的文本输出 |
| `OutputStream` | 启用向传出 HTTP 内容主体的二进制输出 |
| `StatusCode` | 获取或设置返回给客户端的输出的 HTTP 状态码 |
| `StatusDescription` | 获取或设置返回给客户端的输出的 HTTP 状态字符串 |
| `SuppressContent` | 获取或设置一个值，指示是否将 HTTP 内容发送到客户端 |

此外，请考虑 `HttpResponse` 类型支持的部分方法列表，如表 31-6 所述。

表 31-6。`HttpResponse` 类型的方法

| 方法 | 含义 |
| --- | --- |
| `Clear()` | 清除缓冲区流中的所有标头和内容输出 |
| `End()` | 将所有当前缓冲的输出发送到客户端，然后关闭套接字连接 |
| `Flush()` | 将所有当前缓冲的输出发送到客户端 |
| `Redirect()` | 将客户端重定向到新的 URL |
| `Write()` | 将值写入 HTTP 输出内容流 |
| `WriteFile()` | 将文件直接写入 HTTP 内容输出流 |

## 发出 HTML 内容

`HttpResponse` 类型最广为人知的方面可能是能够将内容直接写入 HTTP 输出流。`HttpResponse.Write()` 方法允许你传入任何 HTML 标签和/或文本字面量。`HttpResponse.WriteFile()` 方法则更进一步，你可以指定 Web 服务器上某个物理文件的名称，其内容将被渲染到输出流中（这对于快速发出现有 `*.htm` 文件的内容非常有用）。

为了说明这一点，在你的当前 `*.aspx` 文件中添加另一个 `Button`，如下所示：

```
<br/>
<asp:Button runat="server" Id="btnHttpResponse"
    OnClick="btnHttpResponse_Click" Text="获取名字"/>
```

现在实现服务器端的 `Click` 事件处理程序，如下所示：

```
protected void btnHttpResponse_Click(object sender, EventArgs e)
{
  Response.Write("<b>我的名字是：</b><br>");
  Response.Write(this.ToString());
}
```

这个辅助函数（你可以假设它由某个服务器端事件处理程序调用）的作用非常简单。再次强调，虽然你始终可以采用这种传统方法，使用 `Write()` 方法渲染 HTML 标签和内容，但在 ASP.NET 中，这种方法远不如在经典 ASP 中常见。原因（再次）在于服务器端 Web 控件的出现。因此，如果你想向浏览器渲染一块文本数据，只需将一个字符串赋值给 `Label` 控件的 `Text` 属性即可。

## 重定向用户

`HttpResponse` 类型的另一个方面是能够将用户重定向到新的 URL，如下所示：

```
protected void btnWasteTime_Click(object sender, EventArgs e)
{
  Response.Redirect("http://www.facebook.com");
}
```

如果此事件处理程序通过客户端回发被调用，用户将自动重定向到指定的 URL。

![Image](img/image01664.jpeg) **注意** `HttpResponse.Redirect()` 方法总是需要往返到客户端浏览器。如果你只想将控制权转移到同一虚拟目录中的某个 `*.aspx` 文件，那么通过继承的 `Server` 属性访问的 `HttpServerUtility.Transfer()` 方法效率更高。

关于 `System.Web.UI.Page` 功能的研究就到此为止。你将在下一章中考察 `System.Web.UI.Control` 基类的作用。接下来，让我们探讨 `Page` 派生对象的生命周期。

![Image](img/image01664.jpeg) **源代码** FunWithPageMembers 网站包含在 `第 31 章` 子目录中。

## ASP.NET 网页的生命周期

每个 Web Forms 页面都有一个固定的生命周期。当 ASP.NET 运行时收到对某个 `*.aspx` 文件的传入请求时，相关的 `System.Web.UI.Page` 派生类型会使用该类型的默认构造函数在内存中分配。此后，框架会自动触发一系列事件。默认情况下，`Load` 事件会被自动处理，你可以在其中添加自定义代码。

```
public partial class _Default : System.Web.UI.Page
{
  protected void Page_Load(object sender, EventArgs e)
  {
    Response.Write("Load 事件已触发！");
  }
}
```

除了 `Load` 事件之外，给定的 `Page` 还能够拦截表 31-7 中的任何核心事件，这些事件按它们被触发的顺序列出（有关页面生命周期中可能触发的所有事件的详细信息，请参阅 .NET Framework 4.6 SDK 文档）。

表 31-7。`Page` 类型的选择性事件

| 事件 | 含义 |
| --- | --- |
| `PreInit` | 框架使用此事件来分配所有 Web 控件、应用主题、建立母版页以及设置用户配置文件。你可以拦截此事件来自定义该过程。 |
| `Init` | 框架使用此事件，通过回发或视图状态数据将 Web 控件的属性设置为其先前的值。 |
| `Load` | 当此事件触发时，页面及其控件已完全初始化，并且它们先前的值已恢复。此时，可以安全地与每个 Web 控件进行交互。 |
| *“触发回发的事件”* | 当然，没有名为此的事件。此“事件”仅指导致浏览器向 Web 服务器执行回发的任何事件（例如 `Button` 点击）。 |
| `PreRender` | 所有控件数据绑定和 UI 配置已完成，控件已准备好将其数据渲染到出站 HTTP 响应中。 |



| | `Unload` | 页面及其控件已完成渲染过程，页面对象即将被销毁。此时，与传出 HTTP 响应进行交互将导致运行时错误。不过，你可以捕获此事件来执行任何页面级别的清理工作（关闭文件或数据库连接、执行任何形式的日志记录活动、释放对象等）。 | 当 C# 程序员需要处理 `Load` 之外的事件时，你可能会惊讶地发现 IDE 并不支持这样做！相反，你必须在代码文件中手动编写一个方法，其名称格式为 `Page_ 事件名称`。例如，以下是处理 `Unload` 事件的方法：

```csharp
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        Response.Write("Load 事件已触发！");
    }

    protected void Page_Unload(object sender, EventArgs e)
    {
        // 此时无法再向 HTTP 响应发送数据，
        // 因此我们将写入本地文件。
        System.IO.File.WriteAllText(@"C:\MyLog.txt", "页面正在卸载！");
    }
}
```

![Image](img/image01664.jpeg) **注意** `Page` 类型的每个事件都与 `System.EventHandler` 委托协同工作；因此，处理这些事件的子例程始终将 `Object` 作为第一个参数，将 `EventArgs` 作为第二个参数。

## AutoEventWireup 属性的作用

当你想要处理页面的事件时，需要使用适当的事件处理程序更新你的 `<script>` 块或代码隐藏文件。但是，如果你检查 `<%@Page%>` 指令，你会注意到一个名为 `AutoEventWireUp` 的特定属性，默认情况下，该属性设置为 `true`。

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeFile="Default.aspx.cs" Inherits="_Default" %>
```

使用此默认行为，如果你输入了命名正确的方法，每个页面级别的事件处理程序将自动被处理。但是，如果你通过将此属性设置为 `false` 来禁用 `AutoPageWireUp`，如下所示：

```aspx
<%@ Page Language="C#" AutoEventWireup="false"
    CodeFile="Default.aspx.cs" Inherits="_Default" %>
```

则页面级别的事件将不再被捕获。顾名思义，此属性（启用时）将在本章前面描述的自动生成的部分类中生成必要的事件连接。即使你禁用了 `AutoEventWireup`，你仍然可以通过使用 C# 事件处理逻辑来处理页面级别的事件，如下所示：

```csharp
public _Default()
{
    // 显式挂钩到 Load 和 Unload 事件。
    this.Load += Page_Load;
    this.Unload += Page_Unload;
}
```

正如你可能猜到的，你通常会保持 `AutoEventWireup` 为启用状态。

## Error 事件

在页面生命周期中可能发生的另一个事件是 `Error`。如果 `Page` 派生类型上的方法触发了未显式处理的异常，则会触发此事件。假设你已经处理了页面上某个 `Button` 的 `Click` 事件，并且在事件处理程序（名为 `btnGetFile_Click`）中，你尝试将本地文件的内容写入 HTTP 响应。

同时假设你*未能*通过标准的结构化异常处理来测试该文件是否存在。如果你在默认构造函数中设置了页面的 `Error` 事件，那么在最终用户看到难看的错误之前，你还有最后一次机会来处理此页面上的问题。请考虑以下代码：

```csharp
public partial class _Default : System.Web.UI.Page
{
    void Page_Error(object sender, EventArgs e)
    {
        Response.Clear();
        Response.Write("很抱歉...我找不到所需的文件。<br>");
        Response.Write($"错误信息为：<b>{ Server.GetLastError().Message }</b>");
        Server.ClearError();
    }

    protected void Page_Load(object sender, EventArgs e)
    {
        Response.Write("Load 事件已触发！<br>");
    }

    protected void Page_Unload(object sender, EventArgs e)
    {
        // 此时无法再向 HTTP 响应发送数据，
        // 因此我们将写入本地文件。
        System.IO.File.WriteAllText(@"C:\MyLog.txt", "页面正在卸载！");
    }

    protected void btnPostback_Click(object sender, EventArgs e)
    {
        // 这里什么也不做。这只是为了确保
        // 页面回发。
    }

    protected void btnTriggerError_Click(object sender, EventArgs e)
    {
        System.IO.File.ReadAllText(@"C:\IDontExist.txt");
    }
}
```

请注意，你的 `Error` 事件处理程序首先清除 HTTP 响应中当前的所有内容，并发出一个通用错误消息。如果你想访问特定的 `System.Exception` 对象，可以通过继承的 `Server` 属性公开的 `HttpServerUtility.GetLastError()` 方法来实现。

```csharp
Exception e = Server.GetLastError();
```

最后，请注意，在退出此通用错误处理程序之前，你通过 `Server` 属性显式调用了 `HttpServerUtility.ClearError()` 方法。这是必需的，因为它通知运行时你已经处理了当前的问题，并且不需要进一步处理。如果你忘记这样做，最终用户将看到运行时的错误页面。

至此，你应该对 ASP.NET `Page` 类型的组成充满信心。有了这样的基础，你可以将注意力转向 Web Forms 控件、主题和母版页的作用，这些都是剩余章节的主题。然而，为了结束本章，让我们检查一下 `Web.config` 文件的作用。

![Image](img/image01664.jpeg) **源代码** PageLifeCycle 网站包含在 `Chapter 31` 子目录中。

## Web.config 文件的作用

默认情况下，所有使用 Visual Studio 创建的 C# Web Forms 应用程序都会自动提供一个 `Web.config` 文件。但是，如果你需要手动将 `Web.config` 文件插入到你的网站中（例如，当你使用单页面模型并且尚未创建 Web 解决方案时），你可以使用“网站”![image](img/image01665.jpeg)“添加新项”菜单选项来执行此操作。无论哪种情况，在 `Web.config` 文件的范围内，你都可以添加设置来控制你的 Web 应用程序在运行时的行为方式。

在你检查 .NET 程序集时（在第 14 章中），你了解到客户端应用程序可以利用基于 XML 的配置文件来指示 CLR 应如何处理绑定请求、程序集探测和其他运行时细节。这对于 Web Forms 应用程序同样适用，但有一个显著的区别：以 Web 为中心的配置文件始终命名为 `Web.config`（与 `*.exe` 配置文件不同，后者基于相关的客户端可执行文件命名）。

`Web.config` 文件的完整结构相当冗长。然而，表 31-8 概述了可以在 `Web.config` 文件中找到的一些更有趣的子元素。

表 31-8. `Web.config` 文件的部分元素

| 元素 | 含义 |
| --- | --- |
| `<appSettings>` | 此元素用于建立自定义的名称/值对，可以使用 `ConfigurationManager` 类型在内存中编程读取，以供页面使用。 |
| `<authentication>` | 此安全相关元素用于定义此 Web 应用程序的身份验证模式。 |
| `<authorization>` | 这是另一个以安全为中心的元素，用于定义哪些用户可以访问 Web 服务器上的哪些资源。 |
| `<connectionStrings>` | 此元素用于保存此网站中使用的外部连接字符串。 |
| `<customErrors>` | 此元素用于告诉运行时确切地如何显示 Web 应用程序运行期间发生的错误。 |



| | `<globalization>` | 此元素用于配置此 Web 应用程序的全球化设置。 |
| | `<namespaces>` | 此元素记录了所有命名空间，如果你的 Web 应用程序已使用新的 `aspnet_compiler.exe` 命令行工具预编译，则需要包含这些命名空间。 |
| | `<sessionState>` | 此元素用于控制 .NET 运行时存储会话状态数据的方式和位置。 |
| | `<trace>` | 此元素用于启用（或禁用）此 Web 应用程序的跟踪支持。 |

一个 `Web.config` 文件可能包含除表 31-8 所示集合之外的更多子元素。其中绝大多数与安全相关，其余元素仅在高级 ASP.NET 场景中才有用，例如创建自定义 HTTP 标头或自定义 HTTP 模块（此处未涵盖的主题）。

## ASP.NET 网站管理工具

虽然你始终可以直接使用 Visual Studio 自由修改 `Web.config` 文件的内容，但 Web Forms 项目可以利用一个方便的基于 Web 的编辑器，该编辑器允许你以图形方式编辑项目 `Web.config` 文件中的众多元素和属性。要启动此工具，请激活“网站”![image](img/image01665.jpeg)“ASP.NET 配置”菜单选项。

如果你单击页面顶部的选项卡，很快就会注意到此工具的大部分功能用于为你的网站建立安全设置。但是，此工具还可以让你向 `<appSettings>` 元素添加设置、定义调试和跟踪设置，以及建立默认错误页面。

你将在必要时看到此工具的更多实际应用；但请注意，此实用程序*不会*允许你向 `Web.config` 文件添加所有可能的设置。很多时候，你肯定需要使用自己选择的文本编辑器手动更新此文件。

## 总结

构建 Web 应用程序需要与构建传统桌面应用程序不同的思维方式。在本章中，你首先快速而轻松地回顾了一些核心 Web 主题，包括 HTML、HTTP、客户端脚本的作用以及使用经典 ASP 的服务器端脚本。本章的大部分内容用于研究 ASP.NET 页面的架构。如你所见，项目中的每个 `*.aspx` 文件都有一个关联的、派生自 `System.Web.UI.Page` 的类。通过这种面向对象的方法，ASP.NET 允许你构建更具可重用性和面向对象意识的系统。

在研究了页面继承链的一些核心功能之后，本章接着讨论了你的页面最终如何被编译成一个有效的 .NET 程序集。最后，你通过探索 `Web.config` 文件的作用并概述了 ASP.NET 网站管理工具来结束本章。

# 第 32 章

![image](img/image01666.jpeg)

# ASP.NET Web 控件、母版页和主题

上一章重点介绍了 Web Forms 页面的一般构成以及 `Page` 类的作用。本章将深入探讨构成页面用户界面的 *Web 控件*的细节。在研究了 Web Forms 控件的整体性质之后，你将学习如何使用多个 UI 元素，包括验证控件和各种数据绑定技术。

本章的大部分内容将研究*母版页*的作用，并展示它们如何提供一种简化的方式来建立一个通用的 UI 框架，该框架将在你网站的各页面之间复制。与母版页主题密切相关的是使用站点导航控件（以及相关的 `*.sitemap` 文件），以便通过服务器端 XML 文件定义多页面网站的导航结构。

最后，你将了解 Web Forms 主题的作用。

从概念上讲，主题与级联样式表 (CSS) 的目的相同；但是，Web Forms 主题是在 Web 服务器上应用的（而不是在客户端浏览器内），因此可以访问服务器端资源。

## 理解 Web 控件的本质

Web Forms 的一个主要好处是能够使用 `System.Web.UI.WebControls` 命名空间中定义的类型来组装页面的用户界面。如你所见，这些控件（被称为*服务器控件*、*Web 控件*或 *Web Form 控件*）非常有用，因为它们会自动为请求的浏览器生成必要的 HTML，并公开一组可以在 Web 服务器上处理的事件。此外，由于每个 Web Forms 控件在 `System.Web.UI.WebControls` 命名空间中都有一个对应的类，因此可以以面向对象的方式对其进行操作。

当你使用 Visual Studio 属性窗口配置 Web 控件的属性时，你的编辑内容会以一系列名称/值对的形式记录在 `*.aspx` 文件中给定元素的开始控件标签中。因此，如果你向给定 `*.aspx` 文件的设计器添加一个新的 `TextBox`，并更改 `ID`、`BorderStyle`、`BorderWidth`、`BackColor` 和 `Text` 属性，则开始的 `<asp:TextBox>` 标签会相应地被修改（但是，请注意 `Text` 值会成为 `TextBox` 作用域的内部文本）。

```
<asp:TextBox ID="txtNameTextBox" runat="server" BackColor="#C0FFC0" 
     BorderStyle="Dotted" BorderWidth="3px">Enter Your Name</asp:TextBox>
```

鉴于 Web 控件的声明最终会成为 `System.Web.UI.WebControls` 命名空间中的一个成员变量（通过第 31 章中提到的动态编译周期），你可以在服务器端 `<script>` 块中，或者更常见地，通过页面的代码隐藏文件与该类型的成员进行交互。因此，如果你要向 `*.aspx` 文件添加一个新的 `Button` 控件，你可以处理 `Click` 事件并编写一个服务器端处理程序来更改 `TextBox` 的背景颜色，如下所示：

```
partial class _Default : System.Web.UI.Page {
  protected void btnChangeTextBoxColor_Click(object sender, EventArgs e)
  {
    // 在代码中更改文本框对象的颜色。
    this.txtNameTextBox.BackColor = System.Drawing.Color.DarkBlue;
  }
}
```

所有 Web Forms 控件最终都派生自一个名为 `System.Web.UI.WebControls.WebControl` 的公共基类。反过来，`WebControl` 派生自 `System.Web.UI.Control`（而 `Control` 派生自 `System.Object`）。`Control` 和 `WebControl` 各自定义了许多所有服务器端控件共有的属性。在你研究继承的功能之前，让我们先正式定义一下处理服务器端事件的含义。

## 理解服务器端事件处理

鉴于万维网的当前状态，无法避免浏览器/Web 服务器交互的基本性质。每当这两个实体通信时，总是存在一个底层的、无状态的 HTTP 请求-响应周期。虽然 Web Forms 服务器控件在很大程度上使你免受原始 HTTP 协议细节的影响，但请始终记住，将 Web 视为事件驱动的实体只是 .NET 平台提供的一场精彩的烟雾和镜子表演，它与基于 Windows 的桌面 GUI 框架（如 WPF）的事件驱动模型并不相同。

例如，尽管以 WPF 为中心的 `System.Windows.Controls` 命名空间和 Web Forms 的 `System.Web.UI.WebControls` 命名空间都定义了具有相同简单名称的类（`Button`、`TextBox`、`Label` 等），但它们并不公开相同的属性、方法或事件集。例如，当用户将光标移动到 Web Form `Button` 控件上时，无法处理服务器端的 `MouseMove` 事件。

归根结底，给定的 Web Forms 控件将公开一组有限的事件，所有这些事件最终都会导致回发到 Web 服务器。



任何必要的客户端事件处理都需要您编写一些*客户端* JavaScript/VBScript 脚本代码，以供请求浏览器的脚本引擎处理。鉴于 Web Forms 主要是一种服务器端技术，我不会讨论编写客户端脚本的主题。  
![Image](img/image01664.jpeg)  
**注意**：使用 Visual Studio 处理给定 Web 控件的事件，其方式与处理 Windows GUI 控件的事件完全相同。只需从设计器中选择该控件，然后单击属性窗口上的闪电图标即可。

## AutoPostBack 属性

同样值得指出的是，许多 Web Forms 控件都支持一个名为`AutoPostBack`的属性（最值得注意的是`CheckBox`、`RadioButton`和`TextBox`控件，以及任何派生自抽象`ListControl`类型的控件）。默认情况下，此属性设置为`false`，这会禁用立即回发到服务器的功能（即使您确实在代码隐藏文件中挂接了事件）。在大多数情况下，这正是您所需的行为，因为像复选框这样的 UI 元素通常不需要回发功能。换句话说，您不希望用户在选中或取消选中复选框后立即回发到服务器，因为页面对象可以在更自然的`Button Click`事件处理程序中获取该控件的状态。

然而，如果您希望这些控件中的任何一个立即回发到服务器端事件处理程序，只需将`AutoPostBack`的值设置为`true`即可。如果您希望一个控件的状态自动填充同一页面上另一个控件中的另一个值，此技术会很有帮助。为了说明，假设您有一个包含单个`TextBox`（名为`txtAutoPostback`）和单个`ListBox`控件（名为`lstTextBoxData`）的网页。以下是相关的标记：

```
<form id="form1" runat="server">
  <asp:TextBox ID="txtAutoPostback" runat="server"></asp:TextBox>
  <br/>
  <asp:ListBox ID="lstTextBoxData" runat="server"></asp:ListBox>
</form>
```

现在，如果您处理`TextBox`的`TextChanged`事件，服务器端事件处理程序可以尝试用`TextBox`中的当前值填充`ListBox`，如下所示：

```
partial class _Default : System.Web.UI.Page {
  protected void txtAutoPostback_TextChanged(object sender, EventArgs e)
  {
    lstTextBoxData.Items.Add(txtAutoPostback.Text);
  }
}
```

如果您按原样运行应用程序，您会发现当您在`TextBox`中键入时，什么也不会发生。

此外，如果您在`TextBox`中键入并跳转到下一个控件，什么也不会发生。原因是`TextBox`的`AutoPostBack`属性默认设置为`false`。但是，如果您将此属性设置为`true`，如下所示：

```
<asp:TextBox ID="txtAutoPostback" runat="server"
             AutoPostBack="true" ... >
</asp:TextBox>
```

您会发现，当您从`TextBox`跳开（或按 Enter 键）时，`ListBox`会自动填充`TextBox`中的当前值。可以肯定的是，除了需要根据一个控件的值填充另一个控件的项之外，您通常不需要更改控件`AutoPostBack`属性的状态（即使如此，有时这也可以完全在客户端脚本中完成，从而完全消除服务器交互的需要）。

## Control 和 WebControl 基类

`System.Web.UI.Control`基类定义了各种属性、方法和事件，这些提供了与 Web 控件的核心（通常是非 GUI）方面进行交互的能力。表 32-1 记录了一些（但不是全部）感兴趣的成员。

表 32-1. `System.Web.UI.Control`的选定成员

| 成员 | 含义 |
| --- | --- |
| `Controls` | 此属性获取一个`ControlCollection`对象，该对象表示当前控件内的子控件。 |
| `DataBind()` | 此方法将数据源绑定到被调用的服务器控件及其所有子控件。 |
| `EnableTheming` | 此属性确定控件是否支持主题功能（默认为`true`）。 |
| `HasControls()` | 此方法确定服务器控件是否包含任何子控件。 |
| `ID` | 此属性获取或设置分配给服务器控件的编程标识符。 |
| `Page` | 此属性获取对包含服务器控件的`Page`实例的引用。 |
| `Parent` | 此属性获取对页面控件层次结构中服务器控件的父控件的引用。 |
| `SkinID` | 此属性获取或设置要应用于控件的`skin`，这允许您使用服务器端资源设置外观。 |
| `Visible` | 此属性获取或设置一个值，该值指示服务器控件是否作为页面上的 UI 元素呈现。 |

### 枚举包含的控件

您将检查的`System.Web.UI.Control`的第一个方面是，所有 Web 控件（包括`Page`本身）都继承了一个自定义控件集合（通过`Controls`属性访问）。与 Windows Forms 应用程序非常相似，`Controls`属性提供了对`WebControl`派生类型的强类型集合的访问。与任何 .NET 集合一样，您可以在运行时动态添加、插入和删除项。

虽然从技术上讲，可以直接将 Web 控件添加到`Page`派生类型中，但使用`Panel`控件更简单（也更健壮）。`Panel`类表示一个控件容器，该容器可能对最终用户可见，也可能不可见（基于其`Visible`和`BorderStyle`属性的值）。

为了说明，创建一个名为`DynamicCtrls`的新空网站，并向您的项目添加一个新的 Web Forms。使用 Visual Studio 页面设计器，添加一个`Panel`控件（名为`myPanel`），其中包含一个`TextBox`、`Button`和`HyperLink`控件，名称自定（请注意，设计器要求您在`Panel`类型的 UI 内拖动内部项）。接下来，在`Panel`范围之外放置一个`Label`控件（名为`lblControlInfo`）以保存呈现的输出。以下是一种可能的 HTML 描述：

```
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
  <title>Dynamic Control Test</title>
</head>
<body>
  <form id="form1" runat="server">
    <div>
    <hr />
    <h1>Dynamic Controls</h1>
    <asp:Label ID="lblTextBoxText" runat="server"></asp:Label>
    <hr />
    </div>
      <!-- The Panel has three contained controls -->
      <asp:Panel ID="myPanel" runat="server" Width="200px"
           BorderColor="Black" BorderStyle="Solid" >
        <asp:TextBox ID="TextBox1" runat="server"></asp:TextBox><br/>
        <asp:Button ID="Button1" runat="server" Text="Button"/><br/>
        <asp:HyperLink ID="HyperLink1" runat="server">HyperLink
        </asp:HyperLink>
        </asp:Panel>
      <br />
      <br />
      <asp:Label ID="lblControlInfo" runat="server"></asp:Label>
  </form>
</body>
</html>
```

使用此标记，您的页面设计器将类似于图 32-1。

![9781484213339_Fig32-01.jpg](img/image02025.jpeg)

图 32-1. 动态控件网页的 UI

假设在`Page_Load()`事件中，您想要获取有关`Panel`中包含的控件的详细信息，并将此信息分配给`Label`控件（名为`lblControlInfo`）。考虑以下 C# 代码：

```
public partial class _Default : System.Web.UI.Page {
  protected void Page_Load(object sender, System.EventArgs e)
  {
    ListControlsInPanel();
  }

  private void ListControlsInPanel()
  {
    var theInfo = "";
    theInfo = $"<b>Does the panel have controls? {myPanel.HasControls()} </b><br/>";
    // Get all controls in the panel.
    foreach (Control c in myPanel.Controls)
    {
      if (!object.
```


```csharp
ReferenceEquals(c.GetType(), typeof(System.Web.UI.LiteralControl)))
{
    theInfo += "***************************<br/>";
    theInfo += $"控件名称？ {c} <br/>";
    theInfo += $"ID？ {c.ID} <br>";
    theInfo += $"控件可见？ {c.Visible} <br/>";
    theInfo += $"视图状态？ {c.EnableViewState} <br/>";
}
lblControlInfo.Text = theInfo;
```

在这里，你遍历 `Panel` 上维护的每个 `WebControl`，并执行检查以查看当前类型是否为 `System.Web.UI.LiteralControl` 类型，如果是，则跳过它。此类用于表示字面 HTML 标签和内容（例如 `<br>`、文本字面量等）。如果不进行此健全性检查，你可能会惊讶地发现 `Panel` 范围内有更多控件（考虑到之前看到的 `*.aspx` 声明）。假设该控件不是字面 HTML 内容，那么你将打印出关于该控件的一些统计数据。图 32-2 显示了输出结果。

![9781484213339_Fig32-02.jpg](img/image02026.jpeg)

图 32-2. 在运行时枚举控件

## 动态添加和移除控件

现在，如果你想在运行时修改 `Panel` 的内容，该怎么办？让我们更新当前页面，以支持一个额外的 `Button`（名为 `btnAddWidgets`），它动态地向 `Panel` 添加三个新的 `TextBox` 控件，以及另一个 `Button`（名为 `btnClearPanel`），它清除 `Panel` 控件中的所有控件。每个按钮的 `Click` 事件处理程序如下所示：

```csharp
protected void btnClearPanel_Click(object sender, System.EventArgs e)
{
    // 清除面板中的所有内容，然后重新列出项目。
    myPanel.Controls.Clear();
    ListControlsInPanel();
}

protected void btnAddWidgets_Click(object sender, System.EventArgs e)
{
    for (int i = 0; i < 3; i++)
    {
        // 分配一个 ID，以便稍后
        // 使用传入的表单数据获取
        // 文本值。
        TextBox t = new TextBox {ID = $"newTextBox{i}"};
        myPanel.Controls.Add(t);
        ListControlsInPanel();
    }
}
```

请注意，你为每个 `TextBox` 分配了唯一的 ID（例如 `newTextBox0`、`newTextBox1` 等）。如果运行页面，你应该能够向 `Panel` 控件添加新项目，并清除 `Panel` 中的所有内容。

## 与动态创建的控件交互

现在，如果你想获取这些动态生成的 `TextBox` 中的值，可以通过多种方式实现。首先，更新你的 UI，添加一个额外的 `Button`（名为 `btnGetTextData`）、一个名为 `lblTextBoxData` 的最终 `Label` 控件，并处理该 `Button` 的 `Click` 事件。

要访问动态创建的文本框中的数据，你有几个选项。一种方法是循环遍历传入的 HTML 表单数据（通过 `HttpRequest.Form` 访问）中包含的每个项目，并将文本信息连接到一个局部作用域的 `System.String`。遍历完集合后，将此字符串分配给新的 `Label` 控件的 `Text` 属性，如下所示：

```csharp
protected void btnGetTextData_Click(object sender, System.EventArgs e)
{
    string textBoxValues = "";
    for (int i = 0; i < Request.Form.Count; i++)
    {
        textBoxValues += $"<li>{ Request.Form[i]}</li><br/>";
    }
    lblTextBoxData.Text = textBoxValues;
}
```

当你运行应用程序时，你会发现你可以查看每个文本框的内容，包括一些相当长（且难以阅读）的字符串数据。此字符串包含页面上每个控件的*视图状态*。你将在第 33 章中了解视图状态的作用。

为了清理输出，你可以改为提取你唯一命名的项目（`newTextBox0`、`newTextBox1` 和 `newTextBox2`）的文本数据。请考虑以下更新：

```csharp
protected void btnGetTextData_Click(object sender, System.EventArgs e)
{
    // 按名称获取每个文本框。
    string lableData = $"<li>{Request.Form.Get("newTextBox0")}</li><br/>";
    lableData += $"<li>{Request.Form.Get("newTextBox1")}</li><br/>";
    lableData += $"<li>{Request.Form.Get("newTextBox2")}</li><br/>";
    lblTextBoxData.Text = lableData;
}
```

使用任何一种方法，你都会注意到，一旦请求被处理，文本框就会消失。同样，原因与 HTTP 的无状态特性有关。如果你想在回发之间维护这些动态创建的 `TextBox`，你需要使用 Web Forms 状态编程技术来持久化这些对象（同样，请参见第 33 章）。

![Image](img/image01664.jpeg) **源代码**  `DynamicCtrls` 网站包含在 `Chapter 32` 子目录中。

## WebControl 基类的功能

如你所见，`Control` 类型提供了许多非 GUI 相关的行为（控件集合、自动回发支持等）。另一方面，`WebControl` 基类为所有 Web 控件提供了一个图形化的多态接口，如表 32-2 所示。

表 32-2. `WebControl` 基类的精选属性

| 属性 | 含义 |
| --- | --- |
| `BackColor` | 获取或设置 Web 控件的背景颜色 |
| `BorderColor` | 获取或设置 Web 控件的边框颜色 |
| `BorderStyle` | 获取或设置 Web 控件的边框样式 |
| `BorderWidth` | 获取或设置 Web 控件的边框宽度 |
| `Enabled` | 获取或设置一个值，指示是否启用 Web 控件 |
| `CssClass` | 允许你将级联样式表中定义的类分配给 Web 控件 |
| `Font` | 获取 Web 控件的字体信息 |
| `ForeColor` | 获取或设置 Web 控件的前景色（通常是文本的颜色） |
| `Height`, `Width` | 获取或设置 Web 控件的高度和宽度 |
| `TabIndex` | 获取或设置 Web 控件的 Tab 键索引 |
| `ToolTip` | 获取或设置当光标悬停在控件上时要显示的 Web 控件工具提示 |

这些属性几乎都是不言自明的，因此我们不会逐一深入探讨它们的使用，而是来看看一些 ASP.NET Web Forms 控件的实际应用。

## Web Forms 控件的主要类别

Web Forms 控件库可以分为几个大类，所有这些类别都可以在 Visual Studio 工具箱中查看（前提是你打开了 `*.aspx` 页面进行设计）（参见图 32-3）。

![9781484213339_Fig32-03.jpg](img/image02027.jpeg)

图 32-3. Web Forms 控件的类别

在工具箱的“标准”区域下，你会找到最常用的控件，包括 `Button`、`Label`、`TextBox` 和 `ListBox`。除了这些基本风格的 UI 元素外，“标准”区域还列出了更高级的 Web 控件，例如 `Calendar`、`Wizard` 和 `AdRotator`（参见图 32-4）。

![9781484213339_Fig32-04.jpg](img/image02028.jpeg)

图 32-4. 标准 Web Forms 控件

“数据”部分是一组用于数据绑定操作的控件，包括 Web Forms `Chart` 控件，它允许你渲染图形图表数据（饼图、折线图），通常是数据绑定操作的结果（参见图 32-5）。

![9781484213339_Fig32-05.jpg](img/image02029.jpeg)

图 32-5. 数据中心的 Web Forms 控件

Web Forms 验证控件（位于工具箱的“验证”区域）非常有趣，因为它们可以配置为发出客户端 JavaScript 代码块，以测试输入字段的有效数据。如果发生验证错误，用户将看到错误消息，并且在错误得到纠正之前，不允许回发到 Web 服务器。


# 工具箱的导航节点

工具箱的导航节点包含一组小型控件（`Menu`、`SiteMapPath` 和 `TreeView`），这些控件通常与 `*.sitemap` 文件配合使用。正如本章前面简要提到的，这些导航控件允许你使用 XML 描述来定义多页面网站的结构。

最独特的 Web Forms 控件集当属登录控件（参见图 32-6）。

![9781484213339_Fig32-06.jpg](img/image02030.jpeg)

图 32-6 安全 Web Forms 控件

这些控件可以极大地简化将基本安全功能（密码恢复、登录屏幕等）集成到 Web 应用程序中的过程。事实上，这些控件功能非常强大，如果你尚未拥有特定的安全数据库，它们甚至会动态创建一个专用数据库来存储凭据（保存在网站 `App_Data` 文件夹下）。

![Image](img/image01664.jpeg) **注意** Visual Studio 工具箱中显示的其余 Web 控件类别（如 WebParts、AJAX Extensions 和 Dynamic Data）适用于更专业的编程需求，此处不再赘述。

## 关于 `System.Web.UI.HtmlControls` 的简要说明

说实话，Web Forms 附带了两个不同的 Web 控件工具包。除了 Web Forms 控件（位于 `System.Web.UI.WebControls` 命名空间内），基类库还提供了 `System.Web.UI.HtmlControls` 控件库。

HTML 控件是一组类型，允许你在 Web Forms 页面上使用传统的 HTML 控件。然而，与简单的 HTML 标签不同，HTML 控件是面向对象的实体，可以配置为在服务器上运行，从而支持服务器端事件处理。与 Web Forms 控件不同，HTML 控件本质上非常简单，除了标准 HTML 标签（`HtmlButton`、`HtmlInputControl`、`HtmlTable` 等）之外，提供的功能很少。

如果你的团队在构建 HTML UI 的人员和 .NET 开发人员之间有明确分工，那么 HTML 控件会很有用。HTML 人员可以使用他们熟悉的标记标签，通过自己选择的 Web 编辑器进行工作，然后将 HTML 文件传递给开发团队。此时，开发人员可以将这些 HTML 控件配置为作为服务器控件运行（在 Visual Studio 中右键单击 HTML 小部件）。这将允许开发人员处理服务器端事件，并以编程方式操作 HTML 小部件。

HTML 控件提供了一个模仿标准 HTML 属性的公共接口。例如，要获取输入区域中的信息，你需要使用 `Value` 属性，而不是以 Web 控件为中心的 `Text` 属性。鉴于 HTML 控件的功能不如 Web Forms 控件丰富，本文不再赘述。

## Web 控件文档

在本书的剩余部分，你将有机会使用许多 Web Forms 控件；不过，你确实应该花点时间查阅 .NET Framework 4.6 SDK 文档中关于 `System.Web.UI.WebControls` 命名空间的内容。在这里，你将找到该命名空间中每个成员的解释和代码示例（参见图 32-7）。

![9781484213339_Fig32-07.jpg](img/image02031.jpeg)

图 32-7 所有 Web Forms 控件均在 .NET Framework 4.6 SDK 文档中有详细说明

## 构建 Web Forms Cars 网站

鉴于许多“简单”控件在外观和感觉上与 Windows GUI 对应控件非常相似，我将不再赘述基本小部件（`Button`、`Label`、`TextBox` 等）的细节。相反，让我们构建一个新网站，演示如何使用几个更独特的控件，以及 Web Forms 母版页模型和数据绑定引擎的各个方面。

具体来说，下一个示例将演示以下技术：

*   使用母版页
*   使用站点地图导航
*   使用 `GridView` 控件
*   使用 `Wizard` 控件

首先，创建一个名为 `AspNetCarsSite` 的空网站项目。请注意，你尚未创建新的完整 ASP.NET 网站项目，因为这会向项目中添加许多我们尚未研究过的入门文件。对于此项目，你将手动添加所需内容。

### 使用 Web Forms 母版页

许多网站在多个页面之间提供一致的外观和感觉（常见的菜单导航系统、通用的页眉和页脚内容、公司徽标等）。母版页本质上就是一个采用 `*.master` 文件扩展名的 Web Forms 页面。母版页本身无法从客户端浏览器查看（实际上，ASP.NET 运行时不会提供这种类型的 Web 内容）。相反，母版页定义了网站中所有页面（或页面子集）共享的通用 UI 布局。

此外，`*.master` 页面会定义各种内容占位符区域，这些区域建立了 UI 区域，其他 `*.aspx` 文件可以插入其中。正如你将看到的，将其内容插入母版文件的 `*.aspx` 文件在外观和感觉上与你之前研究的 `*.aspx` 文件略有不同。具体来说，这种类型的 `*.aspx` 文件被称为*内容页*。内容页是不定义 HTML `<form>` 元素的 `*.aspx` 文件（这是母版页的工作）。

然而，对于最终用户而言，请求是针对某个特定的 `*.aspx` 文件发出的。在 Web 服务器上，相关的 `*.master` 文件和任何相关的 `*.aspx` 内容页会被合并成一个统一的 HTML 页面声明。

为了演示母版页和内容页的使用，首先通过“网站”->“添加新项”菜单选项（图 32-8 显示了生成的对话框）向你的网站中插入一个新的母版页。

![9781484213339_Fig32-08.jpg](img/image02032.jpeg)

图 32-8 插入新的 `*.master` 文件

`MasterPage.master` 文件的初始标记如下所示：

```
<%@ Master Language="C#" AutoEventWireup="true" CodeFile="MasterPage.master.cs" Inherits="MasterPage" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
  <title></title>
  <asp:ContentPlaceHolder id="head" runat="server">
  </asp:ContentPlaceHolder>
</head>
<body>
  <form id="form1" runat="server">
    <div>
      <asp:ContentPlaceHolder id="ContentPlaceHolder1" runat="server">
      </asp:ContentPlaceHolder>
    </div>
  </form>
</body>
</html>
```

首先值得注意的是新的 `<%@Master%>` 指令。在很大程度上，该指令支持与第 31 章中描述的 `<%@Page%>` 指令相同的属性。与 `Page` 类型一样，母版页派生自特定的基类，在本例中为 `MasterPage`。如果你打开相关的代码文件，会发现以下类定义：

```
public partial class MasterPage : System.Web.UI.MasterPage
{
  protected void Page_Load(object sender, EventArgs e)
  {
  }
}
```

母版标记中的另一个关注点是 `<asp:ContentPlaceHolder>` 定义。母版页的这个区域代表了相关 `*.aspx` 内容文件的 UI 小部件可以插入的区域，而不是母版页本身定义的内容。

如果你确实打算在此区域内插入 `*.aspx` 文件，那么 `<asp:ContentPlaceHolder>` 和 `</asp:ContentPlaceHolder>` 标签内的内容通常保持为空。但是，你可以用各种 Web 控件填充此区域，这些控件作为默认 UI，在网站中某个给定的 `*.aspx` 文件未提供特定内容时使用。在本示例中，假设每个 `*.aspx` 文件都提供自己的内容。



站点中的`aspx`页面确实会提供自定义内容，因此您的`<asp:ContentPlaceHolder>`元素将为空。  
![Image](img/image01664.jpeg)  
**注意**：一个`*.master`页面可以根据需要定义任意数量的内容占位符。同样，单个`*.master`页面可以嵌套其他`*.master`页面。

您可以使用与构建`*.aspx`文件相同的 Visual Studio 设计器来构建`*.master`文件的通用 UI。对于此站点，您将添加一个描述性的`Label`（作为通用欢迎消息）、一个`AdRotator`控件（将随机显示两个图像文件之一）和一个`TreeView`控件（允许用户导航到站点的其他区域）。以下是我通过 IDE 设计母版页后的标记：

```html
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title> </title>
    <asp:ContentPlaceHolder id="head" runat="server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <form id="form1" runat="server">
    <div>
      <hr />
      <asp:Label ID="Label1" runat="server" Font-Size="XX-Large"
        Text="Welcome to the ASP.NET Cars Super Site!"></asp:Label>
      <asp:AdRotator ID="myAdRotator" runat="server"/>
      &nbsp;<br />
      <br />
      <asp:TreeView ID="navigationTree" runat="server">
      </asp:TreeView>
      <hr />
    </div>
    <div>
        <asp:ContentPlaceHolder id="ContentPlaceHolder1" runat="server">
        </asp:ContentPlaceHolder>
    </div>
    </form>
</body>
</html>
```

Figure 32-9 显示了当前母版页的设计时视图（请注意，您的`AdRotator`控件的显示区域暂时为空）。  
![9781484213339_Fig32-09.jpg](img/image02033.jpeg)  
Figure 32-9. `*.master`文件的共享 UI

您可以随意使用控件的内联编辑器并选择“自动套用格式”链接来增强`TreeView`控件的外观。同样，您也可以使用属性编辑器来美化其余控件的显示。当您对结果满意后，请继续下一节。

### 配置 TreeView 控件的站点导航逻辑

Web Forms 提供了几个用于处理站点导航的 Web 控件：`SiteMapPath`、`TreeView`和`Menu`。正如您所料，这些 Web 小部件可以通过多种方式进行配置。例如，每个控件都可以通过外部 XML 文件（或基于 XML 的`*.sitemap`文件）动态生成其节点，在代码中以编程方式生成节点，或者通过使用 Visual Studio 设计器的标记来生成节点。

您的导航系统将使用`*.sitemap`文件动态填充。这种方法的好处是，您可以在外部文件中定义网站的整体结构，然后将其动态绑定到`TreeView`（或`Menu`）控件。这样，如果网站导航结构发生变化，您只需修改`*.sitemap`文件并重新加载页面即可。首先，使用“网站”![image](img/image01665.jpeg) → “添加新项”菜单选项，将一个新的`Web.sitemap`文件插入到您的项目中，这将弹出 Figure 32-10 所示的对话框。  
![9781484213339_Fig32-10.jpg](img/image02034.jpeg)  
Figure 32-10. 插入一个新的`Web.sitemap`文件

如您所见，初始的`Web.sitemap`文件定义了一个包含两个子节点的顶级项，如下所示：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >
  <siteMapNode url="" title="" description="">
    <siteMapNode url="" title="" description="" />
    <siteMapNode url="" title="" description="" />
  </siteMapNode>
</siteMap>
```

如果您将此结构绑定到`Menu`控件，您会发现一个顶级项带有两个子项。因此，当您想要定义子项时，只需在现有`<siteMapNode>`的作用域内定义新的`<siteMapNode>`元素。

无论如何，目标是在`Web.sitemap`文件中使用各种`<siteMapNode>`元素来定义网站的整体结构。每个元素都可以定义`title`和`url`属性。`url`属性表示当用户单击某个菜单项（或`TreeView`的节点）时要导航到的`*.aspx`文件。您的站点地图将包含三个站点地图节点（位于顶级站点地图节点之下），如下所示：

*   *Home*: `Default.aspx`
*   *Build a Car*: `BuildCar.aspx`
*   *View Inventory*: `Inventory.aspx`

您将在后续章节中将这三个新的 Web Forms 页面添加到项目中。目前，您只需配置站点地图文件即可。

您的导航系统有一个单一的顶级`Welcome`项，带有三个子元素。因此，您可以按如下方式更新`Web.sitemap`文件，但请注意，每个`url`值必须是唯一的（否则，您将收到运行时错误）：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >
  <siteMapNode url="" title="Welcome!" description="">
    <siteMapNode url="~/Default.aspx" title="Home"
      description="The Home Page" />
    <siteMapNode url="~/BuildCar.aspx" title="Build a car"
      description="Create your dream car" />
    <siteMapNode url="~/Inventory.aspx" title="View Inventory"
      description="See what is in stock" />
    </siteMapNode>
</siteMap>
```

![Image](img/image01664.jpeg)  
**注意**：`url`属性中每个页面前的`~/`前缀是一种表示法，代表网站的根目录。

现在，尽管您可能认为，您并不是通过某个属性直接将`Web.sitemap`文件关联到`Menu`或`TreeView`控件。相反，包含将显示`Web.sitemap`文件的 UI 小部件的`*.master`或`*.aspx`文件必须包含一个`SiteMapDataSource`组件。当页面被请求时，该组件会自动将`Web.sitemap`文件加载到其对象模型中。然后，`Menu`和`TreeView`类型将其`DataSourceID`属性设置为指向`SiteMapDataSource`实例。

要向您的`*.master`文件添加一个新的`SiteMapDataSource`并自动设置`DataSourceID`属性，您可以使用 Visual Studio 设计器。激活`TreeView`控件的内联编辑器（即单击`TreeView`右上角的小箭头），展开“选择数据源”下拉列表，然后选择“新建数据源”，如 Figure 32-11 所示。  
![9781484213339_Fig32-11.jpg](img/image02035.jpeg)  
Figure 32-11. 添加一个新的`SiteMapDataSource`

在出现的对话框中，选择“站点地图”图标。这将设置`Menu`或`TreeView`控件的`DataSourceID`属性，并向您的页面添加一个新的`SiteMapDataSource`组件。这就是配置`TreeView`控件以导航到站点上其他页面所需的全部操作。如果您想在用户选择某个菜单项时执行额外的处理，可以通过处理`TreeView`控件上的`SelectedNodeChanged`事件来实现。本示例无需这样做，但请注意，您可以使用传入的事件参数来确定选择了哪个菜单项。

### 使用 SiteMapPath 类型建立面包屑导航

在继续介绍`AdRotator`控件之前，将一个`SiteMapPath`类型（位于工具箱的“导航”选项卡中）添加到您的`*.master`文件中。此小部件将根据菜单系统的当前选择自动调整其内容。正如您可能知道的，这可以为最终用户提供有用的视觉提示（正式来说，这种 UI 技术称为*面包屑导航*）。完成此示例后，您会注意到，当您选择“Welcome Build a Car”菜单项时，`SiteMapPath`小部件会自动相应地更新。



# 配置 AdRotator 控件

Web Forms 的 `AdRotator` 控件的作用是在浏览器的某个位置随机显示指定的图像。目前，`AdRotator` 显示的是一个空白占位符。只有将 `AdvertisementFile` 属性指向描述每个图像的源文件后，该控件才能发挥其作用。在本示例中，数据源将是一个名为 `Ads.xml` 的简单 XML 文件。

要将 XML 文件添加到网站，请转到“网站”菜单中的“添加新项”选项，然后选择“XML 文件”。将文件命名为 `Ads.xml`，并为要显示的每个图像指定一个唯一的 `<Ad>` 元素。每个 `<Ad>` 元素至少需要指定要显示的图像（`ImageUrl`）、选中图像后要导航到的 URL（`TargetUrl`）、鼠标悬停文本（`AlternateText`）以及广告的权重（`Impressions`）。

```
<Advertisements>
  <Ad>
    <ImageUrl>SlugBug.jpg</ImageUrl>
    <TargetUrl>http://www.Cars.com</TargetUrl>
    <AlternateText>您的新车？</AlternateText>
    <Impressions>80</Impressions>
  </Ad>
  <Ad>
    <ImageUrl>car.gif</ImageUrl>
    <TargetUrl>http://www.CarSuperSite.com</TargetUrl>
    <AlternateText>喜欢这辆车吗？</AlternateText>
    <Impressions>80</Impressions>
  </Ad>
</Advertisements>
```

这里，您指定了两个图像文件（`slugbug.jpg` 和 `car.gif`）。因此，您需要确保这些文件位于网站的根目录下（这些文件已包含在本书的代码下载中）。要将它们添加到当前项目，请选择“网站”菜单中的“添加现有项”选项。此时，您可以通过 `AdvertisementFile` 属性（在“属性”窗口中）将 XML 文件关联到 `AdRotator` 控件，如下所示：

```
<asp:AdRotator ID="myAdRotator" runat="server"
               AdvertisementFile="~/Ads.xml"/>
```

稍后，当您运行此应用程序并回发页面时，系统将随机显示两个图像文件之一。

# 定义默认内容页

现在您已经建立了母版页，可以开始设计各个 `*.aspx` 页面，这些页面将定义要合并到母版页的 `<asp:ContentPlaceHolder>` 标签中的 UI 内容。合并到母版页中的 `*.aspx` 文件称为*内容页*，它们与普通的独立 Web Forms 页面有几个关键区别。

简而言之，`*.master` 文件定义了最终 HTML 页面的 `<form>` 部分。因此，`*.aspx` 文件中现有的 `<form>` 区域需要替换为 `<asp:Content>` 作用域。虽然您可以手动更新初始 `*.aspx` 文件的标记，但也可以向项目中插入一个新的内容页。首先，删除现有的 `Default.aspx` 文件，然后在 `*.master` 文件的设计器界面上右键单击任意位置，选择“添加内容页”菜单选项（参见图 32-12）。

![9781484213339_Fig32-12.jpg](img/image02036.jpeg)

图 32-12. 向母版页添加新的内容页

这将生成一个新的 `*.aspx` 文件，其初始标记如下：

```
<%@ Page Language="C#" MasterPageFile="~/MasterPage.master"
         AutoEventWireup="true" CodeFile="Default.aspx.cs"
         Inherits="_Default" Title="" %>

<asp:Content ID="Content1"
  ContentPlaceHolderID="head" Runat="Server">
</asp:Content>
<asp:Content ID="Content2"
  ContentPlaceHolderID="ContentPlaceHolder1" Runat="Server">
</asp:Content>
```

首先，请注意 `<%@Page%>` 指令已更新，新增了一个 `MasterPageFile` 属性，该属性指向您的 `*.master` 文件。另外，请注意，这里没有 `<form>` 元素，而是有一个 `<asp:Content>` 作用域（当前为空），其 `ContentPlaceHolderID` 值与母版文件中的 `<asp:ContentPlaceHolder>` 组件相同。

基于这些关联，内容页知道在哪里插入其内容，而母版页的内容则以只读方式显示在内容页上。无需为您的 `Default.aspx` 内容区域构建复杂的 UI。在本示例中，只需添加一些提供基本站点说明的文本即可，如图 32-13 所示（另请注意，设计器中内容页的右上角有一个链接，可切换到相关的母版文件）。

![9781484213339_Fig32-13.jpg](img/image02037.jpeg)

图 32-13. 创作第一个内容页

现在，如果您运行项目，您会发现 `*.master` 和 `Default.aspx` 文件的 UI 内容已合并为单个 HTML 流。从图 32-14 可以看出，浏览器（或最终用户）甚至不知道母版页的存在（请注意，浏览器只是显示来自 `Default.aspx` 的 HTML）。此外，当您刷新页面（按 F5 键）时，您应该会看到 `AdRotator` 随机显示两个图像之一。

![9781484213339_Fig32-14.jpg](img/image02038.jpeg)

图 32-14. 运行时，母版页和内容页呈现为单个表单

# 设计库存内容页

要将 `Inventory.aspx` 内容页插入到当前项目中，请在 IDE 中打开 `*.master` 页面，选择“网站”菜单中的“添加内容页”，然后使用解决方案资源管理器将此文件重命名为 `Inventory.aspx`。库存内容页的作用是在 `GridView` 控件中显示 AutoLot 数据库的 `Inventory` 表的内容。但是，与上一章不同，此 `GridView` 将配置为使用一些内置的数据绑定支持以及来自第 30 章 的更新版 AutoLotDAL 程序集与 AutoLot 数据库进行交互。

虽然 Web Forms 的 `GridView` 控件能够在*标记中*表示连接字符串数据和 SQL `Select`、`Update` 和 `Delete` 语句（或存储过程），但首选方法是使用数据访问层 (DAL)。这促进了关注点分离，并将对数据存储的更改与前端代码隔离开来。

只需几个简单的属性和最少的代码（假设您已经构建了一个 DAL），您就可以配置 `GridView` 来自动选择、更新和删除底层数据存储中的记录。这大大简化了样板代码的数量，并通过 ASP.NET 4.5 中引入的 `SelectMethod`、`DeleteMethod` 和 `UpdateMethod` 属性（以及列表视图控件的其他功能）实现。

## 将 AutoLotDAL 和 Entity Framework 添加到 AspNetCarsSite

使用 Windows 资源管理器从第 31 章（或本章的下载目录）复制 `AutoLotDAL` 程序集。通过右键单击 `AspNetCarsSite` 项目中的引用节点，在“添加引用”对话框中单击“浏览”，然后导航并选择 `AutoLotDAL.dll`，来添加对 `AutoLotDAL` 程序集的引用。

接下来，通过右键单击项目并选择“管理解决方案的 NuGet 包”，将 Entity Framework 添加到 Web 项目。您还需要更新 `Web.config` 文件以添加连接字符串。对 `Web.config` 文件的更改将类似于以下内容（您的连接字符串可能因 SQL Server Express 的安装方式而异）：

```
  <connectionStrings>
    <add name="AutoLotConnection"
      connectionString="data source=.\SQLEXPRESS2014;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework"
      providerName="System.Data.SqlClient"/>
  </connectionStrings>
```

## 用数据填充 GridView

为了说明如何以声明方式使用 `GridView`，首先使用 `GridView` 控件更新 `Inventory.aspx` 内容页。[表 32-3](#part0048.




`xhtml#Tab3`列出了你将在接下来的几个章节中添加的属性以及每个属性的用途。表 32-3. 列表控件的选择属性

| 属性 | 含义 |
| --- | --- |
| `DataKeyNames` | 指定表的主键。 |
| `ItemType` | 为列表控件启用强类型。 |
| `SelectMethod` | 指示代码隐藏中用于填充表的方法。每次渲染列表控件时都会调用它。 |
| `DeleteMethod` | 指示用于从数据源中删除记录的方法。 |
| `UpdateMethod` | 指示当编辑操作回发到服务器时用于更新记录的方法。 |

你将从仅使用`ItemType`和`SelectMethod`属性开始（正如你在第 31 章中所做的那样）。将`GridView`声明（在第二个`<asp:Content>`元素中）更新为以下内容：

```
<asp:GridView ID="GridView2" runat="server" CellPadding="4" AutoGenerateColumns="False"
    ItemType="AutoLotDAL.Models.Inventory" SelectMethod="GetData"
    EmptyDataText="There are no data records to display." ForeColor="#333333"
    GridLines="None">
```

接下来，添加以下`Columns`条目（暂时不要在意`SortExpressions`）：

```
<Columns>
  <asp:BoundField DataField="CarID" HeaderText="CarID" ReadOnly="True"
     SortExpression="CarID" />
  <asp:BoundField DataField="Make" HeaderText="Make" SortExpression="Make" />
  <asp:BoundField DataField="Color" HeaderText="Color" SortExpression="Color" />
  <asp:BoundField DataField="PetName" HeaderText="PetName" SortExpression="PetName" />
</Columns>
```

确保结束的`GridView`标签位于结束的`Columns`标签之后：

```
</asp:GridView>
```

打开`Inventory.aspx.cs`并添加`GetData`方法。`GetData`方法不接受任何参数，并且需要返回一个`IEnumerable<Inventory>`。因为你已经创建了 DAL，这变得很简单。确保为`AutoLotDAL.Models`和`AutoLotDAL.Repos`添加`using`语句，并按如下方式更新`GetData`方法：

```
public IEnumerable<Inventory> GetData() => new InventoryRepo().GetAll();
```

此时，你可以运行你的 Web 程序。点击“View Inventory”菜单项并查看你的数据，如图 32-15 所示。（请注意，我使用内联设计器为我的`GridView`更新了独特的外观和感觉。）

![9781484213339_Fig32-15.jpg](img/image02039.jpeg)

图 32-15. 带有数据的 Inventory 页面

## 启用就地编辑

接下来的任务是启用`GridView`控件对就地激活的支持。你将首先使用`DataKeyNames`、`DeleteMethod`和`UpdateMethod`属性。将`GridView`声明标记更新为以下内容：

```
<asp:GridView ID="GridView2" runat="server" CellPadding="4" AutoGenerateColumns="False"
    DataKeyNames="CarID, Timestamp" ItemType="AutoLotDAL.Models.Inventory"
    SelectMethod="GetData" DeleteMethod="Delete" UpdateMethod="Update"
    EmptyDataText="There are no data records to display." ForeColor="#333333"
    GridLines="None">
```

`CarId`是主键，因此将其包含在`DataKeyNames`属性中是合理的。添加`Timestamp`字段作为`DataKeyName`，以便将其传递给`Update`和`Delete`方法。将以下`CommandField`条目添加到`Columns`条目中。这将在每一行中添加“Edit”和“Delete”链接。

更新后的标记如下所示：

```
<Columns>
  <asp:CommandField ShowDeleteButton="True" ShowEditButton="True" />
  <asp:BoundField DataField="CarID" HeaderText="CarID" ReadOnly="True"
     SortExpression="CarID" />
  <asp:BoundField DataField="Make" HeaderText="Make" SortExpression="Make" />
  <asp:BoundField DataField="Color" HeaderText="Color" SortExpression="Color" />
  <asp:BoundField DataField="PetName" HeaderText="PetName" SortExpression="PetName" />
</Columns>
```

打开`Inventory.aspx.cs`，并添加`Delete`和`Update`方法。`Delete`方法是`void`，并接受`int carId`和`byte[] timeStamp`作为参数。这两个值作为参数传入方法，是因为它们在标记中被指定为`DataKeyNames`。

```
public void Delete(int carId, byte[] timeStamp) {
  new InventoryRepo().Delete(carId, timeStamp);
}
```

`Update`方法是`void`，并使用模型绑定，因此它可以接受`Inventory`类型作为参数。模型绑定是 ASP.NET MVC 的一个特性，被移植到了 ASP.NET WebForms 4.5 中。它获取所有表单/查询字符串等的名称/值对，并尝试使用反射重新构建指定的类型。有*显式模型绑定*和*隐式模型绑定*。在每种情况下，模型绑定引擎都会尝试将名称/值对（来自提交的表单）中的值分配给所需类型上的匹配属性。如果它无法分配一个或多个值（由于数据类型转换问题或验证错误），它将设置`ModelState.IsValid = false`。如果所有匹配的属性都成功分配，它将设置`ModelState.IsValid = true`。

对于显式模型绑定，你调用`TryUpdateModel`，传入一个该类型的实例。如果模型绑定失败，`TryUpdateModel`返回`false`。例如，你可以这样编写`Update`方法：

```
public async void Update(int carID) {
  var inv = new Inventory() {CarID = carID};
  if (TryUpdateModel(inv))
  {
    await new InventoryRepo().SaveAsync(inventory);
  }
}
```

对于隐式模型绑定，你将所需的类型作为方法的参数传递。对`Update`方法执行此操作。在方法体中，首先检查模型状态是否有效（本章后面会详细介绍验证），然后调用`InventoryRepo`上的`SaveAsync`。由于你在等待`SaveAsync`方法，请将`async`修饰符添加到`Update`方法，如下所示：

```
public async void Update(Inventory inventory) {
  if (ModelState.IsValid)
  {
    await new InventoryRepo().SaveAsync(inventory);
  }
}
```

当你将`async`修饰符添加到`Update`方法时，当`Update`方法被调用时，你会收到一个错误，因为页面未被标记为`async`。幸运的是，只需在`Page`指令中添加`Async="true"`即可，如下所示：

```
<%@ Page Title="" Language="C#" MasterPageFile="~/MasterPage.master"
    AutoEventWireup="true" CodeFile="Inventory.aspx.cs" Inherits="InventoryPage"
    Async="true" %>
```

现在，当你运行应用程序时，你将看到“Edit”和“Delete”链接。点击“Edit”链接即可启用就地编辑，如图 32-16 所示。在编辑模式下，链接会变为“Update”或“Cancel”。

![9781484213339_Fig32-16.jpg](img/image02040.jpeg)

图 32-16. 就地编辑和删除

## 启用排序和分页

`GridView`控件可以轻松配置为支持排序（通过列名超链接）和分页（通过数字或上一页/下一页超链接）。为此，请更新`GridView`的标记，添加`AllowPaging`、`PageSize`和`AllowSorting`属性，如下所示：

```
<asp:GridView ID="carsGrid" runat="server"
    AllowPaging="True" PageSize="2"
    AllowSorting="True" AutoGenerateColumns="False" CellPadding="4"
    DataKeyNames="CarID" ItemType="AutoLotDAL.Models.
```



```aspx
<asp:GridView ID="GridView1" runat="server" AutoGenerateColumns="False" DataKeyNames="ID"
    SelectMethod="GetData" DeleteMethod="Delete" UpdateMethod="Update"
    EmptyDataText="没有要显示的数据记录。" ForeColor="#333333"
    GridLines="None">
```

如果现在运行应用程序，你将收到以下错误：

*当 `DataBoundControl` 启用分页时，`SelectMethod` 应返回 `IQueryable<ItemType>`，或者应包含所有以下必需参数：`int startRowIndex`、`int maximumRows`、`out int totalRowCount`*

这个问题很容易修复，只需在 `InventoryRepo` 的 `GetAll` 调用后添加 `AsQueryable()`，并将方法的签名更改为 `IQueryable`，如下所示：

```csharp
public IQueryable<Inventory> GetData() => new InventoryRepo().GetAll().AsQueryable();
```

![Image](img/image01664.jpeg) **注意** 虽然在此示例中添加 `AsQueryable()` 解决了问题，但更好的做法是在仓库本身公开一个 `IQueryable` 版本的 `GetAll`。

当你再次运行页面时，你将能够通过单击列名对数据进行排序，并通过分页链接滚动浏览数据（前提是 `Inventory` 表中有足够的记录！），如图 32-17 所示。

![9781484213339_Fig32-17.jpg](img/image02041.jpeg)

图 32-17. 启用排序和分页

## 启用筛选

下一步是向 Inventory 列表添加筛选功能。同样，借助 ASP.NET Web Forms 4.5 中新增的功能，这相当简单。首先添加一个 `DropDownList` 框，该框将绑定到 AutoLot 数据库中不同的 Make 列表。`DataTextField`（显示的内容）和 `DataValueField`（基于所选项目的下拉列表值）都设置为 `Make`。`SelectMethod` 应设置为名为 `GetMakes` 的方法。关键在于控件*必须*具有 `runat=server` 设置。另请参阅 `<asp:ListItem>` 标签。如果未从数据绑定列表中选择任何内容，这将添加 `"(All)"` 选项。标记如下：

```aspx
<asp:DropDownList ID="cboMake" SelectMethod="GetMakes"
    AppendDataBoundItems="true" AutoPostBack="true"
    DataTextField="Make" DataValueField="Make" runat="server">
    <asp:ListItem Value="" Text="(全部)" />
</asp:DropDownList>
```

接下来，打开 `Inventory.aspx.cs` 并创建 `GetMakes` 方法。在此方法中，返回一个包含数据中不同 make 的新匿名对象列表。方法如下：

```csharp
public IEnumerable GetMakes() =>
    new InventoryRepo().GetAll().Select(x => new {x.Make}).Distinct();
```

`GetData` 方法也必须更新，以便在传入 `Make` 时筛选数据。该参数使用 `[Control("cboMake")]` 属性进行标记，指定了控件的名称。如果控件名称与参数名称匹配，则无需指定控件名称，但由于在此示例中它们不匹配，因此需要指定控件名称。当表单数据回发时，此参数将获取控件的值（因此需要 `runat="server"` 设置），如果未选择任何内容，则为空字符串。实现如下：

```csharp
public IQueryable<Inventory> GetData([Control("cboMake")]string make="")
{
    return string.IsNullOrEmpty(make) ?
        new InventoryRepo().GetAll().AsQueryable() :
        new InventoryRepo().GetAll().Where(x => x.Make == make).AsQueryable();
}
```

现在，当你运行应用程序时，你可以选择汽车品牌，它将根据所选值筛选结果集，如图 32-18 所示。

![9781484213339_Fig32-18.jpg](img/image02042.jpeg)

图 32-18. 根据页面上控件的值筛选数据

## 设计“定制汽车”内容页

此示例的最后一项任务是设计 `BuildCar.aspx` 内容页。为此，请确保已打开 `*.master` 文件进行编辑，然后将此文件插入到当前项目中（通过“网站”->“添加内容页”菜单选项；这是右键单击项目母版页的替代方法）。使用解决方案资源管理器将此新文件重命名为 `BuildCar.aspx`。

这个新页面将使用 Web Forms 的 `Wizard` Web 控件，该控件提供了一种简单的方法来引导最终用户完成一系列相关步骤。在这里，这些步骤将模拟构建一辆待购汽车的过程。

在内容区域放置一个描述性的 `Label` 和 `Wizard` 控件。接下来，激活 `Wizard` 的内联编辑器，并单击“添加/删除 WizardSteps”链接。总共添加四个步骤，如图 32-19 所示。

![9781484213339_Fig32-19.jpg](img/image02043.jpeg)

图 32-19. 配置向导

定义这些步骤后，你会注意到 `Wizard` 定义了一个空白内容区域，你现在可以在其中为当前选定的步骤拖放控件。对于此示例，使用以下 UI 元素更新每个步骤（请务必使用“属性”窗口为每个项目提供合适的 ID 值）：

- *选择型号*：一个 `TextBox` 控件
- *选择颜色*：一个 `ListBox` 控件
- *为汽车命名*：一个 `TextBox` 控件
- *交货日期*：一个 `Calendar` 控件

`ListBox` 控件是 `Wizard` 中唯一需要额外步骤的 UI 元素。在设计器上选择此项目（确保首先选择“选择颜色”链接），并使用“属性”窗口的 `Items` 属性用一组颜色填充此小部件。完成此操作后，你将在 `Wizard` 定义范围内找到类似于以下的标记：

```aspx
<asp:ListBox ID="ListBoxColors" runat="server" Width="237px">
  <asp:ListItem>紫色</asp:ListItem>
  <asp:ListItem>绿色</asp:ListItem>
  <asp:ListItem>红色</asp:ListItem>
  <asp:ListItem>黄色</asp:ListItem>
  <asp:ListItem>豌豆汤绿</asp:ListItem>
  <asp:ListItem>黑色</asp:ListItem>
  <asp:ListItem>酸橙绿</asp:ListItem>
</asp:ListBox>
```

现在你已经定义了每个步骤，可以处理自动生成的“完成”按钮的 `FinishButtonClick` 事件。但请注意，直到你在设计器上选择了向导的最后一步，你才会看到这个“完成”按钮。选择最后一步后，只需双击“完成”按钮即可生成事件处理程序。在服务器端事件处理程序中，从每个 UI 元素获取选择，并构建一个描述字符串，将其分配给名为 `lblOrder` 的附加 `Label` 类型的 `Text` 属性，如下所示：

```csharp
public partial class BuildCarPage : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
    }

    protected void carWizard_FinishButtonClick(object sender,
        WizardNavigationEventArgs e)
    {
        // 获取每个值。
        string order = $"{txtCarPetName.Text}，您的 { ListBoxColors.SelectedValue } { txtCarModel.Text } 将于 { carCalendar.SelectedDate.ToShortDateString()} 到达";
        // 分配给标签。
        lblOrder.Text = order;
    }
}
```

至此，你的 AspNetCarsSite Web 应用程序就完成了！图 32-20 展示了正在运行的向导。

![9781484213339_Fig32-20.jpg](img/image02044.jpeg)

图 32-20. 运行中的 `Wizard` 控件

至此，你已经初步了解了各种 Web Forms Web 控件、母版页、内容页和站点地图导航。接下来，让我们看看 Web Forms 验证控件的功能。为了使本章的主题相对独立和原子化，你将构建一个新的网站来说明验证技术；但是，你当然可以将验证控件添加到当前项目中。

![Image](img/image01664.jpeg) **源代码** AspNetCarsSite 网站包含在 `第 32 章` 子目录中。



# 验证控件的作用

接下来要介绍的一组 Web 窗体控件统称为*验证控件*。与你之前了解的其他 Web 窗体控件不同，验证控件并非用于生成 HTML 以进行渲染，而是用于生成客户端 JavaScript 以实现表单验证。正如本章开头所述，客户端表单验证非常有用，因为它能确保在回传至 Web 服务器之前满足各种约束条件，从而避免昂贵的往返开销。表 32-4 列出了 Web 窗体的验证控件。

表 32-4. Web 窗体验证控件

| 控件 | 作用 |
| --- | --- |
| `CompareValidator` | 验证输入控件的值是否等于另一个输入控件的给定值或固定常量。 |
| `CustomValidator` | 允许你构建自定义验证函数来验证指定控件。 |
| `RangeValidator` | 确定给定值是否在预设范围内。 |
| `RegularExpressionValidator` | 检查关联输入控件的值是否与正则表达式的模式匹配。 |
| `RequiredFieldValidator` | 确保指定输入控件包含值（即非空）。 |
| `ValidationSummary` | 以列表、项目符号列表或单段落格式显示页面中所有验证错误的摘要。错误可以内联显示和/或显示在弹出消息框中。 |

所有验证控件（`ValidationSummary` 除外）最终都派生自一个名为 `System.Web.UI.WebControls.BaseValidator` 的公共基类，因此它们具有一组公共特性。表 32-5 列出了关键成员。

表 32-5. Web 窗体验证器的公共属性

| 成员 | 作用 |
| --- | --- |
| `ControlToValidate` | 获取或设置要验证的输入控件 |
| `Display` | 获取或设置验证控件中错误消息的显示行为 |
| `EnableClientScript` | 获取或设置一个值，指示是否启用客户端验证 |
| `ErrorMessage` | 获取或设置错误消息的文本 |
| `ForeColor` | 获取或设置验证失败时显示消息的颜色 |

为了演示这些验证控件的使用，创建一个名为 `ValidatorCtrls` 的新空网站项目，并插入一个名为 `Default.aspx` 的新 Web 窗体。首先，在页面上放置四个（命名清晰的）`TextBox` 控件（并配上四个相应的描述性 `Label`）。接着，在每个输入字段旁边分别放置一个 `RequiredFieldValidator`、`RangeValidator`、`RegularExpressionValidator` 和 `CompareValidator` 控件。最后，添加一个 `Button` 和一个最终的 `Label`。图 32-21 展示了一种可能的布局。

![9781484213339_Fig32-21.jpg](img/image02045.jpeg)

图 32-21. Web 窗体验证控件将在允许回传前确保表单数据正确无误

现在你已经有了一个可供实验的初始用户界面，接下来让我们逐步配置每个验证控件，并查看最终效果。不过，首先需要修改当前的 `web.config` 文件，以允许对验证控件进行客户端处理。

## 启用客户端 JavaScript 验证支持

从 ASP.NET 4.5 开始，微软引入了一项新设置来控制验证控件在运行时的响应方式。当你创建 ASP.NET Web 应用程序并打开 `web.config` 文件时，会看到以下设置：

```
<appSettings>
  <add key="ValidationSettings:UnobtrusiveValidationMode" value="WebForms" />
</appSettings>
```

当此设置存在于 Web 配置文件中时，网站将使用各种 HTML 5 数据属性来处理验证，而不是回传一段段客户端 JavaScript 代码供 Web 浏览器处理。鉴于本书这一版不深入探讨 HTML 5 的细节，如果你创建的是 Web 窗体应用程序（而非网站），则需要注释掉（或删除）这一行，以便当前的验证示例能正确运行。

## RequiredFieldValidator

配置 `RequiredFieldValidator` 非常简单。只需使用 Visual Studio 属性窗口相应地设置 `ErrorMessage` 和 `ControlToValidate` 属性即可。以下是确保 `txtRequiredField` 文本框不为空的标记：

```
<asp:RequiredFieldValidator ID="RequiredFieldValidator1"
  runat="server" ControlToValidate="txtRequiredField"
  ErrorMessage="哎呀！需要输入数据。">
</asp:RequiredFieldValidator>
```

`RequiredFieldValidator` 支持 `InitialValue` 属性。你可以使用此属性确保用户输入的值不同于相关 `TextBox` 中的初始值。例如，当用户首次发布到页面时，你可能希望将 `TextBox` 配置为包含“请输入您的姓名”这个值。此时，如果你没有设置 `RequiredFieldValidator` 的 `InitialValue` 属性，运行时就会认为字符串“请输入您的姓名”是有效的。因此，为了确保只有在用户输入了除“请输入您的姓名”以外的内容时，必需的 `TextBox` 才有效，请按如下方式配置你的控件：

```
<asp:RequiredFieldValidator ID="RequiredFieldValidator1"
  runat="server" ControlToValidate="txtRequiredField"
  ErrorMessage="哎呀！需要输入数据。"
  InitialValue="请输入您的姓名">
</asp:RequiredFieldValidator>
```

## RegularExpressionValidator

当你希望对给定输入字段中输入的字符应用某种模式时，可以使用 `RegularExpressionValidator`。为了确保给定的 `TextBox` 包含有效的美国社会安全号码，你可以按如下方式定义控件：

```
<asp:RegularExpressionValidator ID="RegularExpressionValidator1"
  runat="server" ControlToValidate="txtRegExp"
  ErrorMessage="请输入有效的美国社会安全号码。"
  ValidationExpression="\d{3}-\d{2}-\d{4}">
</asp:RegularExpressionValidator>
```

请注意 `RegularExpressionValidator` 如何定义了一个 `ValidationExpression` 属性。如果你以前从未接触过正则表达式，只需知道在本例中它们用于匹配给定的字符串模式。这里的表达式 `"\d{3}-\d{2}-\d{4}"` 用于捕获标准美国社会安全号码的格式 `xxx-xx-xxxx`（其中 `x` 是任意数字）。

这个特定的正则表达式相当直观；不过，假设你想测试一个有效的日本电话号码。正确的表达式就会变得复杂得多：`"(0\d{1,4}-|\(0\d{1,4}\)?)?\d{1,4}-\d{4}"`。好消息是，当你使用属性窗口选择 `ValidationExpression` 属性时，可以通过单击省略号按钮从一组预定义的常用正则表达式中进行选择。

![Image](img/image01664.jpeg) **注意** 如果你对正则表达式感兴趣，那么你会很高兴地知道 .NET 平台提供了两个命名空间（`System.Text.RegularExpressions` 和 `System.Web.RegularExpressions`），专门用于对这些模式进行编程处理。

## RangeValidator

除了 `MinimumValue` 和 `MaximumValue` 属性之外，`RangeValidator` 还有一个名为 `Type` 的属性。由于你需要针对整数的范围来测试用户提供的输入，因此需要指定 `Integer`（注意，这*不是*默认值！）。



``` 
<asp:RangeValidator ID="RangeValidator1"   
  runat="server" ControlToValidate="txtRange"   
  ErrorMessage="Please enter value between 0 and 100."  
  MaximumValue="100" MinimumValue="0" Type="Integer"> 
</asp:RangeValidator> 
``` 

`RangeValidator` 也可以用于测试给定值是否在货币值、日期、浮点数或字符串数据（默认设置）之间。

### CompareValidator

最后，请注意 `CompareValidator` 支持以下 `Operator` 属性：

``` 
<asp:CompareValidator ID="CompareValidator1" runat="server"  
  ControlToValidate="txtComparison"  
  ErrorMessage="Enter a value less than 20." Operator="LessThan"  
  ValueToCompare="20" Type="Integer"> 
</asp:CompareValidator> 
``` 

鉴于该验证器的作用是使用二元运算符将文本框中的值与另一个值进行比较，因此 `Operator` 属性可以设置为 `LessThan`、`GreaterThan`、`Equal` 和 `NotEqual` 等值也就不足为奇了。另请注意，`ValueToCompare` 用于建立要比较的值。注意 `Type` 属性设置为 `Integer`。默认情况下，`CompareValidator` 将针对字符串值进行测试！

![Image](img/image01664.jpeg) **注意** `CompareValidator` 也可以使用 `ControlToCompare` 属性配置为比较另一个 Web Forms 控件中的值（而不是硬编码值）。

为了完成此页面的代码，处理 `Button` 控件的 `Click` 事件，并告知用户他/她已成功通过验证逻辑，如下所示：

``` 
public partial class _Default : System.Web.UI.Page { 
  protected void Page_Load(object sender, EventArgs e) 
  {  
  } 
  protected void btnPostback_Click(object sender, EventArgs e) 
  { 
    lblValidationComplete.Text = "You passed validation!"; 
  } 
} 
``` 

现在，使用您选择的浏览器导航到此页面。此时，您应该看不到任何明显的变化。但是，当您在输入虚假数据后尝试单击“提交”按钮时，您的错误消息会突然可见。当您输入有效数据时，错误消息会被移除并发生回发。如果您查看浏览器呈现的 HTML，您会看到验证控件生成一个客户端 JavaScript 函数，该函数使用一个特定的 JavaScript 函数库，该库会自动下载到用户的机器上。验证发生后，表单数据会回发到服务器，ASP.NET 运行时将在 Web 服务器上执行相同的验证测试（只是为了确保没有发生沿途篡改）。

与此相关的是，如果 HTTP 请求是由不支持客户端 JavaScript 的浏览器发送的，则所有验证都将在服务器上进行。这样，您就可以针对验证控件进行编程，而无需担心目标浏览器；返回的 HTML 页面会将错误处理重定向回 Web 服务器。

### 创建验证摘要

您将要研究的下一个以验证为中心的主题是 `ValidationSummary` 控件的使用。目前，每个验证器都会在其设计时定位的确切位置显示其错误消息。在许多情况下，这可能正是您所需要的。但是，在具有众多输入控件的复杂表单上，您可能不希望随机出现红色文本块。使用 `ValidationSummary` 类型，您可以指示所有验证类型在页面上的特定位置显示其错误消息。

第一步是简单地将一个 `ValidationSummary` 放置在您的 `*.aspx` 文件中。您可以选择设置此类型的 `HeaderText` 属性以及 `DisplayMode`，默认情况下，`DisplayMode` 会将所有错误消息列为项目符号列表。

``` 
<asp:ValidationSummary id="ValidationSummary1"  
  runat="server" Width="353px"  
  HeaderText="Here are the things you must correct.

"> 
</asp:ValidationSummary> 
``` 

接下来，您需要将页面上每个单独验证器（例如 `RequiredFieldValidator`、`RangeValidator`）的 `Display` 属性设置为 `None`。这将确保您不会看到针对给定验证失败的重复错误消息（一个在摘要窗格中，另一个在验证器的位置）。图 32-22 显示了运行中的摘要窗格。

![9781484213339_Fig32-22.jpg](img/image02046.jpeg)

图 32-22. 使用验证摘要

最后但同样重要的是，如果您希望使用客户端的 `MessageBox` 显示错误消息，请将 `ValidationSummary` 控件的 `ShowMessageBox` 属性设置为 `true`，并将 `ShowSummary` 属性设置为 `false`。

### 定义验证组

还可以为验证器定义所属的 *组*。当页面中的某些区域作为一个整体工作时，这会非常有用。例如，您可以在一个 `Panel` 对象中放置一组控件，允许用户输入其邮寄地址，并在另一个 `Panel` 中放置用于收集信用卡信息的 UI 元素。使用组，您可以独立配置每组控件进行验证。

在当前项目中插入一个名为 `ValidationGroups.aspx` 的新页面，该页面定义了两个 `Panel`。第一个 `Panel` 对象期望一个 `TextBox` 包含某种形式的用户输入（通过 `RequiredFieldValidator`），第二个 `Panel` 期望一个美国社会安全号码值（通过 `RegularExpressionValidator`）。图 32-23 显示了一个可能的 UI。

![9781484213339_Fig32-23.jpg](img/image02047.jpeg)

图 32-23. 这些 `Panel` 对象将独立配置其输入区域

为了确保验证器独立运行，只需使用 `ValidationGroup` 属性将每个验证器及其正在验证的控件分配到一个唯一命名的组中。在以下可能的标记中，请注意此处使用的 `Click` 事件处理程序在代码文件中基本上是空存根：

``` 
<form id="form1" runat="server"> 
  <asp:Panel ID="Panel1" runat="server" Height="83px" Width="296px"> 
    <asp:TextBox ID="txtRequiredData" runat="server" 
                 ValidationGroup="FirstGroup"> 
    </asp:TextBox> 
    <asp:RequiredFieldValidator ID="RequiredFieldValidator1" runat="server" 
      ErrorMessage="*Required field!" ControlToValidate="txtRequiredData" 
      ValidationGroup="FirstGroup"> 
    </asp:RequiredFieldValidator> 
    <asp:Button ID="bntValidateRequired" runat="server" 
      OnClick="bntValidateRequired_Click" 
      Text="Validate" ValidationGroup="FirstGroup" /> 
  </asp:Panel>  

  <asp:Panel ID="Panel2" runat="server" Height="119px" Width="295px"> 
    <asp:TextBox ID="txtSSN" runat="server" 
      ValidationGroup="SecondGroup"> 
    </asp:TextBox> 
    <asp:RegularExpressionValidator ID="RegularExpressionValidator1" 
         runat="server" ControlToValidate="txtSSN" 
         ErrorMessage="*Need SSN" ValidationExpression="\d{3}-\d{2}-\d{4}" 
         ValidationGroup="SecondGroup"> 
    </asp:RegularExpressionValidator>&nbsp; 
    <asp:Button ID="btnValidateSSN" runat="server" 
        OnClick="btnValidateSSN_Click" Text="Validate" 
      ValidationGroup="SecondGroup" /> 
  </asp:Panel> 
</form> 
``` 

现在，右键单击此页面的设计器，然后选择“在浏览器中查看”菜单选项，以验证每个面板的控件是否以互斥的方式运行。

### 使用数据注释进行验证

除了验证控件之外，ASP.NET Web Forms 还支持使用数据注释进行验证。回顾第 23 章，您可以使用定义模型业务需求（例如 `Required`）的属性来标记模型类。使用新的 `ModelErrorMessage` 控件和 `ValidationSummary` 控件上的一个附加属性，您可以用很少的代码呈现由数据注释违规导致的错误。



# 创建模型

虽然你完全可以沿用第 31 章中的`AutoLotDAL`库，但为了简化操作，我们创建一个新的`Inventory`类。首先，右键点击项目，选择添加 ![image](img/image01665.jpeg) 添加 ASP.NET 文件夹 ![image](img/image01665.jpeg) `App_Code`，新建一个`App_Code`目录。在此文件夹中添加一个名为`Inventory.cs`的新类，并添加以下代码（请确保添加了`System.ComponentModel.DataAnnotations`的`using`声明）：

```
public class Inventory {
  [Key,Required]
  public int CarID { get; set; }

  [Required(ErrorMessage="品牌是必填项。")]
  [StringLength(30,ErrorMessage="品牌名称不能超过 30 个字符")]
  public string Make { get; set; }

  [Required, StringLength(30)]
  public string Color { get; set; }

  [StringLength(30, ErrorMessage = "昵称不能超过 30 个字符")]
  public string PetName { get; set; }
}
```

# 构建用户界面

接下来，添加一个名为`Annotations.aspx`的新 Web 窗体。在此页面中，在`Form`标签内添加一个`asp:FormView`控件。`FormView`控件可以非常简便地在显示、编辑和插入模式之间切换。首先，按如下方式更新头部属性（设置`DefaultMode=Insert`可使`FormView`在插入模式下加载）：

```
<asp:FormView runat="server" ID="fvDataBinding" DataKeyNames="CarID"
  ItemType="Inventory" DefaultMode="Insert" InsertMethod="SaveCar"
  UpdateMethod="UpdateCar" SelectMethod="GetCar">
```

接下来，创建`ItemTemplate`。这是在只读模式下显示的内容。`ItemType`对`FormView`进行了强类型化，并允许使用`<%# Item.FieldName %>`语法。添加以下标记：

```
<ItemTemplate>
  <table style="width:100%">
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="make">品牌：</asp:Label></td>
      <td><asp:Label runat="server" ID="make" Text='<%# Item.Make %>' /></td>
    </tr>
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="color">颜色：</asp:Label></td>
      <td><asp:Label runat="server" ID="color" Text='<%#: Item.Color %>' /></td>
    </tr>
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="petname">昵称：</asp:Label></td>
      <td><asp:Label runat="server" ID="customerAge" Text='<%#: Item.PetName %>' /></td>
    </tr>
    <tr>
      <td colspan="2">
        <asp:Button ID="EditButton" runat="server" CommandName="Edit" Text="编辑" />&nbsp;
      </td>
    </tr>
  </table>
</ItemTemplate>
```

`CommandName="Edit"`表示点击该按钮将使`FormView`进入编辑模式。进入编辑模式后，将显示`EditItemTemplate`，接下来你将添加它。编辑模板和显示模板的语法存在一些差异。首先，在编辑模板中，应使用`<%# BindItem.FieldName %>`语法，而非`<%# Item.FieldName %>`。使用`BindItem`可为控件设置双向绑定。另一个区别是编辑控件后面的`ModelErrorMessage`控件。`ModelErrorMessage`将显示由`ModelStateKey`标识的属性的任何模型绑定错误。请注意，这依赖于将`FormView`设置为强类型。

```
<EditItemTemplate>
  <table style="width:100%">
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="make">品牌：</asp:Label></td>
      <td>
        <asp:TextBox runat="server" ID="make" Text='<%# BindItem.Make %>' />
        <asp:ModelErrorMessage ModelStateKey="make" runat="server" ForeColor="Red" />
      </td>
    </tr>
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="color">颜色：</asp:Label></td>
      <td>
        <asp:TextBox runat="server" ID="color" Text='<%#: BindItem.Color %>' />
        <asp:ModelErrorMessage ModelStateKey="color" runat="server" ForeColor="Red" />
      </td>
    </tr>
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="petname">昵称：</asp:Label></td>
      <td>
        <asp:TextBox ID="petname" runat="server" Text='<%#: BindItem.PetName %>' />
        <asp:ModelErrorMessage ModelStateKey="petname" runat="server" ForeColor="Red" />
      </td>
    </tr>
    <tr>
      <td colspan="2">
        <asp:Button runat="server" CommandName="Update" Text="保存" />
        <asp:Button runat="server" CommandName="Cancel" Text="取消"
          CausesValidation="false" />
      </td>
    </tr>
  </table>
</EditItemTemplate>
```

`InsertItemTemplate`与`EditItemTemplate`几乎相同，唯一的区别（除了标签名称外）在于`Button`的`CommandName`为`Insert`。

```
<InsertItemTemplate>
  <table style="width:100%">
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="make">品牌：</asp:Label></td>
      <td>
        <asp:TextBox runat="server" ID="make" Text='<%#: BindItem.Make %>' />
        <asp:ModelErrorMessage ModelStateKey="make" runat="server" ForeColor="Red" />
      </td>
    </tr>
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="color">颜色：</asp:Label></td>
      <td>
        <asp:TextBox runat="server" ID="color" Text='<%#: BindItem.Color %>' />
        <asp:ModelErrorMessage ModelStateKey="color" runat="server" ForeColor="Red" />
      </td>
    </tr>
    <tr>
      <td><asp:Label runat="server" AssociatedControlID="petname">昵称：</asp:Label></td>
      <td>
        <asp:TextBox ID="petname" runat="server" Text='<%#: BindItem.PetName %>' />
        <asp:ModelErrorMessage ModelStateKey="petname" runat="server" ForeColor="Red" />
      </td>
    </tr>
    <tr>
      <td colspan="2">
        <asp:Button runat="server" CommandName="Insert" Text="保存" />
      </td>
    </tr>
  </table>
</InsertItemTemplate>
```

最后，关闭`FormView`标签：

```
<asp:FormView>
```

最后，添加`ValidationSummary`控件。与之前示例的不同之处在于，需要将`ShowModelStateErrors`属性设置为`true`。这会指示控件显示所有模型绑定错误。在`FormView`的结束标签之后，添加以下标记：

```
<asp:ValidationSummary runat="server" ShowModelStateErrors="true"
  ForeColor="Red" HeaderText="请检查以下错误：" />
```

# 添加代码

我们将添加足以演示验证功能的代码。在实际应用中，支持`FormView`的方法会涉及调用数据访问层（DAL），而不仅仅是操作局部变量。但为了保持示例的专注性，请在`Annotations.aspx.cs`中添加以下代码。你需要添加`Microsoft.CodeDom.Providers.DotNetCompilerPlatform` NuGet 包以启用 C# 6 功能。请注意`SaveCar`方法上的隐式模型绑定和`UpdateCar`方法上的显式模型绑定。

```
private Inventory _model = null;
public void SaveCar(Inventory car)
{
  if (ModelState.IsValid)
  {
    _model = car;
    //在此处添加新记录
  }
}

public void UpdateCar(int carID)
{
  Inventory car = new Inventory();
  if (TryUpdateModel(car))
  {
    _model = car;
    //在此处更新记录
  }
}

public Inventory GetCar() => _model;
```

# 测试应用

现在，运行应用，你将看到一个类似于图 32-24 的页面。

![9781484213339_Fig32-24.jpg](img/image02048.jpeg)

图 32-24. 处于插入模式的`FormView`控件

将“品牌”和“颜色”字段留空，并添加一个超过 30 个字符的“昵称”，然后点击“保存”。你应该会看到与图 32-25 相同的错误信息。

![9781484213339_Fig32-25.jpg](img/image02049.jpeg)

图 32-25.



# 显示错误的 FormView 控件

与其他 Web Forms 控件一样，`ModelErrorMessage` 和 `ValidationSummary` 控件都可以通过样式进行更好的美化，远胜于我在此处所做的演示。

![图片](img/image01664.jpeg)

**源代码**  
ValidatorCtrls 网站位于 `第 32 章` 子目录中。

## 使用主题

至此，您已经使用过众多 Web Forms Web 控件。如您所见，每个控件都公开了一组属性（其中许多属性继承自 `System.Web.UI.WebControls.WebControl`），这些属性允许您建立特定的 UI 外观和感觉（背景色、字号、边框样式等）。当然，在多页面网站中，整个网站为各种类型的小部件定义共同的外观和感觉是相当常见的。例如，所有 `TextBox` 控件可以配置为支持特定字体，所有 `Button` 控件可以拥有自定义图像，所有 `Calendar` 控件可以具有浅蓝色边框。

显然，为网站中*每个*页面上的*每个*小部件设置*相同*的属性值将非常耗费人力（且容易出错）。即使您能够手动更新每个页面上每个 UI 小部件的属性，想象一下当您需要再次更改每个 `TextBox` 的背景色时，那将是多么痛苦。显然，必须有一种更好的方法来应用全站范围的 UI 设置。

简化通用 UI 外观和感觉应用的一种方法是定义*样式表*。如果您有 Web 开发背景，您会知道样式表定义了一组通用的、以 UI 为中心的设置，这些设置应用于浏览器。正如您所期望的，可以通过设置 `CssStyle` 属性为 Web Forms Web 控件分配给定的样式。

然而，Web Forms 还附带了一种补充技术来定义通用 UI，称为*主题*。与样式表不同，主题在 Web 服务器上（而非浏览器上）应用，并且可以通过编程方式或声明方式完成。鉴于主题是在 Web 服务器上应用的，它可以访问网站上的所有服务器端资源。此外，主题是通过编写与任何 `*.aspx` 文件中相同的标记来定义的（您可能同意，样式表的语法有点过于简洁）。

回顾第 31 章，ASP.NET Web 应用程序可以定义任意数量的特殊子目录，其中之一是 `App_Themes`。这个单一的子目录可以进一步划分为多个子目录，每个子目录代表您网站上的一个可能主题。例如，请考虑图 32-26，它展示了一个包含三个子目录的 `App_Themes` 文件夹，每个子目录都包含一组构成主题本身的文件。

![9781484213339_Fig32-26.jpg](img/image02050.jpeg)

图 32-26。一个 `App_Theme` 文件夹可以定义多个主题

### 理解 `*.skin` 文件

每个主题子目录都肯定包含的一个文件是 `*.skin` 文件。这些文件定义了各种 Web 控件的外观和感觉。为了说明这一点，创建一个名为 `FunWithThemes` 的新空网站，并插入一个新的 `Default.aspx` Web 窗体。在此新页面上，添加一个 `Calendar`、`TextBox` 和 `Button` 控件。您无需以任何特殊方式配置这些控件，这些控件的名称对于当前示例无关紧要。您将看到，这些控件将成为您自定义外观的目标。

接下来，插入一个新的 `*.skin` 文件（使用“网站添加新项”菜单选项），命名为 `BasicGreen.skin`，如图 32-27 所示。

![9781484213339_Fig32-27.jpg](img/image02051.jpeg)

图 32-27。插入 `*.skin` 文件

Visual Studio 将提示您确认此文件可以添加到 `App_Themes` 文件夹中（这正是您想要的）。

如果您查看解决方案资源管理器，您会发现您的 `App_Themes` 文件夹下有一个名为 `BasicGreen` 的子文件夹，其中包含您的新 `BasicGreen.skin` 文件。

`*.skin` 文件是您可以使用 Web Forms 控件声明语法定义各种小部件外观和感觉的地方。遗憾的是，IDE 不提供对 `*.skin` 文件的设计器支持。减少输入时间的一种方法是在程序中插入一个临时的 `*.aspx` 文件（例如 `temp.aspx`），该文件可用于使用 Visual Studio 页面设计器构建小部件的 UI。

然后可以将生成的标记复制并粘贴到您的 `*.skin` 文件中。但是，这样做时，您*必须*删除每个 Web 控件的 `ID` 属性！这应该是有道理的，因为您不是试图为*特定*的 `Button`（例如）定义 UI 外观，而是为*所有* `Button` 定义。

话虽如此，以下是 `BasicGreen.skin` 的标记，它为 `Button`、`TextBox` 和 `Calendar` 类型定义了默认外观和感觉：

```
<asp:Button runat="server" BackColor="#80FF80"/>
<asp:TextBox runat="server" BackColor="#80FF80"/>
<asp:Calendar runat="server" BackColor="#80FF80"/>
```

请注意，每个小部件仍然具有 `runat="server"` 属性（这是必需的），并且没有为任何小部件分配 `ID` 属性。

现在，让我们定义第二个名为 `CrazyOrange` 的主题。使用解决方案资源管理器，右键单击您的 `App_Themes` 文件夹并添加一个名为 `CrazyOrange` 的新主题。这将在您网站的 `App_Themes` 文件夹下创建一个新的子目录。

接下来，在解决方案资源管理器中右键单击新的 `CrazyOrange` 文件夹，然后选择“添加新项”。在出现的对话框中，添加一个新的 `*.skin` 文件。更新 `CrazyOrange.skin` 文件，为相同的 Web 控件定义一个独特的 UI 外观和感觉，如下所示：

```
<asp:Button runat="server" BackColor="#FF8000"/>
<asp:TextBox runat="server" BackColor="#FF8000"/>
<asp:Calendar BackColor="White" BorderColor="Black"
  BorderStyle="Solid" CellSpacing="1"
  Font-Names="Verdana" Font-Size="9pt" ForeColor="Black" Height="250px"
  NextPrevFormat="ShortMonth" Width="330px" runat="server">
  <SelectedDayStyle BackColor="#333399" ForeColor="White" />
  <OtherMonthDayStyle ForeColor="#999999" />
  <TodayDayStyle BackColor="#999999" ForeColor="White" />
  <DayStyle BackColor="#CCCCCC" />
  <NextPrevStyle Font-Bold="True" Font-Size="8pt" ForeColor="White" />
  <DayHeaderStyle Font-Bold="True" Font-Size="8pt"
    ForeColor="#333333" Height="8pt" />
  <TitleStyle BackColor="#333399" BorderStyle="Solid"
    Font-Bold="True" Font-Size="12pt"
    ForeColor="White" Height="12pt" />
</asp:Calendar>
```

此时，您的解决方案资源管理器应如图 32-28 所示。

![9781484213339_Fig32-28.jpg](img/image02052.jpeg)

图 32-28。一个包含多个主题的网站

现在您的网站已经定义了几个主题，下一步自然是将其应用到您的页面。正如您可能猜到的，有很多方法可以做到这一点。

![图片](img/image01664.jpeg) **注意**  
这些示例主题在设计上相当平淡（为了减少印刷页面上的标记量）。您可以根据自己的喜好随意美化它们。

### 应用全站主题

如果您想确保网站中的每个页面都遵循相同的主题，最简单的方法是更新您的 `web.config` 文件。打开您当前的 `web.config` 文件，并在 `<system.web>` 根元素的作用域内定义一个 `<pages>` 元素。如果您向 `<pages>` 元素添加一个 `theme` 属性，这将确保您网站中的每个页面都被分配了所选主题（当然，该主题是 `App_Theme` 下某个子目录的名称）。以下是关键的更新内容：

```
<configuration>
  <system.web>
    ...
    <pages controlRenderingCompatibilityVersion="4.5"
          theme="BasicGreen">
    </pages>
  </system.web>
</configuration>
```



```xml
<configuration>
  ...
</configuration>
```

运行此页面时，你会发现每个小部件都使用了 `BasicGreen` 的 UI。如果将主题属性更新为 `CrazyOrange` 并再次运行页面，则会发现该主题定义的 UI 被应用。

## 在页面级别应用主题

也可以按页面级别分配主题。这在多种情况下都很有用。例如，也许你的 `web.config` 文件定义了站点范围的主题（如上一节所述），但你希望为特定页面分配不同的主题。为此，你可以直接更新 `<%@Page%>` 指令。如果你使用 Visual Studio 进行操作，你会很高兴地发现 IntelliSense 会显示 `App_Theme` 文件夹中定义的每个主题。

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeFile="Default.aspx.cs" Inherits="_Default" Theme ="CrazyOrange" %>
```

因为你为此页面分配了 `CrazyOrange` 主题，而 `web.config` 文件指定了 `BasicGreen` 主题，所以除*此页面*之外的所有页面都将使用 `BasicGreen` 进行渲染。

## SkinID 属性

有时你可能需要为单个小部件定义一组可能的 UI 外观方案。例如，假设你想在 `CrazyOrange` 主题中为 `Button` 类型定义两种可能的 UI。你可以使用 `*.skin` 文件中控件的 `SkinID` 属性来区分每种外观：

```
<asp:Button runat="server" BackColor="#FF8000"/>
<asp:Button runat="server" SkinID = "BigFontButton"
            Font-Size="30pt" BackColor="#FF8000"/>
```

现在，如果你有一个使用 `CrazyOrange` 主题的页面，默认情况下，每个 `Button` 都会被分配未命名的 `Button` 外观。如果你希望 `*.aspx` 文件中的各种按钮使用 `BigFontButton` 外观，只需在标记中指定 `SkinID` 属性，如下所示：

```
<asp:Button ID="Button2" runat="server"
            SkinID="BigFontButton" Text="Button" /><br />
```

## 以编程方式分配主题

最后但同样重要的是，可以在代码中分配主题。当你希望为最终用户提供一种为其当前会话选择主题的方式时，这会很有帮助。当然，我还没有向你展示如何构建有状态的 Web 应用程序，因此当前的主题选择将在回发之间被遗忘。在生产级站点中，你可能希望将用户的当前主题选择存储在会话变量中，或者将主题选择持久化到数据库中。

为了说明如何以编程方式分配主题，请使用三个新的 `Button` 控件更新你的 `Default.aspx` 文件的 UI，如图 32-29 所示。完成后，处理每个 `Button` 的 `Click` 事件。

![9781484213339_Fig32-29.jpg](img/image02053.jpeg)

图 32-29. 主题示例的更新后 UI

现在请注意，你只能在页面生命周期的特定阶段以编程方式分配主题。通常，这将在 `Page_PreInit` 事件中完成。话虽如此，请按如下方式更新你的代码文件：

```
partial class _Default : System.Web.UI.Page {
  protected void btnNoTheme_Click(object sender, System.EventArgs e)
  {
    // 空字符串导致不应用任何主题。
    Session["UserTheme"] = "";

    // 再次触发 PreInit 事件。
    Server.Transfer(Request.FilePath);
  }

  protected void btnGreenTheme_Click(object sender, System.EventArgs e)
  {
    Session["UserTheme"] = "BasicGreen";

    // 再次触发 PreInit 事件。
    Server.Transfer(Request.FilePath);
  }

  protected void btnOrangeTheme_Click(object sender, System.EventArgs e)
  {
    Session["UserTheme"] = "CrazyOrange";

    // 再次触发 PreInit 事件。
    Server.Transfer(Request.FilePath);
  }

  protected void Page_PreInit(object sender, System.EventArgs e)
  {
    try
    {
      Theme = Session["UserTheme"].ToString();
    }
    catch
    {
      Theme = "";
    }
  }
}
```

请注意，你将选定的主题存储在一个名为 `UserTheme` 的会话变量中（详见第 33 章），该变量在 `Page_PreInit()` 事件处理程序中被正式分配。还要注意，当用户单击给定的 `Button` 时，你通过调用 `Server.Transfer()` 并再次请求当前页面，以编程方式强制触发 `PreInit` 事件。如果你运行此页面，你会发现可以通过单击不同的 `Button` 来设置你的主题。

![Image](img/image01664.jpeg) **源代码** `FunWithThemes` 网站包含在`第 32 章`子目录中。

## 总结

本章探讨了如何使用各种 Web Forms Web 控件。你首先研究了 `Control` 和 `WebControl` 基类的作用，并学习了如何动态地与面板的内部控件集合进行交互。在此过程中，你接触到了新的站点导航模型（`*.sitemap` 文件和 `SiteMapDataSource` 组件）、新的数据绑定引擎以及各种验证控件。

本章的后半部分探讨了母版页和主题的作用。回顾一下，母版页可用于定义站点上一组页面的通用布局。还要记住，`*.master` 文件定义了任意数量的内容占位符，内容页面可以将它们的自定义 UI 内容插入其中。最后，如你所见，Web Forms 主题引擎允许你以声明方式或编程方式将通用的 UI 外观应用于 Web 服务器上的小部件。

# 第 33 章

![image](img/image01666.jpeg)

## ASP.NET 状态管理技术

前两章重点介绍了 ASP.NET 页面及其包含的 Web 控件的组成和行为。本章在此基础上，通过研究 `Global.asax` 文件和底层 `HttpApplication` 类型的作用来进一步展开。正如你将看到的，`HttpApplication` 的功能允许你拦截大量事件，使你能够将 Web 应用程序视为一个 cohesive 的整体，而不是一组由母版页驱动的独立 `*.aspx` 文件。

除了研究 `HttpApplication` 类型之外，本章还讨论了状态管理这一重要主题。在这里，你将了解视图状态、会话和应用程序变量（包括应用程序缓存）、Cookie 数据以及 ASP.NET Profile API 的作用。

## 状态问题

在第 31 章的开头，我指出 Web 上的 HTTP 是一种*无状态*的线路协议。这一事实使得 Web 开发与构建可执行程序集的过程截然不同。例如，当你构建 Windows 桌面 UI 应用程序时，你可以放心，在 `Form` 派生类中定义的任何成员变量通常会一直存在于内存中，直到用户显式关闭可执行程序。

```
public partial class MainWindow : Window {
  // 状态数据！
  private string userFavoriteCar = "Yugo";
}
```

然而，在万维网环境中，你无法享受同样奢侈的假设。为了证明这一点，创建一个名为 `SimpleStateExample` 的新空 Web 站点项目，并插入一个新的 Web Form。在你的 `*.aspx` 文件的代码隐藏文件中，定义一个名为 `userFavoriteCar` 的页面级字符串变量，如下所示：

```
public partial class _Default : System.Web.UI.Page {
  // 状态数据？
  private string userFavoriteCar = "Yugo";

  protected void Page_Load(object sender, EventArgs e)
  {
  }
}
```

接下来，构建一个非常简单的 Web UI，如图 33-1 所示。

![9781484213339_Fig33-01.jpg](img/image02054.jpeg)

图 33-1.
```


