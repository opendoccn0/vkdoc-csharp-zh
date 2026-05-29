# 试驾 AutoLotDAL 第二版

现在你已经完成了数据访问层，是时候回到 `AutoLotTestDrive` 项目并编写更多代码了。

## 打印库存记录

将以下代码添加到 `Program.cs` 的 `Main()` 函数中：

```csharp
Console.WriteLine("***** 使用仓库 *****\n");
using (var repo = new InventoryRepo())
{
    foreach (Inventory c in repo.GetAll())
    {
        Console.WriteLine(c);
    }
}
```

你将看到按 `PetName` 排序的汽车列表。

## 添加库存记录

添加新记录展示了使用仓库调用 EF 的简便性。添加一个新方法，创建一个新的 `Inventory` 记录，并在仓库上调用 `Add()`。

```csharp
private static void AddNewRecord(Inventory car)
{
    // 向 AutoLot 数据库的 Inventory 表添加记录。
    using (var repo = new InventoryRepo())
    {
        repo.Add(car);
    }
}
```

## 编辑记录

保存对记录的更改同样简单。获取一个 `Inventory` 对象，进行一些更改，然后在 `InventoryRepo` 类上调用 `Save()`。代码如下所示：

```csharp
private static void UpdateRecord(int carId)
{
    using (var repo = new InventoryRepo())
    {
        // 获取车辆，修改它，保存！
        var carToUpdate = repo.GetOne(carId);
        if (carToUpdate == null) return;
        carToUpdate.Color = "Blue";
        repo.Save(carToUpdate);
    }
}
```

## 删除记录

删除记录可以通过实体或实体的键属性来完成，在本例中为 `Id` 和 `Timestamp`。并发问题将在稍后介绍；目前只需理解 `Timestamp` 是唯一标识记录所必需的。

```csharp
private static void RemoveRecordByCar(Inventory carToDelete)
{
    using (var repo = new InventoryRepo())
    {
        repo.Delete(carToDelete);
    }
}

private static void RemoveRecordById(int carId, byte[] timeStamp)
{
    using (var repo = new InventoryRepo())
    {
        repo.Delete(carId, timeStamp);
    }
}
```

## 并发

多用户应用程序中的一个常见问题是并发问题。除非你在编程时考虑到并发，否则如果两个用户更新同一条记录，最后更新的用户将获胜。这对你的应用程序来说可能完全没问题，但如果不是这样，EF 和 SQL Server 提供了一种方便的机制来检查并发冲突。

`Timestamp` 数据注释会触发 SQL Server 创建一个 `RowVersion` 列。该列的值由 SQL Server 维护，并在添加或更新记录时更新。它还会改变 EF 构建和运行从数据库更新或删除数据的查询的方式。例如，删除调用不再仅仅查找主键，还会在 `where` 子句中包含 `Timestamp` 字段。例如，如果删除一条 `Inventory` 记录，生成的 SQL 会更新为如下所示：

```sql
Execute NonQuery "DELETE [dbo].[Inventory] WHERE (([CarId] = @0) AND ([Timestamp] = @1))"
```

如果两个用户检索同一条记录，更新该记录，然后尝试保存，第一个用户将成功更新，因为其对象中的 `Timestamp` 与记录的 `Rowversion` 匹配（假设该记录没有发生其他操作）。当第二个用户尝试保存记录时，什么也不会发生，因为 `where` 子句无法定位到记录。这会触发 `DbUpdateConcurrencyException`，因为 `DbChangetracker` 中要修改（或删除）的记录数（在本例中为一条记录）与实际影响的记录数（在本例中为零）不匹配。

`DbUpdateConcurrencyException` 公开了一个 `Entries` 集合，其中包含所有处理失败的实体。每个条目都公开了原始属性、当前属性以及（通过数据库调用）当前数据库属性。以下代码演示了这一点。两个 `InventoryRepo` 实例确保会引发并发异常。

```csharp
private static void TestConcurrency()
{
    var repo1 = new InventoryRepo();
    //使用第二个仓库确保使用不同的上下文
    var repo2 = new InventoryRepo();
    var car1 = repo1.GetOne(1);
    var car2 = repo2.GetOne(1);
    car1.PetName = "NewName";
    repo1.Save(car1);
    car2.PetName = "OtherName";
    try
    {
        repo2.Save(car2);
    }
    catch (DbUpdateConcurrencyException ex)
    {
        var entry = ex.Entries.Single();
        var currentValues = entry.CurrentValues;
        var originalValues = entry.OriginalValues;
        var dbValues = entry.GetDatabaseValues();
        Console.WriteLine(" ******** 并发 ************");
        Console.WriteLine("类型\tPetName");
        Console.WriteLine($"当前:\t{currentValues[nameof(Inventory.PetName)]}");
        Console.WriteLine($"原始:\t{originalValues[nameof(Inventory.PetName)]}");
        Console.WriteLine($"数据库:\t{dbValues[nameof(Inventory.PetName)]}");
    }
}
```

