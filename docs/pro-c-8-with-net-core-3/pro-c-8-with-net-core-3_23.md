# 16. 构建和配置类库

到目前为止，本书中的大多数示例都是创建“独立”的可执行应用程序，其中所有编程逻辑都打包在一个可执行文件（`*.exe`）中。这些可执行程序集除了使用 .NET Core 基类库之外，几乎不依赖其他内容。虽然一些简单的 .NET Core 程序可能仅使用基类库即可构建，但你（或你的队友）很可能会经常将可重用的编程逻辑隔离到*自定义*类库（`*.dll` 文件）中，以便在应用程序之间共享。

在本章中，你将首先了解将类型划分到 .NET Core 命名空间的细节。之后，你将深入研究 .NET Core 中的类库、.NET Core 与 .NET Standard 之间的区别、应用程序配置，以及将你的库打包成可重用的 NuGet 包。



## 定义自定义命名空间

在深入探讨库的部署与配置之前，首要任务是学习如何将自定义类型打包到 .NET Core 命名空间中。到目前为止，你一直在构建利用 .NET Core 现有命名空间（特别是 `System`）的小型测试程序。然而，当构建包含许多类型的大型应用程序时，将相关类型分组到自定义命名空间中会非常有用。在 C# 中，这通过 `namespace` 关键字实现。在创建共享程序集时，显式定义自定义命名空间更为重要，因为其他开发者需要引用该库并导入你的自定义命名空间才能使用你的类型。自定义命名空间还能通过将你的自定义类与其他可能同名的自定义类隔离开来，防止名称冲突。

为了亲身体验这些问题，首先创建一个名为 `CustomNamespaces` 的新 .NET Core 控制台应用程序项目。现在，假设你正在开发一组几何类，名为 `Square`、`Circle` 和 `Hexagon`。鉴于它们的相似性，你希望将它们分组到 `CustomNamespaces.exe` 程序集内一个名为 `MyShapes` 的独特命名空间中。你有两种基本方法。第一种，你可以选择将所有类定义在单个 C# 文件中。另一种选择是将每个类型放在自己的文件中，并在每个文件中定义一个命名空间。

虽然 C# 编译器允许单个 C# 代码文件包含多个类型，但在团队环境中工作时，这可能会带来问题。如果你正在处理 `Circle` 类型，而你的同事需要处理 `Hexagon` 类，你们将不得不轮流处理这个单一文件，否则就会面临难以解决（至少是耗时）的合并冲突。作为替代方案，你可以将单个命名空间拆分到多个 C# 文件中。为了确保每个类型都被打包到同一个逻辑组中，只需将给定的类定义包裹在相同的命名空间范围内，如下所示：

```
// Circle.cs
using System;
namespace MyShapes
{
    // Circle 类
    public class Circle { /* 有趣的方法... */ }
}
// Hexagon.cs
using System;
namespace MyShapes
{
    // Hexagon 类
    public class Hexagon { /* 更有趣的方法... */ }
}
// Square.cs
using System;
namespace MyShapes
{
    // Square 类
    public class Square { /* 甚至更有趣的方法... */ }
}
```

**指导建议**

最佳实践是每个代码文件只包含一个类。虽然之前的许多示例没有这样做，但那只是为了教学上的简化。从本书往后，我的意图始终是将每个类分离到各自独立的文件中。

在这两种情况下，请注意 `MyShapes` 命名空间如何充当这些类的概念性“容器”。当另一个命名空间（例如 `CustomNamespaces`）想要使用另一个命名空间中的类型时，你可以使用 `using` 关键字，就像使用 .NET Core 基类库的命名空间一样，如下所示：

```
// 引入基类库中的命名空间。
using System;
// 使用 MyShapes 命名空间中定义的类型。
using MyShapes;
namespace CustomNamespaces
{
    public class Program
    {
        static void Main(string[] args)
        {
            Hexagon h = new Hexagon();
            Circle c = new Circle();
            Square s = new Square();
        }
    }
}
```

在这个特定示例中，假设定义 `MyShapes` 命名空间的 C# 文件（或多个文件）与包含 `CustomNamespaces` 命名空间定义的文件属于同一个控制台应用程序项目；换句话说，所有文件都用于编译单个程序集。如果你在外部程序集中定义了 `MyShapes` 命名空间，你还需要在成功编译之前添加对该库的引用。在本章后续内容中，你将学习构建使用外部库的应用程序的所有细节。

### 使用完全限定名称解决名称冲突

从技术上讲，在引用外部命名空间中定义的类型时，并不强制要求使用 C# 的 `using` 关键字。你可以使用类型的*完全限定名称*，正如你可能从第 1 章回忆起的，它是类型名称前面加上定义它的命名空间。示例如下：

```
// 注意：我们不再导入 MyShapes！
using System;
namespace CustomNamespaces
{
    public class Program
    {
        static void Main(string[] args)
        {
            MyShapes.Hexagon h = new MyShapes.Hexagon();
            MyShapes.Circle c = new MyShapes.Circle();
            MyShapes.Square s = new MyShapes.Square();
        }
    }
}
```

通常，没有必要使用完全限定名称。它不仅需要更多的按键输入，而且在代码大小或执行速度方面没有任何区别。实际上，在 CIL 代码中，类型*始终*使用完全限定名称来定义。从这个角度来看，C# 的 `using` 关键字仅仅是为了节省输入时间。

然而，当使用多个包含同名类型的命名空间时，完全限定名称有助于（有时是必要的）避免潜在的名称冲突。假设你有一个名为 `My3DShapes` 的新命名空间，它定义了以下三个类，能够以惊艳的 3D 效果渲染形状：

```
// 另一个以形状为中心的命名空间。
using System;
namespace My3DShapes
{
    // 3D Circle 类。
    public class Circle { }
    // 3D Hexagon 类。
    public class Hexagon { }
    // 3D Square 类。
    public class Square { }
}
```

如果你像下面这样更新 `Program` 类，将会出现许多编译时错误，因为两个命名空间都定义了同名的类：

```
// 歧义丛生！
using System;
using MyShapes;
using My3DShapes;
namespace CustomNamespaces
{
    public class Program
    {
        static void Main(string[] args)
        {
            // 我该引用哪个命名空间？
            Hexagon h = new Hexagon(); // 编译器错误！
            Circle c = new Circle();   // 编译器错误！
            Square s = new Square();   // 编译器错误！
        }
    }
}
```

可以使用类型的完全限定名称来解决歧义，如下所示：

```
// 我们现在已经解决了歧义。
static void Main(string[] args)
{
    My3DShapes.Hexagon h = new My3DShapes.Hexagon();
    My3DShapes.Circle c = new My3DShapes.Circle();
    MyShapes.Square s = new MyShapes.Square();
}
```



### 使用别名解决名称冲突

C# 的 `using` 关键字还允许你为类型的完全限定名创建别名。这样做时，你定义了一个在编译时会被替换为类型全名的标记。定义别名为解决名称冲突提供了第二种方法。示例如下：

