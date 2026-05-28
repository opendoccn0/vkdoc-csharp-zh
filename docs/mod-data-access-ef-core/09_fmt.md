# 九、对象关系和加载策略

对象模型描述了不同类的实例之间的关系（例如，`Flight`和`Pilot`之间的关系）或者同一类的其他实例之间的关系（例如，参见`Employees`类中的`Supervisor`属性）。何时以及如何加载关系对象的问题不仅对软件开发人员至关重要，而且对应用的性能也至关重要。

## 装载策略概述

经典实体框架支持四种连接对象加载策略：自动延迟加载、显式加载、急切加载和预加载与关系修复（见图 9-1）。在 Entity Framework Core 1.0 中，只有急切的加载和预加载。实体框架核心 1.1 引入了显式加载。实体框架 Core 2.0 中还不存在惰性加载，但在 2.1 版本中将会引入（见附录 C）。

![A461790_1_En_9_Fig1_HTML.jpg](img/A461790_1_En_9_Fig1_HTML.jpg)

图 9-1

Loading strategies in the Entity Framework 1.0 to 6.x. Entity Framework Core currently supports only three strategies; lazy loading is missing.

## 查看默认行为

默认情况下，实体框架核心将自己限制为在查询中加载实际请求的对象，而不会自动加载链接的对象。以下 LINQ 查询仅加载飞行对象。与航班相关联的`Pilot`、`Booking`、`Airline`和`AircraftType`类型的对象不会自动加载。

```cs
List<Flight> list = (from x in ctx.FlightSet
                     where x.Departure == "Berlin" &&
                           x.FreeSeats > 0
                     orderby x.Date, x.Departure
                     select x).ToList();
```

对于默认设置来说，加载链接记录（称为快速加载）并不是一个好主意，因为在这种情况下，会加载以后不需要的数据。此外，关联的记录有关系；例如，预订与乘客相关。乘客也可以预订其他航班。如果您递归地加载所有这些相关的记录，那么在图 9-2 中的对象模型的例子中，您几乎肯定会将几乎所有的记录加载到 RAM 中，因为许多乘客通过共享航班与其他乘客相连。所以急切加载并不是一个好的默认设置。

![A461790_1_En_9_Fig2_HTML.jpg](img/A461790_1_En_9_Fig2_HTML.jpg)

图 9-2

Object model for the management of flights and related objects

即使你使用`Find()`加载单个对象，也不会加载链接的记录（见清单 9-1）。图 9-3 显示输出。

![A461790_1_En_9_Fig3_HTML.jpg](img/A461790_1_En_9_Fig3_HTML.jpg)

图 9-3

Output of Listing 9-1

```cs
public static void Demo_LazyLoading()
{
    CUI.MainHeadline(nameof(Demo_LazyLoading));

    using (var ctx = new WWWingsContext())
    {
        // Load only the flight
        var f = ctx.FlightSet.SingleOrDefault(x => x.FlightNo == 101);

        Console.WriteLine($"Flight Nr {f.FlightNo} from {f.Departure} to {f.Destination} has {f.FreeSeats} free seats!");
        if (f.Pilot != null) Console.WriteLine($"Pilot: {f.Pilot.Surname} has {f.Pilot.FlightAsPilotSet.Count} flights as pilot!");
        else Console.WriteLine("No pilot assigned!");
        if (f.Copilot != null) Console.WriteLine($"Copilot: {f.Copilot.Surname} has {f.Copilot.FlightAsCopilotSet.Count} flights as copilot!");
        else Console.WriteLine("No copilot assigned!");

        if (f.BookingSet is null) CUI.PrintError("No bookings :-(");
        else
        {
            Console.WriteLine("Number of passengers on this flight: " + f.BookingSet.Count);

            Console.WriteLine("Passengers on this flight:");
            foreach (var b in f.BookingSet)
            {
                Console.WriteLine("- Passenger #{0}: {1} {2}", b.Passenger.PersonID, b.Passenger.GivenName, b.Passenger.Surname);
            }
        }
    }
}
```

