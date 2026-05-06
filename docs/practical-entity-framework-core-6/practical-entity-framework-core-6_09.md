# 6. 数据访问（创建、读取、更新、删除）

在本章中，你将学习使用 Entity Framework 进行数据访问的基本原则。到本章结束时，你将很好地理解如何成功地与数据库中的数据进行交互。

## CRUD

大多数应用程序所需的常见操作被亲切地称为 CRUD，即创建、读取、更新和删除。使用 EF 执行 CRUD 操作通常简单高效，但至少需要对语言集成查询（LINQ）语法有基本的了解。

### LINQ

你可能已经对 LINQ 有所了解，甚至可能是 LINQ 专家。也许你认为自己对 LINQ 还相当陌生，或者一直觉得它令人困惑。幸运的是，有一些工具可供所有开发者使用，用来生成刚入门时所需的一些基础 LINQ 代码。此外，本书后面还将进一步介绍 LINQ。

## 基本交互

为了能够对数据库进行操作，你需要了解一些在执行常见操作时会依赖的常用命令。

### 利用 `DbSet<T>` 对象

在前五章的活动中构建数据库库（`EFCore_DbLibrary`）时，你通过代码向`InventoryDbContext`（上下文）中的几个实体添加了属性，例如`public DbSet<Item> Items { get; set; }`。添加了这些属性后，你现在可以利用 EF 的强大功能并直接对这些实体集进行操作。

例如，如果要添加一个新项目，你可以在代码中构建一个新的 Item 对象，然后使用库存上下文，通过类似如下的代码块来添加该项目：

```
var existingItem = db.Items.FirstOrDefault(x => x.Name.ToLower()
== name.ToLower());
if (existingItem == null)
{
//doesn't exist, add it.
var item = new Item()
{
Name = name,
CreatedByUserId = _loggedInUserId,
IsActive = true,
Quantity = r.Next(),
Description = description,
Notes = notes
};
db.Items.Add(item);
db.SaveChanges();
}
```

这段代码直接来自之前活动中使用的`EnsureItem`方法中的`Progam.cs`文件。在这段代码中，你利用了上下文并确保项目不存在，如果不存在，则指定新项目的详细信息，并使用扩展方法`Add`向上下文中的`Items`添加新项目，然后保存更改。之前活动示例代码中的其他示例也利用了`RemoveRange`（`Remove`）和`UpdateRange`（`Update`）命令。因此，你已经接触了基本的创建、更新和删除方法，并且轻松地利用了读取操作将结果输出到控制台。



### 常用命令

刚开始使用 EF 时，你需要掌握一些常用命令。随着你不断学习并通过本书积累技能，你将会接触到比这些命令更丰富的内容。现阶段，你只需要了解几个常用命令。

官方文档网站上始终提供完整的命令列表，可在此处找到：[`https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.dbset-1?view=efcore-6.0`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.dbset-1%253Fview%253Defcore-6.0)。

另外需要注意的是，有些方法是 `asynchronous`（异步）的。在本书的大部分代码中，你将在学习过程中使用同步调用。本书后面有一章会将所有调用改为异步模式。这些操作几乎完全相同，为了简化这些练习，使用同步调用更方便。在大多数实际应用程序中，尤其是在 Web 和 API 等断开连接的场景下，你几乎肯定会使用异步调用。

为了让你快速理解，表 6-1 介绍了一些常用命令。查看表 6-1 中的代码时，所有命令的运行方式都与前面的示例类似：使用引用 `DbContext` 的变量，然后在该上下文变量上调用特定属性来操作实体，最后跟上命令文本。例如，之前工作中涉及的实体包括 `Items`、`Genres`、`Players` 和 `Categories`。

表 6-1 针对数据存储的 CRUD 操作常用命令

