# 14. 构建和配置类库

在本书的前四个部分中，你已经创建了许多“独立”的可执行应用程序，其中所有编程逻辑都打包在单个可执行文件（`*.exe`）中。这些可执行程序集主要使用了 .NET 核心类库 `mscorlib.dll`。虽然一些简单的 .NET 程序可能仅使用 .NET 基类库就能构建，但很可能你（或你的队友）会经常需要将可重用的编程逻辑隔离到自定义类库（`*.dll` 文件）中，以便在应用程序之间共享。

在本章中，你将学习将类型打包到自定义代码库中的各种方法。首先，你将了解将类型划分到 .NET 命名空间的细节。之后，你将研究 Visual Studio 的类库项目模板，并学习私有程序集和共享程序集之间的区别。

接下来，你将深入探讨 .NET 运行时如何解析程序集的位置，并了解全局程序集缓存、XML 应用程序配置文件（`*.config` 文件）、发行者策略程序集以及 `System.Configuration` 命名空间。

### 定义自定义命名空间

在深入探讨库部署和配置的细节之前，首要任务是学习将自定义类型打包到 .NET 命名空间中的细节。到目前为止，在本书中，你一直在构建利用 .NET 世界中现有命名空间（特别是 `System`）的小型测试程序。然而，当你构建包含许多类型的大型应用程序时，将相关类型分组到自定义命名空间中会很有帮助。在 C# 中，这是通过使用 `namespace` 关键字来实现的。在创建 .NET `*.dll` 程序集时，显式定义自定义命名空间甚至更为重要，因为其他开发者需要引用该库并导入你的自定义命名空间才能使用你的类型。

为了直接研究这些问题，首先创建一个名为 `CustomNamespaces` 的控制台应用程序项目。现在，假设你正在开发一组几何类，名为 `Square`、`Circle` 和 `Hexagon`。鉴于它们的相似性，你希望将它们分组到 `CustomNamespaces.exe` 程序集内一个名为 `MyShapes` 的独特命名空间中。你有两种基本方法。首先，你可以选择在单个 C# 文件（`ShapesLib.cs`）中定义所有类，如下所示：

```
// ShapesLib.cs
using System;
namespace MyShapes
{
    // Circle 类
    public class Circle { /* 有趣的成员... */ }
    // Hexagon 类
    public class Hexagon { /* 更有趣的成员... */ }
    // Square 类
    public class Square { /* 更有趣的成员... */ }
}
```

虽然 C# 编译器对包含多个类型的单个 C# 代码文件没有问题，但当你想要在新项目中重用类定义时，这可能会很麻烦。例如，假设你正在构建一个新项目，并且只需要使用 `Circle` 类。如果所有类型都定义在一个代码文件中，你或多或少会被迫使用整个集合。因此，作为替代方案，你可以将单个命名空间拆分到多个 C# 文件中。为了确保每个类型都打包到同一个逻辑组中，只需将给定的类定义包裹在相同的命名空间范围内，如下所示：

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
    public class Square { /* 更有趣的方法... */ }
}
```

在这两种情况下，请注意 `MyShapes` 命名空间如何充当这些类的概念性“容器”。当另一个命名空间（例如 `CustomNamespaces`）想要使用另一个命名空间中的类型时，你可以使用 `using` 关键字，就像使用 .NET 基类库的命名空间一样，如下所示：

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

对于这个特定示例，假设定义 `MyShapes` 命名空间的 C# 文件（或多个文件）与包含 `CustomNamespaces` 命名空间定义的文件属于同一个控制台应用程序项目；换句话说，所有文件都用于编译单个 .NET 可执行程序集。如果你在外部程序集中定义了 `MyShapes` 命名空间，那么你还需要在成功编译之前添加对该库的引用。你将在本章的学习过程中了解构建使用外部库的应用程序的所有细节。

#### 使用完全限定名称解决名称冲突

从技术上讲，在引用外部命名空间中定义的类型时，并不强制要求使用 C# 的 `using` 关键字。你可以使用类型的完全限定名称，正如你可能从第 1 章回忆起的，完全限定名称就是在类型名称前加上其定义所在的命名空间。示例如下：

```
// 注意：我们不再导入 MyShapes 命名空间！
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

通常，没有必要使用完全限定名称。它不仅需要更多的按键输入，而且在代码大小或执行速度方面没有任何区别。实际上，在 CIL 代码中，类型总是使用完全限定名称来定义的。从这个角度来看，C# 的 `using` 关键字只是一个节省输入时间的工具。

然而，当使用多个包含同名类型的命名空间时，完全限定名称有助于（有时是必须的）避免潜在的名称冲突。假设你有一个名为 `My3DShapes` 的新命名空间，它定义了以下三个类，能够以惊艳的 3D 效果渲染形状：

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

#### 使用别名解决名称冲突

C# 的 `using` 关键字还允许你为类型的完全限定名称创建别名。这样做时，你定义了一个标记，在编译时该标记会被替换为类型的完整名称。定义别名提供了解决名称冲突的第二种方法。示例如下：

# C# 命名空间与程序集

```csharp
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
            // 这实际上是在创建一个 My3DShapes.Hexagon 类。
            The3DHexagon h2 = new The3DHexagon();
            ...
        }
    }
}
```

这种替代的 `using` 语法还允许你为冗长的命名空间创建别名。基类库中较长的命名空间之一是 `System.Runtime.Serialization.Formatters.Binary`，它包含一个名为 `BinaryFormatter` 的成员。如果需要，你可以像下面这样创建 `BinaryFormatter` 的实例：

```csharp
using bfHome = System.Runtime.Serialization.Formatters.Binary;
namespace MyApp
{
    class ShapeTester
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

```csharp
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

在目前阶段，无需关心 `BinaryFormatter` 类的用途（你将在第 20 章中研究这个类）。现在，只需记住 C# 的 `using` 关键字可用于为冗长的完全限定名称定义别名，或者更常见的是，用于解决在导入多个定义了同名类型的命名空间时可能出现的名称冲突。

**注意**

请注意，过度使用 C# 别名可能会导致代码库混乱。如果你团队中的其他程序员不了解你的自定义别名，他们可能会误以为这些别名指的是 .NET 基类库中的类型，当他们在 .NET Framework SDK 文档中找不到这些标记时，会感到非常困惑！

#### 创建嵌套命名空间

在组织类型时，你可以自由地在其他命名空间内定义命名空间。.NET 基类库在许多地方都这样做，以提供更深层次的类型组织。例如，`IO` 命名空间嵌套在 `System` 内，形成了 `System.IO`。如果你想创建一个包含现有 `My3DShapes` 命名空间的根命名空间，可以像下面这样更新代码：

```csharp
// 嵌套命名空间。
namespace Chapter14
{
    namespace My3DShapes
    {
        // 3D Circle 类。
        public class Circle{ }
        // 3D Hexagon 类。
        public class Hexagon{ }
        // 3D Square 类。
        public class Square{ }
    }
}
```

在许多情况下，根命名空间的作用仅仅是提供更深一层的作用域；因此，它可能不会在其作用域内直接定义任何类型（就像 `Chapter14` 命名空间的情况）。如果是这种情况，可以使用以下紧凑形式来定义嵌套命名空间：

```csharp
// 嵌套命名空间（第二种方式）。
namespace Chapter14.My3DShapes
{
    // 3D Circle 类。
    public class Circle{ }
    // 3D Hexagon 类。
    public class Hexagon{ }
    // 3D Square 类。
    public class Square{ }
}
```

既然你现在已经将 `My3DShapes` 命名空间嵌套在 `Chapter14` 根命名空间内，就需要更新所有现有的 `using` 指令和类型别名，如下所示：

```csharp
using Chapter14.My3DShapes;
using The3DHexagon = Chapter14.My3DShapes.Hexagon;
```

#### Visual Studio 的默认命名空间

最后，关于命名空间，值得一提的是，默认情况下，当你使用 Visual Studio 创建新的 C# 项目时，应用程序默认命名空间的名称将与项目名称相同。从那时起，当你通过选择 **项目 ➤ 添加新项** 菜单插入新的代码文件时，类型将自动被包裹在默认命名空间内。如果你想更改默认命名空间的名称，只需通过项目属性窗口的 **应用程序** 选项卡访问“默认命名空间”选项（见图 14-1）。

![A340876_8_En_14_Fig1_HTML.jpg](img/A340876_8_En_14_Fig1_HTML.jpg)

**图 14-1.** 配置默认命名空间

经过此更新，任何插入到项目中的新项都将被包裹在 `Chapter14.CoreLogic` 命名空间内（并且，显然，如果另一个命名空间想要使用这些类型，必须应用正确的 `using` 指令）。

到目前为止，一切顺利。既然你已经了解了如何将自定义类型打包到组织良好的命名空间中的一些细节，让我们快速回顾一下 .NET 程序集的优点和格式。之后，你将深入研究创建、部署和配置自定义类库的细节。

**源代码**

你可以在 `Chapter14` 子目录中找到 `CustomNamespaces` 项目。

### .NET 程序集的作用

.NET 应用程序是通过拼合任意数量的程序集构建而成的。简单来说，程序集是一个由 CLR 承载的、带版本号的、自描述的二进制文件。尽管 .NET 程序集与之前的 Windows 二进制文件具有相同的文件扩展名（`*.exe` 或 `*.dll`），但它们在底层与这些文件几乎没有共同之处。因此，为了给后续内容奠定基础，让我们先来了解一下程序集格式所提供的一些好处。

#### 程序集促进代码复用

在前几章构建控制台应用程序项目时，您可能会觉得所有应用程序的功能都包含在您正在构建的可执行程序集中。实际上，您的应用程序一直在利用始终可访问的 .NET 代码库 `mscorlib.dll` 中包含的众多类型（回想一下，C# 编译器会自动引用 `mscorlib.dll`），在某些示例中，还利用了 `System.Core.dll`。

您可能知道，代码库（也称为类库）是一个 `*.dll` 文件，其中包含供外部应用程序使用的类型。在创建可执行程序集时，您无疑会利用大量系统提供的和自定义的代码库来构建应用程序。但请注意，代码库不必采用 `*.dll` 文件扩展名。可执行程序集使用外部可执行文件中定义的类型是完全可能的（尽管并不常见）。从这个角度来看，被引用的 `*.exe` 也可以被视为一个代码库。

无论代码库如何打包，.NET 平台都允许您以与语言无关的方式复用类型。例如，您可以用 C# 创建一个代码库，并在任何其他 .NET 编程语言中复用该库。不仅可以跨语言分配类型，还可以跨语言派生类型。用 C# 定义的基类可以由用 Visual Basic 编写的类来扩展。用 F# 定义的接口可以由用 C# 定义的结构来实现，等等。关键在于，当您开始将一个单一的整体可执行文件拆分为多个 .NET 程序集时，您就实现了一种语言中立的代码复用形式。

#### 程序集建立类型边界

回想一下，类型的完全限定名称是通过将类型的命名空间（例如 `System`）前缀添加到其名称（例如 `Console`）前面构成的。然而，严格来说，类型所在的程序集进一步确立了类型的标识。例如，如果您有两个名称唯一的程序集（比如 `MyCars.dll` 和 `YourCars.dll`），它们都定义了一个包含名为 `SportsCar` 的类的命名空间（`CarLibrary`），那么在 .NET 领域中，它们被视为不同的类型。

#### 程序集是可版本化的单元

.NET 程序集被分配一个四部分的数字版本号，格式为 `<主版本号>.<次版本号>.<生成号>.<修订号>`。（如果您没有显式提供版本号，根据 Visual Studio 的默认项目设置，程序集将自动分配版本 `1.0.0.0`。）此数字与可选的公钥值一起，允许同一程序集的多个版本在一台机器上和谐共存。正式地说，提供公钥信息的程序集被称为强命名程序集。正如您将在本章中看到的，通过使用强名称，CLR 能够确保为调用客户端加载正确版本的程序集。

#### 程序集是自描述的

程序集被认为是自描述的，部分原因是它们记录了为了正常运行而必须访问的每个外部程序集。因此，如果您的程序集需要 `System.Windows.Forms.dll` 和 `System.Core.dll`，这将在程序集的清单中记录。回想一下第 1 章，清单是一块描述程序集本身（名称、版本、所需的外部程序集等）的元数据。

除了清单数据之外，程序集还包含描述每个包含类型的组成（成员名称、实现的接口、基类、构造函数等）的元数据。由于程序集被如此详细地记录，CLR 无需查阅 Windows 系统注册表即可解析其位置（这与微软传统的 COM 编程模型截然不同）。正如您将在本章中发现的，CLR 使用一种全新的方案来解析外部代码库的位置。

### 程序集是可配置的

程序集可以部署为“私有”或“共享”。私有程序集与使用它们的客户端应用程序位于同一目录（或可能的子目录）中。另一方面，共享程序集是旨在供单台机器上的多个应用程序使用的库，并部署到一个称为全局程序集缓存（GAC）的特定目录。

无论您如何部署程序集，您都可以自由编写基于 XML 的配置文件。使用这些配置文件，您可以指示 CLR 在特定位置“探测”程序集，为特定客户端加载所引用程序集的特定版本，或者查询本地机器上的任意目录、网络位置或基于 Web 的 URL。在本章中，您将了解更多关于 XML 配置文件的知识。

### 理解 .NET 程序集的格式

既然您已经了解了 .NET 程序集提供的几个好处，那么让我们换个角度，更好地理解程序集在底层是如何组成的。从结构上讲，一个 .NET 程序集（`*.dll` 或 `*.exe`）包含以下元素：

*   Windows 文件头

*   CLR 文件头

*   CIL 代码

*   类型元数据

*   程序集清单

*   可选的嵌入资源

虽然前两个元素（Windows 和 CLR 头）是您通常可以忽略的数据块，但它们确实值得简要考虑一下。以下是每个元素的概述。

#### Windows 文件头

Windows 文件头确立了程序集可由 Windows 系列操作系统加载和操作的事实。该头部数据还标识了将由 Windows 承载的应用程序类型（基于控制台、基于 GUI 或 `*.dll` 代码库）。如果你使用 `dumpbin.exe` 实用工具（通过 Windows 命令提示符）打开一个 .NET 程序集，并指定 `/headers` 标志，如下所示：

```
dumpbin /headers CarLibrary.dll
```

你就可以查看程序集的 Windows 头部信息。以下是稍后将在本章中构建的 `CarLibrary.dll` 程序集的（部分）Windows 头部信息（如果你想立即自行运行 `dumpbin.exe`，可以将本书中编写的任何 `*.dll` 或 `*.exe` 的名称替换 `CarLibrary.dll`）：

```
Dump of file CarLibrary.dll
PE signature found
File Type: DLL
FILE HEADER VALUES
14C machine (x86)
3 number of sections
4B37DCD8 time date stamp Sun Dec 27 16:16:56 2011
0 file pointer to symbol table
0 number of symbols
E0 size of optional header
2102 characteristics
Executable
32 bit word machine
DLL
OPTIONAL HEADER VALUES
10B magic # (PE32)
8.00 linker version
E00 size of code
600 size of initialized data
0 size of uninitialized data
2CDE entry point (00402CDE)
2000 base of code
4000 base of data
400000 image base (00400000 to 00407FFF)
2000 section alignment
200 file alignment
4.00 operating system version
0.00 image version
4.00 subsystem version
0 Win32 version
8000 size of image
200 size of headers
0 checksum
3 subsystem (Windows CUI)
...
```

现在请记住，绝大多数 .NET 程序员永远无需关心嵌入在 .NET 程序集中的头部数据格式。除非你碰巧在构建一个新的 .NET 语言编译器（这种情况下你会关心此类信息），否则你可以完全不必了解这些头部数据的繁琐细节。但要知道，当 Windows 将二进制映像加载到内存时，这些信息会在底层被使用。

#### CLR 文件头

CLR 头是所有 .NET 程序集为了能被 CLR 承载而必须支持（并且由于 C# 编译器的功劳，也确实支持）的一块数据。简而言之，这个头部定义了众多标志，使运行时能够理解托管文件的布局。例如，存在一些标志用于标识文件中元数据和资源的位置、程序集构建时所针对的运行时版本、（可选的）公钥的值等等。如果你像这样向 `dumpbin.exe` 提供 `/clrheader` 标志：