Listing 9-1 Unsuccessful Attempt to Access Connected Objects in Entity Framework Core

## 还没有偷懒加载

前面的示例在第一步中只加载经典实体框架中明确请求的航班，但是在接下来的程序代码行中，飞行员和副驾驶信息（以及他们的其他航班）以及带有乘客数据的预订将通过延迟加载加载。实体框架会一个接一个地向数据库发送大量的`SELECT`命令。使用多少命令取决于该航班的乘客数量。

然而，在实体框架核心的情况下，列表 9-1 不加载飞行员、副驾驶或乘客。微软还没有实现实体框架核心的延迟加载。

Preview

实体框架核心版本 2.1 计划提供对延迟加载的基本支持；参见附录 C。

延迟加载涉及一个特殊的实现挑战，因为 OR 映射器必须捕获对任何对象引用的任何访问，以便根据需要重新加载连接的对象。这种拦截是通过对单个引用和类集合使用特定的类来完成的。

在经典的实体框架中，您可以通过使用某些支持延迟加载的类和大多数不可见的运行时代理对象来实现延迟加载。两者都将在实体框架核心 2.1 中提供。

当您不需要在 Entity Framework Core 中预加载链接的记录时，使用惰性加载会非常好。一个典型的例子是屏幕上的主从视图。如果有许多主记录，预先为每个主记录加载明细记录会浪费时间。相反，您将请求用户刚刚单击的主记录的详细记录。在经典的实体框架核心中，当点击主数据记录时，您可以通过延迟加载实现主从显示，而无需更多的程序代码。在 Entity Framework Core 1.x 和 2.0 中，不幸的是，您必须拦截点击并显式加载详细数据记录。

## 显式加载

在 2016 年发布的实体框架核心 1.1 版中，微软对显式重载功能进行了改造。您使用方法`Reference()`（针对单个对象）、`Collection()`（针对集合），然后使用`Load()`来指定相关对象应该被加载。

然而，这些方法在实体对象本身上是不可用的，而是类`EntityEntry<T>`的一部分，它是由类`DbContext`中的方法`Entry()`获得的（参见清单 9-2）。使用`IsLoaded()`可以检查对象是否已经加载。`IsLoaded()`即使数据库中没有匹配的对象，也返回 true。因此，它不指示导航关系是否有计数器对象；它指示在当前上下文实例中是否曾经为该实例加载过合适的对象。因此，如果在清单 9-2 中，101 航班已经有一个指定的飞行员（默克尔夫人）但没有副驾驶，这将导致图 9-4 中的输出。

Important

理解`Load()`的每一次执行都将导致向数据库管理系统显式提交一个 SQL 命令是很重要的。

![A461790_1_En_9_Fig4_HTML.jpg](img/A461790_1_En_9_Fig4_HTML.jpg)

图 9-4

Output of Listing 9-2

## 急切装载

和经典的实体框架一样，实体框架核心支持急切加载。但是，语法有了一点变化。

在经典的实体框架 1.0 和 4.0 版本中(从来没有 2.0 和 3.0 版本)，你可以用`Include()`指定一个只有导航属性名称的字符串；编译器没有检查该字符串。从第三个版本开始(版本号 4.1)，可以为导航属性指定健壮的 lambda 表达式，而不是字符串。对于多级加载路径，您必须嵌套 lambda 表达式并使用`Select()`方法。

在 Entity Framework Core 中，仍然有字符串和 lambda 表达式，但是 lambda 表达式的语法略有修改。新的扩展方法`ThenInclude()`可以用于嵌套关系，而不是使用`Select()`，就像`ThenOrderBy()`用于跨多列排序一样。清单 9-3 显示了带有以下链接数据的航班的紧急加载:

*   每个预订的预订和乘客信息:`Include(b => b.Bookings).ThenInclude(p => p.Passenger)`

*   飞行员和作为飞行员的其他航班:`Include(b => b.Pilot).ThenInclude(p => p.FlightAsPilotSet)`

*   副驾驶和作为副驾驶的其他航班:`Include(b => b.Co-Pilot).ThenInclude(p => p.FlightAsCopilotSet)`

### 代码示例：显式加载

```cs
public static void Demo_ExplizitLoading_v11()
{
    CUI.MainHeadline(nameof(Demo_ExplizitLoading_v11));

    using (var ctx = new WWWingsContext())
    {
        // Load only the flight
        var f = ctx.FlightSet
              .SingleOrDefault(x => x.FlightNo == 101);

        Console.WriteLine($"Flight Nr {f.FlightNo} from {f.Departure} to {f.Destination} has {f.FreeSeats} free seats!");

        // Now load the pilot and copilot
        if (!ctx.Entry(f).Reference(x => x.Pilot).IsLoaded)
            ctx.Entry(f).Reference(x => x.Pilot).Load();
        if (!ctx.Entry(f).Reference(x => x.Copilot).IsLoaded)
            ctx.Entry(f).Reference(x => x.Copilot).Load();

        // Check if loaded
        if (ctx.Entry(f).Reference(x => x.Pilot).IsLoaded) Console.WriteLine("Pilot is loaded!");
        if (ctx.Entry(f).Reference(x => x.Copilot).IsLoaded) Console.WriteLine("Copilot is loaded!");

        if (f.Pilot != null) Console.WriteLine($"Pilot: {f.Pilot.Surname} has {f.Pilot.FlightAsPilotSet.Count} flights as pilot!");
        else Console.WriteLine("No pilot assigned!");
        if (f.Copilot != null) Console.WriteLine($"Copilot: {f.Copilot.Surname} has {f.Copilot.FlightAsCopilotSet.Count} flights as copilot!");
        else Console.WriteLine("No copilot assigned!");

        // No download the booking list
        if (!ctx.Entry(f).Collection(x => x.BookingSet).IsLoaded)
            ctx.Entry(f).Collection(x => x.BookingSet).Load();

        Console.WriteLine("Number of passengers on this flight: " + f.BookingSet.Count);
        Console.WriteLine("Passengers on this flight:");
        foreach (var b in f.BookingSet)
        {
            // Now load the passenger object for this booking
            if (!ctx.Entry(b).Reference(x => x.Passenger).IsLoaded)
                ctx.Entry(b).Reference(x => x.Passenger).Load();
            Console.WriteLine("- Passenger #{0}: {1} {2}", b.Passenger.PersonID, b.Passenger.GivenName, b.Passenger.Surname);
        }
    }
}
```

**清单 9-2** 使用显式加载时，Entity Framework Core 会向数据库发送大量独立的 SQL 命令。

# Listing 9-3 With Eager Loading You Can Use the Connected Objects in Entity Framework Core

```cs
public static void Demo_EagerLoading()
{
    CUI.MainHeadline(nameof(Demo_EagerLoading));

    using (var ctx = new WWWingsContext())
    {
        var flightNo = 101;

        // Load the flight and some connected objects via Eager Loading
        var f = ctx.FlightSet
              .Include(b => b.BookingSet).ThenInclude(p => p.Passenger)
              .Include(b => b.Pilot).ThenInclude(p => p.FlightAsPilotSet)
              .Include(b => b.Copilot).ThenInclude(p => p.FlightAsCopilotSet)
              .SingleOrDefault(x => x.FlightNo == flightNo);

        Console.WriteLine($"Flight Nr {f.FlightNo} from {f.Departure} to {f.Destination} has {f.FreeSeats} free seats!");
        if (f.Pilot != null) Console.WriteLine($"Pilot: {f.Pilot.Surname} has {f.Pilot.FlightAsPilotSet.Count} flights as a pilot!");
        else Console.WriteLine("No pilot assigned!");
        if (f.Copilot != null) Console.WriteLine($"Copilot: {f.Copilot.Surname} has {f.Copilot.FlightAsCopilotSet.Count} flights as a Copilot!");
        else Console.WriteLine("No Copilot assigned!");

        Console.WriteLine("Number of passengers on this flight: " + f.BookingSet.Count);
        Console.WriteLine("Passengers on this flight:");
        foreach (var b in f.BookingSet)
        {
            Console.WriteLine("- Passenger #{0}: {1} {2}", b.Passenger.PersonID, b.Passenger.GivenName, b.Passenger.Surname);
        }
    }
}
```

