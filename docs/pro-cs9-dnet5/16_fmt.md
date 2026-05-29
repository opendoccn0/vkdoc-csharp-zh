# 十六、构建和配置类库

对于本书到目前为止的大多数例子，你已经创建了“独立的”可执行应用，其中所有的编程逻辑都被打包在一个单独的汇编(`*.dll`)中，并使用`dotnet.exe`(或者以汇编命名的`dotnet.exe`的副本)来执行。这些程序集使用的内存比。NET 核心基本类库。虽然有些简单。NET 核心程序可能只使用基本类库来构建，您(或您的队友)将可重用的编程逻辑隔离到可以在应用之间共享的`自定义`类库(`*.dll`文件)中可能是很平常的事情。

在这一章中，你将从学习把类型划分成。NET 核心命名空间。在此之后，您将深入了解。NET 核心，NET 核心和。NET 标准、应用配置、发布。NET 核心控制台应用，并将您的库打包成可重用的 NuGet 包。

## 定义自定义命名空间

在深入库部署和配置方面之前，第一项任务是了解将自定义类型打包到。NET 核心命名空间。到本文的这一点，您已经构建了一些小型测试程序，这些程序利用了。净核心宇宙(`System`，特指)。但是，当您构建具有许多类型的大型应用时，将相关类型分组到自定义命名空间中会很有帮助。在 C# 中，这是通过使用`namespace`关键字来完成的。创建共享程序集时，显式定义自定义命名空间甚至更加重要，因为其他开发人员将需要引用该库并导入您的自定义命名空间来使用您的类型。自定义命名空间还通过将您的自定义类与可能同名的其他自定义类隔离开来，来防止名称冲突。

为了直接调查这些问题，首先创建一个新的。名为 CustomNamespaces 的. NET 核心控制台应用项目。现在，假设您正在开发一个名为`Square`、`Circle`和`Hexagon`的几何类集合。鉴于它们的相似性，您希望将它们分组到一个独特的名称空间中，这个名称空间在`CustomNamespaces.exe`程序集内被称为`MyShapes`。

虽然 C# 编译器对包含多种类型的单个 C# 代码文件没有问题，但在团队环境中工作时，这可能会有问题。如果您正在处理`Circle`类型，而您的同事需要处理`Hexagon`类，那么您将不得不轮流处理单块文件，或者面临难以解决的(至少是耗时的)合并冲突。

更好的方法是将每个类放在自己的文件中，每个类都有一个名称空间定义。为了确保每个类型都被打包到同一个逻辑组中，只需将给定的类定义包装在同一个名称空间范围内，如下所示:

```cs
namespace MyShapes
{
  // Circle class
  public class Circle { /* Interesting methods... */ }
}

// Hexagon.cs
namespace MyShapes
{
  // Hexagon class
  public class Hexagon { /* More interesting methods... */ }
}

// Square.cs
namespace MyShapes
{
  // Square class
  public class Square { /* Even more interesting methods...*/}
}
```

Guidance

每个代码文件中只有一个类被认为是最佳实践。虽然一些早期的例子没有做到这一点，但这是为了简化教学。在本书中，我的意图是总是将每个类分离到它自己的文件中。

注意`MyShapes`名称空间是如何充当这些类的概念“容器”的。当另一个名称空间(比如`CustomNamespaces`)想要使用单独名称空间中的类型时，可以使用`using`关键字，就像使用。NET 核心基类库，如下所示:

```cs
// Bring in a namespace from the base class libraries.
using System;
// Make use of types defined the MyShapes namespace.
using MyShapes;

Hexagon h = new Hexagon();
Circle c = new Circle();
Square s = new Square();
```

对于这个例子，假设定义`MyShapes`名称空间的 C# 文件是同一个控制台应用项目的一部分；换句话说，所有文件都被编译成一个程序集。如果在外部程序集中定义了`MyShapes`名称空间，那么在成功编译之前，还需要添加一个对该库的引用。在这一章中，你将学到构建使用外部库的应用的所有细节。

### 解析具有完全限定名的名称类

从技术上讲，当引用外部命名空间中定义的类型时，不需要使用 C# `using`关键字。您可以使用类型的`完全限定名`，您可能还记得第一章中的内容，这是以定义名称空间为前缀的类型名。这里有一个例子:

```cs
// Note we are not importing MyShapes anymore!
using System;

MyShapes.Hexagon h = new MyShapes.Hexagon();
MyShapes.Circle c = new MyShapes.Circle();
MyShapes.Square s = new MyShapes.Square();
```

通常，不需要使用完全限定名。它不仅需要更多的击键次数，而且在代码大小或执行速度方面没有任何区别。事实上，在 CIL 代码中，类型总是用完全限定名定义。从这个角度来看，C# `using`关键字仅仅是一个节省打字时间的工具。

但是，当使用包含同名类型的多个命名空间时，完全限定名有助于(有时是必要的)避免潜在的名称冲突。假设您有一个名为`My3DShapes`的新名称空间，它定义了以下三个类，能够以令人惊叹的 3D 方式呈现形状:

```cs
// Another shape-centric namespace.
//Circle.cs
namespace My3DShapes
{
  // 3D Circle class.
  public class Circle { }
}
//Hexagon.cs
namespace My3DShapes
{
  // 3D Hexagon class.
  public class Hexagon { }
}
//Square.cs
namespace My3DShapes
{
  // 3D Square class.
  public class Square { }
}
```

如果如下所示更新顶级语句，会出现几个编译时错误，因为两个命名空间都定义了同名的类:

```cs
// Ambiguities abound!
using System;
using MyShapes;
using My3DShapes;

// Which namespace do I reference?
Hexagon h = new Hexagon(); // Compiler error!
Circle c = new Circle();   // Compiler error!
Square s = new Square();   // Compiler error!
```

可以使用类型的完全限定名来解决这种不确定性，如下所示:

```cs
// We have now resolved the ambiguity.
My3DShapes.Hexagon h = new My3DShapes.Hexagon();
My3DShapes.Circle c = new My3DShapes.Circle();
MyShapes.Square s = new MyShapes.Square();
```

### 解析带有别名的名称类

C# `using`关键字还允许您为类型的完全限定名创建别名。这样做时，您定义了一个在编译时替换类型全名的标记。定义别名提供了解决名称冲突的第二种方法。这里有一个例子:

```cs
using System;
using MyShapes;
using My3DShapes;

// Resolve the ambiguity using a custom alias.
using The3DHexagon = My3DShapes.Hexagon;

// This is really creating a My3DShapes.Hexagon class.
The3DHexagon h2 = new The3DHexagon();
...
```

这种替代的`using`语法还允许您为冗长的名称空间创建别名。其中一个较长的基类库名称空间是`System.Runtime.Serialization.Formatters.Binary`，它包含一个名为`BinaryFormatter`的成员。如果您愿意，您可以创建一个`BinaryFormatter`的实例，如下所示:

```cs
using bfHome = System.Runtime.Serialization.Formatters.Binary;
bfHome.BinaryFormatter b = new bfHome.BinaryFormatter();
...
```

以及传统的`using`指令:

```markdown
# C# 命名空间与 .NET Core 程序集

```cs
using System.Runtime.Serialization.Formatters.Binary;
BinaryFormatter b = new BinaryFormatter();
...
```

在游戏的这一点上，没有必要关心这个 `BinaryFormatter` 类是用来做什么的（你会在第二十章中研究这个类）。现在，只要记住 C# `using` 关键字可以用来为冗长的完全限定名定义别名，或者更常见的是，用来解决在导入多个定义同名类型的名称空间时可能出现的名称冲突。

> **Note**
>
> 请注意，过度使用 C# 别名会导致混乱的代码库。如果您团队中的其他程序员不知道您的自定义别名，他们可能会认为别名引用了基类库中的类型，当他们在文档中找不到这些标记时会变得非常困惑！

## 创建嵌套命名空间

在组织类型时，您可以自由地在其他命名空间中定义命名空间。基类库在许多地方都这样做，以提供更深层次的类型组织。例如，`IO` 名称空间嵌套在 `System` 中以产生 `System.IO`。

.NET Core 项目模板将 `Program.cs` 中的初始代码添加到以项目命名的名称空间中。这个基本名称空间被称为*根*名称空间。在此示例中，根命名空间由 .NET Core 模板为 `CustomNamespaces`，如下图所示：

```cs
namespace CustomNamespaces
{
  class Program
  {
  ...
  }
}
```

> **Note**
>
> 用顶级语句替换 `Program` / `Main()` 组合时，不能给这些顶级语句分配名称空间。

要在根名称空间中嵌套 `MyShapes` 和 `My3DShapes` 名称空间，有两种选择。第一种方法是简单地嵌套 `namespace` 关键字，就像这样：

```cs
namespace CustomNamespaces
{
    namespace MyShapes
    {
        // Circle class
        public class Circle
        {
            /* Interesting methods... */
        }
    }
}
```

另一种选择（也是更常见的）是在名称空间定义中使用“点符号”，如下所示：

```cs
namespace CustomNamespaces.MyShapes
{
    // Circle class
    public class Circle
    {
         /* Interesting methods... */
    }
}
```

命名空间不必直接包含任何类型。这允许开发人员使用名称空间来提供更高层次的范围。

假设您现在已经在 `CustomNamespaces` 根名称空间中嵌套了 `My3DShapes` 名称空间，那么您需要更新任何现有的 `using` 指令和类型别名，如下所示（假设您已经更新了嵌套在根名称空间下的所有示例类）：

```cs
using The3DHexagon = CustomNamespaces.My3DShapes.Hexagon;
using CustomNamespaces.MyShapes;
```

> **Guidance**
>
> 一种常见的做法是按目录将文件分组到一个命名空间中。如图所示，文件在目录结构中的位置对名称空间没有影响。但是，它确实使名称空间结构对其他开发人员来说更加清晰（和具体）。因此，许多开发人员和代码林挺工具希望名称空间与文件夹结构相匹配。

## 更改 Visual Studio 的根命名空间

如上所述，当您使用 Visual Studio（或 .NET Core CLI），应用的根命名空间的名称将与项目名称相同。从这一点开始，当您使用 Visual Studio 通过项目➤的“添加新项”菜单选项插入新的代码文件时，类型将自动包装在根命名空间中。如果您想更改根命名空间的名称，只需使用项目属性窗口的应用选项卡访问“默认命名空间”选项（参见图 16-1）。

![img/340876_10_En_16_Fig1_HTML.jpg](img/340876_10_En_16_Fig1_HTML.jpg)

图 16-1。配置默认命名空间

> **Note**
>
> Visual Studio 属性页仍然将根命名空间称为默认的命名空间。接下来你会看到为什么我称它为*根*名称空间。

如果不使用 Visual Studio（或者甚至使用 Visual Studio），也可以通过更新项目（`*.csproj`）文件来配置根命名空间。.NET Core 项目，在 Visual Studio 中编辑项目文件就像在解决方案资源管理器中双击项目文件一样简单（或者在解决方案资源管理器中右击项目文件并选择“编辑项目文件”）。文件打开后，通过添加 `RootNamespace` 节点来更新主 `PropertyGroup`，如下所示：

```cs
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net5.0</TargetFramework>
    <RootNamespace>CustomNamespaces2</RootNamespace>
  </PropertyGroup>

</Project>
```

目前为止，一切顺利。既然您已经看到了关于如何将自定义类型打包到组织良好的命名空间中的一些细节，那么让我们快速回顾一下 .NET Core 组件。此后，您将深入研究创建、部署和配置自定义类库的细节。

## .NET Core 组件的作用

.NET Core 应用是由任意数量的*组件*拼凑而成的。简而言之，程序集是由 .NET Core 运行时。尽管如此，.NET Core 程序集与以前的 Windows 二进制文件具有相同的文件扩展名（`*.exe` 或 `*.dll`），它们与那些文件几乎没有共同之处。在解开最后一个陈述之前，让我们考虑一下汇编格式提供的一些好处。

### 程序集促进代码重用

由于您已经在前面的章节中构建了您的控制台应用项目，似乎所有的*应用*的功能都包含在您正在构建的可执行程序集中。您的应用利用了包含在始终可访问的 .NET Core 基本类库。

正如你可能知道的，一个*代码库*（也称为*类库*）是一个 `*.dll`，它包含了外部应用想要使用的类型。当您创建可执行程序集时，您无疑会在创建应用时利用大量系统提供的和自定义的代码库。但是，请注意，代码库不需要使用 `*.dll` 文件扩展名。可执行程序集完全有可能（尽管肯定不常见）使用外部可执行文件中定义的类型。由此看来，引用的 `*.exe` 也可以被认为是一个代码库。

不管代码库是如何打包的，.NET Core platform 允许您以独立于语言的方式重用类型。例如，您可以在 C# 中创建一个代码库，并在任何其他 .NET Core 编程语言中重用该库。不仅可以跨语言分配类型，还可以从中派生类型。C# 中定义的基类可以由 Visual Basic 中编写的类来扩展。F# 中定义的接口可以通过 C# 中定义的结构来实现，等等。重点是，当你开始把一个单一的可执行文件分解成许多个 .NET Core 程序集，您实现了一种与语言无关的代码重用形式。

### 程序集建立类型边界

回想一下，类型的*完全限定名*是通过将类型的名称空间（例如 `System`）作为其名称（例如 `Console`）的前缀来组成的。然而，严格地说，类型所在的程序集进一步建立了类型的标识。例如，如果您有两个唯一命名的程序集（比如，`MyCars.dll` 和 `YourCars.dll`，它们都定义了一个包含名为 `SportsCar` 的类的名称空间（`CarLibrary`），那么它们在 .NET Core 宇宙。

### 程序集是可版本化的单位

.NET Core 程序集被分配一个由四部分组成的数字版本号，形式为 `<major>.<minor>.<build>.<revision>`。（如果没有显式提供版本号，则会自动为程序集分配 1.0.0.0 版本（给定默认值）。NET Core 项目设置。）这个数字允许同一程序集的多个版本在一台机器上和谐共存。

### 程序集是自描述的

程序集被认为是*自描述的*，部分原因是它们在程序集的*清单*中记录了它们必须能够访问以正确运行的每个外部程序集。回想一下第一章中的内容，清单是描述程序集本身（名称、版本、所需的外部程序集等）的元数据块。

除了清单数据，程序集还包含描述组成的所有包含类型的元数据（成员名、实现的接口、基类、构造函数等）。因为程序集记录得如此详细，所以 .NET Core Runtime 不*也不*咨询 Windows 系统注册表来解析它的位置（与微软遗留的 COM 编程模型完全不同）。这种与注册中心的分离是使 .NET Core 应用可以在除 Windows 之外的其他操作系统上运行，并且支持多个版本的 .NET Core 在同一台机器上。

正如您将在本章中发现的，.NET Core Runtime 使用了一种全新的方案来解析外部代码库的位置。

## 了解 .NET Core 程序集的格式
```

