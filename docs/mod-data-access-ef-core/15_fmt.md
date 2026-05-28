# 十五、使用 SQL、存储过程和表值函数读取和修改数据

如果 LINQ 和实体框架核心 API 在功能或性能方面不够，您可以将任何 SQL 命令直接发送到数据库，包括调用存储过程和使用表值函数(`tvf`)。

LINQ 和实体框架核心 API (`Add()`、`Remove()`、`SaveChanges()`等等)都是 SQL 的抽象。实体框架核心(或相应的数据库提供者)将 LINQ 和 API 调用转换为 SQL。在许多情况下，Entity Framework Core 提供的抽象非常适合向数据库发送高效、健壮的数据库管理系统中立的命令。但是 LINQ 和 API 不能做 SQL 能做的所有事情，也不是实体框架核心发送给数据库的所有东西都足够强大。

即使在经典的实体框架中，您也能够向数据库发送 SQL 命令，而不是使用 LINQ。在实体框架核心中，你有一些同样的能力，但是它们采取了不同的形式。在某些情况下，有更多的选项，但在其他情况下，选项比经典实体框架中的少。

## 使用 FromSql()编写查询

对于返回实体框架核心上下文已知的实体类型的 SQL 查询，`FromSql()`和`FromSql<EntityType>()`方法在`DbSet<EntityType>`类中可用。结果是一个`IQueryable<EntityType>`(见清单 15-1 )。

> **Note**
> 您不应该将 SQL 命令组成一个字符串，因为这样会带来 SQL 注入攻击的风险。

```cs
public static void Demo_SQLDirect1()
{
 CUI.MainHeadline(nameof(Demo_SQLDirect1));
 string departure = "Berlin";
 using (var ctx = new WWWingsContext())
 {
  ctx.Log();
  IQueryable<Flight> flightSet = ctx.FlightSet.FromSql("Select * from Flight where Departure='" + departure + "'");
  Console.WriteLine(flightSet.Count());
  foreach (var flight in flightSet)
  {
   Console.WriteLine(flight);
  }
  Console.WriteLine(flightSet.Count());
 }
}
```
*Listing 15-1 SQL Query in Entity Framework Core, Risking a SQL Injection Attack*

最好使用。NET 占位符`{0}`、`{1}`、`{2}`等等(参见清单 15-2 )。这些占位符由实体框架核心作为参数化的 SQL 命令来处理，因此 SQL 注入攻击是不可能的。

```cs
public static void Demo_SQLDirect2()
{
 CUI.MainHeadline(nameof(Demo_SQLDirect2));
 string departure = "Berlin";
 using (var ctx = new WWWingsContext())
 {
  ctx.Log();
  IQueryable<Flight> flightSet = ctx.FlightSet.FromSql("Select * from Flight where Departure={0}", departure);
  Console.WriteLine(flightSet.Count());
  foreach (var flight in flightSet)
  {
   Console.WriteLine(flight);
  }
  Console.WriteLine(flightSet.Count());
 }
}
```
*Listing 15-2 SQL Query in Entity Framework Core Without the Risk of SQL Injection Attack*

从 Entity Framework Core 2.0 开始，甚至可以使用字符串插值，这种方法从 C# 6.0 就已经存在了(见清单 15-3 )。

```cs
public static void Demo_SQLDirect3()
{
 CUI.MainHeadline(nameof(Demo_SQLDirect3));
 string departure = "Berlin";
 string destination = "Rome";
 using (var ctx = new WWWingsContext())
 {
  ctx.Log();
  IQueryable<Flight> flightSet = ctx.FlightSet.FromSql($@"Select * from Flight where Departure={departure} and Destination={destination}");
  Console.WriteLine(flightSet.Count());
  foreach (var flight in flightSet)
  {
   Console.WriteLine(flight);
  }
  Console.WriteLine(flightSet.Count());
 }
}
```
*Listing 15-3 Third Variant of SQL Query in Entity Framework*