## 图 9-5 显示了输出

`Pilot`和`Copilot`信息以及已预订的乘客名单均可用。

### Attention

只有当类具有适当的属性或字段时，编译器才会用`Include()`和`ThenInclude()`进行检查。它不检查这是否也是另一个实体类的导航属性。如果它不是导航属性，则直到运行时才会出现以下错误:“属性 xy 不是实体类型‘ab’的导航属性。“Include(string)”方法只能与“.”一起使用导航属性名称的分隔列表。"

![A461790_1_En_9_Fig5_HTML.jpg](img/A461790_1_En_9_Fig5_HTML.jpg)

## 图 9-6

SQL Server Profiler shows the four SQL commands that the eager loading example triggers in Entity Framework Core

然而，与传统的实体框架还有一个重要的区别。虽然 Entity Framework 1.0 到 6.x 版本只向数据库管理系统发送了一个大型的`SELECT`命令，但 Entity Framework 核心决定将查询分成四个步骤(参见图 9-6 )，如下所示:

1.  首先，用 employee 表中的 join 装载航班，该表还包含飞行员信息(通过层次映射的表)。

2.  第二步，实体框架核心加载副驾驶的其他航班。

3.  第三步，实体框架核心加载飞行员的其他飞行。

4.  在最后一步中，实体框架核心加载乘客详细信息。

![A461790_1_En_9_Fig6_HTML.jpg](img/A461790_1_En_9_Fig6_HTML.jpg)

这种策略比执行一个大的`SELECT`命令更快，该命令返回一大组重复记录的结果，然后 OR mapper 必须反汇编并清理重复的记录。将`SELECT`命令从实体框架核心中分离出来的策略也可能会更慢，因为数据库管理系统的每次往返都需要时间。在经典的实体框架中，您可以选择将一条急切的加载指令切割成多大的长度，以及将它加载到哪里。在实体框架核心中，您失去了对数据库管理系统往返次数的控制。

# 关系修复

关系修正是实体框架核心的一种机制，在经典的实体框架中已经存在。关系修正在 RAM 中的两个对象之间执行以下操作:

*   情况 1:当数据库中通过外键相关的两个对象被独立加载时，实体框架核心通过它们定义的导航属性建立两个对象之间的关系。

*   情况 2:当一个对象在 RAM 中被创建或者被修改为通过外键与 RAM 中的另一个对象相关时，实体框架核心通过它们定义的导航属性建立两者之间的关系。

*   情况 3a:当 RAM 中的一个对象通过导航连接到 RAM 中的另一个对象，并且与另一个方向的导航也存在双向关系时，实体框架核心也更新另一个导航属性。

*   情况 3b:当 RAM 中的一个对象使用外键属性连接到 RAM 中的另一个对象时，实体框架核心更新这两个对象上的其他导航属性。

### Note

在情况 3a 和 3b 中，直到调用了`ctx.ChangeTracker.DetectChanges()`才会执行关系修正。与经典的实体框架不同，实体框架核心不再自动调用几乎所有 API 函数上的`DetectChanges()`调用，这是一个性能问题。实体框架核心只在`ctx.SaveChanges()`、`ctx.Entry()`、`ctx.Entries()`上运行`DetectChanges()`以及方法`DbSet<T>().Add()`。

