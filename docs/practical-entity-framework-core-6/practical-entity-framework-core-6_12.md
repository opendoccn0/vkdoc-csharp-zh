# 第三部分 增强数据解决方案

## 9. 用于查询和投影的 LINQ

### 现实世界中的数据

在本章中，你将学习如何在复杂场景中使用查询来获取所需的数据。到目前为止，你对数据库的操作还停留在较为表面的层面。由于这是一本关于概念实际应用的书籍，你需要真正体验在现实场景中处理数据。

在处理数据时，通常需要在多个表之间执行联接操作，然后以某种方式使用这些数据。针对这些场景，有几种方法可以采用。

#### LINQ 与存储过程

过去，你通常会创建视图和存储过程来处理所有的联接，然后依赖数据库服务器来优化这些场景的执行计划。这与第 7 章中采用的方法类似。

使用 LINQ，你同样可以命令服务器执行联接并获取数据，就像编写一个存储过程一样容易。使用 LINQ 的好处包括：你可以编写更灵活的代码，只需在这里或那里修改少量内容，就能根据需要获得更高级的结果集。使用 LINQ 还可以避免重写或修改整个存储过程。此外，无需重写服务器对象也就避免了通过通常涉及将更改推送到生产数据库的治理流程。

然而，这种方法也有几个缺点。主要考虑因素是前面讨论过的——执行计划。使用存储过程时，服务器会缓存执行计划。这意味着虽然第一次执行时仍有性能损耗，但第二次及后续执行该存储过程的效率会更高。而使用 LINQ 则不能让服务器缓存执行计划，因此每个查询在服务器上都必须被视为新的执行。即使查询经过优化，失去执行计划在某些情况下也可能足以让你考虑使用存储过程。作为开发人员，你需要根据具体情况确定最佳方法。


## 复杂数据与代码优先方法

通过存储过程或 LINQ 查询从这些复杂的连接查询中获取数据后，你需要能够将数据传递到控制器层或视图层，或者至少传递到数据将被使用的其他层。

在为库存管理系统构建模型时，你可以快速创建出你希望在数据库中存在的精确结构。当数据库通过复杂查询返回数据时，你很可能不希望采用直接由代码优先方法建模的表或其他结构，而更倾向于利用动态解决方案。

你有几个可选方案，可以高效地使用这些数据。与任何系统一样，作为开发人员，你应该考虑最适合自己系统的方法。此外，你还需要确保所做的任何架构决策都符合组织的标准。

第一个简单易行的方案是不断向 `InventoryModels` 项目中添加模型。另一个方案是修改部分现有模型，使其容纳转换后的数据。请始终记住：在代码优先方法中，除非你创建了直接依赖关系或将模型添加到 `DBContext` 中，否则模型可以存在而无需迁移到数据库。此外，对于已有的模型，只需在任何字段上添加数据注解 `[NotMapped]`，就可以添加字段而不将其放入数据库，即使该模型是数据库架构的一部分。

虽然这种方法效果不错，甚至可能是你当前系统中的理想方法，但我建议不要采用此策略。这种方法有两个缺点，我倾向于避免。它们都与未来的混乱和可维护性有关。

在我看来，在模型中添加 `NotMapped` 字段的第一个问题是，这种行为会塞入更多字段，使模型与数据库本身不再处于一对一的同步关系中。再次强调，模型中字段与表中字段并非必须一一映射，但从长远来看，尤其是随着模型不断变化，这会让其他开发人员感到更加困惑。在这种场景下，你往往还会向 UI 层发送比实际需要更多的信息，这可能带来其他问题，比如数据暴露引发的安全顾虑。

持续使用现有模型方法的第二个问题是，你的 Models 项目可能会开始出现“类爆炸”；与第一个问题类似，现在你会有完全不映射到数据库的类。这种类爆炸与不匹配的数据架构结构相结合，会再增加一层混乱。

## DTO、视图模型或领域模型

在我收到仇恨邮件（或 Twitter 上的 @ 提及）之前，让我们先澄清几件事。DTO、视图模型和领域模型并不相同，通常不应互换使用。显然，每个都有其特定用途。例如，你可以拥有完全不映射任何数据库对象的视图模型，其主要目的是仅用于屏幕上用户交互的信息映射。你也可能会看到领域模型，它可能是多个模型的数据为某种特定行为而交互的结果。另一方面，DTO 可能只是一种将字段从一种数据类型映射到另一种数据类型的简单方式。所以，我承认，这三种对象远非相同之物。话虽如此，在本章剩余部分讨论 DTO 时，你可以根据系统的实际情况，用视图模型或领域模型来替代 DTO。

### 将业务或视图逻辑与数据库解耦

在我看来，处理组合数据的一个较好方法是创建 DTO 对象，将系统下一层所需的数据映射到专门为满足业务或视图逻辑需求而塑造的类中。在这种方法中，你通常会将这些 DTO 放置到某种独立项目中，或者至少放在与数据库 Models 项目分离的架构层中。从长远来看，这种方法最终能使各层更清晰、更易于测试、更易于维护。

通过将数据放入独立项目中的特定 DTO，你可以更精细地控制这些对象的结构和应用。这解决了之前提到的 Models 项目中类过多以及类中字段过多的问题。最终，你的业务逻辑或视图层逻辑将与数据库逻辑解耦，这是一件非常好的事情。

### 有时，预定义对象是多余的

在某些情况下，费力创建 DTO 对象并不现实，并且可能导致项目开销过大。当数据就在眼前、你希望立即使用，但又不想再构建一个类来持有这些建模数据时，你可以执行一种称为“将数据投影到匿名类（或匿名类型）”的操作。

匿名类是 C# 2.0 中引入的，因此已经存在一段时间了。你可能见过某种应用程序，其中匿名类被定义为在方法或类体内快速使用。一个包含 `Item` 信息的简单匿名类可能如下所示：

```
var item = new { Name = "ROG Zephyrus M15", Brand = "Asus", Price = 1629.00 };
```

在该声明中，创建了一个新的匿名类并赋值给变量 `item`。如果需要，你可以在其作用域内像使用任何其他类一样使用该对象。例如，你可以通过调用 `item.Name` 和 `item.Brand` 来写出商品的详细信息，就好像它们是定义完善的类中的完整公共属性一样。

运用这一知识，你可以轻松看出，使用 LINQ 获取一些数据，然后结合创建新匿名类型来建模这些数据是多么容易。

例如，对 `AdventureWorks` 中 `Person.Person` 表与 `HumanResources.Employee` 表进行连接，再连接到 `Sales.SalesPerson` 表，进一步连接到 `Sales.OrderHeaders`、`Sales.OrderDetails`，一直连接到 `Product` 表的简单查询，可以产生一些很好的结果，我们可能希望映射这些结果，以便只访问字段 `Product.Name`、`SalesPerson.FirstName`、`OrderHeader.OrderDate` 等。这种交互可以很容易地使用 LINQ 和匿名类型在类似于下面的查询中完成：

```
var salesReportDetails = db.SalesPeople.Select(sp => new
{
    beid = sp.BusinessEntityId,
    sp.BusinessEntity.BusinessEntity.FirstName,
    sp.BusinessEntity.BusinessEntity.LastName,
    sp.SalesYtd,
    Territories = sp.SalesTerritoryHistories.Select(y => y.Territory.Name),
    OrderCount = sp.SalesOrderHeaders.Count(),
    TotalProductsSold = sp.SalesOrderHeaders.SelectMany(y => y.SalesOrderDetails).Sum(z => z.OrderQty)
}).Where(srds => srds.SalesYtd > 1000000).AsQueryable()
.OrderByDescending(srds => srds.LastName).ThenBy(srds => srds.FirstName).ThenByDescending(srds => srds.SalesYtd)
.Take(20).ToList();
```



## 一统天下的工具

当你完整建模了 DTO 对象并执行大量查询时，总会遇到同样的问题。在某些时候，你需要手动创建某个 DTO 对象的实例，然后从模型或匿名类型中逐个字段地映射到该 DTO 对象。

虽然这种方法和其他许多方法一样可行，但它并非最佳解决方案。首先，逐行编写代码将一个对象映射到另一个结构几乎相同的对象是极其繁琐的。这种方法还容易导致错误，例如程序员不小心复制粘贴了字段映射，却忘记更新其中一两个字段，导致一个或多个字段数据错误或缺失。这时，`AutoMapper` 就像“无敌神鹰”一样登场，高喊着“我来拯救世界了！”

### `AutoMapper`