# .NET Core 程序集结构详解

既然您已经了解了 .NET Core assembly，让我们换个话题，更好地了解一个程序集是如何组成的。从结构上讲，.NET 核心程序集（`*.dll` 或 `*.exe`）由以下元素组成：

*   操作系统（例如，Windows）文件头
*   CLR 文件头
*   CIL 队列
*   类型元数据
*   程序集清单
*   可选嵌入式资源

虽然前两个元素（操作系统和 CLR 头）是您通常可以忽略的数据块，但它们确实值得简单考虑一下。以下是每个元素的概述。

## 安装 C++ 分析工具

接下来的几节使用一个实用程序调用 `dumpbin.exe`，它是 `C++` 分析工具附带的。安装时，在快速搜索栏中输入 `C++` 评测工具，点击提示安装工具，如图 16-2 所示。

![img/340876_10_En_16_Fig2_HTML.jpg](img/340876_10_En_16_Fig2_HTML.jpg)

图 16-2。从快速启动安装 C++ 分析工具

这将打开带有所选工具的 Visual Studio 安装程序。或者，您可以自己启动 Visual Studio 安装程序，并选择如图 16-3 所示的组件。

![img/340876_10_En_16_Fig3_HTML.jpg](img/340876_10_En_16_Fig3_HTML.jpg)

图 16-3。安装 C++ 分析工具

## 操作系统（Windows）文件头

操作系统文件头确定了目标操作系统（在下面的示例中为 Windows）可以加载和操作程序集的事实。这个头数据还标识了操作系统托管的应用的种类（基于控制台、基于 GUI 或 `*.dll` 代码库）。

使用带有 `/headers` 标志的 `dumpbin.exe` 实用程序（通过开发者命令提示符）打开 `CarLibrary.dll` 文件（在书的回购中或在本章后面创建），如下所示：

```cs
dumpbin /headers CarLibrary.dll
```

这将显示程序集的操作系统头文件信息（在为 Windows 构建时，如下所示）。以下是 `CarLibrary.dll` 的（部分）窗口标题信息：

```cs
Dump of file carlibrary.dll
PE signature found
File Type: DLL

FILE HEADER VALUES
       14C machine (x86)
         3 number of sections
  BB89DC3D time date stamp
         0 file pointer to symbol table
         0 number of symbols
        E0 size of optional header
      2022 characteristics
             Executable
             Application can handle large (>2GB) addresses
             DLL
...
```

现在，记住这一点。NET 核心程序员永远不需要关心嵌入在 .NET 核心程序集中的标题数据的格式。除非你碰巧在建造一个新的 .NET Core language compiler（在这里，你会关心这些信息），你可以自由地保持幸福，不知道头数据的肮脏细节。但是，请注意，当操作系统将二进制映像加载到内存中时，这些信息是在幕后使用的。

## CLR 文件头

CLR 头是一个数据块。NET 核心程序集必须支持由 .NET 核心运行时。简而言之，这个头文件定义了许多标志，使运行时能够理解托管文件的布局。例如，存在标识元数据和资源在文件中的位置、生成程序集所依据的运行库版本、（可选）公钥的值等的标志。用 `/clrheader` 标志再次执行 `dumpbin.exe`。

```cs
dumpbin /clrheader CarLibrary.dll
```

您将看到给定的内部 CLR 头信息。NET 核心程序集，如下所示：

