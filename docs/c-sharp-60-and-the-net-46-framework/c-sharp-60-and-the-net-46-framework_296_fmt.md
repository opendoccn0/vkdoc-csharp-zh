# 确保 CLS 合规性

在本书的后续章节中，你将看到 C# 确实定义了许多不符合 CLS 规范的编程结构。不过好消息是，你可以使用一个 .NET 属性来指示 C# 编译器检查代码是否符合 CLS 规范。

```
// 告诉 C# 编译器检查 CLS 合规性。
[assembly: CLSCompliant(true)]
```

第 15 章将深入探讨基于属性的编程细节。在此之前，只需理解 `[CLSCompliant]` 属性会指示 C# 编译器根据 CLS 规则检查每一行代码。如果发现任何违反 CLS 的情况，你将收到一个编译器错误以及违规代码的描述。

## 理解公共语言运行时

除了 CTS 和 CLS 规范之外，目前需要了解的第三个缩写词（TLA）是 CLR。从编程角度来说，术语 *运行时* 可以理解为执行给定编译代码单元所需的一组服务。例如，当 Java 开发人员将软件部署到新计算机时，他们需要确保该机器已安装 Java 虚拟机（JVM）才能运行他们的软件。

.NET 平台提供了另一种运行时系统。.NET 运行时与我刚才提到的其他各种运行时之间的关键区别在于，.NET 运行时提供了一个单一的、定义良好的运行时层，该层由所有支持 .NET 的语言和平台共享。

CLR 的核心在物理上由一个名为 `mscoree.dll` 的库（也称为公共对象运行时执行引擎）表示。当引用一个程序集以供使用时，`mscoree.dll` 会自动加载，进而将所需的程序集加载到内存中。运行时引擎负责多项任务。首先，它是负责解析程序集位置并通过读取包含的元数据在二进制文件中查找请求类型的代理。然后，CLR 在内存中布局该类型，将相关的 CIL 编译为平台特定的指令，执行任何必要的安全检查，最后执行相关代码。

除了加载你的自定义程序集和创建你的自定义类型之外，CLR 还会在需要时与 .NET 基类库中包含的类型进行交互。尽管整个基类库已被分解为多个独立的程序集，但关键的程序集是 `mscorlib.dll`，它包含大量核心类型，这些类型封装了各种常见的编程任务，以及所有 .NET 语言使用的核心数据类型。当你构建 .NET 解决方案时，你可以自动访问这个特定的程序集。

图 1-3 展示了你的源代码（使用了基类库类型）、给定的 .NET 编译器以及 .NET 执行引擎之间的高级工作流程。

![9781484213339_Fig01-03.jpg](img/image01670.jpeg)

图 1-3. `mscoree.dll` 在运行

## 程序集/命名空间/类型的区别

我们每个人都理解代码库的重要性。框架库的意义在于为开发人员提供一组定义良好的现有代码，以便在他们的应用程序中利用。然而，C# 语言并没有附带特定于语言的代码库。相反，C# 开发人员利用的是语言中立的 .NET 库。为了保持基类库中所有类型的良好组织，.NET 平台广泛使用了 *命名空间* 概念。

命名空间是程序集中或可能分布在多个相关程序集中的语义相关类型的分组。例如，`System.IO` 命名空间包含文件 I/O 相关类型，`System.Data` 命名空间定义了基本的数据库类型，等等。需要指出的是，单个程序集（例如 `mscorlib.dll`）可以包含任意数量的命名空间，每个命名空间又可以包含任意数量的类型。

为了澄清这一点，图 1-4 展示了 Visual Studio 对象浏览器工具（可以在“视图”菜单下找到）。此工具允许你检查当前项目引用的程序集、特定程序集中的命名空间、给定命名空间中的类型以及特定类型的成员。请注意，`mscorlib.dll` 程序集包含许多不同的命名空间（例如 `System.IO`），每个命名空间都有其自己的语义相关类型（例如 `BinaryReader`）。

![9781484213339_Fig01-04.jpg](img/image01671.jpeg)

