# 测试驱动 AutoLot

现在你已经完成了 AutoLot 数据访问层，是时候对其进行测试驱动了。集成测试是软件开发中不可或缺的一部分，也是确保数据访问代码按预期运行的好方法。在本章中，我们将使用 `xUnit`，这是一个用于 `.NET Core` 的测试框架。

创建解决方案和测试项目后，将 `AutoLot.Dal` 和 `AutoLot.Models` 项目添加到解决方案中。接下来，将探索 `xUnit` 以展示如何运行自动化测试。然后，本章的其余部分将致力于创建和执行集成测试。

## 设置测试驱动

我们不会创建客户端应用程序来测试驱动完成的 AutoLot 数据访问层，而是使用自动化集成测试。这些测试将演示对数据库的创建、读取、更新和删除调用。这使我们能够在不创建另一个应用程序的开销下检查代码。本节中的每个测试将执行一个查询（创建、读取、更新或删除），然后使用一个或多个 `Assert` 语句来验证结果是否符合预期。

### 创建项目

首先，我们将使用 `xUnit`（一个兼容 `.NET Core` 的测试框架）来设置一个集成测试平台。首先添加一个名为 `AutoLot.Dal.Tests` 的新 `xUnit` 测试项目。在 Visual Studio 中，此项目类型名为 xUnit Test Project。

> **注意** 单元测试旨在测试单个代码单元。我们在本章中所做的在技术上是创建*集成*测试，因为我们正在测试 C# 代码*和* EF Core 一直到数据库并返回。

从命令行界面，使用命令行界面 (CLI) 执行以下命令：

```bash
dotnet new sln -n Chapter24_AllProjects
dotnet new xunit -lang c# -n AutoLot.Dal.Tests -o .\AutoLot.Dal.Tests -f net6.0
dotnet sln .\Chapter23_AllProjects.sln add AutoLot.Dal.Tests
```

© Andrew Troelsen, Phil Japikse 2022

A. Troelsen and P. Japikse, `Pro C# 10 with .NET 6`, [`doi.org/10.1007/978-1-4842-7869-7_24`](https://doi.org/10.1007/978-1-4842-7869-7_24#DOI)

将 `Microsoft.EntityFrameworkCore`、`Microsoft.EntityFrameworkCore.Design`、`Microsoft.EntityFrameworkCore.SqlServer` 和 `Microsoft.Extensions.Configuration.Json` NuGet 包添加到 `AutoLot.Dal.Tests` 项目。如果使用 CLI，请使用以下命令：

```bash
dotnet add AutoLot.Dal.Tests package Microsoft.EntityFrameworkCore
dotnet add AutoLot.Dal.Tests package Microsoft.EntityFrameworkCore.Design
dotnet add AutoLot.Dal.Tests package Microsoft.EntityFrameworkCore.SqlServer
dotnet add AutoLot.Dal.Tests package Microsoft.Extensions.Configuration.Json
```

测试将使用清除临时数据的初始化代码，因此必须对项目文件中的 `Microsoft.EntityFrameworkCore.Design` 包进行相同的调整。更新包以移除（或注释掉）`IncludeAssets` 标签：

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="6.0.0-rc.1.21452.10">
  <!--<IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>-->
  <PrivateAssets>all</PrivateAssets>
</PackageReference>
```

`xUnit` 项目模板附带的 `Microsoft.NET.Test.Sdk` 和 `coverlet.collector` 包的版本通常落后于当前可用版本。要更新它们，可以使用 Visual Studio 中的 NuGet 包管理器更新所有 NuGet 包，或者使用 CLI。要使用 CLI 更新它们，请再次添加它们，因为从命令行添加包将始终检索最新的非预发布版本。以下是命令：

```bash
dotnet add AutoLot.Dal.Tests package Microsoft.NET.Test.Sdk
dotnet add AutoLot.Dal.Tests package coverlet.collector
```

接下来，添加对 `AutoLot.Models` 和 `AutoLot.Dal` 的项目引用。要从命令行执行此操作，请执行以下命令（将路径和目录分隔符更新为第 [23](https://doi.org/10.1007/978-1-4842-7869-7_23) 章中的项目）：

```bash
dotnet add AutoLot.Dal.Tests reference ..\Chapter_23\AutoLot.Dal
dotnet add AutoLot.Dal.Tests reference ..\Chapter_23\AutoLot.Models
```

最后，在项目文件中关闭可为空引用类型并启用全局隐式 using 语句：

```xml
<PropertyGroup>
  <TargetFramework>net6.0</TargetFramework>
  <IsPackable>false</IsPackable>
  <Nullable>disable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

> **注意** 在撰写本文时，`xUnit` 项目模板确实会将 `ImplicitUsings` 节点添加到项目文件中。

### 使 AutoLot.Dal 的内部成员对 AutoLot.Dal.Tests 可见

要测试（或使用）`AutoLot.Dal` 项目中标记为 `internal` 的方法和类，需要使这些内部成员对 `AutoLot.Dal.Tests` 项目可见。打开 `AutoLot.Dal.csproj` 文件并添加以下内容：

```xml
<ItemGroup>
  <AssemblyAttribute Include="System.Runtime.CompilerServices.InternalsVisibleToAttribute">
    <_Parameter1>AutoLot.Dal.Tests</_Parameter1>
  </AssemblyAttribute>
</ItemGroup>
```

### 添加 GlobalUsings 文件

在 `AutoLot.Dal.Tests` 项目的根目录中创建一个名为 `GlobalUsings.cs` 的新文件。这将作为本项目所需所有 using 语句的集中位置。更新代码以匹配以下内容：

```csharp
global using System.Data;
global using System.Linq.Expressions;
global using AutoLot.Dal.EfStructures;
global using AutoLot.Dal.Exceptions;
global using AutoLot.Dal.Initialization;
global using AutoLot.Dal.Repos;
global using AutoLot.Dal.Repos.Interfaces;
global using AutoLot.Dal.Tests.Base;
global using AutoLot.Models.Entities;
global using AutoLot.Models.Entities.Owned;
global using Microsoft.EntityFrameworkCore;
global using Microsoft.EntityFrameworkCore.ChangeTracking;
global using Microsoft.EntityFrameworkCore.Storage;
global using Microsoft.EntityFrameworkCore.Query;
global using Microsoft.Extensions.Configuration;
global using Xunit;
global using Xunit.Abstractions;
```

### 初识 xUnit