```
using System;
using MyShapes;
using My3DShapes;
// 使用自定义别名解决歧义。
using The3DHexagon = My3DShapes.Hexagon;
namespace CustomNamespaces
{
class Program
{
static void Main(string[] args)
{
// 这实际上创建了一个 My3DShapes.Hexagon 类。
The3DHexagon h2 = new The3DHexagon();
...
}
}
}
```

这种替代的 `using` 语法还允许你为冗长的命名空间创建别名。基类库中较长的命名空间之一是 `System.Runtime.Serialization.Formatters.Binary`，它包含一个名为 `BinaryFormatter` 的成员。如果需要，你可以按如下方式创建 `BinaryFormatter` 的实例：

```
using bfHome = System.Runtime.Serialization.Formatters.Binary;
namespace MyApp
{
class Program
{
static void Main(string[] args)
{
bfHome.BinaryFormatter b = new bfHome.BinaryFormatter();
...
}
}
}
```

以及使用传统的 `using` 指令：

```
using System.Runtime.Serialization.Formatters.Binary;
namespace MyApp
{
class ShapeTester
{
static void Main(string[] args)
{
BinaryFormatter b = new BinaryFormatter();
...
}
}
}
```

目前，你无需关心 `BinaryFormatter` 类的用途（你将在第 20 章中学习这个类）。现在，只需记住 C# 的 `using` 关键字可用于为冗长的完全限定名定义别名，或者更常见的是，用于解决在导入多个定义了同名类型的命名空间时可能出现的名称冲突。

**注意**

请注意，过度使用 C# 别名可能会导致代码库混乱。如果你团队中的其他程序员不了解你的自定义别名，他们可能会误以为这些别名指的是基类库中的类型，当他们在文档中找不到这些标记时会感到非常困惑！

### 创建嵌套命名空间

在组织类型时，你可以自由地在其他命名空间内定义命名空间。基类库在许多地方都这样做，以提供更深层次的类型组织。例如，`IO` 命名空间嵌套在 `System` 内，形成了 `System.IO`。

.NET Core 项目模板将初始代码添加到以程序集命名的命名空间中。这个基础命名空间被称为根命名空间。在此示例中，.NET Core 模板创建的根命名空间是 `CustomNamespaces`，如下所示：

```
namespace CustomNamespaces
{
class Program
{
...
}
}
```

要将 `MyShapes` 和 `My3DShapes` 命名空间嵌套在根命名空间内，有两种选择。第一种是直接嵌套 `namespace` 关键字，如下所示：

```
namespace CustomNamespaces
{
namespace MyShapes
{
// Circle 类
public class Circle
{
/* 有趣的方法... */
}
}
}
```

另一种选择（更常见）是在命名空间定义中使用“点表示法”，如下所示：

```
namespace CustomNamespaces.MyShapes
{
// Circle 类
public class Circle
{
/* 有趣的方法... */
}
}
```

命名空间不必直接包含任何类型。这允许开发人员使用命名空间来提供更深层次的作用域。

既然你现在已经将 `My3DShapes` 命名空间嵌套在 `CustomNamespaces` 根命名空间内，你需要更新所有现有的 `using` 指令和类型别名，如下所示（假设你已经更新了所有示例类，使其嵌套在根命名空间下）：

```
using The3DHexagon = CustomNamespaces.My3DShapes.Hexagon;
using CustomNamespaces.MyShapes;
```

**指导建议**

一种常见的做法是按目录将文件分组到命名空间中。如图所示，文件在目录结构中的位置对命名空间没有影响。但是，它确实使命名空间结构对其他开发人员来说更清晰（也更具体）。因此，许多开发人员和代码检查工具期望命名空间与文件夹结构匹配。

### 更改 Visual Studio 的根命名空间

如前所述，当你使用 Visual Studio（或 .NET Core CLI）创建新的 C# 项目时，应用程序根命名空间的名称将与项目名称相同。从那时起，当你使用 **项目 ➤ 添加新项** 菜单选项插入新的代码文件时，类型将自动包装在根命名空间内。如果你想更改根命名空间的名称，只需通过项目属性窗口的 **应用程序** 选项卡访问“默认命名空间”选项（见图 16-1）。

![../images/340876_9_En_16_Chapter/340876_9_En_16_Fig1_HTML.jpg](img/340876_9_En_16_Fig1_HTML.jpg)

**图 16-1.** 配置默认命名空间

**注意**

Visual Studio 属性页仍然将根命名空间称为“默认命名空间”。你将在后面看到我为什么称其为“根命名空间”。

如果不使用 Visual Studio（或者即使使用 Visual Studio），你也可以通过更新项目（`*.csproj`）文件来配置根命名空间。对于 .NET Core 项目，编辑项目文件就像在 **解决方案资源管理器** 中双击项目文件（或在 **解决方案资源管理器** 中右键单击项目文件并选择“编辑项目文件”）一样简单。打开文件后，通过添加 `RootNamespace` 节点来更新主 `PropertyGroup`，如下所示：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <RootNamespace>CustomNamespaces2</RootNamespace>
  </PropertyGroup>