```
dumpbin /clrheader CarLibrary.dll
```

你将看到给定 .NET 程序集的内部 CLR 头部信息，如下所示：

```
Dump of file CarLibrary.dll
File Type: DLL
clr Header:
48 cb
2.05 runtime version
2164 [     A74] RVA [size] of MetaData Directory
1 flags
IL Only
0 entry point token
0 [       0] RVA [size] of Resources Directory
0 [       0] RVA [size] of StrongNameSignature Directory
0 [       0] RVA [size] of CodeManagerTable Directory
0 [       0] RVA [size] of VTableFixups Directory
0 [       0] RVA [size] of ExportAddressTableJumps Directory
0 [       0] RVA [size] of ManagedNativeHeader Directory
Summary
2000 .reloc
2000 .rsrc
2000 .text
```

再次强调，作为一名 .NET 开发者，你无需关心程序集 CLR 头部信息的繁琐细节。只需理解每个 .NET 程序集都包含这些数据，当映像数据加载到内存时，.NET 运行时会在幕后使用它们。现在，请将注意力转向一些在日常编程任务中更有用的信息。

#### CIL 代码、类型元数据和程序集清单

从核心上讲，程序集包含 CIL 代码，正如你所记得的，这是一种与平台和 CPU 无关的中间语言。在运行时，内部的 CIL 会根据平台和 CPU 特定的指令，使用即时（JIT）编译器进行即时编译。鉴于这种设计，.NET 程序集确实可以在多种架构、设备和操作系统上执行。（尽管不了解 CIL 编程语言的细节你也能过上快乐且高效的生活，但第 18 章将对 CIL 的语法和语义进行介绍。）

程序集还包含元数据，这些元数据完整描述了所含类型的格式，以及此程序集所引用的外部类型的格式。.NET 运行时使用这些元数据来解析类型（及其成员）在二进制文件中的位置、在内存中布局类型，并促进远程方法调用。你将在第 15 章研究反射服务时，详细了解 .NET 元数据格式。

程序集还必须包含一个关联的清单（也称为程序集元数据）。该清单记录了程序集中的每个模块，确立了程序集的版本，并记录了当前程序集所引用的任何外部程序集。正如你将在本章中看到的，CLR 在定位外部程序集引用的过程中，会广泛使用程序集的清单。

#### 可选的程序集资源

最后，.NET 程序集可能包含任意数量的嵌入资源，例如应用程序图标、图像文件、声音剪辑或字符串表。事实上，.NET 平台支持仅包含本地化资源的附属程序集。如果你希望基于特定区域性（英语、德语等）来划分资源以构建国际化软件，这会非常有用。构建附属程序集的主题超出了本书的范围；如果你感兴趣，请查阅 .NET 4.7 Framework 文档以获取有关附属程序集的信息。

### 构建与使用自定义类库

要开始探索 .NET 类库的世界，首先需要创建一个 `*.dll` 程序集（命名为 `CarLibrary`），其中包含一组公共类型。使用 Visual Studio 构建代码库时，请通过 `文件 ➤ 新建项目` 菜单选项选择类库项目工作区（见图 14-2）。创建项目后，删除自动生成的文件 `Class1.cs`。

![A340876_8_En_14_Fig2_HTML.jpg](img/A340876_8_En_14_Fig2_HTML.jpg)

图 14-2. 创建 C# 类库

汽车库的设计从一个名为 `Car` 的抽象基类开始，该类通过自动属性语法定义各种状态数据。该类还包含一个名为 `TurboBoost()` 的抽象方法，该方法使用一个自定义枚举（`EngineState`）来表示汽车引擎的当前状态。在项目中插入一个新的 C# 类文件，命名为 `Car.cs`，其中包含以下代码：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
namespace CarLibrary
{
// 表示引擎的状态。
public enum EngineState
{ engineAlive, engineDead }
// 层次结构中的抽象基类。
public abstract class Car
{
public string PetName {get; set;}
public int CurrentSpeed {get; set;}
public int MaxSpeed {get; set;}
protected EngineState egnState = EngineState.engineAlive;
public EngineState EngineState => egnState;
public abstract void TurboBoost();
public Car(){}
public Car(string name, int maxSp, int currSp)
{
PetName = name; MaxSpeed = maxSp; CurrentSpeed = currSp;
}
}
}
```

现在假设 `Car` 类型有两个直接子类，分别名为 `MiniVan` 和 `SportsCar`。每个子类都通过 Windows 窗体消息框显示相应信息来重写抽象方法 `TurboBoost()`。在项目中插入一个新的 C# 类文件，命名为 `DerivedCars.cs`，其中包含以下代码：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
// 继续阅读！在引用 .NET 库之前，此代码无法编译。
using System.Windows.Forms;
namespace CarLibrary
{
public class SportsCar : Car
{
public SportsCar(){ }
public SportsCar(string name, int maxSp, int currSp) : base (name, maxSp, currSp){ }
public override void TurboBoost()
{
MessageBox.Show("加速冲刺！", "越快越好...");
}
}
public class MiniVan : Car
{
public MiniVan(){ }
public MiniVan(string name, int maxSp, int currSp) : base (name, maxSp, currSp){ }
public override void TurboBoost()
{
// 小型货车涡轮增压性能较差！
egnState = EngineState.engineDead;
MessageBox.Show("哎呀！", "你的引擎缸体爆炸了！");
}
}
}
```

请注意每个子类如何使用 Windows 窗体的 `MessageBox` 类来实现 `TurboBoost()`，该类定义在 `System.Windows.Forms.dll` 程序集中。为了让你的程序集能够使用这个外部程序集中定义的类型，`CarLibrary` 项目必须通过“添加引用”对话框（见图 14-3）添加对该程序集的引用，你可以通过 Visual Studio 的 **项目 ➤ 添加引用** 菜单选项访问该对话框。

![A340876_8_En_14_Fig3_HTML.jpg](img/A340876_8_En_14_Fig3_HTML.jpg)

图 14-3. 使用“添加引用”对话框引用外部 .NET 程序集

需要特别注意的是，“添加引用”对话框的“框架”区域中显示的程序集并不代表你机器上的所有程序集。该对话框不会显示你的自定义库，也不会显示位于 GAC（全局程序集缓存）中的所有库（本章后面会详细介绍）。相反，此对话框仅显示 Visual Studio 预先编程好要显示的常见程序集列表。当你构建的应用程序需要使用“添加引用”对话框中未列出的程序集时，需要单击“浏览”节点手动导航到相关的 `*.dll` 或 `*.exe` 文件。

**注意：** 请注意，“添加引用”对话框的“最近”部分会保留先前引用过的程序集的运行列表。这非常方便，因为许多 .NET 项目往往使用同一组核心外部库。

### 探索清单

在从客户端应用程序使用 `CarLibrary.dll` 之前，我们先来看看这个代码库在底层是如何构成的。假设你已经编译了这个项目，通过 **文件** ➤ **打开** 菜单将 `CarLibrary.dll` 加载到 `ildasm.exe` 中，并导航到 CarLibrary 项目的 `\bin\Debug` 子目录。完成后，你应该会在 IL 反汇编工具中看到你的库（见图 14-4）。

![A340876_8_En_14_Fig4_HTML.jpg](img/A340876_8_En_14_Fig4_HTML.jpg)

图 14-4. 加载到 `ildasm.exe` 中的 `CarLibrary.dll`

现在，双击 **MANIFEST** 图标打开 `CarLibrary.dll` 的清单。清单中的第一个代码块指定了当前程序集正常运行所需的所有外部程序集。回想一下，`CarLibrary.dll` 使用了 `mscorlib.dll` 和 `System.Windows.Forms.dll` 中的类型，这两个程序集都使用 `.assembly extern` 标记列在清单中，如下所示：

```
.assembly extern mscorlib
{
.publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
.ver 4:0:0:0
}
.assembly extern System.Windows.Forms
{
.publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
.ver 4:0:0:0
}
```

这里，每个 `.assembly extern` 块都由 `.publickeytoken` 和 `.ver` 指令限定。仅当程序集已配置了强名称时，才会出现 `.publickeytoken` 指令（有关强名称的更多详细信息，请参阅本章后面的“了解强名称”一节）。`.ver` 标记（当然）定义了被引用程序集的数字版本标识符。

在外部引用之后，你会找到许多 `.custom` 标记，它们标识了程序集级别的属性（版权信息、公司名称、程序集版本等）。以下是这部分清单数据的一个（非常）简略的列表：

```
.assembly CarLibrary
{
.custom instance void ...AssemblyDescriptionAttribute...
.custom instance void ...AssemblyConfigurationAttribute...
.custom instance void ...RuntimeCompatibilityAttribute...
.custom instance void ...TargetFrameworkAttribute...
.custom instance void ...AssemblyTitleAttribute...
.custom instance void ...AssemblyTrademarkAttribute...
.custom instance void ...AssemblyCompanyAttribute...
.custom instance void ...AssemblyProductAttribute...
.custom instance void ...AssemblyCopyrightAttribute...
...
.ver 1:0:0:0
}
.module CarLibrary.dll
```

通常，这些设置是通过当前项目的 **属性** 窗口以可视方式建立的。现在，切换回 Visual Studio，如果你在解决方案资源管理器中单击 **属性** 图标，则可以单击（自动选中的）**应用程序** 选项卡上的 **程序集信息** 按钮。这将弹出图 14-5 所示的对话框窗口。

![A340876_8_En_14_Fig5_HTML.jpg](img/A340876_8_En_14_Fig5_HTML.jpg)

图 14-5. 使用 Visual Studio 的属性窗口编辑程序集信息

当你保存更改时，GUI 编辑器会更新项目的 `AssemblyInfo.cs` 文件，该文件由 Visual Studio 维护，可以通过展开解决方案资源管理器中的属性节点来查看（见图 14-6）。

![A340876_8_En_14_Fig6_HTML.jpg](img/A340876_8_En_14_Fig6_HTML.jpg)

图 14-6. 使用属性窗口时，`AssemblyInfo.cs` 文件会随之更新

如果你查看这个 C# 文件的内容，会看到许多夹在方括号之间的 .NET 属性。示例如下：

```
[assembly: AssemblyTitle("CarLibrary")]
[assembly: AssemblyDescription("")]
[assembly: AssemblyConfiguration("")]
[assembly: AssemblyCompany("")]
[assembly: AssemblyProduct("CarLibrary")]
[assembly: AssemblyCopyright("Copyright ©  2017")]
[assembly: AssemblyTrademark("")]
[assembly: AssemblyCulture("")]
```

第 15 章将深入探讨属性的作用，所以现在不必纠结于细节。目前只需知道，`AssemblyInfo.cs` 中的大部分属性将用于更新程序集清单中的 `.custom` 标记值。

### 探索 CIL

回想一下，程序集不包含特定于平台的指令；相反，它包含与平台无关的通用中间语言 (CIL) 指令。当 .NET 运行时将程序集加载到内存中时，底层的 CIL 会被编译（使用 JIT 编译器）成目标平台可以理解的指令。例如，回到 `ildasm.exe`，如果你双击 `SportsCar` 类的 `TurboBoost()` 方法，`ildasm.exe` 将打开一个新窗口，显示实现此方法的 CIL 标记。

```
.method public hidebysig virtual instance void
TurboBoost() cil managed
{
// Code size       18 (0x12)
.maxstack 8
IL_0000: nop
IL_0001: ldstr  "Ramming speed!"
IL_0006: ldstr  "Faster is better..."
IL_000b: call  valuetype [System.Windows.Forms]System.Windows.Forms.DialogResult
[System.Windows.Forms]System.Windows.Forms.MessageBox::Show(string, string)
IL_0010: pop
IL_0011: ret
} // end of method SportsCar::TurboBoost
```

再次强调，虽然大多数 .NET 开发人员不需要每天都深入了解 CIL 的细节，但第 18 章会提供更多关于其语法和语义的详细信息。信不信由你，理解 CIL 的语法在构建需要高级服务（例如运行时构造程序集）的更复杂应用程序时会很有帮助（同样，请参阅第 18 章）。

### 探索类型元数据

在构建使用自定义 .NET 库的应用程序之前，如果你在 `ildasm.exe` 中按下 Ctrl+M 组合键，就可以看到 `CarLibrary.dll` 程序集中每个类型的元数据（见图 14-7）。

![A340876_8_En_14_Fig7_HTML.jpg](img/A340876_8_En_14_Fig7_HTML.jpg)

图 14-7. `CarLibrary.dll` 中类型的类型元数据

正如下一章所解释的，程序集的元数据是 .NET 平台的一个重要元素，并且是众多技术（对象序列化、后期绑定、可扩展应用程序等）的支柱。无论如何，既然你已经了解了 `CarLibrary.dll` 程序集的内部结构，就可以构建一些使用你类型的客户端应用程序了。

**源代码**

你可以在 `Chapter` `14` 子目录中找到 CarLibrary 项目。

### 构建 C# 客户端应用程序

由于 `CarLibrary` 中的每个类型都使用 `public` 关键字声明，因此其他 .NET 应用程序也可以使用它们。回想一下，你也可以使用 C# 的 `internal` 关键字定义类型（实际上，这是 C# 默认的访问模式）。内部类型只能由定义它们的程序集使用。外部客户端既不能看到也不能创建标记有 `internal` 关键字的类型。

要使用库的功能，请创建一个名为 `CSharpCarClient` 的新 C# 控制台应用程序项目。完成后，使用“添加引用”对话框的“浏览”节点设置对 `CarLibrary.dll` 的引用（如果你使用 Visual Studio 编译了 `CarLibrary.dll`，则程序集位于 `CarLibrary` 项目文件夹的 `\bin\Debug` 子目录中）。此时，你可以构建客户端应用程序以使用外部类型。按如下方式更新你的初始 C# 文件：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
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

这段代码看起来与本书迄今为止开发的其他应用程序的代码类似。唯一值得注意的是，C# 客户端应用程序现在正在使用在单独的自定义库中定义的类型。运行你的程序并验证你是否看到各种消息框的显示。

你可能想知道使用“添加引用”对话框引用 `CarLibrary.dll` 时究竟发生了什么。如果你单击解决方案资源管理器的“显示所有文件”按钮，你会注意到 Visual Studio 将原始 `CarLibrary.dll` 的副本添加到了 `CSharpCarClient` 项目文件夹的 `\bin\Debug` 文件夹中（参见图 14-8）。

![A340876_8_En_14_Fig8_HTML.jpg](img/A340876_8_En_14_Fig8_HTML.jpg)

图 14-8. Visual Studio 将私有程序集复制到客户端目录

正如稍后所述，`CarLibrary.dll` 已被配置为“私有”程序集（这是所有 Visual Studio 类库项目的自动行为）。当你在新应用程序（例如 `CSharpCarClient.exe`）中引用私有程序集时，IDE 会将该库的副本放置在客户端应用程序的输出目录中。

**源代码**

你可以在第 `14` 章的 `Chapter` 子目录中找到 `CSharpCarClient` 项目。

### 构建 Visual Basic 客户端应用程序

回想一下，.NET 平台允许开发人员跨编程语言共享编译后的代码。为了说明 .NET 平台的语言无关性，让我们创建另一个控制台应用程序项目（`VisualBasicCarClient`），这次使用 Visual Basic（参见图 14-9）。创建项目后，使用“添加引用”对话框设置对 `CarLibrary.dll` 的引用，该对话框可以通过“项目”➤“添加引用”菜单选项激活。Visual Studio 会记住你浏览过的文件，`CarLibary.dll` 应该会出现在“浏览”选项卡下的“最近”列表中。

![A340876_8_En_14_Fig9_HTML.jpg](img/A340876_8_En_14_Fig9_HTML.jpg)

图 14-9. 创建 Visual Basic 控制台应用程序项目

与 C# 类似，Visual Basic 允许你列出当前文件中使用的每个命名空间。但是，Visual Basic 提供的是 `Imports` 关键字，而不是 C# 的 `using` 关键字，因此请在 `Module1.vb` 代码文件中添加以下 `Imports` 语句：