| 命令文本 | 示例 | 用途 |
| --- | --- | --- |
| `Add` | `db.Items.Add(item)` | 向数据库表中添加新的 `Item`（或其他实体）。 |
| `AddAsync` | `await db.Items.AddAsync(item)` | 向数据库表中添加新的 `Item`（或其他实体）。 |
| `AddRange` | `db.Items.AddRangeAsync(items)` | 设置一个 `IEnumerable<Item>` 进行跟踪，并准备好插入该 `IEnumerable` 中的每一项。 |
| `AddRangeAsync` | `await db.AddRangeAsync(items)` | 设置一个 `IEnumerable<Item>` 进行跟踪，并准备好插入该 `IEnumerable` 中的每一项。 |
| `Find` | `db.Genres.Find(2)` | 通过 Id 查找 `Genre`（或其他实体）[当 Id 是键时]。 |
| `FindAsync` | `await db.Genres.Find(7)` | 通过 Id 查找 `Genre`（或其他实体）[当 Id 是键时]。 |
| `Remove` | `db.Categories.Remove(aCategory)` | 通过传递被跟踪的实体来移除 `Category`（或其他实体）。 |
| `RemoveRange` | `db.Items.RemoveRange(items)` | 从数据库中移除所有的 `IEnumerable<T>`。 |
| `Update` | `db.Items.Update(item)` | 通过传递带有修改值的被跟踪实体来更新被跟踪的 `Item`（或其他实体）。 |
| `UpdateRange` | `db.Items.UpdateRange(items)` | 更新所有的 `IEnumerable<T>` 对象。 |

请注意，上表中的大多数操作还需要额外调用 `SaveChanges` 或 `SaveChangesAsync` 才能将更改持久化到数据库中（在此之前，更改只是被跟踪以等待保存，你可以称之为“事务”——如果不调用 `SaveChanges`，就相当于回滚了事务）。还要注意，`SaveChanges` 是在上下文变量本身上调用的，而不是上下文中的某个实体上。这样，只需一次 `SaveChanges` 调用，即可保存所有实体集中所有挂起的更改。

如前所述，你还可以使用其他方法，以及使用 LINQ 获取查询结果的更优选方式。在本章结尾的练习中，你将看到其中一些方法的具体应用。

### 开始练习前的最后思考

到目前为止，你一直在使用数据库库，并且主要关注数据库的架构以及如何使用代码优先方法来影响架构。

在这个项目中，你将快速启动一个新数据库，并利用项目中之前构建的模型，轻松地迁移你的代码。

你完全可以将 `EFCore_DBLibrary` 项目也引入到解决方案中，但如果这样做，你需要了解如何在解决方案中处理多个上下文。如果你对此感兴趣，本书后面会介绍多上下文的概念。现在，你只需使用项目中引入的默认上下文。

## 活动 6-1：使用基架控制器快速实现 CRUD

到目前为止，本书还没有关注 UI 实现的选择。因此，在所有活动中，你只使用了控制台应用程序。这是有意为之。除少数例外，所有活动都将使用控制台，因为任何开发者都可以轻松地将 UI 工作移植到自己偏好的 UI 上，无论是 WPF、ASP.Net MVC、Blazor、Razor Pages，还是通过 REST API 暴露数据。

然而，在本活动中，为了开始学习实用的 CRUD 操作，你将创建一个简单的 Web 应用程序，让系统自动为你搭建基架。因此，你将使用一个非常简单的 `ASP.Net` MVC 实现，并搭配基架视图和控制器。如果你想尝试其他框架（如 Blazor），也可以，但本书在本活动中仅支持 MVC 框架，所以我建议你先使用 MVC，然后再尝试使用 Blazor 或其他 UI 框架。

本节主要学习控制器中生成的代码，但你也会看到在 `ASP.Net MVC` 中快速构建一个基本 Web 应用程序是多么容易。

### 任务 0：入门

对于本活动，我建议你直接创建一个全新的项目，并按照活动中的任务和步骤完成工作。

然而，为了简单明了，如果你希望跳过设置和创建新 Web 项目的步骤，也可以使用入门文件集。如果你使用入门文件，请找到 `EFCore_Activity06-1_StarterFiles`，解压文件，生成项目，更新数据库，然后运行项目（它将在本地启动一个网站）。如果遇到数据库问题，请确保连接字符串指向你的本地数据库实现。如果仍然有问题，可以考虑使用与前几章不同的数据库名称。

确认项目准备就绪后，使用入门文件可以跳过任务 1，直接进入任务 2。

### 任务 1：创建新的 MVC 项目