</Project>
```

到目前为止，一切顺利。现在你已经了解了如何将自定义类型打包到组织良好的命名空间中的一些细节，让我们快速回顾一下 .NET Core 程序集的优点和格式。之后，你将深入研究创建、部署和配置自定义类库的细节。

## .NET Core 程序集的作用

.NET Core 应用程序是通过拼凑任意数量的*程序集*来构建的。简而言之，程序集是一个由 CoreCLR 托管的、带版本号的、自描述的二进制文件。现在，尽管 .NET Core 程序集与以前的 Windows 二进制文件具有相同的文件扩展名（`*.exe` 或 `*.dll`），但它们在底层与这些文件几乎没有共同之处。在解释最后那句话之前，让我们先考虑一下程序集格式提供的一些好处。



### 程序集促进代码复用

在之前章节构建控制台应用程序项目时，你可能觉得*所有*应用程序功能都包含在你正在构建的可执行程序集中。实际上，你的应用程序一直在利用始终可访问的 .NET Core 基类库中包含的众多类型。

你可能知道，*代码库*（也称为*类库*）是一个 `*.dll` 文件，其中包含供外部应用程序使用的类型。在创建可执行程序集时，你无疑会利用许多系统提供的和自定义的代码库。但请注意，代码库不一定非得采用 `*.dll` 文件扩展名。可执行程序集使用外部可执行文件中定义的类型是完全可能的（尽管并不常见）。从这个角度来看，被引用的 `*.exe` 也可以被视为代码库。

无论代码库如何打包，.NET Core 平台都允许你以语言无关的方式重用类型。例如，你可以用 C# 创建一个代码库，并在任何其他 .NET Core 编程语言中重用该库。不仅可以在不同语言间分配类型，还可以从它们派生。用 C# 定义的基类可以由用 Visual Basic 编写的类来扩展。用 F# 定义的接口可以由用 C# 定义的结构来实现，等等。关键在于，当你开始将单个庞大的可执行文件拆分成多个 .NET 程序集时，你就实现了一种*语言中立*的代码复用形式。

### 程序集建立类型边界

回想一下，类型的*完全限定名*是通过将类型的命名空间（例如 `System`）前缀到其名称（例如 `Console`）上来组成的。然而，严格来说，类型所在的程序集进一步确立了类型的标识。例如，如果你有两个名称不同的程序集（比如 `MyCars.dll` 和 `YourCars.dll`），它们都定义了一个包含名为 `SportsCar` 类的命名空间（`CarLibrary`），那么在 .NET Core 领域中，它们被视为不同的类型。

### 程序集是可版本化的单元

.NET Core 程序集被分配一个四部分的数字版本号，格式为 `<主版本>.<次版本>.<生成号>.<修订号>`。（如果你没有显式提供版本号，根据默认的 .NET Core 项目设置，程序集将自动分配版本 `1.0.0.0`。）此数字与可选的*公钥值*一起，使得同一程序集的多个版本能够在单台机器上和谐共存。正式来说，提供公钥信息的程序集被称为*强命名*。正如你将在本章中看到的，通过使用强名称，CoreCLR 能够确保代表调用客户端加载正确版本的程序集。

### 程序集是自描述的

程序集被认为是*自描述的*，部分原因是它们在程序集的*清单*中记录了其正常运行所需访问的每个外部程序集。回顾第 1 章，清单是一块描述程序集本身（名称、版本、所需的外部程序集等）的元数据。

除了清单数据之外，程序集还包含描述每个包含类型的组成（成员名称、实现的接口、基类、构造函数等）的元数据。由于程序集被如此详细地记录，CoreCLR *不*会查询 Windows 系统注册表来解析其位置（这与微软传统的 COM 编程模型大相径庭）。这种与注册表的分离是使 .NET Core 应用程序能够在 Windows 之外的其他操作系统上运行，并支持在同一台机器上运行多个 .NET Core 版本的因素之一。

正如你将在本章中发现的，CoreCLR 使用一种全新的方案来解析外部代码库的位置。

## 理解 .NET Core 程序集的格式

现在你已经了解了 .NET Core 程序集提供的几个好处，让我们换个角度，更深入地了解程序集在底层是如何组成的。从结构上讲，一个 .NET Core 程序集（`*.dll` 或 `*.exe`）包含以下元素：

- 操作系统（例如 Windows）文件头
- CLR 文件头
- CIL 代码
- 类型元数据
- 程序集清单
- 可选的嵌入资源

虽然前两个元素（操作系统和 CLR 头）是你通常可以忽略的数据块，但它们确实值得简要考虑一下。以下是每个元素的概述。

### 安装 C++ 分析工具

接下来的几节将使用一个名为 `dumpbin.exe` 的实用程序，它随 C++ 分析工具一起提供。要安装它们，请在快速搜索栏中输入 `C++ profiling tools`，然后点击提示安装这些工具，如图 16-2 所示。

![../images/340876_9_En_16_Chapter/340876_9_En_16_Fig2_HTML.jpg](img/340876_9_En_16_Fig2_HTML.jpg)

图 16-2. 从快速启动安装 C++ 分析工具

这将打开 Visual Studio 安装程序，并显示相应的组件。或者，你也可以自己启动 Visual Studio 安装程序，并选择图 16-3 所示的组件。

![../images/340876_9_En_16_Chapter/340876_9_En_16_Fig3_HTML.jpg](img/340876_9_En_16_Fig3_HTML.jpg)

图 16-3. 安装 C++ 分析工具

### 操作系统（Windows）文件头

操作系统文件头确立了程序集可以被目标操作系统（在以下示例中为 Windows）加载和操作的事实。此头部数据还标识了将由操作系统承载的应用程序类型（基于控制台、基于 GUI 或 `*.dll` 代码库）。

使用 `dumpbin.exe` 实用程序（通过开发者命令提示符）并带上 `/headers` 标志打开 `CarLibrary.dll` 文件（位于本书的仓库中或本章后面创建），如下所示：

```
dumpbin /headers CarLibrary.dll
```

这将显示程序集的操作系统头部信息（如下所示，为在 Windows 上构建时的信息）。以下是 `CarLibrary.dll` 的（部分）Windows 头部信息：

```
Dump of file carlibrary.dll
PE signature found
File Type: DLL
FILE HEADER VALUES
14C machine (x86)
3 number of sections
A6F7A030 time date stamp
0 file pointer to symbol table
0 number of symbols
E0 size of optional header
2022 characteristics
Executable
Application can handle large (>2GB) addresses
DLL
...
```

现在，请记住，绝大多数 .NET Core 程序员永远不需要关心嵌入在 .NET Core 程序集中的头部数据的格式。除非你碰巧在构建一个新的 .NET Core 语言编译器（在这种情况下你*会*关心这些信息），否则你可以愉快地忽略这些头部数据的繁琐细节。但请注意，当操作系统将二进制映像加载到内存中时，这些信息会在底层被使用。



### CLR 文件头

CLR 头是一个数据块，所有 .NET Core 程序集都必须支持（并且在 C# 编译器的帮助下确实支持）才能被 CoreCLR 托管。简而言之，此头定义了众多标志，使运行时能够理解托管文件的布局。例如，存在一些标志用于标识文件中元数据和资源的位置、程序集所针对的运行时版本、（可选的）公钥的值等。使用 `/clrheader` 标志再次执行 `dumpbin.exe`：

```
dumpbin /clrheader CarLibrary.dll
```

你将看到给定 .NET Core 程序集的内部 CLR 头信息，如下所示：

```
Dump of file CarLibrary.dll
File Type: DLL
clr Header:
48 cb
2.05 runtime version
2160 [ AB4] RVA [size] of MetaData Directory
1 flags
IL Only
0 entry point token
0 [   0] RVA [size] of Resources Directory
0 [   0] RVA [size] of StrongNameSignature Directory
0 [   0] RVA [size] of CodeManagerTable Directory
0 [   0] RVA [size] of VTableFixups Directory
0 [   0] RVA [size] of ExportAddressTableJumps Directory
0 [   0] RVA [size] of ManagedNativeHeader Directory
Summary
2000 .reloc
2000 .rsrc
2000 .text
```

再次强调，作为 .NET Core 开发者，你无需关心程序集 CLR 头信息的繁琐细节。只需理解每个 .NET Core 程序集都包含这些数据，当映像数据加载到内存时，.NET Core 运行时会在后台使用这些数据。现在，请将注意力转向一些在日常编程任务中更有用的信息。

### CIL 代码、类型元数据和程序集清单

从核心上讲，程序集包含 CIL 代码，正如你所记得的，这是一种与平台和 CPU 无关的中间语言。在运行时，内部的 CIL 会根据平台和 CPU 特定的指令，使用即时（JIT）编译器进行即时编译。鉴于这种设计，.NET Core 程序集确实可以在各种架构、设备和操作系统上执行。（虽然不了解 CIL 编程语言的细节你也能快乐且高效地工作，但第 19 章将介绍 CIL 的语法和语义。）

程序集还包含元数据，这些元数据完整描述了所含类型的格式，以及此程序集引用的外部类型的格式。.NET Core 运行时使用这些元数据来解析二进制文件中类型（及其成员）的位置、在内存中布局类型，并促进远程方法调用。在第 17 章研究反射服务时，你将了解 .NET 元数据格式的详细信息。

程序集还必须包含一个关联的*清单*（也称为*程序集元数据*）。清单记录了程序集中的每个*模块*，确立了程序集的版本，并记录了当前程序集引用的任何*外部*程序集。正如你将在本章中看到的，CLR 在定位外部程序集引用的过程中广泛使用了程序集的清单。

### 可选的程序集资源

最后，.NET Core 程序集可能包含任意数量的嵌入资源，例如应用程序图标、图像文件、声音片段或字符串表。事实上，.NET Core 平台支持*附属程序集*，这些程序集只包含本地化资源。如果你希望根据特定区域性（英语、德语等）划分资源以构建国际化软件，这会非常有用。构建附属程序集的主题不在本书讨论范围内。如果你感兴趣，请查阅 .NET Core 文档以了解附属程序集和本地化的信息。

## 类库与控制台应用程序

到目前为止，本书中的示例几乎都是 .NET Core 控制台应用程序。如果你是一位当前的 .NET 开发者，这些应用程序与 .NET 控制台应用程序类似，主要区别在于配置过程（将在后面介绍），当然，还有它们运行在 .NET Core 上。控制台应用程序有一个单一的入口点（`Main`），可以与控制台交互，并且可以直接从操作系统启动。.NET Core 与 .NET 控制台应用程序的另一个区别是，.NET Core 中的控制台应用程序是使用 .NET Core 应用程序主机启动的，而不是*直接*从操作系统启动。

另一方面，类库没有入口点，因此无法直接启动。它们用于封装逻辑、自定义类型等，并被其他类库和/或控制台应用程序引入（称为引用）。换句话说，类库用于包含“ .NET Core 程序集的作用”一节中讨论的内容。

## .NET Standard 与 .NET Core 类库

.NET Core 类库运行在 .NET Core 上，而 .NET 类库运行在 .NET 上。这相当直接。然而，这存在一个问题。假设你的组织有一个庞大的 .NET 代码库，你和你的团队可能已经开发了多年。你和你的团队多年来构建的应用程序可能利用了大量的共享代码。也许是集中式日志记录、报告或特定领域的功能。

现在，你（和你的组织）希望将所有新开发迁移到 .NET Core。那些共享代码怎么办？用 .NET Core 全部重写已经够糟糕了，但这还意味着你必须支持两个版本（一个在 .NET 中，一个在 .NET Core 中）。这会使生产力陷入停滞。

幸运的是，.NET Core 的构建者考虑到了这种情况。.NET Standard 是一种新型的类库项目，随 .NET Core 一起引入，可以被 .NET 以及 .NET Core 应用程序引用。

每个 .NET Standard 版本都定义了一组所有 .NET 版本（.NET、.NET Core、Xamarin 等）必须支持的通用 API，以符合该标准。例如，如果你将类库构建为 .NET Standard 2.0 项目，它可以被 .NET 4.61+ 和 .NET Core 2.0+（以及各种版本的 Xamarin、Mono、通用 Windows 平台和 Unity）引用。

这意味着你可以将代码从 .NET 类库迁移到 .NET Standard 2.0 类库中，并且它们可以被 .NET Core 和 .NET 应用程序共享。这比支持同一代码的重复副本（每个框架一个）要好得多。

如果这听起来好得令人难以置信，那么确实有一个问题。每个 .NET Standard 版本代表了这些框架的最小公分母。这意味着版本越低，你在类库中能做的事情就越少。虽然 .NET Core 3.1 可以引用 .NET Standard 2.0 库，但你无法在 .NET Standard 2.0 库中使用大量的 C# 8 功能。你必须使用 .NET Standard 2.1 才能获得完整的 C# 8 支持。而 .NET 4.8（原始 .NET 框架的最新/最终版本）只支持到 .NET Standard 2.0。

这仍然是在较新应用程序中利用现有代码的好机制，但并非万能药。



## 配置应用程序

虽然可以将 .NET Core 应用程序所需的所有信息都保存在源代码中，但在大多数重要的应用程序中，能够在运行时更改某些值至关重要。这通常通过随应用程序一起提供的配置文件来完成。

**注意：** 之前的 .NET 框架主要依赖名为 `app.config`（对于 ASP.NET 应用程序则为 `web.config`）的 XML 文件。虽然仍可使用基于 XML 的配置文件，但配置 .NET Core 应用程序的主要方法是使用 JSON（JavaScript 对象表示法）文件，如本节所示。配置将在 WPF 和 ASP.NET Core 的章节中深入讨论。

为了演示这个过程，创建一个名为 `FunWithConfiguration` 的新 .NET Core 控制台应用程序。将以下包引用添加到你的项目中：

```
dotnet add package Microsoft.Extensions.Configuration.Json
```

这会将基于 JSON 文件的 .NET Core 配置子系统（及其依赖项）的引用添加到你的项目中。要利用这一点，首先在你的项目中添加一个名为 `appsettings.json` 的新 JSON 文件。更新项目文件，确保在构建项目时该文件始终被复制到输出目录：

```
Always
```

最后，将文件更新为以下内容：

```
{
"CarName": "Suzy"
}
```

**注意：** 如果你不熟悉 JSON，它是一种名称-值对格式，每个对象用花括号括起来。整个文件被读取为一个对象，子对象也用花括号标记。在本书后面，你将处理更复杂的 JSON 文件。

最后一步是读取配置文件并获取 `CarName` 值。将 `Program.cs` 中的 `using` 语句更新为以下内容：

```
using System;
using System.IO;
using Microsoft.Extensions.Configuration;
```

将 `Main` 方法更新为以下内容：

```
static void Main(string[] args)
{
IConfiguration config = new ConfigurationBuilder()
.SetBasePath(Directory.GetCurrentDirectory())
.AddJsonFile("appsettings.json", true, true)
.Build();
}
```

新的配置系统从 `ConfigurationBuilder` 开始。这允许你添加多个文件、设置属性（例如配置文件的位置），然后最终将配置构建到 `IConfiguration` 的实例中。

一旦你有了 `IConfiguration` 的实例，就可以像在 .NET 4.8 中那样调用它。将以下内容添加到 `Main` 方法的末尾，当你运行应用程序时，你将看到该值被写入控制台：

```
Console.WriteLine($"我的汽车名字是 {config["CarName"]}");
Console.ReadLine();
```

除了 JSON 文件之外，还有用于支持环境变量、Azure Key Vault、命令行参数等的配置包。有关更多信息，请参考 .NET Core 文档。

### 构建和使用 .NET Core 类库

为了开始探索 .NET Core 类库的世界，你首先将创建一个包含少量公共类型的 `*.dll` 程序集（名为 `CarLibrary`）。虽然你可以使用 Visual Studio 创建新项目（如第 2 章所示），但 .NET Core 命令行界面 (CLI) 也可用于创建项目和解决方案、将项目添加到解决方案、在项目之间添加引用以及将 NuGet 包添加到项目。并且它适用于 .NET Core 支持的所有操作系统（Windows、macOS、Linux）。

要开始使用 CLI，请在硬盘上为项目创建一个新目录。在此目录中打开一个命令窗口，然后输入以下命令（全部在一行上）：

```
dotnet new classlib -f netcoreapp3.1 -n CarLibrary -o CarLibrary
```

这将在名为 `CarLibrary` 的子目录（`-o`）中创建一个名为 `CarLibrary`（`-n`）的新 .NET Core 3.1（`-f`）类库。输出（`-o`）位置是可选的——如果省略，项目将创建在与项目名称同名的子目录中。使用 CLI 和 Visual Studio 的一个区别是，Visual Studio（默认情况下）在创建项目的同时会创建一个新的解决方案文件（并且与第一个项目同名，除非你更改它）。要使用 CLI 创建解决方案文件，请输入以下命令：

```
dotnet new sln -n FunWithClassLibraries
```

这将创建一个名为（`-n`）`FunWithClassLibraries` 的新解决方案。下一步是将 `CarLibrary` 项目添加到 `FunWithClassLibraries` 解决方案中。为此，请输入以下命令：

```
dotnet sln add CarLibrary
```

这会将名为 `CarLibrary` 的项目添加到运行该命令的同一目录中的解决方案文件中。

**注意：** .NET Core CLI 有一个非常好的帮助系统。要获取任何命令的帮助，请在命令后添加 `-h`。例如，要查看所有列出的模板，请键入 `dotnet new -h`。要获取有关创建类库的更多信息，请键入 `dotnet new classlib -h`。

现在你已经创建了项目和解决方案，可以在 Visual Studio（或 Visual Studio Code）中打开它来开始构建类。打开解决方案后，删除自动生成的文件 `Class1.cs`。

你的汽车库的设计从一个名为 `Car` 的抽象基类开始，该类通过自动属性语法定义了各种状态数据。该类还有一个名为 `TurboBoost()` 的抽象方法，该方法使用一个自定义枚举（`EngineState`）来表示汽车发动机的当前状态。在你的项目中插入一个新的 C# 类文件，命名为 `Car.cs`，其中包含以下代码：

```
using System;
namespace CarLibrary
{
// 表示发动机的状态。
public enum EngineState
{
EngineAlive,
EngineDead
}
// 层次结构中的抽象基类。
public abstract class Car
{
public string PetName {get; set;}
public int CurrentSpeed {get; set;}
public int MaxSpeed {get; set;}
protected EngineState State = EngineState.EngineAlive;
public EngineState EngineState => State;
public abstract void TurboBoost();
public Car(){}
public Car(string name, int maxSpeed, int currentSpeed)
{
PetName = name;
MaxSpeed = maxSpeed;
CurrentSpeed = currentSpeed;
}
}
}
```

现在假设你有两个名为 `MiniVan` 和 `SportsCar` 的 `Car` 类型的直接子类。每个子类都通过控制台消息显示适当的文本来重写抽象的 `TurboBoost()` 方法。在你的项目中插入两个新的 C# 类文件，分别命名为 `MiniVan.cs` 和 `SportsCar.cs`。用相关代码更新每个文件中的代码：

```
//SportsCar.cs
using System;
namespace CarLibrary
{
public class SportsCar : Car
{
public SportsCar(){ }
public SportsCar(
string name, int maxSpeed, int currentSpeed)
: base (name, maxSpeed, currentSpeed){ }
public override void TurboBoost()
{
Console.WriteLine("全速冲刺！越快越好...");
}
}
}
//MiniVan.cs
using System;
namespace CarLibrary
{
public class MiniVan : Car
{
public MiniVan(){ }
public MiniVan(
string name, int maxSpeed, int currentSpeed)
: base (name, maxSpeed, currentSpeed){ }
public override void TurboBoost()
{
// 小型货车涡轮增压能力很差！
State = EngineState.EngineDead;
Console.WriteLine("哎呀！你的发动机缸体爆炸了！");
}
}
}
```



#### 探索清单

在客户端应用程序使用 `CarLibrary.dll` 之前，我们先来看看代码库在底层是如何组成的。假设你已经编译了这个项目，并对编译后的程序集运行了 `ildasm.exe`。如果你没有 `ildasm.exe`（本书前面已介绍过），它也可以在本章 16 的仓库目录中找到。

反汇编结果的清单部分以 `// Metadata version: 4.0.30319` 开头。紧随其后的是该类库所需的所有外部程序集列表，如下所示：