目前最成功的、能够正确将对象从一种类型转换为另一种类型的工具是 `AutoMapper`，你可以在这里找到它：[`www.nuget.org/packages/automapper/`](http://www.nuget.org/packages/automapper/)。

除了能够正确映射一种类型到另一种类型之外，`AutoMapper` 还有一个更强大的功能：它可以直接将 LINQ 查询中的数据投影到目标类型中，从而省去了先将数据获取到一种类型，再调用 `AutoMapper` 的 `Map<T>` 函数的步骤。如果现在觉得这不太清楚，不用担心。在完成以下活动时，你将更深入地了解其工作原理。

虽然它无疑是完成这项任务的最佳工具，性能卓越且易于用于映射和投影，但我在使用 `AutoMapper` 时遇到的主要问题是，在项目中正确设置该工具的复杂性。一旦你（正确地）完成了初始设置，并学会了一些快速技巧，了解工具语法如何自动映射同名字段，同时为规则例外情况（即映射不同名的字段）提供编码方法，那么 `AutoMapper` 的价值就很容易超过其初始成本——它是免费的，只需付出一点点痛苦（初始设置和一些需要学习的映射知识）。当你完成本章时，我想你会将 `AutoMapper` 视为必须添加到健壮解决方案中的最重要库之一。

## 第 9 章活动：使用 LINQ、解耦的 DTO 类、投影、匿名类型和 AutoMapper

在本章活动中，你将首先构建一个解决方案，使用 LINQ 对 *AdventureWorks* 数据库执行一些更复杂的查询。然后，你将看到使用 LINQ 的不同方法之间的差异，包括使用投影到匿名类型，以评估你所做的每个实现决策对性能的影响。

在完成更高级的 LINQ 交互之后，你将回到你的 Inventory 项目，首先设置 `AutoMapper`。

最后，你将学习如何使用 `AutoMapper` 将数据从一种类型投影到另一种类型，并花一些时间处理直接映射和间接映射的字段，以扎实掌握 `AutoMapper` 的使用。

## 活动 9-1：在复杂查询中使用 LINQ

对于第 9 章的第一个活动，你将更深入地学习在项目中使用 LINQ。到目前为止，你已经看到了 LINQ 的一些非常出色的功能，例如能够快速选择 `IEnumerable` 或 `IQueryable` 结果集，并且你已经学会了如何链式调用命令来过滤、排序和应用其他转换。然而，你还没有花太多时间处理跨表连接。

当你开始连接表时，你会将比调用程序所需返回的更多数据带入结果集。当你开始处理这些数据时，我们不仅需要合并不同表的结果，还需要精简它们，使其只包含特定的信息片段。

有几种方法可以精简数据。第一种方法是直接选择所有数据，然后在内存中手动将这些数据转换为某种 DTO 对象进行传输。另一种方法是限制查询，只获取结果所需的适量信息，然后将这些信息以某种 DTO 对象的形式发送。正如你之前所见，查询越精简，查询（和应用程序）的性能就越好。

### 任务 0：开始

本章的第一个活动将使用你在第 8 章末尾使用的同一个解决方案（Activity08-1 文件，最初是第 3 章的文件）。如果你完成了那个活动，可以继续使用你自己的解决方案。但是，如果你没有完成那个解决方案，或者想从头开始，请获取一份 `Activity09-1_StarterFiles` 的副本并使用它们。有关使用入门文件的更多信息，请参阅附录 A。

按原样运行程序，应该会从数据库中显示结果，类似于图 9-1 所示。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig1_HTML.jpg](img/491632_2_En_9_Fig1_HTML.jpg)

**图 9-1**  
程序应在不做任何修改的情况下返回结果

### 任务 1：获取所有销售人员

在此任务中，你将使用现有的解决方案，获取所有销售人员的列表，以及他们当年报告的销售数字的详细信息。

#### 步骤 1：快速注释掉其他方法调用，以免干扰

首先，注释掉 `Activity0901` 项目（如果你使用上一章或第 3 章的文件，则为 `Activity0801` 或 `Activity0301`）的 `Program.cs` 类中 `Main` 方法中对其他方法的调用。唯一不应注释掉的方法是 `BuildOptions` 方法。此时运行程序将不会输出任何内容（见图 9-2）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig2_HTML.jpg](img/491632_2_En_9_Fig2_HTML.jpg)

**图 9-2**  
所有调用都被注释，因此运行程序时不显示任何结果



#### 步骤 2：列出销售人员及其关键指标

在此步骤中，你将编写一个查询，以获取销售人员及其本年度的关键数据。

首先，在 `Program.cs` 文件的 `Program` 类末尾添加一个方法，用于友好地打印包含 `Person` 信息的 `SalesPerson`，代码如下：

```
private static string GetSalespersonDetail(SalesPerson sp, Person p)
{
    return $"ID: {sp.BusinessEntityId}\t|TID: {sp.TerritoryId}\t|Quota: {sp.SalesQuota}\t" +
           $"|Bonus: {sp.Bonus}\t|YTDSales: {sp.SalesYtd}\t|Name: \t" +
           $"{p?.FirstName ?? ""}, {p?.LastName ?? ""}";
}
```

接下来，添加一个方法调用来突出显示获取销售人员的一种方式。虽然这种方法可行，但并非最佳方案。在 `Program.cs` 文件的 `Main` 方法末尾，注释代码之后，添加一个对 `ListAllSalespeople` 的方法调用。然后在 `Program` 类的末尾，在你刚刚添加的 `GetSalespersonDetail` 方法之前，添加如下 `ListAllSalespeople` 方法：

```
private static void ListAllSalespeople()
{
    using (var db = new AdventureWorksContext(_optionsBuilder.Options))
    {
        var salespeople = db.SalesPeople.AsNoTracking().ToList();
        foreach (var salesperson in salespeople)
        {
            var p = db.People.FirstOrDefault(x => x.BusinessEntityId == salesperson.BusinessEntityId);
            Console.WriteLine(GetSalespersonDetail(salesperson, p));
        }
    }
}
```

运行代码后，输出结果如图 9-3 所示。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig3_HTML.jpg](img/491632_2_En_9_Fig3_HTML.jpg)

**图 9-3**

虽然列出了销售人员的详细信息，但额外的数据库调用会降低性能。

幸运的是，数据库中的销售人员数量并不多。你发现这个可行方案的问题了吗？如果没有，请回想一下我们在第 8 章中使用 SQL Server Profiler 的情况。请打开探查器，观察上述代码运行时的查询情况，以发现该方案的问题（有关在 `SSMS` 中使用 `SQL Server Profiler` 的信息，请参阅第 8 章）。图 9-4 显示了此查询的输出，有助于阐明问题。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig4_HTML.jpg](img/491632_2_En_9_Fig4_HTML.jpg)

**图 9-4**

当前的查询执行了一次调用来获取结果，然后对每个结果又执行了一次调用来获取进一步的结果详情。此图中仅显示了部分调用。

刚刚编写的查询被称为 `n + 1 查询`。这是许多初级开发人员（以及经验丰富的开发人员）常犯的错误。本质上，对于每条记录，该方案都必须执行另一个查询来获取更多详细信息（`n` 次迭代），而原始查询就是那个加一（`+ 1`），总共构成 `n + 1` 次查询。如果只需执行一次查询就能获取所有结果，岂不是更好？试想一下，当你有数千条结果时（每条结果对应一个新查询），这样的查询性能会如何。确实，许多网页网格都因为诸如此类编写不佳的查询而白白等待。

#### 步骤 3：使用导航属性获取数据

为了使用代码优先方法正确获取数据，你需要使用导航属性来包含其他实体，以便轻松地将这些数据组合到一个查询中。要解决此问题，你应该使用导航属性获取 `SalesPerson` 的名和姓，而不是为每一行单独调用数据库来获取。由于 `AdventureWorks` 跨多个架构涉及大量内容，因此你需要仔细检查关系，以正确使用导航。`SalesPerson` 的 `BusinessEntity` 导航将映射到 `HumanResources.Employee`，而 `HumanResources.Employee` 也有一个指向 `Person` 的 `BusinessEntity` 导航，可以在其中找到人员的名和姓。因此，我们通过每个对象的 `BusinessEntity` 属性，从 `SalesPerson` 到 `Employee` 再到 `Person`。正因为如此，我们的代码看起来会有些重复。更令人困惑的是，你可以直接在数据库中将它们连接起来。例如，在 `SSMS` 中运行以下查询会产生有效结果，如图 9-5 所示：

```
SELECT sp.*, p.FirstName, p.LastName FROM Sales.SalesPerson sp
LEFT JOIN Person.Person p on sp.BusinessEntityID = p.BusinessEntityID
```

这仅仅是因为 ID 映射，而不是因为它是正确的直接关系。如果你跟踪这些键，你会发现 `SalesPerson` 确实映射到了 `HumanResources.Employee`（如图 9-5 所示）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig5_HTML.jpg](img/491632_2_En_9_Fig5_HTML.jpg)

**图 9-5**

直接查询有效，但仅仅是因为键是直接映射的。实际关系是通过 `HumanResources.Employee` 建立的。

请查看图 9-6 所示的数据库关系图，以进一步理解该关系。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig6_HTML.jpg](img/491632_2_En_9_Fig6_HTML.jpg)

**图 9-6**

为了清晰起见，该关系在数据库关系图中建模为从 `Sales.SalesPerson` 到 `HumanResources.Employee` 再到 `Person.Person`。

掌握了这些知识后，你会发现，尽管代码看起来会重复，但你需要通过 `Employee` 的 `BusinessEntity` 及其到 `Person` 的 `BusinessEntity` 映射，才能获取 `SalesPerson` 的名和姓。

要在代码中实现这些更改，首先使用以下代码修改辅助函数，将销售人员详细信息转换为友好字符串：

```
private static string GetSalespersonDetail(SalesPerson sp)
{
    return $"ID: {sp.BusinessEntityId}\t|TID: {sp.TerritoryId}\t|Quota: {sp.SalesQuota}\t" +
           $"|Bonus: {sp.Bonus}\t|YTDSales: {sp.SalesYtd}\t|Name: \t" +
           $"{sp.BusinessEntity?.BusinessEntity?.FirstName ?? ""}, " +
           $"{sp.BusinessEntity?.BusinessEntity?.LastName ?? ""}";
}
```