在第一个任务中，你将从头开始创建一个新的 MVC 项目，并将 `EFCore_DbLibrary` 项目和 `InventoryModels` 项目关联到这个新的 Web 项目。


```markdown

#### 步骤 1：搭建

如上所述，在本活动中，你将从头开始，并导入已编写好的数据库代码。

首先，打开 VS IDE，选择“创建新项目”。在“创建新项目”对话框中，选择 `C# ASP.Net Core Web Application (Model-View-Controller)` 模板（见图 6-1）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig1_HTML.jpg](img/491632_2_En_6_Fig1_HTML.jpg)

图 6-1

使用“创建新项目”对话框选择新的 ASP.Net Core Web 应用程序（模型-视图-控制器）

在“配置新项目”对话框中，选择一个合适的文件夹（例如 `C:\APressEntityFramework\Code`）来保存项目。将项目命名为 `EFCore_Activity0601`（清晰起见，请参考图 6-2）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig2_HTML.jpg](img/491632_2_En_6_Fig2_HTML.jpg)

图 6-2

使用“配置新项目”对话框命名项目，并选择硬盘上存储解决方案的位置

在“附加信息”对话框中，选择 `Target Framework` 为 `.NET 6.0`，然后使用个人帐户作为身份验证类型。保持选中 `Configure for HTTPS`；如果你使用的是 Windows 设备，不要勾选“启用 Docker”，但务必勾选 `Enable Razor runtime compilation`（在撰写本文时，如果不勾选编译选项，加载时会因找不到 `Home/Index` 而报错）。

如果你使用的是 Linux 设备或 Mac，可能需要使用 Docker（或者希望使用 Docker）。最终，如果你确实使用容器，则需要能够从 Web 应用程序连接到本地数据库。请注意，本书不涉及容器的使用。

图 6-3 更详细地展示了“附加信息”对话框。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig3_HTML.jpg](img/491632_2_En_6_Fig3_HTML.jpg)

图 6-3

使用“附加信息”对话框将目标框架设置为 `.NET 6.0`，身份验证类型设置为个人帐户，并配置为使用 HTTPS

如果你未将身份验证类型改为个人帐户，你仍然可以引入 `EFCore6` 库并使用数据库，但需要手动进行设置；而让此模板为你完成所有工作会容易得多。

此外，使用“个人用户帐户”设置后，你的解决方案将立即拥有一个完整构建的身份验证架构。

#### 步骤 2：检查连接字符串

在 ASP.Net MVC Core Web 项目中，数据库连接字符串默认存储在 `appsettings.json` 文件中。现在打开 `appsettings.json` 文件，查看当前的连接字符串信息（见图 6-4）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig4_HTML.jpg](img/491632_2_En_6_Fig4_HTML.jpg)

图 6-4

Web 项目中的 `appsettings.json` 文件存储了本地连接字符串

如你所见，连接字符串位于名为 `ConnectionStrings` 的默认节中，且连接字符串值的键名为 `DefaultConnection`。另请注意，该连接字符串是一个新生成的数据库名称。就本活动而言，并且为了确保本活动不会干扰你的其他活动，请保持此连接字符串不变（你连接字符串中的 GUID 会与我的不同，这没问题）。

#### 步骤 3：检查项目结构

请注意，默认项目中包含 `Views`、`Models`、`Data` 和 `Controllers` 文件夹。`Data` 文件夹将包含所有数据迁移和上下文（本例中为 `ApplicationDbContext`）。另请注意，`Data` 文件夹中有一个初始迁移，它将设置用于管理用户的身份标识。

`ApplicationDbContext` 是项目与数据库交互的地方，其方式与之前项目中 `InventoryDbContext` 的方式相同。

`Models` 文件夹存放实体，就像你在之前活动中使用的 `InventoryModels` 项目一样。`Views` 文件夹存放项目中实现的各种路由对应的 UI 布局和页面视图。最后，`Controllers` 文件夹是通过响应路由来驱动项目逻辑的地方。例如，`HomeController` 响应路由 `https://yourapplication/home/`… 此处的 “…” 可以为空（此时路由指向 `Index`），你也可以手动创建其他路由。每个路由都应在 `Views` 文件夹下对应的控制器子文件夹中有一个匹配的视图。ASP.Net MVC 遵循“约定优于配置”——因此只要所有命名正确，解决方案就能正常工作。