```
// Metadata version: v4.0.30319
.assembly extern System.Runtime
{
.publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
.ver 4:2:2:0
}
.assembly extern System.Diagnostics.Debug
{
.publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
.ver 4:1:2:0
}
.assembly extern System.Console
{
.publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
.ver 4:1:2:0
}
```

每个 `.assembly extern` 块都由 `.publickeytoken` 和 `.ver` 指令限定。仅当程序集配置了*强名称*时，才会出现 `.publickeytoken` 指令（有关强名称的更多详细信息，请参阅本章后面的“理解强名称”一节）。而 `.ver` 标记（当然）定义了被引用程序集的数字版本标识符。

在外部引用之后，你会看到许多 `.custom` 标记，它们标识了程序集级别的属性（有些是系统生成的，但也包括版权信息、公司名称、程序集版本等）。以下是这部分清单数据的一个（非常）简略的片段：

```
.assembly CarLibrary
{
...
.custom instance void ... TargetFrameworkAttribute ...
.custom instance void ... AssemblyCompanyAttribute ...
.custom instance void ... AssemblyConfigurationAttribute ...
.custom instance void ... AssemblyFileVersionAttribute ...
.custom instance void ... AssemblyProductAttribute ...
.custom instance void ... AssemblyTitleAttribute ...
.module CarLibrary.dll
```

