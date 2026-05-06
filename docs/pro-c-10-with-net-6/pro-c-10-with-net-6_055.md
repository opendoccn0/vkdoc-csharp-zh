# 构建和配置类库

由于 `CSharpCarClient` 将始终使用最新版本的 `CarLibrary`，你也可以*直接*引用程序集。直接引用是通过引用已编译的类库来创建的。

如果你仍在 Visual Studio 中打开着解决方案，你会注意到新项目无需任何干预就会出现在解决方案资源管理器中。

最后一项更改是，在解决方案资源管理器中右键单击 `CSharpCarClient`，然后选择“设为启动项目”。如果你没有使用 Visual Studio，可以在项目目录中执行 `dotnet run` 来运行新项目。

> **注意** 你也可以在 Visual Studio 中设置项目引用：在解决方案资源管理器中右键单击 `CSharpCarClient` 项目，选择“添加”➤“引用”，然后从项目节点中选择 `CarLibrary` 项目。

此时，你可以构建客户端应用程序以使用外部类型。按如下方式更新 `Program.cs` 文件：

```csharp
// 别忘了导入 CarLibrary 命名空间！
using CarLibrary;

Console.WriteLine("***** C# CarLibrary 客户端应用 *****");

// 制造一辆跑车。
SportsCar viper = new SportsCar("Viper", 240, 40);
viper.TurboBoost();

// 制造一辆小型货车。
MiniVan mv = new MiniVan();
mv.TurboBoost();

Console.WriteLine("完成。按任意键终止");
Console.ReadLine();
```

这段代码看起来与本书迄今为止开发的其他应用程序的代码完全相同。唯一值得注意的是，C# 客户端应用程序现在使用了在单独的自定义库中定义的类型。

运行你的程序，并验证你是否看到了消息的显示。

你可能想知道在引用 `CarLibrary` 项目时究竟发生了什么。当建立*项目引用*时，解决方案的构建顺序会被调整，以便依赖项目（本例中为 `CarLibrary`）先构建，然后该构建的输出会被复制到父项目（`CSharpCarLibrary`）的输出目录中。编译后的客户端库引用了编译后的类库。当客户端项目重新构建时，依赖库也会重新构建，新版本会再次复制到目标文件夹。

> **注意** 如果你使用的是 Visual Studio，可以单击解决方案资源管理器中的“显示所有文件”按钮，查看所有输出文件并验证编译后的 `CarLibrary` 是否存在。如果你使用的是 Visual Studio Code，请在资源管理器选项卡中导航到 `bin/debug/net6.0` 目录。

当建立*直接引用*而非*项目引用*时，编译后的库也会被复制到客户端库的输出目录中，但这是在建立引用时进行的。如果没有项目引用，项目可以彼此独立构建，文件可能会不同步。简而言之，如果你正在开发依赖库（在真实软件项目中通常如此），最好引用项目本身，而不是项目的输出。

##### 构建 Visual Basic 客户端应用程序

回想一下，.NET 平台允许开发者在不同编程语言之间共享编译后的代码。为了说明 .NET 平台的语言无关特性，让我们再创建一个控制台应用程序项目（`VisualBasicCarClient`），这次使用 Visual Basic（请注意，每条命令都是一行命令）。

```
dotnet new console -lang vb -n VisualBasicCarClient -o .\VisualBasicCarClient -f net6.0
dotnet add VisualBasicCarClient reference CarLibrary
dotnet sln .\Chapter16_AllProjects.sln add VisualBasicCarClient
```

与 C# 类似，Visual Basic 允许你列出当前文件中使用的每个命名空间。不过，Visual Basic 使用 `Imports` 关键字而不是 C# 的 `using` 关键字，因此请在 `Program.vb` 代码文件中添加以下 `Imports` 语句：

```vb
Imports CarLibrary

Module Program
    Sub Main()
    End Sub
End Module
```

请注意，`Main()` 方法是在 Visual Basic 的模块类型中定义的。简而言之，模块...



`Module` 是 Visual Basic 中用于定义只能包含静态方法的类的表示法（类似于 C# 的静态类）。无论如何，要使用 Visual Basic 语法来操作 `MiniVan` 和 `SportsCar` 类型，请按如下方式更新你的 `Main()` 方法：

```
Sub Main()

Console.WriteLine("***** VB CarLibrary Client App *****")

' 使用 Dim 关键字声明局部变量。

Dim myMiniVan As New MiniVan()

myMiniVan.TurboBoost()

Dim mySportsCar As New SportsCar()

mySportsCar.TurboBoost()

Console.ReadLine()

End Sub
```