## 案例 1 的示例

在清单 9-4 中，一个航班首先被加载到`flight`变量中。然后对于飞行，打印出`Pilot`对象的`PilotId`值。然而，`Pilot`对象此时还不可用，因为它没有与 flight 一起加载，并且实体框架核心目前不支持延迟加载。

然后使用 ID 将`Flight`对象的`Pilot`对象单独加载到变量`pilot`中。`Pilot`对象和`Flight`对象现在通常会彼此分离。然而，`flight.Pilot`的输出显示实体框架核心已经通过关系修复建立了关系。同样，后向关系也被记录了下来；`pilot.FlightAsPilotSet`显示之前加载的航班。

### Note

该飞行员的进一步飞行可能包括在数据库中，但没有出现在这里，因为它们没有被加载。

```cs
public static void RelationshipFixUp_Case1()
{
    CUI.MainHeadline(nameof(RelationshipFixUp_Case1));

    using (var ctx = new WWWingsContext())
    {
        int flightNr = 101;

        // 1. Just load the flight
        var flight = ctx.FlightSet.Find(flightNr);

        // 2. Output of the pilot of the Flight
        Console.WriteLine(flight.PilotId + ": " + (flight.Pilot != null ? flight.Pilot.ToString() : "Pilot not loaded!"));

        // 3. Load the pilot separately
        var pilot = ctx.PilotSet.Find(flight.PilotId);

        // 4. Output of the Pilot of the Flight: Pilot now available
        Console.WriteLine(flight.PilotId + ": " + (flight.Pilot != null ? flight.Pilot.ToString() : "Pilot not loaded!"));

        // 5. Output the list of flights of this pilot
        foreach (var f in pilot.FlightAsPilotSet)
        {
            Console.WriteLine(f);
        }
    }
}
```

**Listing 9-4** Relationship Fixup in Case 1

与经典实体框架一样，如果导航属性为空，实体框架核心还会将集合类型的实例分配给导航属性，作为关系修正的一部分。

无论您在声明导航属性时使用接口还是类作为类型，这种自动化都会存在。如果使用集合类，实体框架核心实例化集合类。在用接口类型声明导航属性的情况下，实体框架核心选择适当的集合类。使用`ICollection<T>`，选择类别`HashSet<T>`。用`IList<T>`选择`List<T>`类。

## 情况 2 的示例

在案例 2 的清单 9-5 中，加载了一个引导。起初，RAM 中没有来自飞行员的航班。然后创建一个新的航班，这个航班被分配加载的`Pilot`的`PilotID`。当调用`ctx.FlightSet.Add()`时，实体框架核心执行关系修正，从而填充`Pilot`对象的名为`FlightAsPilotSet`的导航属性和名为`flying.Pilot`的导航属性。

```cs
public static void RelationshipFixUp_Case2()
{
    CUI.MainHeadline(nameof(RelationshipFixUp_Case2));
    void PrintPilot(Pilot pilot)
    {
        CUI.PrintSuccess(pilot.ToString());
        if (pilot.FlightAsPilotSet != null)
        {
            Console.WriteLine("Flights of this pilot:");
            foreach (var f in pilot.FlightAsPilotSet)
            {
                Console.WriteLine(f);
            }
        }
        else
        {
            CUI.PrintWarning("No flights!");
        }
    }

    using (var ctx = new WWWingsContext())
    {
        // Load a Pilot
        var pilot = ctx.PilotSet.FirstOrDefault();

        // Print pilot and his flights
        PrintPilot(pilot);
        // Create a new flight for this pilot
        var flight = new Flight();
        flight.Departure = "Berlin";
        flight.Destination = "Berlin";
        flight.Date = DateTime.Now.AddDays(10);
        flight.FlightNo = ctx.FlightSet.Max(x => x.FlightNo) + 1;
        flight.PilotId = pilot.PersonID;
        ctx.FlightSet.Add(flight);

        // Print pilot and his flights
        PrintPilot(pilot);
        // Print pilot of the new flight
        Console.WriteLine(flight.Pilot);
    }
}
```

