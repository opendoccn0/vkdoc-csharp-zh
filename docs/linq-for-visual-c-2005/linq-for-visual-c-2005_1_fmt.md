## `ExecuteStoredProcedure<T>` 方法使用指定为参数 `T` 的类中包含的属性，用存储过程返回的列值填充对象。如果存储过程返回的数据未映射到代码中的任何类，`SQLMetal` 工具将创建一个新类来包含存储过程调用的结果。

*firstPress：LINQ to ADO.NET* 101

> 注意 ➡ `SQLMetal` 无法判断存储过程返回的值是否适合现有类。它总是会生成一个新类来包含它们。

清单 2-21 展示了调用此方法的代码。

*清单 2-21. 使用 `UspGetRoleDescription` 方法检索角色行*

```
PeopleDataContext people = new PeopleDataContext();

foreach(Role r in people.UspGetRoleDescription("M%"))
{
    Console.WriteLine("Role: {0} {1}", r.ID.ToString(), r.RoleDescription);
}
```

当存储过程包含多个 `SELECT` 语句时，`SQLMetal` 生成的方法将返回多个结果集。在下面的示例中，一个存储过程包含两个 `SELECT` 语句，分别用于检索人员行和角色行。

```
create procedure uspGetRolesAndPeople
as
SELECT * FROM Person
SELECT * FROM Role
```

通过执行 `SQLMetal` 工具为新的存储过程生成代码，我们将获得以下方法：

```
[StoredProcedure(Name="uspGetRolesAndPeople")]
public StoredProcedureMultipleResult UspGetRolesAndPeople()
{
    return ((StoredProcedureMultipleResult)(this.ExecuteStoredProcedure(((MethodInfo)(MethodInfo.GetCurrentMethod())))));
}
```

`StoredProcedureMultipleResult` 返回类型包含 `GetResults<T>` 方法，只需提供要检索的类类型即可区分两个结果集。清单 2-22 展示了该方法的使用。

**firstPress：LINQ to ADO.NET**

*清单 2-22. 使用存储过程方法返回多个结果*

```
PeopleDataContext people = new PeopleDataContext();
StoredProcedureMultipleResult results = people.UspGetRolesAndPeople();

var query = from p in results.GetResults<Person>()
            from r in results.GetResults<Role>()
            where ((p.IDRole == r.ID) && p.ID == 1)
            select new { p.FirstName, p.LastName, r.RoleDescription };

foreach (var row in query)
{
    Console.WriteLine("Person: {0} {1} - Role: {2}", row.FirstName, row.LastName, row.RoleDescription);
}
```

首先，我们必须调用该方法来检索多个结果，并将它们存储到 `StoredProcedureMultipleResult` 对象中。然后，我们可以像往常一样使用它来基于条件查询行。`GetResults<T>` 类用于通过将相关的类类型指定为 `T` 参数来检索人员或角色行。

LINQ to SQL 支持的最后一种情况是使用 `OUTPUT` 参数的存储过程：

```
create procedure uspGetTotalSalaryAmountPerYear
    @year int,
    @amount money output
as
    set @amount = (
        select sum(SalaryYear)
        from Salary
        where year = @year)
    select @amount
```

上面的存储过程计算指定年份薪水的总金额。当 `SQLMetal` 工具遇到此存储过程时，它将生成以下方法：

*firstPress：LINQ to ADO.NET* 103

```
[StoredProcedure(Name="uspGetTotalSalaryAmountPerYear")]
public int UspGetTotalSalaryAmountPerYear(
    [Parameter(DBType="Int")] System.Nullable<int> year,
    [Parameter(DBType="Money")] ref System.Nullable<decimal> amount)
{
    MethodInfo info = (MethodInfo)(MethodInfo.GetCurrentMethod());
    StoredProcedureResult result = this.ExecuteStoredProcedure(info, year, amount);
    amount = ((System.Nullable<decimal>)(result.GetParameterValue(1)));
    return result.ReturnValue.Value;
}
```

