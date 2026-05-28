# 8. 排序、筛选与分页

在本章中，你将在前七章所学内容的基础上继续深入。到目前为止，你已经使用代码优先方法创建了一个数据库，现在可以开始以更健壮的方式处理数据了。换句话说，既然数据库结构已经就绪，是时候学习如何将其用于企业级应用了。

## 是时候学习 LINQ 了

既然库存管理器的数据模型已经建立，并且你也有 `InventoryDBContext` 来获取数据，那么就该在你的解决方案中开始学习和使用 `LINQ` 了。需要明确的是，`LINQ` 并不仅限于 `Entity Framework`，它还可以用于 `LINQ to Objects`、`LINQ to XML`，甚至 `LINQ to ADO.Net`，所以不要误以为 `LINQ` 只能与 `Entity Framework` 配合使用。就本书的工作而言，你将聚焦于 `LINQ to Entities`，它允许你通过 `LINQ` 与 `EF` 交互。不过在继续之前，必须先正视一个显而易见的问题。也许你曾听过 LINQ 性能不佳的说法。首先要理解的是，这种说法根本不成立。

### LINQ 通常不是问题所在

关于 LINQ 和 EF 最常见的误解之一是认为 LINQ 运行缓慢且臃肿。此外，许多开发者在让 LINQ 高效运行的一些概念上也曾遇到困难。答案是肯定的，LINQ 的性能确实非常高。真正的问题并非 LINQ 本身，而在于开发者实现 LINQ 的方式。与任何编程语言一样，如果开发者没有正确配置环境，语言就无法发挥最佳性能。

### 使用探查器或其他工具

有时你可以立即发现并修复查询中的问题。但在其他情况下，你可能收到用户反馈说页面加载时间过长，而你甚至不知道存在性能问题，因为你从未在负载下或具有数百万条记录可搜索的数据库上测试过某个特定功能。为了确保你的代码不会引发问题，拥有一类能够帮助你跟踪执行过程并在瓶颈出现时识别它们的工具至关重要。

为此，有许多工具可用，其中最流行的是 `Entity Framework Profiler`。`Entity Framework Profiler` 是一款用于确定代码执行瓶颈及其他问题的可靠工具，但使用它需要购买许可证。

在处理 Web 解决方案时，还有另一个我强烈推荐的替代工具，名为 `Stackify Prefix`。使用免费版 `Prefix` 需要你在机器上安装一个程序，并且在撰写本文时，`Prefix` 的免费版仅适用于 Web 解决方案。如果想使用 `Prefix` 处理非 Web 解决方案，则需要升级到付费版本。

任何开发者都可以使用的另一个工具是 `SQL Server Profiler`，你可以轻松地在 `SSMS` 中开启它，以监视对数据库的实时调用。该探查器对于查看数据库调用的情况也非常有用。这个工具的主要缺点是，如果不进行配置，`SQL Server Profiler` 可能会产生过多杂音。此外，要正确设置筛选器以便有效使用该工具，需要经过大量练习。为学习目的，本书的活动中将使用此工具，但我也强烈建议你有时间时去了解一下其他可用的工具。

## 问题与解决方案

为了确保你不陷入一些常见的不正确实现中，你首先将检查几个语句，然后分析它们存在的问题，以及正确实现代码的方式。

### 问题 #1：预获取结果，然后在代码中迭代以筛选结果

Entity Framework 有很多擅长的方面。EF 处理得好的一个方面是按需延迟加载结果。延迟加载本质上是一种在需要时恰好获取数据的技术，而不会在不需要时拉取所有数据。

一个典型的例子是，当你构建查询以将数据放入列表时。查询中的数据仅在查询执行时才会被拉取。这就是为什么在调试应用程序时，你可能会在调试数据库调用时看到诸如“展开结果视图将枚举 `IEnumerable`”之类的语句。展开操作会强制执行，因为之前不需要，所以加载尚未发生。

由于这种实现方式以及围绕它的误解，使用 Entity Framework 时最常见的问题之一就是：先触发这些执行，然后对数据执行本应在执行之前完成的额外操作。

你可以这样理解。如果你要粉刷一个房间，你知道你需要油漆刷和油漆。你有三种方法来完成这项任务。第一种是拿一大堆东西，即使你不需要。第二种是延迟加载，第三种是预先加载。

首先，你可以去商店买一大堆用品、刷子、好几加仑的油漆和底漆；把它们都带回家；然后开始项目。最后，你很可能会有很多浪费，因为你买了大量材料却没有考虑你真正需要什么。这与延迟加载相反，而且通常成本很高，因为有了所有这些材料，你必须找个地方存放它们，并从中筛选出你真正需要的。