这些设置可以通过 Visual Studio 属性页面进行设置，也可以通过编辑项目文件并添加正确的元素来设置。要在 Visual Studio 中编辑，请在解决方案资源管理器中右键单击项目，选择“属性”，然后导航到窗口左侧栏中的“包”菜单。这将弹出如图 16-4 所示的对话框窗口。

![../images/340876_9_En_16_Chapter/340876_9_En_16_Fig4_HTML.jpg](img/340876_9_En_16_Fig4_HTML.jpg)

图 16-4. 使用 Visual Studio 的属性窗口编辑程序集信息

另一种向程序集添加元数据的方法是直接在 `*.csproj` 项目文件中进行。以下对项目文件中主 `PropertyGroup` 的更新，与填写图 16-4 中所示表单的效果相同。

```
netcoreapp3.1
Copyright 2017
Phil Japikse
Apress
Pro C# 8
CarLibrary
This is an awesome library for cars.
1.0.0.1
1.0.0.2
1.0.0.3

```

注意

不必担心图 16-4 中的其余条目。我将在本章后面介绍如何从程序集生成 NuGet 包。

#### 探索 CIL

回想一下，程序集不包含特定于平台的指令；相反，它包含与平台无关的通用中间语言（CIL）指令。当 .NET Core 运行时将程序集加载到内存中时，底层的 CIL 会被编译（使用 JIT 编译器）成目标平台能够理解的指令。例如，`SportsCar` 类的 `TurboBoost()` 方法由以下 CIL 表示：