接下来，删除 `foreach` 循环中额外的数据库调用，以便在循环迭代之前只进行一次数据库调用（用以下代码替换 `ListAllSalespeople` 方法中的代码）：

```
using (var db = new AdventureWorksContext(_optionsBuilder.Options))
{
    var salespeople = db.SalesPeople.AsNoTracking().ToList();
    foreach (var salesperson in salespeople)
    {
        Console.WriteLine(GetSalespersonDetail(salesperson));
    }
}
```

现在运行代码。你认为它会起作用吗？为什么？图 9-7 显示了结果。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig7_HTML.jpg](img/491632_2_En_9_Fig7_HTML.jpg)

**图 9-7**

结果返回了，但数据中没有名和姓。


从技术上讲，代码可以运行，但你得到的不是姓名，而是一个空白、一个逗号和另一个空白。这是因为原始查询中从未填充导航属性，它们当前为 `null`。这是件好事。除非你明确指示，否则 EF 不会获取数据（延迟加载和/或不拉取不必要的数据）。因此，这里你只得到了顶层结果。为了填充导航属性，必须显式要求 EF 执行此操作。修改 `ListAllSalespeople` 方法中的查询，如下所示：

```
var salespeople = db.SalesPeople
.Include(x => x.BusinessEntity)
.ThenInclude(y => y.BusinessEntity)
.AsNoTracking().ToList();
```

请注意，此查询调用了 `Include` 和 `ThenInclude`。可以看到，你正在显式定义要引入查询的导航属性。

使用新代码运行查询。这次你应该会看到如图 9-8 所示的结果。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig8_HTML.jpg](img/491632_2_En_9_Fig8_HTML.jpg)

图 9-8

使用 `Include` 和 `ThenInclude` 正确地要求 EF 填充了导航属性，并返回了数据。

此外，通过 SQL Server Profiler 可以清楚地看到，现在使用 include 语句后，查询策略要高效得多（见图 9-9）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig9_HTML.jpg](img/491632_2_En_9_Fig9_HTML.jpg)

图 9-9

现在，查询只正确地调用了一次数据库，并利用了内连接来填充导航属性的数据。

实际上，EF 在此场景下生成的查询是：

```
SELECT [s].[BusinessEntityID], [s].[Bonus], [s].[CommissionPct], [s].[ModifiedDate], [s].[rowguid], [s].[SalesLastYear], [s].[SalesQuota], [s].[SalesYTD], [s].[TerritoryID], [e].[BusinessEntityID], [e].[BirthDate], [e].[CurrentFlag], [e].[Gender], [e].[HireDate], [e].[JobTitle], [e].[LoginID], [e].[MaritalStatus], [e].[ModifiedDate], [e].[NationalIDNumber], [e].[OrganizationLevel], [e].[rowguid], [e].[SalariedFlag], [e].[SickLeaveHours], [e].[VacationHours], [p].[BusinessEntityID], [p].[AdditionalContactInfo], [p].[Demographics], [p].[EmailPromotion],[p].[FirstName], [p].[LastName], [p].[MiddleName], [p].[ModifiedDate], [p].[NameStyle], [p].[PersonType], [p].[rowguid], [p].[Suffix], [p].[Title]
FROM [Sales].[SalesPerson] AS [s]
INNER JOIN [HumanResources].[Employee] AS [e] ON [s].[BusinessEntityID] = [e].[BusinessEntityID]
INNER JOIN [Person].[Person] AS [p] ON [e].[BusinessEntityID] = [p].[BusinessEntityID]
```

如果你想验证结果，可以直接运行该查询。最终，通过使用 `Include` 和 `ThenInclude` 导航来引入数据，你得到了一个更好的解决方案。

### 任务 2：使用投影获取更高效的查询

首先考虑投影的概念，以及它们为何能帮助你。投影只是一种使用匿名类对查询结果进行建模的方式。使用 LINQ，你可以利用 `Select` 运算符，然后在查询中直接定义投影。在此之前，你应该确定到底需要返回哪些数据。

针对此问题，继续以生成一份关于销售人员业绩的报表为例。这份报表需要销售人员的名、姓、配额、年初至今的销售额、去年的销售额以及奖金。此外，你还会带回 `BusinessEntityId`，以便在必要时进一步使用这些结果。

#### 第 1 步：添加新方法

首先，在 `Program.cs` 文件的 `Program` 类的 `Main` 方法中，在调用 `ListAllSalesPeople` 之后，添加对名为 `ShowAllSalespeopleUsingProjection` 的新方法的调用，然后在 `GetSalespersonDetail` 方法之后、类结束之前添加如下方法：

```
private static void ShowAllSalespeopleUsingProjection()
{
using (var db = new AdventureWorksContext(_optionsBuilder.Options))
{
// 此处编写查询...
// 此处编写 foreach 循环...
}
}
```

接下来，将注释 `// 此处编写查询...` 替换为以下代码，通过投影以匿名类的形式获取数据：

```
var salespeople = db.SalesPeople
.Include(x => x.BusinessEntity)
.ThenInclude(y => y.BusinessEntity)
.AsNoTracking()
.Select(x => new
{
x.BusinessEntityId,
x.BusinessEntity.BusinessEntity.FirstName,
x.BusinessEntity.BusinessEntity.LastName,
x.SalesQuota,
x.SalesYtd,
x.SalesLastYear
}).ToList();
```

然后将注释 `// 此处编写 foreach 循环...` 替换为以下代码：

```
foreach (var sp in salespeople)
{
Console.WriteLine($"BID: {sp.BusinessEntityId} | Name: {sp.LastName}" +
$", {sp.FirstName} | Quota: {sp.SalesQuota} | " +
$"YTD Sales: {sp.SalesYtd} | SalesLastYear {sp.SalesLastYear}");
}
```

为清晰起见，完整代码如图 9-10 所示。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig10_HTML.jpg](img/491632_2_En_9_Fig10_HTML.jpg)

图 9-10

此处展示完整代码以便理解。

现在运行程序查看结果（预期输出如图 9-11 所示）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig11_HTML.jpg](img/491632_2_En_9_Fig11_HTML.jpg)

图 9-11

投影结果按预期工作，销售人员的数据可以轻松显示。

和往常一样，你应该检查 SQL Server Profiler 中的输出，确保运行的是高效的查询。检查结果显示生成的查询如下：

```
SELECT [s].[BusinessEntityID] AS [BusinessEntityId], [p].[FirstName], [p].[LastName], [s].[SalesQuota], [s].[SalesYTD] AS [SalesYtd], [s].[SalesLastYear]
FROM [Sales].[SalesPerson] AS [s]
INNER JOIN [HumanResources].[Employee] AS [e] ON [s].[BusinessEntityID] = [e].[BusinessEntityID]
INNER JOIN [Person].[Person] AS [p] ON [e].[BusinessEntityID] = [p].[BusinessEntityID]
```

此外，输出结果如图 9-12 所示，供你查阅。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig12_HTML.jpg](img/491632_2_En_9_Fig12_HTML.jpg)

图 9-12

SQL Server Profiler 确认该查询有效且高效。

这是一个惊人的发现！你是否注意到使用投影后查询效率提高了多少？看看整体结果：读取次数更少，持续时间几乎降低了 50%。你认为这是为什么？对比两个查询找出差异。在第一个查询中，你的请求拉取了所有连接中每个表的所有列。而使用投影后，EF 能够准确解读你的需求，仅查询所需的结果。这证明了 EF 完全可以像你要求的那样高效——或者说，像你告诉它的那样高效。如果你现在还不相信使用投影是最大化 EF 查询效率的强大工具，也不相信 EF 可以像直接查询一样高效，那么我认为你应该重做这个练习，进一步体会使用投影的强大之处以及通过 LINQ 在 EF 中定义良好查询的效果。

正如任何优秀的销售人员（你懂我的意思吧？）会做的那样，我还要给你一个“别急，还有更多”的时刻，确保你接受这笔交易。


返回你刚刚添加的查询，删除那两条用于预先加载导航属性（hydrate the navigation properties）的 `Include` 和 `ThenInclude` 语句。相信我，照做就行。然后运行程序。你认为它能正常工作吗？（为清晰起见，代码当前状态如图 9-13 所示）

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig13_HTML.jpg](img/491632_2_En_9_Fig13_HTML.jpg)

图 9-13  
使用投影时，从查询中移除了 `Include` 和 `ThenInclude` 导航属性

运行程序，即使你从代码中删除了 `Include` 和 `ThenInclude` 语句，也应该能得到和之前相同的结果。

如你所见，当使用投影时，EF 会自动填补缺失数据的空缺。你确实可以对数据库编写极其高效的查询，并且使用 EF 结合 LINQ 和投影，编写更少的代码。

现在，我们已经为使用 LINQ 和投影打下了坚实的基础，也理解了何时进行各种转换。有了这些理解，我们准备更进一步——在实际解决方案中你很可能会需要这样做。

#### 步骤 2：筛选和排序数据

设想你的解决方案需要为经理获取数据，以报告销售人员的相关信息（如前所述），但还要包含诸如销售人员所在的区域、订单数量以及销售人员售出的产品总数。经理还需要按姓氏、然后按名字对这些数据进行排序，并且能够将列表筛选为仅那些达到特定销售金额（作为筛选条件输入）的人员。