第二种方法是，你去商店买几加仑油漆和底漆以及几把刷子，然后回家开始工作。当你准备好时，你再跑一趟商店买些油漆，可能还需要一些额外的刷子和胶带，因为你意识到你需要遮挡一扇窗户，而你现有的刷子太大，无法处理你需要的精细细节。这种方法类似于延迟加载。

最后一种处理问题的方法是，先测量房间，然后列出你需要的所有材料清单，接着去商店，只带回家你需要的材料。在这种方法中，你不会产生太多浪费，因为你只购买并带回了你需要的东西。你可能还会根据预测的材料，预估一些你可能需要的东西，所以你可能也会带上它们。当你回到家时，你需要筛选的东西更少，通常只有你需要的材料。这种方法类似于一个称为预先加载的概念。

将其应用于数据库编程，请考虑以下语句：

```
var query = db.Person.ToList().OrderByDescending(x => x.LastName);
```

与以下语句对比：

```
var query = db.Person.OrderByDescending(x => x.LastName);
```

然后，在代码中使用任一查询来获取前十条记录：

```
var result = query.Take(10);
foreach (var person in result)
```

在第一个示例中，调用 `ToList` 获取结果会首先返回表中的所有结果，然后在应用程序端的内存中迭代这些结果以对所有表行进行排序。而在第二个查询中，延迟执行允许在执行之前应用转换，因此只需要处理有限的结果集。正如预期的那样，在大多数情况下，第二个查询的性能要好得多，因为数据库执行排序，并且结果集限制为十条记录，而不是整个列表。

### 问题 #2：未断开数据连接

如果你已经完成了前面章节中的活动，那么你已经在工作中看到了一些用于获取数据以进行显示的查询。在这些查询中，你执行了类似 `<DBContext>.<Entity>.ToList()` 的操作，从而获取了数据库中对象的列表。当时你可能不知道的是，结果集中的每个实体都启用了更改跟踪。更改跟踪允许 `DBContext` 跟踪已发生的更改，以便你可以执行任何更新并将更改保存回数据库。

如果你要对数据做的唯一事情就是渲染它以供查看，则无需跟踪更改。此外，如果你在像 Web 这样的无状态环境中工作，当你将要执行更新时，你可能会在将数据与适当的更新进行整合之前，再次检索要更新的数据。再次考虑以下代码，它可用于获取 `Person` 对象列表，并将这些人员显示在网格中以供查看：

```
var query = db.Person.OrderByDescending(x => x.LastName);
var result = query.Take(10);
foreach (var person in result)
```

用户随后可能会选择其中一个 `Person` 对象进行修改，然后进行更改并将数据回发到控制器，控制器随后会通过 `Id` 检索该 `Person`，更新字段，然后保存更改。

在此类场景及类似场景中，第一次调用本可以以断开连接的方式完成，如下所示：

```
var query = db.Person.AsNoTracking().OrderByDescending(x => x.LastName);
var result = query.Take(10);
foreach (var person in result)
```

甚至可以将你的 Entity Framework `DBContext` 设置为默认情况下所有请求都在不进行更改跟踪的情况下运行。这可以通过在 `DBContext` 构造函数中添加以下语句来实现：

```
ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking;
```

使用断开连接的结果集的主要优点是，由于应用程序不再跟踪该结果集的更改，因此性能更高，开销更少。

关于跟踪和断开连接的结果集的最后一点思考是，任何使用投影到 `DTO` 或匿名类的查询也不会跟踪实体，因为该 `DTO` 或匿名类不存在实体。在下一章深入研究 LINQ 与投影的概念时，你将更深入地了解如何使用 `DTO` 和匿名类。

### 问题 #3：`IEnumerable` 与 `IQueryable` 的抉择

在创建查询时，应该使用哪种对象类型？原因是什么？可供选择的类型有很多。在大多数查询中，最终结果是一个对象集合，通常以 `List<T>` 的形式呈现。正如你在问题 #1 中已经看到的，将结果直接放入 `List<T>` 并不总是理想的做法。这个问题本质上与过早将数据项放入列表是同一回事，但通过理解这里的差异，你可以很好地掌握在使用 EF 时如何编写最佳代码。

要深入探讨`IEnumerable`和`IQueryable`之间的区别，主要差异在于代码执行的时间和位置。查询是在服务器端执行还是在内存中执行？数据的过滤、排序、限制和/或转换又是在哪里进行的？这些问题是在确定查询性能时最关键的考量因素。表 8-1 展示了每种对象类型如何处理查询和过滤。

