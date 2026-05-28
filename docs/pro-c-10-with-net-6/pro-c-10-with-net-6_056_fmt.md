# 将自包含应用程序发布为单个文件

在大多数情况下，部署 226 个文件（对于一个仅打印几行文本的应用程序而言）可能并非将应用程序交付给用户的最有效方式。幸运的是，.NET 5 极大地改进了将应用程序和跨平台运行时文件发布到单个文件中的能力。.NET 6 进一步改进了这一过程，消除了将本机库置于单个 EXE 文件之外的必要性，而这在 .NET 5 的 Windows 发布中是必需的。

以下命令为 64 位 Windows 操作系统创建一个单文件、自包含的部署包，并将生成的文件放置在一个名为 `singlefile` 的文件夹中。

```
dotnet publish -r win-x64 -c release -o singlefile --self-contained true -p:PublishSingleFile=true
```

当你检查创建的文件时，会发现一个单独的可执行文件（`CSharpCarClient.exe`）和一个调试文件（`CSharpCarClient.pdb`）。虽然之前的发布过程会产生大量较小的文件，但单文件版本的 `CSharpCarClient.exe` 体积达到了 60 MB！创建单文件发布将全部 226 个文件打包到了这个新的单个文件中。文件数量的减少是以文件体积的增加为代价的。

要将调试符号文件也包含在单个文件中（真正做到只有一个文件），请将命令更新为以下内容：

```
dotnet publish -r win-x64 -c release -o singlefile -p:PublishSingleFile=true -p:DebugType=embedded
```

现在你拥有了一个包含所有内容的文件，但它仍然相当大。压缩可能有助于减小文件体积。可以对输出进行压缩以节省空间，但这很可能会进一步影响应用程序的启动时间。要启用压缩，请使用以下命令（全部在一行内）：

```
dotnet publish -c release -r win-x64 -o singlefilecompressed -p:PublishSingleFile=true -p:DebugType=embedded -p:EnableCompressionInSingleFile=true
```

在过去的几个版本中，.NET 团队一直在研究发布过程中的文件裁剪功能，而在 .NET 6 中，该功能已退出预览阶段，可以正式使用了。文件裁剪过程会根据应用程序的使用情况来确定可以从运行时中移除哪些内容。该过程现在能够投入使用的部分原因是，团队一直在对运行时本身进行注解，以消除在 .NET 5 中普遍存在的虚假警告。.NET 6 的新特性是，裁剪过程不仅会查找可以移除的程序集，还会查找未使用的成员。使用以下命令来裁剪单文件输出（全部在一行内）：

```
dotnet publish -c release -r win-x64 -o singlefilecompressedandtrimmed -p:PublishSingleFile=true -p:DebugType=embedded -p:EnableCompressionInSingleFile=true -p:PublishTrimmed=true
```

此过程的最后一步是将应用程序发布为“准备运行”状态。这可以改善启动时间，因为部分 JIT 编译是在发布过程中提前（AOT）完成的。

```
dotnet publish -c release -r win-x64 -o singlefilefinal -p:PublishSingleFile=true -p:DebugType=embedded -p:EnableCompressionInSingleFile=true -p:PublishTrimmed=true -p:PublishReadyToRun=true
```

我们应用程序的最终大小为 11 MB，远小于最初的 60 MB。

最后一点，所有这些设置都可以在应用程序的项目文件中进行配置，如下所示：

```xml
<PropertyGroup>
  <OutputType>Exe</OutputType>
  <TargetFramework>net6.0</TargetFramework>
  <ImplicitUsings>enable</ImplicitUsings>
  <Nullable>disable</Nullable>
  <PublishSingleFile>true</PublishSingleFile>
  <SelfContained>true</SelfContained>
  <RuntimeIdentifier>win-x64</RuntimeIdentifier>
  <PublishTrimmed>true</PublishTrimmed>
  <DebugType>embedded</DebugType>
  <EnableCompressionInSinglefile>true</EnableCompressionInSinglefile>
  <PublishReadyToRun>true</PublishReadyToRun>
</PropertyGroup>
```

在项目文件中设置了这些值之后，命令行就变得简短多了：

```
dotnet publish -c release -o singlefilefinal2
```

## .NET 如何定位程序集

到目前为止，在本书中，你构建的所有程序集都是直接相关的（除了你刚刚完成的 NuGet 示例）。你在项目之间添加了项目引用或直接引用。在这些情况下（以及 NuGet 示例中），依赖的程序集被直接复制到客户端应用程序的目标目录中。定位依赖程序集不是问题，因为它们就位于需要它们的应用程序旁边的磁盘上。

但是 .NET Framework 呢？那些程序集是如何被定位的？早期版本的 .NET 将框架文件安装到全局程序集缓存（GAC）中，所有 .NET Framework 应用程序都知道如何定位框架文件。

然而，GAC 阻碍了 .NET Core 的并行能力，因此不存在单一的运行时和框架文件仓库。相反，构成框架的文件被一起安装在 `C:\Program Files\dotnet`（在 Windows 上），并按版本分隔。根据应用程序的版本（如 `.csproj` 文件中指定的那样），必要的运行时和框架文件会从指定版本的目录中为应用程序加载。

具体来说，当启动某个版本的运行时，运行时宿主会提供一组*探测路径*，它将使用这些路径来查找应用程序的依赖项。共有五个探测属性（每个都是可选的），如表 16-2 所示。

**表 16-2.** 应用程序探测属性