```
.method public hidebysig virtual instance void  TurboBoost() cil managed
{
.maxstack  8
IL_0000:  nop
IL_0001:  ldstr "Ramming speed! Faster is better..."
IL_0006:  call  void [System.Console]System.Console::WriteLine(string)
IL_000b:  nop
IL_000c:  ret
}
// end of method SportsCar::TurboBoost
```

大多数 .NET Core 开发人员日常不需要深入了解 CIL 的细节。第 19 章将提供更多关于其语法和语义的详细信息，这在构建需要高级服务（如运行时构造程序集）的更复杂应用程序时会很有帮助。

#### 探索类型元数据

在构建使用自定义 .NET 库的应用程序之前，先检查一下 `CarLibrary.dll` 程序集中类型的元数据。例如，以下是 `EngineState` 枚举的 `TypeDef`：

```
TypeDef #1 (02000002)

TypDefName: CarLibrary.EngineState  (02000002)
Flags     : [Public] [AutoLayout] [Class] [Sealed] [AnsiClass]  (00000101)
Extends   : 0100000E [TypeRef] System.Enum
Field #1 (04000001)

Field Name: value__ (04000001)
Flags     : [Public] [SpecialName] [RTSpecialName]  (00000606)
CallCnvntn: [FIELD]
Field type:  I4
Field #2 (04000002)

Field Name: EngineAlive (04000002)
Flags     : [Public] [Static] [Literal] [HasDefault]  (00008056)
DefltValue: (I4) 0
CallCnvntn: [FIELD]
Field type:  ValueClass CarLibrary.EngineState
Field #3 (04000003)

Field Name: EngineDead (04000003)
Flags     : [Public] [Static] [Literal] [HasDefault]  (00008056)
DefltValue: (I4) 1
CallCnvntn: [FIELD]
Field type:  ValueClass CarLibrary.EngineState
```

正如下一章所解释的，程序集的元数据是 .NET Core 平台的一个重要元素，并且是众多技术（对象序列化、后期绑定、可扩展应用程序等）的支柱。无论如何，既然你已经了解了 `CarLibrary.dll` 程序集的内部结构，就可以构建一些使用你类型的客户端应用程序了。



#### 构建 C# 客户端应用程序

由于 `CarLibrary` 中的每个类型都使用 `public` 关键字声明，因此其他 .NET Core 应用程序也可以使用它们。回想一下，你也可以使用 C# 的 `internal` 关键字定义类型（实际上，这是 C# 的默认访问模式）。内部类型只能由定义它们的程序集使用。外部客户端既不能看到也不能创建标记有 `internal` 关键字的类型。

**注意**

此规则的例外情况是，当程序集使用 `InternalsVisibleTo` 属性（稍后会介绍）显式允许另一个程序集访问时。

要使用库的功能，请在包含 `CarLibrary` 的同一解决方案中创建一个名为 `CSharpCarClient` 的新 C# 控制台应用程序项目。同样，你可以使用 Visual Studio（右键单击解决方案，选择“添加”➤“新建项目”）或使用命令行（三行命令，分别执行）来完成此操作。

```
dotnet new console -n CSharpCarClient -f netcoreapp3.1
dotnet add CSharpCarClient reference CarLibrary
dotnet sln add CSharpCarClient
```

上述命令创建了控制台应用程序，为新项目添加了对 `CarLibrary` 项目的项目引用，并将其添加到你的解决方案中。

**注意**

`add reference` 命令创建的是*项目*引用。这对于开发很方便，因为 `CSharpCarClient` 将始终使用最新版本的 `CarLibrary`。你也可以*直接*引用程序集。直接引用是通过引用已编译的类库来创建的。

如果你仍在 Visual Studio 中打开解决方案，你会注意到新项目会出现在解决方案资源管理器中，无需你进行任何干预。

最后要做的更改是，在解决方案资源管理器中右键单击 `CSharpCarClient`，然后选择“设置为启动项目”。如果你没有使用 Visual Studio，可以通过在项目目录中执行 `dotnet run` 来运行新项目。

**注意**

你也可以在 Visual Studio 中设置项目引用：在解决方案资源管理器中右键单击 `CSharpCarClient` 项目，选择“添加”➤“引用”，然后从项目节点中选择 `CarLibrary` 项目。

此时，你可以构建客户端应用程序以使用外部类型。按如下方式更新你的初始 C# 文件：

```
using System;
// 不要忘记导入 CarLibrary 命名空间！
using CarLibrary;
namespace CSharpCarClient
{
public class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** C# CarLibrary 客户端应用程序 *****");
// 制造一辆跑车。
SportsCar viper = new SportsCar("Viper", 240, 40);
viper.TurboBoost();
// 制造一辆小型货车。
MiniVan mv = new MiniVan();
mv.TurboBoost();
Console.WriteLine("完成。按任意键终止");
Console.ReadLine();
}
}
}
```

这段代码看起来与本书迄今为止开发的其他应用程序的代码类似。唯一值得注意的是，C# 客户端应用程序现在正在使用在单独的自定义库中定义的类型。运行你的程序并验证你是否看到了消息显示。

你可能想知道在引用 `CarLibrary` 项目时究竟发生了什么。当建立*项目引用*时，解决方案的构建顺序会被调整，以便先构建依赖项目（本例中为 `CarLibrary`），然后将该构建的输出复制到父项目（`CSharpCarLibrary`）的输出目录中。编译后的客户端库引用了编译后的类库。当客户端项目重新构建时，依赖库也会重新构建，并且新版本会再次复制到目标文件夹。

当建立*直接引用*时，编译后的库也会被复制到客户端库的输出目录中，但这是在建立引用时进行的。.NET Core 框架会监视编译后的程序集，如果它发生变化，新副本会被复制到目标文件夹。但是，如果客户端项目被重新构建，它不会重新构建依赖项目。简而言之，如果你正在开发依赖库（对于任何重要的软件项目来说可能都是如此），最好引用项目而不是项目输出。

