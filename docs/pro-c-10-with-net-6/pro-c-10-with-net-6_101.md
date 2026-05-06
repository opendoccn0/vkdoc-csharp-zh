# 测试驱动 AutoLot

本章将使用两种类型的测试。无参数测试方法称为 *facts*（使用 `Fact` 属性）。带参数的测试称为 *theories*（使用 `Theory` 属性）。`Theory` 测试会多次运行测试方法，每次传入不同的值。为了演示这些测试类型，在 `AutoLot.Dal.Tests` 项目中创建一个名为 `SampleTests.cs` 的新类，并将代码更新如下：

```
namespace AutoLot.Dal.Tests;

public class SampleTests
{
    //tests go here
}
```

## Fact 测试方法

第一个要创建的是 `Fact` 测试。在 `Fact` 测试中，所有值都包含在测试方法内。以下（简单的）示例测试 `3+2=5`：

```
[Fact]
public void SimpleFactTest()
{
    Assert.Equal(5,3+2);
}
```

有多种 `Assert` 类型可用。在此示例中，测试断言实际结果（`3+2`）等于预期结果（`5`）。

## Theory 测试方法

使用 `Theory` 类型测试时，测试的值会传入测试方法。前面的测试只测试了一个用例 `3+2`。`Theory` 允许测试多个用例，而无需重复编写测试代码。这些值可以来自 `InlineData` 属性、方法或类。出于我们的目的，我们只使用 `InlineData` 属性。创建以下测试，为测试提供不同的加数和预期结果：

```
[Theory]
[InlineData(3,2,5)]
[InlineData(1,-1,0)]
public void SimpleTheoryTest(int addend1, int addend2, int expectedResult)
{
    Assert.Equal(expectedResult,addend1+addend2);
}
```