| 选项 | 含义 |
|--------|----------------|
| `TRUSTED_PLATFORM_ASSEMBLIES` | 平台和应用程序程序集文件路径的列表 |
| `PLATFORM_RESOURCE_ROOTS` | 用于搜索附属资源程序集的目录路径列表 |
| `NATIVE_DLL_SEARCH_DIRECTORIES` | 用于搜索非托管（本机）库的目录路径列表 |
| `APP_PATHS` | 用于搜索托管程序集的目录路径列表 |
| `APP_NI_PATHS` | 用于搜索托管程序集本机映像的目录路径列表 |

要查看这些属性的默认路径，请创建一个名为 `FunWithProbingPaths` 的新 .NET 控制台应用程序。将 `Program.cs` 文件更新为以下顶级语句：

```markdown
## 总结

本章探讨了 .NET 类库（即 .NET `*.dlls`）的作用。如你所见，类库是包含旨在跨各种项目重用的逻辑的 .NET 二进制文件。

你了解了将类型划分到 .NET 命名空间的细节，以及 .NET 和 .NET Standard 之间的区别，开始学习应用程序配置，并深入研究了类库的组成。接着，你学习了如何发布 .NET 控制台应用程序。最后，你学习了如何使用 NuGet 打包你的应用程序。

### 第 17 章：类型反射、后期绑定、特性和动态类型

如第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章所示，程序集是 .NET 世界中的基本部署单元。使用 Visual Studio（以及众多其他 IDE）集成的对象浏览器，你可以检查项目引用的程序集集合中的类型。此外，诸如 `ildasm.exe` 之类的外部工具允许你查看给定 .NET 二进制文件的底层 CIL 代码、类型元数据和程序集清单。除了这种设计时对 .NET 程序集的检查之外，你还可以使用 `System.Reflection` 命名空间以*编程方式*获取相同的信息。为此，本章的第一个任务是定义反射的作用以及 .NET 元数据的必要性。

本章接下来的部分将探讨几个密切相关的主题，这些主题都依赖于反射服务。例如，你将学习 .NET 客户端如何利用动态加载和后期绑定来激活其在编译时未知的类型。你还将学习如何使用系统提供的和自定义的特性将自定义元数据插入到 .NET 程序集中。为了将这些（看似深奥的）主题具体化，本章最后演示了如何构建几个“可插入对象”，你可以将它们插入到可扩展的控制台应用程序中。

在本章中，你还将了解 C# 的 `dynamic` 关键字，并理解如何使用动态语言运行时 (DLR) 将松散类型的调用映射到正确的内存对象。

在了解了 DLR 提供的服务之后，你将看到使用动态类型来简化如何执行后期绑定的方法调用（通过反射服务）以及轻松与旧版 COM 库进行通信的示例。

**注意** 不要将 C# 的 `dynamic` 关键字与*动态程序集*的概念混淆（参见第 [18](https://doi.org/10.1007/978-1-4842-7869-7_18) 章）。虽然在构建动态程序集时可以使用 `dynamic` 关键字，但这两个概念最终是相互独立的。

#### 类型元数据的必要性

```csharp
Console.WriteLine("*** Fun with Probing Paths ***");
Console.WriteLine($"TRUSTED_PLATFORM_ASSEMBLIES: ");
//在非 Windows 平台上使用 ':'
var list = AppContext.GetData("TRUSTED_PLATFORM_ASSEMBLIES")
    .ToString().Split(';');
foreach (var dir in list)
{
    Console.WriteLine(dir);
}
Console.WriteLine();
Console.WriteLine($"PLATFORM_RESOURCE_ROOTS: {AppContext.GetData("PLATFORM_RESOURCE_ROOTS")}");
Console.WriteLine();
Console.WriteLine($"NATIVE_DLL_SEARCH_DIRECTORIES: {AppContext.GetData("NATIVE_DLL_SEARCH_DIRECTORIES")}");
Console.WriteLine();
Console.WriteLine($"APP_PATHS: {AppContext.GetData("APP_PATHS")}");
Console.WriteLine();
Console.WriteLine($"APP_NI_PATHS: {AppContext.GetData("APP_NI_PATHS")}");
Console.WriteLine();
Console.ReadLine();
```

当你运行此应用程序时，会看到大部分值来自 `TRUSTED_PLATFORM_ASSEMBLIES` 变量。除了为此项目在目标目录中创建的程序集之外，你还会看到来自当前运行时目录 `C:\Program Files\dotnet\shared\Microsoft.NETCore.App\6.0.0` 的基础类库列表（你的版本号可能不同）。

你的应用程序直接引用的每个文件，以及应用程序所需的任何运行时文件，都会被添加到该列表中。运行时库列表由一个或多个随 .NET 运行时加载的 `*.deps.json` 文件填充。在 SDK（用于构建软件）和运行时（用于运行软件）的安装目录中都有几个这样的文件。在我们的简单示例中，唯一使用的文件是 `Microsoft.NETCore.App.deps.json`。

随着应用程序复杂度的增加，`TRUSTED_PLATFORM_ASSEMBLIES` 中的文件列表也会随之增长。例如，如果你添加了对 `Microsoft.EntityFrameworkCore` 包的引用，所需程序集的列表就会增加。为了演示这一点，请在包管理器控制台（与 `*.csproj` 文件相同的目录中）输入以下命令：

```
dotnet add package Microsoft.EntityFrameworkCore
```

添加包后，重新运行应用程序，并注意列出的文件数量增加了多少。即使你只添加了一个新的引用，`Microsoft.EntityFrameworkCore` 包也有其自身的依赖项，这些依赖项会被添加到受信任的文件列表中。
```