表 8-1

`IEnumerable`与`IQueryable`及其处理查询和过滤的方式

| | `IEnumerable` | `IQueryable` |
| --- | --- | --- |
| 初始查询 | 服务器端 | 服务器端 |
| 过滤 | 客户端 | 服务器端 |

查看该表，并结合本章到目前为止讨论的所有内容，现在应该很清楚：采用延迟执行的懒加载通常可以让你的查询性能更高，同时还能将结果限制为仅包含你需要的对象。

`IEnumerable`对象从一开始就需要拉取数据，这意味着在使用`IEnumerable`对象（例如`List<T>`）时，懒加载是不可行的。然而，`IQueryable`对象允许你构建包含过滤条件的完整查询，然后在执行时，最终只会将确切需要的数据拉取到内存中。

## 实际应用

在本章的下一部分，你将使用 LINQ 构建一些需要过滤、分页和排序的真实查询。在此过程中，你将审视一些效率不高的实现方式，然后修复这些查询，从而全面掌握如何编写最高效的查询来完成手头的任务。

## 活动 8-1：排序、分页与过滤

在此活动中，你将使用 LINQ 为你的应用程序构建健壮且高效的查询。

在大多数应用程序中，都有一些需求需要显示一个包含每个对象数据的网格或对象列表。此外，应用程序通常还为用户提供排序功能、基于文本搜索匹配项的功能，以及分页浏览结果的功能。

正如你之前所读到的，可选方案包括：一次性获取所有结果然后在内存中过滤，或者只拉取当前需要显示的数据，并可能依赖懒加载在需要时获取更多数据。根据你要实现的目标，每种方法都有其优缺点需要考虑。一如既往，作为开发者，你需要做出正确的选择。

对于第 8 章的活动，你可以花些时间用大量记录来构建完整的`Items`数据库。如果你更愿意继续使用自己的`Items`数据库，请随意这样做。然而，为了节省时间并帮助阐明低效查询的后果，第 8 章的活动将指向你之前安装的`AdventureWorks`数据库实例，该数据库包含大量记录，有助于进一步说明使用 LINQ 获取数据时不同方法的效率。

如果由于某种原因你没有安装`AdventureWorks`，可以回顾第 2 章的活动，其中详细介绍了如何还原`AdventureWorks`数据库的备份。

### 任务 0：准备工作

对于此活动，最简单的方法是直接获取一份起始文件`EFCore_Activity08-1_StarterFiles`，特别是如果你没有完成第 3 章末尾的活动。如果你确实完成了活动 3-1，也可以随意使用该解决方案末尾的文件。在此活动中，代码将针对`AdventureWorks`数据库运行。因此，你不需要执行任何迁移，但应确保连接字符串正确，并且在开始此活动的任务之前文件能够正常运行。有关使用起始文件的更多信息，请参阅附录 A。

如果出于某种原因，你更愿意自己创建起始包，也很容易做到。步骤并不复杂，只需按照以下说明操作：

1.  创建一个新的 .Net Core 控制台项目，目标框架为 .Net 6，项目名称类似`Activity0801`。

2.  找到第 3 章活动 1 末尾的`EFCore_DbLibrary`项目文件夹（如果你没有自己的版本，可以使用最终文件版本），将其复制到你的本地解决方案目录中，并在你的新活动项目中添加对该项目的引用。

3.  从第 7 章的任意项目中找到`InventoryHelpers`项目文件夹，将其复制到你的本地解决方案目录中，并在活动项目中添加对该项目的项目引用。

4.  将活动 3-1 项目中的`appsettings.json`文件添加到主活动项目中，以包含`AdventureWorks`数据库的连接字符串，然后根据需要编辑连接字符串以连接到你的本地`AdventureWorks`版本。不要忘记将该文件标记为内容，并设置操作“如果较新则复制”。

5.  使用“管理解决方案的 NuGet 包”对话框，逐个安装以下 NuGet 包：
    1.  `Microsoft.EntityFrameworkCore`
    2.  `Microsoft.EntityFrameworkCore.Design`
    3.  `Microsoft.EntityFrameworkCore.SqlServer`
    4.  `Microsoft.Extensions.Configuration.FileExtensions`
    5.  `Microsoft.Extensions.Configuration`
    6.  `Microsoft.Extensions.Configuration.FileExtensions`
    7.  `Microsoft.Extensions.Configuration.Json`

注意

确保所有项目中的版本匹配。例如，如果你完成第 3 章后已经过了一段时间，可能需要将`EFCore_DBLibrary`包更新到较新版本。

