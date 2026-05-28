# 十四、动态 LINQ 查询

语言集成查询(LINQ)的好处之一是编译器可以在设计时验证指令。但是，在一些真实的情况下，执行命令在设计时并没有完全建立，例如，因为用户从屏幕上的许多下拉过滤器中进行选择。本章展示了结合实体框架核心部分或全部动态使用 LINQ 命令的方法。

## 逐步创建 LINQ 查询

在执行转换运算符之前，不会执行 LINQ 查询(称为延迟执行)。以前，您可以使用更多条件来扩展 LINQ 查询，还可以使用排序和分页。清单 14-1 显示了如何偶尔添加出发或目的地的条件，偶尔添加对有空闲座位的航班的过滤，偶尔添加排序。案例由开头的变量控制，在这里表示用户输入。

> **Tip**
> 只要不对查询应用转换操作符，例如`ToList()`、`ToDictionary()`、`ToArray()`或`First()` / `Single()`，或者对枚举器或单个元素进行访问(例如，使用`ElementAt()`)，查询就会停留在 RAM 中，并且仍然可以被修改。

```cs
public static void LINQComposition()
{
    CUI.MainHeadline(nameof(LINQComposition));
    using (WWWingsContext ctx = new WWWingsContext())
    {
        ctx.Log();
        string departure = "Paris";
        string destination = "";
        bool onlyWithFreeSeats = true;
        bool sortieren = true;

        // Base query
        IQueryable<Flight> flightQuery = (from f in ctx.FlightSet select f);

        // Adding optional condition
        if (!String.IsNullOrEmpty(departure)) flightQuery = from f in flightQuery where f.Departure == departure select f;
        if (!String.IsNullOrEmpty(destination)) flightQuery = from f in flightQuery where f.Destination == destination select f;
        // Adding optional condition using a method
        if (onlyWithFreeSeats) flightQuery = FreeSeatsMustBeGreaterZero(flightQuery);
        // Optional sorting
        if (sortieren) flightQuery = flightQuery.OrderBy(f => f.Date);

        // Send to the database now!
        List<Flight> flightSet = flightQuery.ToList();

        // Print the result set
        Console.WriteLine("Flights found:");
        foreach (var f in flightSet)
        {
            Console.WriteLine($"Flight Nr {f.FlightNo} from {f.Departure} to {f.Destination}: {f.FreeSeats} free seats! Pilot: {f.PilotId} ");
        }
    }
}

static public IQueryable<Flight> FreeSeatsMustBeGreaterZero(IQueryable<Flight> query)
{
    return query.Where(f => f.FreeSeats > 0);
}
```

**Listing 14-1** Composing LINQ Commands

下面的 SQL 命令是从这个程序代码中生成的，在这个例子中，有一个关于`Departure`和`FreeSeats`的过滤器，并按航班日期排序:

```sql
SELECT [f].[FlightNo], [f].[AircraftTypeID], [f].[AirlineCode], [f].[CopilotId], [f].[FlightDate], [f].[Departure], [f].[Destination], [f].[FreeSeats], [f].[LastChange], [f].[Memo], [f].[NonSmokingFlight], [f].[PilotId], [f].[Price], [f].[Seats], [f].[Strikebound], [f].[Timestamp], [f].[Utilization]
FROM [Flight] AS [f]
WHERE ([f].[Departure] = @__departure_0) AND ([f].[FreeSeats] > 0)
ORDER BY [f].[FlightDate]
```

## 表达式树

表达式树(.NET 命名空间`System.Linq.Expressions`)是所有 LINQ 查询的基础。实体框架核心将每个 LINQ 查询转换成一个表达式树。你也可以直接使用表达式树，但是这通常非常耗时。

清单 14-2 中的 C# 程序代码首先定义了一个带有条件的 LINQ 查询。然后，根据两个局部变量的值，通过两个附加条件扩展查询。这个程序代码还利用了这样一个事实，即 LINQ 命令直到实际需要结果集时才执行(也称为延迟执行)。