```cs
Dump of file CarLibrary.dll
File Type: DLL

  clr Header:

   48 cb
 2.05 runtime version
 2158 [ B7C] RVA [size] of MetaData Directory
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

同样，作为 .NET 核心开发人员，您不需要关心程序集的 CLR 头信息的血淋淋的细节。你只要明白 .NET Core assembly 包含这些数据，这些数据由。当图像数据加载到内存中时。现在将注意力转向一些在日常编程任务中更有用的信息。

## CIL 代码、类型元数据和程序集清单

在它的核心，一个汇编包含 CIL 代码，你还记得，这是一个平台和 CPU 无关的中间语言。在运行时，根据特定于平台和 CPU 的指令，使用实时（JIT）编译器动态编译内部 CIL。鉴于这种设计。NET 核心程序集确实可以在各种体系结构、设备和操作系统上执行。（尽管不理解 CIL 编程语言的细节，你也可以过上快乐而富有成效的生活，但第十九章提供了 CIL 语法和语义的介绍。）

程序集还包含完整描述所包含类型的格式以及该程序集引用的外部类型的格式的元数据。那个 .NET Core runtime 使用此元数据来解析类型（及其成员）在二进制文件中的位置，在内存中布置类型，并方便远程方法调用。您将了解 .NET 元数据格式在第十七章中。

一个程序集还必须包含一个关联的*清单*（也称为*程序集元数据*）。清单记录程序集内的每个*模块*，建立程序集的版本，并记录当前程序集引用的任何*外部*程序集。正如您将在本章中看到的，CLR 在定位外部程序集引用的过程中广泛使用了程序集清单。

## 可选程序集资源

最后，一个 .NET 核心程序集可能包含任意数量的嵌入式资源，如应用图标、图像文件、声音剪辑或字符串表。事实上 .NET 核心平台支持只包含本地化资源的附属程序集。如果您希望基于特定的文化（英语、德语等）来划分资源，这可能会很有用。）以构建国际软件为目的。生成附属程序集的主题超出了本文的范围。请参考 .NET 核心文档，如果您感兴趣，可以获得有关附属程序集和本地化的信息。

## 类库与控制台应用

到目前为止，本书中的例子几乎都是独家的。NET 核心控制台应用。如果你正在阅读这本书。NET 开发人员，这些就像 .NET 控制台应用，主要区别在于配置过程（稍后将介绍）以及它们运行的环境。NET 核心。控制台应用具有单一入口点（指定的 `Main()` 方法或顶级语句），可以与控制台交互，并且可以直接从操作系统启动。另一个区别是。网芯和。NET 控制台应用是控制台应用在。NET 核心是使用。NET 核心应用主机（`dotnet.exe`）。

另一方面，类库没有入口点，因此不能直接启动。它们用于封装逻辑、自定义类型等，并被其他类库和/或控制台应用引用。换句话说，类库是用来包含“的角色”中谈到的东西的。NET 核心程序集”一节。

## .NET 标准与 .NET 核心类库

。NET 核心类库运行在。网核，还有。NET 类库运行在. NET 上。非常简单。但是，这有一个问题。假设你有一个大的。NET 代码库，在您和您的团队的支持下（可能）进行了多年的开发。您和您的团队多年来构建的应用可能利用了大量的共享代码。也许是集中的日志记录、报告或特定领域的功能。

现在，您（和您的组织）想搬到。所有新开发的 NET Core。那些共享代码呢？将所有遗留代码重写为。NET 核心程序集可能会很重要，直到您的所有应用都被迁移到。NET Core，您必须支持两个版本（一个在。网和一个在。网芯）。这会让生产率嘎然而止。

幸运的是。NET Core 想通了这个场景。。NET Standard 是一种新型的类库项目，由。NET 核心并可以被。NET 以及。NET 核心应用。不过，在你燃起希望之前，还有一个难题。NET（核心）5。稍后会有更多内容。

## .NET 标准概述

每个 .NET 标准版定义了一组所有人都必须支持的通用 API。.NET 版本（.NET、.NET Core、Xamarin 等）要符合标准。例如，如果您要将类库构建为 .NET Standard 2.0 项目，它可以被 .NET 4.6.1+ 和 .NET Core 2.0+（加上各种版本的 Xamarin、Mono、Universal Windows Platform、Unity）使用。

这意味着您可以将代码从 .NET 类库转换成 .NET Standard 2.0 类库，它们可以由 .NET Core 和 .NET 应用使用。这比支持相同代码的重复拷贝（每个框架一个）要好得多。

现在开始抓东西。每个 .NET 标准版代表了它所支持的框架的最小公分母。这意味着版本越低，你在类库中能做的就越少。而 .NET（核心）5 和 .NET Core 3.1 都可以引用 .NET Standard 2.0 库，但不能在 .NET Standard 2.0 库中使用大量 C# 8.0（或任何 C# 9.0）功能。你必须使用 .NET Standard 2.1，完全支持 C# 8.0 和 C# 9.0。还有 .NET 4.8（原版的最新/最后版本 .NET Framework）只上升到 .NET Standard 2.0。

对于在新的应用中利用现有代码来说，这仍然是一个很好的机制，但不是一个灵丹妙药。

## 配置应用

虽然有可能保留您的所需的所有信息在 .NET Core 应用的源代码中，能够在运行时更改某些值在大多数重要的应用中是至关重要的。这通常是通过应用附带的配置文件来完成的。

> **Note**
>
> 以前的 .NET 框架主要依赖于名为 `app.config`（对于 ASP.NET 应用来说，名为 `web.config`）的 XML 文件。虽然仍然可以使用基于 XML 的配置文件，但是配置的主要方法在 .NET Core 应用中是与 JavaScript 对象符号（JSON）文件一起使用的，如本节所示。配置将在“ASP.NET Core”和“WPF”章节中深入讨论。

为了演示这个过程，创建一个新的名为 `FunWithConfiguration` 的 .NET Core 控制台应用，并将以下包引用添加到您的项目中：

```cs
dotnet new console -lang c# -n FunWithConfiguration -o .\FunWithConfiguration -f net5.0
dotnet add FunWithConfiguration package Microsoft.Extensions.Configuration.Json
```

这为基于 JSON 文件的 .NET Core 配置子系统（及其依赖项）添加到您的项目中。为了利用这一点，首先在项目中添加一个名为 `appsettings.json` 的新 JSON 文件。更新项目文件，以确保在生成项目时，该文件始终被复制到输出目录中。

```cs
<ItemGroup>
  <None Update="appsettings.json">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

最后，更新文件以匹配以下内容：

```cs
{
  "CarName": "Suzy"
}
```

> **Note**
>
> 如果您不熟悉 JSON，它是一种名称-值对格式，每个对象都用花括号括起来。整个文件可以作为单个对象读取，子对象也用花括号标记。在本书的后面，您将使用更复杂的 JSON 文件。

最后一步是读取配置文件并获得 `CarName` 值。将 `Program.cs` 中的 `using` 语句更新如下：

```cs
using System;
using System.IO;
using Microsoft.Extensions.Configuration;
```

将 `Main()` 方法更新如下：

```cs
static void Main(string[] args)
{
  IConfiguration config = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json", true, true)
    .Build();
}
```

新的配置系统以一个 `ConfigurationBuilder` 开始。这允许您添加多个文件，设置属性（比如配置文件的位置），然后最终将配置构建到一个 `IConfiguration` 实例中。

一旦有了 `IConfiguration` 的实例，就可以像在 .NET 4.8 中一样使用它。将以下内容添加到 `Main()` 方法的底部，当您运行应用时，您将看到写入控制台的值：

```cs
Console.WriteLine($"My car's name is {config["CarName"]}");
Console.ReadLine();
```

除了 JSON 文件，还有支持环境变量、Azure Key Vault、命令行参数等的配置包。参考 .NET Core 文档以了解更多信息。

## 构建和使用 .NET Core 类库

开始探索 .NET Core 类库，您将首先创建一个包含一小组公共类型的 `*.dll` 程序集（名为 `CarLibrary`）。首先，创建章节解决方案。如果你还没有这样做，创建一个名为 `CarLibrary` 的类库，并将其添加到你的章节解决方案中。

```cs
dotnet new sln -n Chapter16_AllProjects
dotnet new classlib -lang c# -n CarLibrary -o .\CarLibrary -f net5.0
dotnet sln .\Chapter16_AllProjects.sln add .\CarLibrary
```

第一个命令在当前目录中创建一个名为 `Chapter16_AllProjects`（`-n`）的空解决方案文件。下一个命令创建一个新的 .NET 5.0（`-f`）类库名为 `CarLibrary`（`-n`），在子目录名为 `CarLibrary`（`-o`）中。输出（`-o`）位置是可选的。如果省略，将在与项目名称同名的子目录中创建项目。最后一个命令将新项目添加到解决方案中。

> **Note**
>
> .NET Core CLI 有很好的帮助系统。要获得任何命令的帮助，请将 `-h` 添加到命令中。例如，要查看所有模板，请键入 `dotnet new -h`。要获得更多关于创建类库的信息，请键入 `dotnet new classlib -h`。

既然已经创建了项目和解决方案，就可以在 Visual Studio（或 Visual Studio Code）中打开它，开始构建类。打开解决方案后，删除自动生成的文件 `Class1.cs`。

你的汽车库的设计从 `EngineStateEnum` 和 `MusicMediaEnum` 枚举开始。向您的项目添加两个名为 `MusicMediaEnum.cs` 和 `EngineStateEnum.cs` 的文件，并分别添加以下代码：

```cs
//MusicMediaEnum.cs
namespace CarLibrary
{
    // Which type of music player does this car have?
    public enum MusicMediaEnum
    {
        MusicCd,
        MusicTape,
        MusicRadio,
        MusicMp3
    }
}
//EngineStateEnum.cs
namespace CarLibrary
{
    // Represents the state of the engine.
    public enum EngineStateEnum
    {
        EngineAlive,
        EngineDead
    }
}
```

接下来，添加一个名为 `Car` 的抽象基类，它通过自动属性语法定义各种状态数据。这个类还有一个名为 `TurboBoost()` 的抽象方法，它使用一个自定义枚举（`EngineState`）来表示汽车引擎的当前状态。将一个名为 `Car.cs` 的新 C# 类文件插入到您的项目中，该文件包含以下代码：