**Listing 9-5** Relationship Fixup in Case 2

## 情况 3 的示例

表 9-1 可选地包括情况 3a 和 3b。在本例中，首先加载一个`flight`。然后通过`PilotID`(情况 3a)或导航属性(情况 3b)加载并分配任何飞行员到加载的航班。然而，实体框架核心不会在这里自动运行关系修复操作。在情况 3a 中，`flight.Pilot`和`pilot.FlightsAsPilotSet`为空。这只随着`ctx.ChangeTracker.DetectChanges()`的召唤而改变。3b 情况下，`Flight.Pilot`手动填充，调用`ctx.ChangeTracker.DetectChanges()`后`Pilot.FlightAsPilotSet`变为填充。清单 9-6 显示了关系修复。

**表 9-1** Comparing the Behavior of Cases 3a and 3b

| | 案例 3a | 案例 3b |
| :-- | :-- | :-- |
| 分配 | `flight.Pilot = pilot` | `flight.PilotId = pilot.PersonID` |
| `Flight.Pilot` | `filled` | `filled after DetectChanges()` |
| `Flight.PilotID` | `filled` | `filled` |
| `Pilot.FlightAsPilotSet` | `filled after DetectChanges()` | `filled after DetectChanges()` |

```markdown
```cs
public static void RelationshipFixUp_Case3()
{
    CUI.MainHeadline(nameof(RelationshipFixUp_Case3));

    // Inline helper for output (>= C# 7.0)
    void PrintflightPilot(Flight flight, Pilot pilot)
    {
        CUI.PrintSuccess(flight);
        Console.WriteLine(flight.PilotId + ": " + (flight.Pilot != null ? flight.Pilot.ToString() : "Pilot not loaded!"));
        CUI.PrintSuccess(pilot.ToString());
        if (pilot.FlightAsPilotSet != null)
        {
            Console.WriteLine("Flights of this pilot:");
            foreach (var f in pilot.FlightAsPilotSet)
            {
                Console.WriteLine(f);
            }
        }
        else
        {
            CUI.PrintWarning("No flights!");
        }
    }

    using (var ctx = new WWWingsContext())
    {
        int flightNr = 101;

        CUI.Headline("Load flight");

        var flight = ctx.FlightSet.Find(flightNr);
        Console.WriteLine(flight);
        // Pilot of this flight
        Console.WriteLine(flight.PilotId + ": " + (flight.Pilot != null ? flight.Pilot.ToString() : "Pilot not loaded!"));

        CUI.Headline("Load pilot");
        var pilot = ctx.PilotSet.FirstOrDefault();
        Console.WriteLine(pilot);

        CUI.Headline("Assign a new pilot");
        flight.Pilot = pilot;  // Case 3a
        //flight.PilotId = pilot.PersonID; // Case 3b

        // Determine which relationships exist
        PrintflightPilot(flight, pilot);

        // Here you have to trigger the Relationshop fixup yourself
        CUI.Headline("DetectChanges...");
        ctx.ChangeTracker.DetectChanges();

        // Determine which relationships exist
        PrintflightPilot(flight, pilot);
    }
}
```

`Listing 9-6` Relationship Fixup in Case 3

### 预加载关系修正

像经典的实体框架一样，实体框架核心支持另一种加载策略:预加载和 RAM 中的关系修复操作。您显式地为连接的对象发出几个 LINQ 命令，OR mapper 将新添加的对象在它们与那些已经在 RAM 中的对象具体化之后放在一起。在以下语句之后，当访问`flight.Pilot`和`flight.Copilot`时，101 航班以及 101 航班的`Pilot`和`Copilot`对象可以在 RAM 中找到:

```cs
var Flight = ctx.FlightSet.SingleOrDefault(x => x.FlightNo == 101);