#### 步骤 4：检查 Startup.cs 文件

`Startup.cs` 文件是应用程序启动时的命脉，负责项目的配置和初始化。最重要的是，通过依赖注入初始化上下文，供项目其余部分使用。

打开 `Startup.cs` 文件，查看 `ConfigureServices` 方法。在这里，你将看到添加 `DbContext` 的代码以及其他初始化调用。注意，此处的连接字符串名称与 `appsettings.json` 文件中的连接字符串名称完全匹配。更多细节见图 6-5。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig5_HTML.jpg](img/491632_2_En_6_Fig5_HTML.jpg)

图 6-5

`Startup.cs` 文件确保 `ApplicationDbContext` 被加载并可在项目中被引用

如果你继续检查 `Startup.cs` 文件，还会看到默认路由以及其他身份验证和授权相关的初始化。

```

#### 步骤 5：将模型项目添加到解决方案中，但暂时不要引用它们

要完成此活动，你需要之前活动中的模型文件。目前，你只需将它们放入项目中，但暂时不会使用。

在硬盘上找到包含之前活动（即活动 5-3 结束时的文件）的文件夹。在该文件夹中，应有该活动的项目文件夹，包括 `DbLibrary`、`InventoryHelpers` 和 `InventoryModels`（见图 6-6）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig6_HTML.jpg](img/491632_2_En_6_Fig6_HTML.jpg)

图 6-6

找到 `EFCore_Activity0503` 中 `InventoryModels` 的项目文件夹，并将其复制到剪贴板。

复制 `InventoryModels` 项目文件夹，然后粘贴到包含活动 6 解决方案的文件夹中。

如果你没有这些文件或未完成之前的活动，可以从活动 5-3 获取最终版本的文件，并使用该解决方案中的项目文件夹。

将文件粘贴到解决方案文件夹后，当前物理文件夹应如图 6-7 所示。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig7_HTML.jpg](img/491632_2_En_6_Fig7_HTML.jpg)

图 6-7

`InventoryModels` 项目已复制到 `Activity0601` 的解决方案文件夹中。

最后一步，右键单击 `EFCore_Activity0601` 解决方案（而非项目），选择 `添加` ➤ `现有项目`，然后导入 `InventoryModels` 项目，将该项目添加到 Web 解决方案中。操作完成后，你的解决方案应如图 6-8 所示。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig8_HTML.jpg](img/491632_2_En_6_Fig8_HTML.jpg)

图 6-8

`InventoryModels` 项目已导入解决方案，但尚未在 Web 项目中引用。

现在你可以开始在该项目中为实体构建简单的脚手架 CRUD 操作。此外，代码现在应该与获取本活动起始文件时的状态完全相同，区别仅在于起始文件已清理掉如 `bin` 和 `obj` 文件夹中生成的代码。

### 任务 2：开始使用 ASP.NET MVC 项目

在下一个任务中，你将确保初始迁移已运行，并且能够轻松注册用户并运行基本 Web 项目。

#### 步骤 1：更新数据库

确保项目已打开，然后浏览到 `appsettings.json` 文件。该文件中包含数据库的连接字符串。不要将其指向之前活动中使用的实现，而是保持默认连接设置不变。

打开 PMC，确保它指向 `EFCore_Activity0601` 项目。此解决方案中没有单独的数据库库。运行 `update-database` 命令以创建初始迁移。

如果因无法连接数据库而收到错误，请修改连接字符串，将其指向你通常使用的 `localhost` 或 `SQLExpress` 实例。在这种情况下，确保你使用的数据库名称与其他活动中使用的不同。将此活动保留在自己的数据库中非常重要。

命令成功执行后，使用 SSMS 查看新数据库（见图 6-9）。注意，此时需要连接到 `(localdb)\mssqllocaldb`，而不是你原来的 `localhost` 或 `SQLExpress`（请根据连接字符串确定连接方式）。另外注意：`appsettings.json` 文件中的原始连接字符串使用了转义反斜杠 `[(localdb)\\mssqllocaldb]`。你需要在 SSMS 中连接时去掉多余的反斜杠，即使用 `[(localdb)\mssqllocaldb]`。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig9_HTML.jpg](img/491632_2_En_6_Fig9_HTML.jpg)

图 6-9

数据库已成功创建，所有标识表均按预期就位。

#### 步骤 2：运行项目并注册几个用户

验证连接正常后，按 `F5` 或单击绿色的“播放”按钮运行项目，浏览器将打开 `localhost:<某个端口号>/home/index` 路由（浏览器中很可能只显示 `localhost:<某个端口号>`）。

使用右上角的 `注册` 链接添加新用户，为用户提供一个电子邮件地址（例如 `bob@bob.com`）和一个密码：密码至少包含八个字符，一个大写字母，以及一个特殊字符（如移位数字 `(!@#$%^&*)` 中的任意一个）。确保你能记住该密码。为清晰起见，图 6-10 展示了该过程。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig10_HTML.jpg](img/491632_2_En_6_Fig10_HTML.jpg)

图 6-10

正在为 `bob@bob.com` 进行注册。

重要！注册用户后，请务必单击“单击此处确认你的帐户”链接（见图 6-11）。如果未能完成此操作，则需要手动更新数据库中的用户记录，将 `EmailConfirmed` 的值设置为 1，才能成功登录。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig11_HTML.jpg](img/491632_2_En_6_Fig11_HTML.jpg)