```
# 理解 Visual Basic 客户端应用程序

请注意，`Main()` 方法是在 Visual Basic 模块类型中定义的。简而言之，模块是 Visual Basic 用于定义只能包含静态方法的类的一种表示法（很像 C# 的静态类）。无论如何，要使用 Visual Basic 语法来使用 `MiniVan` 和 `SportsCar` 类型，请按如下方式更新你的 `Main()` 方法：

```vb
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

当你编译并运行应用程序时，你将再次看到一系列消息框显示。此外，这个新的客户端应用程序在 `bin\Debug` 文件夹下拥有自己的 `CarLibrary.dll` 本地副本。

## 跨语言继承的实际应用

.NET 开发的一个诱人方面是跨语言继承的概念。为了说明这一点，让我们创建一个从 `SportsCar`（使用 C# 编写）派生的新 Visual Basic 类。首先，向当前的 Visual Basic 应用程序添加一个新的类文件（通过选择“项目”➤“添加类”菜单选项），命名为 `PerformanceCar.vb`。通过使用 `Inherits` 关键字从 `SportsCar` 类型派生来更新初始类定义。然后，使用 `Overrides` 关键字重写抽象的 `TurboBoost()` 方法，如下所示：

```vb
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

```vb
Sub Main()
...
Dim dreamCar As New PerformanceCar()
' 使用继承的属性。
dreamCar.PetName = "Hank"
dreamCar.TurboBoost()
Console.ReadLine()
End Sub
```

请注意，`dreamCar` 对象能够调用继承链中的任何公共成员（例如 `PetName` 属性），无论基类是在完全不同的语言和完全不同的程序集中定义的！以语言无关的方式跨程序集边界扩展类的能力是 .NET 开发周期的一个自然方面。这使得可以轻松使用那些宁愿不用 C# 构建其共享代码的个人所编写的编译后代码。

**源代码**

你可以在第 `14` 章的 `Chapter` 子目录中找到 `VisualBasicCarClient` 项目。

# 理解私有程序集

从技术上讲，本章中你创建的类库已作为私有程序集部署。私有程序集必须位于使用它们的客户端应用程序所在的同一目录（应用程序目录）或其子目录中。回想一下，在构建 `CSharpCarClient.exe` 和 `VisualBasicCarClient.exe` 应用程序时添加对 `CarLibrary.dll` 的引用时，Visual Studio 会将 `CarLibrary.dll` 的副本放置在客户端的应用程序目录中（至少在首次编译之后）。

当客户端程序使用此外部程序集中定义的类型时，CLR 只需加载 `CarLibrary.dll` 的本地副本。由于 .NET 运行时在搜索引用的程序集时不会查询系统注册表，因此你可以将 `CSharpCarClient.exe`（或 `VisualBasicCarClient.exe`）和 `CarLibrary.dll` 程序集重新定位到机器上的新位置并运行该应用程序（这通常称为 Xcopy 部署）。

卸载（或复制）一个完全使用私有程序集的应用程序非常简单：只需删除（或复制）应用程序文件夹即可。更重要的是，你无需担心删除私有程序集会破坏机器上的任何其他应用程序。

## 私有程序集的标识

私有程序集的完整标识由友好名称和数字版本组成，两者均记录在程序集清单中。友好名称就是包含程序集清单的模块名称，去掉文件扩展名。例如，如果你检查 `CarLibrary.dll` 程序集的清单，会发现以下内容：

```
.assembly CarLibrary
{
...
.ver 1:0:0:0
}
```

鉴于私有程序集的隔离特性，CLR 在解析其位置时不会费心使用版本号，这是合乎逻辑的。其假设是私有程序集不需要任何复杂的版本检查，因为客户端应用程序是唯一“知道”其存在的实体。因此，同一台机器上，在不同的应用程序目录中可能存在同一私有程序集的多个副本。

## 理解探测过程

.NET 运行时使用一种称为“探测”的技术来解析私有程序集的位置，这听起来比实际要复杂得多。探测是将外部程序集请求映射到所请求二进制文件位置的过程。严格来说，加载程序集的请求可以是隐式的，也可以是显式的。当 CLR 查阅清单以解析使用 `.assembly extern` 标记定义的程序集位置时，就会发生隐式加载请求。示例如下：

```
// 一个隐式加载请求。
.assembly extern CarLibrary
{ ... }
```

显式加载请求是通过编程方式使用 `System.Reflection.Assembly` 类类型的 `Load()` 或 `LoadFrom()` 方法发出的，通常用于后期绑定和类型成员的动态调用。你将在第 15 章进一步研究这些主题，但现在你可以看到以下代码中显式加载请求的示例：

```
// 一个基于友好名称的显式加载请求。
Assembly asm = Assembly.Load("CarLibrary");
```

无论哪种情况，CLR 都会提取程序集的友好名称，并开始探测客户端应用程序目录中名为 `CarLibrary.dll` 的文件。如果找不到此文件，则会尝试基于相同的友好名称（例如 `CarLibrary.exe`）定位一个可执行程序集。如果在应用程序目录中找不到这两个文件，运行时就会放弃，并在运行时抛出 `FileNotFoundException` 异常。

**注意**

从技术上讲，如果在客户端应用程序目录中找不到所请求程序集的副本，CLR 还会尝试定位一个与程序集友好名称同名的客户端子目录（例如 `C:\MyClient\CarLibrary`）。如果所请求的程序集位于此子目录中，CLR 会将其加载到内存中。

## 配置私有程序集

虽然可以通过简单地将所有必需的程序集复制到用户硬盘上的单个文件夹来部署 .NET 应用程序，但你很可能希望定义多个子目录来对相关内容进行分组。例如，假设你有一个名为 `C:\MyApp` 的应用程序目录，其中包含 `CSharpCarClient.exe`。此文件夹下可能有一个名为 `MyLibraries` 的子文件夹，其中包含 `CarLibrary.dll`。

无论这两个目录之间预期的关系如何，除非你提供配置文件，否则 CLR 不会探测 `MyLibraries` 子目录。配置文件包含各种 XML 元素，允许你影响探测过程。配置文件必须与启动应用程序同名，并采用 `*.config` 文件扩展名，并且必须部署在客户端应用程序目录中。因此，如果你想为 `CSharpCarClient.exe` 创建配置文件，它必须命名为 `CSharpCarClient.exe.config`，并且（在此示例中）位于 `C:\MyApp` 目录中。

为了说明这个过程，请使用 Windows 资源管理器在 `C:` 驱动器上创建一个名为 `MyApp` 的新目录。接下来，将 `CSharpCarClient.exe` 和 `CarLibrary.dll` 复制到此新文件夹，并通过双击可执行文件来运行程序。此时，你的程序应该可以成功运行。

现在，在 `C:\MyApp` 中创建一个名为 `MyLibraries` 的新子目录（参见图 14-10），并将 `CarLibrary.dll` 移动到该位置。

![A340876_8_En_14_Fig10_HTML.jpg](img/A340876_8_En_14_Fig10_HTML.jpg)

图 14-10. `CarLibrary.dll` 现在位于 `MyLibraries` 子目录下

再次尝试通过双击可执行文件来运行客户端程序。由于 CLR 无法在应用程序目录中直接找到名为 `CarLibrary` 的程序集，你将看到一个相当严重的未处理 `FileNotFoundException` 异常。
```

# CLR 探测与程序集配置

为了指示 CLR 探测 `MyLibraries` 子目录，请使用任何文本编辑器创建一个名为 `CSharpCarClient.exe.config` 的新配置文件，并将文件保存在包含 `CSharpCarClient.exe` 应用程序的文件夹中，在此示例中为 `C:\MyApp`。打开此文件，并严格按照如下所示输入以下内容（请注意，XML 是区分大小写的！）：

```xml
<configuration>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <probing privatePath="MyLibraries" />
    </assemblyBinding>
  </runtime>
</configuration>
```

.NET `*.config` 文件始终以名为 `<configuration>` 的根元素开头。嵌套的 `<runtime>` 元素可以指定一个 `<assemblyBinding>` 元素，该元素内嵌一个名为 `<probing>` 的元素。在此示例中，`privatePath` 属性是关键点，因为它用于指定相对于应用程序目录的子目录，CLR 应在此处进行探测。

完成创建 `CSharpCarClient.exe.config` 后，通过在 Windows 资源管理器中双击可执行文件来运行客户端。你应该会发现 `CSharpCarClient.exe` 毫无问题地执行（如果情况并非如此，请仔细检查你的 `*.config` 文件是否有拼写错误）。

请注意，`<probing>` 元素不会指定哪个程序集位于给定的子目录下。换句话说，你不能说“`CarLibrary` 位于 `MyLibraries` 子目录下，但 `MathLibrary` 位于 `OtherStuff` 子目录下”。`<probing>` 元素只是指示 CLR 检查所有指定的子目录以查找所请求的程序集，直到找到第一个匹配项为止。

请注意，`privatePath` 属性不能用于指定绝对路径（`C:\SomeFolder\SomeSubFolder`）或相对路径（`..\SomeFolder\AnotherFolder`）！如果你需要指定客户端应用程序目录之外的目录，则需要使用一个完全不同的 XML 元素，名为 `<codeBase>`（本章稍后将详细介绍此元素）。

可以使用分号分隔的列表将多个子目录分配给 `privatePath` 属性。目前你无需这样做，但以下示例展示了如何告知 CLR 查找 `MyLibraries` 和 `MyLibraries\Tests` 客户端子目录：

```xml
<probing privatePath="MyLibraries;MyLibraries\Tests" />
```

接下来，出于测试目的，请以某种方式更改配置文件的名称，然后再次尝试运行程序。客户端应用程序现在应该会失败。请记住，`*.config` 文件必须与相关客户端应用程序的名称前缀相同。作为最终测试，打开配置文件进行编辑，并将任意 XML 元素大写。保存文件后，你的客户端应该会再次运行失败（因为 XML 是区分大小写的）。

> **注意**
>
> 请理解，CLR 在探测过程中会加载它找到的第一个程序集。例如，如果 `C:\MyApp` 文件夹中确实包含 `CarLibrary.dll` 的副本，它将被加载到内存中，而 `MyLibraries` 中的副本则会被有效忽略。

## App.Config 文件的作用

虽然你始终可以使用自己选择的文本编辑器手动创建 XML 配置文件，但 Visual Studio 允许你在客户端程序开发期间创建配置文件。默认情况下，新的 Visual Studio 项目会包含一个可供编辑的配置文件。如果你需要手动添加一个，可以通过“项目”➤“添加新项”菜单选项来完成。请注意图 14-11 中，你将此文件的名称保留为建议的 `App.config`。

![A340876_8_En_14_Fig11_HTML.jpg](img/A340876_8_En_14_Fig11_HTML.jpg)

**图 14-11.** 插入新的 XML 配置文件

如果你打开此文件进行查看，会看到一组最简指令，你可以在此基础上添加其他元素。

现在，很酷的事情来了。每次编译项目时，Visual Studio 都会自动将 `App.config` 中的数据复制到 `\bin\Debug` 目录中，并使用正确的命名约定（例如 `CSharpCarClient.exe.config`）。但是，仅当你的配置文件确实命名为 `App.config` 时，才会发生此行为；见图 14-12。

![A340876_8_En_14_Fig12_HTML.jpg](img/A340876_8_En_14_Fig12_HTML.jpg)

**图 14-12.** `App.config` 的内容将被复制到输出目录中正确命名的 `*.config` 文件中

使用这种方法，你只需维护 `App.config`，Visual Studio 将确保你的应用程序目录包含最新、最完整的配置数据（即使你碰巧重命名了项目）。

## 理解共享程序集

现在你已经了解了如何部署和配置私有程序集，可以开始研究共享程序集的作用了。与私有程序集一样，共享程序集是旨在供项目间重用的类型集合。共享程序集与私有程序集最明显的区别在于，同一台机器上的多个应用程序可以使用单个共享程序集的副本。

考虑一下，本文中创建的所有应用程序都需要访问 `mscorlib.dll`。如果你查看这些客户端中每一个的应用程序目录，都不会找到这个.NET 程序集的私有副本。原因是 `mscorlib.dll` 已作为共享程序集部署。显然，如果你需要创建一个机器级的类库，这就是方法。

> **注意**
>
> 决定代码库应部署为私有库还是共享库是另一个需要处理的设计问题，这将基于许多项目特定的细节。作为经验法则，当你构建需要被多种应用程序使用的库时，共享程序集会非常有用，因为它们可以轻松更新到新版本（你将会看到）。

## 全局程序集缓存

如前一段所述，共享程序集不会部署在使用它的应用程序所在的目录中。相反，共享程序集被安装到 GAC 中。然而，GAC 的确切位置将取决于你在目标计算机上安装的.NET 平台版本。

未安装.NET 4.0 或更高版本的计算机，其 GAC 位于 Windows 目录下名为 `assembly` 的子目录中（例如 `C:\Windows\assembly`）。如今，你可以将其视为“历史 GAC”，因为它只能包含使用 1.0、2.0、3.0 或 3.5 版本编译的.NET 库。见图 14-13。

![A340876_8_En_14_Fig13_HTML.jpg](img/A340876_8_En_14_Fig13_HTML.jpg)

**图 14-13.** “历史”全局程序集缓存

> **注意**
>
> 你不能将可执行程序集（`*.exe`）安装到 GAC 中。只有采用 `*.dll` 文件扩展名的程序集才能作为共享程序集部署。

随着.NET 4.0 的发布，微软决定将.NET 4.0 及更高版本的库隔离到一个单独的位置，具体是 `C:\Windows\Microsoft.NET\assembly\GAC_MSIL`（图 14-14）。

![A340876_8_En_14_Fig14_HTML.jpg](img/A340876_8_En_14_Fig14_HTML.jpg)

**图 14-14.** .NET 4.0 及更高版本的全局程序集缓存

在这个新文件夹下，你会找到一组子目录，每个子目录的名称与特定代码库的友好名称相同（例如 `\System.Windows.Forms`、`\System.Core` 等）。在给定的友好名称文件夹下，你还会找到另一个子目录，它始终采用以下命名约定：

```
v4.0_major.minor.build.revision_publicKeyTokenValue
```

`v4.0` 前缀表示该库是在.NET 4.0 或更高版本下编译的。该前缀后跟一个下划线，然后是所讨论库的版本（例如 1.0.0.0）。在一对下划线之后，你会看到另一个称为公钥标记值的数字。正如你将在下一节中看到的，公钥值是程序集“强名称”的一部分。最后，在此文件夹下，你会找到所讨论的 `*.dll` 的副本。

在本书中，我假设你正在使用.NET 4.7 构建应用程序；因此，如果你将库安装到 GAC，它将被安装在 `C:\Windows\Microsoft.NET\assembly\GAC_MSIL` 下。但是，请注意，如果你将类库项目配置为使用 3.5 或更早版本编译，你会发现共享库安装在 `C:\Windows\assembly` 下。

## 理解强名称

在将程序集部署到 GAC 之前，你必须为其分配一个强名称，该名称用于唯一标识给定.NET 二进制文件的发布者。请理解，“发布者”可以是个人程序员（例如你自己）、公司内的某个部门，或者整个公司本身。

## 强名称概述

在某些方面，强名称是 COM 全局唯一标识符（GUID）标识方案在现代.NET 中的等价物。如果你有 COM 背景，你可能记得 `AppID` 是标识特定 COM 应用程序的 GUID。与 COM GUID 值（仅仅是 128 位数字）不同，强名称（部分）基于两个加密相关的密钥（公钥和私钥），它们比简单的 GUID 更独特且更能抵抗篡改。

正式地，强名称由一组相关数据组成，其中大部分数据使用以下程序集级属性指定：

*   程序集的友好名称（你回忆一下，这是程序集减去文件扩展名后的名称）
*   程序集的版本号（使用`[AssemblyVersion]`属性分配）
*   公钥值（使用`[AssemblyKeyFile]`属性分配）
*   用于本地化目的的可选区域性标识值（使用`[AssemblyCulture]`属性分配）
*   一个嵌入式数字签名，使用程序集内容的哈希值和私钥值创建。