这无疑是一项繁重的任务，根据实际需要处理的数据量和操作，可能值得使用视图和存储过程，也可能使用 JavaScript 或其他工具在类似 Web 应用（以网格形式展示结果）中对结果进行进一步筛选。不过，你可以高效地在查询本身中完成所有这些操作——接下来你将这样做。要做好这一点，你必须充分利用到目前为止学到的关于 LINQ、EF 和投影的所有知识。

在这个过程中你将学到一些东西，因此与其一次性构建，不如自上而下地构建，以便在过程中观察一些实际运行情况。

从数据请求的基础开始，如前所述。你需要获取许多你已经见过的信息，但还需要获取区域列表、总订单计数以及总产品计数。总产品计数会比较棘手，因为每个订单明细中都有一个数量。查看图 9-14，了解数据库的整体结构，以便你的结果按预期工作，图中包含了 `SalesTerritoryHistory`、`SalesTerritory`、`SalesOrderHeader`、`SalesOrderDetail`、`SpecialOfferProduct`、`SalesPerson`、`Employee`、`Person`、`SpecialOffer` 和 `Product` 表。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig14_HTML.jpg](img/491632_2_En_9_Fig14_HTML.jpg)

图 9-14  
此查询涉及的所有实体的数据库关系图，包含前面指出的表

为了实现这一点，首先在 `Main` 方法中添加一段代码，调用一个名为 `GenerateSalesReportData` 的新方法。注释掉 `Main` 方法中的其他两个方法调用，以便只运行这个新方法。

然后为新方法添加以下代码：

```
private static void GenerateSalesReportData()
{
using (var db = new AdventureWorksContext(_optionsBuilder.Options))
{
var salesReportData = db.SalesPeople.Select(sp => new
{
beid = sp.BusinessEntityId,
sp.BusinessEntity.BusinessEntity.FirstName,
sp.BusinessEntity.BusinessEntity.LastName,
sp.SalesYtd,
Territories = sp.SalesTerritoryHistories
.Select(y => y.Territory.Name)
}).OrderBy(srds => srds.LastName)
.ThenBy(srds => srds.FirstName)
.ThenByDescending(srds => srds.SalesYtd)
.ToList();
foreach (var srd in salesReportData)
{
Console.WriteLine($"{srd.beid}| {srd.LastName}, {srd.FirstName} |" +
$"YTD Sales: {srd.SalesYtd} |" +
$"{string.Join(',', srd.Territories)}");
}
}
}
```

这段代码将从一个投影开始，获取销售人员的数据，包括姓名、年初至今销售额（Sales YTD）以及他们的区域信息。

注意，它进一步按姓氏、名字和销售额排序。如果你想看到不同的顺序（比如按年初至今销售额从高到低），可以随意更改排序。

在上面的代码中，你添加了以下 `foreach` 循环代码，用于在查询后打印获取销售报告数据的结果：

```
foreach (var srd in salesReportData)
{
Console.WriteLine($"{srd.beid}| {srd.LastName}, {srd.FirstName} |" +
$"YTD Sales: {srd.SalesYtd} |" +
$"{string.Join(',', srd.Territories)}");
}
```

运行查询，结果如图 9-15 所示。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig15_HTML.jpg](img/491632_2_En_9_Fig15_HTML.jpg)

图 9-15


**图 9-15**

结果显示的是销售报告数据的开头

接下来，你需要获取订单数量的信息。为此，你需要获取所有销售订单并使用这些结果，你将在投影中声明 `Territories` 之后，在查询中添加一行代码 `OrderCount = sp.SalesOrderHeaders.Count()`。新的查询应如下所示：

```
var salesReportData = db.SalesPeople.Select(sp => new
{
    beid = sp.BusinessEntityId,
    sp.BusinessEntity.BusinessEntity.FirstName,
    sp.BusinessEntity.BusinessEntity.LastName,
    sp.SalesYtd,
    Territories = sp.SalesTerritoryHistories
        .Select(y => y.Territory.Name),
    OrderCount = sp.SalesOrderHeaders.Count()
}).OrderBy(srds => srds.LastName)
    .ThenBy(srds => srds.FirstName)
    .ThenByDescending(srds => srds.SalesYtd)
    .ToList();
```

将 `foreach` 循环中的输出替换为显示订单数量，如下所示：

```
Console.WriteLine($"{srd.beid}| {srd.LastName}, {srd.FirstName} |" +
    $"YTD Sales: {srd.SalesYtd} |" +
    $"{string.Join(',', srd.Territories)} |" +
    $"Order Count: {srd.OrderCount}");
```

运行程序查看附加的结果。确保它们看起来符合预期。

接下来，你需要获取已售产品的总数。由于表的设置以及订单明细中可能包含多个产品（基于数量），这会更加困难。为了正确处理，你需要获取每个订单标头的所有订单明细，然后汇总所有这些订单明细中已售产品的数量。

为了实现这一目标，你将利用 `SelectMany` 的强大功能。`SelectMany` 运算符允许你立即获取所有订单明细，并在查询中将其用作结果集。在调用获取 `OrderCount` 之后，向查询的投影中添加以下代码行（不要忘记在 `sp.SalesHeader.Count()` 语句后添加逗号）：

```
TotalProductsSold = sp.SalesOrderHeaders
    .SelectMany(y => y.SalesOrderDetails)
    .Sum(z => z.OrderQty)
```

请注意，`SelectMany` 获取所有订单明细，然后对其数量求和。

将 `foreach` 循环中的输出语句替换为以下代码：

```
Console.WriteLine($"{srd.beid}| {srd.LastName}, {srd.FirstName} |" +
    $"YTD Sales: {srd.SalesYtd} |" +
    $"{string.Join(',', srd.Territories)} |" +
    $"Order Count: {srd.OrderCount} |" +
    $"Products Sold: {srd.TotalProductsSold}");
```

现在运行程序并确保结果包含订单数量和已售产品数量。你的结果应类似于图 9-16 中所示。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig16_HTML.jpg](img/491632_2_En_9_Fig16_HTML.jpg)

**图 9-16**

结果显示用于验证所有数据是否按预期显示

接下来，你需要按请求为员工销售 YTD 最低值添加一个筛选器。在方法的开头，提示用户输入 `SalesYtd` 的最低金额，在 `GenerateSalesReportData` 方法的开头、`using` 语句之前添加以下代码，确保在用户输入恶意或不正确的数据时直接退出：

```
Console.WriteLine("What is the minimum amount of sales?");
var input = Console.ReadLine();
decimal filter = 0.0m;
if (!decimal.TryParse(input, out filter))
{
    Console.WriteLine("Bad input");
    return;
}
```

此代码将接受输入并获取一个名为 `filter` 的十进制变量，其值由用户输入。

接下来，在原始查询中的原始 `Select` 之后、`OrderBy` 语句之前添加以下代码，以筛选结果：

```
.Where(srdata => srdata.SalesYtd > filter)
```

为清晰起见，此时的查询应为：

```
var salesReportData = db.SalesPeople.Select(sp => new
{
    beid = sp.BusinessEntityId,
    sp.BusinessEntity.BusinessEntity.FirstName,
    sp.BusinessEntity.BusinessEntity.LastName,
    sp.SalesYtd,
    Territories = sp.SalesTerritoryHistories
        .Select(y => y.Territory.Name),
    OrderCount = sp.SalesOrderHeaders.Count(),
    TotalProductsSold = sp.SalesOrderHeaders
        .SelectMany(y => y.SalesOrderDetails)
        .Sum(z => z.OrderQty)
}).Where(srdata => srdata.SalesYtd > filter)
    .OrderBy(srds => srds.LastName)
    .ThenBy(srds => srds.FirstName)
    .ThenByDescending(srds => srds.SalesYtd)
    .ToList();
```

该调用将只返回 YTD 销售额大于输入筛选值的那些结果。

运行程序查看结果，使用一个较大的筛选值，例如 20,000,000。你应该看不到任何结果。再次运行程序并输入一个较小的数值，例如 3,000,000。这次你应该会看到一些结果（见图 9-17）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig17_HTML.jpg](img/491632_2_En_9_Fig17_HTML.jpg)

**图 9-17**

带有筛选器的查询使经理能够获取所有销售额超过 300 万美元（如其 YTD Sales 列中所报告）的销售人员的详细信息

根据我们最初的要求，这份报告看起来相当不错。此时你可能已经满意，但还有一点需要考虑，即使用投影到 DTO 对象而不是匿名类。


#### 步骤 3：将数据投影到 DTO

为了结束本活动，你将创建一个 DTO，用于从查询结果中进行映射。这将让你看到最后一点——你可以将结果投影到预定义的对象中，而不仅仅是匿名类。这在大型系统中非常有用，因为与预定义对象通信的能力使得在层之间传输数据变得更加容易。这也将为你接下来的两个活动做好准备，你将学习如何使用 AutoMapper 来帮助处理这些投影的数据类型。

通常，我建议将 DTO 放在一个单独的项目中。然而，为了简洁起见，在本活动中，你只需将 DTO 添加到 `EFCore_DbLibrary` 项目的一个文件夹中。

首先，在 `Main` 方法中创建一个对新方法 `GenerateSalesReportDataToDTO` 的调用。注释掉对 `GenerateSalesReportData` 的原始调用，以将结果限制在新方法中。

现在，先精确复制一份 `GenerateSaleReportData` 方法，并将其命名为 `GenerateSalesreportDataToDTO`。

在 `EFCore_DBLibrary` 项目中，添加一个名为 `DTOs` 的新文件夹，然后在该文件夹中添加一个名为 `SalesReportListingDto.cs` 的新类文件。在该文件中，添加以下代码：