图 6-11

单击链接确认帐户非常重要；否则用户将无法登录。

确认帐户后，使用右上角的 `登录` 按钮登录用户。登录后，用户邮箱应显示在右上角，如图 6-12 所示。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig12_HTML.jpg](img/491632_2_En_6_Fig12_HTML.jpg)

图 6-12

用户已登录，邮箱显示在网页顶部。

成功登录后，停止项目或关闭网页。你也可以对数据库中的用户表运行快速查询，以确保用户信息已存储。

#### 步骤 2：导入 InventoryModels 项目

`InventoryModels` 项目已是解决方案的一部分，但当前尚未使用。在此步骤中，你将添加引用，并将这些模型设置为 Web 解决方案中数据库可用的模型。

右键单击 `EFCore_Activity0601` 项目（不是解决方案）。选择 `添加` ➤ `项目引用`。弹出对话框后，勾选 `InventoryModels` 项目旁的复选框。完成后，你应在解决方案资源管理器中看到已列出的引用，如图 6-13 高亮部分所示。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig13_HTML.jpg](img/491632_2_En_6_Fig13_HTML.jpg)

*图 6-13*

`InventoryModels` 项目现已在基础活动项目中被引用

在能够将模型添加到数据库之前，你需要通过你在先前活动中见过的 `DbSet<TEntity>` 模式，在 `ApplicationDbContext` 中引用它们。

打开位于主项目 `EFCore_Activity0601` 的 `Data` 文件夹中的 `ApplicationDbContext.cs` 文件。在类声明之后、公共构造函数之前（如果你已完成之前的活动，这段代码应该看起来很熟悉），将以下代码添加到文件中：

```
public DbSet Items { get; set; }
public DbSet Categories { get; set; }
public DbSet CategoryDetails { get; set; }
public DbSet Genres { get; set; }
```

添加代码后，请确保在文件顶部添加 using 语句 `using InventoryModels;`，以解析对 `InventoryModels` 项目的缺失引用。

#### 步骤 3：添加迁移并更新数据库

现在模型已就绪并准备添加，返回 PMC 并运行命令 `add-migration createInventoryModelsEntities`。你可能会收到关于小数精度的若干警告（*未指定存储类型……或使用 'HasConversion' 配置值转换器*），但你仍然可以创建迁移。