当你编译并运行应用程序时（如果使用 Visual Studio，请确保将 `VisualBasicCarClient` 设置为启动项目），你将再次看到一系列消息框显示出来。此外，这个新的客户端应用程序在 `bin\Debug\net6.0` 文件夹下拥有自己的 `CarLibrary.dll` 本地副本。

## 跨语言继承的实际应用

.NET 开发的一个诱人之处在于**跨语言继承**的概念。为了说明这一点，让我们创建一个新的 Visual Basic 类，它派生自 `SportsCar`（该类是使用 C# 编写的）。首先，在当前 Visual Basic 应用程序中添加一个名为 `PerformanceCar.vb` 的新类文件。通过使用 `Inherits` 关键字从 `SportsCar` 类型派生来更新初始类定义。然后，使用 `Overrides` 关键字重写抽象的 `TurboBoost()` 方法，如下所示：

```
Imports CarLibrary

' 此 VB 类派生自 C# 的 SportsCar。

Public Class PerformanceCar

Inherits SportsCar

Public Overrides Sub TurboBoost()

Console.WriteLine("零到百公里加速仅需 4.8 秒...")

End Sub

End Class
```

要测试这个新的类类型，请按如下方式更新模块的 `Main()` 方法：

```
Sub Main()

...

Dim dreamCar As New PerformanceCar()

' 使用继承的属性。

dreamCar.PetName = "Hank"

dreamCar.TurboBoost()

Console.ReadLine()

End Sub
```

请注意，`dreamCar` 对象可以调用继承链中的任何公共成员（例如 `PetName` 属性），尽管基类是用完全不同的语言并在完全不同的程序集中定义的！以语言无关的方式跨程序集边界扩展类的能力是 .NET 开发周期的一个自然方面。这使得可以轻松使用那些宁愿不用 C# 构建共享代码的人所编写的编译代码。

##### 向其他程序集公开内部类型

如前所述，内部类仅对定义它们的程序集中的其他对象可见。当显式授予另一个项目可见性时，这是一个例外。

首先，在 `CarLibrary` 项目中添加一个名为 `MyInternalClass` 的新类，并将代码更新为以下内容：

```
namespace CarLibrary;

internal class MyInternalClass

{

}
```

> **注意**：为什么要公开内部类型？这通常是为了进行单元测试和集成测试。开发人员希望能够测试他们的代码，但不一定希望将其暴露到程序集边界之外。

### 使用程序集属性

第 17 章将深入介绍属性，但现在请打开 `CarLibrary` 项目中的 `Car.cs` 类，并添加以下属性和 `using` 语句：

```
using System.Runtime.CompilerServices;

[assembly:InternalsVisibleTo("CSharpCarClient")]

namespace CarLibrary;
```

`InternalsVisibleTo` 属性接受能够查看设置了该属性的类的项目名称。请注意，其他项目不能“请求”此权限；它必须由持有内部类型的项目授予。

> **注意**：以前版本的 .NET Framework 允许你将程序集级别的属性放入 `AssemblyInfo.cs` 类中，该类在 .NET 中仍然存在，但它是自动生成的，不适合开发人员使用。

现在，你可以通过将以下代码添加到顶级语句来更新 `CSharpCarClient` 项目：

```
var internalClassInstance = new MyInternalClass();
```



这完美地运行了。现在尝试在 `VisualBasicCarClient` 的 `Main` 方法中执行相同的操作。

```
'Will not compile
'Dim internalClassInstance = New MyInternalClass()
```

由于 `VisualBasicCarClient` 库未被授予查看内部成员的权限，因此上一行代码将无法编译。

## 第 16 章 ■ 构建和配置类库

### 使用项目文件

实现相同目的的另一种方法是使用 .NET 项目文件中的更新功能。

注释掉刚刚添加的特性，然后打开 `CarLibrary` 的项目文件。在项目文件中添加以下 `ItemGroup`：

```
<ItemGroup>
  <AssemblyAttribute Include="System.Runtime.CompilerServices.InternalsVisibleToAttribute">
    <_Parameter1>CSharpCarClient</_Parameter1>
  </AssemblyAttribute>
</ItemGroup>
```

这与在类上使用特性实现的效果相同，而且在我看来，这是一个更好的解决方案，因为其他开发者可以直接在项目文件中看到它，而无需知道在整个项目中何处查找。

### NuGet 和 .NET Core

`NuGet` 是 .NET Framework 和 .NET (Core) 的包管理器。它是一种以 .NET 应用程序能够理解的格式共享软件的机制，也是加载 .NET 及其相关框架组件（如 ASP.NET Core、EF Core 等）的默认机制。许多组织将其用于横切关注点（如日志记录和错误报告）的标准程序集打包成 NuGet 包，供其业务线应用程序使用。

##### 使用 NuGet 打包程序集