```
***** 并发 *****
类型:         PetName
当前:      OtherName
原始:         Zippy
数据库:           NewName
```

如何处理这些信息取决于你的应用程序需求。EF 和 SQL Server 提供了检测并发冲突所需的工具。

## 拦截

本章关于 EF 的最后一个主题是拦截。正如你在前面的示例中所看到的，数据从数据存储移动到对象模型，反之亦然，幕后发生了许多“魔法”。拦截是在过程的不同阶段运行代码的过程。

### IDbCommandInterceptor 接口

这一切都始于 `IDbCommandInterceptor` 接口，如下所示：

## IDbCommandInterceptor 接口

```csharp
public interface IDbCommandInterceptor : IDbInterceptor
{
    void NonQueryExecuted(DbCommand command, DbCommandInterceptionContext interceptionContext);
    void NonQueryExecuting(DbCommand command, DbCommandInterceptionContext interceptionContext);
    void ReaderExecuted(DbCommand command,
        DbCommandInterceptionContext interceptionContext);
    void ReaderExecuting(DbCommand command,
        DbCommandInterceptionContext interceptionContext);
    void ScalarExecuted(DbCommand command, DbCommandInterceptionContext interceptionContext);
    void ScalarExecuting(DbCommand command, DbCommandInterceptionContext interceptionContext);
}
```

正如你可能从名称中推断出的那样，此接口包含 EF 在特定事件之前和之后调用的方法。例如，`ReaderExecuting()` 方法恰好在执行读取器之前调用，而 `ReaderExecuted()` 恰好在执行读取器之后调用。在此示例中，你只需在每个方法中写入控制台。在生产系统中，逻辑将更适合你的需求。

## 向 AutoLotDAL 添加拦截

向 AutoLotDAL 项目添加一个名为 `Interception` 的新文件夹，并向该文件夹添加一个名为 `ConsoleWriterInterceptor` 的新类。将类设为 public，添加 `System.Data.Entity.Infrastructure.Interception` 作为 `using` 语句，并继承自 `IDbCommandInterceptor`。实现缺失的成员后，你的代码应如下所示：

```csharp
public class ConsoleWriterInterceptor : IDbCommandInterceptor
{
    public void NonQueryExecuting(DbCommand command,
        DbCommandInterceptionContext interceptionContext)
    {
    }
    public void NonQueryExecuted(DbCommand command,
        DbCommandInterceptionContext interceptionContext)
    {
    }
    public void ReaderExecuting(DbCommand command,
        DbCommandInterceptionContext interceptionContext)
    {
    }
    public void ReaderExecuted(DbCommand command,
        DbCommandInterceptionContext interceptionContext)
    {
    }
    public void ScalarExecuting(DbCommand command,
        DbCommandInterceptionContext interceptionContext)
    {
    }
    public void ScalarExecuted(DbCommand command,
        DbCommandInterceptionContext interceptionContext)
    {
    }
}
```

为了保持示例简单，你只需将调用是否为异步以及命令的文本写入控制台。添加 `using for static System.Console`，并添加一个名为 `WriteInfo()` 的私有方法，该方法接受一个 `bool` 和一个 `string`。代码如下所示：

```csharp
private void WriteInfo(bool isAsync, string commandText)
{
    WriteLine($"IsAsync: {isAsync}, Command Text: {commandText}");
}
```

在接口的每个方法中，添加对 `WriteInfo()` 方法的调用，如下所示：

```csharp
WriteInfo(interceptionContext.IsAsync,command.CommandText);
```

## 注册拦截器

拦截器可以通过代码或在应用程序配置文件中注册。通过代码注册可以将它们与配置文件的更改隔离开来，从而确保它们始终被注册。如果你需要更大的灵活性，配置文件可能是更好的选择。在此示例中，你将通过代码注册拦截器。

打开 `AutoLotEntities.cs` 类并添加以下 `using` 语句：

```csharp
using System.Data.Entity.Infrastructure.Interception;
```

接下来，在构造函数中添加以下代码行：

```csharp
DbInterception.Add(new ConsoleWriterInterceptor());
```

执行本章前面介绍的一个测试方法，你将看到记录器写入控制台的额外输出。这是一个简单的示例，但说明了拦截器类的功能。