1.  将以下代码添加到主活动项目的`Program.cs`类中，添加任何缺失的 using 语句，然后运行项目以验证没有错误：

```csharp
private static IConfigurationRoot _configuration;
private static DbContextOptionsBuilder _optionsBuilder;
static void Main(string[] args)
{
    BuildOptions();
}
static void BuildOptions()
{
    _configuration = ConfigurationBuilderSingleton.ConfigurationRoot;
    _optionsBuilder = new DbContextOptionsBuilder();
    _optionsBuilder.UseSqlServer(_configuration.GetConnectionString("AdventureWorks"));
}
```

### 任务 1：比较两个查询的执行效率

要开始此活动，首先查看两个将产生完全相同结果的查询的执行情况。这将让你有机会了解查询在执行过程中应用的差异。

#### 步骤 1：创建两个新方法来容纳不同的查询

在此步骤中，你将在活动项目的`Program.cs`文件中创建两个新方法。第一个方法将命名为`ListPeopleThenOrderAndTake`。第二个方法将命名为`QueryPeopleOrderedToListAndTake`。

将以下代码添加到`Main`方法中，以调用这两个新方法：

```csharp
Console.WriteLine("List People Then Order and Take");
ListPeopleThenOrderAndTake();
Console.WriteLine("Query People, order, then list and take");
QueryPeopleOrderedToListAndTake();
```

添加新代码后，添加以下代码来实现这两个新方法：

```csharp
private static void ListPeopleThenOrderAndTake()
{
    using (var db = new AdventureWorksContext(_optionsBuilder.Options))
    {
        var people = db.People.ToList().OrderByDescending(x => x.LastName);
        foreach (var person in people.Take(10))
        {
            Console.WriteLine($"{person.FirstName} {person.LastName}");
        }
    }
}
private static void QueryPeopleOrderedToListAndTake()
{
    using (var db = new AdventureWorksContext(_optionsBuilder.Options))
    {
        var query = db.People.OrderByDescending(x => x.LastName);
        var result = query.Take(10);
        foreach (var person in result)
        {
            Console.WriteLine($"{person.FirstName} {person.LastName}");
        }
    }
}
```

不要忘记引入任何必要的`using`语句，以确保代码能够按预期编译，如果解决方案中缺少任何`using`语句。

运行程序以查看结果。结果应类似于图 8-1 所示。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig1_HTML.jpg](img/491632_2_En_8_Fig1_HTML.jpg)

图 8-1

两种方法都执行并得到相同的结果

如你所见，两种方法都执行并得到了结果。你可能还注意到启动时间较长，但结束很快，这很可能是由于第一个查询的性能所致。

### 步骤 2：使用 SQL 查询分析器分析两个查询

正如你刚才所见，这两个查询在这些示例中表现都相当不错，并且都返回了完全相同的结果。因此，你必须问：“这两个查询在实现上是否同样有效和高效？”

要找出答案，你需要进行分析。在 `SSMS` 中，通过转到 `工具` ➤ `SQL Server Profiler` 来启用分析服务器调用的工具。为了清晰起见，图 8-2 中突出显示了启用 `SQL Server Profiler` 的操作。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig2_HTML.jpg](img/491632_2_En_8_Fig2_HTML.jpg)

图 8-2

启用 `SQL Server Profiler` 以显示查询性能和分析

启动探查器后，使用你用于 `AdventureWorks` 数据库的任何数据库连接连接到数据库服务器。连接到 `SQLExpress` 数据库的操作如图 8-3 所示。请确保根据你的实现使用正确的服务器。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig3_HTML.jpg](img/491632_2_En_8_Fig3_HTML.jpg)

图 8-3

连接到托管 `AdventureWorks` 数据库的数据库服务器

连接后，你可以命名你的 `跟踪`，或者直接点击 `运行`。无论哪种方式，点击 `运行` 以启动跟踪（见图 8-4）。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig4_HTML.jpg](img/491632_2_En_8_Fig4_HTML.jpg)

图 8-4

设置跟踪的属性，然后点击 `运行` 以启动探查器

跟踪运行后，你将看到所有针对数据存储进行数据库操作的内容（请查看图 8-5）。请注意，你的结果可能不会完全如图所示。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig5_HTML.jpg](img/491632_2_En_8_Fig5_HTML.jpg)

图 8-5

跟踪正在运行，并显示来自数据库的所有遥测数据

在任何时候，你都可以通过点击工具栏上的橡皮擦按钮来清除跟踪窗口，如图 8-6 所示。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig6_HTML.jpg](img/491632_2_En_8_Fig6_HTML.jpg)