花点时间检查迁移。你应当注意到，所有表都已计划在迁移中创建，包括 `Player` 表——尽管该表并未在 `DbContext` 中显式命名（稍后你可能需要添加它才能通过代码访问实体）。此外，`ItemGenre` 和 `ItemPlayer` 连接表也已列出，`Categories`、`CategoryDetails`、`Genres` 和 `Items` 的基础表同样如此。请注意，由于没有像前几章那样在此 FluentAPI 中重写任何内容，表名和字段名可能不完全符合你在实际项目中的期望。对于本活动的目的，你无需做任何额外更改。如果你想修复这一点并/或获得额外练习，请回顾活动 5-3 末尾的代码。你可以在 `ApplicationDbContext` 中重写 `OnModelCreating` 方法，并重新调整迁移以匹配上一章的操作。

迁移准备就绪后，运行 `update-database` 命令以应用迁移。请注意，有关精度的警告会再次出现，但不会阻止迁移的应用。

#### 步骤 4：检查数据库

应用迁移后，在 SSMS 中打开数据库并刷新，然后验证预期的表是否都已就位。图 6-14 展示了应用迁移后的预期数据库结构。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig14_HTML.jpg](img/491632_2_En_6_Fig14_HTML.jpg)

*图 6-14*

数据库现已设置好用户以及来自于 `InventoryModels` 项目的所有预期表

### 任务 3：为 items 创建 CRUD

在此任务中，你将使用 ASP.Net MVC 框架内置的工具，快速生成大量 CRUD 操作以操作数据库。

#### 步骤 1：基架生成 Items 控制器和视图

首先，是时候看看能否在 Web 项目中利用数据库了。先右键单击 `Controllers` 文件夹，选择 `添加` ➤ `控制器`（如图 6-15 所示）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig15_HTML.jpg](img/491632_2_En_6_Fig15_HTML.jpg)

*图 6-15*

添加新控制器从选择 `添加` ➤ `新建控制器` 开始

当“添加新基架项”对话框出现时，选择“使用 Entity Framework 的 MVC 控制器及视图”，然后单击“添加”按钮（见图 6-16）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig16_HTML.jpg](img/491632_2_En_6_Fig16_HTML.jpg)

*图 6-16*

选择基架选项

在“使用 Entity Framework 添加 MVC 控制器及视图”对话框中，为“模型类”选择 `Item (InventoryModels)`，为“数据上下文类”选择 `ApplicationDbContext`。其余所有选项保持默认。注意新控制器将被命名为 `ItemsController`。单击“添加”按钮。为清晰起见，请参阅图 6-17。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig17_HTML.jpg](img/491632_2_En_6_Fig17_HTML.jpg)

*图 6-17*

已设置模型类和数据上下文类，新控制器将被命名为 `ItemsController`

此过程需要一两分钟才能完成，但完成后，你将拥有一个功能完整的 UI，用于对 Items 进行 CRUD 操作。不过它不会完全用户友好。

#### 步骤 2：检查生成的 Items 控制器

打开主活动项目 `Controllers` 文件夹中的 `ItemsController.cs` 文件。注意该控制器注入了一个 `ApplicationDbContext` 以供数据操作使用。

请注意 `Index` 和 `Details` 方法都利用上下文来获取 items（读取）。另外注意，在此 Web 解决方案中，默认异步执行操作。

注意 `Create` 和 `Edit` 的 `Post` 方法，以及如何利用上下文更新从 UI 传入的数据。

此外还有一个 `Delete` 方法，可在用户确认后删除 items。

图 6-18 展示了生成的代码的一部分，并带有一些标注。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig18_HTML.jpg](img/491632_2_En_6_Fig18_HTML.jpg)

*图 6-18*

`ItemsController` 已准备好对 `Item` 实体进行数据库 CRUD 操作


#### 步骤 3：运行项目，查看 CRUD 操作的实际效果

脚手架搭建完成并审阅控制器后，继续运行项目。

项目启动后，导航到路由：`localhost:<某个端口号>/Items` 以执行 `Items/Index` 路由（见图 6-19）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig19_HTML.jpg](img/491632_2_En_6_Fig19_HTML.jpg)

图 6-19

此时显示的是 `Items` 的默认视图，由于当前没有任何项，因此列表为空。

