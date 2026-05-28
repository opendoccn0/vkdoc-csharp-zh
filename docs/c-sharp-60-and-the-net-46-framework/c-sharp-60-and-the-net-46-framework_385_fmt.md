# 使用接口抽象化数据提供程序

至此，你应该对所有 .NET 数据提供程序中的常见功能有了更好的了解。请记住，即使实现类型的确切名称在不同数据提供程序之间有所不同，你也可以以类似的方式针对这些类型进行编程——这就是基于接口的多态性的美妙之处。例如，如果你定义了一个接受 `IDbConnection` 参数的方法，你可以传入任何 ADO.NET 连接对象，如下所示：

```csharp
public static void OpenConnection(IDbConnection cn)
{
  // 为调用方打开传入的连接。
  connection.Open();
}
```

**注意：** 接口并非严格必需；你可以使用抽象基类（例如 `DbConnection`）作为参数或返回值来实现相同级别的抽象。

成员返回值也是如此。例如，考虑以下简单的 C# 控制台应用程序项目（名为 `MyConnectionFactory`），它允许你根据自定义枚举的值获取特定的连接对象。出于诊断目的，你只需使用反射服务打印底层连接对象，然后输入以下代码：

```csharp
using System;
using static System.Console;
// 需要这些来获取通用接口的定义，
// 以及用于测试的各种连接对象。
using System.Data;
using System.Data.SqlClient;
using System.Data.Odbc;
using System.Data.OleDb;

namespace MyConnectionFactory
{
  // 可能的提供程序列表。
  enum DataProvider
  { SqlServer, OleDb, Odbc, None }

  class Program
  {
    static void Main(string[] args)
    {
        WriteLine("**** 非常简单的连接工厂 *****\n");
        // 获取特定连接。
        IDbConnection myConnection = GetConnection(DataProvider.SqlServer);
        WriteLine($"你的连接是 {myConnection.GetType().Name}");
        // 打开、使用并关闭连接...
        ReadLine();
    }

    // 此方法根据 DataProvider 枚举的值返回特定的连接对象。
    static IDbConnection GetConnection(DataProvider dataProvider)
    {
        IDbConnection connection = null;
        switch (dataProvider)
        {
            case DataProvider.SqlServer:
                connection = new SqlConnection();
                break;
            case DataProvider.OleDb:
                connection = new OleDbConnection();
                break;
            case DataProvider.Odbc:
                connection = new OdbcConnection();
                break;
        }
        return connection;
    }
  }
}
```

![Image](img/image01664.jpeg) **注意** Visual Studio 2015 引入了 `use static`。通过将 `use static System.Console;` 添加到其他 `using` 语句中，你可以直接编写 `WriteLine("some text")`，而无需编写 `Console.WriteLine("some text")`。对于本章及后续章节中的所有控制台项目，我将通过在文件顶部添加 `using static System.Console;` 来使用更简短的版本。

使用 `System.Data` 的通用接口（或者，就此而言，`System.Data.Common` 的抽象基类）的好处在于，你更有可能构建一个能够随时间演变的灵活代码库。例如，今天你可能正在构建一个针对 Microsoft SQL Server 的应用程序；然而，你的公司几个月后可能会切换到不同的数据库。如果你构建的解决方案硬编码了 `System.Data.SqlClient` 中特定于 Microsoft SQL Server 的类型，那么当后端数据库管理系统发生变化时，你显然需要编辑、重新编译并重新部署程序集。

## 使用应用程序配置文件提高灵活性

为了提高 ADO.NET 应用程序的灵活性，你可以加入一个客户端 `*.config` 文件，该文件在 `<appSettings>` 元素中使用自定义键值对。回顾第 14 章，你可以通过使用 `System.Configuration` 命名空间中的类型，以编程方式获取存储在 `*.config` 文件中的自定义数据。例如，假设你在配置文件中指定了一个数据提供程序值，如下例所示：

```xml
<configuration>
  <appSettings>
    <!-- 此键值映射到我们的枚举值之一。 -->
    <add key="provider" value="SqlServer"/>
  </appSettings>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6"/>
  </startup>
</configuration>
```

有了这个，你可以更新 `Main()` 以编程方式获取底层数据提供程序。这样做实际上构建了一个*连接对象工厂*，它允许你更改提供程序，而无需重新编译代码库（只需更改 `*.config` 文件）。以下是 `Main()` 的相关更新：

```csharp
static void Main(string[] args)
{
    WriteLine("**** 非常简单的连接工厂 *****\n");
    // 读取提供程序键。
    string dataProviderString = ConfigurationManager.AppSettings["provider"];
    // 将字符串转换为枚举。
    DataProvider dataProvider = DataProvider.None;
    if (Enum.IsDefined(typeof(DataProvider), dataProviderString))
    {
        dataProvider = (DataProvider)Enum.Parse(typeof(DataProvider), dataProviderString);
    }
    else
    {
        WriteLine("抱歉，没有此提供程序！");
        ReadLine();
        return;
    }
    // 获取特定连接。
    IDbConnection myConnection = GetConnection(dataProvider);
    WriteLine($"你的连接是 {myConnection?.GetType().Name ?? "无法识别的类型"}");
    // 打开、使用并关闭连接...
    ReadLine();
}
```

![Image](img/image01664.jpeg) **注意** 要使用 `ConfigurationManager` 类型，请确保添加对 `System.Configuration.dll` 程序集的引用，并导入 `System.Configuration` 命名空间。

至此，你已经编写了一些 ADO.NET 代码，这些代码允许你动态指定底层连接。然而，一个明显的问题是，这种抽象仅在 `MyConnectionFactory.exe` 应用程序内部使用。如果你将此示例重构为 .NET 代码库（例如 `MyConnectionFactory.dll`），你将能够构建任意数量的客户端，这些客户端可以使用抽象层获取各种连接对象。

然而，获取连接对象只是使用 ADO.NET 的一个方面。要构建一个有价值的数据提供程序工厂库，你还需要考虑命令对象、数据读取器、数据适配器、事务对象以及其他以数据为中心的类型。构建这样的代码库不一定困难，但需要大量的代码和时间。

自 .NET 2.0 发布以来，雷德蒙德的好心人已经将此功能直接构建到 .NET 基类库中。稍后你将研究这个正式的 API；不过，首先你需要创建一个自定义数据库，以便在本章（以及后续许多章节）中使用。

![Image](img/image01664.jpeg) **源代码** 你可以在第 21 章子目录中找到 `MyConnectionFactory` 项目。