图 8-6

使用橡皮擦按钮清除跟踪

清除窗口后，返回代码并在每个方法的开始和结束处设置断点。这将帮助你轻松跟踪每个语句中执行的代码（见图 8-7）。

由于 SQL Server 正在运行，你可能会在窗口中定期收到关于 `锁` 和 `审核` 的通知。虽然可以过滤掉这些通知，但你始终可以在运行代码之前清除窗口。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig7_HTML.jpg](img/491632_2_En_8_Fig7_HTML.jpg)

图 8-7

带有断点的代码，已准备好进行分析

运行代码，并确保在运行查询之前清除探查器。在构建此活动时，请务必经常查看 `SQL Server Profiler` 以观察查询。输出示例如图 8-8 所示。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig8_HTML.jpg](img/491632_2_En_8_Fig8_HTML.jpg)

图 8-8

在 `SQL Server Profiler` 中分析的第一个查询

在这里，你看到发送到 SQL Server 以获取结果的第一个查询。如果你点击该查询，可以在日志下方的窗口中看到直接查询。另请注意，它看起来像是查询执行了两次。实际上并没有。你看到的是批处理请求的开始和结束。`BatchCompleted` 条目（之前突出显示）包含执行时间、读取次数以及有关查询的其他信息。深入查看该条目以获取查询文本的操作如图 8-9 所示。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig9_HTML.jpg](img/491632_2_En_8_Fig9_HTML.jpg)

图 8-9

虽然你的数字可能与我的不同（例如，3821 次读取和 1716 的执行时长是我运行时的特有数据），但你最终得到的查询文本应该与我的完全相同。

接下来，在 SQL Server 中针对数据库直接新建一个查询来执行该查询文本，以便从 SSMS 中查看结果。

在 SSMS 中*右键单击*你的 `AdventureWorks` 数据库条目，然后选择 `New Query` 打开一个新的查询窗口。将探查器中的查询复制并粘贴到该窗口中。查询内容应如下所示：

```sql
SELECT [p].[BusinessEntityID], [p].[AdditionalContactInfo], [p].[Demographics], [p].[EmailPromotion], [p].[FirstName], [p].[LastName], [p].[MiddleName], [p].[ModifiedDate], [p].[NameStyle], [p].[PersonType], [p].[rowguid], [p].[Suffix], [p].[Title]
FROM [Person].[Person] AS [p]
```

运行查询以查看结果（如图 8-10 所示）。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig10_HTML.jpg](img/491632_2_En_8_Fig10_HTML.jpg)

图 8-10

这里需要注意的重要事项是，对于我的查询，执行耗时大约一秒钟，并返回了近 20,000 行数据。当将所有人员拉取到一个列表中时，这完全符合预期。

你应该做的另一件事是，在显示执行计划的情况下运行查询。通过这样做，你将能够注意到查询中的任何瓶颈或潜在问题。

在 SSMS 中，使用图 8-11 中高亮显示的图标打开探查器，或者将焦点放在 SSMS 查询窗口上并按“Ctrl+M”。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig11_HTML.jpg](img/491632_2_En_8_Fig11_HTML.jpg)

图 8-11

再次运行相同的查询，然后查看执行计划（如图 8-12 所示）。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig12_HTML.jpg](img/491632_2_En_8_Fig12_HTML.jpg)

图 8-12

再次清除探查器，然后继续执行程序代码，进入第二个查询（请查看图 8-13）。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig13_HTML.jpg](img/491632_2_En_8_Fig13_HTML.jpg)

图 8-13

运行第二个查询后，SQL Server 探查器中会显示执行了一个存储过程，这里你只有 62 次读取，持续时间为 0。同样，你的执行时间可能有所不同，但你的查询应该是：

```sql
exec sp_executesql N'SELECT TOP(@__p_0) [p].[BusinessEntityID], [p].[AdditionalContactInfo], [p].[Demographics], [p].[EmailPromotion], [p].[FirstName], [p].[LastName], [p].[MiddleName], [p].[ModifiedDate], [p].[NameStyle], [p].[PersonType], [p].[rowguid], [p].[Suffix], [p].[Title]
FROM [Person].[Person] AS [p]
ORDER BY [p].[LastName] DESC',N'@__p_0 int',@__p_0=10
```

将该代码复制到 SSMS 查询窗口中运行，以查看其在该环境中的执行情况（如图 8-14 所示）。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig14_HTML.jpg](img/491632_2_En_8_Fig14_HTML.jpg)

图 8-14

