# 银行应将 500 美元存入你的支票账户。

如果资金从储蓄账户扣除后未能转入支票账户（由于银行方面的某些错误），这将是一件极其糟糕的事情，因为你会损失 500 美元！然而，如果将这些步骤封装到数据库事务中，DBMS 会确保所有相关步骤作为一个整体执行。如果事务的任何部分失败，整个操作将*回滚*到原始状态。另一方面，如果所有步骤都成功，则事务被*提交*。

**注意** 你可能在事务相关文献中见过 ACID 这个缩写。它代表了规范事务的四个关键属性：*原子性*（全有或全无）、*一致性*（数据在事务期间保持稳定）、*隔离性*（事务不干扰其他操作）和*持久性*（事务被保存并记录日志）。

事实证明，.NET 平台以多种方式支持事务。本章将介绍 ADO.NET 数据提供程序的事务对象（对于 `Microsoft.Data.SqlClient`，即 `SqlTransaction`）。

除了 .NET 基类库内置的事务支持外，还可以使用数据库管理系统的 SQL 语言。例如，你可以编写一个使用 `BEGIN TRANSACTION`、`ROLLBACK` 和 `COMMIT` 语句的存储过程。

## ADO.NET 事务对象的关键成员

我们将使用的所有事务都实现了 `IDbTransaction` 接口。回顾本章开头，`IDbTransaction` 定义了以下几个成员：

```csharp
public interface IDbTransaction : IDisposable
{
    IDbConnection Connection { get; }
    IsolationLevel IsolationLevel { get; }
    void Commit();
    void Rollback();
}
```

注意 `Connection` 属性，它返回一个引用，指向发起当前事务的连接对象（如你所见，你可以从给定的连接对象获取事务对象）。当每个数据库操作都成功时，调用 `Commit()` 方法。这样做会将所有待处理的更改持久化到数据存储中。相反，在发生运行时异常时，可以调用 `Rollback()` 方法，该方法通知 DBMS 忽略所有待处理的更改，从而保持原始数据不变。

**注意** 事务对象的 `IsolationLevel` 属性允许你指定事务应如何积极地防范其他并行事务的活动。默认情况下，事务在提交之前是完全隔离的。

除了 `IDbTransaction` 接口定义的成员之外，`SqlTransaction` 类型还定义了一个名为 `Save()` 的额外成员，它允许你定义*保存点*。此概念允许你将失败的事务回滚到指定的命名点，而不是回滚整个事务。本质上，当你使用 `SqlTransaction` 对象调用 `Save()` 时，可以指定一个友好的字符串名称。当你调用 `Rollback()` 时，可以将此相同的名称作为参数传入，以执行有效的*部分回滚*。不带参数调用 `Rollback()` 会导致所有待处理的更改被回滚。

## 向 `InventoryDal` 添加事务方法

现在让我们看看如何以编程方式使用 ADO.NET 事务。首先打开你之前创建的 `AutoLot.Dal` 代码库项目，并在 `InventoryDal` 类中添加一个名为 `ProcessCreditRisk()` 的新公共方法，用于处理被识别的信用风险。该方法将查找客户，将其添加到 `CreditRisks` 表中，然后在其姓氏末尾添加“(Credit Risk)”来更新该姓氏。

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
}
```



```csharp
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
```

## 第 20 章 ■ 使用 ADO.NET 进行数据访问

`cmdSelect.Parameters.Clear();`

```csharp
// 创建表示操作每一步的命令对象。
var cmdUpdate = new SqlCommand(
    "Update Customers set LastName = LastName + ' (CreditRisk) ' where Id = @customerId",
    _sqlConnection);
cmdUpdate.Parameters.Add(paramId);

var cmdInsert = new SqlCommand(
    "Insert Into CreditRisks (CustomerId,FirstName, LastName) Values( @CustomerId, @FirstName, @LastName)",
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

// 我们将从连接对象中获取此对象。
SqlTransaction tx = null;

try
{
    tx = _sqlConnection.BeginTransaction();

    // 将命令登记到此事务中。
    cmdInsert.Transaction = tx;
    cmdUpdate.Transaction = tx;

    // 执行命令。
    cmdInsert.ExecuteNonQuery();
    cmdUpdate.ExecuteNonQuery();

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
    // 任何错误都会回滚事务。使用新的条件访问运算符检查是否为 null。
    tx?.Rollback();
}
finally
{
    CloseConnection();
}
```

在这里，你使用一个传入的 `bool` 参数来表示在尝试处理有问题的客户时是否会抛出一个任意异常。这让你可以模拟一个会导致数据库事务失败的不可预见情况。显然，这里这样做仅用于说明目的；一个真正的数据库事务方法不会允许调用者随意强制逻辑失败！

请注意，你使用了两个 `SqlCommand` 对象来表示将要启动的事务中的每一步。在根据传入的 `customerID` 参数获取客户的姓名后，你可以使用 `BeginTransaction()` 从连接对象中获取一个有效的 `SqlTransaction` 对象。接下来，也是最重要的一点，你必须通过将 `Transaction` 属性分配给你刚刚获取的事务对象来*登记每个命令对象*。如果你不这样做，`Insert`/`Update` 逻辑将不会处于事务上下文中。

在每个命令上调用 `ExecuteNonQuery()` 之后，如果（且仅当）`bool` 参数的值为 `true`，你将抛出一个异常。在这种情况下，所有挂起的数据库操作都会被回滚。如果你没有抛出异常，那么一旦你调用 `Commit()`，这两个步骤都将被提交到数据库表中。

## 测试你的数据库事务

选择你添加到 `Customers` 表中的一个客户（例如，Dave Benner，Id = 1）。接下来，在 `AutoLot.Client` 项目的 `Program.cs` 文件中添加一个名为 `FlagCustomer()` 的新方法。

```csharp
void FlagCustomer()
{
    Console.WriteLine("***** 简单事务示例 *****\n");

    // 一种允许事务成功或失败的简单方法。
    bool throwEx = true;

    Console.Write("是否要抛出异常（Y 或 N）：");
    var userAnswer = Console.ReadLine();

    if (string.IsNullOrEmpty(userAnswer) || userAnswer.Equals("N", StringComparison.OrdinalIgnoreCase))
    {
        throwEx = false;
    }

    var dal = new InventoryDal();
```