> **注意**

`DbCommandInterceptionContext<T>` 包含的内容远不止你在此处探索到的。请查阅 .NET Framework 4.7 SDK 文档以获取更多信息。

## 添加 `DatabaseLogger` 拦截器

EF 现在附带了一个内置的日志记录拦截器，如果你只想进行简单的日志记录。要添加此功能，请先打开 `AutoLotEntities.cs` 类并注释掉你的控制台记录器。添加一个类型为 `DatabaseLogger`（位于 `System.Data.Entity.Infrastructure.Interception` 命名空间）的静态只读成员。构造函数接受两个参数：第一个是日志文件的文件名，第二个是可选的，指示是否应追加日志（默认为 `false`）。在构造函数中，调用拦截器上的 `StartLogging()` 并将该实例添加到拦截器列表中。更新后的代码如下所示：

```csharp
static readonly DatabaseLogger DatabaseLogger =
new DatabaseLogger("sqllog.txt", true);
public AutoLotEntities() : base("name=AutoLotConnection")
{
//DbInterception.Add(new ConsoleWriterInterceptor());
DatabaseLogger.StartLogging();
DbInterception.Add(DatabaseLogger);
}
```

最后一个更改是利用 `DbContext` 对 `IDisposable` 模式的实现来停止日志记录并移除拦截器。代码如下所示：

```csharp
protected override void Dispose(bool disposing)
{
DbInterception.Remove(DatabaseLogger);
DatabaseLogger.StopLogging();
base.Dispose(disposing);
}
```

## `ObjectMaterialized` 和 `SavingChanges` 事件

创建自定义拦截器可以提供大量功能，但也可能涉及大量工作。两个最常见的场景由 `ObjectContext` 类上的两个事件处理：`ObjectMaterialized` 和 `SavingChanges`。`ObjectMaterialized` 事件在对象从数据存储中重构后、实例返回给调用代码之前触发；`SavingChanges` 事件在对象数据即将传播到数据存储时、在上下文上调用 `SaveChanges()` 方法之后触发。

## 访问对象上下文

# `DbContext` 与 `ObjectContext`

`DbContext` 不直接公开 `Object` 上下文，但它实现了 `IObjectContextAdapter` 接口，该接口允许访问 `ObjectContext`。要获取 `ObjectContext`，你需要将 `AutoLotEntities` 转换为 `IObjectContextAdapter`。将 `using` 语句更新为以下内容：

```csharp
using System;
using System.Data.Entity;
using System.Data.Entity.Core.Objects;
using System.Data.Entity.Infrastructure;
using System.Data.Entity.Infrastructure.Interception;
using AutoLotDAL.Interception;
using AutoLotDAL.Models;
```

接下来，更新构造函数并添加两个事件处理程序，如下所示：

```csharp
public AutoLotEntities(): base("name=AutoLotConnection")
{
//Interceptor code
var context = (this as IObjectContextAdapter).ObjectContext;
context.ObjectMaterialized += OnObjectMaterialized;
context.SavingChanges += OnSavingChanges;
}
private void OnSavingChanges(object sender, EventArgs eventArgs)
{
}
private void OnObjectMaterialized(object sender,
System.Data.Entity.Core.Objects.ObjectMaterializedEventArgs e)
{
}
```

### `ObjectMaterialized`

`ObjectMaterialized` 事件的参数提供了对正在重构的实体的访问。此事件在 EF 填充模型属性之后、上下文将其提供给调用代码之前立即触发。虽然本章不会使用此事件，但在使用 WPF 时它非常有用，你将在第 28 章中看到。

### `SavingChanges`

如前所述，`SavingChanges` 事件在调用 `SaveChanges()` 方法（在 `DbContext` 上）之后、数据库更新之前触发。通过访问传入事件处理程序的 `ObjectContext`，可以通过 `DbContext` 上的 `ObjectStateEntry` 属性访问事务中的所有实体。表 22-6 显示了一些关键属性。

**表 22-6.** `ObjectStateEntry` 的关键成员

| `DbContext` 的成员 | 含义 |
| :--- | :--- |
| `CurrentValues` | 实体属性的当前值 |
| `OriginalValues` | 实体属性的原始值 |
| `Entity` | `ObjectStateEntry` 对象所代表的实体 |
| `State` | 实体的当前状态（例如，`Modified`、`Added`、`Deleted`） |

`ObjectStateEntry` 还公开了一组可用于实体的方法。其中一些列在表 22-7 中。

**表 22-7.** `ObjectStateEntry` 的关键方法

