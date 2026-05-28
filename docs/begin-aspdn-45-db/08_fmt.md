# 八、实体框架数据访问范例

在[第 1 章](01.html)中，向您介绍了现代数据访问范例。为了帮助您记住这些，在应用中设计数据访问层有三个主要策略。

**数据库第一:** 从设计数据库（或使用一个预先存在的数据库作为源）开始，然后使用概念模型生成器工具从数据库创建一个实体容器。实体容器模型将表示关系数据库的各种表和表示关系的关联。然后，您可以查询和操作模型，并让工具在幕后执行 CRUD 操作。如果您的应用有一个可以连接并从中获取信息的现有数据库，那么这种方法就越来越重要。

**Model First:** 您首先使用可用的 Designer 工具设计概念模型，然后您可以从概念模型生成数据库，或者将工具生成的数据上下文映射到预先存在的数据库。

**代码优先:** 这是一种开发人员友好的方法，您用代码创建概念模型，然后使用专有的 API 将模型映射到物理数据库。

ADO.NET 实体框架很好地支持了这些范例，这种强大的支持是实体框架在各种应用中创建健壮的数据访问层时越来越受欢迎的主要原因之一。

在前一章中，我们重点学习了实体框架的细微差别，在很大程度上，您使用了数据库优先的范例。这一章是你先前所学内容的延伸。除此之外，您将了解更多关于其他两个范例：模型优先和代码优先。

具体来说，我们将在本章中讲述以下内容：

*   如何使用模型优先方法进行数据访问编程？
*   如何使用代码优先方法进行数据访问编程？
*   如何使用数据注释执行验证。

尽管你在第 1 章中学习了这些范例，现在你将学习使用实体框架实际实现它们。

![image](img/sq.jpg) **注** 在撰写本文时，实体框架的最新版本是 `EF 5.0`。我们利用 `EF 5.0` 来完成本章的练习。

## 模型优先方法

在前一章中，您学习了如何利用实体框架在您的应用中快速有效地构建数据访问层。在那一章的例子中，您通过从现有的商店数据库生成*实体数据模型（EDM）*来创建它。表*联系人*和*订单*作为实体出现在 `EDM Designer`（`edmx`文件）中。实体关联也是使用表之间的外键关系自动生成的。

如果您正在处理一个已经存在的数据库，并且您只需要围绕它构建一个应用，那么这是一个合理的方法。但是，如果您正在创建一个从应用到数据库的全新堆栈，那么您很可能想要创建一个可视化模型，然后基于该可视化模型创建数据库。

如果能从可视化模型中自动生成数据库岂不是很棒？模型优先的方法可以让你做到这一点。您可以在应用中对数据库进行建模，然后随着应用的增长对模型进行改进。在幕后，`Entity Framework` 将根据 `EDM` 约定将您的模型映射到物理数据库。不精通关系数据库的应用开发人员发现这种方法非常有用。对于从头开始构建的应用以及存储模式，他们通常会采用它。使用 `Entity Framework` 的好处是，它能够使用底层提供者将模型转换为数据库模式，并使用一个脚本生成数据库。让我们尝试使用实体框架模型优先的方法来执行旨在创建应用数据访问层的步骤。

**尝试一下：用实体框架模型优先的范例创建数据驱动的 WEB 应用**

你将使用最新版本的流行开发工具 Visual Studio 来做这个练习。您将学习使用 `EDM Designer` 对我们在本书中讨论过的商店数据库进行建模，然后使用它来创建数据库表和关系。请遵循以下步骤：