首先，`OUTPUT` 参数被转换为 `ref` 方法参数。然后，使用 `StoredProcedureResult` 配合 `GetParameterValue()` 来设置 `ref` 变量的值。

> 注意 ➡ `SQLMetal` 工具生成的代码仍不完美，因为应用程序无法为所有 SQL 语句推断出完整的方法代码。对于前面代码示例中分析的存储过程，它会添加无用的代码，例如即使列不接受 null 值也会添加 `System.Nullable` 参数，或者即使 SQL 语句没有选择任何行也会添加一个新类来包含返回值。

清单 2-23 展示了执行此方法并检索 2004 年总金额所需的代码。

*清单 2-23. 使用与存储过程相关的方法检索 2004 年的总金额*

```
PeopleDataContext people = new PeopleDataContext();
decimal? total = 0;
int year = 2004;
people.UspGetTotalSalaryAmountPerYear(year, ref total);
Console.WriteLine(total.ToString());
```

### 用户定义函数

LINQ to SQL 还支持*用户定义函数*（UDF），它们既可以返回标量值，也可以返回结果集。

**firstPress：LINQ to ADO.NET**

使用 `SQLMetal` 工具的 `/functions` 选项，我们可以在继承自 `DataContext` 的类中获得一个新方法；新方法使用属性进行修饰，以构建调用 UDF 的 SQL 语句。

下面的 UDF 返回其标识符作为参数指定的人员的姓名首字母：

```
create function udfGetInitials(@id int)
returns varchar(2)
as
begin
    declare @initials varchar(2)
    set @initials = (SELECT LEFT(FirstName,1) + LEFT(LastName,1)
                     FROM Person
                     WHERE ID = @id)
    return @initials
end
```

执行 `SQLMetal` 工具以生成实体类和用户定义函数代码，我们得到以下方法代码：

```
[Function(Name="[dbo].[udfGetInitials]")]
public string UdfGetInitials(System.Nullable<int> id)
{
    MethodInfo info = (MethodInfo)(MethodInfo.GetCurrentMethod());
    MethodCallExpression mc = Expression.Call(info,
        Expression.Constant(this),
        new Expression[] { Expression.Constant(id, typeof(System.Nullable<int>)) });
    return Sequence.Single(this.CreateQuery<string>(mc));
}
```

首先，`Function` 属性用于修饰该方法，并通知 LINQ 该方法与通过 `Name` 参数指定的 UDF 相关联。

然后在方法体中构建一个 `MethodCallExpression`，但 UDF 的执行由 `DataContext` 类通过 `CreateQuery()` 方法完成。`UdfGetInitials` 方法将 UDF 的执行交给 `DataContext` 类。`CreateQuery()` 接受 `MethodCallExpression` 对象并创建查询。此功能可以处理标准 UDF 调用和内联 UDF 调用。

清单 2-24 显示了一个代码片段，其中在 LINQ 查询中调用 UDF 以获取 `Person` 表中每个人的姓名首字母。

![Image 40](img/index-122_1.jpg)

*firstPress：LINQ to ADO.NET* 105

*清单 2-24. UDF 被转换为一个方法，可以像往常一样从我们的代码中调用。*

```
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;

var query = from p in people.People
            select new { p.ID, Initials = people.UdfGetInitials(p.ID) };

foreach(var row in query)
    Console.WriteLine("PersonID: {0} - Initials: {1}", row.ID, row.Initials);
```

图 2-12 显示了清单 2-24 的输出。

*图 2-12. 输出展示了 UDF 如何计算人员的姓名首字母。*

如图 2-12 所示，LINQ 构建的 `SELECT` 语句包含对 UDF 的内联调用。这是因为我们在 LINQ 查询中使用了相关方法。如果在查询外部使用该方法，我们将得到一个简单的语句，如下所示：`SELECT dbo.udfGetInitials(@p0)`