为了演示这一点，我们将把 `CarLibrary` 转换为一个 NuGet 包，然后从两个客户端应用程序中引用它。

可以从项目的属性页面访问 NuGet 包属性。右键单击 `CarLibrary` 项目，然后选择 **属性**。导航到 **包** 页面，查看我们之前为自定义程序集输入的值。还可以为 NuGet 包设置其他属性（例如，许可协议接受以及项目信息，如 URL 和存储库位置）。

> **注意：** Visual Studio 包页面 UI 中的所有值都可以手动输入到项目文件中，但你需要知道关键字。至少使用一次 Visual Studio 来填写所有内容会有所帮助，然后你就可以手动编辑项目文件了。你还可以在 .NET 文档中找到所有允许的属性。

对于此示例，我们不需要设置任何其他属性，只需选中“在生成时生成 NuGet 包”复选框，或使用以下内容更新项目文件：

```
<PropertyGroup>
  <TargetFramework>net6.0</TargetFramework>
  <ImplicitUsings>enable</ImplicitUsings>
  <Nullable>disable</Nullable>
  <Copyright>Copyright 2021</Copyright>
  <Authors>Phil Japikse</Authors>
  <Company>Apress</Company>
  <Product>Pro C# 10.0</Product>
  <PackageId>CarLibrary</PackageId>
  <Description>This is an awesome library for cars.</Description>
  <AssemblyVersion>1.0.0.1</AssemblyVersion>
  <FileVersion>1.0.0.2</FileVersion>
  <Version>1.0.0.3</Version>
  <GeneratePackageOnBuild>true</GeneratePackageOnBuild>
</PropertyGroup>
```

这将导致每次构建软件时都重新生成包。默认情况下，包将创建在 `bin/Debug` 或 `bin/Release` 文件夹中，具体取决于选择的配置。

也可以从命令行创建包，并且 CLI 提供了比 Visual Studio 更多的选项。例如，要构建包并将其放置在名为 `Publish` 的目录中，请输入以下命令（在 `CarLibrary` 项目目录中）。第一个命令构建程序集，第二个命令打包 NuGet 包。

```
dotnet build -c Release
dotnet pack -o .\Publish -c Release
```

`CarLibrary.1.0.3.nupkg` 文件现在位于 `Publish` 目录中。要查看其内容，请使用任何 zip 工具（如 7-Zip）打开该文件，你可以看到整个内容，其中包括程序集以及额外的元数据。

##### 引用 NuGet 包

你可能想知道前面示例中添加的包来自何处。NuGet 包的位置由一个名为 `NuGet.Config` 的基于 XML 的文件控制。在 Windows 上，此文件位于 `%appdata%\NuGet` 目录中。这是主文件。打开它，你将看到几个包源。

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
    <add key="Microsoft Visual Studio Offline Packages" value="C:\Program Files (x86)\Microsoft SDKs\NuGetPackages\" />
  </packageSources>
</configuration>
```

上面的文件列表显示了两个源。第一个指向 `NuGet.org`，这是世界上最大的 NuGet 包存储库。第二个位于你的本地驱动器上，被 Visual Studio 用作包的缓存。

需要注意的重要事项是，默认情况下，`NuGet.Config` 文件是*累加*的。要在不更改整个系统列表的情况下添加其他源，你可以添加额外的 `NuGet.Config` 文件。每个文件对其所在的目录以及任何子目录都有效。在解决方案目录中添加一个名为 `NuGet.Config` 的新文件，并将内容更新为：

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="local-packages" value=".\CarLibrary\Publish" />
  </packageSources>
</configuration>
```

你也可以通过向 `<packageSources>` 节点中添加 `<clear/>` 来重置包列表，如下所示：

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="local-packages" value=".\CarLibrary\Publish" />
    <add key="NuGet" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