| `DbContext` 的成员 | 含义 |
| :--- | :--- |
| `AcceptChanges` | 接受当前值作为原始值 |
| `ApplyCurrentValues` | 将当前值设置为与提供的对象匹配 |
| `ApplyOriginalValues` | 将原始值设置为与提供的对象匹配 |
| `ChangeState` | 更新实体的状态 |
| `GetModifiedProperties` | 返回所有已更改属性的名称 |
| `IsPropertyChanges` | 检查特定属性是否更改 |
| `RejectPropertyChanges` | 实体的当前状态（例如，`Modified`、`Added`、`Deleted`） |

这允许你编写代码来拒绝对车辆颜色的任何更改，如果颜色是红色，如下所示：

```csharp
private void OnSavingChanges(object sender, EventArgs eventArgs)
{
//Sender is of type ObjectContext.  Can get current and original values, and
//cancel/modify the save operation as desired.
var context = sender as ObjectContext;
if (context == null) return;
foreach (ObjectStateEntry item in
context.ObjectStateManager.GetObjectStateEntries(
EntityState.Modified | EntityState.Added))
{
//Do something important here
if ((item.Entity as Inventory)!=null)
{
var entity = (Inventory) item.Entity;
if (entity.Color == "Red")
{
item.RejectPropertyChanges(nameof(entity.Color));
}
}
}
}
```

## 将模型与数据访问层分离

目前，数据访问层都在一个项目中，所有 EF 代码和模型都组合在一起。虽然这对于许多应用程序来说已经足够，但有时（正如你将在第 28 章的 WPF MVVM 以及第 29 章到第 30 章的 ASP.NET 中看到的），最好将模型与 EF 代码分开。

幸运的是，这非常简单。向你的解决方案添加一个名为 `AutoLotDAL.Models` 的新类库项目，并删除生成的 `Class1.cs` 类。添加对 `System.ComponentModel.DataAnnotations` 的引用，然后使用 NuGet 包管理器将 `EntityFramework` 添加到项目中。将 `AutoLotDAL` 项目的 `Models` 目录中的所有文件和文件夹移动到新项目中，并调整命名空间。添加从 `AutoLotDAL` 到 `AutoLotDAL.Models` 的引用，并添加从 `AutoLotTestDrive` 到 `AutoLotDAL.Models` 的引用。

### 源代码

你可以在第 `22` 章的子目录中找到更新的 `AutoLotDAL` 示例。

## 部署到 SQL Server Express

SQL Server 的 `LocalDb` 非常适合开发和本地测试，但有时你需要将数据库移动到另一个实例。在此示例中，你将把数据库部署到 SQL Server Express，这对于开发很有用，但也可以由多人使用，并支持本地服务（如 IIS 和 WCF）。有两种简单的方法可以做到这一点，接下来你将探索这两种方法。