点击 `Create New` 链接，你会发现没有任何 `Categories` 可供选择，因为数据库中尚未创建任何类别。另一个问题是必填字段 `CreatedByUserId`。若要保存一条记录，目前可以随便在该字段中输入一个字符串（虽然这不应该是引用完整性所期望的）。图 6-20 展示了我创建的一条记录，我在该字段中填写了自己的名字。显然，在实际解决方案中，你应该使用已登录用户的 ID，而且根本不应该将这些字段展示给用户进行编辑或查看。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig20_HTML.jpg](img/491632_2_En_6_Fig20_HTML.jpg)

图 6-20

只要满足所有必填字段，就可以创建记录。目前，用户关联尚未按实际场景预期的方式接入。

请继续尝试创建几个项，然后滚动到最右侧，尝试编辑和删除项。你应该能清楚地看到数据可以轻松地进行操作。

如果你想看到更多 CRUD 的实际示例，可以对 `Categories` 执行脚手架生成：对 `Category` 和 `Genres` 实体重复上述步骤，然后导航到这些控制器对应的路由，分别添加几个条目到解决方案中。图 6-21 展示了在解决方案中添加一些类别可能的样子（注意最终的文件中已经包含这些控制器的脚手架代码）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig21_HTML.jpg](img/491632_2_En_6_Fig21_HTML.jpg)

图 6-21

有了 `Categories` 的脚手架代码，你可以轻松地向数据库中添加一些类别。

在 `Categories` 就位后，回到 `Items` 视图，选择 `Create New`，当你添加项时，应该可以看到可供选择的类别。图 6-22 展示了如果你完成了这项工作，呈现出来的样子（另请注意，如果你只想查看最终版本，文件中已经包含所有这些内容）。

![../images/491632_2_En_6_Chapter/491632_2_En_6_Fig22_HTML.jpg](img/491632_2_En_6_Fig22_HTML.jpg)

图 6-22

现在，`Items` 的创建和编辑页面将能够选择已有的类别之一。当前视图设置为显示 `Id`。你可以通过修改 `Item` 的 `Create.cshtml` 文件轻松调整，让它显示类别名称。

请注意，这不是一个可用于生产环境的解决方案。原因太多，无法一一列举，但几个关键问题是：存在若干安全隐患，代码未处理已登录用户或区分不同用户，敏感字段直接暴露给用户操作。此外，代码在没有“魔法知识”的情况下也无法正常工作（例如需要手动为创建人用户 ID 输入字符串），而且 `Categories` 列表显示的是 ID 而非名称。因此，请不要将此解决方案直接用于生产环境。

活动到此完成，但请花些时间查看每个控制器中生成的 CRUD 代码，并研究如何使用 LINQ 与数据库交互。本书剩余部分将提供大量机会让你使用类似代码，但在这里初步了解之后，你能更好地学习使用 LINQ 与数据库上下文交互的预期方式。

## 活动 6-1 总结

在本活动中，你拿之前使用过的 `InventoryModels` 项目，并将其包含到一个新的 Web 解决方案中。你使用代码优先迁移来更新新数据库，只需再点击几下，就能利用 MVC 框架的内置工具生成功能完整的 CRUD Web 页面。

尽管这些页面不能直接用于生产环境，但你可以看到将模型分离到自己的文件中对于可复用性非常有利。此外，你使用脚手架生成的控制器，能够轻松了解如何执行一些你需要掌握的 CRUD 操作，而无需费力编写任何代码。

## 章节总结

在本章中，你学习了关于 CRUD 以及使用数据库上下文进行 LINQ 查询的基本知识。然后你快速搭建了一个新的 Web 解决方案，并使用内置工具生成了一个针对库存管理的入门项目。

### 要点回顾

完成本章后，你应该掌握以下内容：

*   在新项目中利用已有的模型项目
*   创建新的 Web 解决方案并导入项目
*   为 ASP.Net Web 项目添加内置授权和身份验证的基本知识
*   如何在 ASP.Net MVC 中为控制器搭建脚手架
*   对数据执行 CRUD 操作时，使用 LINQ 和数据库上下文的基本形态

### 结语

本章为你提供了一个很好的概览，并且实际上是检验前六章学习成果的一个检查点。到目前为止，你已经开始真正掌握使用代码优先解决方案来设计和实现健壮系统的方法。

在下一章中，你将学习如何进一步构建数据解决方案，使用诸如存储过程、函数和视图等数据库对象。