### 数据库创建

由于微软已经发布了名为 Express Edition 的 Microsoft SQL Server 2005 免费版本，我们可以轻松地创建一个使用数据库而不是 XML 文件或其他数据存储来存储数据的应用程序。事实上，SQL Server Express Edition 可以不受限制地分发，使我们即使在使用桌面客户端应用程序时也可以安装和使用它。基于这一特性，一种动态创建数据库的方法将非常有用。

## LINQ to SQL

LINQ to SQL 提供了 `DataContext` 类的一个方法，名为 `CreateDatabase()`。利用实体类中指定的属性（每个列都带有列名、列数据库数据类型等选项），LINQ 能够创建一个新的数据库。

*firstPress: LINQ to ADO.NET*

注意 ➡ 当需要使用 `CreateDatabase()` 方法从头创建数据库时，必须为每个列使用 `DBType` 选项。

LINQ 使用这些信息来创建列的数据类型。

清单 2-25 展示了如何使用 `CreateDatabase()` 创建一个新数据库。

*清单 2-25. 使用 `CreateDatabase()` 方法创建新数据库*

```
PeopleDataContext people = new PeopleDataContext(
    @"Data Source=.;Initial
    Catalog=PeopleFromCode;Integrated
    Security=True");

if (people.DatabaseExists())
    people.DeleteDatabase();

people.CreateDatabase();
```

请注意连接字符串指向一个不存在的数据库。

`DataContext` 类使用连接字符串来检测数据库是否已存在。如果不存在，它会使用连接字符串中指定的 catalog 选项作为数据库名称并创建它。

借助 `DatabaseExists()` 和 `DeleteDatabase()` 方法，我们可以检查数据库是否已存在，如果存在则将其删除。

使用 `CreateDatabase()` 方法创建数据库时存在一些限制：

- 由于存储过程、UDF 和触发器没有在实体类中定义为结构，因此它们不会被重新生成。
- 尽管可以在实体类中声明关联，但该方法无法创建外键和约束。
- 应用程序必须模拟一个具有创建数据库权限的用户。

*firstPress: LINQ to ADO.NET* 107

## Visual Studio 2005 中的 LINQ to SQL

结合 2006 年 5 月发布的 LINQ CTP 版本，Visual Studio 2005 提供了支持 LINQ 应用程序开发的功能。在“新建项目”和“新建网站”窗口中添加了一些模板（见图 2-13）。编译器已升级以支持 LINQ 查询语法，并且 IntelliSense 将支持几乎所有 LINQ 组件。此外，Visual Studio 中还添加了一个非常棒的工具：DLinq 设计器。它类似于 SQLMetal，可以生成管理与数据库表相关的实体类的代码，但它具有以下优势：

- 仅为指定的表生成实体类，而不是整个数据库。
- 使用可视化工具生成实体类关联。
- 支持实体类层次结构。
- 完全是一个可视化工具，最终结果在彩色图表中提供类、关联等内容的可视化表示。

### DLinq 设计器示例

使用 DLinq 设计器非常容易。从 LINQ 预览项目（如 LINQ Windows 应用程序）开始，你需要向解决方案中添加一个新的 DLinqObjects 项。然后 Visual Studio 会显示 DLinq 设计器以及一个新的工具箱。

按照以下步骤使用 DLinq 设计器添加数据库支持：

1. 启动 Visual Studio 2005，并通过“文件 → 新建项目…”创建一个新项目。
2. 选择 LINQ Windows 应用程序模板，如图 2-13 所示。

*firstPress: LINQ to ADO.NET*

*图 2-13. 在 Visual Studio 中创建新的 LINQ Windows 应用程序*

![图 41](img/index-125_1.jpg)

3. 在解决方案资源管理器中，右键单击解决方案名称，然后从上下文菜单中选择“添加 → 新建项”，如图 2-14 所示。