```
public class SalesReportListingDto
{
    [Required]
    public int BusinessEntityId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public decimal? SalesYtd { get; set; }
    public IEnumerable Territories { get; set; }
    public int TotalProductsSold { get; set; }
    public int TotalOrders { get; set; }
    public string DisplayName => $"{LastName}, {FirstName}";
    public string DisplayTerritories => string.Join(",", Territories);
    public override string ToString()
    {
        return $"BID: {BusinessEntityId} |{DisplayName,25}|{DisplayTerritories,25}|" +
               $"{SalesYtd} | Orders: {TotalOrders} |" +
               $"Products Sold: {TotalProductsSold}";
    }
}
```

你还需要引入 using 语句 `using System.ComponentModel.DataAnnotations;`。

接下来，将 `GenerateSalesReportDataToDTO` 方法中的查询替换为以下内容：

```
var salesReportData = db.SalesPeople.Select(sp => new SalesReportListingDto
{
    BusinessEntityId = sp.BusinessEntityId,
    FirstName = sp.BusinessEntity.BusinessEntity.FirstName,
    LastName = sp.BusinessEntity.BusinessEntity.LastName,
    SalesYtd = sp.SalesYtd,
    Territories = sp.SalesTerritoryHistories
        .Select(y => y.Territory.Name),
    TotalOrders = sp.SalesOrderHeaders.Count(),
    TotalProductsSold = sp.SalesOrderHeaders
        .SelectMany(y => y.SalesOrderDetails)
        .Sum(z => z.OrderQty)
}).Where(srdata => srdata.SalesYtd > filter)
  .OrderBy(srds => srds.LastName)
  .ThenBy(srds => srds.FirstName)
  .ThenByDescending(srds => srds.SalesYtd)
  .ToList();
```

你还需要引入 using 语句 `using EFCore_DbLibrary.DTOs;`，以便正确引用新的 DTO 对象。

然后，更新 foreach 循环，直接利用 `SalesReportListingDto` 中的 `ToString` 方法：

```
foreach (var srd in salesReportData)
{
    Console.WriteLine(srd.ToString());
}
```

为清晰起见，`GenerateSalesReportDataToDTO` 方法的代码如图 9-18 所示。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig18_HTML.jpg](img/491632_2_En_9_Fig18_HTML.jpg)

**图 9-18**  
新方法利用了新的 DTO 对象，看起来比原始的 select 到匿名类更简洁一些。

运行程序以查看预期结果。

请注意，还有最后一件事需要清理。在原始查询中，最后调用了 `ToList`。当你进行此调用时，会强制系统评估结果。将来，你可能希望在强制执行之前对查询进行更多操作。因此，最好将执行推迟到需要的时候，在本例中，就是 foreach 循环。

从查询中移除最后的 `ToList` 调用，并在 `ThenByDescending(srcs => srds.SalesYtd)` 之后结束查询。运行程序。你仍然会看到预期的结果，但区别在于，数据库调用是在你尝试迭代查询时才进行的，而不是在构建查询时。图 9-19 显示了当销售 YTD 过滤器输入为 3,000,000 时，本活动的最终结果。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig19_HTML.jpg](img/491632_2_En_9_Fig19_HTML.jpg)

**图 9-19**  
最终结果按预期工作，数据被投影到 DTO 对象中，而不是匿名类。

## 活动 9-1 总结

在本活动中，你使用了数据更密集的 AdventureWorks 数据库，学习了如何使用 LINQ 进行投影操作。你首先通过 n + 1 查询获取数据，并在 SQL Server Profiler 中评估了效率。

在了解了这种查询的弊端以及它如何成为常见错误之后，你学习了如何使用实体上的导航属性，让 EF 通过 LINQ 填充数据。

然后你了解到，虽然这比第一种方法更高效，但使用投影存在更好的方法。通过投影数据，你发现不需要显式定义导航属性的 Include 语句，并且你了解到，在跨表连接数据时，使用投影的 EF 是一种极其高效的数据获取方式。

在研究了使用投影的 LINQ with EF 之后，你通过观察如何轻松地将投影映射到你创建的任何自定义 DTO 对象，巩固了本活动的学习内容。

综合以上所有内容，你现在已经能够利用 EF、LINQ 和投影来创建高效的解决方案，并且已经准备好开始使用 AutoMapper 来让你的解决方案更易于处理。

## 活动 9-2：设置 AutoMapper

在本章 9 的第二个活动中，你将在自定义的 Inventory 项目中设置 *AutoMapper*。设置完成后，你将快速检查一下，确保为本书后续活动使用 AutoMapper 做好了准备。然后，活动 9-3 将大量利用 AutoMapper 来展示如何在健壮的解决方案中使用高效的对象。

### 任务 0：开始

本活动将切换回你一直在本书中使用的 `InventoryDbManager` 项目的代码。如果你按顺序完成本书中的每个项目，那么上次使用此项目是在活动 7-3。如果你有一个可用的 `InventoryDbManager` 解决方案，并且已经按顺序完成了活动，请随意继续使用这些文件进行本活动。如果你不确定，或者只是想重新开始，那么直接获取 `EFCore_Activity09-2_StarterFiles` 项目可能会更容易。像往常一样，有关使用入门文件的更多信息，请参考附录 A。

### 任务 1：获取 AutoMapper 包并配置解决方案

在第一个任务中，你将获取解决方案的 AutoMapper 包。



#### 步骤 1：获取 NuGet 包

你可以将包管理器控制台（PMC）设置为主要活动项目，并运行命令 `Install-Package AutoMapper` 来获取 AutoMapper 项目。或者，你也可以使用解决方案的“管理 NuGet 包”工具，浏览并找到 AutoMapper，然后安装它。无论采用哪种方式，请确保你在主要活动项目上使用 AutoMapper，而不是 `DBLibrary` 项目。

图 9-20 展示了从“解决方案管理包”对话框安装 AutoMapper NuGet 包的过程。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig20_HTML.jpg](img/491632_2_En_9_Fig20_HTML.jpg)

图 9-20

通过“解决方案管理 NuGet 包”对话框可以轻松完成 AutoMapper 的安装

除了基础项目之外，对于本书中的项目，你还需要 `AutoMapper.Extensions.Microsoft.DependencyInjection` 库。同样使用 PMC 或上述对话框将此包安装到你的主要活动项目中（参见图 9-21）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig21_HTML.jpg](img/491632_2_En_9_Fig21_HTML.jpg)

图 9-21

两个 AutoMapper 包均已安装在主要活动项目上

这些包安装完成后，我们就大功告成了！开个玩笑，其实还有一些事情要做。

#### 步骤 2：创建 InventoryMapper 配置文件

为了让 AutoMapper 正常工作，你必须让它知道你想映射哪些类型。这在你后续进行自定义对象映射时会非常有用。同时，默认映射也能直接生效，这也非常方便。

为了学习这部分内容，我们会尽量保持项目简单。不过，当你准备好深入了解 AutoMapper 的配置方式和工作原理时，请务必花些时间阅读此处的 `README.md` 文件：[`https://github.com/AutoMapper/AutoMapper`](https://github.com/AutoMapper/AutoMapper)。此外，更多信息也可在此处找到：[`http://docs.automapper.org/en/latest/`](http://docs.automapper.org/en/latest/)。

你也可以直接在 `Program.cs` 主文件中完成所有映射配置。但在实际项目中，你会希望将映射配置与程序逻辑分离开来，其理由与你努力保持本书每个部分独立的原因相同：组织良好的项目将来能为你省去许多麻烦。

首先添加一个新类来处理映射声明。在主要活动项目中添加一个新类，文件名为 `InventoryMapper.cs`。这个 `InventoryMapper` 类需要继承一个名为 `Profile` 的基类，由于它属于 AutoMapper 库，因此需要使用语句 `using Automapper;`。理论上，你可以将不同业务单元的映射逻辑分离到不同的类中。在较大的项目中你可以选择这样做。但对于这个 `InventoryManager` 项目，当前解决方案中要做的事情还不多，不值得为此增加额外的工作，因此你只需将所有映射配置都放在这一个类中。这个类作为 AutoMapper 配置文件的好处在于，通过这种方式可以更方便地将配置文件中的所有映射注入配置中。

为 `InventoryMapper` 类添加默认构造函数，然后在默认构造函数中调用一个名为 `CreateMaps` 的新方法。接着，搭建 `CreateMaps` 方法的框架。在 `CreateMaps` 方法中，你将放置所有 `Inventory` 映射逻辑。目前即使它不能正确运行，也请先添加以下两行代码（`ItemDto` 和 `CategoryDto` 尚未创建）：

```
CreateMap();
CreateMap();
```

全部设置完成后，你的代码应如下所示：

```
public class InventoryMapper : Profile
{
    public InventoryMapper()
    {
        CreateMaps();
    }
    private void CreateMaps()
    {
        CreateMap();
        CreateMap();
    }
}
```

目前代码无法编译，因此你需要先创建两个尚不存在的 DTO 类，以避免生成错误。待所有代码创建完成后，你还需要引入缺失的 using 语句，不过如果你想解决 `Item` 和 `Category` 相关的问题，现在也可以先引入 `InventoryModels` 的 using 语句。

### 任务 2：创建 DTO 对象

上一步映射了两个 DTO 对象：`ItemDto` 和 `CategoryDto`。在此任务中，你将创建这些 DTO 对象以供解决方案使用。

#### 步骤 1：创建 Item DTO

在 `InventoryModels` 项目的 `DTOs` 文件夹下，添加一个新的类文件 `ItemDTO.cs`。在此文件中，添加两个 `string` 属性 `Name` 和 `Description`，以及两个 `int` 属性 `Id` 和 `CategoryId`。此外，还需要一个简单的 `ToString` 方法来打印详细信息。这个新 DTO 的代码如下：

```
public class ItemDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public int CategoryId { get; set; }
    public override string ToString()
    {
        return $"{Name,-25} | {Description}";
    }
}
```

为清晰起见，请查看图 9-22，了解 `ItemDto` 类在 `InventoryModels` 项目的 `DTOs` 文件夹中的位置和预期代码。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig22_HTML.jpg](img/491632_2_En_9_Fig22_HTML.jpg)