ctx.PilotSet.Where(p => p.FlightAsPilotSet.Any(x => x.FlightNo == 101) || p.FlightAsCopilotSet.Any(x => x.FlightNo == 101)).ToList();
```

当加载两个导频时，实体框架核心识别出 RAM 中已经有一个`Flight`对象，需要这两个导频作为`Pilot`或`Copilot`。然后用 RAM 中的两个`Pilot`对象编译`Flight`对象(通过关系修复，如前所述)。

虽然 Flight 101 的`Pilot`和`Copilot`对象是在前两行中专门加载的，但是您也可以使用关系修复进行缓存优化。清单 9-7 显示所有飞行员和部分航班都是满载的。对于每个加载的飞行，`Pilot`和`Copilot`对象都是可用的。当然，和缓存一样，这里需要更多一点的 RAM，因为你还会加载从不需要的`Pilot`对象。此外，您必须意识到，您可能会遇到一个时间性问题，因为依赖数据与主数据处于同一级别。但这一直是缓存的行为方式。但是，您可以节省数据库管理系统的往返行程，并提高其速度。

清单 9-7 还显示了当加载两个飞行员的信息时，您可以通过使用导航属性和`Any()`方法来避免实体框架核心中的连接操作符。`Any()`检查是否至少有一条记录符合或不符合条件。在前一种情况下，`Pilot`对象被分配一次作为您正在寻找的`Flight`的`Pilot`或`Copilot`就足够了。在其他情况下，如果想要处理一组满足或不满足条件的记录，可以使用 LINQ `All()`方法。

**Note**

值得注意的是，先前两个导频的加载和下一个示例中所有导频的加载都没有将 LINQ 查询的结果赋给变量。事实上，这是不必要的，因为实体框架核心(像经典的实体框架一样)在它的一级缓存中包含了对所有曾经被加载到上下文类的特定实例中的对象的引用。因此，关系修正在没有变量存储的情况下也能工作。给一个变量(`List<Pilot> allPilot = ctx.PilotSet.ToList()`)赋值当然是无害的，但是如果你需要一个程序流中所有飞行员的列表，这可能是有用的。还应该注意的是，关系修正并不在上下文的所有实例中起作用。为此目的所需的二级缓存在实体框架核心中尚不可用，但可作为附加组件使用(参见第十七章和第二十章)。

```cs
public static void Demo_PreLoadingPilotenCaching()
{
    CUI.MainHeadline(nameof(Demo_PreLoadingPilotenCaching));

    using (var ctx = new WWWingsContext())
    {

        // 1. Load ALL pilots
        ctx.PilotSet.ToList();

        // 2. Load only several flights. The Pilot and Copilot object will then be available for every flight!
        var FlightNrListe = new List<int>() { 101, 117, 119, 118 };
        foreach (var FlightNr in FlightNrListe)
        {
            var f = ctx.FlightSet
                .SingleOrDefault(x => x.FlightNo == FlightNr);

            Console.WriteLine($"Flight Nr {f.FlightNo} from {f.Departure} to {f.Destination} has {f.FreeSeats} free seats!");
            if (f.Pilot != null) Console.WriteLine($"Pilot: {f.Pilot.Surname} has {f.Pilot.FlightAsPilotSet.Count} flights as pilot!");
            else Console.WriteLine("No pilot assigned!");
            if (f.Copilot != null)
                Console.WriteLine($"Copilot: {f.Copilot.Surname} has {f.Copilot.FlightAsCopilotSet.Count} flights as copilot!");
            else Console.WriteLine("No copilot assigned!");
        }
    }
}
```

`Listing 9-7` Caching of All Pilots
```

# 清单 9-8：预加载与关系修正