在清单 15-2 和清单 15-3 中，您不必将占位符放在单引号中。严格地说，这里不应该使用单引号，因为 Entity Framework Core 将查询转换为参数化查询(参数变成了类`dbParameter`的实例)。在这两个清单中，数据库接收一个带参数的 SQL 命令，如下所示:

```cs
Select * from Flight where departure = @p0
```

或者使用两个参数，如下所示:

```cs
Select * from Flight where departure= @p0 and destination = @p1
```

因此，你可以免受 SQL 注入的攻击；您不应该将 SQL 命令编写为字符串，以避免此类漏洞！

与传统的实体框架一样，SQL 命令必须提供所有的列来完全填充实体对象。尚不支持部分填充(投影)。任何部分填充的尝试都会失败，因为实体框架核心在运行时会报错，并显示以下错误消息:“FromSql 的结果中不存在所需的列 xy。”直到实体对象的所有属性在结果集中都有对应的属性时，才会发生这种情况。

## 一起使用 LINQ 和 SQL

经典实体框架中的实现被称为`DbSet<EntityClass>.SqlQuery()`，并且没有返回一个`IQueryable<EntityClass>`作为返回对象；相反，它返回了一个`DbRawSqlQuery<EntityType>`的实例。返回`IQueryable<EntityClass>`的好处是现在可以在一个查询中混合使用 SQL 和 LINQ。

这里有一个例子:

```cs
IQueryable<Flight> Flightlist = ctx.FlightSet.FromSql("Select * from Flight where departure = {0}", location);
Console.WriteLine (Flight list.Count());
foreach(var Flight in Flight list) {...}
```

这里实体框架核心将把`flightSet.Count()`转换成如下:

```cs
SELECT COUNT(*)
FROM (
    Select * from Flight where departure = 'Berlin'
) AS [f]
```

因此，自行编写的 SQL 命令作为子查询嵌入到由 LINQ 操作生成的查询中。

在这种情况下，有三次到数据库的往返，两次用于计数，一次用于收集记录。与 LINQ 一样，在使用`FromSql()`时，您应该确保使用一个转换操作符，比如`ToList()`。在清单 15-4 中，结果集现在将被直接获取，而不是计数三次，您只有一次对 RAM 中物化对象集长度的查询，这要快得多！

# 在Entity Framework Core中使用SQL

```cs
public static void Demo_SQLDirect4()
{
 CUI.MainHeadline(nameof(Demo_SQLDirect4));
 string departure = "Berlin";
 using (var ctx = new WWWingsContext())
 {
  ctx.Log();
  List<Flight> flightSet = ctx.FlightSet.FromSql($@"Select * from Flight where Departure={departure}").ToList();
  Console.WriteLine(flightSet.Count());
  foreach (var flight in flightSet)
  {
   Console.WriteLine(flight);
  }
  Console.WriteLine(flightSet.Count());
 }
}
```

**Listing 15-4** `ToList()` 确保只与数据库进行一次往返通信

更令人印象深刻的是，清单 15-5 展示了在实体框架核心中将 SQL 和 LINQ 结合在一起的可能性，其中 `Include()` 甚至加载链接的记录。用 `FromSql()` 是不可能的。

```cs
public static void Demo_SQLDirectAndLINQComposition()
{
 CUI.MainHeadline(nameof(Demo_SQLDirectAndLINQComposition));
 string departure = "Berlin";
 using (var ctx = new WWWingsContext())
 {
  ctx.Log();
  var flightSet = ctx.FlightSet.FromSql("Select * from Flight where Departure={0}", departure).Include(f => f.Pilot).Where(x => x.FreeSeats > 10).OrderBy(x => x.FreeSeats).ToList();
  Console.WriteLine(flightSet.Count());
  foreach (var flight in flightSet)
  {
   Console.WriteLine(flight);
  }
  Console.WriteLine(flightSet.Count());
 }
}
```

**Listing 15-5** 在实体框架核心中编译 SQL 和 LINQ

使用清单 15-5 中的程序代码，数据库接收以下 SQL 命令:

```cs
SELECT [x].[FlightNo], [x].[AircraftTypeID], [x].[AirlineCode], [x].[CopilotId], [x].[FlightDate], [x].[Departure], [x].[Destination], [x].[FreeSeats], [x].[LastChange], [x].[Memo], [x].[NonSmokingFlight], [x].[PilotId], [x].[Price], [x].[Seats], [x].[Strikebound], [x].[Timestamp], [x].[Utilization], [x.Pilot].[PersonID], [x.Pilot].[Birthday], [x.Pilot].[DetailID], [x.Pilot].[Discriminator], [x.Pilot].[EMail], [x.Pilot].[GivenName], [x.Pilot].[PassportNumber], [x.Pilot].[Salary], [x.Pilot].[SupervisorPersonID], [x.Pilot].[Surname], [x.Pilot].[FlightHours], [x.Pilot].[FlightSchool], [x.Pilot].[LicenseDate], [x.Pilot].[PilotLicenseType]
FROM (
    Select * from Flight where Departure=@p0
) AS [x]
INNER JOIN [Employee] AS [x.Pilot] ON [x].[PilotId] = [x.Pilot].[PersonID]
WHERE ([x.Pilot].[Discriminator] = N'Pilot') AND ([x].[FreeSeats] > 10)
ORDER BY [x].[FreeSeats]
```

## 使用存储过程和表值函数

用 `FromSql()` 你也可以调用存储过程，它提供一个结果集，你可以优雅地调用表值函数（清单 15-6）。但是，应该注意，可组合性只适用于表值函数。

```cs
/// <summary>
/// Use of a stored procedure that delivers Flight records
/// </summary>

public static void Demo_SP()
{
 CUI.MainHeadline(nameof(Demo_SP));

 using (var ctx = new WWWingsContext())
 {
  ctx.Log();
  var flightSet = ctx.FlightSet.FromSql("EXEC GetFlightsFromSP {0}", "Berlin").Where(x => x.FreeSeats > 0).ToList();
  Console.WriteLine(flightSet.Count());
  foreach (var flight in flightSet)
  {
   Console.WriteLine(flight);
  }
  Console.WriteLine(flightSet.Count());
 }
}
```

**Listing 15-6** 使用一个返回 Flight 记录的存储过程

该清单在数据库中运行以下语句:

```cs
EXEC GetFlightsFromSP @p0
```

补充条件（此处为 `FreeSeats`）在 RAM 中执行。

然而，在清单 15-7 中，附加条件是在数据库管理系统中执行的，因为这里调用了一个表值函数。

```cs
public static void Demo_TVF()
{
 CUI.MainHeadline(nameof(Demo_TVF));
 using (var ctx = new WWWingsContext())
 {
  ctx.Log();
  var flightSet = ctx.FlightSet.FromSql("Select * from GetFlightsFromTVF({0})", "Berlin").Where(x => x.FreeSeats > 10).ToList();
  Console.WriteLine(flightSet.Count());
  foreach (var flight in flightSet)
  {
   Console.WriteLine(flight);
  }
  Console.WriteLine(flightSet.Count());
 }
}
```

**Listing 15-7** 使用一个返回 Flight 记录的表值函数

清单 15-7 在数据库中运行以下内容:

```cs
SELECT [x].[FlightNo], [x].[AircraftTypeID], [x].[AirlineCode], [x].[CopilotId], [x].[FlightDate], [x].[Departure], [x].[Destination], [x].[FreeSeats], [x].[LastChange], [x].[Memo], [x].[NonSmokingFlight], [x].[PilotId], [x].[Price], [x].[Seats], [x].[Strikebound], [x].[Timestamp], [x].[Utilization]
FROM (
    Select * from GetFlightsFromTVF(@p0)
) AS [x]
WHERE [x].[FreeSeats] > 10
```

然而，在 Entity Framework Core 中，既没有用于存储过程和表值函数的包装方法的程序代码生成器（在经典 Entity Framework 中的 Database First 中可用），也没有用于`INSERT`、`UPDATE`和`DELETE`的存储过程的 SQL 生成器（在经典 Entity Framework 中的 Code First 中可用）。