在这里你可以很容易地看到，只返回你想要的十个结果要高效得多，并且也会使你的前端高效得多。除了查询的效率之外，排序是在服务器上为结果集完成的，而不是在内存中，从而按预期顺序提供了精确的结果。

显然，在使用 EF 时，你编写查询的方式很重要。仅仅获得你想要的结果并不总是意味着你正确使用了 EF，而仅仅因为第一个结果集没有很快返回，也并不意味着 EF 很慢。事实上，在这里你可以看到，一些关于 EF 速度慢的偏见可能实际上是你自己的问题，而不是 EF 的问题。

### 任务 2：过滤我们的结果

到目前为止，你应该知道在进行排序和过滤之前将代码拉取到列表中是一件坏事。因此，为了尽可能高效地执行查询，在查询结束之前，你不会将数据拉取到列表中。然而，如果你想证明这一点，可以随意重复类似于你在上一个任务中评估查询效率时所进行的测试运行。

与大多数情况一样，作为开发人员，你需要找到适合系统需求的正确方法。在接下来的部分中，你将按部分名称或 `Person Type` 进行过滤。在你的实际应用程序中，你可能需要允许用户提供输入，以类似于此方法的方式过滤结果。

#### 步骤 1：实现允许用户过滤结果的方法

在 `Main` 方法中添加代码，添加一条语句来询问用户搜索词，然后在名为 `FilteredPeople` 的方法中使用该词，如下所示：

```
Console.WriteLine("Please Enter the partial First or Last Name, or the Person Type to search for:");
var result = Console.ReadLine();
FilteredPeople(result);
```

在 `FilteredPeople(string filter)` 方法中，使用以下代码配合 LINQ 语句，在将结果拉取到用于输出结果的 `List` 之前正确过滤结果：

```
private static void FilteredPeople(string filter)
{
    using (var db = new AdventureWorksContext(_optionsBuilder.Options))
    {
        var searchTerm = filter.ToLower();
        var query = db.People.Where(x => x.LastName.ToLower().Contains(searchTerm)
                                         || x.FirstName.ToLower().Contains(searchTerm)
                                         || x.PersonType.ToLower().Equals(searchTerm));
        foreach (var person in query)
        {
            Console.WriteLine($"{person.FirstName} {person.LastName}, {person.PersonType}");
        }
    }
}
```

现在运行代码以确保其正常工作，输入一些文本进行过滤，例如 `'Gonza'` 或 `'Mich'` 或 `'VC'`（请查看图 8-15 以查看示例结果）。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig15_HTML.jpg](img/491632_2_En_8_Fig15_HTML.jpg)

图 8-15

#### 步骤 2：分析查询

从 SQL Server Profiler 中抓取查询，得到在服务器上执行的以下查询：

```
exec sp_executesql N'SELECT [p].[BusinessEntityID], [p].[AdditionalContactInfo], [p].[Demographics], [p].[EmailPromotion], [p].[FirstName], [p].[LastName], [p].[MiddleName], [p].[ModifiedDate], [p].[NameStyle], [p].[PersonType], [p].[rowguid], [p].[Suffix], [p].[Title]
FROM [Person].[Person] AS [p]
WHERE (((@__searchTerm_0 LIKE N'''') OR (CHARINDEX(@__searchTerm_0, LOWER([p].[LastName])) > 0)) OR ((@__searchTerm_0 LIKE N'''') OR (CHARINDEX(@__searchTerm_0, LOWER([p].[FirstName])) > 0))) OR (LOWER([p].[PersonType]) = @__searchTerm_0)',N'@__searchTerm_0 nvarchar(50)',@__searchTerm_0=N'gonza'
```

进一步审视已执行的查询，可以发现该查询是根据您从上一个查询中发送的搜索词，通过小写字母进行过滤的。运行代码会显示大约 288 条结果。图 8-16 展示了查询及其结果。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig16_HTML.jpg](img/491632_2_En_8_Fig16_HTML.jpg)

**图 8-16** 过滤查询的结果

再运行几个搜索过滤查询，查看您期望的结果，并验证查询是否正常工作。

现在，您可能会想到 *SQL 注入* 的问题。例如，如果我搜索 `O'Brien`，或者尝试在搜索词中运行其他恶意代码，会发生什么？图 8-17 展示了一次 SQL 注入尝试。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig17_HTML.jpg](img/491632_2_En_8_Fig17_HTML.jpg)

**图 8-17** 测试用于过滤的 LINQ 查询是否容易受到 SQL 注入攻击

按所示方式执行程序，会在 SQL Profiler 中生成以下查询：