```cs
using System;

namespace CarLibrary
{
  // The abstract base class in the hierarchy.
  public abstract class Car
  {
    public string PetName {get; set;}
    public int CurrentSpeed {get; set;}
    public int MaxSpeed {get; set;}

    protected EngineStateEnum State = EngineStateEnum.EngineAlive;
    public EngineStateEnum EngineState => State;
    public abstract void TurboBoost();

    protected Car(){}
    protected Car(string name, int maxSpeed, int currentSpeed)
    {
      PetName = name;
      MaxSpeed = maxSpeed;
      CurrentSpeed = currentSpeed;
    }
  }
}
```

现在假设您有两个名为`MiniVan`和`SportsCar`的`Car`类型的直接后代。每个都通过控制台消息显示适当的消息来覆盖抽象的`TurboBoost()`方法。在你的项目中插入两个新的 C# 类文件，分别命名为`MiniVan.cs`和`SportsCar.cs`。用相关代码更新每个文件中的代码。

```cs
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
      Console.WriteLine("Ramming speed! Faster is better...");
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
      // Minivans have poor turbo capabilities!
      State = EngineStateEnum.EngineDead;
      Console.WriteLine("Eek! Your engine block exploded!");
    }
  }
}
```

## 探索清单

在从客户端应用使用`CarLibrary.dll`之前，让我们看看代码库是如何在幕后组成的。假设您已经编译了这个项目，对编译后的程序集运行`ildasm.exe`。如果你没有`ildasm.exe`(本书前面已经介绍过了)，它也位于本书资源库的第十六章目录中。

```cs
ildasm /all /METADATA /out=CarLibrary.il .\CarLibrary\bin\Debug\net5.0\CarLibrary.dll
```

拆解结果的`Manifest`部分从`//Metadata version: 4.0.30319`开始。紧随其后的是类库所需的所有外部程序集的列表，如下所示:

```cs
// Metadata version: v4.0.30319
.assembly extern System.Runtime
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
  .ver 5:0:0:0
}
.assembly extern System.Console
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
  .ver 5:0:0:0
}
```

每个`.assembly extern`块都由`.publickeytoken`和`.ver`指令限定。只有当程序集配置了一个*强名称*时，`.publickeytoken`指令才会出现。`.ver`标记定义了引用程序集的数字版本标识符。

> **Note**
> 以前版本的。NET Framework 在很大程度上依赖于强命名，这涉及到使用公钥/私钥组合。在 Windows 上，要将程序集添加到全局程序集缓存中，这是必需的，但随着的出现，这种需要已经大大减少了。NET 核心。

在外部引用之后，您会发现许多标识汇编级属性的`.custom`标记(有些是系统生成的，但也有版权信息、公司名称、汇编版本等。).以下是这部分清单数据的(非常)部分清单:

```cs
.assembly CarLibrary
{
...
  .custom instance void ... TargetFrameworkAttribute ...
  .custom instance void ... AssemblyCompanyAttribute ...
  .custom instance void ... AssemblyConfigurationAttribute ...
  .custom instance void ... AssemblyFileVersionAttribute ...
  .custom instance void ... AssemblyProductAttribute ...
  .custom instance void ... AssemblyTitleAttribute ...
```

可以使用 Visual Studio 属性页设置这些设置，也可以编辑项目文件并添加正确的元素。若要在 Visual Studio 中进行编辑，请在解决方案资源管理器中右击该项目，选择“属性”,然后导航到窗口左栏中的“包”菜单。这将弹出如图 16-4 所示的对话框。

![img/340876_10_En_16_Fig4_HTML.jpg](img/340876_10_En_16_Fig4_HTML.jpg)

图 16-4。使用 Visual Studio 的属性窗口编辑程序集信息

将元数据添加到程序集的另一种方式是直接在`*.csproj`项目文件中。以下对项目文件中主`PropertyGroup`的更新与填写如图 16-4 所示的表格做同样的事情。

```cs
  <PropertyGroup>
    <TargetFramework>net5.0</TargetFramework>
    <Copyright>Copyright 2020</Copyright>
    <Authors>Phil Japikse</Authors>
    <Company>Apress</Company>
    <Product>Pro C# 9.0</Product>
    <PackageId>CarLibrary</PackageId>
    <Description>This is an awesome library for cars.</Description>
    <AssemblyVersion>1.0.0.1</AssemblyVersion>
    <FileVersion>1.0.0.2</FileVersion>
    <Version>1.0.0.3</Version>
  </PropertyGroup>
```

> **Note**
> 图 16-4 (和项目文件列表)中的其余条目在从您的程序集生成 NuGet 包时使用。这将在本章的后面介绍。

## 探索 CIL

回想一下，程序集不包含特定于平台的指令；相反，它包含平台无关的通用中间语言(CIL)指令。当。NET 核心运行库将程序集加载到内存中，基础 CIL 被编译(使用 JIT 编译器)成目标平台可以理解的指令。例如，`SportsCar`类的`TurboBoost()`方法由下面的 CIL 表示:

```cs
.method public hidebysig virtual
   instance void  TurboBoost() cil managed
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

正如本书中的其他 CIL 例子一样，大多数 .NET Core 开发者不需要深度关注细节。第十九章提供了关于它的语法和语义的更多细节，这在你构建需要高级服务的更复杂的应用时会很有帮助，比如程序集的运行时构造。

### 探索类型元数据

在构建一些使用您的自定义 .NET 库中，检查`CarLibrary.dll`程序集中类型的元数据。举个例子，下面是`EngineStateEnum`的`TypeDef`:

```cs
 TypeDef #1 (02000002)
 -------------------------------------------------------
  TypDefName: CarLibrary.EngineStateEnum
  Flags     : [Public] [AutoLayout] [Class] [Sealed] [AnsiClass]
  Extends   : [TypeRef] System.Enum
  Field #1
  -------------------------------------------------------
   Field Name: value__
   Flags     : [Public] [SpecialName] [RTSpecialName]
   CallCnvntn: [FIELD]
   Field type:  I4

  Field #2
  -------------------------------------------------------
   Field Name: EngineAlive
   Flags     : [Public] [Static] [Literal] [HasDefault]
  DefltValue: (I4) 0
   CallCnvntn: [FIELD]
   Field type:  ValueClass CarLibrary.EngineStateEnum

  Field #3
  -------------------------------------------------------
   Field Name: EngineDead
   Flags     : [Public] [Static] [Literal] [HasDefault]
  DefltValue: (I4) 1
   CallCnvntn: [FIELD]
   Field type:  ValueClass CarLibrary.EngineStateEnum