为了给程序集提供强名称，第一步是使用 .NET Framework 的 `sn.exe` 实用程序生成公钥/私钥数据（稍后你将执行此操作）。`sn.exe` 实用程序会生成一个文件（通常以 `*.snk` [强名称密钥] 文件扩展名结尾），该文件包含两个不同但在数学上相关的密钥的数据：公钥和私钥。一旦 C# 编译器知道你的 `*.snk` 文件的位置，它就会在编译时使用 `.publickey` 令牌将完整的公钥值记录在程序集清单中。

C# 编译器还会根据整个程序集的内容（CIL 代码、元数据等）生成一个哈希码。正如你从第 6 章回忆的那样，哈希码是一个对于固定输入在统计上唯一的数值。因此，如果你修改了 .NET 程序集的任何方面（即使是字符串字面量中的单个字符），编译器都会产生不同的哈希码。此哈希码与 `*.snk` 文件中的私钥数据结合，生成嵌入在程序集 CLR 头数据中的数字签名。图 14-15 说明了强命名程序集的过程。

![A340876_8_En_14_Fig15_HTML.jpg](img/A340876_8_En_14_Fig15_HTML.jpg)

图 14-15. 在编译时，会生成一个数字签名并嵌入到程序集中，该签名部分基于公钥和私钥数据

请注意，实际的 `private key` 数据不会出现在清单中的任何位置，仅用于（结合生成的哈希码）对程序集的内容进行数字签名。再次强调，使用公钥/私钥数据的全部目的是确保在 .NET 世界中，没有两个公司、部门或个人具有相同的身份。无论如何，一旦分配强名称的过程完成，该程序集就可以安装到全局程序集缓存 (GAC) 中。

> **注意**
> 强名称还提供了一定程度的保护，防止潜在的恶意行为者篡改程序集的内容。鉴于此，强烈建议对每个程序集（包括 `*.exe` 程序集）进行强命名，无论它是否部署到 GAC。

### 在命令行生成强名称

让我们逐步完成将强名称分配给本章前面创建的 `CarLibrary` 程序集的过程。如今，你很可能使用 Visual Studio 生成所需的 `*.snk` 文件。然而，在过去（大约 2003 年），为程序集进行强签名的唯一选择是在命令行进行。让我们看看如何做到这一点。

首要任务是使用 `sn.exe` 实用程序生成所需的密钥数据。尽管此工具有许多命令行选项，但目前你只需要关注 `-k` 标志，它指示工具生成一个包含公钥/私钥信息的新文件。

在你的 `C:` 驱动器上创建一个名为 `MyTestKeyPair` 的新文件夹，并使用开发人员命令提示符切换到该目录。接下来，发出以下命令来生成一个名为 `MyTestKeyPair.snk` 的文件：

```
sn –k MyTestKeyPair.snk
```

现在你已经有了密钥数据，需要告诉 C# 编译器 `MyTestKeyPair.snk` 的确切位置。回想一下本章前面内容，当你使用 Visual Studio 创建任何新的 C# 项目工作区时，其中一个初始项目文件（位于解决方案资源管理器的 Properties 节点下）名为 `AssemblyInfo.cs`。此文件包含许多描述程序集本身的属性。`[AssemblyKeyFile]` 程序集级属性可以添加到你的 `AssemblyInfo.cs` 文件中，以告知编译器有效 `*.snk` 文件的位置。只需将路径指定为字符串参数即可。示例如下：

```
[assembly: AssemblyKeyFile(@"C:\MyTestKeyPair\MyTestKeyPair.snk")]
```

> **注意**
> 当你手动指定 `[AssemblyKeyFile]` 属性时，Visual Studio 会生成一个警告，提示你使用 `csc.exe` 的 `/keyfile` 选项或通过 Visual Studio 属性窗口建立密钥文件。稍后你将使用 IDE 执行此操作（因此请随意忽略生成的警告）。

由于共享程序集的版本是强名称的一个方面，因此为 `CarLibrary.dll` 选择一个版本号是一个必要的细节。在 `AssemblyInfo.cs` 文件中，你会找到另一个名为 `[AssemblyVersion]` 的属性。最初，该值设置为 `1.0.0.0`。

```
[assembly: AssemblyVersion("1.0.0.0")]
```

.NET 版本号由四个部分组成（`<major>.<minor>.<build>.<revision>`）。虽然指定版本号完全由你决定，但你可以指示 Visual Studio 使用通配符令牌（而不是特定的生成和修订值）在每次编译时自动递增生成号和修订号。本示例中你无需这样做；不过，请考虑以下内容：

```
// 格式: <major>.<minor>.<build>.<revision>
// 版本号每个部分的有效值介于 0 和 65535 之间。
[assembly: AssemblyVersion("1.0.*")]
```

此时，C# 编译器拥有了生成强名称数据所需的所有信息（因为你没有通过 `[AssemblyCulture]` 属性指定特定的区域性值，所以你“继承”了当前计算机的区域性，在我的例子中是美式英语）。

编译你的 `CarLibrary.dll` 代码库，使用 `ildasm.exe` 打开你的程序集，并检查清单。你现在会看到一个新的 `.publickey` 标签用于记录完整的公钥信息，而 `.ver` 令牌则记录通过 `[AssemblyVersion]` 属性指定的版本（见图 14-16）。

![A340876_8_En_14_Fig16_HTML.jpg](img/A340876_8_En_14_Fig16_HTML.jpg)

图 14-16. 强命名的程序集在清单中记录公钥

太好了！此时，你可以将共享的 `CarLibrary.dll` 程序集部署到 GAC。但是，请记住，如今的 .NET 开发人员可以使用 Visual Studio 通过友好的用户界面（而不是晦涩的 `sn.exe` 命令行工具）来创建强命名的程序集。在了解如何操作之前，请确保从你的 `AssemblyInfo.cs` 文件中删除（或注释掉）以下代码行（假设你在本文的这一部分手动添加了此行）：

```
// [assembly: AssemblyKeyFile(@"C:\MyTestKeyPair\MyTestKeyPair.snk")]
```

### 使用 Visual Studio 生成强名称

Visual Studio 允许你使用项目的属性窗口指定现有 `*.snk` 文件的位置，以及生成新的 `*.snk` 文件。要为 `CarLibrary` 项目创建一个新的 `*.snk` 文件，首先双击解决方案资源管理器中的 Properties 图标，然后选择“签名”选项卡。接下来，选中“为程序集签名”复选框，并从下拉列表中选择 `<新建...>` 选项（见图 14-17）。

![A340876_8_En_14_Fig17_HTML.jpg](img/A340876_8_En_14_Fig17_HTML.jpg)

图 14-17. 使用 Visual Studio 创建新的 `*.snk` 文件

完成此操作后，系统将要求你为新的 `*.snk` 文件提供一个名称（例如 `myKeyPair.snk`），并且你可以选择为文件设置密码保护（本示例不需要）；见图 14-18。

![A340876_8_En_14_Fig18_HTML.jpg](img/A340876_8_En_14_Fig18_HTML.jpg)

图 14-18. 使用 Visual Studio 命名新的 `*.snk` 文件

此时，你将在解决方案资源管理器中看到你的 `*.snk` 文件（图 14-19）。每次构建应用程序时，此数据都将用于为程序集分配正确的强名称。

![A340876_8_En_14_Fig19_HTML.jpg](img/A340876_8_En_14_Fig19_HTML.jpg)

图 14-19.

Visual Studio 现在将在每次编译时使用强名称对程序集进行签名。

> **注意**

请回想一下，“属性”窗口的“应用程序”选项卡提供了一个名为“程序集信息”的按钮。单击该按钮时，会显示一个对话框，允许你设置许多程序集级别的属性，包括版本号、版权信息等。

### 将具有强名称的程序集安装到 GAC

最后一步是将（现已具有强名称的）`CarLibrary.dll` 安装到 GAC 中。虽然在生产环境中将程序集部署到 GAC 的首选方式是创建安装程序包，但 .NET Framework SDK 附带了一个名为 `gacutil.exe` 的命令行工具，该工具可用于快速测试。

注意

你必须拥有管理员权限才能与计算机上的 GAC 进行交互。请务必使用“以管理员身份运行”选项来运行命令窗口。

表 14-1 记录了 `gacutil.exe` 的一些相关选项（运行程序时指定 `/?` 标志可查看每个选项）。

表 14-1. `gacutil.exe` 的各种选项

| 选项 | 含义 |
| --- | --- |
| `-i` | 将具有强名称的程序集安装到 GAC |
| `-u` | 从 GAC 卸载程序集 |
| `-l` | 显示 GAC 中的程序集（或特定程序集） |

要使用 `gacutil.exe` 安装具有强名称的程序集，首先打开命令提示符，然后切换到包含 `CarLibrary.dll` 的目录。示例如下（你的路径可能不同）：

```
cd C:\MyCode\CarLibrary\bin\Debug
```

接下来，使用 `-i` 命令安装库，如下所示：

```
gacutil /i CarLibrary.dll
```

完成此操作后，你可以通过指定 `-l` 命令来验证库是否已部署，如下所示（请注意，使用 `-l` 命令时省略文件扩展名）：

```
gacutil /l CarLibrary
```

如果一切正常，你应该会在控制台窗口中看到以下输出（你会看到一个唯一的 `PublicKeyToken` 值，这是预期的）：

```
The Global Assembly Cache contains the following assemblies:
CarLibrary, Version=1.0.0.0, Culture=neutral, PublicKeyToken=33a2bc294331e8b9, processorArchitecture=MSIL
Number of items = 1
```

此外，如果你导航到 `C:\Windows\Microsoft.NET\assembly\GAC_MSIL`，你会发现一个新的 `CarLibrary` 文件夹，其中包含正确的子目录结构（见图 14-20）。

![A340876_8_En_14_Fig20_HTML.jpg](img/A340876_8_En_14_Fig20_HTML.jpg)

图 14-20. GAC 中共享的 `CarLibrary.dll` 程序集

### 使用共享程序集

在构建使用共享程序集的应用程序时，与使用私有程序集的唯一区别在于你使用 Visual Studio 引用库的方式。实际上，就工具而言，没有任何区别——你仍然使用“添加引用”对话框。

当你需要引用私有程序集时，可以使用“浏览”按钮导航到 GAC 的正确子目录。但是，你也可以直接导航到具有强名称的程序集的位置（例如类库项目的 `/bin/debug` 文件夹）并引用该副本。图 14-21 显示了被引用的库。

![A340876_8_En_14_Fig21_HTML.jpg](img/A340876_8_En_14_Fig21_HTML.jpg)

图 14-21. 使用 Visual Studio 引用具有强名称的共享 `CarLibrary`（版本 1.0.0.0）

即使 Visual Studio 找到了一个具有强名称的库，默认情况下它仍然会将该库复制到客户端应用程序的输出文件夹。要更改此行为，请右键单击“引用”文件夹中被引用文件的图标，选择“属性”，然后将“复制本地”更改为 False。