```
exec sp_executesql N'SELECT [p].[BusinessEntityID], [p].[AdditionalContactInfo], [p].[Demographics], [p].[EmailPromotion], [p].[FirstName], [p].[LastName], [p].[MiddleName], [p].[ModifiedDate], [p].[NameStyle], [p].[PersonType], [p].[rowguid], [p].[Suffix], [p].[Title]
FROM [Person].[Person] AS [p]
WHERE (((@__searchTerm_0 LIKE N'''') OR (CHARINDEX(@__searchTerm_0, LOWER([p].[LastName])) > 0)) OR ((@__searchTerm_0 LIKE N'''') OR (CHARINDEX(@__searchTerm_0, LOWER([p].[FirstName])) > 0))) OR (LOWER([p].[PersonType]) = @__searchTerm_0)',N'@__searchTerm_0 nvarchar(50)',@__searchTerm_0=N'o''bri'
```

您可以看到，搜索词确实受到了单引号的保护，这表明您的 LINQ 查询是参数化的。即便如此，您仍有责任确保编写的任何代码都是安全的。

作为额外测试，您可以尝试典型的注入攻击字符串——将文本 `' or 1=1 --` 传入搜索过滤器，查看查询是返回过滤结果还是数据库中的所有结果。当查询没有返回所有结果时，您就可以在一定程度上确信查询按预期工作，并且不会受到 `SQL Injection` 的攻击。

### 任务 3：对过滤结果进行分页

即使进行了过滤，您也看到前面的查询结果包含了大约 288 条记录。虽然在某些情况下，返回所有这些结果可能没问题（您的 UI 控件能很好地处理分页，并且不会因大量结果集而卡死），但通常更理想的做法是对结果进行分页，只获取在请求时呈现给用户的那些记录。为此，您可以进一步修改上一个任务中的 LINQ 查询。

#### 步骤 1：创建过滤和分页结果的方法

首先，为简单起见，添加一个使用相同搜索词的新方法。将该方法命名为 `FilteredAndPagedResult([filter], [pageNumber], [pageSize])`。请注意，该方法有三个参数。编写该方法，使其像之前一样接收字符串过滤器，这次同时返回等于页面大小的记录数以及来自预期页面的结果。还要让该方法能够根据偏移量和子集长度（即每页显示的记录数）来选择记录的子集。

为了验证这一点，只需在 `Main` 方法中对调用进行 `for` 循环，以模拟分页。在数据库调用处添加断点，以查看每一页的实际效果。使用 5、10、15、20 或 25 的页面大小。更有趣的是，确保按姓氏对结果进行排序，这样结果不仅被过滤，而且被排序和分页。

将以下代码添加到 `Main` 方法中：

```
int pageSize = 10;
for (int pageNumber = 0; pageNumber < 10; pageNumber++)
{
Console.WriteLine($"Page {pageNumber + 1}");
FilteredAndPagedResult(result, pageNumber, pageSize);
}
```

进行调用时，我们可以看到预期的分页结果。请注意，如果您进行更广泛的搜索，按此编写的代码将打印出没有结果的页码。如果您不喜欢这种功能，可以将页码的打印移到方法中，并且仅在存在要打印的结果时才显示页码。

```
private static void FilteredAndPagedResult(string filter, int pageNumber, int pageSize)
{
using (var db = new AdventureWorksContext(_optionsBuilder.Options))
{
var searchTerm = filter.ToLower();
var query = db.People.Where(x => x.LastName.ToLower().Contains(searchTerm)
|| x.FirstName.ToLower().Contains(searchTerm)
|| x.PersonType.ToLower().Equals(searchTerm))
.OrderBy(x => x.LastName)
.Skip(pageNumber * pageSize)
.Take(pageSize);
foreach (var person in query)
{
Console.WriteLine($"{person.FirstName} {person.LastName}, {person.PersonType}");
}
}
}
```

搜索 `Gonz` 时呈现的结果如图 8-18 所示。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig18_HTML.jpg](img/491632_2_En_8_Fig18_HTML.jpg)

**图 8-18** 结果按预期进行了分页，并且随着结果的执行和写入控制台，每一页都被打印出来

### 步骤 2：分析查询结果

同样，在分析器中检查查询以确保它们按预期执行至关重要。分页方法会进行多次调用，正如我们所预期的那样，每次调用都限制在正确的结果集上。最终的查询应该类似于以下代码：

