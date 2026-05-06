# 数据库交互与数据访问

本章到目前为止的所有数据库交互示例都只打开了连接并使用它们检索数据。这只是使用数据库的一部分；一个数据访问框架除非完全支持创建、读取、更新和删除（CRUD）功能，否则不会有太大用处。接下来，你将学习如何使用对`ExecuteNonQuery()`的调用来实现这一点。

首先创建一个名为`AutoLot.Dal`的新 C#类库项目（`AutoLot.Dal`是*AutoLot 数据访问层*的缩写），删除默认的类文件，并将`Microsoft.Data.SqlClient`包添加到项目中。向项目添加一个名为`GlobalUsings.cs`的新类文件，并将该文件更新为以下全局 using 语句：

```
global using System.Data;
global using System.Reflection;
global using Microsoft.Data.SqlClient;
```

在构建将执行数据操作的类之前，我们将首先创建一个 C#类，该类表示`Inventory`表中的一条记录及其相关的`Make`信息。

## 创建`Car`和`CarViewModel`类

现代数据访问库使用类（通常称为*模型或实体*）来表示和传输数据库中的数据。此外，类可用于表示数据的视图，该视图组合两个或多个表以使数据更有意义。实体类用于直接处理数据库（用于更新语句），而视图模型类用于以有意义的方式显示数据。你将在下一章中看到，这些概念是对象关系映射器（ORM）如 Entity Framework Core 的基础，但现在，你只需创建一个模型（用于原始库存行）和一个视图模型（将库存行与`Makes`表中的相关数据组合）。向项目添加一个名为`Models`的新文件夹，并添加两个新文件，分别命名为`Car.cs`和`CarViewModel.cs`。将代码更新为以下内容：

```csharp
//Car.cs
namespace AutoLot.Dal.Models;

public class Car
{
    public int Id { get; set; }
    public int MakeId { get; set; }
    public string Color { get; set; }
    public string PetName { get; set; }
    public byte[] TimeStamp {get;set;}
}

//CarViewModel.cs
namespace AutoLot.Dal.Models;

public class CarViewModel : Car
{
    public string Make { get; set; }
}
```

这些类将很快被使用，但首先，将`AutoLot.Dal.Models`命名空间添加到`GlobalUsings.cs`文件中：

```
global using System.Data;
global using System.Reflection;
global using Microsoft.Data.SqlClient;
global using AutoLot.Dal.Models;
```

## 添加`InventoryDal`类

接下来，添加一个名为`DataOperations`的新文件夹。在此新文件夹中，添加一个名为`InventoryDal.cs`的新类，并将该类更改为`public`。此类将定义各种成员以与`AutoLot`数据库的`Inventory`表进行交互。

### 添加构造函数

创建一个接受字符串参数（`connectionString`）的构造函数，并将该值分配给类级变量。接下来，创建一个无参构造函数，该构造函数将默认连接字符串传递给另一个构造函数。这使得调用代码能够更改默认连接字符串。相关代码如下：

```csharp
namespace AuoLot.Dal.DataOperations;

public class InventoryDal
{
    private readonly string _connectionString;

    public InventoryDal() : this(
        @"Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot;Encrypt=False;")
    {
    }

    public InventoryDal(string connectionString)
        => _connectionString = connectionString;
}
```

### 打开和关闭连接

接下来，添加一个类级变量来保存将由数据访问代码使用的连接。同时，添加两个方法，一个用于打开连接（`OpenConnection()`），另一个用于关闭连接（`CloseConnection()`）。在`CloseConnection()`方法中，检查连接的状态，如果未关闭，则在连接上调用`Close()`。代码清单如下：

```csharp
private SqlConnection _sqlConnection = null;

private void OpenConnection()
{
    _sqlConnection = new SqlConnection
    {
```