为了说明这一点，创建一个名为 `SharedCarLibClient` 的新 C# 控制台应用程序项目，并按照上述方法引用你的 `CarLibrary.dll` 程序集。如你所愿，你现在可以在解决方案资源管理器的“引用”文件夹中看到一个图标。选择此图标，然后查看“属性”窗口（可从 Visual Studio 的“视图”菜单访问），并将所选 `CarLibrary` 的“复制本地”属性更改为 False。在你的新客户端应用程序中编写以下测试代码：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using CarLibrary;
namespace SharedCarLibClient
{
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** Shared Assembly Client *****");
SportsCar c = new SportsCar();
c.TurboBoost();
Console.ReadLine();
}
}
}
```

编译客户端应用程序后，使用 Windows 资源管理器导航到包含 `SharedCarLibClient.exe` 的目录，并注意 Visual Studio 没有将 `CarLibrary.dll` 复制到客户端的应用程序目录。当你引用一个清单中包含 `.publickey` 值的程序集时，Visual Studio 会假定该具有强名称的程序集将部署到 GAC，因此不会费心复制该二进制文件。

#### 探索 `SharedCarLibClient` 的清单

回想一下，当你为程序集生成强名称时，整个公钥都会记录在程序集清单中。与此相关，当客户端引用具有强名称的程序集时，其清单会记录完整公钥的压缩哈希值，由 `.publickeytoken` 标签表示。如果你使用 `ildasm.exe` 打开 `SharedCarLibClient.exe` 的清单，你会发现以下内容（你的公钥令牌值当然会不同，因为它是根据公钥值计算得出的）：

```
.assembly extern CarLibrary
{
.publickeytoken = (33 A2 BC 29 43 31 E8 B9 )
.ver 1:0:0:0
}
```

如果你将客户端清单中记录的公钥令牌值与 GAC 中显示的公钥令牌值进行比较，你会发现它们完全匹配。回想一下，公钥代表了具有强名称的程序集标识的一个方面。鉴于此，CLR 将只加载名为 `CarLibrary`、版本为 `1.0.0.0` 且其公钥可以哈希为值 `33A2BC294331E8B9` 的程序集。如果 CLR 在 GAC 中未找到符合此描述的程序集（并且在客户端目录中未找到名为 `CarLibrary` 的私有程序集），则会抛出 `FileNotFoundException` 异常。

#### 源代码

你可以在第 `14` 章的子目录中找到 `SharedCarLibClient` 应用程序。

### 配置共享程序集

与私有程序集一样，共享程序集也可以使用客户端的 `*.config` 文件进行配置。当然，由于共享程序集部署到众所周知的位置（GAC），因此你不需要像对私有程序集那样使用 `<privatePath>` 元素（尽管如果客户端同时使用共享和私有程序集，`<privatePath>` 元素可能仍然存在于 `*.config` 文件中）。

当你希望指示 CLR 绑定到特定程序集的不同版本，从而有效地绕过客户端清单中记录的值时，可以将应用程序配置文件与共享程序集结合使用。这有很多好处。例如，假设你已经发布了程序集的 1.0.0.0 版本，后来发现了一个重大错误。一种纠正措施是重建客户端应用程序以引用正确版本的无错误程序集（例如 1.1.0.0），然后将更新后的客户端和新库重新分发到每台目标机器。

另一种选择是发布新的代码库和一个 `*.config` 文件，该文件会自动指示运行时绑定到新的（无缺陷）版本。只要新版本已安装到 GAC 中，原始客户端无需重新编译、重新分发，也无需担心需要更新简历即可运行。

再举一个例子：你发布了无缺陷程序集的第一个版本（`1.0.0.0`），一两个月后，你为该程序集添加了新功能，生成了版本 `2.0.0.0`。显然，针对版本 `1.0.0.0` 编译的现有客户端应用程序对这些新类型一无所知，因为它们的代码库没有引用它们。

然而，新的客户端应用程序希望引用版本 `2.0.0.0` 中的新功能。在.NET 下，你可以自由地将版本 `2.0.0.0` 发布到目标机器，并让版本 `2.0.0.0` 与旧版本 `1.0.0.0` 并行运行。如有必要，可以使用应用程序配置文件将现有客户端动态重定向到加载版本 `2.0.0.0`（以获取实现改进），而无需重新编译和重新部署客户端应用程序。

### 冻结当前共享程序集

为了说明如何动态绑定到共享程序集的特定版本，请打开 Windows 资源管理器，并将已编译的`CarLibrary.dll`程序集（`1.0.0.0`）的当前版本复制到一个单独的子目录中（我将其命名为`CarLibrary Version 1.0.0.0`），以表示冻结此版本（见图 14-22）。

![A340876_8_En_14_Fig22_HTML.jpg](img/A340876_8_En_14_Fig22_HTML.jpg)

**图 14-22.** 冻结`CarLibrary.dll`的当前版本

## 构建共享程序集版本 2.0.0.0

现在，打开你现有的`CarLibrary`项目，并使用一个名为`MusicMedia`的新`enum`类型更新你的代码库，该枚举定义了以下四种可能的音乐设备：

```csharp
// 这辆车有哪种音乐播放器？
public enum MusicMedia
{
    musicCd,
    musicTape,
    musicRadio,
    musicMp3
}
```

此外，向`Car`类型添加一个新的公共方法，允许调用者打开其中一个给定的媒体播放器（如有必要，请确保导入`System.Windows.Forms`命名空间），如下所示：

```csharp
public abstract class Car
{
    public void TurnOnRadio(bool musicOn, MusicMedia mm)
        => MessageBox.Show(musicOn ? $"正在播放 {mm}" : "安静时间...");
}
```

更新`Car`类的构造函数，以显示一个`MessageBox`，确认你确实在使用`CarLibrary` 2.0.0.0，如下所示：

```csharp
public abstract class Car
{
    ...
    public Car() => MessageBox.Show("CarLibrary 版本 2.0！");
    public Car(string name, int maxSp, int currSp)
    {
        MessageBox.Show("CarLibrary 版本 2.0！");
        PetName = name; MaxSpeed = maxSp; CurrentSpeed = currSp;
    }
    ...
}
```

最后但同样重要的是，在重新编译新库之前，将版本更新为`2.0.0.0`。回想一下，你可以通过双击解决方案资源管理器中的“属性”图标，然后在“应用程序”选项卡上单击“程序集信息”按钮，以可视化的方式完成此操作。完成后，只需更新程序集版本号（见图 14-23）。

![A340876_8_En_14_Fig23_HTML.jpg](img/A340876_8_En_14_Fig23_HTML.jpg)

**图 14-23.** 将`CarLibrary.dll`的版本号设置为`2.0.0.0`

如果你查看项目的`\bin\Debug`文件夹，你会看到该程序集有一个新版本（`2.0.0.0`），而版本`1.0.0.0`安全地存储在`CarLibrary Version 1.0.0.0`目录中。使用`gacutil.exe`将此新程序集安装到 4.0 GAC 中，如本章前面所述。请注意，现在你有同一程序集的两个版本（见图 14-24）。

![A340876_8_En_14_Fig24_HTML.jpg](img/A340876_8_En_14_Fig24_HTML.jpg)

**图 14-24.** 共享程序集的并行执行

如果你通过双击 Windows 资源管理器中的图标来运行当前的`SharedCarLibClient.exe`程序，你不应该看到“CarLibrary 版本 2.0！”消息框出现，因为清单明确请求的是版本`1.0.0.0`。那么，你如何指示 CLR 绑定到版本`2.0.0.0`呢？问得好！

> **注意：** Visual Studio 在编译应用程序时会自动重置引用！因此，如果你在 Visual Studio 中运行`SharedCarLibClient.exe`应用程序，它将获取`CarLibrary.dll`版本`2.0.0.0`！如果你不小心以这种方式运行了应用程序，只需删除当前的`CarLibrary.dll`引用，然后选择版本`1.0.0.0`（我建议你将其放在名为`CarLibrary Version 1.0.0.0`的文件夹中）。

## 动态重定向到共享程序集的特定版本

当你希望告诉 CLR 加载清单中列出的版本之外的共享程序集版本时，你可以构建一个包含`<dependentAssembly>`元素的`*.config`文件。这样做时，你需要创建一个`<assemblyIdentity>`子元素，该子元素指定客户端清单中列出的程序集的友好名称（在此示例中为`CarLibrary`）以及一个可选的区域性属性（如果希望使用机器的默认区域性，则可以将其分配为空字符串或完全省略）。此外，`<dependentAssembly>`元素将定义一个`<bindingRedirect>`子元素，以定义清单中的当前版本（通过`oldVersion`属性）以及要加载的 GAC 中的版本（通过`newVersion`属性）。

更新`SharedCarLibClient`应用程序目录中的当前配置文件，该文件名为`SharedCarLibClient.exe.config`，并包含以下 XML 数据。

> **注意：** 你的公钥令牌值将与你下面看到的标记不同。要找到你的公钥令牌值，回想一下，你可以将客户端打开到`ildasm.exe`中，双击 MANIFEST 图标，然后将该值复制到剪贴板（只需确保删除空格！）。

现在，通过从 Windows 资源管理器中双击可执行文件来运行`SharedCarLibClient.exe`程序。你应该会看到版本`2.0.0.0`已加载的消息。

多个`<dependentAssembly>`元素可以出现在客户端的配置文件中。尽管此示例不需要，但假设`SharedCarLibClient.exe`的清单也引用了名为`MathLibrary`的程序集的版本`2.5.0.0`。如果你想重定向到`MathLibrary`的版本`3.0.0.0`（除了`CarLibrary`的版本`2.0.0.0`之外），`SharedCarLibClient.exe.config`文件将如下所示：

> **注意：** 可以通过`oldVersion`属性指定旧版本号的范围；例如，`<bindingRedirect oldVersion="1.0.0.0-1.2.0.0" newVersion="2.0.0.0"/>` 告诉 CLR 对于`1.0.0.0`到`1.2.0.0`范围内的任何旧版本，都使用版本`2.0.0.0`。

## 理解发布者策略程序集

接下来要检查的配置问题是发布者策略程序集的作用。正如你刚才所见，可以构建`*.config`文件来绑定到共享程序集的特定版本，从而绕过客户端清单中记录的版本。虽然这很好，但想象一下，你是一名管理员，现在需要重新配置给定机器上的所有客户端应用程序，以重新绑定到`CarLibrary.dll`程序集的版本`2.0.0.0`。鉴于配置文件的严格命名约定，你需要在多个位置复制相同的 XML 内容（假设你确实知道使用`CarLibrary`的可执行文件的位置！）。显然，这将是一场维护噩梦。

### 发布者策略

发布者策略允许给定程序集的发布者（可以是您、您的部门、您的公司或其他实体）随关联程序集的最新版本一起，将一个二进制版本的`*.config`文件安装到全局程序集缓存（GAC）中。这种方法的好处是，客户端应用程序目录无需包含特定的`*.config`文件。相反，CLR 会读取当前清单，并尝试在 GAC 中查找所请求的版本。然而，如果 CLR 找到了发布者策略程序集，它将读取嵌入的 XML 数据，并在 GAC 级别执行请求的重定向。

发布者策略程序集是通过命令行使用名为 `al.exe`（程序集链接器）的 .NET 实用工具创建的。虽然此工具提供了许多选项，但构建发布者策略程序集只需传入以下输入参数：

- 包含重定向指令的 `*.config` 或 `*.xml` 文件的位置
- 生成的发布者策略程序集的名称
- 用于对发布者策略程序集进行签名的 `*.snk` 文件的位置
- 要分配给所构建的发布者策略程序集的版本号

如果您想构建一个控制 `CarLibrary.dll` 的发布者策略程序集，命令集如下（必须在命令窗口的单行内输入）：

```cmd
al /link:CarLibraryPolicy.xml /out:policy.1.0.CarLibrary.dll /keyf:C:\MyKey\myKey.snk /v:1.0.0.0
```

此处，XML 内容包含在一个名为 `CarLibraryPolicy.xml` 的文件中。输出文件的名称（必须采用 `policy.<主版本>.<次版本>.要配置的程序集` 的格式）通过明显的 `/out` 标志指定。此外，请注意，包含公钥/私钥对的文件名也需要通过 `/keyf` 选项提供。请记住，发布者策略文件是共享的，因此必须具有强名称！

一旦 `al.exe` 工具执行完毕，结果将是一个新的程序集，可以将其放入 GAC，以强制所有客户端绑定到 `CarLibrary.dll` 的 2.0.0.0 版本，而无需使用特定的客户端应用程序配置文件。使用此技术，您可以为所有使用现有程序集特定版本（或版本范围）的应用程序设计一个机器范围的重定向。

### 禁用发布者策略

现在，假设您（作为系统管理员）已将发布者策略程序集（以及相关程序集的最新版本）部署到客户端计算机的 GAC 中。幸运的是，十个受影响的应用程序中有九个能够无错误地重新绑定到版本 2.0.0.0。然而，剩下的那个客户端应用程序（无论出于何种原因）在访问 `CarLibrary.dll` 2.0.0.0 时崩溃了。（众所周知，构建 100% 向后兼容的软件几乎是不可能的。）

在这种情况下，可以为特定的问题客户端构建一个配置文件，指示 CLR 忽略 GAC 中安装的任何发布者策略文件的存在。那些乐于使用最新 .NET 程序集的其余客户端应用程序将简单地通过已安装的发布者策略程序集进行重定向。要逐个客户端地禁用发布者策略，请编写一个（正确命名的）`*.config` 文件，使用 `<publisherPolicy>` 元素并将 `apply` 属性设置为 `no`。执行此操作后，CLR 将加载客户端清单中最初列出的程序集版本。

### 理解 `<codeBase>` 元素

应用程序配置文件也可以指定代码库（codebase）。`<codeBase>` 元素可用于指示 CLR 探测位于任意位置（例如网络端点或客户端应用程序目录之外的任意机器路径）的依赖程序集。

如果分配给 `<codeBase>` 元素的值位于远程机器上，则该程序集将按需下载到 GAC 中一个称为下载缓存的特定目录。根据您所学到的关于将程序集部署到 GAC 的知识，从 `<codeBase>` 元素加载的程序集需要被分配一个强名称（毕竟，CLR 还能通过其他方式将远程程序集安装到 GAC 吗？）。如果您感兴趣，可以通过向 `gacutil.exe` 提供 `/ldl` 选项来查看您机器下载缓存的内容，如下所示：

```
gacutil /ldl
```

**注意：** 从技术上讲，`<codeBase>` 元素可用于探测没有强名称的程序集。但是，该程序集的位置必须相对于客户端应用程序目录（因此，它只不过是 `<privatePath>` 元素的一种替代方案）。

要实际查看 `<codeBase>` 元素，请创建一个名为 `CodeBaseClient` 的控制台应用程序项目，设置对 `CarLibrary.dll` 版本 2.0.0.0 的引用，并按如下方式更新初始文件：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using CarLibrary;

namespace CodeBaseClient
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** 使用 CodeBase 的乐趣 *****");
            SportsCar c = new SportsCar();
            Console.WriteLine("已分配跑车。");
            Console.ReadLine();
        }
    }
}
```

鉴于 `CarLibrary.dll` 已部署到 GAC，您可以直接运行该程序。但是，为了说明 `<codeBase>` 元素的用法，请在您的 `C:` 驱动器下创建一个新文件夹（例如 `C:\MyAsms`），并将 `CarLibrary.dll` 版本 2.0.0.0 的副本放入此目录。

现在，向 `CodeBaseClient` 项目添加一个 `App.config` 文件（或编辑现有的 `App.config`）（如本章前面所述），并编写以下 XML 内容（请记住，您的 `.publickeytoken` 值会有所不同；请根据需要查阅您的 GAC）：

```xml
<configuration>
   <runtime>
      <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
         <dependentAssembly>
            <assemblyIdentity name="CarLibrary" publicKeyToken="..." />
            <codeBase version="2.0.0.0" href="C:\MyAsms\CarLibrary.dll" />
         </dependentAssembly>
      </assemblyBinding>
   </runtime>
</configuration>
```

如您所见，`<codeBase>` 元素嵌套在 `<assemblyIdentity>` 元素内，后者使用 `name` 和 `publicKeyToken` 属性来指定友好名称和关联的 `publicKeyToken` 值。`<codeBase>` 元素本身指定了要加载的程序集的版本和位置（通过 `href` 属性）。如果您从 GAC 中删除 `CarLibrary.dll` 的 2.0.0.0 版本，此客户端仍能成功运行，因为 CLR 能够在 `C:\MyAsms` 下找到外部程序集。

**注意：** 如果您将程序集放置在开发机器上的随机位置，实际上是在重新创建系统注册表（以及相关的 DLL 地狱），因为如果您移动或重命名包含二进制文件的文件夹，当前的绑定将会失败。考虑到这一点，请谨慎使用 `<codeBase>`。

`<codeBase>` 元素在引用位于远程网络机器上的程序集时也很有用。假设您有权访问位于 `http://www.MySite.com` 的文件夹。要将远程的 `*.dll` 下载到本地机器上的 GAC 下载缓存，您可以按如下方式更新 `<codeBase>` 元素：

```xml
<configuration>
   <runtime>
      <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
         <dependentAssembly>
            <assemblyIdentity name="CarLibrary" publicKeyToken="..." />
            <codeBase version="2.0.0.0" href="http://www.MySite.com/Assemblies/CarLibrary.dll" />
         </dependentAssembly>
      </assemblyBinding>
   </runtime>
</configuration>
```

**源代码：** 您可以在 `第 14 章` 子目录中找到 `CodeBaseClient` 应用程序。

### `System.Configuration` 命名空间

目前，本章中显示的所有 `*.config` 文件都使用了由 CLR 读取以解析外部程序集位置的知名 XML 元素。除了这些公认的元素之外，客户端配置文件完全可以包含与绑定策略无关的应用程序特定数据。因此，.NET Framework 提供了一个命名空间，允许您以编程方式读取客户端配置文件中的数据，这不足为奇。

`System.Configuration` 命名空间提供了一小组类型，可用于从客户端的 `*.config` 文件中读取自定义数据。这些自定义设置必须包含在 `<appSettings>` 元素的作用域内。`<appSettings>` 元素包含任意数量的 `<add>` 元素，这些元素定义了可通过编程方式获取的键值对。

例如，假设你有一个名为 `AppConfigReaderApp` 的控制台应用程序项目的 `App.config` 文件，该文件定义了两个特定于应用程序的值，如下所示：

客户端应用程序使用这些值非常简单，只需调用 `System.Configuration.AppSettingsReader` 类型的实例方法 `GetValue()` 即可。如下代码所示，`GetValue()` 的第一个参数是 `*.config` 文件中键的名称，而第二个参数是该键的底层类型（通过 C# 的 `typeof` 运算符获取）：

# 15. 类型反射、后期绑定和基于属性的编程

如第 14 章所示，程序集是.NET 世界中的基本部署单元。使用 Visual Studio（以及许多其他 IDE）的集成对象浏览器，你可以检查项目引用的程序集集合中的类型。此外，诸如`ildasm.exe`之类的外部工具允许你窥探给定.NET 二进制文件的底层 CIL 代码、类型元数据和程序集清单。除了这种对.NET 程序集的设计时调查之外，你还可以使用`System.Reflection`命名空间以编程方式获取相同的信息。为此，本章的首要任务是定义反射的作用以及.NET 元数据的必要性。

本章的其余部分研究了许多密切相关的话题，所有这些都依赖于反射服务。例如，你将学习.NET 客户端如何使用动态加载和后期绑定来激活它在编译时未知的类型。你还将学习如何通过使用系统提供的和自定义的属性，将自定义元数据插入到你的.NET 程序集中。为了将这些（看似深奥的）话题置于实际应用中，本章最后演示了如何构建几个“可插入对象”，你可以将它们插入到可扩展的桌面 GUI 应用程序中。

## 类型元数据的必要性

使用元数据完全描述类型（类、接口、结构、枚举和委托）的能力是.NET 平台的一个关键元素。许多.NET 技术，例如 Windows Communication Foundation (WCF) 和对象序列化，都需要在运行时发现类型格式的能力。此外，跨语言互操作性、众多编译器服务以及 IDE 的 IntelliSense 功能都依赖于对类型的具体描述。

回顾一下，`ildasm.exe`实用程序允许你使用 Ctrl+M 键盘选项查看程序集的类型元数据（参见第 1 章）。因此，如果你使用`ildasm.exe`打开本书中创建的任何`*.dll`或`*.exe`程序集（例如第 14 章中创建的`CarLibrary.dll`），然后按 Ctrl+M，你将找到相关的类型元数据（见图 15-1）。

![A340876_8_En_15_Fig1_HTML.jpg](img/A340876_8_En_15_Fig1_HTML.jpg)

**图 15-1.** 使用`ildasm.exe`查看程序集的元数据

如你所见，`ildasm.exe`显示的.NET 类型元数据非常详细（实际的二进制格式要紧凑得多）。事实上，如果要列出代表`CarLibrary.dll`程序集的整个元数据描述，它将跨越好几页。鉴于这样做会浪费纸张，我们只窥探一下`CarLibrary.dll`程序集的一些关键元数据描述。

**注意**

在接下来的几节中，不必过于担心每一条.NET 元数据的确切语法。需要理解的更重要的一点是，.NET 元数据描述性非常强，并且列出了给定代码库中每个内部定义（以及外部引用）的类型。

### 查看`EngineState`枚举的（部分）元数据