![图 42](img/index-126_1.jpg)

*firstPress: LINQ to ADO.NET* 109

*图 2-14. 向解决方案中添加新项*

4. 在“添加新项”对话框中，选择 DLinqObjects 模板并指定一个有意义的名称，如图 2-15 所示。

![图 43](img/index-127_1.jpg)

![图 44](img/index-127_2.jpg)

*firstPress: LINQ to ADO.NET*

*图 2-15. 向解决方案中添加新的 DLinqObjects 模板*

5. 此时，Visual Studio 将显示 DLinq 设计器，并提供一个全新的工具箱部分（见图 2-16）。你可以使用这个新工具箱以图形方式指定表的结构。

### 调试 LINQ 应用程序

*图 2-16. DLinq 设计器提供的全新 DLinq 对象工具箱*

双击 DLinq 类项；设计器中会添加一个新的空实体类，这样我们就可以开始操作它了。通过右键单击实体类，我们可以添加或删除属性，如图 2-17 所示。

![Image 45](img/index-128_1.jpg)

*图 2-17. 添加新的 DLinq 类后，我们可以添加新属性或删除该类本身*

**6.** 在“属性”窗口中指定属性（参见图 2-18）。

您应该对这些属性名称很熟悉，因为它们与列属性相同。

![Image 46](img/index-129_1.jpg)

*图 2-18. “属性”窗口显示 DLinqProperty 项的属性。*
```

# 使用 DLinq 设计器创建 Windows 窗体应用程序

## 7. 连接到数据库
由于 DLinq 设计器支持从服务器资源管理器拖放，我们不打算手动创建数据库中的每个类。如果看不到服务器资源管理器，请选择“视图”→`Server Explorer`（服务器资源管理器）。在服务器资源管理器中，选择“连接到数据库”按钮，如图 2-19 所示。

![Image 47](img/index-130_1.jpg)

*图 2-19. 从服务器资源管理器连接到数据库*

## 8. 配置连接参数
在“添加连接”对话框（如图 2-20 所示）中，指定连接到数据库所需的所有参数（服务器名称、数据库等）。选择存储了 People 数据库的数据库服务器。

![Image 48](img/index-131_1.jpg)

*图 2-20. 添加数据库连接以便从 Visual Studio 中管理它。*

## 9. 拖放表到设计器
从服务器资源管理器中选择一个表，并将其拖到 DLinq 设计器工具中。例如，使用 People 数据库，将 `Role` 表拖放到设计器中。Visual Studio 将显示图 2-21 中的关系图。

![Image 49](img/index-132_1.jpg)

*图 2-21. 从服务器资源管理器拖放表后，`Role` 表被转换为 `Region` 实体类。*

## 10. 生成代码与创建关联
这个简单的操作生成了一个包含拖放表的关系图以及一些代码（可以通过在解决方案资源管理器中选择相关的 `.cs` 文件来查看）。现在，可以从服务器资源管理器中拖放 `Person` 表到 DLinq 设计器中。最终结果如图 2-22 所示。由于 `Role` 表和 `Person` 表定义了外键关系，DLinq 设计器会自动在两个实体类之间创建关联。

![Image 50](img/index-133_1.jpg)

*图 2-22. `Role` 表和 `Person` 表之间的关联。*

**注意** ➡ DLinq 设计器工具生成的代码中发现了一个错误。

实体类之间的关联是正确的，但代码在指定附加或分离相关对象时要调用的委托时，提供了同一个委托。`EntitySet` 类的构造函数使用了两个传递相同 `Attach` 参数的 `Notification` 对象。您需要手动将其修改为将 `Detach` 委托名称作为第二个参数传递。

## 11. 添加界面控件
我们希望显示两个视图，分别包含角色行和人员行。

当我们从 `Role` 视图中选择一行时，`Person` 视图会刷新以显示相关的人员行。为此，我们可以在主窗体上添加两个 `DataGridView` 控件——一个名为 `dgRole` 用于显示角色行，另一个名为 `dgPerson` 用于显示相关的人员行。

## 12. 初始化数据上下文
在 `Form1` 构造函数中，我们需要从该工具生成的 `PeopleDataContext` 类创建一个对象，以便在源代码中查询数据库。

`private PeopleDataContext db;`

```csharp
public Form1()
{
    InitializeComponent();
    db = new PeopleDataContext();
}
```

## 13. 加载数据与设置数据源
现在我们需要在代码中添加 `Load` 事件处理程序，并指定以下代码：

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    var query = from r in db.Roles
                select r;
    dgRole.DataSource = query.ToBindingList();
    dgPerson.DataSource = dgRole.DataSource;
    dgPerson.DataMember = "Persons";
}
```