**注意**

如果你使用的是 Visual Studio，可以单击解决方案资源管理器中的“显示所有文件”按钮，你将看到所有输出文件，并验证编译后的 `CarLibrary` 是否存在。

#### 构建 Visual Basic 客户端应用程序

回想一下，.NET Core 平台允许开发人员跨编程语言共享编译后的代码。为了说明 .NET Core 平台的语言无关特性，让我们创建另一个控制台应用程序项目（`VisualBasicCarClient`），这次使用 Visual Basic（请注意，每个命令都是一行命令）：

```
dotnet new console -n VisualBasicCarClient -f netcoreapp3.1 -lang vb
dotnet add VisualBasicCarClient reference CarLibrary
dotnet sln add VisualBasicCarClient
```

与 C# 类似，Visual Basic 允许你列出当前文件中使用的每个命名空间。但是，Visual Basic 提供的是 `Imports` 关键字，而不是 C# 的 `using` 关键字，因此请在 `Program.vb` 代码文件中添加以下 `Imports` 语句：

```
Imports CarLibrary
Module Program
Sub Main()
End Sub
End Module
```

请注意，`Main()` 方法是在 Visual Basic 模块类型中定义的。简而言之，模块是 Visual Basic 用于定义只能包含静态方法的类的一种表示法（很像 C# 的静态类）。无论如何，要使用 Visual Basic 的语法来使用 `MiniVan` 和 `SportsCar` 类型，请按如下方式更新你的 `Main()` 方法：

```
Sub Main()
Console.WriteLine("***** VB CarLibrary 客户端应用程序 *****")
' 局部变量使用 Dim 关键字声明。
Dim myMiniVan As New MiniVan()
myMiniVan.TurboBoost()
Dim mySportsCar As New SportsCar()
mySportsCar.TurboBoost()
Console.ReadLine()
End Sub
```

当你编译并运行应用程序时（确保在 Visual Studio 中将 `VisualBasicCarClient` 设置为启动项目），你将再次看到一系列消息框显示。此外，这个新的客户端应用程序在 `bin\Debug\netcoreapp3.1` 文件夹下拥有自己的 `CarLibrary.dll` 本地副本。

#### 跨语言继承的实际应用

.NET Core 开发的一个诱人方面是*跨语言继承*的概念。为了说明这一点，让我们创建一个新的 Visual Basic 类，该类派生自 `SportsCar`（它是用 C# 编写的）。首先，向当前的 Visual Basic 应用程序添加一个新的类文件（通过选择“项目”➤“添加类”菜单选项），并将其命名为 `PerformanceCar.vb`。通过使用 `Inherits` 关键字从 `SportsCar` 类型派生来更新初始类定义。然后，使用 `Overrides` 关键字重写抽象的 `TurboBoost()` 方法，如下所示：

```
Imports CarLibrary
' 这个 VB 类派生自 C# 的 SportsCar。
Public Class PerformanceCar
Inherits SportsCar
Public Overrides Sub TurboBoost()
Console.WriteLine("零到百公里加速仅需酷炫的 4.8 秒...")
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

请注意，`dreamCar` 对象能够调用继承链中的任何公共成员（例如 `PetName` 属性），无论基类是在完全不同的语言和完全不同的程序集中定义的！以语言无关的方式跨程序集边界扩展类的能力是 .NET 开发周期的一个自然方面。这使得可以轻松使用那些不希望用 C# 构建共享代码的个人所编写的编译后代码。



#### 将内部类型暴露给其他程序集

如前所述，内部类仅对定义它们的项目中的其他对象可见。侧边栏注释曾暗示过此规则存在一个例外，现在正是探究这个例外的时候。

首先，在 `CarLibrary` 项目中添加一个名为 `MyInternalClass` 的新类，并将代码更新如下：

```
namespace CarLibrary
{
internal class MyInternalClass
{
}
}
```

**注意：** 为什么要暴露内部类型？这通常是为了进行单元测试和集成测试。开发者希望能够测试他们的代码，但又不一定需要将其暴露到程序集边界之外。

##### 使用程序集特性

第 17 章将深入介绍特性，但现在，请打开 `CarLibrary` 项目中的 `Car.cs` 类，并添加以下特性和 using 语句：

```
using System.Runtime.CompilerServices;
[assembly:InternalsVisibleTo("CSharpCarClient")]
namespace CarLibrary
{
}
```

`InternalsVisibleTo` 特性接收一个项目名称，该项目被允许查看设置了该特性的类。请注意，其他项目不能“请求”此权限；它必须由持有内部类型的项目授予。

**注意：** 早期版本的 .NET 使用了 `AssemblyInfo.cs` 类，该类在 .NET Core 中仍然存在，但它是自动生成的，不供开发者使用。

现在，你可以通过向 `Main` 方法添加以下代码来更新 `CSharpCarClient` 项目：

```
var internalClassInstance = new MyInternalClass();
```

这可以完美运行。现在尝试在 `VisualBasicCarClient` 的 `Main` 方法中执行相同操作：

```
'Will not compile
'Dim internalClassInstance = New MyInternalClass()
```

由于 `VisualBasicCarClient` 库未被授予查看内部类型的权限，因此上一行代码将无法编译。

##### 使用项目文件

实现相同目的的另一种方法（可以说更像是 .NET Core 的方式）是利用 .NET Core 项目文件中的更新功能。

注释掉你刚刚添加的特性，然后打开 `CarLibrary` 的项目文件。在项目文件中添加以下 `ItemGroup`：

```
<ItemGroup>
    <InternalsVisibleTo Include="CSharpCarClient" />