图 9-22

`ItemDto` 类已按预期创建并放置在 `InventoryModels` 项目的 `DTOs` 文件夹中

#### 步骤 2：创建 Category DTO

在 `InventoryModels` 项目的 `DTOs` 文件夹下，添加一个新的类文件 `CategoryDTO.cs`。添加以下代码以创建 `CategoryDto` 类，该类包含一个 `int` 类型的 `Id` 属性（后续活动中会增强此类）：

```
public class CategoryDto
{
    public int Id { get; set; }
}
```

保存更改，然后回到主项目中的 `InventoryMapper` 文件，在文件顶部添加缺失的 using 语句 `using InventoryModels;` 和 `using InventoryModels.Dtos;`。这将修复映射配置文件中两个 DTO 类型的问题。

继续下一个任务之前，请确保你的项目能够无错生成。


### 任务 3：设置程序以使用 AutoMapper 并配置映射

回到 `Program.cs` 文件中的 `Main` 方法，在类声明和 `Main` 方法之间，位于 `_optionsBuilder` 或 `_loggedInUserId` 变量之后（即 `Main` 方法之前的最后一个变量），使用以下代码添加三个静态变量：

```
private static MapperConfiguration _mapperConfig;
private static IMapper _mapper;
private static IServiceProvider _serviceProvider;
```

确保同时添加 `using AutoMapper;` 语句以解决生成问题。

接下来，在 `Program` 类的 `Main` 方法中，调用 `BuildOptions` 方法之后、调用任何 `List` 或 `Get` 方法之前，添加对名为 `BuildMapper` 的新方法的调用。暂时添加一个空方法体。请记住，在此控制台项目中，方法必须是静态的才能从程序的 `Main` 方法中调用（这并不是因为 `AutoMapper`）。

然后，我们需要为 AutoMapper 设置配置，并使用服务集合和服务提供程序进行注入。这将为我们使用 AutoMapper 做好准备。

在 `BuildMapper` 方法中，添加以下代码，然后在文件顶部添加 `using Microsoft.Extensions.DependencyInjection;` 语句：

```
var services = new ServiceCollection();
services.AddAutoMapper(typeof(InventoryMapper));
_serviceProvider = services.BuildServiceProvider();
```

上述语句设置了一个服务集合，以便在涉及 AutoMapper 时使用依赖注入。然后该服务集合获取 AutoMapper，并注入服务配置文件程序集。如果你有其他程序集，只需在同一调用中使用逗号分隔即可添加它们。

添加服务之后，需要设置映射配置。在 `BuildMapper` 方法中，紧接在刚刚添加的三行代码之后，添加以下代码行：

```
_mapperConfig = new MapperConfiguration(cfg => {
cfg.AddProfile();
});
_mapperConfig.AssertConfigurationIsValid();
_mapper = _mapperConfig.CreateMapper();
```

这些代码行设置了配置，并告诉 AutoMapper 使用 `InventoryMapper` 配置文件（该配置文件中当前有两个类型映射，将来还会有更多）。使用配置文件可以让这部分代码比直接将所有对象映射作为内联代码手动添加到配置中更加简洁。

接下来，确保配置有效，这样可以保证类型映射正确，最后通过调用 `CreateMapper` 实例化映射器对象。

至此，AutoMapper 已正确设置。如果运行程序，即使尚未实际使用 AutoMapper，也不应出现任何错误。为清晰起见，完成后的 `BuildMapper` 方法如图 [9-23] 所示。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig23_HTML.jpg](img/491632_2_En_9_Fig23_HTML.jpg)

**图 9-23**  
为清晰起见，展示了使用前面代码实现的 BuildMapper 方法

保存并运行程序，确保没有错误，然后继续最后一个任务。

### 任务 4：在解决方案中应用 AutoMapper

在本活动的最后一个任务中，你将利用 `AutoMapper` 自动将 `Item` 对象映射为 `ItemDto` 对象，而无需做大量额外工作。这就是 AutoMapper 提供给我们的强大能力。

返回到 `Program` 类，找到 `ListInventory` 方法。在该方法中，在数据库调用和结果输出之间添加以下代码行：

```
var result = _mapper.Map<List<ItemDto>, List<Item>>(items);
```

然后将输出行改为：

```
result.ForEach(x => Console.WriteLine($"New Item: {x}"));
```

完成后，`ListInventory` 代码应如下所示：

```
private static void ListInventory()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var items = db.Items.OrderBy(x => x.Name).ToList();
        var result = _mapper.Map<List<ItemDto>, List<Item>>(items);
        result.ForEach(x => Console.WriteLine($"New Item: {x}"));
    }
}
```

运行程序，查看 AutoMapper 的实际效果。如果需要，可以在输出语句上设置断点，观察 `result` 对象是如何从 `items` 列表正确映射过来的（参见图 [9-24]）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig24_HTML.jpg](img/491632_2_En_9_Fig24_HTML.jpg)

**图 9-24**  
既然 AutoMapper 已添加到解决方案中，并且已设置配置和映射，AutoMapper 使你无需任何额外工作即可将 Item 正确转换为 ItemDto

运行程序可以看到，新项目的整体输出已在代码中正确使用，并利用其 `ToString` 方法进行输出（见图 [9-25]）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig25_HTML.jpg](img/491632_2_En_9_Fig25_HTML.jpg)

**图 9-25**  
程序正在运行，新的 ItemDto 对象可以轻松利用，因为它们是 AutoMapper 从 Item 对象映射而来的

## 活动 9-2 总结

在本活动中，你成功设置了 AutoMapper，将一种对象类型映射为另一种对象类型。你通过在项目中设置服务来保存 AutoMapper 的单个实例，从而创建了映射配置。

你还设置了一个 `InventoryMapper` 配置文件，以后可以方便地在其中添加和处理 Inventory 系统的特定映射。

最后，在创建配置时，你确保在实例化要在系统中使用的映射器变量时添加了 `InventoryMapper` 配置文件。

需要注意的一点是：当字段名称完全匹配时，AutoMapper 会自动工作。这里，`Item` 和 `ItemDto` 这两个类都具有相同名称的字段：`Id`、`Name`、`Description` 和 `CategoryId`。

当字段名称不完全匹配时，就需要对 AutoMapper 配置做更多工作才能使一切按预期运行。你将在本章的最后一个活动中看到如何做到这一点。

## 活动 9-3：使用 AutoMapper

在[第 9 章]的最后一个活动中，你将继续使用 AutoMapper 和 LINQ，以便巩固在一些更高级的查询中使用 LINQ 的知识，同时为将来在所有项目中充分利用 AutoMapper 的强大功能做好准备。

### 任务 0：开始之前

在进行本活动之前，你需要做几件事，包括获取正确的文件（你自己的文件或初学者文件），然后添加更多数据。

#### 第 1 步：获取文件

对于本活动，你可以从上一个项目结束的地方继续，也可以获取初学者文件 `EFCore_Activity09-3_StarterFiles.zip` 的副本。如果你选择初学者包，请像往常一样确保数据库连接字符串配置正确，然后保存并生成项目，运行 `update-database` 命令以确保没有缺少的迁移。最后，运行程序以确保其正常工作，然后再继续。


#### 步骤 2：植入更多数据

为了真正发挥投影、EF 和 AutoMapper 的强大功能，你需要更多数据。具体来说，你需要让每个类别中都有几个项目。

打开 `InventoryDataMigrator` 项目，在 `BuildItems.cs` 文件中已有的植入数据之后，使用以下代码添加几个 `Items`，使其跨越几个 `Categories`：

```
new Item() { Name = "Practical Entity Framework", CurrentOrFinalPrice = 27.99m, Description = "The book you are reading on Entity Framework",
IsOnSale = false, Notes = "", PurchasePrice = 28.99m, PurchasedDate = null, Quantity = 1, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
IsDeleted = false, IsActive = true, Players = new List() {
new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
Description = "https://www.linkedin/in/brianlgorman",Name = "Brian L. Gorman"}
}
},
new Item() { Name = "The Sword of Shannara", CurrentOrFinalPrice = 9.99m, Description = "The definitive fantasy book",
IsOnSale = false, Notes = "", PurchasePrice = 13.99m, PurchasedDate = null, Quantity = 900, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
IsDeleted = false, IsActive = true, Players = new List() {
new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
Description = "https://www.amazon.com/Sword-Shannara-Terry-Brooks/dp/0345314255",Name = "Terry Brooks"}
}
},
new Item() { Name = "World of Tanks", CurrentOrFinalPrice = 0.00m, Description = "WWII First person tank shooter",
IsOnSale = false, Notes = "", PurchasePrice = 0.00m, PurchasedDate = null, Quantity = 1, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
IsDeleted = false, IsActive = true, Players = new List() {
new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
Description = "https://worldoftanks.com/",Name = "Wargaming"}
}
},
new Item() { Name = "Battlefield 2142", CurrentOrFinalPrice = 0.00m, Description = "WWII First person tank shooter",
IsOnSale = false, Notes = "Game is no longer active", PurchasePrice = 50.00m, PurchasedDate = null, Quantity = 1, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
IsDeleted = false, IsActive = true, Players = new List() {
new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
Description = "https://en.wikipedia.org/wiki/Battlefield_2142",Name = "Electronic Arts"}
}
}
```