每个在当前程序集中定义的类型都使用`TypeDef #n`标记进行文档记录（其中`TypeDef`是类型定义的缩写）。如果所描述的类型使用了另一个.NET 程序集中定义的类型，则引用的类型使用`TypeRef #n`标记进行文档记录（其中`TypeRef`是类型引用的缩写）。`TypeRef`标记是指向外部程序集中被引用类型的完整元数据定义的指针（可以这样理解）。简而言之，.NET 元数据是一组表，清晰地标记了所有类型定义（`TypeDef`）和引用的类型（`TypeRef`），所有这些都可以通过`ildasm.exe`的元数据窗口查看。

就`CarLibrary.dll`而言，一个`TypeDef`是对`CarLibrary.EngineState`枚举的元数据描述（你的编号可能不同；`TypeDef`编号基于 C#编译器处理文件的顺序）。

```
TypeDef #2 (02000003)

TypDefName: CarLibrary.EngineState (02000003)
Flags     : [Public] [AutoLayout] [Class] [Sealed] [AnsiClass] (00000101)
Extends   : 01000001 [TypeRef] System.Enum
Field #1 (04000006)

Field Name: value__ (04000006)
Flags     : [Public] [SpecialName] [RTSpecialName] (00000606)
CallCnvntn: [FIELD]
Field type: I4
Field #2 (04000007)

Field Name: engineAlive (04000007)
Flags     : [Public] [Static] [Literal] [HasDefault] (00008056)
DefltValue: (I4) 0
CallCnvntn: [FIELD]
Field type: ValueClass CarLibrary.EngineState
...
```

## 源代码

你可以在第 14 章的`Chapter`子目录中找到`AppConfigReaderApp`应用程序。

## 配置文件架构文档

在本章中，你了解了 XML 配置文件的作用。这里，你重点关注了可以添加到`<runtime>`元素中的一些设置，这些设置控制 CLR 如何尝试定位外部所需的库。在阅读本书后续章节（以及超越本书，开始构建更大规模的软件）时，你会很快注意到 XML 配置文件的使用非常普遍。

可以肯定的是，.NET 平台在许多 API 中都使用了`*.config`文件。例如，在第 23 章中，你将看到 Windows Communication Foundation (WCF) 使用配置文件来建立复杂的网络设置。在本文后续部分，当你通过 ASP.NET 研究 Web 开发时，你会很快注意到`web.config`文件包含与桌面`App.config`文件相同类型的指令。

由于一个给定的.NET 配置文件可能包含大量指令，你应该了解此 XML 文件的完整架构已在线记录。请搜索“Configuration File Schema for the .NET Framework”或导航至[`https://docs.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/`](https://docs.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/)。

## 总结

本章研究了.NET 类库（即.NET `*.dll`）的作用。如你所见，类库是包含旨在跨各种项目重用的逻辑的.NET 二进制文件。回顾一下，库可以通过两种主要方式部署，即私有部署或共享部署。私有程序集部署到客户端文件夹或其子目录中，前提是你有正确的 XML 配置文件。共享程序集是机器上任何应用程序都可以使用的库，并且也可以受客户端配置文件中的设置影响。

你学习了共享程序集如何带有“强名称”，这本质上为 CLR 眼中的库建立了唯一标识。同时，你还学习了在共享库的开发和部署过程中使用的各种命令行工具（`sn.exe`和`gacutil.exe`）。

本章最后研究了发布者策略的作用，以及使用`System.Configuration`命名空间存储和检索自定义设置的过程。

## 源代码

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Configuration;
namespace AppConfigReaderApp
{
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** Reading  Data *****\n");
// Get our custom data from the *.config file.
AppSettingsReader ar = new AppSettingsReader();
int numbOfTimes = (int)ar.GetValue("RepeatCount", typeof(int));
string textColor = (string)ar.GetValue("TextColor", typeof(string));
Console.ForegroundColor =  (ConsoleColor)Enum.Parse(typeof(ConsoleColor), textColor);
// Now print a message correctly.
for (int i = 0; i < numbOfTimes; i++)
Console.WriteLine("Howdy!");
Console.ReadLine();
}
}
}
```

这里，`TypDefName`标记用于建立给定类型的名称，在本例中是自定义的`CarLibrary.EngineState`枚举。`Extends`元数据标记用于记录给定.NET 类型的基类型（在本例中，是引用的类型`System.Enum`）。枚举的每个字段都使用`Field #n`标记进行标记。为简洁起见，我只列出了`CarLibrary.EngineState.engineAlive`的元数据。

## 查看 Car 类型的（部分）元数据

以下是`Car`类的部分转储，说明了以下几点：

- 字段如何根据.NET 元数据定义
- 方法如何通过.NET 元数据进行文档记录
- 自动属性如何在.NET 元数据中表示

```
TypeDef #3 (02000004)

TypDefName: CarLibrary.Car (02000004)
Flags : [Public] [AutoLayout] [Class] [Abstract]
[AnsiClass] [BeforeFieldInit] (00100081)
Extends : 01000002 [TypeRef] System.Object
...
Field #2 (0400000a)

Field Name: k__BackingField (0400000A)
Flags     : [Private] (00000001)
CallCnvntn: [FIELD]
Field type: String
...
Method #1 (06000001)

MethodName: get_PetName (06000001)
Flags      : [Public] [HideBySig] [ReuseSlot] [SpecialName] (00000886)
RVA        : 0x000020d0
ImplFlags  : [IL] [Managed] (00000000)
CallCnvntn: [DEFAULT]
hasThis
ReturnType: String
No arguments.
...
Method #2 (06000002)

MethodName: set_PetName (06000002)
Flags     : [Public] [HideBySig] [ReuseSlot] [SpecialName] (00000886)
RVA       : 0x000020e7
ImplFlags : [IL] [Managed] (00000000)
CallCnvntn: [DEFAULT]
hasThis
ReturnType: Void
1 Arguments
Argument #1: String
1 Parameters
(1) ParamToken : (08000001) Name : value flags: [none] (00000000)
...
Property #1 (17000001)

Prop.Name : PetName (17000001)
Flags     : [none] (00000000)
CallCnvntn: [PROPERTY]
hasThis
ReturnType: String
No arguments.
DefltValue:
Setter : (06000002) set_PetName
Getter : (06000001) get_PetName
0 Others
...
```

首先，请注意`Car`类元数据标记了该类型的基类（`System.Object`），并包含了描述该类型如何构造的各种标志（例如，`[Public]`、`[Abstract]`等）。方法（例如`Car`的构造函数）根据其参数、返回值和名称进行描述。

请注意，自动属性如何导致编译器生成一个私有的后备字段（命名为`<PetName>k__BackingField`）和两个编译器生成的方法（对于读写属性），在本例中命名为`get_PetName()`和`set_PetName()`。最后，实际属性通过.NET 元数据`Getter`/`Setter`标记映射到内部的`get`/`set`方法。

## 检查 TypeRef

回想一下，程序集的元数据不仅会描述内部类型集（`Car`、`EngineState`等），还会描述内部类型引用的任何外部类型。例如，鉴于`CarLibrary.dll`定义了两个枚举，你会发现一个针对`System.Enum`类型的`TypeRef`块，如下所示：

```
TypeRef #1 (01000001)

Token:              0x01000001
ResolutionScope:    0x23000001
TypeRefName:        System.Enum
```

## 记录定义程序集

`ildasm.exe`元数据窗口还允许你查看描述程序集本身的.NET 元数据，使用`Assembly`标记。从以下（部分）列表中可以看出，`Assembly`表中记录的信息（不出所料！）与通过 MANIFEST 图标查看的信息相同。以下是`CarLibrary.dll`（版本 2.0.0.0）清单的部分转储：

```
Assembly

Token: 0x20000001
Name : CarLibrary
Public Key    : 00 24 00 00 04 80 00 00 // Etc...
Hash Algorithm : 0x00008004
Major Version: 0x00000002
Minor Version: 0x00000000
Build Number: 0x00000000
Revision Number: 0x00000000
Locale: 
Flags : [PublicKey] ...
```

## 记录引用的程序集

除了`Assembly`标记以及`TypeDef`和`TypeRef`块集之外，.NET 元数据还使用`AssemblyRef #n`标记来记录每个外部程序集。鉴于`CarLibrary.dll`程序集使用了`System.Windows.Forms.MessageBox`类，你会发现一个针对`System.Windows.Forms`程序集的`AssemblyRef`，如下所示：

```
AssemblyRef #2 (23000002)

Token: 0x23000002
Public Key or Token: b7 7a 5c 56 19 34 e0 89
Name: System.Windows.Forms
Version: 4.0.0.0
Major Version: 0x00000004
Minor Version: 0x00000000
Build Number: 0x00000000
Revision Number: 0x00000000
Locale: 
HashValue Blob:
Flags: [none] (00000000)
```

## 记录字符串字面量

关于.NET 元数据的最后一个关注点是，代码库中的每个字符串字面量都在`User Strings`标记下进行文档记录。

```
User Strings

70000001 : (11) L"Jamming {0}"
70000019 : (13) L"Quiet time..."
70000035 : (23) L"CarLibrary Version 2.0!"
70000065 : (14) L"Ramming speed!"
70000083 : (19) L"Faster is better..."
700000ab : ( 4) L"Eek!"
700000cd : (27) L"Your engine block exploded!"
```

> **注意**：如最后一个元数据列表所示，始终要注意所有字符串都在程序集元数据中清晰地记录。如果你使用字符串字面量来捕获密码、信用卡号或其他敏感信息，这可能会产生巨大的安全后果。

你脑海中可能出现的下一个问题是（在最好的情况下）“我如何在应用程序中利用这些信息？”或者（在最坏的情况下）“我为什么要关心元数据？”为了兼顾这两种观点，请允许我介绍.NET 反射服务。请注意，在阅读本章的最终目标之前，后续页面中介绍的主题的实用性可能有点令人费解。所以请耐心等待。

> **注意**：你还会在 MetaInfo 窗口中发现许多`CustomAttribute`标记，它们记录了代码库中应用的属性。你将在本章后面了解.NET 属性的作用。

### 理解反射

在 .NET 世界中，反射是运行时类型发现的过程。利用反射服务，你可以通过编程方式，使用友好的对象模型获取与 `ildasm.exe` 所显示的相同的元数据信息。例如，通过反射，你可以获取给定 `*.dll` 或 `*.exe` 程序集中包含的所有类型的列表，包括给定类型所定义的方法、字段、属性和事件。你还可以动态发现给定类型所支持的接口集、方法的参数以及其他相关细节（基类、命名空间信息、清单数据等）。

与任何命名空间一样，`System.Reflection`（定义在 `mscorlib.dll` 中）包含许多相关类型。表 15-1 列出了一些你应该熟悉的核心项。

**表 15-1.** `System.Reflection` 命名空间的成员示例

| 类型 | 含义 |
| --- | --- |
| `Assembly` | 这个抽象类包含许多成员，允许你加载、调查和操作程序集。 |
| `AssemblyName` | 这个类允许你发现程序集标识背后的众多细节（版本信息、区域性信息等）。 |
| `EventInfo` | 这个抽象类保存给定事件的信息。 |
| `FieldInfo` | 这个抽象类保存给定字段的信息。 |
| `MemberInfo` | 这是为 `EventInfo`、`FieldInfo`、`MethodInfo` 和 `PropertyInfo` 类型定义通用行为的抽象基类。 |
| `MethodInfo` | 这个抽象类包含给定方法的信息。 |
| `Module` | 这个抽象类允许你访问多文件程序集中的给定模块。 |
| `ParameterInfo` | 这个类保存给定参数的信息。 |
| `PropertyInfo` | 这个抽象类保存给定属性的信息。 |

要理解如何利用 `System.Reflection` 命名空间以编程方式读取 .NET 元数据，你首先需要了解 `System.Type` 类。

## `System.Type` 类

`System.Type` 类定义了许多可用于检查类型元数据的成员，其中大量成员返回 `System.Reflection` 命名空间中的类型。例如，`Type.GetMethods()` 返回一个 `MethodInfo` 对象数组，`Type.GetFields()` 返回一个 `FieldInfo` 对象数组，依此类推。`System.Type` 公开的完整成员集相当庞大；不过，表 15-2 提供了 `System.Type` 所支持成员的部分快照（完整详情请参阅 .NET Framework 4.7 SDK 文档）。

**表 15-2.** `System.Type` 的精选成员

| 成员 | 含义 |
| --- | --- |
| `IsAbstract` `IsArray` `IsClass` `IsCOMObject` `IsEnum` `IsGenericTypeDefinition` `IsGenericParameter` `IsInterface` `IsPrimitive` `IsNestedPrivate` `IsNestedPublic` `IsSealed` `IsValueType` | 这些属性（以及其他属性）允许你发现所引用的 `Type` 的一些基本特征（例如，它是否是抽象实体、数组、嵌套类等）。 |
| `GetConstructors()` `GetEvents()` `GetFields()` `GetInterfaces()` `GetMembers()` `GetMethods()` `GetNestedTypes()` `GetProperties()` | 这些方法（以及其他方法）允许你获取一个数组，表示你感兴趣的项（接口、方法、属性等）。每个方法返回一个相关的数组（例如，`GetFields()` 返回一个 `FieldInfo` 数组，`GetMethods()` 返回一个 `MethodInfo` 数组等）。请注意，这些方法都有单数形式（例如，`GetMethod()`、`GetProperty()` 等），允许你按名称检索特定项，而不是获取所有相关项的数组。 |
| `FindMembers()` | 此方法根据搜索条件返回一个 `MemberInfo` 数组。 |
| `GetType()` | 此静态方法根据给定的字符串名称返回一个 `Type` 实例。 |
| `InvokeMember()` | 此方法允许对给定项进行“后期绑定”。你将在本章后面了解后期绑定。 |

## 使用 `System.Object.GetType()` 获取类型引用

你可以通过多种方式获取 `Type` 类的实例。但是，你不能直接使用 `new` 关键字创建 `Type` 对象，因为 `Type` 是一个抽象类。关于第一种选择，回想一下，`System.Object` 定义了一个名为 `GetType()` 的方法，该方法返回一个 `Type` 类的实例，该实例表示当前对象的元数据。

```csharp
// Obtain type information using a SportsCar instance.
SportsCar sc = new SportsCar();
Type t = sc.GetType();
```

显然，这种方法仅在编译时知道要反射的类型（此处为 `SportsCar`）并且内存中已有该类型的实例时才有效。鉴于这一限制，可以理解像 `ildasm.exe` 这样的工具不会通过直接为每个类型调用 `System.Object.GetType()` 来获取类型信息，因为 `ildasm.exe` 并非针对你的自定义程序集编译的。

## 使用 `typeof()` 获取类型引用

获取类型信息的另一种方法是使用 C# 的 `typeof` 运算符，如下所示：

```csharp
// Get the type using typeof.
Type t = typeof(SportsCar);
```

与 `System.Object.GetType()` 不同，`typeof` 运算符的优点是无需先创建对象实例即可提取类型信息。但是，你的代码库仍然必须对要检查的类型具有编译时知识，因为 `typeof` 期望的是类型的强类型名称。

## 使用 `System.Type.GetType()` 获取类型引用

要以更灵活的方式获取类型信息，你可以调用 `System.Type` 类的静态 `GetType()` 成员，并指定要检查的类型的完全限定字符串名称。使用这种方法，你不需要对要从中提取元数据的类型具有编译时知识，因为 `Type.GetType()` 接受一个无处不在的 `System.String` 实例。

> **注意**
>
> 当我说在调用 `Type.GetType()` 时不需要编译时知识时，我指的是该方法可以接受任何字符串值（而不是强类型变量）。当然，你仍然需要以“字符串化”格式知道类型的名称！

`Type.GetType()` 方法已被重载，允许你指定两个布尔参数，其中一个控制如果找不到类型是否应抛出异常，另一个确定字符串是否区分大小写。为了说明，请考虑以下内容：

```csharp
// Obtain type information using the static Type.GetType() method
// (don't throw an exception if SportsCar cannot be found and ignore case).
Type t = Type.GetType("CarLibrary.SportsCar", false, true);
```

在前面的示例中，请注意你传递给 `GetType()` 的字符串没有提及包含该类型的程序集。在这种情况下，假设该类型定义在当前正在执行的程序集中。但是，当你想获取外部私有程序集中类型的元数据时，字符串参数的格式为：类型的完全限定名称，后跟逗号，再后跟包含该类型的程序集的友好名称，如下所示：