该查询从数据库中检索所有角色，并使用 `ToBindingList` 方法来填充 `dgRole` 数据网格。此方法类似于 `ToList()`，但优点是可以让行保持可更新状态。其余代码非常有趣，它利用两个实体类之间的关联，仅显示数据网格中与人员相关的行。仅用了两行简单的代码！

## 14. 运行应用程序
按 `CTRL + F5` 生成并执行代码。选择角色行时，`dgPerson` 网格会显示相关行（参见图 2-23）。

![Image 51](img/index-135_1.jpg)

*图 2-23. 执行中的 Windows 窗体应用程序*

# 调试 LINQ 应用程序

Visual Studio 调试器中添加了一个新工具：SQL Server 查询可视化工具。这个工具非常有用，因为它允许我们在查询发送到数据库之前检查 LINQ 构建的查询语法。此外，它还允许我们从调试器执行查询，以发现结果是否符合预期。我们还可以修改查询。

要使用可视化工具，我们需要在 LINQ 查询定义之前设置一个断点，然后当鼠标悬停在查询变量上时，点击出现的小放大镜图标（参见图 2-24）。

![Image 52](img/index-136_1.jpg)

![Image 53](img/index-136_2.jpg)

*图 2-24. 点击放大镜图标以使用 SQL Server 查询可视化工具*

点击放大镜图标后，查询可视化工具将出现在调试器中（参见图 2-25）。

*图 2-25. 运行中的 SQL Server 查询可视化工具*

该窗口分为两部分；上半部分是一个只读文本区域，其中显示编译器使用 lambda 表达式和方法转换后的 LINQ 查询。

下半部分是一个可写文本区域，包含要对数据库执行的 SQL。可以通过单击“执行”按钮来执行该 SQL（参见图 2-26）。

![Image 54](img/index-137_1.jpg)

*图 2-26. 单击 SQL Server 查询可视化工具提供的“执行”按钮，即可执行查询，并在应用程序处于断点等待状态时将结果显示在 QueryResult 窗口中。*

将断点设置在查询变量定义之后，说明 LINQ to SQL 使用了延迟查询执行。

请记住，只有在通过 `foreach` 语句迭代查询或使用 `ToList()` 等缓存方法时，查询执行才会开始。调试器还允许我们在查询执行过程中发现另一个方面。请考虑清单 2-26 中的代码片段。

*清单 2-26. 遍历角色和人员行*

```csharp
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;
var query = from r in people.Roles
            select r;
foreach (var role in query)
{
    foreach(var person in role.People)
    {
        Console.WriteLine("Person: {0} {1}", person.FirstName, person.LastName);
    }
}
```

该代码使用 `Role` 和 `Person` 实体类中声明的关联来遍历角色行，并使用内部的 `foreach` 语句打印出具有每个角色的人员。

如果在 `foreach` 语句内的查询变量上设置断点，然后按 `F5` 启动调试器，您将看到没有查询被发送到数据库。按 `F10` 再执行一步；第一个查询将打印在控制台应用程序中（参见图 2-27）。

![Image 55](img/index-138_1.jpg)

![Image 56](img/index-138_2.jpg)