按照目前的情况，除非你删除所有项目，否则植入程序不会运行。现在情况稍微复杂一些，所以最简单的做法是打开 `SSMS` 并运行以下语句：

```
DELETE FROM Player
DELETE FROM Items
```

你可以保留所有 `Categories` 和 `Genres` 不变。删除项目和玩家后，右键单击迁移项目，使用 `Debug` ➤ `Start New Instance` 菜单来启动植入程序。

程序将不会产生任何输出。完成后，关闭它，然后运行以下语句：

```
SELECT * FROM Items
SELECT * FROM Player
```

确保你同时拥有 `Items` 和 `Player` 对象（你应该各有九个）。

由于目前没有关联类别，你需要将九个条目中的每一个都添加到一个特定的类别中。如果你愿意，也可以在迁移中完成此操作；但为了简洁起见，只需运行以下查询：

```
DECLARE @MoviesID INT
DECLARE @BooksID INT
DECLARE @GamesID INT
SET @MoviesID = (SELECT Id FROM Categories WHERE Name = 'Movies')
SET @BooksID = (SELECT Id FROM Categories WHERE Name = 'Books')
SET @GamesID = (SELECT Id FROM Categories WHERE Name = 'Games')
UPDATE ITEMS SET CategoryId = @MoviesID WHERE Name = 'Batman Begins'
UPDATE ITEMS SET CategoryId = @GamesID WHERE Name = 'World of Tanks'
UPDATE ITEMS SET CategoryId = @BooksID WHERE Name = 'The Sword of Shannara'
UPDATE ITEMS SET CategoryId = @BooksID WHERE Name = 'Practical Entity Framework'
UPDATE ITEMS SET CategoryId = @GamesID WHERE Name = 'Battlefield 2142'
UPDATE ITEMS SET CategoryId = @MoviesID WHERE Name = 'Star Wars: The Empire Strikes Back'
UPDATE ITEMS SET CategoryId = @MoviesID WHERE Name = 'Top Gun'
UPDATE ITEMS SET CategoryId = @MoviesID WHERE Name = 'Remember the Titans'
UPDATE ITEMS SET CategoryId = @MoviesID WHERE Name = 'Inception'
SELECT i.*, c.Name
FROM Items i
LEFT JOIN Categories c on i.CategoryId = c.Id
```

此查询会将你植入的项目与类别正确关联。如果你愿意，也可以做一些流派和流派项目，但本章不需要。为方便起见，此脚本也包含在本活动的起始文件和最终文件的 `InventoryDataMigrator` 项目中。

#### 步骤 3：运行程序以验证输出

现在数据已就位，运行程序以验证程序的输出。新数据的输出如图 9-26 所示。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig26_HTML.jpg](img/491632_2_En_9_Fig26_HTML.jpg)

图 9-26

显示了新植入的数据及其关联的类别

### 任务 1：执行更高级的查询

在此任务中，你将使用学到的投影技能来执行更高级的查询，类似于你已经在存储过程中运行过的查询，或者你可能之前认为只能在存储过程中运行的查询。


#### 步骤 1：新建一个 `GetItemsForListing` 查询

在之前的活动中，你创建了一个用于获取列表项（items）的存储过程。运用本章所学知识，添加一个新的调用，使用 LINQ 和投影（projections）来重新生成该存储过程的结果。

前往主活动项目中 `Program` 类的 `Main` 方法。注释掉除 `BuildOptions`、`BuildMapper` 和 `GetItemsForListing` 之外的所有方法调用。然后，添加一个名为 `GetItemsForListingLinq` 的新方法的调用。在 `GetItemsForListingLinq` 方法中，添加如下代码：

```
var minDateValue = new DateTime(2021, 1, 1);
var maxDateValue = new DateTime(2024, 1, 1);
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
    var results = db.Items.Select(x => new
    {
        x.CreatedDate,
        CategoryName = x.Category.Name,
        x.Description,
        x.IsActive,
        x.IsDeleted,
        x.Name,
        x.Notes
    }).Where(x => x.CreatedDate >= minDateValue && x.CreatedDate <= maxDateValue)
      .OrderBy(y => y.CategoryName).ThenBy(z => z.Name)
      .ToList();
    foreach (var item in results)
    {
        Console.WriteLine($"ITEM {item.CategoryName}| {item.Name} - {item.Description}");
    }
}
```

运行这段代码，查看实际输出（参见**图 9-27**）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig27_HTML.jpg](img/491632_2_En_9_Fig27_HTML.jpg)

**图 9-27**

新查询的效率几乎与存储过程相当，并且能轻松地按预期输出投影后的结果。

需要注意的一点是：由于需要利用 `Item` 中的 `CreatedDate` 字段，以及当前 `ItemDto` 中并不存在的 `CategoryName`，因此目前无法像在存储过程中那样直接投影到 DTO。

无论是原始的存储过程，还是新的 LINQ 投影查询，都能获得相同的结果。此外，我开启了 SQL Server Profiler，在大多数运行中，带有投影的 LINQ 查询与实际调用存储过程的性能结果相近（参见**图 9-28**）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig28_HTML.jpg](img/491632_2_En_9_Fig28_HTML.jpg)

**图 9-28**

在获取数据方面，带有投影的 LINQ 查询的性能与 SQL Server 存储过程几乎一样好。

如果你的输出与我的不完全一致，可能是因为你数据库中的 `gGenres`、`iItems` 和 `cCategories` 关联设置与我的不同。根据你自己的数据来验证结果是否符合预期，始终是一个好习惯。

设想一下，原始存储过程中存在一个小错误：由于包含了与 `Genres` 和 `ItemGenres` 表的联接，而在从存储过程中移除 `Genre` 数据时可能遗漏了该联接。使用 LINQ 可以避免犯同样类型的错误。这正是 LINQ 能够成为强有力助手的地方，主要因为它通常比存储过程更灵活。

要修复原始存储过程中的问题，通常需要经过治理流程来更新数据库服务器上的存储过程。而使用 LINQ，你通常只需在代码中修正错误，然后部署补丁即可。

#### 步骤 2：更新 DTO，使其映射到查询结果

在上一次运行中，由于 `CreatedDate` 是必填字段且不在你的 DTO 中，你最终使用了一个匿名类型来输出。另外，你还需要将 `CategoryName` 字段映射到一个属性。

如前所述，在 `Activity0902` 中，我们可以轻松地修改 DTO 对象，加入 `CreatedDate`，然后在查询中直接投影到该类型。如果你需要保留原有的 `ItemDto`，也可以通过子类扩展它，仅添加 `CreatedDate`。为简洁起见，这里直接修改 InventoryModels 项目 DTOs 文件夹中的 `ItemDto` 类，使其包含如下代码：

```
public class ItemDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public int CategoryId { get; set; }
    public bool IsActive { get; set; }
    public bool IsDeleted { get; set; }
    public string Notes { get; set; }
    public string CategoryName { get; set; }
    public DateTime CreatedDate { get; set; }
    public override string ToString()
    {
        return $"ITEM {Name,-25}] {Description,-50} has category: {CategoryName}";
    }
}
```

有了 DTO 之后，返回修改 `GetItemsForListingLinq`，使其利用 `ItemDto`，如下所示：

```
private static void GetItemsForListingLinq()
{
    var minDateValue = new DateTime(2021, 1, 1);
    var maxDateValue = new DateTime(2024, 1, 1);
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var results = db.Items.Select(x => new ItemDto
        {
            CreatedDate = x.CreatedDate,
            CategoryName = x.Category.Name,
            Description = x.Description,
            IsActive = x.IsActive,
            IsDeleted = x.IsDeleted,
            Name = x.Name,
            Notes = x.Notes,
            CategoryId = x.Category.Id,
            Id = x.Id
        }).Where(x => x.CreatedDate >= minDateValue && x.CreatedDate <= maxDateValue)
          .OrderBy(y => y.CategoryName).ThenBy(z => z.Name)
          .ToList();
        foreach (var itemDto in results)
        {
            Console.WriteLine(itemDto);
        }
    }
}
```

运行程序，查看预期输出（参见**图 9-29**）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig29_HTML.jpg](img/491632_2_En_9_Fig29_HTML.jpg)

**图 9-29**

投影到 DTO 的操作按预期工作。

### 任务 2：使用 AutoMapper 和 DTO 投影

在此任务中，你将使用 AutoMapper 的投影功能，将查询结果直接投影到 DTO 对象中。

AutoMapper 最强大的功能之一是能够直接投影到某个类型，即使查询返回的是另一种类型。在之前活动中初次设置 AutoMapper 时，我们看到可以将 `Item` 映射到 `ItemDto`。`ItemDto` 最初是 `Item` 的一个大幅精简版本，这对于 *DTO* 来说是常见情况。

