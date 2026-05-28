# 四、使用 ADO.NET 访问数据

ADO.NET 和它的前身 ADO 在促进使用微软技术构建的各种应用的直接数据访问方面有着悠久的历史。自从近十年前首次介绍 ADO.NET 以来，它已经发生了巨大的变化。然而，ADO.NET 最大的变化是增加了实体框架。针对本地提供者使用概念模型的能力已经抓住了想要使用。用于应用开发的. NET 框架。与概念模型的交互提供了程序员在应用中一直想要的抽象层次。此外，这还减少了程序员从不同来源获取数据时必须编写的代码行数，这使得该技术非常受欢迎。

在第 1 章中，你被简要介绍了 ADO.NET 的最新成员。在这一章中，我们将更深入地探讨 ADO.NET 的特性，但我们将避免讨论实体框架，因为它在第七章的[中有详细介绍。具体来说，我们将讨论以下内容:](07.html)

*   如何使用核心 ADO.NET 概念读取和修改数据库。

*   如何使用 DataSource 控件抽象查询数据库的过程，并以声明的方式使用 DataSet 和 DataReader 执行操作。

*   之间的不同数据类型映射。NET Framework 类型和本机数据库。

*   如何使用 ADO.NET 设计安全的数据访问层？

## ADO.NET 建筑

传统上，ADO.NET 是一个让应用连接到数据存储并执行数据查询和操作的平台。这并没有改变多少。然而，一项重要的投资已经投入到使 ADO.NET 更加智能，并通过各种选项更好地执行，以允许以不连续的方式处理数据。以前数据集是唯一可用的选项，现在有了实体框架，你有了很多选择。图 4-1 说明了 ADO.NET 的不同组成部分以及它们之间的关系。你可以在[第 1 章](01.html)中读到这些组件的概述。

![9781430243809_Fig04-01.jpg](img/9781430243809_Fig04-01.jpg)