> **注意**
> 如果你尚未安装 SQL Server Express 2016，可以从以下位置下载安装程序：[`​www.​microsoft.​com/​en-us/​sql-server/​sql-server-editions-express`](https://www.microsoft.com/en-us/sql-server/sql-server-editions-express)。

### 使用迁移部署到 SQL Server Express

一旦你的数据库准备好部署到另一个 SQL Server 实例，第一个机制（如果你能访问目标实例）就简单到只需更改连接字符串并执行 `update-database`！打开 `AutoLotDAL` 中的 `App.config` 文件，并将连接字符串更新为指向 SQL Server Express。具体的字符串取决于你安装 SQL Server Express 的方式，但大致应如下所示：

当你运行 `update-database` 时，会看到更新正在应用。

你也可以在 `update-database` 命令中指定不同的连接字符串。无需更改 `App.config` 文件中的连接字符串，你可以在包管理器控制台中运行以下命令：

# Update-Database 命令与迁移脚本

```
Update-Database -ProjectName AutolotDAL -ConnectionString "data source=.\SQLEXPRESS2016;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" -ConnectionProviderName "System.Data.SqlClient"
```

**注意**

`update-database` 还有许多其他可用选项。要获取它们的完整列表（以及任何其他 EF 命令），请使用 `get-help update-database`。

## 创建迁移脚本

更改连接字符串固然简单，但如果你无法访问数据库，所有操作都必须通过 DBA 进行，那该怎么办？EF 也为你考虑到了这一点。`update-database` 命令还可以创建一个 SQL 脚本来为你完成所有更改。添加 `-script` 参数将检查目标数据库，并为所有尚未应用的迁移创建一个脚本。在包管理器控制台中输入以下命令（注意，我更改了目录名称，以便生成一个文件）：

```
Update-Database -ProjectName AutolotDAL -ConnectionString "data source=.\SQLEXPRESS2016;initial catalog=AutoLot2;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" -ConnectionProviderName "System.Data.SqlClient" -script
```

这将创建一个脚本，你可以将其发送给 DBA 来为你执行。一个缺点是，当你像这样创建脚本时，`Configuration` 类的 `Seed()` 方法不会被执行，也不会包含在 SQL 脚本中。你将需要以其他方式为数据库填充初始数据。

### 总结

在过去的两个章节中，你学习了如何使用 ADO.NET 进行数据操作，特别是连接层和实体框架。实体框架（以及其他 ORM）有助于加快项目上市速度，但理解 ADO.NET 的内部工作原理仍然至关重要。可以肯定的是，你只是触及了 ADO.NET 技术集中所有主题的表面。要更深入地研究本书中介绍的任何主题（以及检查许多相关项目），我建议查阅 .NET Framework 4.7 SDK 文档。

本章通过研究实体框架的角色，结束了你对使用 ADO.NET 进行数据库编程的正式探索。EF 允许你针对一个与业务领域紧密映射的概念模型进行编程。虽然你可以以任何方式重塑实体，但 EF 运行时会确保更改后的数据映射到正确的物理表数据。

在此过程中，你了解了数据注解，这是描述领域模型与数据库模型之间映射的一种方式。你学习了 EF 如何处理事务；创建、保存和删除数据；以及实体状态如何适配。

然后，你使用数据库迁移来保持模型更改与数据库同步，检查了并发错误，并添加了日志记录和拦截。

# 23. 介绍 Windows Communication Foundation

Windows Communication Foundation (WCF) 是专门为构建分布式系统而设计的 API 的名称。与你过去可能使用过的其他特定分布式 API（例如 DCOM、.NET 远程处理、XML Web 服务、消息队列）不同，WCF 提供了一个单一、统一且可扩展的编程对象模型，你可以使用它与许多以前不同的分布式技术进行交互。

本章首先阐述 WCF 的必要性，并审视它旨在解决的问题。在了解了 WCF 提供的服务之后，你将把注意力转向检查代表此编程模型的关键 .NET 程序集、命名空间和类型。在本章的剩余部分，你将使用各种 WCF 开发工具构建几个 WCF 服务、主机和客户端。

**注意**

在本章中，你将编写需要以管理员权限启动 Visual Studio 的代码（此外，你必须拥有管理员权限）。要以正确的管理员权限启动 Visual Studio，请右键单击 Visual Studio 图标并选择“以管理员身份运行”。

## 选择分布式 API

历史上，Windows 操作系统提供了许多用于构建分布式系统的 API。虽然确实大多数人认为分布式系统至少涉及两台联网计算机，但这个术语在更广泛的意义上可以指需要交换数据的两个可执行文件，即使它们碰巧运行在同一台物理机器上。根据这个定义，为当前编程任务选择分布式 API 通常需要问以下关键问题：

这个系统将仅在内部使用，还是外部用户也需要访问应用程序的功能？

如果你为内部使用构建分布式系统，你更有机会确保每台连接的计算机都运行相同的操作系统并使用相同的编程框架（例如 .NET、COM 或 Java 平台）。运行内部系统还意味着你可以利用现有的安全系统进行身份验证、授权等。在这种情况下，为了性能，你可能愿意选择某个特定的、会将你绑定到特定操作系统/编程框架的分布式 API。

相比之下，如果你构建一个必须由外部用户从外部访问的系统，你将面临另一整套问题。首先，你很可能无法规定外部用户可以使用哪些操作系统、可以使用哪些编程框架，或者他们如何配置安全设置。

其次，如果你恰好在一家使用多种操作系统和编程技术的大型公司或大学工作，内部应用程序会突然面临与面向外部的应用程序相同的挑战。在这两种情况下，你需要将自己限制在更灵活的分布式 API 上，以确保应用程序的最大覆盖范围。

根据你对这个关键分布式计算问题的回答，接下来的任务是精确确定要使用哪个 API（或一组 API）。本章介绍 WCF。另一个流行的选择是 ASP.NET Web API（在第 27 章中介绍）。

**注意**

WCF（及其包含的技术）与构建基于 HTML 的网站无关。虽然 Web 应用程序确实可以被认为是分布式的，因为通常涉及两台机器进行数据交换，但 WCF 是关于在机器之间建立连接以共享远程组件的功能——而不是在 Web 浏览器中显示 HTML。第 28 章将介绍如何使用 .NET 平台构建网站。

## WCF 的作用