图 1-4. 单个程序集可以有任意数量的命名空间，命名空间可以有任意数量的类型

这种方法与特定于语言的库之间的关键区别在于，任何面向 .NET 运行时的语言都使用 *相同的* 命名空间和 *相同的* 类型。例如，以下三个程序都展示了无处不在的“Hello World”应用程序，分别用 C#、VB 和 C++/CLI 编写：

```
// C# 中的 Hello world。
using System;

public class MyApp
{
  static void Main()
  {
    Console.WriteLine("Hi from C#");
  }
}

' VB 中的 Hello world。
Imports System
Public Module MyApp
  Sub Main()
    Console.WriteLine("Hi from VB")
  End Sub
End Module

// C++/CLI 中的 Hello world。
#include "stdafx.h"
using namespace System;

int main(array<System::String ^> ^args)
{
  Console::WriteLine(L"Hi from C++/CLI");
  return 0;
}
```

请注意，每种语言都使用了 `System` 命名空间中定义的 `Console` 类。除了一些明显的语法差异外，这三个应用程序在物理和逻辑上看起来都非常相似。

显然，一旦你熟悉了你选择的 .NET 编程语言，作为 .NET 开发人员的下一个目标就是了解（众多）.NET 命名空间中定义的大量类型。最初需要掌握的最基本的命名空间是 `System`。这个命名空间提供了一组核心类型，作为 .NET 开发人员，你将需要反复利用它们。事实上，如果不至少引用 `System` 命名空间，你就无法构建任何功能性的 C# 应用程序，因为核心数据类型（例如 `System.Int32`、`System.String`）都在这里定义。表 1-3 按相关功能分组，列出了一些（但肯定不是全部）.NET 命名空间。

## Microsoft 根命名空间的作用

我相信你在阅读 表 1-3 中的列表时已经注意到，`System` 是大多数嵌套命名空间（例如 `System.IO`、`System.Data`）的根命名空间。然而，事实证明，.NET 基类库定义了除 `System` 之外的许多顶级根命名空间，其中最有用的是 `Microsoft`。

表 1-3. .NET 命名空间示例

| .NET 命名空间 | 含义 |
| --- | --- |
| `System` | 在 `System` 中，你可以找到许多有用的类型，用于处理内部数据、数学计算、随机数生成、环境变量和垃圾回收，以及一些常用的异常和属性。 |
| `System.Collections` `System.Collections.Generic` | 这些命名空间定义了许多标准容器类型，以及允许你构建自定义集合的基类型和接口。 |
| `System.Data` `System.Data.Common` `System.Data.EntityClient` `System.Data.SqlClient` | 这些命名空间用于通过 ADO.NET 与关系数据库进行交互。 |
| `System.IO` `System.IO.Compression` `System.IO.Ports` | 这些命名空间定义了用于处理文件 I/O、数据压缩和端口操作的多种类型。 |
| `System.Reflection` `System.Reflection.Emit` | 这些命名空间定义了支持运行时类型发现以及动态创建类型的类型。 |
| `System.Runtime.InteropServices` | 此命名空间提供了允许 .NET 类型与非托管代码（例如，基于 C 的 DLL 和 COM 服务器）进行交互的设施，反之亦然。 |
| `System.Drawing` `System.Windows.Forms` | 这些命名空间定义了用于使用 .NET 原始 UI 工具包（Windows Forms）构建桌面应用程序的类型。 |
| `System.Windows` `System.Windows.Controls` `System.Windows.Shapes` | `System.Windows` 命名空间是代表 Windows Presentation Foundation (WPF) UI 工具包的多个命名空间的根。 |
| `System.Linq` `System.Xml.Linq` `System.Data.DataSetExtensions` | 这些命名空间定义了在使用 LINQ API 进行编程时使用的类型。 |
| `System.Web` | 这是允许你构建 ASP.NET Web 应用程序的众多命名空间之一。 |
| `System.Web.Http` | 这是允许你构建 RESTful Web 服务的众多命名空间之一。 |
| `System.ServiceModel` | 这是用于使用 Windows Communication Foundation API 构建分布式应用程序的众多命名空间之一。 |