```
exec sp_executesql N'SELECT [p].[BusinessEntityID], [p].[AdditionalContactInfo], [p].[Demographics], [p].[EmailPromotion], [p].[FirstName], [p].[LastName], [p].[MiddleName], [p].[ModifiedDate], [p].[NameStyle], [p].[PersonType], [p].[rowguid], [p].[Suffix], [p].[Title]
FROM [Person].[Person] AS [p]
WHERE (((@__searchTerm_0 LIKE N'''') OR (CHARINDEX(@__searchTerm_0, LOWER([p].[LastName])) > 0)) OR ((@__searchTerm_0 LIKE N'''') OR (CHARINDEX(@__searchTerm_0, LOWER([p].[FirstName])) > 0))) OR (LOWER([p].[PersonType]) = @__searchTerm_0)
ORDER BY [p].[LastName]
OFFSET @__p_1 ROWS FETCH NEXT @__p_2 ROWS ONLY',N'@__searchTerm_0 nvarchar(50),@__p_1 int,@__p_2 int',@__searchTerm_0=N'gonz',@__p_1=90,@__p_2=10
```

通过验证这种方法，您可以看到，只要查询编写正确，`EF` 在处理大型数据库表时性能非常高。要了解性能可能会差多少，您可以尝试最后一种方法：先将结果拉取到列表中，然后再对结果进行过滤、排序和分页。

想象一下，如果您在此代码中为每一页都进行调用，拉回所有近 20,000 条记录，性能会受到多大的影响。然后，在每次迭代中获取所有 20,000 条记录之后，再在内存中执行另一个操作，进一步过滤到仅为呈现给 `UI` 的每一页结果所需的十条记录。

## 任务 4：断开结果集

在本活动的最后一个任务中，您将学习如何轻松地将任何记录集与数据库断开连接。这可以极大地提高您的整体性能。

### 步骤 1：设置查询使用 `AsNoTracking` 跟踪

在接下来的活动中，你将学习本章讨论的另一项性能优化技术——断开数据连接。对于本应用中拉取的每个结果，并不总是需要始终保持跟踪状态。

因此，为了尽可能让查询轻量化，只需在每个 `db.People` 语句后添加 `.AsNoTracking()`。现在就这样做。在代码中搜索 `db.People`，替换为 `db.People.AsNoTracking`。示例如下：

```
var query = db.People.AsNoTracking().OrderByDescending(x => x.LastName);
```

再次运行代码，验证所有查询依然正常工作。如果继续分析代码，你可能会在持续时间列中看到一些性能提升，但在 `IQueryable` 方法上这些提升可能并不十分明显。

### 步骤 2：讨论将整个上下文设置为默认禁用实体跟踪

另一种做法是完全禁用整个上下文的跟踪。找到 `EFCore_DbLibrary` 项目中的 `AdventureWorksContext`，并在公共构造函数中添加以下代码：

```
ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking;
```

将整个上下文设置为避免跟踪行为的效果如图 8-19 所示。

![../images/491632_2_En_8_Chapter/491632_2_En_8_Fig19_HTML.jpg](img/491632_2_En_8_Fig19_HTML.jpg)

**图 8-19** 将整个上下文设置为默认对所有查询使用断开连接的数据

尽管在本项目中你并不真正需要这样做，但了解这种可能性对设计只读类库（例如报表库）的整体性能会非常有帮助。

## 活动 8-1 总结

在本活动中，你学习了如何使用排序、筛选和分页来优化结果。通过优化查询构造，你在处理大型数据集时，既保证了 `Entity Framework` 实例的性能，又兼顾了功能。

## 本章总结

在本章中，你了解了在使用语言集成查询 (`LINQ`) 处理数据时一些常见的问题。你学会了不应盲目地将所有数据拉取到 `List` 中然后迭代该列表，而应尽可能对查询进行筛选，确保结果集只包含你需要的数据。

### 重要要点

本章是我们首次深入使用 `LINQ`，特别是 `LINQ to Entities`。关于 `LINQ` 我们还有很多要学，但通过本章获得的知识，我们已了解到编码方式的一些细微差异可能带来的影响。本章的主要要点有：

*   确保在代码库中尽可能晚地执行查询。

*   当实体不需要在 `DBContext` 中保持连接以进行跟踪时，记得禁用更改跟踪。

*   在使用 `LINQ to Entities` 和 `Entity Framework` 时，务必使用某种性能分析工具来检查实际在数据库上执行的查询。

在下一章中，我们将继续学习如何使用投影和匿名类，通过 `LINQ` 将数据库中的结果取出并放入断开的 `Data Transfer Object` (`DTO`) 对象中。

### 结束语

在下一章中，你将进一步学习如何使用投影和匿名类，通过 `LINQ` 将数据库中的结果取出并放入断开的 `DTO` 对象中。