清单 9-8 显示了将所有飞行员和乘客数据加载到一次飞行中的原始任务的重新设计，这次是预加载和关系修正，而不是急切加载。在这里，航班、飞行员、飞行员的其他航班、预订和乘客被单独加载。因此，代码向数据库管理系统发送了五个`SELECT`命令（与解决方案在急切加载时发送的四个`SELECT`命令相反），但是避免了一些连接。图 9-7 显示了输出。

![A461790_1_En_9_Fig7_HTML.jpg](img/A461790_1_En_9_Fig7_HTML.jpg)

## 图 9-7

SQL Server Profiler shows the five SQL commands in Listing 9-8

```cs
/// <summary>
  /// Provides Pilot, booking and passenger information via Preloading / RelationshipFixup
  /// </ summary>
  public static void Demo_PreLoading()
  {
   CUI.Headline ( "Demo_PreLoading");
  using (var ctx = new WWWingsContext())
   {
    int Flight no = 101;

    // 1\. Just load the Flight

var f = ctx.FlightSet

30.4 SingleOrDefault (x => x.FlightNo == FlightNo);

    // 2\. Load both Pilots
     ctx.PilotSet.Where (p => p.FlightAsPilotSet.Any (x => x.FlightNo == FlightNo) || p.FlightAsCopilotSet.Any (x => x.FlightNo == FlightNo)).ToList();

    // 3\. Load other Pilots' Flights
     ctx.FlightSet.Where (x => x.PilotId == f.PilotId || x.CopilotId == f.CopilotId).ToList();

    // 4\. Loading bookings
     ctx.BuchungSet.Where (x => x.FlightNo == FlightNo).ToList();

    // 5\. Load passengers
     ctx.PassengerSet.Where (p => p.BookingsAny (x => x.FlightNo == FlightNo)).ToList();

// not necessary: ctx.ChangeTracker.DetectChanges();

     Console.WriteLine ($ "Flight No {f.FlightNo} from {f.Departure} to {f.Destination} has {f.FreeSeats} FreeSeats! ");

if (f.Pilot   != null) Console.WriteLine ($ "Pilot:   {f.Pilot.Name} has {f.Pilot.FlightAsPilotSet.Count} Flights as a Pilot! ");

else console.WriteLine ("No Pilot assigned!");

if (f.Copilot   != null) Console.WriteLine ($ "Copilot:   {f.Copilot.Name} has {f.Copilot.FlightAsCopilotSet.Count} Flights as copilot! ");

else console.WriteLine ("No Copilot assigned!");

     Console.WriteLine ("Number of passengers on this Flight:" + f.BookingsCount);
     Console.WriteLine ("Passengers on this Flight:");

foreach (var b in f.Bookings

    {
      Console.WriteLine ("- Passenger # {0}: {1} {2}", b.Passenger.PersonID,   b.Passenger.First given name,   b.Passenger.Nam
    }
   }
  }
```

Listing 9-8 Loading Flights, Pilots, Bookings, and Passengers in Separate LINQ Commands

如果下列一个或多个条件为真，则关系修复技巧具有正面效果：

*   主数据的结果集大，从属数据量小。
*   有几种不同的相关数据集可以预加载。
*   预加载的对象很少是可变（父）数据。
*   您在具有相同依赖数据的单个上下文实例中运行多个查询。

在速度比较中，即使在这里讨论的装载飞行员和乘客的情况下，它已经显示了预载的速度优势。图 9-8 所示的测量是为了避免 51 个周期的测量偏差，第一遍（实体框架核心上下文的冷启动，可能还有数据库）没有考虑在内。此外，所有屏幕版本都进行了扩展。

当然，您可以随意混合急切加载和预加载。然而，在实践中，你必须为每种情况找到最佳的比例。

![A461790_1_En_9_Fig8_HTML.png](img/A461790_1_En_9_Fig8_HTML.png)

## 图 9-8

Speed comparison of eager loading and preloading for 50 flight records with all the related pilots and passengers