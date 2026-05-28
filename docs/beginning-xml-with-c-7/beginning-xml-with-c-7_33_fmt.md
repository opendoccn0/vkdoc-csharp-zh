# 涉及的程序集和命名空间

现在你已经对 ADO.NET 数据提供程序有了初步了解，让我们看看相关的命名空间。我们将只关注 SQL Server 数据提供程序和 OLEDB 数据提供程序，因为它们在许多业务应用程序中非常常用。这两个提供程序的所有数据访问类都位于程序集`System.Data.dll`中。有五个主要的命名空间与上述数据提供程序相关：

- `System.Data`命名空间提供所有数据提供程序通用的类和接口。例如，无论`DataSet`类是从 SQL Server 还是其他 OLEDB 数据库填充数据，它都是相同的。此命名空间还包含由所有数据提供程序实现的接口。

- `System.Data.Common`命名空间包含所有 .NET 数据提供程序共享的类。

- `System.Data.OleDb`命名空间包含与 OLEDB 数据提供程序相关的所有类。例如，有`OleDbConnection`、`OleDbCommand`和`OleDbParameter`等类。

- `System.Data.SqlClient`命名空间包含与 SQL Server 数据提供程序相关的所有类。例如，有`SqlConnection`、`SqlCommand`和`SqlParameter`等类。正如你将看到的，`OleDb`和`SqlClient`命名空间包含紧密匹配的类。

- `System.Data.SqlTypes`命名空间提供表示 SQL Server 中原生数据类型的类。例如，`SqlInt32`类表示 SQL Server 整数数据类型。这些类有助于在转换十进制或数字数据类型时防止精度损失。它们还有助于优化 .NET 数据类型和 SQL Server 数据类型之间的类型转换。