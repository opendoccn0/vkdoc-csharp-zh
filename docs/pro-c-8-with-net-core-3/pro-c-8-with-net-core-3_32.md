# 23. 完成数据访问层

上一章构建了 AutoLot 数据访问层的核心部分——`ApplicationDbContext`、实体和视图模型，以及数据初始化代码。本章首先探讨如何使用 Entity Framework Core 执行创建、读取、更新和删除（CRUD）操作，最后通过创建一组强类型仓储来简化数据访问代码的编写。

## 测试驱动 AutoLot 数据访问层

在探讨 CRUD 操作之前，我们将使用 xUnit（一个单元测试框架）搭建一个集成测试平台。首先添加一个名为`AutoLot.Dal.Tests`的新 xUnit 测试项目。在 Visual Studio 中，此项目类型名为"xUnit Test Project (.NET Core)"。请确保选择 C#版本。在.NET Core 命令行界面（CLI）中，模板名为"xUnit"。如果使用.NET Core CLI，请务必将该项目添加到解决方案中。

注意

单元测试旨在测试单个代码单元。本章中我们将进行的操作在技术上是创建*集成*测试，因为我们正在测试 C#代码*和*EF Core，直至数据库层面。

### 配置项目

将`Microsoft.EntityFrameworkCore.SqlServer`和`Microsoft.Extensions.Configuration.Json` NuGet 包添加到测试项目，并确保所有 NuGet 包都是最新版本。接着，添加对`AutoLot.Models`和`AutoLot.Dal`的项目引用。

然后，在项目中添加一个名为`appsettings.json`的 JSON 文件，并将连接字符串信息添加到该 JSON 文件中（根据需要更新以下列出的连接字符串）：

```
{
"ConnectionStrings": {
"AutoLotFinal": "server=.,5433;Database=AutoLotFinal;User Id=sa;Password=P@ssw0rd;"
}
}
```

使用"ConnectionStrings"元素名称很重要，因为.NET Core 配置系统内置了对它的支持。同时，更新项目文件，使设置文件在每次生成时都复制到输出文件夹。通过在`AutoLot.Dal.Tests.csproj`文件中添加以下`ItemGroup`来实现：

```
<ItemGroup>
  <None Update="appsettings.json">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

### 添加 TestHelper 类

`TestHelper`类将处理应用程序配置以及创建`ApplicationDbContext`的新实例。在项目根目录下添加一个名为`TestHelpers.cs`的新公共静态类。将 using 语句更新为以下内容：

```
using System.IO;
using AutoLot.Dal.EfStructures;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;
using Microsoft.Extensions.Configuration;
```

添加两个公共静态方法，用于创建`IConfiguration`和`ApplicationDbContext`类的实例。将以下代码添加到类中：

```
public static IConfiguration GetConfiguration() =>
new ConfigurationBuilder()
.SetBasePath(Directory.GetCurrentDirectory())
.AddJsonFile("appsettings.json", true, true)
.Build();
public static ApplicationDbContext GetContext(
IConfiguration configuration)
{
var optionsBuilder =
new DbContextOptionsBuilder();
var connectionString = configuration
.GetConnectionString("AutoLotFinal");
optionsBuilder.UseSqlServer(connectionString,
sqlOptions => sqlOptions.EnableRetryOnFailure());
return new ApplicationDbContext(optionsBuilder.Options);
}
```

前面代码块中唯一的新代码是对`EnableRetryOnFailure`的调用（以粗体显示）。这表示选择使用 SQL Server 重试执行策略，该策略会自动重试因暂时性错误而失败的操作。

添加另一个静态方法，该方法将使用与传入的原始上下文相同的连接和事务来创建`ApplicationDbContext`的新实例。这展示了配置派生`DbContext`的另一种机制：

```
public static ApplicationDbContext GetSecondContext(
ApplicationDbContext oldContext,
IDbContextTransaction trans)
{
var optionsBuilder =
new DbContextOptionsBuilder();
optionsBuilder.UseSqlServer(
oldContext.Database.GetDbConnection(),
sqlServerOptions =>
sqlServerOptions.EnableRetryOnFailure());
var context =
new ApplicationDbContext(optionsBuilder.Options);
context.Database.UseTransaction(trans.GetDbTransaction());
return context;
}
```

### 添加 BaseTest 类

现在，在项目中添加一个名为`Base`的新文件夹，并在该文件夹中添加一个名为`BaseTest.cs`的新类文件。将 using 语句更新为以下内容：

```
using System;
using System.Data;
using AutoLot.Dal.EfStructures;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;
using Microsoft.Extensions.Configuration;
```

使该类成为抽象类并实现`IDisposable`。添加两个受保护的只读属性，用于保存`IConfiguration`和`ApplicationDbContext`实例：

```
public abstract class BaseTest : IDisposable
{
protected readonly IConfiguration Configuration;
protected readonly ApplicationDbContext Context;
public virtual void Dispose()
{
}
}
```

xUnit 测试框架提供了一种机制，可以在*每个*测试执行前后运行代码。实现`IDisposable`模式的测试类（称为 Fixtures）会在每个测试运行前执行类构造函数中的代码（本例中为基类构造函数和派生类构造函数），并在每个测试运行后执行`Dispose`方法中的代码（包括派生类和基类）。

添加一个受保护的构造函数。在构造函数中，你将使用`TestHelper`类创建`IConfiguration`和`ApplicationDbContext`的实例：

```
protected BaseTest()
{
Configuration = TestHelpers.GetConfiguration();
Context = TestHelpers.GetContext(Configuration);
}
```

更新`Dispose`方法以释放`ApplicationDbContext`的实例：

```
public void Dispose()
{
Context.Dispose();
}
```