**注意**：本章将会有许多 `Fact` 和 `Theory` 测试的示例，以及 `xUnit` 测试框架的更多功能。有关 `xUnit` 测试框架的更多信息，请查阅位于 [`xunit.net/`](https://xunit.net/) 的文档。

## 执行测试

虽然 `xUnit` 测试可以从命令行执行（使用 `dotnet test`），但（在我看来）使用 Visual Studio 执行测试是更好的开发体验。从“测试”菜单启动“测试资源管理器”，即可运行和调试全部或选定的测试。

## 配置项目和 DbContext 实例

为了在运行时获取连接字符串，我们将使用 .NET Core 的配置功能，通过 JSON 文件实现。向项目添加一个名为 `appsettings.testing.json` 的 JSON 文件，并按以下格式将连接字符串信息添加到文件中（根据需要更新你的连接字符串）：

```
{
  "ConnectionStrings": {
    "AutoLot": "server=.,5433;Database=AutoLot;User Id=sa;Password=P@ssw0rd;"
  }
}
```

更新项目文件，使设置文件在每次构建时都复制到输出文件夹。通过在 `AutoLot.Dal.Tests.csproj` 文件中添加以下 `ItemGroup` 来实现：

```
<ItemGroup>
  <None Update="appsettings.testing.json">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

## 创建集成测试辅助类

`TestHelpers` 类将处理应用程序配置以及创建 `ApplicationDbContext` 的新实例。在项目根目录下添加一个名为 `TestHelpers.cs` 的新公共静态类：

```
namespace AutoLot.Dal.Tests;

public static class TestHelpers
{
    //helper code goes here
}
```

添加一个公共静态方法，使用 `appsettings.testing.json` 文件创建 `IConfiguration` 接口的实例。将以下代码添加到类中：

```
public static IConfiguration GetConfiguration() =>
    new ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("appsettings.testing.json", true, true)
        .Build();
```

**注意**：程序集的配置在第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章中介绍。

添加另一个公共静态方法，使用 `IConfiguration` 实例创建 `ApplicationDbContext` 类的实例。将以下代码添加到类中：



```csharp
public static ApplicationDbContext GetContext(IConfiguration configuration)
{
    var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>();
    var connectionString = configuration.GetConnectionString("AutoLot");
    optionsBuilder.UseSqlServer(connectionString);
    return new ApplicationDbContext(optionsBuilder.Options);
}
```

添加另一个静态方法，用于创建 `ApplicationDbContext` 的新实例。这演示了如何通过现有实例创建 `ApplicationDbContext` 类的实例，以共享连接和事务。

```csharp
public static ApplicationDbContext GetSecondContext(
    ApplicationDbContext oldContext,
    IDbContextTransaction trans)
{
    var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>();
    optionsBuilder.UseSqlServer(oldContext.Database.GetDbConnection());
    var context = new ApplicationDbContext(optionsBuilder.Options);
    context.Database.UseTransaction(trans.GetDbTransaction());
    return context;
}
```

## 添加 `BaseTest` 类

`BaseTest` 类负责处理本章测试的基础设施。在测试项目中新建一个名为 `Base` 的文件夹，并在该文件夹中添加一个名为 `BaseTest.cs` 的新类文件。将该类设为抽象类并实现 `IDisposable` 接口。添加两个受保护的只读属性，分别用于保存 `IConfiguration` 和 `ApplicationDbContext` 实例，并在虚拟的 `Dispose()` 方法中释放 `ApplicationDbContext` 实例。

```csharp
namespace AutoLot.Dal.Tests.Base;

public abstract class BaseTest : IDisposable
{
    protected readonly IConfiguration Configuration;
    protected readonly ApplicationDbContext Context;

    public virtual void Dispose()
    {
        Context.Dispose();
    }
}
```

xUnit 测试框架提供了一种机制，可以在*每个*测试执行前后运行代码。实现了 `IDisposable` 接口的测试类（称为*夹具*）会在每次测试运行前，按继承链顺序执行类构造函数中的代码。这通常被称为*测试设置*。每次测试执行后，会按继承链顺序执行 `Dispose` 方法中的代码。这被称为*测试清理*。

添加一个受保护的构造函数，用于创建 `IConfiguration` 实例并将其赋值给受保护的类变量。使用该配置通过 `TestHelper` 类创建 `ApplicationDbContext` 实例，并将其也赋值给受保护的类变量。

```csharp
protected BaseTest()
{
    Configuration = TestHelpers.GetConfiguration();
    Context = TestHelpers.GetContext(Configuration);
}
```

`ITestOutputHelper` 接口允许将内容写入测试输出窗口。当在 xUnit 测试夹具中使用 `IDisposable` 模式时，该接口的实例可以注入到构造函数中。添加一个受保护的只读变量来保存该实例，并将构造函数更新为以下内容：

```csharp
protected readonly ITestOutputHelper OutputHelper;

protected BaseTest(ITestOutputHelper outputHelper)
{
    Configuration = TestHelpers.GetConfiguration();
    Context = TestHelpers.GetContext(Configuration);
    OutputHelper = outputHelper;
}
```

## 添加事务性测试执行辅助方法

`BaseTest` 类中的最后两个方法支持在事务中执行测试方法。这些方法将接受一个 `Action` 委托作为唯一参数，创建一个显式事务（或加入现有事务），执行 `Action` 委托，然后回滚事务。这样做是为了确保任何创建/更新/删除测试都能将数据库恢复到测试运行前的状态。事务在执行策略内部执行，以防 `ApplicationDbContext` 配置为在发生瞬时错误时启用重试。

`ExecuteInATransaction()` 方法使用单个 `ApplicationDbContext` 实例执行操作委托。将以下代码添加到你的 `BaseTest` 类中：

```csharp
protected void ExecuteInATransaction(Action actionToExecute)
{
    var strategy = Context.Database.CreateExecutionStrategy();
    strategy.Execute(() =>
    {
        using var trans = Context.Database.BeginTransaction();
        actionToExecute();
        trans.Rollback();
    });
}
```