```cs
public static void ExpressionTreeTwoConditions()
{
    CUI.MainHeadline(nameof(ExpressionTreeTwoConditions));

    string destination = "Rome";
    short? minNumberOfFreeSeats = 10;

    using (WWWingsContext ctx = new WWWingsContext())
    {
        // Base query
        IQueryable<BO.Flight> query = from flight in ctx.FlightSet where flight.FlightNo < 300 select flight;

        // Optional conditions
        if (!String.IsNullOrEmpty(destination) && minNumberOfFreeSeats > 0)
        {
            // Define query variable
            ParameterExpression f = Expression.Parameter(typeof(BO.Flight), "f");

            // Add first condition
            Expression left = Expression.Property(f, "Destination");
            Expression right = Expression.Constant(destination);
            Expression condition1 = Expression.Equal(left, right);

            // Add second condition
            left = Expression.Property(f, "FreeSeats");
            right = Expression.Constant((short?)minNumberOfFreeSeats, typeof(short?));
            Expression condition2 = Expression.GreaterThan(left, right);

            // Connect conditions with AND operator
            Expression predicateBody = Expression.And(condition1, condition2);

            // Build expression tree
            MethodCallExpression whereCallExpression = Expression.Call(
                typeof(Queryable),
                "Where",
                new Type[] { query.ElementType },
                query.Expression,
                Expression.Lambda<Func<BO.Flight, bool>>(predicateBody, new ParameterExpression[] { f }));

            // Create query from expression tree
            query = query.Provider.CreateQuery<BO.Flight>(whereCallExpression);
        }

        ctx.Log();
        // Print the result set
        Console.WriteLine("Flights found:");
        foreach (BO.Flight f in query.ToList())
        {
            Console.WriteLine($"Flight No {f.FlightNo} from {f.Departure} to {f.Destination}: {f.FreeSeats} free seats! Pilot: {f.PilotId} ");
        }
    }
}
```

**Listing 14-2** Extending LINQ Commands with Expression Trees

该清单生成以下 SQL 命令:

```sql
SELECT [flight].[FlightNo], [flight].[AircraftTypeID], [flight].[AirlineCode], [flight].[CopilotId], [flight].[FlightDate], [flight].[Departure], [flight].[Destination], [flight].[FreeSeats], [flight].[LastChange], [flight].[Memo], [flight].[NonSmokingFlight], [flight].[PilotId], [flight].[Price], [flight].[Seats], [flight].[Strikebound], [flight].[Timestamp], [flight].[Utilization]
FROM [Flight] AS [flight]
WHERE ([flight].[FlightNo] < 300) AND ((CASE
    WHEN [flight].[Destination] = N'Rome'
    THEN CAST(1 AS BIT) ELSE CAST(0 AS BIT)
END & CASE
    WHEN [flight].[FreeSeats] > 10
    THEN CAST(1 AS BIT) ELSE CAST(0 AS BIT)
END) = 1)
```

当然，这也适用于许多在运行时不固定的条件，如清单 14-3 所示，其中条件作为`SortedDictionary`传递。

## 使用表达式树扩展 LINQ 命令

```cs
public static void ExpressionTreeNumerousConditions()
{
    CUI.MainHeadline(nameof(ExpressionTreeNumerousConditions));

    // Input data
    var filters = new SortedDictionary<string, object>() { { "Departure", "Berlin" }, { "Destination", "Rome" }, { "PilotID", 57 } };

    using (WWWingsContext ctx = new WWWingsContext())
    {
        ctx.Log();
        // Base query
        var baseQuery = from flight in ctx.FlightSet where flight.FlightNo < 1000 select flight;

        ParameterExpression param = Expression.Parameter(typeof(BO.Flight), "f");

        Expression completeCondition = null;
        foreach (var filter in filters)
        {
            // Define condition
            Expression left = Expression.Property(param, filter.Key);
            Expression right = Expression.Constant(filter.Value);
            Expression condition = Expression.Equal(left, right);
            // Add to existing conditions using AND operator
            if (completeCondition == null) completeCondition = condition;
            else completeCondition = Expression.And(completeCondition, condition);
        }

        // Create query from expression tree
        MethodCallExpression whereCallExpression = Expression.Call(
            typeof(Queryable),
            "Where",
            new Type[] { baseQuery.ElementType },
            baseQuery.Expression,
            Expression.Lambda<Func<BO.Flight, bool>>(completeCondition, new ParameterExpression[] { param }));

        // Create query from expression tree
        var Q_Endgueltig = baseQuery.Provider.CreateQuery<BO.Flight>(whereCallExpression);

        // Print the result set
        Console.WriteLine("Flights found:");
        foreach (var f in Q_Endgueltig)
        {
            Console.WriteLine($"Flight Nr {f.FlightNo} from {f.Departure} to {f.Destination}: {f.FreeSeats} free seats! Pilot: {f.PilotId} ");
        }
    }
}
```

清单 14-3 产生以下 SQL 命令:

```sql
SELECT [flight].[FlightNo], [flight].[AircraftTypeID], [flight].[AirlineCode], [flight].[CopilotId], [flight].[FlightDate], [flight].[Departure], [flight].[Destination], [flight].[FreeSeats], [flight].[LastChange], [flight].[Memo], [flight].[NonSmokingFlight], [flight].[PilotId], [flight].[Price], [flight].[Seats], [flight].[Strikebound], [flight].[Timestamp], [flight].[Utilization]
FROM [Flight] AS [flight]
WHERE ([flight].[FlightNo] < 1000) AND (((CASE
    WHEN [flight].[Departure] = N'Berlin'
    THEN CAST(1 AS BIT) ELSE CAST(0 AS BIT)
END & CASE
    WHEN [flight].[Destination] = N'Rome'
    THEN CAST(1 AS BIT) ELSE CAST(0 AS BIT)
END) & CASE
    WHEN [flight].[PilotId] = 57
    THEN CAST(1 AS BIT) ELSE CAST(0 AS BIT)
END) = 1)
```

## 使用动态 LINQ

如果一步一步地创建 LINQ 查询是不够的，您不一定要使用表达式树。另一种方法是使用库动态 LINQ。动态 LINQ 不属于.NET 框架，不是一个正式的附加组件。动态 LINQ 只是微软在一个样本集合中使用的一个例子（参见 [`http://weblogs.asp.net/scottgu/archive/2008/01/07/dynamic-linq-part-1-using-the-linq-dynamic-query-library.aspx`](http://weblogs.asp.net/scottgu/archive/2008/01/07/dynamic-linq-part-1-using-the-linq-dynamic-query-library.aspx)）。然而，这个例子被 Scott Guthrie（[`http://weblogs.asp.net/scottgu/archive/2008/01/07/dynamic-linq-part-1-using-the-linq-dynamic-query-library.aspx`](http://weblogs.asp.net/scottgu/archive/2008/01/07/dynamic-linq-part-1-using-the-linq-dynamic-query-library.aspx)）的一篇博客文章“拔高”，从此被广泛使用。最初的例子在根名称空间`System`中有`System.Linq.Dynamic`，这是不寻常的，建议微软可以将它集成到.NET 框架的未来。这种情况尚未发生，似乎也不会再出现在议事日程上。动态 LINQ 由几个类组成，大约有 2000 行代码。最重要的课是`DynamicQueryable`。这个类为`IQueryable`接口提供了很多扩展方法，比如`Where()`、`OrderBy()`、`GroupBy()`和`Select()`，这些方法都接受字符串。

清单 14-4 展示了一个比表达式树解决方案更优雅的动态 LINQ 解决方案。

> **注意**
> 不幸的是，在动态 LINQ 中没有动态连接。，但是你可以在网上找到解决方案（[`http://stackoverflow.com/questions/389094/how-to-create-a-dynamic-linq-join-extension-method`](http://stackoverflow.com/questions/389094/how-to-create-a-dynamic-linq-join-extension-method)）。

## Listing 14-4: Use of Dynamic LINQ

```cs
public static void DynamicLINQNumerousCondition()
{
    CUI.MainHeadline(nameof(DynamicLINQNumerousCondition));
    // input data
    var filters = new SortedDictionary<string, object>() { { "Departure", "Berlin" }, { "Destination", "Rome" }, { "PilotID", 57 } };
    string sorting = "FreeSeats desc";

    using (WWWingsContext ctx = new WWWingsContext())
    {
        ctx.Log();
        // base query
        IQueryable<BO.Flight> query = from flight in ctx.FlightSet where flight.FlightNo < 1000 select flight;

        // Add conditions
        foreach (var filter in filters)
        {
            Console.WriteLine(filter.Value.GetType().Name);
            switch (filter.Value.GetType().Name)
            {
                case "String":
                    query = query.Where(filter.Key + " = \"" + filter.Value + "\""); break;

                default:
                    query = query.Where(filter.Key + " = " + filter.Value); break;
            }
        }

        // optional sorting
        if (!String.IsNullOrEmpty(sorting)) query = query.OrderBy(sorting);

        // Print the result set
        Console.WriteLine("Flights found:");
        foreach (var f in query)
        {
            Console.WriteLine($"Flight Nr {f.FlightNo} from {f.Departure} to {f.Destination}: {f.FreeSeats} free seats!");
        }
    }
}
```

以下 SQL 命令由该程序代码产生:

```sql
SELECT [flight].[FlightNo], [flight].[AircraftTypeID], [flight].[AirlineCode], [flight].[CopilotId], [flight].[FlightDate], [flight].[Departure], [flight].[Destination], [flight].[FreeSeats], [flight].[LastChange], [flight].[Memo], [flight].[NonSmokingFlight], [flight].[PilotId], [flight].[Price], [flight].[Seats], [flight].[Strikebound], [flight].[Timestamp], [flight].[Utilization]
FROM [Flight] AS [flight]
WHERE ((([flight].[FlightNo] < 1000) AND ([flight].[Departure] = N'Berlin')) AND ([flight].[Destination] = N'Rome')) AND ([flight].[PilotId] = 57)
ORDER BY [flight].[FreeSeats] DESC
```