```csharp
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

为简洁起见，`InventoryDal` 类中的大多数方法不会使用 `try/catch` 块来处理可能的异常，也不会抛出自定义异常来报告执行过程中的各种问题（例如，格式错误的连接字符串）。如果你要构建一个工业级的数据访问库，你绝对应该使用结构化异常处理技术（如[第 7 章](https://doi.org/10.1007/978-1-4842-7869-7_7)所述）来处理任何运行时异常。

## 添加 `IDisposable`

将 `IDisposable` 接口添加到类定义中，如下所示：

```csharp
public class InventoryDal : IDisposable
{
    ...
}
```

## 第 20 章 ■ 使用 ADO.NET 进行数据访问

接下来，实现可释放模式，在 `SqlConnection` 对象上调用 `Dispose` 方法。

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

## 添加选择方法

首先，结合你已经了解的 `Command` 对象、`DataReader` 和泛型集合的知识，从 `Inventory` 表中获取记录。正如本章前面所述，数据提供者的数据读取器对象允许通过 `Read()` 方法使用只读、只进机制选择记录。在此示例中，`DataReader` 上的 `CommandBehavior` 属性被设置为在读取器关闭时自动关闭连接。`GetAllInventory()` 方法返回一个 `List<CarViewModel>` 来表示 `Inventory` 表中的所有数据。

```csharp
public List<CarViewModel> GetAllInventory()
{
    OpenConnection();

    // 这将保存记录。
    List<CarViewModel> inventory = new List<CarViewModel>();

    // 准备命令对象。
    string sql =
        @"SELECT i.Id, i.Color, i.PetName,m.Name as Make
          FROM Inventory i
          INNER JOIN Makes m on m.Id = i.MakeId";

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
        inventory.Add(new CarViewModel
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

下一个选择方法根据 `CarId` 获取单个 `CarViewModel`。

```csharp
public CarViewModel GetCar(int id)
{
    OpenConnection();

    CarViewModel car = null;

    // 出于安全原因，应使用参数
    string sql =
        $@"SELECT i.Id, i.Color, i.PetName,m.Name as Make
           FROM Inventory i
           INNER JOIN Makes m on m.Id = i.MakeId
           WHERE i.Id = {id}";

    using SqlCommand command =
        new SqlCommand(sql, _sqlConnection)
        {
            CommandType = CommandType.Text
        };

    SqlDataReader dataReader =
        command.ExecuteReader(CommandBehavior.CloseConnection);

    while (dataReader.Read())
    {
        car = new CarViewModel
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

> **注意** 像这样将用户输入直接接受为原始 SQL 语句通常是一种不良做法。本章后面将更新此代码以使用参数。

## 第 20 章 ■ 使用 ADO.NET 进行数据访问

## 插入新车

向 `Inventory` 表中插入新记录非常简单：根据用户输入格式化 SQL `Insert` 语句，打开连接，使用命令对象调用 `ExecuteNonQuery()`，然后关闭连接。你可以通过向 `InventoryDal` 类型添加一个名为 `InsertAuto()` 的公共方法来查看其实际效果，该方法接受三个参数，分别对应 `Inventory` 表的非标识列（`Color`、`Make` 和 `PetName`）。你使用这些参数来格式化一个字符串类型，以插入新记录。


最后，使用你的`SqlConnection`对象来执行 SQL 语句。

```csharp
public void InsertAuto(string color, int makeId, string petName)
{
    OpenConnection();
    // Format and execute SQL statement.
    string sql = $"Insert Into Inventory (MakeId, Color, PetName) Values ('{makeId}', '{color}', '{petName}')";
    // Execute using our connection.
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.CommandType = CommandType.Text;
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

上述方法接受三个`Car`的值，只要调用代码按正确顺序传递值即可正常工作。更好的方法是使用`Car`来创建一个强类型方法，确保所有属性按正确顺序传入方法。

## 创建强类型的`InsertCar()`方法

在`InventoryDal`类中添加另一个接受`Car`作为参数的`InsertAuto()`方法，如下所示：

```csharp
public void InsertAuto(Car car)
{
    OpenConnection();
    // Format and execute SQL statement.
    string sql = "Insert Into Inventory (MakeId, Color, PetName) Values " +
                 $"('{car.MakeId}', '{car.Color}', '{car.PetName}')";
    // Execute using our connection.
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.CommandType = CommandType.Text;
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

## 添加删除逻辑

删除现有记录与插入新记录一样简单。与创建`InsertAuto()`代码时不同，这次你将了解一个重要的`try/catch`作用域，它处理尝试删除`Customers`表中当前为个人订购的汽车的可能性。外键的默认`INSERT`和`UPDATE`选项默认会阻止删除链接表中的相关记录。当这种情况发生时，会抛出`SqlException`。一个真实的程序会智能地处理该错误；然而，在此示例中，你只是抛出一个新的异常。将以下方法添加到`InventoryDal`类中：

```csharp
public void DeleteCar(int id)
{
    OpenConnection();
    // Get ID of car to delete, then do so.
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
            Exception error = new Exception("Sorry! That car is on order!", ex);
            throw error;
        }
    }
    CloseConnection();
}
```

## 添加更新逻辑

当涉及到更新`Inventory`表中的现有记录时，首先要决定的是允许调用者更改什么，无论是汽车的颜色、宠物名称、制造商，还是所有这些。一种让调用者完全灵活的方法是定义一个接受`string`类型来表示任何 SQL 语句的方法，但这充其量是有风险的。

理想情况下，你希望有一组方法，允许调用者以多种方式更新记录。然而，对于这个简单的数据访问库，你将定义一个单一方法，允许调用者更新给定汽车的宠物名称，如下所示：

```csharp
public void UpdateCarPetName(int id, string newPetName)
{
    OpenConnection();
    // Get ID of car to modify the pet name.
    string sql = $"Update Inventory Set PetName = '{newPetName}' Where Id = '{id}'";
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

## 使用参数化命令对象

目前，`InventoryDal`类型的插入、更新和删除逻辑对每个 SQL 查询都使用硬编码的字符串字面量。使用*参数化查询*，SQL 参数是对象，而不是简单的文本块。以更面向对象的方式处理 SQL 查询有助于减少拼写错误（得益于强类型属性）；此外，参数化查询通常比字面 SQL 字符串执行得更快，因为它们只解析一次（而不是每次将 SQL 字符串分配给`CommandText`属性时都解析）。



参数化查询也有助于防范 SQL 注入攻击（一种众所周知的数据访问安全问题）。

为了支持参数化查询，ADO.NET 命令对象维护了一个独立的参数对象集合。默认情况下，该集合为空，但你可以插入任意数量的参数对象，这些对象映射到 SQL 查询中的*占位符参数*。当你希望将 SQL 查询中的参数与命令对象的参数集合中的成员关联时，可以在 SQL 文本参数前加上 `@` 符号（至少在使用 Microsoft SQL Server 时如此；并非所有 DBMS 都支持此表示法）。

## 使用 `DbParameter` 类型指定参数

在构建参数化查询之前，你需要熟悉 `DbParameter` 类型（它是提供程序特定参数对象的基类）。该类维护了许多属性，允许你配置参数的名称、大小和数据类型，以及其他特征，包括参数的方向。表 20-6 描述了 `DbParameter` 类型的一些关键属性。

**表 20-6.** `DbParameter` 类型的关键成员

| 属性 | 含义 |
| --- | --- |
| `DbType` | 获取或设置参数的原生数据类型，表示为 CLR 数据类型 |
| `Direction` | 获取或设置参数是仅输入、仅输出、双向还是返回值参数 |
| `IsNullable` | 获取或设置参数是否接受 null 值 |
| `ParameterName` | 获取或设置 `DbParameter` 的名称 |
| `Size` | 获取或设置数据的最大参数大小（以字节为单位）；仅对文本数据有用 |
| `Value` | 获取或设置参数的值 |

现在，让我们看看如何通过重新设计 `InventoryDal` 方法来使用参数，从而填充命令对象的 `DBParameter` 兼容对象集合。

## 更新 `GetCar` 方法

`GetCar()` 方法的原始实现在构建用于检索汽车数据的 SQL 字符串时使用了 C# 字符串插值。要更新此方法，请按如下方式创建一个具有适当值的 `SqlParameter` 实例：

```
SqlParameter param = new SqlParameter
{
    ParameterName = "@carId",
    Value = id,
    SqlDbType = SqlDbType.Int,
    Direction = ParameterDirection.Input
};
```

`ParameterName` 值必须与 SQL 查询中使用的名称匹配（你接下来将更新该名称），类型必须与数据库列类型匹配，方向取决于参数是用于将数据*发送到*查询（`ParameterDirection.Input`）还是用于从查询*返回*数据（`ParameterDirection.Output`）。参数也可以定义为输入/输出或作为返回值（例如，来自存储过程）。

接下来，更新 SQL 字符串以使用参数名称（`"@carId"`）而不是 C# 字符串插值结构（`"{id}"`）。

```
string sql =
@"SELECT i.Id, i.Color, i.PetName,m.Name as Make
FROM Inventory i
INNER JOIN Makes m on m.Id = i.MakeId
WHERE i.Id = @CarId";
```

最后的更新是将新参数添加到命令对象的 `Parameters` 集合中。

```
command.Parameters.Add(param);
```

## 更新 `DeleteCar` 方法

同样，`DeleteCar()` 方法的原始实现使用了 C# 字符串插值。要更新此方法，请按如下方式创建一个具有适当值的 `SqlParameter` 实例：

```
SqlParameter param = new SqlParameter
{
    ParameterName = "@carId",
    Value = id,
    SqlDbType = SqlDbType.Int,
    Direction = ParameterDirection.Input
};
```

接下来，更新 SQL 字符串以使用参数名称（`"@carId"`）。

```
string sql = "Delete from Inventory where Id = @carId";
```

最后的更新是将新参数添加到命令对象的 `Parameters` 集合中。

```
command.Parameters.Add(param);
```

## 更新 `UpdateCarPetName` 方法

此方法需要两个参数，一个用于汽车 Id，另一个用于新的 PetName。第一个



##### 第 20 章：使用 ADO.NET 进行数据访问

`parameter`的创建方式与前两个示例相同（只是变量名不同），第二个参数则创建了一个映射到数据库`NVarChar`类型（来自`Inventory`表的`PetName`字段类型）的参数。请注意，这里设置了`Size`值。确保该大小与数据库字段大小一致非常重要，以免在执行命令时出现问题。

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

接下来，更新 SQL 字符串以使用这些参数。

```csharp
string sql = $"Update Inventory Set PetName = @petName Where Id = @carId";
```

最后的更新是将新参数添加到命令对象的`Parameters`集合中。

```csharp
command.Parameters.Add(paramId);
command.Parameters.Add(paramName);
```

## 更新`InsertAuto`方法

添加以下版本的`InsertAuto()`方法以利用参数对象：

```csharp
public void InsertAuto(Car car)
{
    OpenConnection();
    // 注意 SQL 查询中的"占位符"。
    string sql = "Insert Into Inventory" +
    "(MakeId, Color, PetName) Values" +
    "(@MakeId, @Color, @PetName)";

    // 此命令将包含内部参数。
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        // 填充参数集合。
        SqlParameter parameter = new SqlParameter
        {
            ParameterName = "@MakeId",
            Value = car.MakeId,
            SqlDbType = SqlDbType.Int,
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

虽然构建参数化查询通常需要更多代码，但最终结果是以编程方式调整 SQL 语句的一种更便捷的方式，同时也能获得更好的整体性能。当您想要触发存储过程时，它们也极其有用。

## 执行存储过程

回顾一下，*存储过程*是存储在数据库中的命名 SQL 代码块。您可以构建存储过程，使其返回一组行或标量数据类型，或执行任何其他合理的操作（例如插入、更新或删除记录）；您还可以让它们接受任意数量的可选参数。最终结果是一个工作单元，其行为类似于典型的方法，只是它位于数据存储中，而不是二进制业务对象中。目前，您的`AutoLot`数据库包含一个名为`GetPetName`的存储过程。

现在考虑`InventoryDal`类型的以下最终方法（目前），该方法调用您的存储过程：

```csharp
public string LookUpPetName(int carId)
{
    OpenConnection();
    string carPetName;

    // 建立存储过程的名称。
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

调用存储过程的一个重要方面是要记住，命令对象可以



`represent` 一个 SQL 语句（默认值）或一个存储过程的名称。当你希望通知命令对象它将调用一个存储过程时，你需要传入该过程的名称（作为构造函数参数或通过使用 `CommandText` 属性），并且必须将 `CommandType` 属性设置为值 `CommandType.StoredProcedure`。（如果你未能执行此操作，将会收到运行时异常，因为命令对象默认期望的是一个 SQL 语句。）

接下来，请注意 `@petName` 参数的 `Direction` 属性被设置为 `ParameterDirection.Output`。和之前一样，你将每个参数对象添加到命令对象的参数集合中。

在通过调用 `ExecuteNonQuery()` 完成存储过程后，你可以通过检查命令对象的参数集合并进行相应的类型转换来获取输出参数的值。

```csharp
// 返回输出参数。
carPetName = (string)command.Parameters["@petName"].Value;
```

至此，你已经拥有一个极其简单的数据访问库，可以用来构建客户端以显示和编辑数据。你尚未学习如何构建图形用户界面，因此接下来你将在一个新的控制台应用程序中测试你的数据库。

## 创建基于控制台的客户端应用程序

向 `AutoLot.Dal` 解决方案中添加一个新的控制台应用程序（命名为 `AutoLot.Client`），并添加对 `AutoLot.Dal` 项目的引用。清除 `Program.cs` 文件中生成的代码，并在文件顶部添加以下 `using` 语句：

```csharp
using AutoLot.Dal.Models;
using AutoLot.Dal.DataOperations;
using AutoLot.Dal.BulkImport;
```

接下来，添加以下顶层语句来运行 `AutoLot.Dal` 代码：

```csharp
InventoryDal dal = new InventoryDal();
List<CarViewModel> list = dal.GetAllInventory();
Console.WriteLine(" ************** 所有汽车 ************** ");
Console.WriteLine("Id\t 品牌\t 颜色\t 昵称");
foreach (var itm in list)
{
    Console.WriteLine($"{itm.Id}\t{itm.Make}\t{itm.Color}\t{itm.PetName}");
}
Console.WriteLine();

CarViewModel car = dal.GetCar(list.OrderBy(x=>x.Color).Select(x => x.Id).First());
Console.WriteLine(" ************** 按颜色排序的第一辆车 ************** ");
Console.WriteLine("CarId\t 品牌\t 颜色\t 昵称");
Console.WriteLine($"{car.Id}\t{car.Make}\t{car.Color}\t{car.PetName}");

try
{
    // 由于 Orders 表中的关联数据，此操作将失败
    dal.DeleteCar(5);
    Console.WriteLine("汽车已删除。");
}
catch (Exception ex)
{
    Console.WriteLine($"发生异常：{ex.Message}");
}

dal.InsertAuto(new Car { Color = "蓝色", MakeId = 5, PetName = "拖车怪兽" });
list = dal.GetAllInventory();
var newCar = list.First(x => x.PetName == "拖车怪兽");
Console.WriteLine(" ************** 新车 ************** ");
Console.WriteLine("CarId\t 品牌\t 颜色\t 昵称");
Console.WriteLine($"{newCar.Id}\t{newCar.Make}\t{newCar.Color}\t{newCar.PetName}");

dal.DeleteCar(newCar.Id);
var petName = dal.LookUpPetName(car.Id);
Console.WriteLine(" ************** 新车 ************** ");
Console.WriteLine($"汽车昵称：{petName}");
Console.Write("按回车键继续...");
Console.ReadLine();
```

## 理解数据库事务

我们将探讨的下一个工具是数据库事务的使用。简而言之，*事务* 是一组作为一个整体单元成功或失败的数据库操作。如果其中一个操作失败，所有其他操作都将回滚，就像什么都没发生过一样。正如你所想象的，事务对于确保表数据的安全、有效和一致至关重要。

当数据库操作涉及与多个表或多个存储过程（或数据库原子的组合）交互时，事务非常重要。经典的事务示例涉及在两个银行账户之间转移资金的过程。例如，如果你要将 500 美元从储蓄账户转入支票账户，以下步骤应以事务方式执行：

1.