*图 2-27. 第一个查询在迭代查询变量后立即发送到数据库。*

继续按 `F10` 可以看到，在处理每个新角色时，都会向数据库发送一个 `SELECT` 语句以选择人员行（参见图 2-28）。

*图 2-28. 每当处理一个新角色行时，都会向数据库发送一个新的 SELECT 语句以检索相关的人员行。*

可以想象，当你处理许多行时，数据库会被查询太多次，性能远非最佳。在这种情况下

![Image 57](img/index-139_1.jpg)

*首版：LINQ to ADO.NET*

，为了避免延迟加载行，你可以使用 `Including` 方法，如清单 2-27 所示。

*清单 2-27. 使用 `Including()` 预加载 `Person` 行，从而避免延迟加载行*

```csharp
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;
var query = (from r in people.Roles
             select r).Including(r => r.People);
foreach (var role in query)
{
    foreach(var person in role.People)
    {
        Console.WriteLine("Person: {0} {1}", person.FirstName, person.LastName);
    }
}
```

如果在 `query` 变量上设置断点后执行调试器，你会看到只向数据库发送了两个查询：一个用于检索所有角色，另一个用于检索所有人（见图 2-29）。

*首版：LINQ to ADO.NET* 123

*图 2-29. 使用 `Including()` 时，只向数据库发送两个 SELECT 语句*

## LINQ to DataSet

在上一节中，你了解了 LINQ to SQL 如何支持 ADO.NET 事务。这并非“旧”的 ADO.NET 库与“新”的 LINQ to SQL 之间唯一的集成点。事实上，LINQ to SQL 可以通过 LINQ to DataSet 使用 ADO.NET DataSet。

尽管存在一些限制，LINQ to DataSet 允许开发人员使用常规的 LINQ 查询语法，将 `DataSet` 作为普通数据源使用。

清单 2-28 展示了一个简单示例，该示例使用 LINQ 查询来填充类型化数据集。

*清单 2-28. 使用 `LoadSequence` 方法填充类型化数据集*

```
dsPeople ds = new dsPeople();
PeopleDataContext people = new PeopleDataContext();
var q = from role in people.Roles
        select role;
ds.Role.LoadSequence(q);
```

`dsPeople` 是添加到 Visual Studio 项目中的类型化 `DataSet`。

当使用 Visual Studio 创建 `DataSet` 对象时，可以使用 `DataSet Designer` 工具，该工具支持从服务器资源管理器中拖放表（与使用 DLinq Designer 的方式相同）。在 `dsPeople` 数据集中，我添加了 `Role` 表。此操作自动创建了一个类型化 `DataSet`，其中包含 `Role` 表以及一些其他方法和对象。

通过使用 `DataTable` 类提供的 `LoadSequence` 方法，我们可以遍历 LINQ 查询结果并填充 `DataTable` 对象。此方法对于用 LINQ 查询检索到的行来填充现有的 `DataTable` 对象非常有用。

但是，请注意！`LoadSequence` 方法在 ADO.NET 1.x 和 2.0 中并不是 `DataTable` 的方法。怎么可能使用它呢？答案是 `System.Data.Extensions.dll` 程序集。

借助第 1 章中介绍的方法扩展，无需发布新版本的程序集即可通过提供新方法来扩展类。新的 `System.Data.Extensions.dll` 包含了将 LINQ 与 ADO.NET 集成所必需的扩展方法。

*首版：LINQ to ADO.NET*

注意 ➡ 在现有的 ADO.NET 应用程序中，`DataSet` 对象是通过 `DataAdapter` 对象或其他技术填充的。LINQ to DataSet 完全不关心你是如何填充 `DataSet` 的。

在清单 2-29 中，我们像使用任何数据源一样使用已填充的 `dsPeople` `DataSet`，并通过 LINQ 查询来检索角色。

*清单 2-29. 类型化 DataSet 可以像任何其他数据源一样进行查询*