1.  打开 Visual Studio 2012，并创建一个 Visual C# ASP.NET MVC 4 Web Application 项目。项目模板向导将显示。选择 *Internet Application* 模板，如图 [8-1](#Fig1) 所示。

    ![9781430243809_Fig08-01.jpg](img/9781430243809_Fig08-01.jpg)

    [图 8-1。](#_Fig1) 创建 ASP.NET MVC 4 Web 应用

    ![image](img/sq.jpg) **注意** 在本练习中，您可以选择任何模板。

2.  将一个 ADO.NET Entity Data Model 作为新项添加到项目中，如图 [8-2](#Fig2) 所示。在 ADO.NET Entity Data Model Wizard 的 Choose Model Contents 步骤中选择 Empty Model。

    ![9781430243809_Fig08-02.jpg](img/9781430243809_Fig08-02.jpg)

    [图 8-2。](#_Fig2) 从实体数据模型向导添加空模型

3.  右键单击 Designer 表面，然后单击 *Add New ![images](img/arrow.jpg) Entity*，如图 [8-3](#Fig3) 所示。

    ![9781430243809_Fig08-03.jpg](img/9781430243809_Fig08-03.jpg)

    [图 8-3。](#_Fig3) 从模型设计器表面添加新实体

4.  在 *Add Entity* 对话框中，将实体名称指定为 `Contact`。在 *Key Property* 部分，选中复选框 *Create key property*，并将 *Property* 命名为 `Id`，如图 [8-4](#Fig4) 所示。单击 *OK* 关闭对话框。

    ![9781430243809_Fig08-04.jpg](img/9781430243809_Fig08-04.jpg)

    [图 8-4。](#_Fig4) 指定实体名称和关键属性

5.  `Contact` 实体模型将在 Designer 表面创建。右键单击 `Contact` 实体模型中的 *Properties* 部分，然后单击 *Add New ![images](img/arrow.jpg) Scalar Property*，如图 [8-5](#Fig5) 所示。将属性名称设置为 `Name`。以类似方式创建 `Email` 和 `State` 属性。

    ![9781430243809_Fig08-05.jpg](img/9781430243809_Fig08-05.jpg)

    [图 8-5。](#_Fig5) 向联系人实体添加新的标量属性

6.  选择 `State` 属性，然后按 F4 显示 *Properties* 窗格。在 *Properties* 窗格中，将 *Max Length* 属性设置为 `2`，*Nullable* 设置为 `True`，如图 [8-6](#Fig6) 所示。这将有效地禁止数据库中的 `State` 字段存储超过两个字符。以类似方式，将 `Email` 属性的 *Max Length* 设置为 `100`，*Nullable* 设置为 `True`。

    ![9781430243809_Fig08-06.jpg](img/9781430243809_Fig08-06.jpg)

    [图 8-6。](#_Fig6) 实体属性约束

7.  重复步骤 5 和 6，创建一个具有两个小数标量属性 `Rate` 和 `Quantity` 的订单实体。

8.  接下来，右键单击 Designer 表面，然后单击 *Add New Association*。在 *Add Association* 对话框中，确保在 `Contact` 和 `Order` 之间建立了 *One-to-Many* 关联，如图 [8-7](#Fig7) 所示。单击 *OK* 关闭对话框。

    ![9781430243809_Fig08-07.jpg](img/9781430243809_Fig08-07.jpg)

```

# 实体框架数据建模

## 模型优先方法

9.  你现在已经成功为`Store`数据库创建了实体数据上下文，如[图 8-8](#Fig8)所示。

    ![9781430243809_Fig08-08.jpg](img/9781430243809_Fig08-08.jpg)

    [图 8-8。](#_Fig8)使用设计器通过模型优先方法创建的实体模型

10. 右键单击设计器界面，然后单击`Validate`。你会注意到有几个警告消息，如图 8-9 所示的`Entity type < type > is not mapped`，显示在`Error List`窗口中。这是由于你尚未将模型映射到物理数据库。

    ![9781430243809_Fig08-09.jpg](img/9781430243809_Fig08-09.jpg)

    [图 8-9。](#_Fig9)验证错误：缺少与物理数据库的映射

11. 再次右键单击设计器界面，然后单击`Generate Database from Model`。在`Generate Database Wizard: Choose Your Data Connection`步骤中，指定到你数据库的连接，如图 8-10 所示。单击`Next`。

    ![9781430243809_Fig08-10.jpg](img/9781430243809_Fig08-10.jpg)

    [图 8-10。](#Fig10)指定用于将模型映射到物理数据库的连接字符串

12. 实体框架将自动生成创建`Store`数据库的脚本。你可以在`Summary and Settings`步骤中查看生成的脚本，如图 8-11 所示。查看完脚本后，单击`Finish`。一个用于生成数据库的脚本将被创建并保存在你的项目中。如果你现在再次运行`Validate`，它将不会出现任何错误。

    ![9781430243809_Fig08-11.jpg](img/9781430243809_Fig08-11.jpg)

    [图 8-11。](#Fig11)实体设计器生成的脚本

13. 你的实体数据上下文现在已经准备好使用模型优先方法进行构建了。

    要在控制器中使用`Store`数据上下文进行CRUD操作，创建一个`StoreContext`类的实例，该实例是在设计器中创建实体和关联时由实体框架生成的。

    Visual Studio 2012提供了一个`Model Explorer`窗格，其中列出了与概念模型和相关物理数据库相关的所有不同工件。你可以创建任意多的概念模型，这也意味着你可以创建EDM的多个版本。

14. 打开`Model Explorer`窗格。你可以右键单击`Diagrams`文件夹，然后单击`Add New Diagram`来创建所需概念模型的不同版本，如图 8-12 所示。

    ![9781430243809_Fig08-12.jpg](img/9781430243809_Fig08-12.jpg)

    [图 8-12。](#Fig12)创建新的实体模型

模型优先的方法为你的开发工作室带来了处理数据模型的可视化协作体验，你不必使用SQL工具或任何第三方设计器来改进你的实体模型。这可能是所有现代数据访问范例中最流行的方法。

## 代码优先方法

想象一个场景，其中多个团队在一个项目上工作，并且他们还没有准备好基础实体模型来在范围迭代中协作和改进。每个团队可能对他们自己的实体有足够的了解，能够构建他们自己的模块。然后，考虑一个单独的团队被委托来设想将在计划中的所有项目中使用的概念数据模型。当然，涉众不希望团队仅仅因为数据模型还没有准备好就无所事事。相反，他们希望看到单个模块的进展。在这种情况下，如果开发人员可以使用代码中创建的实体类作为其模块的数据模型，这将是有益的——只要足以显示从物理存储中访问和操作数据的进度。如果这些类能够在数据团队制作时无缝集成到更大的概念模型中，那就更好了。

实体框架以代码优先的方式支持这种场景。这种方法允许每个开发团队继续利用实体框架，而不必事先投入时间创建概念模型。实体框架允许使用代码优先的方法，围绕代码中可用的所有域类(POCO)创建实体容器。这个实体容器的行为与使用实体框架的数据库优先或模型优先方法完全一样，它可以用于在关系数据库上执行CRUD操作。

![image](img/sq.jpg) **注**。.NET框架领域类通常被称为`POCO`类。POCO代表普通的旧CLR对象。

让我们看看使用代码优先方法创建实体数据上下文所需的步骤。

**试试看**：用实体框架代码优先的范例创建一个数据驱动的ASP.NET MVC 4应用

在本练习中，你将创建熟悉的`Order`和`Contact` POCO类。然后，你将使用POCO类构建`Store`实体数据上下文，以利用实体框架特性将实体映射到物理数据库表，并对它们执行CRUD操作。遵循这些步骤：

1.  使用你之前学习的步骤创建一个ASP.NET MVC 4 Web应用项目。尽管你可以在本练习中使用任何模板，但为了简单起见，我们将在示例中继续使用Internet模板。

2.  使用以下代码片段中列出的属性创建一个`Contact`类：

    ```cs
    namespace CodeFirstEF.Models
    {
        public class Contact
        {
            public int ContactId { get; set; }
            public string Name { get; set; }
            public string Email { get; set; }
            public string State { get; set; }
            public List < Order > Orders { get; set; }
        }
    }
    ```

    注意，`Orders`是一个导航属性，在创建了`Order`实体之后，你必须将它添加到`Contact`实体中。

    ![image](img/sq.jpg) **注意**对于存储库主键的自动映射，你必须为名为`ContactId`的`Contact`类拥有一个`Id`属性。或者，你也可以使用数据注释属性`KeyAttribute`。我们将在“用数据注释进行验证”一节中进一步讨论这一点。

3.  以类似的方式，创建`Order`类。

# Entity Framework 数据上下文配置与初始化

## 定义实体类

```cs
public class Order
{
    public int OrderId { get; set; }
    public int ContactId { get; set; }
    public decimal Rate { get; set; }
    public decimal Quantity { get; set; }
    public Contact Contact { get; set; }
}
```

![image](img/sq.jpg) 注意，`Order`类中的`ContactId`属性将允许实体框架在数据库中形成外键关系。在下一节中，您将了解如何使用数据注释明确指定外键关系。

## 创建数据上下文

创建一个继承`DbContext`（`System.Data.Entity`）的`StoreContext`类，并将`Contact`和`Order`类指定为`DbSet`实例，如下：

```cs
public class StoreContext : DbContext
{
    public StoreContext() : base("name = StoreContext")
    {
    }

    public DbSet<Contact> Contacts { get; set; }
    public DbSet<Order> Orders { get; set; }
}
```

## 配置连接字符串

最后，更新`Web.config`为存储库指定一个连接字符串，您就可以使用实体框架对您的实体类执行CRUD操作了。

```cs
<connectionStrings>
    <add name="StoreContext" connectionString="Data Source = (localdb)\v11.0; Initial Catalog = StoreContext-20120926224002; Integrated Security = True; MultipleActiveResultSets = True; AttachDbFilename = |DataDirectory|StoreContext-20120926224002.mdf"
      providerName="System.Data.SqlClient" />
</connectionStrings>
```

![image](img/sq.jpg) 注意，连接字符串名称必须与数据上下文类的名称相同，除非你在数据上下文类构造函数中特别提到了实例名称。

您已经成功地将实体映射到 SQL Server LocalDB 数据库。在您的控制器类中创建一个`StoreContext`类的实例，并使用它来执行数据访问和操作。接下来，您将学习如何使用 Entity Framework 在您的应用中以编程方式配置物理数据库。

## 数据库初始化器

实体框架提供了`IDatabaseInitializer<TContext>`（其中`TContext`被约束为`DbContext`类型）接口，该接口可用于定制从应用代码初始化数据库的步骤。这对于代码优先的方法非常有用，因为它为您提供了一种随着模型的发展以编程方式更新数据库的方法。已经提供了一些默认的实现，比如`DropCreateDatabaseIfModelChanges`（`System.Data.Entity`），如果实体框架检测到模型变化（数据上下文文件被更新），它将在存储中重新创建数据库。`System.Data.Entity.Database.SetInitializer`方法用于指定数据库初始化规则。

为了在应用启动时设置数据库，您可以执行以下代码来创建数据库，并添加一次性数据或样本数据以供参考：

```cs
protected void Application_Start()
{
    AreaRegistration.RegisterAllAreas();

    FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
    RouteConfig.RegisterRoutes(RouteTable.Routes);
    BundleConfig.RegisterBundles(BundleTable.Bundles);

    Database.SetInitializer(new DropCreateDatabaseIfModelChanges<StoreContext>());
}
```

在这种情况下，代码在`Global.asax`文件下的`Application_Start`方法中。每当应用启动时，实体框架将检查模型变化，并且它将基于新的模型重新创建数据库。

![image](img/sq.jpg) 注意，使用数据库初始化器的时候一定要小心。`DropCreateDatabaseIfModelChanges`类将删除数据库和以前存储的任何现有数据。使用适合您的场景的`IDatabaseInitializer<TContext>`接口创建您自己的初始化器是最理想的。

## 尝试一下：使用添加控制器创建数据上下文类

在 ASP.NET MVC 4 中，还有一种使用 Visual Studio 模板从现有的域实体中快速生成实体容器的方法。

1.  打开您在上一节中创建的 ASP.NET MVC 4 项目。
2.  在*解决方案浏览器*中右键点击*控制器*文件夹，点击*添加![images](img/arrow.jpg)控制器…*。
3.  在*新建控制器*对话框中，指定*控制器名称*为`Contact`，使用实体框架选择具有读/写动作和视图的模板 *MVC 控制器*。
4.  在*模型类别*下拉列表下，选择`Contact`类别。
5.  在*数据上下文类*下，选择第一个选项 *<新建数据上下文>*。将显示*新数据上下文*对话框，数据上下文类名指定为`StoreContext`。
6.  点击 *OK* 返回 *添加控制器* 对话框。*添加控制器* 对话框应显示为 [图 8-13](#Fig13) 所示。

    ![9781430243809_Fig08-13.jpg](img/9781430243809_Fig08-13.jpg)

    [图 8-13。](#_Fig13) 使用添加控制器向导创建数据上下文类

7.  点击*添加*来生成`ContactController`类、关联视图和`StoreContext`数据上下文类。
8.  以类似的方式创建`OrderController`控制器类，只是这次选择`StoreContext`类作为数据上下文选项，它现在在*数据上下文类*下拉列表中可用。

现在，您已经准备好执行数据访问操作，模板使用 ASP.NET MVC 4 和实体框架为您生成从视图到数据访问层的所有代码。

前面的方法使用实体框架中的默认约定。接下来，我们将讨论如何使用 Entity Framework 中的数据注释和 Fluent API 特性来覆盖代码优先的默认约定。

## 使用 Fluent API 定制映射

在使用 Entity Framework 的真实的、数据驱动的应用开发场景中，您很可能会处理复杂的实体和关系。默认约定几乎不可能将这种关系映射到物理数据库。

Entity Framework 允许你使用`ModelBuilder`类和它公开的一些方法覆盖代码中的默认映射，这些方法统称为 *Fluent API*。因此，`ModelBuilder`类支持几个强大的功能，用于在映射到物理数据库时操作默认的实体框架数据上下文行为。然而，我们将在本节中讨论关系映射覆盖。

用于创建实体容器的`DbContext`（`System.Data.Entity`）类有一个`OnModelCreating`方法，可以在数据上下文类的实现中被覆盖（在我们的例子中是`StoreContext`）。`OnModelCreating`方法接收一个被称为`DbModelBuilder`的`ModelBuilder`类的派生版本，作为公开方法的参数，以指定与物理数据库的关系映射。

继续讨论`Store`数据上下文，假设您希望以不同的方式命名`Order`类中的`ContactId`属性，并且仍然用这个重命名的属性维护数据库中的外键关系。默认约定无法解决这个问题，您需要使用Fluent API语法在`Store`数据库中明确指定`Orders`和`Contacts`表之间的外键关系，如下所示。（假设您想将属性命名为`PersonId`。）

```cs
protected override void OnModelCreating(DbModelBuilder modelBuilder)
{
    modelBuilder.Entity<Order>()
        .HasRequired<Contact>(order => order.Contact)
        .WithMany(order => order.Orders)
        .HasForeignKey(contact => contact.PersonId);
}
```

如代码所示，您需要结合使用三个Fluent API方法来覆盖数据库中的外键关系。`HasRequired`方法指定一个导航引用，后跟代表关系类型的`WithMany`，然后`HasForeignKey`随后指定相关实体中要用作外键引用的属性。当您再次运行应用时，`DropCreateDatabaseIfModelChanges`将被触发，您会注意到外键约束现在被设置在了`PersonId`列上。这是一个过于简化的示例，旨在让您对Fluent API的功能有所了解。你可以在下面的MSDN文章中进一步探索：`http://msdn.microsoft.com/en-US/data/jj591620`。

![image](img/sq.jpg)
**注意**
数据注释是Fluent API的替代，遵循属性驱动模型覆盖默认映射行为。如果您只是用`ForeignKey(System.ComponentModel.DataAnnotations.Schema)`数据注释属性修饰了`PersonId`属性，那么前面的例子会更容易实现。然而，这个例子展示了如何使用Fluent API为您带来好处。在某些复杂的映射场景中可能无法使用数据注释，您可能需要使用Fluent API。这两种方法都为您提供了您喜欢的编程范例的选择。就数据注释而言，我们将在“用数据注释进行验证”一节中进一步探讨它们。

## 代码优先迁移

实体框架的代码优先方法有一个非常重要的特性，叫做*迁移*。随着模型的发展，迁移允许您维护变更的历史，并且允许将它们应用到您的数据库中。它还允许添加*种子数据*进行初始化。

要启用迁移，您可以在Visual Studio 2012实例中的*工具![images](img/arrow.jpg)库包管理器*下的*包管理器控制台*上运行命令`Enable-Migrations`。一旦启用了迁移，就会在您的项目中创建一个名为`migrations`的文件夹，其中包含两个文件：一个用于定义迁移设置的`Configurations`类文件和一个用于表示所做更改的`<timestamp>_InitialCreate`类文件。您可以使用`Add-Migration`命令，让实体框架代码优先迁移在模型发生变化时，根据默认约定最好地支持迁移。您可以修改生成的脚手架模板，以进行适当的更改。

这个主题需要进一步的研究，我们将在第12章中探讨构建数据驱动网站的策略和最佳实践时详细讨论。

## 首先从数据库逆向工程代码

如果您采用了代码优先的方法（考虑到其灵活性，这是很有可能的），并且您想在现有的数据库上使用它，那么可以使用*实体框架工具*从物理数据库中自动生成POCO类和数据上下文。目前在其Beta 2版本中，实体框架Power Tools包括一个逆向工程特性，如图[图8-14](#Fig14)所示，它可以用来从物理数据库中生成你的代码优先类。

![9781430243809_Fig08-14.jpg](img/9781430243809_Fig08-14.jpg)
[图8-14。](#_Fig14)先逆向工程代码

你可以从这个网站下载并安装电动工具：`http://visualstudiogallery.msdn.microsoft.com/72a60b14-1581-4b9b-89f2-846072eff19d`。

![image](img/sq.jpg)
**注意**
Power Tools还允许您使用T4定制逆向工程模板，这让您可以控制生成POCO类的方式，并遵循您的命名约定。

## 用数据注释进行验证

如果你喜欢属性驱动编程，你会喜欢*数据注释*对实体框架POCO类所做的事情。数据注释是Entity Framework的一个特性，它允许您清晰地定义验证规则和其他几个规则，以覆盖默认的Entity Framework代码优先约定。

数据注释是使用流畅API约定的替代方法。Fluent API在重写代码优先约定方面提供了更好的控制；然而，数据注释可读性更好，并且减少了重写约定的代码量。在上一节中，您看到了如何在使用Fluent API创建外键关系时覆盖默认的代码优先约定。在数据注释风格中，这可以简单地通过使用`ForeignKey`属性作为`[ForeignKey("PersonID")]`来实现。但是，数据注释不能用于需要在实体之间建立复杂关系的场景，您必须使用Fluent API。

使用数据注释的一个自然扩展是用于验证。在这一节中，我们将重点关注数据验证规则。

实体框架数据注释属性在实体框架5的名称空间`System.ComponentModel.DataAnnotations`下可用。此名称空间下有许多可用的验证属性，可用于在模型POCO类属性中实现约束，以维护数据库中的数据完整性和一致性。例如，下面的代码使用`EmailAddress`属性指定`Email`属性必须接收符合电子邮件地址格式规范的数据。

```cs
public class Contact
{
    public int ContactId { get; set; }
    public string Name { get; set; }
    [EmailAddress]
    public string Email { get; set; }
    [MaxLength(2, ErrorMessage = "Max allowed length is 2 characters")]
    public string State { get; set; }
    public List<Order> Orders { get; set; }
}
```

注意，在`State`属性上还设置了一个`MaxLength`数据注释属性，如果输入了两个以上的字符，就会显示指定的错误消息。如果您现在运行代码优先应用，并试图在不遵循电子邮件地址格式的*创建联系人*表单中输入一个电子邮件地址值，将显示一个验证错误，并阻止您提交表单，如图[图8-15](#Fig15)所示。

![9781430243809_Fig08-15.jpg](img/9781430243809_Fig08-15.jpg)
[图8-15。](#_Fig15)数据标注电子邮件地址验证

![image](img/sq.jpg)
**注意**
在`System.ComponentModel.DataAnnotations.Schema`名称空间下还有一组特殊属性。因此，如果您以前在Entity Framework 4中工作过，那么您应该在该名称空间下查找属性，例如`ForeignKey`、`Table`等等。

虽然验证错误是在执行`DbContext SaveChanges`方法时触发的，但是您可以通过显式调用由您的数据上下文类公开的`GetValidationErrors`方法来获得验证错误。

## 摘要

本章主要是作为上一章的延伸，在上一章中，你学习了如何有效地使用实体框架。在这一章中，重点是探索实体框架流行的两个最重要的数据访问范例，即模型优先和代码优先。您了解了使用实体框架、模型优先和代码优先范例创建数据驱动的ASP.NET MVC 4 Web应用所需的步骤。您还了解了如何使用实体框架数据注释框架在模型中轻松实现验证。

在下一章中，您将学习如何使用开放数据协议（OData）规范来公开您的数据，以便使用RESTful HTTP服务进行访问和操作。