```

> **注意：** 如果你使用的是 Visual Studio，则必须重新启动 IDE，更新后的 `NuGet.Config` 设置才能生效。

从 `CSharpCarClient` 和 `VisualBasicCarClient` 项目中移除项目引用，然后像这样添加包引用（从解决方案目录）：

```
dotnet add CSharpCarClient package CarLibrary
dotnet add VisualBasicCarClient package CarLibrary
```

设置好引用后，构建解决方案并查看目标目录（`bin\Debug\net6.0`）中的输出，你将看到目录中有 `CarLibrary.dll`，而没有 `CarLibrary.nupkg` 文件。这是因为 .NET 会解压内容，并将包含的程序集添加为直接引用。

现在将其中一个客户端设置为启动项目并运行应用程序，它的工作方式与之前完全相同。

接下来，将 `CarLibrary` 的版本号更新为 `1.0.0.4`，并重新打包。在 `Publish` 目录中，现在有两个 `CarLibrary` NuGet 包。如果你重新运行 `add package` 命令，项目将更新为使用新版本。如果首选旧版本，`add package` 命令允许为特定包添加版本号。

### 发布控制台应用程序（更新至 .NET 5/6）

现在你已经有了 C# `CarClient` 应用程序（及其相关的 `CarLibrary` 程序集），如何将其交付给你的用户？将应用程序及其相关依赖项打包起来称为*发布*。

发布 .NET Framework 应用程序需要在目标机器上安装该框架，然后只需复制应用程序可执行文件和相关文件即可在另一台机器上运行你的应用程序。

正如你所料，.NET 应用程序也可以以类似的方式发布，这被称为*框架依赖*部署。然而，.NET 应用程序也可以作为*独立*应用程序发布，这完全不需要安装 .NET！

当将应用程序发布为独立应用程序时，你必须指定目标运行时标识符 (RID)。



在项目文件或通过命令行选项中指定。运行时标识符用于为特定操作系统打包应用程序。当指定了运行时标识符时，发布过程默认为独立部署。有关可用运行时标识符（RID）的完整列表，请参阅 .NET RID 目录，网址为：

[`docs.microsoft.com/en-us/dotnet/core/rid-catalog`](https://docs.microsoft.com/en-us/dotnet/core/rid-catalog)

应用程序可以直接从 Visual Studio 或使用 .NET CLI 发布。CLI 的命令是`dotnet publish`。要查看所有选项，请使用`dotnet publish -h`。表 16-1 探讨了从命令行发布时使用的常见选项。

**表 16-1.** 应用程序发布的一些选项

| 选项 | 含义 |
| :--- | :--- |
| `--use-current-runtime` | 使用当前运行时作为目标运行时。 |
| `-o, --output <OUTPUT_DIR>` | 放置发布工件的输出目录。 |
| `--self-contained` | 将 .NET 运行时与应用程序一起发布，这样目标机器上无需安装运行时。如果指定了运行时标识符，则默认为 true。 |
| `--no-self-contained` | 将应用程序发布为依赖于框架的应用程序，不包含 .NET 运行时。必须安装受支持的 .NET 运行时才能运行您的应用程序。 |
| `-r <RUNTIME_IDENTIFIER> --runtime <RUNTIME_IDENTIFIER>` | 要为其发布的目标运行时。在创建独立部署时使用。默认是发布依赖于框架的应用程序。 |
| `-c debug \| release --configuration debug \| release` | 要为其发布的配置。大多数项目的默认配置是 debug。 |
| `-v, --verbosity <d\|detailed\|diag\|diagnostic\|m\|minimal\|n\|normal\|q\|quiet>` | 设置 MSBuild 详细级别。允许的值为 q/quiet、m/minimal、n/normal、d/detailed 和 diag/diagnostic。 |

### 发布依赖于框架的应用程序

当未指定运行时标识符时，依赖于框架的部署是`dotnet publish`命令的默认行为。要打包您的应用程序和所需文件，您只需在 CLI 中执行以下命令：

```
dotnet publish
```

> **注意：** `publish`命令使用项目的默认配置，通常是 debug。

这会将您的应用程序及其支持文件（总共六个文件）放入`bin\Debug\net6.0\publish`目录。检查添加到该目录的文件，您会看到两个 `*.dll` 文件（`CarLibrary.dll` 和 `CSharpCarClient.dll`），它们包含所有应用程序代码。提醒一下，`CSharpCarClient.exe` 文件是 `dotnet.exe` 的打包版本，配置为启动 `CSharpCarClient.dll`。`CSharpCarClient.deps.json` 文件列出了应用程序的所有依赖项，`CSharpCarClient.runtimeconfig.json` 文件指定了目标框架（`net6.0`）和框架版本。最后一个文件是 `CSharpCarClient` 的调试文件。

要创建发布版本（将放置在`bin\release\net6.0\publish`目录中），请输入以下命令：

```
dotnet publish -c release
```

### 发布独立应用程序

与依赖于框架的部署类似，独立部署包含您的所有应用程序代码和引用的程序集，但也包含您的应用程序所需的 .NET 运行时文件。要将您的应用程序发布为独立部署，您必须在命令（或项目文件）中包含一个运行时标识符。输入以下 CLI 命令，该命令将输出放入名为`selfcontained`的文件夹中。如果您使用的是 Mac 或 Linux 机器，请选择`osx-x64`或`linux-x64`而不是`win-x64`。

```
dotnet publish -r win-x64 -c release -o selfcontained
```

> **注意：** 在 .NET 6 中，不再需要`--self-contained true`选项。如果指定了运行时标识符，`publish`命令将使用独立部署过程。

这会将您的应用程序及其支持文件（总共 226 个文件）放入`selfcontained`目录。