| `System.Workflow.Runtime` `System.Workflow.Activities` | 这是定义用于使用 Windows Workflow Foundation API 构建“支持工作流”应用程序的类型的众多命名空间中的两个。 |
| `System.Threading` `System.Threading.Tasks` | 此命名空间定义了多种类型，用于构建可以将工作负载分布到多个 CPU 上的多线程应用程序。 |
| `System.Security` | 安全性是 .NET 宇宙的一个集成方面。在与安全相关的命名空间中，你可以找到许多处理权限、加密等的类型。 |
| `System.Xml` | 以 XML 为中心的命名空间包含许多用于与 XML 数据交互的类型。 |

任何嵌套在 `Microsoft` 下的命名空间（例如，`Microsoft.CSharp`、`Microsoft.ManagementConsole`、`Microsoft.Win32`）都包含用于与 Windows 操作系统特有的服务进行交互的类型。鉴于此，你不应假设这些类型可以在其他支持 .NET 的操作系统（如 Mac OS X）上成功使用。在大多数情况下，本文不会深入探讨以 `Microsoft` 为根的命名空间的细节，因此如果你感兴趣，请务必查阅 .NET Framework 4.6 SDK 文档。

![Image](img/image01664.jpeg) **注意** 第 2 章 将说明 .NET Framework 4.6 SDK 文档的使用，该文档提供了基类库中每个命名空间、类型和成员的详细信息。

## 以编程方式访问命名空间

值得重申的是，命名空间只不过是我们人类用来逻辑理解和组织相关类型的一种便捷方式。再次考虑 `System` 命名空间。从你的角度来看，你可以假设 `System.Console` 代表一个名为 `Console` 的类，它包含在一个名为 `System` 的命名空间中。然而，在 .NET 运行时看来，情况并非如此。运行时引擎只看到一个名为 `System.Console` 的类。

在 C# 中，`using` 关键字简化了引用特定命名空间中定义的类型的过程。其工作原理如下。假设你有兴趣使用 WPF API 构建一个图形桌面应用程序。虽然了解每个命名空间包含哪些类型需要学习和实验，但以下是你程序中可能引用的一些候选命名空间：

```
// 以下是用于构建 WPF 应用程序的一些可能的命名空间。
using System;                  // 通用基类库类型。
using System.Windows.Shapes;   // 图形渲染类型。
using System.Windows.Controls; // Windows Forms GUI 控件类型。
using System.Data;             // 通用数据相关类型。
using System.Data.SqlClient;   // MS SQL Server 数据访问类型。
```

一旦你指定了一些命名空间（并设置了引用定义它们的程序集），你就可以自由地创建它们包含的类型的实例。例如，如果你有兴趣创建 `Button` 类（在 `System.Windows.Controls` 命名空间中定义）的实例，你可以编写以下代码：

```
// 显式列出此文件使用的命名空间。
using System;
using System.Windows.Controls;

class MyGUIBuilder
{
  public void BuildUI()
  {
    // 创建一个按钮控件。
    Button btnOK = new Button();
    ...
  }
}
```

因为你的代码文件导入了 `System.Windows.Controls` 命名空间，编译器能够将 `Button` 类解析为此命名空间的成员。如果你没有导入 `System.Windows.Controls` 命名空间，则会收到编译器错误。但是，你也可以使用`完全限定名`来声明变量。

```
// 未列出 System.Windows.Controls 命名空间！
using System;

class MyGUIBuilder
{
  public void BuildUI()
  {
    // 使用完全限定名。
    System.Windows.Controls.Button btnOK =
      new System.Windows.Controls.Button();
    ...
  }
}
```

虽然使用完全限定名定义类型提供了更好的可读性，但我认为你会同意 C# 的 `using` 关键字减少了按键次数。在本文中，我将避免使用完全限定名（除非存在需要解决的明确歧义），并选择使用 C# `using` 关键字的简化方法。