```
var query = from r in ds.Role
            where r.ID == 1
            select r;
foreach(var row in query)
{
    Console.WriteLine("Role: {0} {1}", row.ID,
        row.RoleDescription);
}
```

`ds` `DataSet` 中包含的 `Role` 属性通过使用 `Rows` 集合进行迭代，以查找标识符等于 1 的行。

提示 ➡ 对于我们的 LINQ to DataSet 示例，你必须取消注释 `#region` 区域，包括用于填充 `DataSet` 的代码和用于查询它的代码。

LINQ to DataSet 同样支持非类型化 `DataSet`。在这种情况下，代码编写起来会稍微复杂一些，因为 LINQ 需要从查询中获取更多信息。清单 2-30 展示了如何使用 LINQ 查询和 `ToDataTable` 方法填充非类型化数据集。

*清单 2-30. 使用 LINQ 查询和 `ToDataTable` 方法填充非类型化数据集*

```
PeopleDataContext people = new PeopleDataContext();
var q = from p in people.People
        select p;
DataSet ds = new DataSet("People");
```

*首版：LINQ to ADO.NET* 125

```
ds.Tables.Add(q.ToDataTable());
```

该代码选择 `Person` 表中的每一行，并向数据集对象中添加一个新的 `DataTable`。`ToDataTable` 扩展方法遍历查询结果，创建一个用 `DataColumn` 对象和值填充的新 `DataTable` 对象。

查询非类型化数据集稍微复杂一些，因为我们必须使用 `Field<T>` 类来指定列的数据类型；参见清单 2-31。

*清单 2-31. 使用非类型化数据集的代码更复杂且可读性较差*

```
DataTable dtPerson = ds.Tables[0];
var person = dtPerson.ToQueryable();
var query = from p in person
            where p.Field<string>("LastName") == "Ferracchiati"
            select p;
foreach(var row in query)
{
    Console.WriteLine("Person: {0} {1}",
        row.Field<string>("FirstName"),
        row.Field<string>("LastName"));
}
```

首先，`DataTable` 类没有提供 `IEnumerable` 和 `IQueryable` 接口的实现，因此 `dtPerson` 对象不能直接在 LINQ 查询中使用。我们必须使用 `ToQueryable` 扩展方法，该方法会生成一个由 `DataTable` 行组成的序列。

注意 ➡ 当使用 `LoadSequence` 方法时，我们不需要为 `DataTable` 对象调用 `ToQueryable` 方法——它会在内部被调用。

其次，我们需要使用泛型方法 `Field<T>` 来指定要处理的 `DataTable` 列的数据类型。这是必要的，因为当使用经典语法访问 `DataTable` 行（例如 `p["LastName"]`）时，我们需要进行返回类型转换，并且还要使用 `DataRow` 类的 `IsNull` 方法来检查数据是否为 null。泛型方法 `Field<T>` 会自动完成所有这些操作，并在列允许 null 值时检查 null 值（例如使用 `Field<string?>`）。

如前所述，LINQ to DataSet 存在一些最终应被消除的限制。例如，`ToDataTable` 方法不能理解关系，也无法生成多个数据表。此外，无法使用 LINQ to DataSet 来更新通过 LINQ 查询检索到数据集对象中的数据库行。

## 总结

在本章中，你学习了如何创建实体类，以及如何借助新属性及其特性轻松地将这些类映射到数据库表。然后你分析了 `DataContext` 与数据库交互的功能。你还了解了如何通过定义实体类之间的关联来模拟表之间的关系。

接着你探讨了高级特性，如开放式并发、存储过程和用户定义函数。

最后，你使用了 Visual Studio DLinq Designer 工具来创建实体类，并使用了其改进后的调试器。本章通过分析 LINQ 与 ADO.NET（特别是与 `DataSet`）的集成作为结束。

在下一章中，我们将使用 LINQ 来管理 XML 数据。