在那个最初的例子中，你没有利用到 AutoMapper 直接投影到所需类型的能力——该能力将查询和映射合并在一个语句中。

#### 步骤 1：使用 AutoMapper 投影

如果你之前注释掉了对 `ListInventory` 方法的调用，现在请取消注释，以便它在下次运行时执行。另外，你可以同时注释掉两个 `GetItemsForListing…` 方法，暂时清理输出，只保留 `BuildOptions`、`BuildMapper` 和 `ListInventory` 调用不被注释。

在 `Main` 方法中，原有的 `ListInventory` 方法之后、调用 `GetItemsForListing` 之前，添加一个名为 `ListInventoryWithProjection` 的新方法。在该新方法中，放入以下代码：

```
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
    var items = db.Items
        .OrderBy(x => x.Name)
        .ProjectTo(_mapper.ConfigurationProvider)
        .ToList();
    items.ForEach(x => Console.WriteLine($"New Item: {x}"));
}
```

你还需要添加 using 语句 `using AutoMapper.QueryableExtensions;`。

运行程序查看结果。你应该会看到两个方法产生相同的结果：第一个方法需要手动映射，而第二个方法直接将结果投影到 DTO 对象中（参见**图 9-30**）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig30_HTML.jpg](img/491632_2_En_9_Fig30_HTML.jpg)

**图 9-30**

结果相同，但投影让你能在查询执行期间直接映射结果。

#### 步骤 2：当字段无法一一对应时使用 AutoMapper

要完成对 `AutoMapper` 以及在代码库中使用 `LINQ` 进行投影的初步了解，您还需要掌握一个概念。在实际开发中，数据库对象和 `DTO` 的属性并不总能一一对应。也许您的 `DTO` 是多个对象的组合，也许 `DTO` 需要对对象中的部分数据进行转换后才能在其生命周期中使用。无论哪种情况，要求 `DTO` 中的字段与对象字段完全一对一映射，在健壮的解决方案中是不切实际的。

好消息是，`AutoMapper` 允许您按需映射字段。有时，您甚至可以告诉 `AutoMapper` 完全忽略某个字段。其他时候，您可能需要双向映射关系，有时只需单向映射。

为了演示其工作原理，我们将使用一个稍显刻意设计的例子。查看库存系统中的数据，我们有多个类别（categories），每个类别都有一个颜色。此外，每个物品（item）属于一个类别，因此通过类别间接获得颜色。

假设您希望输出类别及其关联的颜色，但这里不使用表中的字段 `Name`，而是使用更具描述性的字符串 `Category`；同时，原本的字符串字段 `ColorValue` 将直接使用一个名为 `Color` 的字符串来承载。您可以通过一个友好的 `DTO` 并在映射配置中稍作调整来实现这一切。

首先，在 `InventoryModels` 项目的 `DTOs` 文件夹下创建一个名为 `CategoryDetailDTO.cs` 的新类。这个 `DTO` 将映射到 `CategoryDetail`。在新的 `DTO` 中，添加一个字符串字段 `Color` 和一个字符串字段 `Value`。

```
public class CategoryDetailDto
{
public string Color { get; set; }
public string Value { get; set; }
}
```

在您之前活动中创建的 `CategoryDto` 类中，按如下方式添加两个属性：

```
public string Category { get; set; }
public CategoryDetailDto CategoryDetail { get; set; }
```

接下来，进入主活动项目中的 `InventoryMapper` 文件，创建并修改映射。

对于第一个映射，在将 `Category` 映射到 `CategoryDto` 时，将代码修改为：

```
CreateMap<Category, CategoryDto>()
.ForMember(x => x.Category, opt => opt.MapFrom(y => y.Name))
.ReverseMap()
.ForMember(y => y.Name, opt => opt.MapFrom(x => x.Category));
```

然后，为 `CategoryDetail` 到 `CategoryDetailDto` 添加一个新的映射，如下所示（如果您当前已有 `Category` 到 `CategoryDto` 的映射，请用此代码替换）：

```
CreateMap<CategoryDetail, CategoryDetailDto>()
.ForMember(x => x.Color, opt => opt.MapFrom(y => y.ColorName))
.ForMember(x => x.Value, opt => opt.MapFrom(y => y.ColorValue))
.ReverseMap()
.ForMember(y => y.ColorValue, opt => opt.MapFrom(x => x.Value))
.ForMember(y => y.ColorName, opt => opt.MapFrom(x => x.Color));
```

通过调用 `ReverseMap` 进行反向映射，现在既可以双向映射数据库对象到相应的 `DTO`，也可以从 `DTO` 映射回相应的数据库对象。

如果某个类中包含一个无法映射到任何内容的额外字段，您可以使用如下语句：

```
.ForMember(x => x.AFieldNotMappable, opt => opt.Ignore())
```

请注意，使用 `Ignore` 方法会告诉 `AutoMapper` 跳过尝试将该字段与目标对象中的任何字段匹配。

为完成工作，在主程序中执行一个快速查询，查看所有这些的实际效果。

为清晰起见，图 9-31 展示了 `CreateMaps` 方法的代码（请确保您没有重复的 `Category` 到 `CategoryDTO` 的映射）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig31_HTML.jpg](img/491632_2_En_9_Fig31_HTML.jpg)

图 9-31  
展示了 `CreateMaps` 方法，以确保您清楚该方法的代码应该是什么

在程序类的 `Main` 方法中添加一个名为 `ListCategoriesAndColors` 的新方法。在 `ListCategoriesAndColors` 方法中，添加以下代码：

```
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
    var results = db.Categories
        .Include(x => x.CategoryDetail)
        .ProjectTo<CategoryDto>(_mapper.ConfigurationProvider).ToList();
    foreach (var c in results)
    {
        Console.WriteLine($"Category [{c.Category}] is {c.CategoryDetail.Color}");
    }
}
```

运行程序，查看按预期工作的新投影映射结果（见图 9-32）。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig32_HTML.jpg](img/491632_2_En_9_Fig32_HTML.jpg)

图 9-32  
`CategoryDto` 被正确利用，通过映射来转换那些并非一对一对应的字段，同时还包含了关系属性 `CategoryDetailDto`，该属性的每个字段现在也都被正确映射了

请注意，在此方法中我们确实使用了 `Include` 语法，因为原始代码需要获取类别及其详情。如果您仅选择 `CategoryDetail`，`AutoMapper` 将无法正确地从 `CategoryDetail` 投影到内部的 `CategoryDetailDto`，而且您不能在 `AutoMapper` 的 `ProjectTo` 中使用匿名类型。使用 `Include` 可以选中数据，然后映射就能成功完成。

如果您想查看错误，请将 `.Include(x => x.CategoryDetail)` 改为 `.Select(x => x.CategoryDetail)` 并运行程序。图 9-33 显示了以这种方式尝试选择和投影时发生的错误。

![../images/491632_2_En_9_Chapter/491632_2_En_9_Fig33_HTML.jpg](img/491632_2_En_9_Fig33_HTML.jpg)

图 9-33  
在使用 `AutoMapper` 和导航属性的投影时，使用 `Select` 替换 `Include` 会破坏投影

如果您执行了上一步，请务必将代码改回 `.Include`，以便执行时不出现错误。

## 活动 9-3 总结

在最后的这个活动中，您已经看到了在 `EF` 与 `LINQ` 查询中使用 `AutoMapper` 的真正威力。一旦您配置好 `AutoMapper` 并学习创建映射所必需的语法，就可以真正开始利用 `AutoMapper` 这一优秀工具，让您的查询更简洁，并且通常与不使用 `AutoMapper` 编写的查询一样高效。

使用 `AutoMapper` 的额外好处包括：您可以使用 `.ProjectTo<T>` 调用自动将结果从一种类型映射到另一种类型。这样一来，您就无需手动调用映射器进行对象转换。

最后，使用 `AutoMapper` 还能让您轻松创建配置，在整个系统中固化转换规则。这意味着您无需花时间逐字段手动转换对象。避免手动转换也消除了可能忘记映射某个字段或错误地将数据映射到错误字段的问题。

## 章节总结

本章深入介绍了如何在复杂查询中使用 `LINQ`。您了解了正确编写查询以充分利用 `EF` 效率的重要性。这也提醒您，即使在开发过程中，也应使用某种分析工具来验证 `EF` 生成的 SQL 查询是否以最高效率运行。

在深入了解 `LINQ` 的使用之后，您接着了解了在解决方案中使用 `AutoMapper` 的重要性。如果没有 `AutoMapper`，当您分层架构而不依赖整个系统中的基础模型时，将需要大量手动工作。

尽管 `AutoMapper` 在初始设置和映射字段的某些语法上有一定的学习曲线，但一旦解决了这些问题，该工具就会成为您系统中不可或缺的一部分。

### 重要要点

学完本章后，你应该掌握以下内容：

- 使用 LINQ
- 使用投影
- 理解 AutoMapper 及其作为实用工具的价值
- 利用 DTO 对象
- 创建 DTO 对象并使用 AutoMapper 映射字段
- 将 AutoMapper 与 `ProjectTo<T>` 结合使用

### 本章小结

本章结束时，你已经对 EF 以及在系统中使用 LINQ 有了相当扎实的掌握。此外，你还了解了如何使用 AutoMapper 来让解决方案更加健壮。

在掌握了大部分处理数据的深层知识之后，接下来需要着手让实际解决方案更加有序且安全。下一章，你将学习如何加密数据，开启这一努力。