```

正如下一章所解释的，程序集的元数据是 .NET 核心平台，并作为众多技术（对象序列化、延迟绑定、可扩展应用等）的主干。无论如何，现在你已经看到了`CarLibrary.dll`程序集的内部，你可以构建一些使用你的类型的客户端应用。

### 构建 C# 客户端应用

因为每个`CarLibrary`类型都是使用关键字`public`声明的，所以其他 .NET 核心应用也能够使用它们。回想一下，您也可以使用 C# `internal`关键字定义类型（事实上，这是类的默认 C# 访问模式）。内部类型只能由定义它们的程序集使用。外部客户端既不能看到也不能创建用`internal`关键字标记的类型。

这个规则的例外是，当一个程序集使用`InternalsVisibleTo`属性显式地允许访问另一个程序集时，这一点很快就会谈到。

要使用库的功能，请在与`CarLibrary`相同的解决方案中创建一个名为`CSharpCarClient`的新 C# 控制台应用项目。您可以使用 Visual Studio（右击该解决方案并选择“添加➤新项目”）或使用命令行（三行，每一行单独执行）来完成此操作。

```cs
dotnet new console -lang c# -n CSharpCarClient -o .\CSharpCarClient -f net5.0
dotnet add CSharpCarClient reference CarLibrary
dotnet sln .\Chapter16_AppRojects.sln add .\CSharpCarClient
```

前面的命令创建了控制台应用，为新项目添加了对`CarLibrary`项目的项目引用，并将其添加到您的解决方案中。

`add reference`命令创建一个*项目*引用。这便于开发，因为`CSharpCarClient`将始终使用最新版本的`CarLibrary`。你也可以直接引用一个组件*。直接引用是通过引用编译后的类库创建的。*

如果您仍然在 Visual Studio 中打开了该解决方案，您会注意到新项目会显示在解决方案资源管理器中，无需您进行任何干预。

最后要做的更改是在解决方案资源管理器中右击`CSharpCarClient`并选择“设为启动项目”。如果您没有使用 Visual Studio，您可以通过执行项目目录中的`dotnet run`来运行新项目。

您也可以在 Visual Studio 中设置项目引用，方法是在解决方案资源管理器中右击`CSharpCarClient`项目，选择“添加➤引用”，然后从项目节点中选择`CarLibrary`项目。

此时，您可以构建您的客户端应用来使用外部类型。按如下方式更新您的初始 C# 文件:

```cs
using System;
// Don't forget to import the CarLibrary namespace!
using CarLibrary;

Console.WriteLine("***** C# CarLibrary Client App *****");
// Make a sports car.
SportsCar viper = new SportsCar("Viper", 240, 40);
viper.TurboBoost();

// Make a minivan.
MiniVan mv = new MiniVan();
mv.TurboBoost();

Console.WriteLine("Done. Press any key to terminate");
Console.ReadLine();
```

这段代码看起来就像书中到目前为止开发的其他应用的代码。唯一有趣的一点是，C# 客户端应用现在使用在单独的自定义库中定义的类型。运行您的程序，并验证您是否看到消息的显示。

您可能想知道当您引用`CarLibrary`项目时到底发生了什么。当产生一个*项目引用*时，解决方案构建顺序被调整，使得依赖项目（本例中为`CarLibrary`）首先构建，然后该构建的输出被复制到父项目（`CSharpCarLibrary`）的输出目录中。编译后的客户端库引用编译后的类库。当重新构建客户端项目时，从属库也会重新构建，新版本会再次复制到目标文件夹中。

如果您使用的是 Visual Studio，可以在解决方案资源管理器中单击“显示所有文件”按钮，这样就可以看到所有的输出文件，并验证编译后的类库是否存在。如果您使用的是 Visual Studio 代码，请在资源管理器选项卡中导航到`bin/debug/net5.0`目录。

当进行*直接引用*时，编译后的库也被复制到客户端库的输出目录中，但是在进行引用时。如果没有适当的项目引用，项目可能会彼此独立地构建，并且文件可能会变得不同步。简而言之，如果您正在开发依赖库（实际软件项目通常都是这样），最好引用项目而不是项目输出。

### 构建 Visual Basic 客户端应用

回想一下 .NET 核心平台允许开发人员跨编程语言共享编译后的代码。来说明 .NET 核心平台，让我们创建另一个控制台应用项目（`VisualBasicCarClient`），这次使用 Visual Basic（注意每个命令都是一行命令）。

```cs
dotnet new console -lang vb -n VisualBasicCarClient -o .\VisualBasicCarClient -f net5.0
dotnet add VisualBasicCarClient reference CarLibrary
dotnet sln .\Chapter16_AllProjects.sln add VisualBasicCarClient
```

像 C# 一样，Visual Basic 允许您列出当前文件中使用的每个命名空间。然而，Visual Basic 提供了`Imports`关键字而不是 C# `using`关键字，所以在`Program.vb`代码文件中添加下面的`Imports`语句:

```cs
Imports CarLibrary
Module Program
  Sub Main()
  End Sub
End Module
```

请注意，`Main()`方法是在 Visual Basic 模块类型中定义的。简而言之，模块是一种 Visual Basic 符号，用于定义只能包含静态方法的类(很像 C# 静态类)。在任何情况下，要使用 Visual Basic 的语法来练习`MiniVan`和`SportsCar`类型，请按如下方式更新您的`Main()`方法:

```cs
Sub Main()
  Console.WriteLine("***** VB CarLibrary Client App *****")
  ' Local variables are declared using the Dim keyword.
  Dim myMiniVan As New MiniVan()
  myMiniVan.TurboBoost()

  Dim mySportsCar As New SportsCar()
  mySportsCar.TurboBoost()
  Console.ReadLine()
End Sub
```

当您编译并运行您的应用时(确保在 Visual Studio 中将 VisualBasicCarClient 设置为启动项目)，您将再次发现显示了一系列消息框。此外，这个新的客户端应用在`bin\Debug\net5.0`文件夹下有自己的`CarLibrary.dll`本地副本。

### 跨语言继承在起作用

迷人的一面。NET 核心开发的概念是*跨语言继承*。为了说明，让我们创建一个从`SportsCar`(使用 C# 编写)派生的新 Visual Basic 类。首先，在当前的 Visual Basic 应用中添加一个名为`PerformanceCar.vb`的新类文件。通过使用`Inherits`关键字从`SportsCar`类型派生来更新初始类定义。然后，使用`Overrides`关键字覆盖抽象的`TurboBoost()`方法，就像这样:

```cs
Imports CarLibrary
' This VB class is deriving from the C# SportsCar.
Public Class PerformanceCar
  Inherits SportsCar
  Public Overrides Sub TurboBoost()
    Console.WriteLine("Zero to 60 in a cool 4.8 seconds...")
  End Sub
End Class
```

为了测试这个新的类类型，更新模块的`Main()`方法，如下所示:

```cs
Sub Main()
...
  Dim dreamCar As New PerformanceCar()

  ' Use Inherited property.
  dreamCar.PetName = "Hank"
  dreamCar.TurboBoost()
  Console.ReadLine()