但是，请始终记住，`using` 关键字只是指定类型完全限定名的一种简写形式，两种方法都会产生相同的底层 CIL（因为 CIL 代码始终使用完全限定名），并且对性能或程序集大小没有影响。

## 引用外部程序集

除了通过 C# `using` 关键字指定命名空间之外，你还需要告诉 C# 编译器包含所引用类型实际 CIL 实现的程序集的名称。如前所述，许多核心 .NET 命名空间定义在 `mscorlib.dll` 中。但是，举例来说，`System.Drawing.Bitmap` 类包含在一个名为 `System.Drawing.dll` 的单独程序集中。绝大多数 .NET Framework 程序集位于一个称为`全局程序集缓存` (GAC) 的特定目录下。在 Windows 机器上，默认情况下可以在 `C:\Windows\Assembly\GAC` 下找到它，如图 1-5 所示。

![9781484213339_Fig01-05.jpg](img/image01672.jpeg)

图 1-5. 许多 .NET 库驻留在 GAC 中

根据你用于构建 .NET 应用程序的开发工具，你将有不同的方式告知编译器在编译周期中要包含哪些程序集。你将在第 2 章中了解如何执行此操作，因此我现在暂不讨论细节。

![Image](img/image01664.jpeg) **注意** 正如你将在第 14 章中看到的，Windows 操作系统有多个位置可以安装框架库；不过，这对开发者来说通常是透明的。在非 Windows 机器（例如 Mac OS X 或 Linux）上，GAC 的位置取决于 .NET 发行版。

## 使用 `ildasm.exe` 探索程序集

如果你开始觉得掌握 .NET 平台中的每一个命名空间有点令人不知所措，请记住，命名空间的独特之处在于它包含在某种程度上`语义相关`的类型。因此，如果你除了简单的控制台应用程序之外不需要任何用户界面，你可以完全忽略桌面和 Web 命名空间（以及其他命名空间）。如果你正在构建一个绘图应用程序，数据库命名空间很可能与你无关。就像任何新的预制代码集一样，你可以边学边用。

中间语言反汇编工具（`ildasm.exe`）随 .NET Framework 一起提供，它允许你加载任何 .NET 程序集并检查其内容，包括相关的清单、CIL 代码和类型元数据。这个工具使程序员能够深入了解他们的 C# 代码如何映射到 CIL，并最终帮助理解 .NET 平台的内部工作原理。虽然你`不需要`使用 `ildasm.exe` 就能成为一名熟练的 .NET 程序员，但我强烈建议你时不时地启动这个工具，以便更好地理解你的 C# 代码如何映射到运行时概念。

![Image](img/image01664.jpeg) **注意** 你可以通过打开 Visual Studio 命令提示符并输入 `ildasm` 然后按 Enter 键来轻松运行 `ildasm.exe`。

启动 `ildasm.exe` 后，转到“文件”![image](img/image01665.jpeg) “打开”菜单命令，并导航到你想要探索的程序集。举例来说，图 1-6 显示了基于本章前面展示的 `Calc.cs` 文件生成的 `Calc.exe` 程序集。`ildasm.exe` 使用熟悉的树形视图格式呈现程序集的结构。

![9781484213339_Fig01-06.jpg](img/image01673.jpeg)

图 1-6. `ildasm.exe` 允许你查看 .NET 程序集中的 CIL 代码、清单和元数据

### 查看 CIL 代码

除了显示给定程序集中包含的命名空间、类型和成员之外，`ildasm.exe` 还允许你查看给定成员的 CIL 指令。例如，如果你双击 `Program` 类的 `Main()` 方法，一个单独的窗口将显示底层的 CIL（参见图 1-7）。

![9781484213339_Fig01-07.jpg](img/image01674.jpeg)

图 1-7. 查看底层 CIL

### 查看类型元数据

如果你想查看当前加载的程序集的类型元数据，请按 Ctrl+M。图 1-8 显示了 `Calc.Add()` 方法的元数据。

![9781484213339_Fig01-08.jpg](img/image01675.jpeg)

图 1-8. 通过 `ildasm.exe` 查看类型元数据