```csharp
// Obtain type information for a type within an external assembly.
Type t = Type.GetType("CarLibrary.SportsCar, CarLibrary");
```

另外，请注意传递给 `Type.GetType()` 的字符串可以指定一个加号标记（`+`）来表示嵌套类型。假设你想获取一个名为 `JamesBondCar` 的类中嵌套的枚举（`SpyOptions`）的类型信息。为此，你可以编写以下代码：

```csharp
// Obtain type information for a nested enumeration
// within the current assembly.
Type t = Type.GetType("CarLibrary.JamesBondCar+SpyOptions");
```

## 构建自定义元数据查看器

为了说明反射的基本过程（以及 `System.Type` 的用处），让我们创建一个名为 `MyTypeViewer` 的控制台应用程序项目。此程序将显示 `mscorlib.dll`（回想一下，所有 .NET 应用程序都可以自动访问这个核心框架类库）或 `MyTypeViewer` 自身内部任何类型的方法、属性、字段和受支持接口（以及其他一些关注点）的详细信息。创建应用程序后，请确保导入 `System.Reflection` 命名空间。

```csharp
// Need to import this namespace to do any reflection!
using System.Reflection;
```

### 反射方法

`Program` 类将被更新，以定义多个静态方法，每个方法都接受一个 `System.Type` 参数并返回 `void`。首先是 `ListMethods()`，它（正如你可能猜到的）打印传入类型定义的每个方法的名称。请注意，`Type.GetMethods()` 返回一个 `System.Reflection.MethodInfo` 对象数组，可以使用标准的 `foreach` 循环对其进行枚举，如下所示：

```csharp
// Display method names of type.
static void ListMethods(Type t)
{
    Console.WriteLine("***** Methods *****");
    MethodInfo[] mi = t.GetMethods();
    foreach(MethodInfo m in mi)
        Console.WriteLine("->{0}", m.Name);
    Console.WriteLine();
}
```

在这里，你只是使用 `MethodInfo.Name` 属性打印方法的名称。正如你可能猜到的，`MethodInfo` 还有许多其他成员，允许你确定方法是静态的、虚拟的、泛型的还是抽象的。此外，`MethodInfo` 类型允许你获取方法的返回值和参数集。稍后你将改进 `ListMethods()` 的实现。

如果你愿意，还可以构建一个合适的 LINQ 查询来枚举每个方法的名称。回想一下第 [12] 章，LINQ to Objects 允许你构建可应用于内存中对象集合的强类型查询。一个好的经验法则是，每当你发现循环或决策编程逻辑块时，都可以使用相关的 LINQ 查询。例如，你可以将前面的方法重写如下：

```csharp
static void ListMethods(Type t)
{
    Console.WriteLine("***** Methods *****");
    var methodNames = from n in t.GetMethods() select n.Name;
    foreach (var name in methodNames)
        Console.WriteLine("->{0}", name);
    Console.WriteLine();
}
```

### 反射字段和属性

`ListFields()` 的实现类似。唯一显著的区别是对 `Type.GetFields()` 的调用以及生成的 `FieldInfo` 数组。同样，为了简单起见，你只使用 LINQ 查询打印每个字段的名称。

```csharp
// Display field names of type.
static void ListFields(Type t)
{
    Console.WriteLine("***** Fields *****");
    var fieldNames = from f in t.GetFields() select f.Name;
    foreach (var name in fieldNames)
        Console.WriteLine("->{0}", name);
    Console.WriteLine();
}
```

显示类型属性的逻辑类似。

```csharp
// Display property names of type.
static void ListProps(Type t)
{
    Console.WriteLine("***** Properties *****");
    var propNames = from p in t.GetProperties() select p.Name;
    foreach (var name in propNames)
        Console.WriteLine("->{0}", name);
    Console.WriteLine();
}
```

### 反射已实现的接口

接下来，你将编写一个名为 `ListInterfaces()` 的方法，该方法将打印传入类型所支持的任何接口的名称。这里唯一值得注意的点是，对 `GetInterfaces()` 的调用返回一个 `System.Type` 数组！这应该是有道理的，因为接口确实是类型。

```csharp
// Display implemented interfaces.
static void ListInterfaces(Type t)
{
    Console.WriteLine("***** Interfaces *****");
    var ifaces = from i in t.GetInterfaces() select i;
    foreach(Type i in ifaces)
        Console.WriteLine("->{0}", i.Name);
}
```

> **注意**
>
> 请注意，大多数 `System.Type` 的“get”方法（`GetMethods()`、`GetInterfaces()` 等）都已重载，允许你指定 `BindingFlags` 枚举中的值。这提供了对搜索内容更精细的控制（例如，仅静态成员、仅公共成员、包含私有成员等）。详情请查阅 .NET Framework 4.7 SDK 文档。

### 显示各种杂项

最后但同样重要的是，你还有一个辅助方法，它仅显示传入类型的各种统计信息（指示该类型是否为泛型、基类是什么、是否为密封类型等）。

```csharp
// Just for good measure.
static void ListVariousStats(Type t)
{
    Console.WriteLine("***** Various Statistics *****");
    Console.WriteLine("Base class is: {0}", t.BaseType);
    Console.WriteLine("Is type abstract? {0}", t.IsAbstract);
    Console.WriteLine("Is type sealed? {0}", t.IsSealed);
    Console.WriteLine("Is type generic? {0}", t.IsGenericTypeDefinition);
    Console.WriteLine("Is type a class type? {0}", t.IsClass);
    Console.WriteLine();
}
```

### 实现 `Main()`

`Program` 类的 `Main()` 方法会提示用户输入类型的完全限定名称。获取此字符串数据后，将其传递给 `Type.GetType()` 方法，并将提取的 `System.Type` 发送给每个辅助方法。此过程会重复，直到用户按下 Q 键终止应用程序。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Welcome to MyTypeViewer *****");
    string typeName = "";
    do
    {
        Console.WriteLine("\nEnter a type name to evaluate");
        Console.Write("or enter Q to quit: ");
        // Get name of type.
        typeName = Console.ReadLine();
        // Does user want to quit?
        if (typeName.Equals("Q", StringComparison.OrdinalIgnoreCase))
        {
            break;
        }
        // Try to display type.
        try
        {
            Type t = Type.GetType(typeName);
            Console.WriteLine("");
            ListVariousStats(t);
            ListFields(t);
            ListProps(t);
            ListMethods(t);
            ListInterfaces(t);
        }
        catch
        {
            Console.WriteLine("Sorry, can't find type");
        }
    } while (true);
}
```

此时，`MyTypeViewer.exe` 已准备好进行测试。例如，运行你的应用程序并输入以下完全限定名称（请注意，你调用 `Type.GetType()` 的方式要求区分大小写的字符串名称）：

*   `System.Int32`
*   `System.Collections.ArrayList`
*   `System.Threading.Thread`
*   `System.Void`

*   `System.IO.BinaryWriter`
*   `System.Math`
*   `System.Console`
*   `MyTypeViewer.Program`

例如，以下是指定`System.Math`时的一些部分输出：

```
***** Welcome to MyTypeViewer *****
Enter a type name to evaluate
or enter Q to quit: System.Math
***** Various Statistics *****
Base class is: System.Object
Is type abstract? True
Is type sealed? True
Is type generic? False
Is type a class type? True
***** Fields *****
->PI
->E
***** Properties *****
***** Methods *****
->Acos
->Asin
->Atan
->Atan2
->Ceiling
->Ceiling
->Cos
...
```

## 反射泛型类型

当你调用`Type.GetType()`来获取泛型类型的元数据描述时，必须使用一种特殊语法，该语法涉及一个“反引号”字符（`` ` ``），后跟一个表示该类型支持的泛型参数数量的数值。例如，如果要打印`System.Collections.Generic.List<T>`的元数据描述，你需要将以下字符串传递给应用程序：

```
System.Collections.Generic.List`1
```

这里，你使用了数值`1`，因为`List<T>`只有一个类型参数。但是，如果你想反射`Dictionary<TKey, TValue>`，则需要提供数值`2`，如下所示：

```
System.Collections.Generic.Dictionary`2
```

## 反射方法参数和返回值

到目前为止，一切顺利！让我们对当前应用程序进行一个小的增强。具体来说，你将更新`ListMethods()`辅助函数，使其不仅列出给定方法的名称，还列出返回类型和传入参数类型。`MethodInfo`类型为此提供了`ReturnType`属性和`GetParameters()`方法。在以下修改后的代码中，请注意你使用嵌套的`foreach`循环（未使用 LINQ）构建了一个包含每个参数类型和名称的字符串：

```csharp
static void ListMethods(Type t)
{
    Console.WriteLine("***** Methods *****");
    MethodInfo[] mi = t.GetMethods();
    foreach (MethodInfo m in mi)
    {
        // Get return type.
        string retVal = m.ReturnType.FullName;
        string paramInfo = "( ";
        // Get params.
        foreach (ParameterInfo pi in m.GetParameters())
        {
            paramInfo += string.Format("{0} {1} ", pi.ParameterType, pi.Name);
        }
        paramInfo += " )";
        // Now display the basic method sig.
        Console.WriteLine("->{0} {1} {2}", retVal, m.Name, paramInfo);
    }
    Console.WriteLine();
}
```

如果你现在运行这个更新后的应用程序，你会发现给定类型的方法信息更加详细。如果你将老朋友`System.Object`作为输入提供给程序，将显示以下方法：

```
***** Methods *****
->System.String ToString ( )
->System.Boolean Equals ( System.Object obj )
->System.Boolean Equals ( System.Object objA System.Object objB )
->System.Boolean ReferenceEquals ( System.Object objA System.Object objB )
->System.Int32 GetHashCode ( )
->System.Type GetType ( )
```

`ListMethods()`的当前实现很有帮助，因为你可以直接使用`System.Reflection`对象模型检查每个参数和方法的返回类型。作为一个极端的捷径，请注意所有`XXXInfo`类型（`MethodInfo`、`PropertyInfo`、`EventInfo`等）都已重写`ToString()`以显示所请求项的签名。因此，你也可以如下实现`ListMethods()`（再次使用 LINQ，你只需选择所有`MethodInfo`对象，而不仅仅是`Name`值）：

```csharp
static void ListMethods(Type t)
{
    Console.WriteLine("***** Methods *****");
    var methodNames = from n in t.GetMethods() select n;
    foreach (var name in methodNames)
        Console.WriteLine("->{0}", name);
    Console.WriteLine();
}
```

有趣的东西，对吧？显然，`System.Reflection`命名空间和`System.Type`类允许你反射类型的许多其他方面，超出了`MyTypeViewer`当前显示的内容。如你所愿，你可以获取类型的事件、获取给定成员的泛型参数列表，并收集数十个其他细节。

尽管如此，此时你已经创建了一个（有一定能力的）对象浏览器。当然，主要的限制是你无法反射当前程序集（`MyTypeViewer`）或始终可访问的`mscorlib.dll`之外的程序集。这就引出了一个问题：“我如何构建能够加载（并反射）编译时未引用的程序集的应用程序？”很高兴你问到这个问题。

### 源代码

你可以在`Chapter``15`子目录中找到`MyTypeViewer`项目。

## 动态加载程序集

在第 14 章中，你了解了 CLR 在探测外部引用的程序集时如何查阅程序集清单。然而，很多时候你需要以编程方式动态加载程序集，即使该程序集在清单中没有记录。正式地说，按需加载外部程序集的行为被称为动态加载。

`System.Reflection`定义了一个名为`Assembly`的类。使用这个类，你可以动态加载程序集，并发现程序集本身的属性。通过`Assembly`类型，你可以动态加载私有或共享程序集，以及加载位于任意位置的程序集。本质上，`Assembly`类提供了方法（特别是`Load()`和`LoadFrom()`），允许你以编程方式提供与客户端`*.config`文件中相同类型的信息。

为了演示动态加载，创建一个名为`ExternalAssemblyReflector`的新控制台应用程序项目。你的任务是构建一个`Main()`方法，提示用户输入要动态加载的程序集的友好名称。你将把`Assembly`引用传递给一个名为`DisplayTypes()`的辅助方法，该方法将简单地打印出它包含的每个类、接口、结构、枚举和委托的名称。代码非常简单。

# 使用反射查看外部程序集

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Reflection;
using System.IO; // For FileNotFoundException definition.
namespace ExternalAssemblyReflector
{
    class Program
    {
        static void DisplayTypesInAsm(Assembly asm)
        {
            Console.WriteLine("\n***** Types in Assembly *****");
            Console.WriteLine("->{0}", asm.FullName);
            Type[] types = asm.GetTypes();
            foreach (Type t in types)
                Console.WriteLine("Type: {0}", t);
            Console.WriteLine("");
        }
        static void Main(string[] args)
        {
            Console.WriteLine("***** External Assembly Viewer *****");
            string asmName = "";
            Assembly asm = null;
            do
            {
                Console.WriteLine("\nEnter an assembly to evaluate");
                Console.Write("or enter Q to quit: ");
                // Get name of assembly.
                asmName = Console.ReadLine();
                // Does user want to quit?
                if (asmName.Equals("Q",StringComparison.OrdicalIgnoreCase))
                {
                    break;
                }
                // Try to load assembly.
                try
                {
                    asm = Assembly.Load(asmName);
                    DisplayTypesInAsm(asm);
                }
                catch
                {
                    Console.WriteLine("Sorry, can't find assembly.");
                }
            } while (true);
        }
    }
}
```

请注意，静态方法`Assembly.Load()`只传递了你想要加载到内存中的程序集的友好名称。因此，如果你想反射`CarLibrary.dll`，你需要将`CarLibrary.dll`二进制文件复制到`ExternalAssemblyReflector`应用程序的`\bin\Debug`目录下才能运行此程序。完成后，你将看到类似于以下的输出：

```
***** External Assembly Viewer *****
Enter an assembly to evaluate
or enter Q to quit: CarLibrary
***** Types in Assembly *****
->CarLibrary, Version=2.0.0.0, Culture=neutral, PublicKeyToken=33a2bc294331e8b9
Type: CarLibrary.MusicMedia
Type: CarLibrary.EngineState
Type: CarLibrary.Car
Type: CarLibrary.SportsCar
Type: CarLibrary.MiniVan
```

如果你想让`ExternalAssemblyReflector`更灵活，你可以更新代码，使用`Assembly.LoadFrom()`而不是`Assembly.Load()`来加载外部程序集，如下所示：

```csharp
try
{
    asm = Assembly.LoadFrom(asmName);
    DisplayTypesInAsm(asm);
}
```

通过这样做，你可以输入要查看的程序集的绝对路径（例如，`C:\MyApp\MyAsm.dll`）。本质上，`Assembly.LoadFrom()`允许你以编程方式提供一个`<codeBase>`值。通过此调整，你现在可以向控制台应用程序项目传递完整路径。因此，如果`CarLibrary.dll`位于`C:\MyCode`下，你可以输入以下内容：

```
***** External Assembly Viewer *****
Enter an assembly to evaluate
or enter Q to quit: C:\MyCode\CarLibrary.dll
***** Types in Assembly *****
->CarLibrary, Version=2.0.0.0, Culture=neutral, PublicKeyToken=33a2bc294331e8b9
Type: CarLibrary.EngineState
Type: CarLibrary.Car
Type: CarLibrary.SportsCar
Type: CarLibrary.MiniVan
```

**源代码**

你可以在第 15 章子目录中找到`ExternalAssemblyReflector`项目。

## 反射共享程序集

`Assembly.Load()`方法已被多次重载。其中一个变体允许你指定区域性值（用于本地化程序集），以及版本号和公钥令牌值（用于共享程序集）。统称而言，标识程序集的一组项目称为**显示名称**。显示名称的格式是一个逗号分隔的名称-值对字符串，以程序集的友好名称开头，后跟可选的限定符（可以按任意顺序出现）。以下是需要遵循的模板（可选项目出现在括号中）：

```
Name (,Version = major.minor.build.revision) (,Culture = culture token)
(,PublicKeyToken= public key token)
```

在构造显示名称时，约定`PublicKeyToken=null`表示需要绑定和匹配非强名称程序集。此外，`Culture=""`表示匹配目标机器的默认区域性。示例如下：

```csharp
// Load version 1.0.0.0 of CarLibrary using the default culture.
Assembly a =
Assembly.Load(@"CarLibrary, Version=1.0.0.0, PublicKeyToken=null, Culture=""");
```

还要注意，`System.Reflection`命名空间提供了`AssemblyName`类型，它允许你将前面的字符串信息表示为一个方便的对象变量。通常，这个类与`System.Version`一起使用，后者是程序集版本号的面向对象包装器。一旦你建立了显示名称，就可以将其传递给重载的`Assembly.Load()`方法，如下所示：

```csharp
// Make use of AssemblyName to define the display name.
AssemblyName asmName;
asmName = new AssemblyName();
asmName.Name = "CarLibrary";
Version v = new Version("1.0.0.0");
asmName.Version = v;
Assembly a = Assembly.Load(asmName);
```

要从全局程序集缓存（GAC）加载共享程序集，`Assembly.Load()`参数必须指定一个`PublicKeyToken`值。例如，假设你有一个名为`SharedAsmReflector`的新控制台应用程序项目，并且想要加载.NET 基类库提供的`System.Windows.Forms.dll`程序集的 4.0.0.0 版本。鉴于该程序集中的类型数量相当大，以下应用程序使用一个简单的 LINQ 查询仅打印出公共枚举的名称：

# SharedAsmReflector 示例与后期绑定

## 源代码

你可以在第 15 章子目录中找到 `SharedAsmReflector` 项目。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Reflection;
using System.IO;
namespace SharedAsmReflector
{
    public class SharedAsmReflector
    {
        private static void DisplayInfo(Assembly a)
        {
            Console.WriteLine("***** Info about Assembly *****");
            Console.WriteLine("Loaded from GAC? {0}", a.GlobalAssemblyCache);
            Console.WriteLine("Asm Name: {0}", a.GetName().Name);
            Console.WriteLine("Asm Version: {0}", a.GetName().Version);
            Console.WriteLine("Asm Culture: {0}",
                a.GetName().CultureInfo.DisplayName);
            Console.WriteLine("\nHere are the public enums:");
            // Use a LINQ query to find the public enums.
            Type[] types = a.GetTypes();
            var publicEnums = from pe in types where pe.IsEnum &&
                pe.IsPublic select pe;
            foreach (var pe in publicEnums)
            {
                Console.WriteLine(pe);
            }
        }
        static void Main(string[] args)
        {
            Console.WriteLine("***** The Shared Asm Reflector App *****\n");
            // Load System.Windows.Forms.dll from GAC.
            string displayName = null;
            displayName = "System.Windows.Forms," +
                "Version=4.0.0.0," +
                "PublicKeyToken=b77a5c561934e089," +
                @"Culture=""";
            Assembly asm = Assembly.Load(displayName);
            DisplayInfo(asm);
            Console.WriteLine("Done!");
            Console.ReadLine();
        }
    }
}
```