End Sub
```

注意，`dreamCar`对象可以调用继承链中的任何公共成员(比如`PetName`属性),尽管基类是用完全不同的语言和完全不同的程序集中定义的！以独立于语言的方式跨程序集边界扩展类的能力是。净核心开发周期。这使得使用由不愿意用 C# 构建共享代码的人编写的编译代码变得容易。

### 向其他程序集公开内部类型

如前所述，内部类仅对定义它们的程序集中的其他对象可见。例外情况是，当另一个项目被明确授予可见性时。

首先向 CarLibrary 项目添加一个名为`MyInternalClass`的新类，并将代码更新如下:

```cs
namespace CarLibrary
{
  internal class MyInternalClass
  {
  }
}
```

**Note**

为什么要公开内部类型呢？这通常是为单元和集成测试而做的。开发人员希望能够测试他们的代码，但不一定要将代码暴露在程序集之外。

#### 使用程序集属性

第十七章将深入讨论属性，但现在打开 CarLibrary 项目中的`Car.cs`类，并添加以下属性和`using`语句:

```cs
using System.Runtime.CompilerServices;
[assembly:InternalsVisibleTo("CSharpCarClient")]
namespace CarLibrary
{
}
```

`InternalsVisibleTo`属性采用项目的名称，该项目可以查看设置了属性的类。请注意，其他项目不能“请求”此权限；它必须由持有内部类型的项目授予。

**Note**

以前版本的。NET 利用了`AssemblyInfo.cs`类，它仍然存在于。NET Core，但它是自动生成的，不是供开发人员使用的。

现在，您可以通过向`Main()`方法添加以下代码来更新 CSharpCarClient 项目:

```cs
var internalClassInstance = new MyInternalClass();
```

这工作完美。现在尝试在`VisualBasicCarClient Main`方法中做同样的事情。

```cs
'Will not compile
'Dim internalClassInstance = New MyInternalClass()
```

因为没有授予 VisualBasicCarClient 库查看内部的权限，所以前面一行代码将不会编译。

#### 使用项目文件

完成同样事情的另一种方法(也可能被认为更符合。NET 核心方式)是使用。NET 核心项目文件。

注释掉您刚刚添加的属性，并打开 CarLibrary 的项目文件。在项目文件中添加以下`ItemGroup`:

```cs
<ItemGroup>
  <AssemblyAttribute Include="System.Runtime.CompilerServices.InternalsVisibleToAttribute">
    <_Parameter1>CSharpCarClient</_Parameter1>
  </AssemblyAttribute>
</ItemGroup>
```

这实现了与在类上使用属性相同的事情，在我看来，这是一个更好的解决方案，因为其他开发人员将在项目文件中看到它，而不必知道在整个项目中的何处查找。

## 努杰和。净核心

NuGet 是的包管理器。NET 和。NET 核心。它是一种以某种格式共享软件的机制。NET 核心应用理解并且是默认的加载机制。NET 核心及其相关框架组件(ASP.NET 核心、EF 核心等)。).许多组织将用于横切关注点(如日志和错误报告)的标准程序集打包到 NuGet 包中，以供他们的业务线应用使用。

### 用 NuGet 打包程序集

为了看到这一点，我们将把 CarLibrary 转换成一个 NuGet 包，然后从两个客户机应用中引用它。

可以从项目的属性页访问 NuGet 包属性。右键单击 CarLibrary 项目，然后选择“属性”。导航到 Package 页面，查看我们之前输入的值，以自定义程序集。可以为 NuGet 包设置其他属性(例如，许可协议接受和项目信息，如 URL 和存储库位置)。

**Note**

Visual Studio 包页面 UI 中的所有值都可以手动输入到项目文件中，但是您需要知道关键字。至少使用一次 Visual Studio 来填写所有内容会有所帮助，然后您可以手动编辑项目文件。您还可以在。NET 核心文档。

对于这个例子，我们不需要设置任何额外的属性，除了选中“在构建时生成 NuGet 包”复选框或者用以下内容更新项目文件:

```markdown
## 引用 NuGet 包

您可能想知道在前面的例子中添加的包是从哪里来的。NuGet 包的位置由一个名为`NuGet.Config`的基于 XML 的文件控制。在 Windows 上，该文件位于`%appdata%\NuGet`目录中。这是主文件。打开它，你会看到几个包源。

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
    <add key="Microsoft Visual Studio Offline Packages" value="C:\Program Files (x86)\Microsoft SDKs\NuGetPackages\" />
  </packageSources>
</configuration>
```

前面的文件清单显示了两个来源。第一个指向 [NuGet.org](http://nuget.org) ，这是世界上最大的 NuGet 包存储库。第二个在本地驱动器上，由 Visual Studio 用作包的缓存。

需要注意的重要一点是，`NuGet.Config`文件默认为*附加*。要添加额外的源而不改变整个系统的列表，您可以添加额外的`NuGet.Config`文件。每个文件对它所在的目录以及任何子目录都有效。在解决方案目录中添加一个名为`NuGet.Config`的新文件，并将内容更新为:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <packageSources>
        <add key="local-packages" value=".\CarLibrary\Publish" />
    </packageSources>
</configuration>
```

您还可以通过将`<clear/>`添加到`<packageSources>`节点来重置包列表，如下所示:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="local-packages" value=".\CarLibrary\Publish" />
    <add key="NuGet" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
```

> **Note**
> 如果您使用的是 Visual Studio，您必须重新启动 IDE，更新后的`nuget.config`设置才会生效。

从`CSharpCarClient`和`VisualBasicCarClient`项目中移除项目引用，然后像这样添加包引用(从解决方案目录中):

```bash
dotnet add CSharpCarClient package CarLibrary
dotnet add VisualBasicCarClient package CarLibrary
```

一旦设置了引用，构建解决方案并查看目标目录(`bin\Debug\net5.0`)中的输出，您将在目录中看到`CarLibrary.dll`，而不是`CarLibrary.nupkg`文件。这是因为 .NET Core 将内容解包并添加到作为直接引用包含的程序集中。

现在，将其中一个客户端设置为启动项目并运行应用，它的工作方式与之前完全一样。

接下来，将`CarLibrary`的版本号更新为`1.0.0.4`，并重新打包。在`Publish`目录中，现在有两个`CarLibrary` NuGet 包。如果您重新运行`add package`命令，项目将被更新以使用新版本。如果旧版本是首选，那么`add package`命令允许为特定的包添加版本号。

## 发布控制台应用（已更新 .NET 5）

现在您已经有了 C# `CarClient` 应用（及其相关的 `CarLibrary` 程序集），如何将它提供给用户呢？打包应用及其相关依赖项被称为*发布*。发布 .NET Framework 应用要求在目标计算机上安装 Framework，而 .NET Core 应用也可以以类似的方式发布，称为依赖于*框架的*部署。然而，.NET Core 应用也可以发布为一个*自包含*应用，这并不需要 .NET Core 到底要不要装！

将应用发布为独立的应用时，必须指定目标运行时标识符。运行时标识符用于为特定的操作系统打包应用。有关可用运行时标识符的完整列表，请参见 .NET Core [RID 目录](https://docs.microsoft.com/en-us/dotnet/core/rid-catalog)。

> **Note**
> 发布 ASP.NET Core 应用是一个更复杂的过程，将在本书后面介绍。

### 发布依赖框架的应用

依赖于框架的部署是`dotnet publish`命令的默认模式。要打包您的应用和所需的文件，您只需使用 CLI 执行以下命令:

```bash
dotnet publish
```

> **Note**
> `publish`命令使用项目的默认配置，通常是 debug。

这将把您的应用及其支持文件（总共 16 个文件）放到`bin\Debug\net5.0\publish`目录中。检查添加到该目录的文件，您会看到两个包含所有应用代码的`*.dll`文件（`CarLibrary.dll`和`CSharpCarClient.dll`）。提醒一下，`CSharpCarClient.exe`文件是`dotnet.exe`的打包版本，被配置为启动`CSharpCarClient.dll`。目录中的附加文件是不属于 .NET Core 运行时的。

要创建一个发布版本（将放在`bin\release\net5.0\publish`目录中），输入以下命令:

```bash
dotnet publish -c release
```

### 发布独立的应用

与依赖于框架的部署一样，自包含部署包括所有应用代码和引用的程序集，但也包括应用所需的 .NET Core 运行时文件。要将您的应用发布为自包含部署，请使用以下 CLI 命令（选择名为`selfcontained`的文件夹作为输出目标）:

```bash
dotnet publish -r win-x64 -c release -o selfcontained --self-contained true
```

> **Note**
> 当创建自包含部署时，运行时标识符是必需的，因此发布过程知道应用代码要包含哪些运行时文件。
```