### 查看程序集元数据（即清单）

最后，如果你有兴趣查看程序集清单的内容（参见图 1-9），只需双击 `ildasm` 主窗口中的 `MANIFEST` 图标即可。

![9781484213339_Fig01-09.jpg](img/image01676.jpeg)

图 1-9. 通过 `ildasm.exe` 查看清单数据

可以肯定的是，`ildasm.exe` 的功能比这里展示的更多，我将在文本中适当的地方说明该工具的其他特性。

## .NET 的平台无关性

请允许我简要评论一下 .NET 平台的平台无关性。令许多开发者惊讶的是，.NET 应用程序可以在非 Microsoft 操作系统上开发和执行，包括 Mac OS X、各种 Linux 发行版、Solaris 以及 iOS 和 Android 移动设备。要理解这是如何实现的，你需要熟悉 .NET 世界中的另一个缩写：`CLI`（公共语言基础结构）。

当微软发布 C# 编程语言和 .NET 平台时，它还制定了一套正式文档，描述了 C# 和 CIL 语言的语法和语义、.NET 程序集格式、核心 .NET 命名空间以及 .NET 运行时引擎的机制。这些文档已提交给（并得到批准）Ecma International（`www.ecma-international.org`）作为官方国际标准。相关的规范如下：

*   `ECMA-334`：C# 语言规范
*   `ECMA-335`：公共语言基础结构 (`CLI`)

当你理解这些文档使第三方能够为任意数量的操作系统和/或处理器构建 .NET 平台的发行版时，它们的重要性就变得显而易见了。`ECMA-335` 是两个规范中“内容更丰富”的一个，以至于它被分成了多个部分，包括表 1-4 中所示的部分。

表 1-4. `CLI` 的各个部分

| `ECMA-335` 的各个部分 | 含义 |
| --- | --- |
| 第一部分：概念与架构 | 描述 `CLI` 的整体架构，包括 `CTS` 和 `CLS` 的规则以及 .NET 运行时引擎的机制。 |
| 第二部分：元数据定义与语义 | 描述 .NET 元数据和程序集格式的细节。 |
| 第三部分：`CIL` 指令集 | 描述 `CIL` 代码的语法和语义。 |
| 第四部分：配置文件与库 | 对 .NET 发行版必须支持的最小和完整类库进行高级概述。 |
| 第五部分：二进制格式 | 描述在 `CLI` 生产者和消费者之间交换调试信息的标准方式。 |
| 第六部分：附录 | 提供一系列杂项细节，例如类库设计指南和 `CIL` 编译器的实现细节。 |

请注意，第四部分（配置文件和库）仅定义了代表 `CLI` 发行版所期望的核心服务的*最小*命名空间集（例如，集合、控制台 I/O、文件 I/O、线程、反射、网络访问、核心安全需求、XML 数据操作）。`CLI` 并*没有*定义促进 Web 开发（`ASP.NET`）、数据库访问（`ADO.NET`）或桌面图形用户界面（GUI）应用程序开发（Windows Presentation Foundation 或 Windows Forms）的命名空间。

然而，好消息是，另一种 .NET 发行版（称为 Mono）通过微软兼容的 `ASP.NET` 实现、`ADO.NET` 实现和各种桌面 GUI 实现来扩展 `CLI` 库，从而提供功能齐全、生产级别的开发平台。迄今为止，除了微软特定于 Windows 的 .NET 平台之外，还有两个主要的 `CLI` 实现。参见表 1-5。

表 1-5. 开源 .NET 发行版

| 发行版 | 含义 |
| --- | --- |
| Mono 项目 | Mono 项目是一个 `CLI` 的开源发行版，针对各种 Linux 发行版（例如 SuSe、Fedora）、Mac OS X、iOS 设备（iPad、iPhone）、Android 设备以及（惊喜！）Windows。 |
| .NET Core 5 | 除了以 Windows 为中心的 .NET Framework 之外，微软还支持一个跨平台版本的 .NET，它专注于代码库和企业 Web 应用程序的构建。 |