[图 4-1。](#_Fig1)ADO.NET 组件

尽管 ADO.NET 自第一次发布以来已经有了很大的变化。NET Framework 1.0 之后，数据库提供商已经看到了主要涉及性能和安全性的微妙变化。Damien Foggon 所著的《ASP.NET 2.0 数据库入门:从新手到专家》一书(2006 年出版)详细介绍了。NET 框架 2.0。在本章中，我们将首先探索用于读取和修改数据库的 ADO.NET，然后我们将讨论。NET Framework 4.5 版本。

## 使用 ADO.NET 数据提供者读取和修改数据库

ADO.NET 中的数据提供者被设计用于对数据的快速只进只读访问，并且它们以插入、更新和删除的形式执行操作。通常，这些被称为 `CRUD` (创建、读取、更新和删除)操作。CRUD 操作可以通过内嵌查询或存储过程来执行。

![image](img/sq.jpg) **注意**对于相当复杂的查询，为了性能和安全性的好处，对 CRUD 操作使用存储过程是一个好主意。通过使用存储过程，您可以帮助防止 SQL 注入攻击，并且由于它们是在首次运行后预编译的，因此在后续的数据访问操作中会有性能提升。

有基于您用来访问数据的数据库驱动程序的本机提供程序。然而，它们都遵循一个通用的架构。图 4-2 说明了这一点。

![9781430243809_Fig04-02.jpg](img/9781430243809_Fig04-02.jpg)

[图 4-2。](#_Fig2)ADO.NET 提供商架构

该提供程序公开了连接、命令、DataReader 和 DataAdapter，让您可以对数据库执行 CRUD 操作。数据集是一种以与提供者无关的方式在内存中存储数据的方式。使用 DataSet，您可以操作内存中的数据，然后使用提供程序将更改推送到数据库。

## 数据集与 DataReader

由于 DataReader 是提供程序的一部分，因此以只进、只读方式访问数据时，它比 DataSet 更快。另一方面，数据集是将数据保存在内存中并对其执行操作的强大手段。数据集是应用的一个好选择，在这些应用中，您需要来自多个异构数据源的数据，并通过用户界面的交互对数据集执行更新。如果您正在寻找一种在应用中缓存大型数据快照的机制，这也是一个不错的选择。[图 4-3](#Fig3) 显示了如何将来自多个数据源的数据填充到数据集中，然后使用数据绑定控件显示在表示层。

![9781430243809_Fig04-03.jpg](img/9781430243809_Fig04-03.jpg)

[图 4-3。](#_Fig3)用来自多个数据源的数据填充的数据集

## 连接到数据库

使用提供程序访问数据的第一步是创建连接。连接是特定于提供者的。每个提供者都有一个由 `System.Data.Common` 名称空间公开的 `DbConnection` 对象的实现。`SqlConnection` 是 SQL 客户端提供程序的实现。

若要建立与 SQL Server 的连接，可以创建指定连接字符串参数的 `SqlConnection` 对象的实例。

```cs
readonly string ConnectionString = "Data Source=<database server name / address>;Initial Catalog=Store;Integrated Security=True";
        protected void Page_Load(object sender, EventArgs e)
        {

            using (SqlConnection con = new SqlConnection(ConnectionString))
            {
                con.Open();
            }
        }
```

![image](img/sq.jpg) **注意**连接字符串特定于提供者。

连接字符串信息通常存储在配置文件中，如应用配置文件或 Web 配置文件。标准应用/Web 配置文件架构支持存储不同提供者的连接字符串。

```cs
<configuration>
  <connectionStrings>
    <add name="ApplicationServices"
         connectionString="data source=<database server name / address>;Integrated Security=SSPI;AttachDBFilename=|DataDirectory|\<database file name>.mdf;User Instance=true"
         providerName="System.Data.SqlClient" />
  </connectionStrings>
```

连接信息也可以使用 `System.Data.SqlClient` 名称空间下的 `SqlConnectionStringBuilder` 类构建。它可以向现有的连接字符串添加附加的连接信息。如果需要基于用户输入构建连接，那么连接字符串生成器是一个好主意。它的设计是为了防止注射。您可以在配置文件中存储部分连接字符串，然后使用生成器根据提供程序设置附加属性。下面的代码演示了这一点:

```cs
SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder(
ConfigurationManager.ConnectionStrings["ApplicationServices"].ConnectionString);
            builder.DataSource = ".";
```

![image](img/sq.jpg) **注意**集成认证是连接数据库的首选方式。如果您必须使用数据库凭证，那么请确保将 `Persist Security Info` 属性设置为 false。此外，加密配置文件中的敏感凭据信息。您可以在 Visual Studio Tools 命令提示符中使用带有 `–pe` 开关的 `ASPNET_REGIIS` 命令来加密特定的配置节。这将在本章后面的“加密 Web 配置”一节中解释。

## 使用 SQL 凭证连接到数据库

`SqlCredential` 类是新引入的。NET 框架 4.5。它旨在以更安全的方式为 SQL Server 认证凭证提供一个 `SqlConnection` 实例。现在可以在连接字符串之外指定凭据。这是在应用中使用连接字符串的一种安全方式，以防您别无选择，只能使用 SQL 认证。

```cs
using (SqlConnection con = new SqlConnection(ConnectionString))
{
SecureString password = txtPassword.SecurePassword;
password.MakeReadOnly();
SqlCredential credential = new SqlCredential(txtUserName.Text, password);
con.Credential = credential;
con.Open();
}
```

# ADO.NET 连接与数据操作

## SqlConnection对象

`SqlConnection` 对象支持 .NET 框架 4.5。您可以使用此属性来指定 SQL 数据库认证凭据。

![image](img/sq.jpg) **注意** 密码设置为不可变的 `SecureString`。

## 异步连接

ADO.NET 广泛支持异步操作。您可以使用新的异步功能异步打开到数据库的连接。.NET 框架也将扩展到 ADO.NET 对象，使其拥有异步打开连接的方法。

```cs
readonly string ConnectionString = "Data Source=<database server name / address>;Initial Catalog=Store;Integrated Security=True";
protected async void ExecuteCommandAsync()
{
    using (SqlConnection con = new SqlConnection(ConnectionString))
    {
        await con.OpenAsync();
    }
}
```

异步 CRUD 操作在第 1 章中简要讨论过。

## 记录连接故障

ADO.NET 内置了对所有本地提供者的数据跟踪支持。`SqlConnection` 实例公开了一个 `ClientConnectionId` 属性，该属性可用于捕获关于连接失败的诊断信息。

![image](img/sq.jpg) **注意** 连接问题记录在扩展事件日志中。

## CRUD 操作命令

命令执行查询并返回结果集或修改数据库。每个提供者都有一个具体的 `DbCommand` 类实现（通用命令实现），允许执行参数化和内联查询。该命令可以使用 `select` 查询返回一个只进、只读的 `DataReader`，用于遍历结果集。为此使用了 `ExecuteReader` 方法。

```cs
readonly string GetReaderQuery = "SELECT RESULT FROM STORE";
protected void GetRecords()
{
    using (SqlConnection con = new SqlConnection(ConnectionString))
    {
        con.Open();
        SqlCommand command = new SqlCommand(GetReaderQuery, con);
        command.CommandType = CommandType.Text;
        var results = command.ExecuteReader();
        //....process results
    }
}
```

您可以使用 `SqlDataReader` 对象遍历结果并对数据执行有意义的操作。

```cs
if (results.HasRows)
{
    while (results.Read())
    {
        //Perform operations on data
    }
}
else
    results.Close();
```

## 用存储过程操作数据

Microsoft SQL Server 支持存储过程形式的存储查询。为了安全和性能，使用存储过程进行 CRUD 操作而不是使用内联查询是一个好主意，如前一节所述。

![image](img/sq.jpg) **注意** 内联查询总是容易受到注入攻击，所以要避免在代码中使用它们。

幸运的是，使用存储过程很容易。`DbCommand` 对象支持三种命令，存储过程就是其中之一。在前面的示例中，您只需替换命令类型，并在命令文本中使用存储过程名称。

```cs
readonly string GetReaderProcedure = "sp_GetResults";
protected void GetRecords()
{
    using (SqlConnection con = new SqlConnection(ConnectionString))
    {
        con.Open();
        SqlCommand command = new SqlCommand(GetReaderProcedure, con);
        command.CommandType = CommandType.StoredProcedure;
        var results = command.ExecuteReader();
        //....process results
    }
}
```

在 `SqlParameter` 的帮助下，命令执行可以参数化。`SqlCommand` 接受一组参数。下面的插入操作说明了这种用法：

```cs
readonly string GetNonQueryProcedure = "sp_InsertRecord";
protected void GetRecords()
{
    using (SqlConnection con = new SqlConnection(ConnectionString))
    {
        con.Open();
        SqlParameter param = new SqlParameter
        {
            ParameterName = "@StoreName",
            SqlDbType = SqlDbType.NVarChar,
            Direction = ParameterDirection.Input,
            Value = "Gadgets"
        };

        SqlCommand command = new SqlCommand(GetNonQueryProcedure, con);
        command.CommandType = CommandType.StoredProcedure;
        command.Parameters.Add(param);
        var result = command.ExecuteNonQuery();
    }
}
```

代码示例中另一个需要注意的重要构件是 `ExecuteNonQuery` 方法。它允许以插入、更新和删除的形式进行数据操作。（您可以在 Apress 网站 [`www.apress.com`](www.apress.com) 的源代码/下载区域找到本章的代码示例。）

![image](img/sq.jpg) **注** 如前所述，异步支持也被扩展到了 `DbCommand` 类。这转化为由 `DbCommand` 类公开的操作的等效异步方法。你在第一章中学到了这一点。

## 异步数据流

在第 1 章中，您学习了如何在 .NET 框架 4.5 下使用 ADO.NET 异步执行 CRUD 操作。此外，在第 2 章中，您了解了 SQL Server 2012 如何扩展其功能以支持大量非结构化数据的存储。如何通过您的 .NET 应用访问这些大量的数据？答案在于 .NET 框架 4.5 中新的异步数据流支持。您可以使用 `SqlClient` 提供程序中的流式支持来流式传输文档、媒体和图像。如果您在 SQL 中有一个表来捕获类型为 `VARBINARY` 的数据，那么您可以使用下面的命令来异步传输数据：

## 供应商工厂

当访问来自不同提供者的数据时，提供者工厂模式允许一个抽象层，允许您创建多个本地提供者的单个 `应用编程接口(API)` 实现。`System.Data.Common` 名称空间公开了通用的提供者类，如 `DbConnection` 和 `DbCommand`，它们由每个本地客户端提供者实现，如 `SqlClient`。名称空间 `System.Data.Common` 中的 `DbProviderFactory` 类也提供了本地提供者的通用实现方法。

上一节“CRUD 操作的命令”中显示的 `SqlCommand` 示例使用提供者工厂实现进行了修改，如下所示:

```cs
DbProviderFactory provider = DbProviderFactories.GetFactory("System.Data.SqlClient");
            using (DbConnection con = provider.CreateConnection())
            {
                con.ConnectionString = ConnectionString;
                con.Open();
                DbParameter param = provider.CreateParameter();
                param.ParameterName = "@StoreName";
                param.DbType = DbType.String;
                param.Direction = ParameterDirection.Input;
                param.Value = "Gadgets";

                DbCommand command = provider.CreateCommand();
                command.Connection = con;
                command.CommandText = GetReaderProcedure;
                command.CommandType = CommandType.StoredProcedure;
                command.Parameters.Add(param);
                var result = command.ExecuteReader();
            }
```

允许创建具体提供者类型的方法是 `DbProviderFactory` 类的 `CreateConnection` 和 `CreateCommand` 方法。因为 `SqlClient` 是示例中使用的提供者，它自然会返回 `SqlConnection` 和 `SqlCommand` 实例。

![image](img/sq.jpg) **注意** `connectionStrings` 配置部分支持一个 `providerName` 属性来存储特定于提供者的连接字符串。`SqlClient` 的提供商名称为 `System.Data.SqlClient`。

[图 4-4](#Fig4) 说明了工厂实现。

![9781430243809_Fig04-04.jpg](img/9781430243809_Fig04-04.jpg)

[图 4-4。](#_Fig4) `DbProviderFactory` 作为抽象工厂和本机提供者工厂实现

## 多个活动结果集

ADO.NET 允许使用 `多个活动结果集(MARS)` 在单个连接上执行批处理操作。如果没有这个特性，开发人员必须打开多个连接或使用游标来执行批处理操作。通过将连接字符串上的 `MultipleActiveResultSets` 属性设置为“true”，可以在连接上启用 MARS。当您希望一个特定查询的结果作为另一个查询的参数时，这非常有用。

下面的代码说明了这一点:

```cs
public async Task GetResourceStream() {
    using (SqlConnection connection = new SqlConnection(ConnectionString)) {
        await connection.OpenAsync();
        using (SqlCommand command = new SqlCommand("SELECT binaryData FROM ContentStore", connection)) {
            using (SqlDataReader reader = await command.ExecuteReaderAsync(CommandBehavior.SequentialAccess)) {
                if (await reader.ReadAsync()) {
                    if (!(await reader.IsDBNullAsync(0))) {
                        using (Stream data = reader.GetStream(0)) {
                            // await ...perform awaitable operation on data
                        }
                    }
                }
            }
        }
    }
}
```

注意带有 `SqlDataReader` 实例的 `GetStream` 方法，它返回一个流对象。这是对 .NET 框架 4.5 的新补充。此外，还有像 `GetTextReader` 和 `GetXmlReader` 这样的方法从 SQL Server 数据库中检索文本和 XML 流。

```cs
readonly string ConnectionString = "Data Source=.;Initial Catalog=Store;Integrated Security=True;MultipleActiveResultSets=True";
readonly string GetProducts = "SELECT ProductName FROM Store WHERE StoreName=@StoreName";
readonly string GetStores = "SELECT StoreName FROM Store";
protected void GetRecords()
{
    DbProviderFactory provider = DbProviderFactories.GetFactory("System.Data.SqlClient");
    using (DbConnection con = provider.CreateConnection())
    {
        con.ConnectionString = ConnectionString;
        con.Open();
        DbCommand storeCommand = provider.CreateCommand();
        storeCommand.CommandText = GetStores;
        storeCommand.CommandType = CommandType.Text;
        using (var storeResults = storeCommand.ExecuteReader())
        {
            while (storeResults.Read())
            {
                DbDataAdapter productAdapter = provider.CreateDataAdapter();
                DbParameter param = provider.CreateParameter();
                param.ParameterName = "@StoreName";
                param.DbType = DbType.String;
                param.Direction = ParameterDirection.Input;
                param.Value = storeResults["StoreName"].ToString();

                //This requires MARS
                DbCommand productCommand = provider.CreateCommand();
                productCommand.Connection = con;
                productCommand.CommandText = GetProducts;
                productCommand.CommandType = CommandType.Text;
                productCommand.Parameters.Add(param);
                productAdapter.SelectCommand = productCommand;
                DataSet products = new DataSet();
                productAdapter.Fill(products, "products");
            }
        }
    }
}
```

该代码使用来自 provider factories 部分的示例，并操纵它将一个查询的结果提供给另一个查询。请注意，第二个命令执行需要启用 MARS。

## 数据集、数据适配器和数据源控件

数据集代表独立于源的数据的内存快照。这使您能够从多个数据源获取数据，执行内存中的操作，然后将它们更新回各自的数据存储中。这是 ADO.NET 的一大特色。但是，在应用中使用数据集时，必须注意一些注意事项。不正确的使用会损害性能，而不是提高性能。

由于数据集是断开连接的，并且可以保存整组表、约束和关系，因此使用数据集会带来性能成本。建议通过在查询中有选择地引入条件来限制要用来填充数据集的记录数。

ADO.NET `DataAdapter` 控制数据集和它们的源之间的交互。对于数据检索，`DataAdapter` 实例提供了非常重要的 `Fill` 方法，它执行 `Select command` 并用必要的数据填充数据集。将前面代码示例中使用的 `GetRecords` 方法修改为使用 `DataAdapter`，如下所示：

```cs
using (DbConnection con = provider.CreateConnection())
{
    con.ConnectionString = ConnectionString;
    DbDataAdapter adapter = provider.CreateDataAdapter();
    DbParameter param = provider.CreateParameter();
    param.ParameterName = "@StoreName";
    param.DbType = DbType.String;
    param.Direction = ParameterDirection.Input;
    param.Value = "Gadgets";

    DbCommand command = provider.CreateCommand();
    command.Connection = con;
    command.CommandText = GetReaderProcedure;
    command.CommandType = CommandType.StoredProcedure;
    command.Parameters.Add(param);
    adapter.SelectCommand = command;
    DataSet store = new DataSet();
    adapter.Fill(store, "stores");
```

您可能会注意到这里的一个重要变化是没有了 `con.Open()`。`Fill` 方法隐含地能够打开和关闭连接。

![image](img/sq.jpg)
**注意** `SqlDataAdapter` `Fill` 方法有一个重载的实现，您可以用它来分页查询结果。您可以指定当前索引和页面大小(每页要提取的记录数)。

数据集可以由来自多个来源的数据填充，每个来源通过不同的提供者连接。您可以在数据集中的数据快照之间建立关系，并绑定到控件以进行显示或操作。数据集也是序列化友好的，这使它们成为开发人员的首选。

现在数据已经加载到数据集中，您希望向用户显示数据，并允许他们执行修改。ASP.NET 支持 `DataSource` 控件，这些控件充当数据绑定控件和提供者之间的中介，并完成将控件与数据源连接起来以进行数据检索和操作的所有繁重工作。使用 `DataSource` 控件，您不需要编写所有的管道代码来从数据源获取数据并将其绑定到控件。使用声明性标记语法，数据源控件可以解决这个问题。

如图[图 4-5](#Fig5) 所示，有几个数据源控件。然而，这一章中特别有趣的是 `SqlDataSource` 控件。它允许从不同的 SQL 数据提供者(如 SqlClient、OracleClient 等)获取和修改数据。

![9781430243809_Fig04-05.jpg](img/9781430243809_Fig04-05.jpg)

[图 4-5。](#_Fig5) 数据源控件

# ASP.NET数据源控件与安全数据访问

![image](img/sq.jpg) `注意`数据源控件会处理来自不同提供者的急需的抽象，而不会强迫你写很多代码。

ASPX 页面中的以下代码说明了`SqlDataSource`控件的用法:

```cs
<form id="form1" runat="server">

      <asp:SqlDataSource
          id="SqlDataSource1"
          runat="server"
          DataSourceMode="DataSet"
          ConnectionString="<%$ ConnectionStrings:ApplicationServices%>"
          SelectCommand="SELECT Content FROM Store"
          UpdateCommand="Update Store SET Content=@Content WHERE StoreId=@StoreId">
      </asp:SqlDataSource>

    </form>
```

虽然可以使用代码对控件进行编程，但声明性语法使其使用起来非常直观。这里需要注意的一个重要属性是`DataSourceMode`。它可以设置为 DataSet 或 DataReader，具体取决于您对数据检索和修改的要求。DataSource 控件被绑定到一个视图控件，该视图控件具有视图控件上的`DataSourceID`属性(在我们的示例中是`GridView`)。

```cs
<asp:GridView
          id="GridView1"
          runat="server"
          AutoGenerateColumns="False"
          DataKeyNames="StoreId"
          AutoGenerateEditButton="True"
          DataSourceID="SqlDataSource1">
          <columns>
              <asp:BoundField HeaderText="Content" DataField="Content" />
          </columns>
      </asp:GridView>
```

使用带有`SqlDataSource`的存储过程也相当简单。要设置的重要属性是命令类型。对于`SelectCommand`属性，将`SelectCommandType`设置为`StoredProcedure`。此外，还可以为存储过程指定参数。`SqlDataSource`的一个有趣特性是它可以接受来自不同来源的参数，比如查询字符串、表单变量、会话或 cookies。

```cs
<asp:QueryStringParameter
                    ConvertEmptyStringToNull="True"
                    DefaultValue="string"
                    Direction="Input"
                    Name="StoreId"
                    QueryStringField="StoreId"
                    Type="String"
                />
```

除了`SqlDataSource`控件，我们将在适当的时候广泛地使用`EntityDataSource`来连接到使用实体框架的概念模型，并且我们将通过数据绑定控件执行 CRUD 操作。

对 ADO.NET 一些核心特性的简短讨论到此结束。您可能已经在多本关于. NET 多个版本的书籍中发现了这些主题。但是，在继续学习一些与 ASP.NET 和数据库相关的更有趣的概念之前，稍微复习一下也无妨。接下来，我们将看看不同提供者中的各种数据类型映射，以及我们如何处理映射产生的问题。NET 类型转换为本机数据库类型。

## 数据类型映射

数据类型。NET 以 *为代表的通用类型系统(CTS)* 。CTS 公开的类型不会自动转换成本地数据库理解的类型，因此 ADO.NET 必须显式或隐式地进行映射。每个数据提供程序都公开表示它们所连接的数据库的类型。例如，SQL Server 的相关类型可以在`System.Data.SqlTypes`名称空间下找到。他们比本地人更快更安全。NET 类型，因为它们可以防止任何转换问题。[图 4-6](#Fig6) 展示了 SQL Server 和之间一些重要的数据类型映射。NET Framework 类型及其在提供程序中的等效枚举。

![9781430243809_Fig04-06.jpg](img/9781430243809_Fig04-06.jpg)

[图 4-6。](#_Fig6)SQL Server 和之间的数据类型映射。NET 框架

## 浮点数精度

这可能是映射中唯一的异常值。NET 类型转换为数据库类型，而不考虑提供程序。浮点数不能以真正的二进制形式表示，因此在从 SQL 类型转换到。NET，反之亦然。因此，在存储像小数这样的浮点数据时，使用固定的精度是一个好主意。

## 安全数据访问

带有安全漏洞的设计糟糕的数据访问层是您最不希望应用出现的情况。虽然 ADO.NET 有几个安全措施来保护您的数据，一个好的设计是绝对必要的，以防止破坏，甚至通过盗窃您的至关重要的数据丢失。本节阐述了一些最佳实践，旨在确保只有获得授权的用户才能安全地访问数据。

应用安全性在多个级别上执行，从应用代码(代码访问安全性)开始，一直到数据库(安全模式、基于角色的访问)。出于本书的目的，我们将讨论如何保护您的 ADO.NET 数据访问实现。

### 访问 SQL 数据库的权限

Web 应用在访问数据库的方式上略有不同。访问数据库的帐户不同于使用系统的用户。创建一个 Windows 服务帐户并为其分配数据库权限是一个很好的做法。此服务帐户应该设置为 web 应用的应用池标识。[图 4-7](#Fig7) 向您展示了如何设置应用池标识。

![9781430243809_Fig04-07.jpg](img/9781430243809_Fig04-07.jpg)

[图 4-7。](#_Fig7)将应用池标识设置为 Windows 服务帐户

应该为集成安全性设置您在`Web.config`文件中的连接字符串。避免使用 SQL 凭据访问数据库。在最坏的情况下，如果您的 web 服务器受到威胁，您的数据库仍然不会受到攻击。但是，如果您没有使用集成安全性的选择，然后考虑使用前面的“使用 ADO.NET 数据提供者读取和修改数据库”一节中所示的`SqlConnectionStringBuilder`类在运行时传递 SQL 凭证

### 加密 Web 配置

ASP.NET 允许您加密`Web.config`文件中的配置部分，以进一步加强应用的安全性。您可以使用带有–`pe`开关的`ASPNET_REGIIS`命令来加密配置节。以下代码说明了如何加密`connectionStrings`配置部分:

```cs
aspnet_regiis –pe "connectionStrings" –site "Content Store Site"  –app "/ContentStore" –prov "RsaProtectedConfigurationProvider"
```

您可以使用–`prov`开关指定要用来加密配置节的提供程序。也可以通过继承框架中可用的自定义提供程序来编写自己的提供程序。加密后，`Web.config`文件中的`connectionString`配置部分将如下所示:

```cs
<connectionStrings configProtectionProvider="RsaProtectedConfigurationProvider">
  <EncryptedData>
    <CipherData>
      <CipherValue>HoAwE/Cl+sBAAAAH2... </CipherValue>
    </CipherData>
  </EncryptedData>
</connectionStrings>
```

您可以使用–`pd`开关来解密您的配置节。

### 使用注入防止漏洞利用

脚本和 SQL 注入是攻击网站最常见的方式。在某些方面，ASP.NET 有内置的安全机制，比如表单输入验证，来防止这种攻击。ASP.NET 验证表单输入，如果确定用户输入了脚本块或恶意内容，就会引发框架异常。每个 ASPX 页面都有一个执行这项检查的`ValidateRequest`属性，默认情况下它是启用的。除非你有绝对的把握，否则你不应该将它设置为“假”。[图 4-8](#Fig8) 显示了页面中的属性设置。

![9781430243809_Fig04-08.jpg](img/9781430243809_Fig04-08.jpg)

[图 4-8。](#_Fig8)验证页面输入请求

## ASP.NET 4.5 请求验证与数据访问安全

![image](img/sq.jpg) **注意**ASP.NET 4.5 有一个新特性叫做延迟请求验证，可以让你有选择地读取未验证的请求数据。您可以通过将 HTTP 运行时的`requestValidationMode`属性设置为`4.5`（`<httpRuntime requestValidationMode="4.5" />`）来实现这一点。这将导致只为被访问的值调用验证(例如，通过使用`Request.Form`集合)。此外，`HttpRequest`对象现在有了一个`Unvalidated`属性，可以用来访问未经验证的原始请求数据。

但是，为了保护您的应用，您还必须做出一些设计决策。防止 SQL 注入攻击的最佳实践是避免内联查询，使用参数化查询，或者更好的做法是使用存储过程。对于脚本漏洞，请确保在显示字符串内容和接受可能包含 HTML 脚本的字符串数据时应用了适当的 HTML 编码。为此，您可以使用`HttpServerUtility.HtmlEncode`方法。

```cs
Server.HtmlEncode(content);
```

此外，在将从输入表单捕获的值传输到数据库之前，还应该执行适当的转换操作。每一个.NET Framework 类型公开一个`TryParse`方法，如果转换操作成功，该方法返回“true”。这是优于直接强制转换的首选方法，直接强制转换会引发异常。在选择操作中，还应该对用于检索唯一记录的关键参数执行空值检查。

## 异常处理

试图访问您的数据库的黑客可以使用异常信息来找到更多关于数据源的信息。因此，不要将特定于数据库的错误暴露给客户端应用是非常重要的。确保 SQL 异常得到处理和记录，并且只将必要的异常信息传播回客户端应用。

## 用于处理内存中敏感信息的安全字符串

.NET Framework 有一个从`System.String`实现的`SecureString`类，默认是加密的。您可以使用`SecureString`对象的实例来处理内存中的敏感信息。上一节“使用 SQL 凭证连接到数据库”中的示例演示了`SecureString`的用法。`SecureString`还有一个`MakeReadOnly`方法，可以用来使实例不可变。

## 微软 SQL Server 2012 扩展保护

Microsoft SQL Server 2008 R2 首次推出了扩展保护功能。它在攻击者充当客户端并针对数据库进行认证的情况下提供保护。攻击者可以欺骗客户端，使其产生连接到服务的错觉，同时将客户端重定向到攻击者设置的 DNS 和 IP。SQL Server 通过通道和服务绑定实现了扩展保护。在通道绑定中，传输层安全性是为了确保客户端和 SQL Server 实例之间的安全连接。在服务绑定中，SQL Server 实例使用客户端的服务主体名称(SPN)来验证客户端的真实性。`SPN`不能被中继，从而防止攻击者代表客户端进行攻击。

## 摘要

本章的主要目标是将焦点带回 ADO.NET 的核心概念，其中一些你可能已经知道了。本章还讨论了框架多次迭代中的增强。

您在本章开始时概述了 ADO.NET 的不同组件，以及在数据库上执行 CRUD 操作时核心组件是如何参与的。您还了解了 DataSource 控件如何通过使用简单的声明性标记语法来最大限度地减少数据库操作所需的代码量。最后，您还了解了如何保护您的数据访问层。

下一章关注的是语言集成查询(LINQ)以及它如何革新了框架操作数据的方式。