### Tip

第三方工具实体开发者（参见第二十章）为存储过程和表值函数的包装方法提供了程序代码生成器。

## 使用不存在的类作为结果集

不幸的是，与它的前身相比，Entity Framework Core 也有（至少到目前为止）一个很大的限制。在经典的实体框架中，`SqlQuery()`不仅在类`DbSet<EntityType>`的实例中提供，也在上下文类的`Database`对象中提供。您还可以指定不是实体类型的其他类型，换句话说，其他自定义的类或者甚至是基本数据类型，在这些类型中，经典的实体框架将具体化查询结果。

遗憾的是，实体框架核心还不能做到这一点（[`https://github.com/aspnet/EntityFramework/issues/1862`](https://github.com/aspnet/EntityFramework/issues/1862)）。任何将除了`FromSql()`之外的对象类型指定为实体类型的尝试都不会编译。

```cs
var flightSet = ctx.FromSql<FligthDTO>("Select FlightNo, Departure, Destination, Date from Flight");
```

用下面的方法做一个实验`Set<T>()`:

```cs
flightSet = ctx.Set<FligthDTO>().FromSql("Select FlightNo, Departure, Destination, Date from Flight");
```

编译，但实体框架核心随后在运行时表示不支持此操作：“无法为' FlightDTO '创建 dbSet，因为此类型未包含在上下文的模型中。”

### Preview

微软将在实体框架核心 2.1 版中引入到任意类型的映射；参见附录 C。

清单 15-8 显示了对`Database`对象中的`ExecuteSqlQuery()`方法的改进，它只返回一个`DbDataReader`对象，并且不允许物化。这个扩展方法将在清单 15-9 中使用。

```cs
public static class RDFacadeExtensions
{
    public static RelationalDataReader ExecuteSqlQuery(this DatabaseFacade databaseFacade, string sql, params object[] parameters)
  {
   var concurrencyDetector = databaseFacade.GetService<IConcurrencyDetector>();

   using (concurrencyDetector.EnterCriticalSection())
   {
    var rawSqlCommand = databaseFacade
        .GetService<IRawSqlCommandBuilder>()
        .Build(sql, parameters);

    return rawSqlCommand
        .RelationalCommand
        .ExecuteReader(
            databaseFacade.GetService<IRelationalConnection>(),
            parameterValues: rawSqlCommand.ParameterValues);
   }
  }
}
```

**Listing 15-8** Database Extension Method.`ExecuteSqlQuery()`

```cs
public static void Demo_Datareader()
{
 CUI.MainHeadline(nameof(Demo_Datareader));
 string Ort = "Berlin";
 using (var ctx = new WWWingsContext())
 {
  RelationalDataReader rdr = ctx.Database.ExecuteSqlQuery("Select * from Flight where Departure={0}", Ort);
  DbDataReader dr = rdr.DbDataReader;
  while (dr.Read())
  {
   Console.WriteLine("{0}\t{1}\t{2}\t{3} \n", dr[0], dr[1], dr[2], dr[3]);
  }
  dr.Dispose();
 }
}
```

**Listing 15-9** Using `Database.ExecuteSqlQuery()`

## 使用不带结果集的 SQL DML 命令

不返回结果集的 SQL 数据操作语言（DML）命令，如`INSERT`、`UPDATE`和`DELETE`，可以在实体框架核心中执行，就像在经典实体框架中一样，在`Database`对象中有`ExecuteSqlCommand()`。您将获得受影响记录的数量（参见清单 15-10）。

```cs
public static void Demo_SqlCommand()
{
 CUI.MainHeadline(nameof(Demo_SqlCommand));
 using (var ctx = new WWWingsContext())
 {
  var count = ctx.Database.ExecuteSqlCommand("Delete from Flight where flightNo > {0}", 10000);
  Console.WriteLine("Number of deleted records: " + count);
 }
}
```

**Listing 15-10** Using `Database.ExecuteSqlCommand()`