至此，您应该已经理解了如何使用 `System.Reflection` 命名空间的一些核心成员在运行时发现元数据。当然，尽管这很“酷”，但您在工作中可能并不需要频繁地构建自定义对象浏览器。不过请记住，反射服务是许多常见编程活动（包括后期绑定）的基础。

### 理解后期绑定

简单来说，后期绑定是一种技术，它允许您在运行时创建给定类型的实例并调用其成员，而无需在编译时硬编码其存在。当您构建一个需要后期绑定到外部程序集中某个类型的应用程序时，您无需设置对该程序集的引用；因此，调用方的清单中不会直接列出该程序集。

乍一看，后期绑定的价值并不明显。确实，如果您可以“早期绑定”到一个对象（例如，添加程序集引用并使用 C# 的 `new` 关键字分配类型），您应该优先这样做。原因之一在于，早期绑定允许您在编译时（而非运行时）确定错误。尽管如此，后期绑定在您可能构建的任何可扩展应用程序中都扮演着关键角色。您将在本章末尾的“构建可扩展应用程序”一节中，有机会构建这样一个“可扩展”程序。在此之前，让我们先研究一下 `Activator` 类的作用。

### `System.Activator` 类

`System.Activator` 类（定义在 `mscorlib.dll` 中）是 .NET 后期绑定过程的关键。对于当前示例，您只对 `Activator.CreateInstance()` 方法感兴趣，该方法用于通过后期绑定创建类型的实例。此方法已被多次重载，以提供极大的灵活性。`CreateInstance()` 成员最简单的变体接受一个有效的 `Type` 对象，该对象描述了您想要在运行时动态分配到内存中的实体。

创建一个名为 `LateBindingApp` 的新控制台应用程序项目，并通过 C# 的 `using` 关键字导入 `System.IO` 和 `System.Reflection` 命名空间。现在，按如下方式更新 `Program` 类：

```csharp
// This program will load an external library,
// and create an object using late binding.
public class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with Late Binding *****");
        // Try to load a local copy of CarLibrary.
        Assembly a = null;
        try
        {
            a = Assembly.Load("CarLibrary");
        }
        catch(FileNotFoundException ex)
        {
            Console.WriteLine(ex.Message);
            return;
        }
        if(a != null)
            CreateUsingLateBinding(a);
        Console.ReadLine();
    }
    static void CreateUsingLateBinding(Assembly asm)
    {
        try
        {
            // Get metadata for the Minivan type.
            Type miniVan = asm.GetType("CarLibrary.MiniVan");
            // Create a Minivan instance on the fly.
            object obj = Activator.CreateInstance(miniVan);
            Console.WriteLine("Created a {0} using late binding!", obj);
        }
        catch(Exception ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}
```

现在，在运行此应用程序之前，您需要使用 Windows 资源管理器手动将 `CarLibrary.dll` 的副本放置到新应用程序的 `bin\Debug` 文件夹中。原因是您调用了 `Assembly.Load()`；因此，CLR 只会在客户端文件夹中进行探测。（如果您愿意，可以使用 `Assembly.LoadFrom()` 输入程序集的路径；但没必要这样做。）

> **注意**：对于此示例，不要使用 Visual Studio 添加对 `CarLibrary.dll` 的引用！那样会将此库记录到客户端的清单中。后期绑定的全部意义在于，您试图创建一个在编译时未知的对象。

请注意，`Activator.CreateInstance()` 方法返回一个 `System.Object`，而不是强类型的 `MiniVan`。因此，如果您对 `obj` 变量应用点运算符，将无法看到 `MiniVan` 类的任何成员。乍一看，您可能认为可以通过显式强制转换来解决此问题，如下所示：

```csharp
// Cast to get access to the members of MiniVan?
// Nope! Compiler error!
object obj = (MiniVan)Activator.CreateInstance(minivan);
```

然而，由于您的程序没有添加对 `CarLibrary.dll` 的引用，您无法使用 C# 的 `using` 关键字导入 `CarLibrary` 命名空间，因此在强制转换操作中无法使用 `MiniVan`！请记住，后期绑定的全部意义在于创建那些在编译时没有其知识的对象实例。鉴于此，您如何调用存储在 `System.Object` 引用中的 `MiniVan` 对象的底层方法呢？答案当然是使用反射。

### 调用无参数的方法

假设您想要调用 `MiniVan` 的 `TurboBoost()` 方法。回想一下，此方法会将引擎状态设置为“熄火”并显示一个信息消息框。第一步是使用 `Type.GetMethod()` 获取 `TurboBoost()` 方法的 `MethodInfo` 对象。然后，从得到的 `MethodInfo` 中，您可以使用 `Invoke()` 调用 `MiniVan.TurboBoost`。`MethodInfo.Invoke()` 要求您传入所有要提供给 `MethodInfo` 所表示方法的参数。这些参数由一个 `System.Object` 类型的数组表示（因为给定方法的参数可以是任意数量的各种实体）。

鉴于 `TurboBoost()` 不需要任何参数，您可以直接传递 `null`（表示“此方法没有参数”）。按如下方式更新您的 `CreateUsingLateBinding()` 方法：

```csharp
static void CreateUsingLateBinding(Assembly asm)
{
    try
    {
        // Get metadata for the Minivan type.
        Type miniVan = asm.GetType("CarLibrary.MiniVan");
        // Create the Minivan on the fly.
        object obj = Activator.CreateInstance(miniVan);
        Console.WriteLine("Created a {0} using late binding!", obj);
        // Get info for TurboBoost.
        MethodInfo mi = miniVan.GetMethod("TurboBoost");
        // Invoke method ('null' for no parameters).
        mi.Invoke(obj, null);
    }
    catch(Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

此时，一旦调用 `TurboBoost()` 方法，您将看到图 15-2 中所示的消息框。

![A340876_8_En_15_Fig2_HTML.jpg](img/A340876_8_En_15_Fig2_HTML.jpg)

`图 15-2.` 后期绑定的方法调用

### 调用带参数的方法

当您想使用后期绑定来调用需要参数的方法时，应将参数打包为一个松散类型的 `object` 数组。回想一下，`CarLibrary.dll` 的 2.0.0.0 版本在 `Car` 类中定义了以下方法：

```csharp
public void TurnOnRadio(bool musicOn, MusicMedia mm)
{
    public void TurnOnRadio(bool musicOn, MusicMedia mm)
    => MessageBox.Show(musicOn ? $"Jamming {mm}" : "Quiet time...");
}
```

此方法接受两个参数：一个布尔值，表示是否应打开或关闭汽车的音响系统；以及一个枚举，表示音乐播放器的类型。回想一下，此枚举的结构如下：

```csharp
public enum MusicMedia
{
    musicCd,    // 0
    musicTape,  // 1
    musicRadio, // 2
    musicMp3    // 3
}
```

以下是 `Program` 类的一个新方法，它调用 `TurnOnRadio()`。请注意，您正在使用 `MusicMedia` 枚举的底层数值来指定一个“收音机”媒体播放器。

```csharp
static void InvokeMethodWithArgsUsingLateBinding(Assembly asm)
{
    try
    {
        // 首先，获取跑车的元数据描述。
        Type sport = asm.GetType("CarLibrary.SportsCar");
        // 现在，创建跑车实例。
        object obj = Activator.CreateInstance(sport);
        // 带参数调用 TurnOnRadio()。
        MethodInfo mi = sport.GetMethod("TurnOnRadio");
        mi.Invoke(obj, new object[] { true, 2 });
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

理想情况下，至此你已经能够理解反射、动态加载和后期绑定之间的关系。可以肯定的是，反射 API 提供了许多超出此处介绍范围的功能，但如果你有兴趣深入了解更多细节，现在应该已经具备了良好的基础。

不过，你可能仍然想知道在自己的应用程序中究竟何时应该使用这些技术。本章的结论部分将阐明这个问题；然而，接下来要探讨的主题是 .NET 特性的作用。

#### 源代码

你可以在 `Chapter` `15` 子目录中找到 `LateBindingApp` 项目。

## 理解 .NET 特性的作用

如本章开头所述，.NET 编译器的作用之一是为所有定义和引用的类型生成元数据描述。除了程序集中包含的这些标准元数据之外，.NET 平台还提供了一种方式，让程序员能够使用特性将额外的元数据嵌入到程序集中。简而言之，特性不过是可应用于给定类型（类、接口、结构等）、成员（属性、方法等）、程序集或模块的代码注解。

.NET 特性是扩展抽象基类 `System.Attribute` 的类类型。在探索 .NET 命名空间时，你会发现许多可以在应用程序中使用的预定义特性。此外，你也可以通过创建从 `Attribute` 派生的新类型来构建自定义特性，以进一步限定类型的行为。

.NET 基类库在各个命名空间中提供了大量特性。表 15-3 列出了部分预定义特性——但绝非全部。

`表 15-3.` 预定义特性小样本

| 特性 | 含义 |
| --- | --- |
| `[CLSCompliant]` | 强制被注解的项符合公共语言规范（CLS）的规则。请记住，符合 CLS 规范的类型保证可以在所有 .NET 编程语言中无缝使用。 |
| `[DllImport]` | 允许 .NET 代码调用任何基于非托管 C 或 C++ 的代码库，包括底层操作系统的 API。请注意，`[DllImport]` 不用于与基于 COM 的软件通信。 |
| `[Obsolete]` | 标记已弃用的类型或成员。如果其他程序员尝试使用此类项，他们将收到编译器警告，描述其错误所在。 |
| `[Serializable]` | 将类或结构标记为“可序列化”，意味着它能够将其当前状态持久化到流中。 |
| `[NonSerialized]` | 指定类或结构中的某个字段在序列化过程中不应被持久化。 |
| `[ServiceContract]` | 将方法标记为由 WCF 服务实现的协定。 |

需要理解的是，当你在代码中应用特性时，嵌入的元数据本质上毫无用处，除非另一段软件显式地反射这些信息。如果不是这种情况，嵌入在程序集中的元数据片段将被忽略，且完全无害。

### 特性消费者

正如你所料，.NET 4.7 Framework SDK 附带了大量确实在寻找各种特性的实用工具。C# 编译器（`csc.exe`）本身已被预先编程，能够在编译周期中发现各种特性的存在。例如，如果 C# 编译器遇到 `[CLSCompliant]` 特性，它会自动检查被注解的项，确保其只公开符合 CLS 规范的构造。再举一个例子，如果 C# 编译器发现某个项带有 `[Obsolete]` 特性，它会在 Visual Studio 错误列表窗口中显示编译器警告。

除了开发工具之外，.NET 基类库中的许多方法也被预先编程，能够反射特定的特性。例如，如果你想将对象的状态持久化到文件中，只需用 `[Serializable]` 特性注解你的类或结构即可。如果 `BinaryFormatter` 类的 `Serialize()` 方法遇到此特性，对象就会自动以紧凑的二进制格式持久化到文件中。

最后，你可以构建应用程序，使其能够反射你自己的自定义特性以及 .NET 基类库中的任何特性。通过这样做，你实际上可以创建一组由特定程序集理解的“关键字”。

### 在 C# 中应用特性

# 为了演示在 C# 中应用特性的过程

创建一个名为 `ApplyingAttributes` 的新控制台应用程序项目。假设你想构建一个名为 `Motorcycle` 的类，该类可以以二进制格式持久化。为此，只需将 `[Serializable]` 特性应用于类定义即可。如果你有一个不应被持久化的字段，可以应用 `[NonSerialized]` 特性。

```csharp
// 此类可以保存到磁盘。
[Serializable]
public class Motorcycle
{
    // 但是，此字段不会被持久化。
    [NonSerialized]
    float weightOfCurrentPassengers;
    // 这些字段仍然是可序列化的。
    bool hasRadioSystem;
    bool hasHeadSet;
    bool hasSissyBar;
}
```

## 特性应用于“紧随其后的”项

例如，`Motorcycle` 类中唯一不可序列化的字段是 `weightOfCurrentPassengers`。其余字段是可序列化的，因为整个类已被 `[Serializable]` 注解。

此时，不必关心对象序列化的实际过程（第 20 章将详细讨论）。只需注意，当你想应用特性时，特性名称被夹在方括号之间。

一旦此类被编译，你可以使用 `ildasm.exe` 查看额外的元数据。请注意，这些特性使用 `serializable` 标记（见 `Motorcycle` 类内部的红色三角形）和 `notserialized` 标记（在 `weightOfCurrentPassengers` 字段上；见图 15-3）。

![A340876_8_En_15_Fig3_HTML.jpg](img/A340876_8_En_15_Fig3_HTML.jpg)

**图 15-3.** `ildasm.exe` 中显示的特性

正如你可能猜到的，单个项可以应用多个特性。假设你有一个遗留的 C# 类类型（`HorseAndBuggy`），它被标记为可序列化，但现在被认为已过时，不适合当前开发。与其从代码库中删除该类定义（并冒着破坏现有软件的风险），不如用 `[Obsolete]` 特性标记该类。要为单个项应用多个特性，只需使用逗号分隔的列表，如下所示：

```csharp
[Serializable, Obsolete("使用其他车辆！")]
public class HorseAndBuggy
{
    // ...
}
```

或者，你也可以通过堆叠每个特性来为单个项应用多个特性（最终结果相同）：

```csharp
[Serializable]
[Obsolete("使用其他车辆！")]
public class HorseAndBuggy
{
    // ...
}
```

### C# 特性简写符号