</ItemGroup>
```

这与在类上使用特性达到的效果相同，并且在我看来，这是一个更好的解决方案，因为其他开发者可以直接在项目文件中看到它，而不必知道在整个项目中到哪里去寻找。

## NuGet 与 .NET Core

NuGet 是 .NET 和 .NET Core 的包管理器。它是一种以 .NET Core 应用程序能够理解的格式共享软件的机制，也是加载 .NET Core 及其相关框架组件（如 ASP.NET Core、EF Core 等）的默认机制。许多组织将其用于横切关注点（如日志记录和错误报告）的标准程序集打包成 NuGet 包，供其业务线应用程序使用。

### 使用 NuGet 打包程序集

为了演示这一点，我们将把 `CarLibrary` 打包成一个 NuGet 包，然后从两个客户端应用程序中引用它。

**注意：** 在本章的代码仓库中，有另一个解决方案（`FunWithNuGet`）可供你在此部分使用。

可以从项目的属性页面访问 NuGet 包属性。右键单击 `CarLibrary` 项目并选择“属性”。导航到“包”页面，查看我们之前为自定义程序集输入的值。还可以为 NuGet 包设置其他属性（例如，接受许可协议、项目信息，如 URL 和仓库位置）。

对于此示例，除了选中“在构建时生成 NuGet 包”复选框外，我们不需要设置任何其他属性。这将导致每次构建软件时都重新生成包。默认情况下，包将创建在 `bin/Debug` 或 `bin/Release` 文件夹中，具体取决于选择的配置。

也可以从命令行创建包，并且 CLI 提供了比 Visual Studio 更多的选项。例如，要构建包并将其放置到名为 `Publish` 的目录中，请在 `CarLibrary` 项目目录中输入以下命令。第一个命令构建程序集，第二个命令打包 NuGet 包。

```
dotnet build -c Release
dotnet pack -o .\Publish -c Debug
```

**注意：** `Debug` 是默认配置，因此并非必需，但包含在此处是为了明确意图。

现在，`CarLibrary.1.0.0.3.nupkg` 文件位于 `Publish` 目录中。要查看其内容，请使用任何 Zip 工具（如 7-Zip）打开该文件，你可以看到全部内容，其中包括程序集以及额外的元数据。

### 引用 NuGet 包

你可能想知道前面示例中添加的包实际上来自哪里。NuGet 包的位置由一个名为 `NuGet.Config` 的基于 XML 的文件控制。在 Windows 上，此文件位于 `%appdata%\NuGet` 目录中。这是主文件。打开它，你会看到几个包源：

上面的文件列表显示了两个源。第一个指向 `NuGet.org`，这是世界上最大的 NuGet 包仓库。第二个位于你的本地驱动器上，被 Visual Studio 用作包的缓存。

需要注意的重要事项是，`NuGet.Config` 文件是*累加*的。要在不更改整个系统列表的情况下添加其他源，你可以添加额外的 `NuGet.Config` 文件。每个文件对其所在的目录以及任何子目录都有效。在解决方案目录中添加一个名为 `NuGet.Config` 的新文件，并将其内容更新为：

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="local" value=".\Publish" />
  </packageSources>
</configuration>
```

从 `CSharpCarClient` 和 `VisualBasicCarClient` 项目中移除项目引用，然后像这样添加包引用（从解决方案目录执行）：

```
dotnet add CSharpCarClient package CarLibrary
dotnet add VisualBasicCarClient package CarLibrary
```

设置好引用后，构建解决方案并查看目标目录（`bin\Debug\newcoreapp3.1`）中的输出，你会看到该目录中有 `CarLibrary.dll`，而没有 `CarLibrary.nupkg` 文件。这是因为 .NET Core 会解压内容，并将包含的程序集添加为直接引用。

现在，将其中一个客户端设置为启动项目并运行应用程序，它的工作方式与之前完全相同。

接下来，将 `CarLibrary` 的版本号更新为 `1.0.0.4`，并重新打包。在 `Publish` 目录中，现在有两个 `CarLibrary` NuGet 包。如果你重新运行添加包的命令，项目将更新为使用新版本。如果更倾向于旧版本，`add package` 命令允许为特定包指定版本号。



## .NET Core 如何定位程序集

到目前为止，本书中你构建的所有程序集都是直接相关的（除了刚刚完成的 NuGet 示例）。你要么添加了项目引用，要么在项目之间添加了直接引用。在这些情况下（以及 NuGet 示例中），依赖的程序集都会被直接复制到客户端应用程序的目标目录中。定位依赖程序集不成问题，因为它们就存放在需要它们的应用程序旁边的磁盘上。

但 .NET Core 框架本身呢？这些程序集是如何定位的？早期版本的 .NET 将框架文件安装到全局程序集缓存（GAC）中，所有 .NET 应用程序都知道如何定位这些框架文件。

然而，GAC 阻碍了 .NET Core 的并行能力，因此不存在单一的运行时和框架文件仓库。相反，构成框架的文件按版本分隔，一起安装在 `C:\Program Files\dotnet`（在 Windows 上）。根据应用程序的版本（在 `csproj` 文件中指定），必要的运行时和框架文件会从指定版本的目录中加载到应用程序中。

具体来说，当启动某个版本的运行时，运行时宿主会提供一组*探测路径*，用于查找应用程序的依赖项。共有五个探测属性（每个都是可选的），如表 16-1 所列。

**表 16-1.** 应用程序探测属性

| 选项 | 含义 |
| --- | --- |
| `TRUSTED_PLATFORM_ASSEMBLIES` | 平台和应用程序程序集文件路径列表 |
| `PLATFORM_RESOURCE_ROOTS` | 用于搜索附属资源程序集的目录路径列表 |
| `NATIVE_DLL_SEARCH_DIRECTORIES` | 用于搜索非托管（本机）库的目录路径列表 |
| `APP_PATHS` | 用于搜索托管程序集的目录路径列表 |
| `APP_NI_PATHS` | 用于搜索托管程序集的本机映像的目录路径列表 |

要查看这些属性的默认路径，请创建一个名为 `FunWithProbingPaths` 的新 .NET Core 控制台应用程序。将 `Main` 方法更新为以下内容：

```csharp
static void Main(string[] args)
{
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
}
```

运行此应用程序时，你会看到绝大多数值来自 `TRUSTED_PLATFORM_ASSEMBLIES` 变量。除了为此项目在目标目录中创建的程序集之外，你还会看到来自当前运行时目录 `C:\Program Files\dotnet\shared\Microsoft.NETCore.App\3.1.2`（你的版本号可能不同）的基础类库列表。

你的应用程序直接引用的每个文件，以及应用程序所需的任何运行时文件，都会被添加到该列表中。运行时库列表由一个或多个随 .NET Core 运行时加载的 `*.deps.json` 文件填充。SDK（用于构建软件）和运行时（用于运行软件）的安装目录中有多个此类文件。在我们的简单示例中，唯一使用的文件是 `Microsoft.NETCore.App.deps.json`。

随着应用程序复杂度的增加，`TRUSTED_PLATFORM_ASSEMBLIES` 中的文件列表也会增长。例如，如果你添加对 `Microsoft.EntityFrameworkCore` 包的引用，所需程序集的列表就会增加。为了演示这一点，请在包管理器控制台（与 `*.csproj` 文件相同的目录中）输入以下命令：

```
dotnet add package Microsoft.EntityFrameworkCore
```

添加包后，重新运行应用程序，注意列出的文件数量增加了多少。即使你只添加了一个新引用，`Microsoft.EntityFrameworkCore` 包也有其自身的依赖项，这些依赖项会被添加到受信任的文件列表中。

## 本章小结

本章探讨了 .NET Core 类库（即 .NET `*.dll` 文件）的作用。如你所见，类库是包含旨在跨各种项目重用的逻辑的 .NET Core 二进制文件。

你学习了将类型划分到 .NET Core 命名空间的细节，以及 .NET Core 和 .NET Standard 之间的区别，开始接触应用程序配置，并深入研究了类库的组成。最后，你学习了如何使用 NuGet 打包应用程序。