这也将您的应用及其支持文件（总共 235 个文件）放入到`selfcontained`目录中。如果将这些文件复制到另一台 64 位 Windows 计算机上，即使没有安装 .NET 5 运行时。

## 将独立的应用作为单个文件发布

在大多数情况下，部署 235 个文件（对于打印几行文本的应用）可能不是将应用展示给用户的最有效方式。幸运的是，.NET 5 极大地提高了将应用和跨平台运行时文件发布到单个文件中的能力。唯一不包括的文件是必须存在于单个 EXE 之外的本地库。

以下命令为 64 位 Windows 操作系统创建一个单文件、自包含的部署包，并将生成的文件放在名为`singlefile`的文件夹中。

```cs
dotnet publish -r win-x64 -c release -o singlefile --self-contained true -p:PublishSingleFile=true
```

当您检查创建的文件时，您会发现一个可执行文件（`CSharpCarClient.exe`）、一个调试文件（`CSharpCarClient.pdb`）和四个特定于操作的 dll。之前的发布过程产生了 235 个文件，而`CSharpCarClient.exe`的单个文件版本达到了 54 MB！创建单一文件发布会将 235 个文件打包成一个文件。文件数量减少的补偿是以文件大小为代价的。

最后要注意的是，本地库可以与单个文件打包在一起。将`CSharpCarClient.csproj`文件更新为以下内容：

```cs
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="CarLibrary" Version="1.0.0.3" />
  </ItemGroup>
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net5.0</TargetFramework>
    <IncludeNativeLibrariesForSelfExtract>true</IncludeNativeLibrariesForSelfExtract>
  </PropertyGroup>
</Project>
```

如果再次运行相同的命令，输出确实是一个文件。然而，这只是一种传输机制。执行应用时，本地文件将被提取到目标机器上的临时位置。

## .NET Core 如何定位程序集

到目前为止，在本书中，您构建的所有程序集都是直接相关的（除了您刚刚完成的 NuGet 示例）。您添加了项目引用或项目间的直接引用。在这些情况下（以及 NuGet 示例），依赖程序集被直接复制到客户端应用的目标目录中。定位依赖程序集不成问题，因为它们就在需要它们的应用旁边的磁盘上。

但是 .NET 核心框架？这些是如何定位的？以前版本的 .NET 将框架文件安装到全局程序集缓存（GAC）中。.NET 应用知道如何定位框架文件。

但是，GAC 阻止了 .NET Core 中的并行功能，所以没有运行时和框架文件的单一存储库。相反，组成框架的文件一起安装在`C:\Program Files\dotnet`（在 Windows 上），由版本分开。基于应用的版本（如在`.csproj`文件中指定的），从指定版本的目录中为应用加载必要的运行时和框架文件。

具体来说，当一个版本的运行时启动时，运行时主机提供一组*探测路径*，它将使用这些路径来查找应用的依赖项。有五种探测属性（每种都是可选的），如表 16-1 所列。

表 16-1 应用探测属性

| 选项 | 描述 |
| --- | --- |
| `TRUSTED_PLATFORM_ASSEMBLIES` | 平台和应用程序集文件路径列表 |
| `PLATFORM_RESOURCE_ROOTS` | 搜索附属资源程序集的目录路径列表 |
| `NATIVE_DLL_SEARCH_DIRECTORIES` | 用于搜索非托管（本机）库的目录路径列表 |
| `APP_PATHS` | 用于搜索托管程序集的目录路径列表 |
| `APP_NI_PATHS` | 用于搜索托管程序集的本机映像的目录路径列表 |

若要查看这些的默认路径，请创建一个新的 .NET 核心控制台应用命名为`FunWithProbingPaths`。将顶级语句更新为以下内容：

```cs
using System;
using System.Linq;

Console.WriteLine("*** Fun with Probing Paths ***");
Console.WriteLine($"TRUSTED_PLATFORM_ASSEMBLIES: ");
//Use ':' on non-Windows platforms
var list = AppContext.GetData("TRUSTED_PLATFORM_ASSEMBLIES")
              .ToString().Split(';');
foreach (var dir in list)
{
  Console.WriteLine(dir);
}
Console.WriteLine();
Console.WriteLine($"PLATFORM_RESOURCE_ROOTS: {AppContext.GetData ("PLATFORM_RESOURCE_ROOTS")}");
Console.WriteLine();
Console.WriteLine($"NATIVE_DLL_SEARCH_DIRECTORIES: {AppContext.GetData ("NATIVE_DLL_SEARCH_DIRECTORIES")}");
Console.WriteLine();
Console.WriteLine($"APP_PATHS: {AppContext.GetData("APP_PATHS")}");
Console.WriteLine();
Console.WriteLine($"APP_NI_PATHS: {AppContext.GetData("APP_NI_PATHS")}");
Console.WriteLine();
Console.ReadLine();
```

当你运行这个应用时，你会看到大部分的值来自于`TRUSTED_PLATFORM_ASSEMBLIES`变量。除了在目标目录中为这个项目创建的程序集之外，您还会看到当前运行时目录中的基类库列表，`C:\Program Files\dotnet\shared\Microsoft.NETCore.App\5.0.0`（您的版本号可能不同）。

应用直接引用的每个文件以及应用所需的任何运行时文件都会添加到列表中。运行时库的列表由一个或多个 .NET Core 运行时提供。在 SDK（用于构建软件）和运行时（用于运行软件）的安装目录中有几个。在我们的简单例子中，唯一使用的文件是`Microsoft.NETCore.App.deps.json`。

随着应用复杂性的增加，`TRUSTED_PLATFORM_ASSEMBLIES`中的文件列表也会增加。例如，如果您添加一个对`Microsoft.EntityFrameworkCore`包的引用，那么所需程序集的列表就会增加。为了演示这一点，在包管理器控制台中输入以下命令（与`*.csproj`文件在同一个目录中）：

```cs
dotnet add package Microsoft.EntityFrameworkCore
```

添加完包后，重新运行应用，注意又列出了多少文件。即使您只添加了一个新的引用，`Microsoft.EntityFrameworkCore`包也有它的依赖项，这些依赖项被添加到可信文件列表中。

## 摘要

本章考察了 .NET 核心类库（又名 .NET `*.dll`）。如你所见，类库是 .NET Core 二进制文件，其中包含的逻辑可以在各种项目中重用。

您了解了将类型划分为 .NET 核心命名空间以及 .NET 标准，从应用配置开始，深入研究类库的组成。接下来你学习了如何发布 .NET 核心控制台应用。最后，您学习了如何使用 NuGet 打包您的应用。