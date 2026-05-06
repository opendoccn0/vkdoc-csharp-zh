# 第 18 章：CIL 与.NET 基础

第 18 章将介绍 CIL 编程语言的基础知识。需要重点关注的是，C#编译器生成的是 CIL 指令，而非特定于平台的指令。

现在请记住，所有.NET 编译器都是如此。举例来说，假设你使用 Visual Basic 而非 C#创建了相同的应用程序。

## 第 1 章：C#与.NET 6 入门

```vb
' Calc.vb

Module Program

' 此类包含应用程序的入口点。

Sub Main(args As String())

Dim c As New Calc

Dim ans As Integer = c.Add(10, 84)

Console.WriteLine("10 + 84 is {0}", ans)

' 等待用户按下回车键后关闭程序

Console.ReadLine()

End Sub

End Module

' VB.NET 计算器。

Class Calc

Public Function Add(ByVal addend1 As Integer, ByVal addend2 As Integer) As Integer

Return addend1 + addend2

End Function

End Class
```

如果你检查`Add()`方法的 CIL 代码，会发现类似的指令（由 Visual Basic 编译器稍作调整）。

```
.method public instance int32 Add(int32 addend1,
    int32 addend2) cil managed
{
    // Code size 9 (0x9)
    .maxstack 2
    .locals init (int32 V_0)
    IL_0000: nop
    IL_0001: ldarg.1
    IL_0002: ldarg.2
    IL_0003: add.ovf
    IL_0004: stloc.0
    IL_0005: br.s IL_0007
    IL_0007: ldloc.0
    IL_0008: ret
} // end of method Calc::Add
```

作为最后一个示例，下面是用 F#（另一种.NET 语言）开发的相同简单`Calc`程序：

```fsharp
// 在 http://fsharp.org 了解更多关于 F#的信息
// Calc.fs

open System

module Calc =
    let add addend1 addend2 =
        addend1 + addend2

[<EntryPoint>]
let main argv =
    let ans = Calc.add 10 84
    printfn "10 + 84 is %d" ans
    Console.ReadLine()
```

如果你检查`Add()`方法的 CIL 代码，同样会发现类似的指令（由 F#编译器稍作调整）。

```
.method public instance int32 Add(int32 addend1,
    int32 addend2) cil managed
{
    // Code size 9 (0x9)
    .maxstack 2
    .locals init (int32 V_0)
    IL_0000: nop
    IL_0001: ldarg.1
    IL_0002: ldarg.2
    IL_0003: add.ovf
    IL_0004: stloc.0
    IL_0005: br.s IL_0007
    IL_0007: ldloc.0
    IL_0008: ret
} // end of method Calc::Add
```

##### CIL 的优势

此时，你可能会疑惑将源代码编译为 CIL 而非直接编译为特定指令集究竟能带来什么好处。其中一个好处是语言集成。正如你所见，每个.NET 编译器都会生成几乎相同的 CIL 指令。因此，所有语言都能在定义良好的二进制领域内进行交互。

此外，由于 CIL 与平台无关，.NET 框架本身也是与平台无关的，这提供了 Java 开发者早已习惯的相同优势（例如，单一代码库可在多种操作系统上运行）。事实上，C#语言已有国际标准。在.NET Core 之前，已有多种针对非 Windows 平台的.NET 框架实现，例如 Mono。这些实现至今仍然存在，不过.NET 6 的发布大大降低了对其他平台的需求。

##### 将 CIL 编译为平台特定指令

由于程序集包含的是 CIL 指令而非平台特定指令，因此 CIL 代码在使用前必须即时编译。将 CIL 代码编译为有意义的 CPU 指令的实体是 JIT 编译器，它有时被亲切地称为*jitter*。.NET 运行时环境为每个面向运行时的 CPU 都配备了一个 JIT 编译器，每个编译器都针对底层平台进行了优化。

例如，如果你正在构建一个要部署到手持设备（如 iOS 或 Android 手机）的.NET 应用程序，相应的 jitter 能够很好地适应低内存环境。另一方面，如果你将程序集部署到后端公司服务器（内存通常不是问题），jitter 则会针对高内存环境进行优化。通过这种方式，开发者可以编写单一代码体，使其能够在不同架构的机器上高效地进行 JIT 编译并执行。



此外，当给定的即时编译器将 CIL 指令编译为对应的机器码时，它会以适合目标操作系统的方式将结果缓存在内存中。这样一来，如果调用了一个名为 `PrintDocument()` 的方法，其 CIL 指令会在首次调用时被编译为平台特定的指令，并保留在内存中供后续使用。因此，下次调用 `PrintDocument()` 时，就无需重新编译 CIL。

##### 将 CIL 预编译为平台特定指令

.NET 中有一个名为 `crossgen.exe` 的实用工具，可用于预编译（pre-JIT）你的代码。幸运的是，在 .NET Core 6 中，生成“即用型”（ready-to-run）程序集的能力已内置于框架中。本书后续章节将对此进行更多介绍。

##### .NET 类型元数据的作用

除了 CIL 指令之外，.NET 程序集还包含完整、全面且精确的元数据，这些元数据描述了二进制文件中定义的每个类型（例如，类、结构、枚举），以及每个类型的成员（例如，属性、方法、事件）。值得庆幸的是，生成最新、最全的类型元数据始终是编译器（而非程序员）的工作。由于 .NET 元数据极其详尽，程序集是完全自描述的实体。

为了说明 .NET 类型元数据的格式，让我们来看一下之前研究的 C# `Calc` 类的 `Add()` 方法所生成的元数据（Visual Basic 版本的 `Add()` 方法生成的元数据类似，因此我们仅研究 C# 版本）。

```
// TypeDef #2 (02000003)
// -------------------------------------------------------
// TypDefName: Calc (02000003)
// Flags        : [NotPublic] [AutoLayout] [Class] [AnsiClass] [BeforeFieldInit] (00100000)
// Extends      : 0100000D [TypeRef] System.Object
// Method #1 (06000003)
// -------------------------------------------------------
// MethodName: Add (06000003)
// Flags        : [Public] [HideBySig] [ReuseSlot] (00000086)
// RVA          : 0x00002090
// ImplFlags    : [IL] [Managed] (00000000)
// CallCnvntn   : [DEFAULT]
// hasThis
// ReturnType: I4
// 2 Arguments
// Argument #1: I4
// Argument #2: I4
// 2 Parameters
// (1) ParamToken : (08000002) Name : addend1 flags: [none] (00000000)
// (2) ParamToken : (08000003) Name : addend2 flags: [none] (00000000)
```

元数据被 .NET 运行时环境的众多方面以及各种开发工具所使用。例如，Visual Studio 等工具提供的 IntelliSense 功能，就是通过在设计时读取程序集的元数据来实现的。元数据也被各种对象浏览工具、调试工具以及 C# 编译器本身所使用。可以肯定地说，元数据是众多 .NET 技术（包括反射、后期绑定和对象序列化）的基石。第 17 章将正式阐述 .NET 元数据的作用。

##### 程序集清单的作用

最后但同样重要的是，请记住 .NET 程序集还包含描述程序集自身的元数据（技术上称为*清单*）。清单记录了当前程序集正常运行所需的所有外部程序集、程序集的版本号、版权信息等细节。与类型元数据一样，生成程序集清单始终是编译器的工作。以下是编译本章前面所示的 `Calc.cs` 代码文件时生成的清单的一些相关细节（为简洁起见，省略了部分行）：

```
.assembly extern /*23000001*/ System.Runtime
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A ) // .?_....:
  .ver 6:0:0:0
}
.assembly extern /*23000002*/ System.Console
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A ) // .?_....:
  .ver 6:0:0:0
}
.assembly /*20000001*/ Calc.Cs
{
  .hash algorithm 0x00008004
  .ver 1:0:0:0
}
.module Calc.Cs.dll
.imagebase 0x00400000
.file alignment 0x00000200
.stackreserve 0x00100000
.subsystem 0x0003       // WINDOWS_CUI
.corflags 0x00000001    // ILONLY
```



##### 排版后的内容

简而言之，清单记录了`Calc.dll`所需的外部程序集集合（通过`.assembly extern`指令）以及程序集本身的各种特征（例如，版本号、模块名称）。第[16](https://doi.org/10.1007/978-1-4842-7869-7_16)章将更详细地探讨清单数据的用途。

###### 理解通用类型系统

一个给定的程序集可能包含任意数量的不同类型。在.NET 世界中，*类型*只是一个通用术语，用于指代集合{class, interface, structure, enumeration, delegate}中的成员。当你使用.NET 语言构建解决方案时，你很可能会与许多这些类型交互。例如，你的程序集可能定义了一个实现若干接口的单个类。也许其中一个接口方法将一个枚举类型作为输入参数，并向调用者返回一个结构体。

回顾一下，`CTS`是一个正式规范，它记录了类型必须如何定义才能被.NET 运行时托管。通常，只有那些构建针对.NET 平台的工具和/或编译器的人才会深切关注`CTS`的内部工作原理。然而，对于所有.NET 程序员来说，学习如何使用他们选择的语言处理`CTS`定义的这五种类型是很重要的。以下是一个简要概述。

第 1 章 ■ 介绍 C#和.NET 6

####### CTS 类类型

每种.NET 语言至少都支持*类类型*的概念，这是面向对象编程（`OOP`）的基石。一个类可以由任意数量的成员（例如构造函数、属性、方法和事件）和数据点（字段）组成。在 C#中，类使用`class`关键字声明，如下所示：

```
// A C# class type with 1 method.
class Calc
{
    public int Add(int addend1, int addend2)
    {
        return addend1 + addend2;
    }
}
```

第[5](https://doi.org/10.1007/978-1-4842-7869-7_5)章将开始正式讲解如何使用 C#构建类类型；然而，表 1-1 记录了与类类型相关的一些特征。

***表 1-1.** CTS 类特性*

| **类特性** | **含义** |
| :--- | :--- |
| 该类是否是密封的？ | 密封类不能作为其他类的基类。 |
| 该类是否实现了任何接口？ | 接口是抽象成员的集合，它在对象和对象用户之间提供契约。`CTS`允许一个类实现任意数量的接口。 |
| 该类是抽象的还是具体的？ | 抽象类不能直接实例化，但旨在为派生类型定义公共行为。具体类可以直接实例化。 |
| 这个类的可见性是什么？ | 每个类都必须配置一个可见性关键字，例如`public`或`internal`。基本上，这控制着该类是可供外部程序集使用，还是只能从定义它的程序集内部使用。 |

####### CTS 接口类型

*接口*只不过是一个命名的抽象成员定义和/或（在 C# 8 中引入的）默认实现的集合，这些实现由给定的类或结构实现（对于默认实现是可选的）。在 C#中，接口类型使用`interface`关键字定义。按照惯例，所有.NET 接口都以大写字母`I`开头，如下例所示：

```
// A C# interface type is usually
// declared as public, to allow types in other
// assemblies to implement their behavior.
public interface IDraw
{
    void Draw();
}
```

第 1 章 ■ 介绍 C#和.NET 6

就其本身而言，接口几乎没有用处。然而，当一个类或结构以其独特的方式实现给定接口时，你能够使用接口引用以多态方式请求访问所提供的功能。基于接口的编程将在第[8](https://doi.org/10.1007/978-1-4842-7869-7_8)章中全面探讨。

####### CTS 结构类型



##### CTS 中的结构体概念

结构体的概念在 CTS 中也被形式化了。如果你有 C 语言背景，你会很高兴地知道这些用户定义类型（UDT）在 .NET 世界中得以保留（尽管它们在底层的行为略有不同）。简单来说，*结构体*可以被视为一种轻量级的类类型，具有基于值的语义。有关结构体细节的更多信息，请参见第 [4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)。通常，结构体最适合用于建模几何和数学数据，并在 C# 中使用`struct`关键字创建，如下所示：

```
// A C# structure type.
struct Point
{
    // Structures can contain fields.
    public int xPos, yPos;

    // Structures can contain parameterized constructors.
    public Point(int x, int y)
    { xPos = x; yPos = y;}

    // Structures may define methods.
    public void PrintPosition()
    {
        Console.WriteLine("({0}, {1})", xPos, yPos);
    }
}
```

##### CTS 枚举类型

*枚举*是一种便捷的编程结构，允许你分组名称-值对。例如，假设你正在创建一个视频游戏应用程序，允许玩家从三个角色类别（Wizard、Fighter 或 Thief）中进行选择。与其跟踪简单的数值来表示每种可能性，你可以使用`enum`关键字构建一个强类型的枚举。

```
// A C# enumeration type.
enum CharacterTypeEnum
{
    Wizard = 100,
    Fighter = 200,
    Thief = 300
}
```

默认情况下，用于保存每个项的存储空间是 32 位整数；但是，如果需要，可以更改此存储槽（例如，在为移动设备等低内存设备编程时）。此外，CTS 要求枚举类型派生自一个公共基类`System.Enum`。正如你将在第 [4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中看到的，这个基类定义了许多有趣的成员，允许你以编程方式提取、操作和转换底层的名称-值对。

###### 第 1 章 ■ 介绍 C# 和 .NET 6

####### CTS 委托类型

*委托*是 .NET 中等价于类型安全的 C 风格函数指针。关键区别在于 .NET 委托是一个派生自`System.MulticastDelegate`的*类*，而不是指向原始内存地址的简单指针。在 C# 中，委托使用`delegate`关键字声明。

```
// This C# delegate type can "point to" any method
// returning an int and taking two ints as input.
delegate int BinaryOp(int x, int y);
```

当你想要为对象提供一种方式将调用转发给另一个对象，并为 .NET 事件架构提供基础时，委托至关重要。正如你将在第 [12](https://doi.org/10.1007/978-1-4842-7869-7_12) 和 [14 章](https://doi.org/10.1007/978-1-4842-7869-7_14)中看到的，委托具有对多播（即，将请求转发给多个接收者）和异步方法调用（即，在辅助线程上调用方法）的内在支持。

####### CTS 类型成员

现在你已经预览了 CTS 形式化的每种类型，请注意大多数类型可以包含任意数量的*成员*。正式来说，类型成员被集合 {构造函数、终结器、静态构造函数、嵌套类型、运算符、方法、属性、索引器、字段、只读字段、常量、事件} 所约束。

CTS 定义了可能与给定成员关联的各种*修饰*。例如，每个成员具有给定的可见性特征（例如，`public`、`private`、`protected`）。某些成员可以声明为`abstract`（以在派生类型上强制执行多态行为）以及`virtual`（以定义预定义的但可重写的实现）。此外，大多数成员可以配置为`static`（在类级别绑定）或`instance`（在对象级别绑定）。类型成员的创建将在接下来的几章中详细讨论。

> **注意** 如第 [10 章](https://doi.org/10.1007/978-1-4842-7869-7_10)所述，C# 语言也支持创建泛型类型和泛型成员。

##### 内在 CTS 数据类型



##### CTS 的最终方面

目前需要了解的 `CTS` 的最后一个方面是，它定义了一套完善的基本数据类型。尽管给定的语言通常有独特的关键字来声明基本数据类型，但所有 .NET 语言关键字最终都解析为 `mscorlib.dll` 程序集中定义的同一个 `CTS` 类型。请参考表 1-2，该表记录了关键的 `CTS` 数据类型在 `VB.NET` 和 `C#` 中的表达方式。

**表 1-2.** 内在的 CTS 数据类型

| CTS 数据类型 | VB 关键字 | C# 关键字 |
|---|---|---|
| `System.Byte` | `Byte` | `byte` |
| `System.SByte` | `SByte` | `sbyte` |
| `System.Int16` | `Short` | `short` |
| `System.Int32` | `Integer` | `int` |
| `System.Int64` | `Long` | `long` |
| `System.UInt16` | `UShort` | `ushort` |
| `System.UInt32` | `UInteger` | `uint` |
| `System.UInt64` | `ULong` | `ulong` |
| `System.Single` | `Single` | `float` |
| `System.Double` | `Double` | `double` |
| `System.Object` | `Object` | `object` |
| `System.Char` | `Char` | `char` |
| `System.String` | `String` | `string` |
| `System.Decimal` | `Decimal` | `decimal` |
| `System.Boolean` | `Boolean` | `bool` |

鉴于托管语言的独特关键字只是 `System` 命名空间中真实类型的简写符号，你不再需要担心数值数据的溢出/下溢问题，或者字符串和布尔值在不同语言中的内部表示方式。请考虑以下代码片段，它们使用语言关键字以及正式的 `CTS` 数据类型在 `C#` 和 Visual Basic 中定义了 32 位数值变量：

```
// 在 C# 中定义一些 "int"。
int i = 0;
System.Int32 j = 0;
```

```
' 在 VB 中定义一些 "int"。
Dim i As Integer = 0
Dim j As System.Int32 = 0
```

##### 理解公共语言规范

如你所知，不同的语言以独特的、特定于语言的术语来表达相同的编程结构。例如，在 `C#` 中，你使用加号运算符 (`+`) 表示字符串连接，而在 VB 中，你通常使用 & 号 (`&`)。即使两种不同的语言表达相同的编程习惯用法（例如，一个没有返回值的函数），其语法在表面上也很可能看起来截然不同。

```
// 不返回任何内容的 C# 方法。
public void MyMethod()
{
    // 一些有趣的代码...
}
```

```
' 不返回任何内容的 VB 方法。
Public Sub MyMethod()
    ' 一些有趣的代码...
End Sub
```

正如你已经看到的，这些微小的语法差异在 .NET 运行时看来无关紧要，因为各自的编译器（此处为 `csc.exe` 或 `vbc.exe`）会生成一组相似的 `CIL` 指令。然而，语言在整体功能水平上也可能存在差异。例如，一种 .NET 语言可能有也可能没有表示无符号数据的关键字，并且可能支持也可能不支持指针类型。鉴于这些可能的差异，理想的情况是有一个所有 .NET 语言都应遵守的基线。

`CLS` 是一组规则，它详细描述了给定的 .NET 编译器必须支持的最小且完整的功能集，以便生成可由 .NET 运行时承载的代码，同时所有面向 .NET 平台的语言都能以统一的方式访问这些代码。在许多方面，`CLS` 可以被视为 `CTS` 所定义的完整功能的一个*子集*。

`CLS` 最终是一组规则，编译器构建者如果希望其产品在 .NET 世界中无缝运行，就必须遵守这些规则。每条规则都有一个简单的名称（例如，`CLS 规则 6`），并描述了该规则如何影响那些构建编译器的人以及那些（以某种方式）与它们交互的人。`CLS` 的精华是 `规则 1`。

*规则 1*：`CLS` 规则仅适用于在定义程序集外部公开的类型部分。

根据这条规则，你可以（正确地）推断出 `CLS` 的其余规则不适用于构建 .NET 类型内部工作逻辑的代码。类型中必须符合 `CLS` 的唯一方面是成员定义本身（即命名约定、参数和返回类型）。



###### 成员的实现逻辑

成员的实现逻辑可以使用任意数量的非 CLS 技术，因为外界无法察觉其中的差异。

为了说明这一点，以下 C# 的 `Add()` 方法不符合 CLS 规范，因为其参数和返回值使用了无符号数据类型（这并非 CLS 的要求）：

```csharp
class Calc
{
    // 公开的无符号数据不符合 CLS 规范！
    public ulong Add(ulong addend1, ulong addend2)
    {
        return addend1 + addend2;
    }
}
```

然而，考虑以下在方法内部使用无符号数据的代码：

```csharp
class Calc
{
    public int Add(int addend1, int addend2)
    {
        // 由于此 ulong 变量仅在内部使用，
        // 我们仍然符合 CLS 规范。
        ulong temp = 0;
        ...
        return addend1 + addend2;
    }
}
```

该类仍然遵循 CLS 的规则，并且可以确信所有 .NET 语言都能够调用 `Add()` 方法。

当然，除了规则 1 之外，CLS 还定义了众多其他规则。例如，CLS 描述了特定语言应如何表示文本字符串、枚举应如何在内部表示（用于存储的基础类型）、如何定义静态成员等。幸运的是，要成为一名熟练的 .NET 开发者，你无需将这些规则牢记于心。再次强调，通常只有工具/编译器构建者才会对 CTS 和 CLS 规范的深入理解感兴趣。

##### 确保 CLS 合规性

正如你将在本书中看到的，C# 确实定义了许多不符合 CLS 规范的编程结构。然而，好消息是，你可以通过使用一个 .NET 属性来指示 C# 编译器检查你的代码是否符合 CLS 规范。

```csharp
// 告诉 C# 编译器检查 CLS 合规性。
[assembly: CLSCompliant(true)]
```

第 17 章将深入探讨基于属性的编程细节。在此之前，只需理解 `[CLSCompliant]` 属性会指示 C# 编译器根据 CLS 规则检查每一行代码。如果发现任何违反 CLS 的情况，你将收到编译器警告以及违规代码的描述。

##### 理解 .NET 运行时

除了 CTS 和 CLS 规范之外，需要解决的最后一个关键部分是 .NET 运行时。从编程角度来说，术语*运行时*可以理解为执行给定编译代码单元所需的一组服务。例如，当 Java 开发者将软件部署到新计算机时，他们需要确保该计算机上已安装 Java 虚拟机（JVM）才能运行他们的软件。

.NET 平台提供了另一种运行时系统。.NET 运行时与我刚才提到的其他各种运行时之间的关键区别在于，.NET 运行时提供了一个单一的、定义明确的运行时层，该层由*所有* .NET 语言和平台共享。

##### 区分程序集、命名空间和类型

我们每个人都理解代码库的重要性。框架库的意义在于为开发者提供一组定义良好的现有代码，以便在其应用程序中加以利用。然而，C# 语言本身并不附带特定于语言的代码库。相反，C# 开发者利用的是语言中立的 .NET 库。为了保持基类库中所有类型的良好组织，.NET 平台广泛使用了*命名空间*概念。

命名空间是包含在程序集中或可能分布在多个相关程序集中的语义相关类型的分组。例如，`System.IO` 命名空间包含文件 I/O 相关类型，`System.Data` 命名空间定义了基本的数据库类型，等等。需要指出的是，单个程序集可以包含任意数量的命名空间，每个命名空间又可以包含任意数量的类型。



这种方法与特定语言库之间的关键区别在于，任何面向 .NET 运行时的语言都使用*相同*的命名空间和*相同*的类型。例如，以下两个程序都展示了无处不在的 Hello World 应用程序，分别用 C# 和 VB 编写：

> **注意** 以下代码使用了 C# 9 版本的 `Program` 类（包含 `void Main()` 方法）来帮助说明示例。C# 10 中的新模板使用了顶级语句（详见第 [3](https://doi.org/10.1007/978-1-4842-7869-7_3) 章）和全局隐式 using 语句（本章后续部分会介绍）。

```
// Hello World in C#.
using System;
public class MyApp
{
    static void Main()
    {
        Console.WriteLine("Hi from C#");
    }
}
```

```
' Hello World in VB.
Imports System
Public Module MyApp
    Sub Main()
        Console.WriteLine("Hi from VB")
    End Sub
End Module
```

请注意，每种语言都使用了 `System` 命名空间中定义的 `Console` 类。除了一些明显的语法差异外，这些应用程序在物理和逻辑层面都看起来非常相似。显然，一旦你熟悉了自己选择的 .NET 编程语言，作为 .NET 开发者的下一个目标就是了解（众多）.NET 命名空间中定义的大量类型。最初需要掌握的最基本命名空间是 `System`。该命名空间提供了一组核心类型，作为 .NET 开发者，你将需要反复利用它们。事实上，如果不至少引用 `System` 命名空间，你无法构建任何功能性的 C# 应用程序，因为核心数据类型（例如 `System.Int32`、`System.String`）都定义在此处。表 1-3 按相关功能分组，列出了一些（但并非全部）.NET 命名空间的概要。

**表 1-3.** .NET 命名空间示例

| .NET 命名空间 | 用途说明 |
| :--- | :--- |
| `System` | 在 `System` 中，你可以找到许多有用的类型，涉及内部数据、数学计算、随机数生成、环境变量、垃圾回收，以及大量常用的异常和属性。 |
| `System.Collections`<br>`System.Collections.Generic` | 这些命名空间定义了许多标准容器类型，以及允许你构建自定义集合的基类型和接口。 |
| `System.Data`<br>`System.Data.Common`<br>`System.Data.SqlClient` | 这些命名空间用于通过 ADO.NET 与关系数据库进行交互。 |
| `System.IO`<br>`System.IO.Compression`<br>`System.IO.Ports` | 这些命名空间定义了用于处理文件 I/O、数据压缩和端口操作的多种类型。 |
| `System.Reflection`<br>`System.Reflection.Emit` | 这些命名空间定义了支持运行时类型发现以及动态创建类型的类型。 |
| `System.Runtime.InteropServices` | 该命名空间提供了允许 .NET 类型与非托管代码（例如基于 C 的 DLL 和 COM 服务器）交互的设施，反之亦然。 |
| `System.Drawing`<br>`System.Windows.Forms` | 这些命名空间定义了使用 .NET 原始 UI 工具包（Windows Forms）构建桌面应用程序的类型。 |
| `System.Windows`<br>`System.Windows.Controls`<br>`System.Windows.Shapes` | `System.Windows` 命名空间是 Windows Presentation Foundation 应用程序中使用的多个命名空间的根。 |
| `System.Windows.Forms`<br>`System.Drawing` | `System.Windows.Forms` 命名空间是 Windows Forms 应用程序中使用的多个命名空间的根。 |
| `System.Linq`<br>`System.Linq.Expressions` | 这些命名空间定义了在使用 LINQ API 进行编程时使用的类型。 |
| `System.AspNetCore` | 这是众多允许你构建 ASP.NET Core Web 应用程序和 RESTful 服务的命名空间之一。 |
| `System.Threading`<br>`System.Threading.Tasks` | 这些命名空间定义了构建多线程应用程序的多种类型，这些应用程序可以将工作负载分布到多个 CPU 上。 |
| `System.Security` | 安全性是 .NET 宇宙的一个集成方面。在与安全相关的命名空间中，你可以找到许多处理权限、加密等问题的类型。 |
| `System.Xml` | （原文未提供用途说明） |



###### 以 XML 为中心的命名空间

以 XML 为中心的命名空间包含大量用于与 XML 数据交互的类型。

###### 第 1 章：介绍 C# 和 .NET 6

####### 以编程方式访问命名空间

值得重申的是，命名空间不过是一种方便我们人类逻辑理解和组织相关类型的方式。再次考虑 `System` 命名空间。从你的角度来看，你可以假设 `System.Console` 代表一个名为 `Console` 的类，它包含在一个名为 `System` 的命名空间中。然而，在 .NET 运行时看来，情况并非如此。运行时引擎只看到一个名为 `System.Console` 的类。

在 C# 中，`using` 关键字简化了引用特定命名空间中定义的类型的过程。其工作原理如下。回到本章前面的 `Calc` 示例程序，文件顶部有一个 `using` 语句。

```
using System;
```

该语句是一个快捷方式，使得下面这行代码能够正常工作：

```
Console.WriteLine("10 + 84 is {0}.", ans);
```

如果没有 `using` 语句，代码需要写成这样：

```
System.Console.WriteLine("10 + 84 is {0}.", ans);
```

虽然使用完全限定名称定义类型提供了更好的可读性，但我认为你会同意 C# 的 `using` 关键字减少了按键次数。在本文中，我们将避免使用完全限定名称（除非存在需要解决的明确歧义），并选择使用 C# `using` 关键字的简化方法。

但是，请始终记住，`using` 关键字只是指定类型完全限定名称的一种简写形式，两种方法都会生成相同的底层 CIL（因为 CIL 代码始终使用完全限定名称），并且对性能或程序集大小没有影响。

####### 全局 using 语句（10.0 新特性）

当你构建更复杂的 C# 应用程序时，你很可能会在多个文件中重复使用命名空间。C# 10 引入了全局引用命名空间的功能，这样命名空间就会自动在项目中的每个文件中可用。只需在你的 `using` 语句前加上 `global` 关键字，如下所示：

```
global using System;
```

**注意：** 所有 `global using` 语句必须出现在任何非全局 `using` 语句之前。

建议你将 `global using` 语句与顶级语句（在第 [3](https://doi.org/10.1007/978-1-4842-7869-7_3) 章中介绍）放在一起，或者放在一个完全独立的文件（例如 `GlobalUsings.cs`）中，以便获得更好的可见性。在本文中，你将看到许多这样的示例。

除了将 `global using` 语句放在 `Program.cs`（或一个单独的文件）中之外，还可以使用以下格式将它们放在应用程序的项目文件中：

```
<ItemGroup>
  <Using Include="System.Text" />
  <Using Include="System.Text.Encodings.Web" />
  <Using Include="System.Text.Json" />
  <Using Include="System.Text.Json.Serialization" />
</ItemGroup>
```

####### 隐式全局 using 语句（10.0 新特性）

.NET 6/C# 10 包含的另一个新特性是隐式全局 using 语句。.NET 6 提供的隐式全局 using 语句根据你正在构建的应用程序类型而有所不同。表 1-4 列出了应用程序类型及其包含的命名空间。

**表 1-4.** .NET 命名空间示例

| .NET 应用程序类型 | 隐式全局 using 语句覆盖的命名空间 |
|---|---|
| 客户端 (`Microsoft.NET.Sdk`) | `System`, `System.Collections.Generic`, `System.IO`, `System.Linq`, `System.Net.Http`, `System.Threading`, `System.Threading.Tasks` |
| Web (`Microsoft.NET.Sdk.Web`) | 来自 `Microsoft.NET.Sdk` 的所有命名空间，外加：`System.Net.Http.Json`, `Microsoft.AspNetCore.Builder`, `Microsoft.AspNetCore.Hosting`, `Microsoft.AspNetCore.Http`, `Microsoft.AspNetCore.Routing`, `Microsoft.Extensions.Configuration`, `Microsoft.Extensions.DependencyInjection`, `Microsoft.Extensions.Hosting`, `Microsoft.Extensions.Logging` |
| 工作服务 (`Microsoft.NET.Sdk.Worker`) | 来自 `Microsoft.NET.Sdk` 的所有命名空间，外加：`Microsoft.Extensions.Configuration`, `Microsoft.Extensions.DependencyInjection`, `Microsoft.Extensions.Hosting`, `Microsoft.Extensions.Logging` |

绝大多数 C# 10 项目模板默认通过项目主 `PropertyGroup` 中的 `ImplicitUsings` 元素启用隐式全局 using 语句。要禁用此设置，请将项目文件更新为以下内容：

```
<PropertyGroup>
  <TargetFramework>net6.0</TargetFramework>
  <Nullable>enable</Nullable>
  <ImplicitUsings>disable</ImplicitUsings>
</PropertyGroup>
```

要查看项目中的全局 using 语句，请在 `\obj\Debug\net6.0` 文件夹中查找 `<ProjectName>.GlobalUsings.g.cs` 文件。对于 `Calc.cs` 项目，生成的代码如下：

```
// <auto-generated/>
global using global::System;
global using global::System.Collections.Generic;
global using global::System.IO;
global using global::System.Linq;
global using global::System.Net.Http;
global using global::System.Threading;
global using global::System.Threading.Tasks;
```

####### 文件范围的命名空间（10.0 新特性）

同样是 C# 10 中的新特性，文件范围的命名空间消除了在将代码放入自定义命名空间时需要用大括号包裹代码的需要。以下面的 `Calculator` 类为例，它包含在 `CalculatorExamples` 命名空间中。在 C# 10 之前，要将一个类放入命名空间，需要命名空间声明、一个左花括号、代码（`Calculator`），然后是一个右花括号。在示例中，多余的代码以粗体显示：

```
namespace CalculatorExamples
{
    class Calculator()
    {
        ...
    }
}
```

随着代码变得越来越复杂，这会增加大量额外的代码和缩进。使用文件范围的命名空间，以下代码可以达到相同的效果：

```
namespace CalculatorExamples
class Calculator()
{
    ...
}
```

**注意：** 自定义命名空间将在第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章中深入介绍。

####### 引用外部程序集

以前版本的 .NET Framework 使用一个通用的框架库安装位置，称为*全局程序集缓存* (GAC)。.NET 没有使用 GAC，而是为每个版本（包括次要版本）在计算机上安装到自己的位置（按版本）。使用 Windows 时，每个版本的运行时和 SDK 都会安装到 `c:\Program Files\dotnet`。

将程序集添加到*大多数* .NET 项目中是通过添加 NuGet 包（将在本文后面介绍）来完成的。但是，针对（并在）Windows 上开发和运行的 .NET 应用程序仍然可以访问 COM 库。

要使一个程序集能够访问你正在构建（或别人为你构建）的另一个程序集，你需要从你的程序集添加对另一个程序集的引用，并且能够物理访问另一个程序集。根据你用于构建 .NET 应用程序的开发工具，你将有不同的方式告知编译器在编译周期中要包含哪些程序集。

####### 使用 `ildasm.exe` 探索程序集

如果你开始觉得掌握 .NET 平台中的每一个命名空间有点令人不知所措，请记住，命名空间的独特之处在于它包含在某种程度上*语义相关*的类型。因此，如果你只需要一个简单的控制台应用程序作为用户界面，你可以完全忘记桌面和 Web 命名空间（以及其他命名空间）。如果你正在构建一个绘图应用程序，数据库命名空间很可能与你无关。随着时间的推移，你将学会哪些命名空间与你的编程需求最相关。

中间语言反汇编工具 (`ildasm.exe`) 允许你创建一个文本文档。



`ildasm.exe` 是一个用于反汇编 .NET 程序集并检查其内容（包括关联清单、CIL 代码和类型元数据）的工具。该工具允许您深入了解 C# 代码如何映射到 CIL，并最终帮助您理解 .NET 平台的内部工作原理。虽然您*无需*使用`ildasm.exe`也能成为一名熟练的 .NET 程序员，但我强烈建议您不时启动此工具，以更好地理解您的 C# 代码如何映射到运行时概念。

■ **注意** `ildasm.exe` 程序不再随 .NET 6 运行时一起提供。有两种方法可以将此工具添加到您的工作区。第一种是从位于 [github.com/dotnet/runtime](https://github.com/dotnet/runtime) 的 .NET 6 运行时源代码编译。第二种（也是更简单的方法）是从 [www.nuget.org](http://www.nuget.org) 拉取所需版本。Nuget 上的 ILdasm 位于 [`www.nuget.org/packages/Microsoft.NETCore.ILDAsm/`](https://www.nuget.org/packages/Microsoft.NETCore.ILDAsm/)。请确保选择正确的版本（对于本书，您需要 6.0.0 或更高版本）。使用以下命令将 ILdasm Nuget 包添加到您的项目：`dotnet add package Microsoft.NETCore.ILDAsm --version 6.0.0`。

这实际上并不会将`ILDasm.exe`加载到您的项目中，而是将其放置在您的包文件夹中（在 Windows 上）：`%userprofile%\.nuget\packages\microsoft.netcore.ildasm\6.0.0\runtimes\native\`。

我还将 6.0.0 版本的`ILDasm.exe`包含在本书的 GitHub 仓库的根文件夹中，用于代码示例。

在将`ildasm.exe`加载到您的机器上后，您可以在命令行中不带任何参数运行该程序以查看帮助注释。至少，您需要指定要提取 CIL 的程序集。一个示例命令行如下：

```
ildasm /all /METADATA /out=csharp.il calc.cs.dll
```

这将创建一个名为`csharp.il`的文件，并将所有可用数据导出到该文件中。之前的 IL 示例就来自这个文件。

#### 总结

本章的目的是为本书的其余部分奠定必要的概念框架。我首先审视了 .NET 之前技术中存在的一些限制和复杂性，然后概述了 .NET 和 C# 如何试图简化当前状况。.NET 基本上归结为一个运行时执行引擎（.NET 运行时）和基类库。该运行时能够托管任何遵循托管代码规则的 .NET 二进制文件（也称为程序集）。如您所见，程序集包含 CIL 指令（以及类型元数据和程序集清单），这些指令使用即时编译器编译为平台特定的指令。此外，您还探讨了公共语言规范和公共类型系统的作用。

在下一章中，您将了解在构建 C# 编程项目时可以使用的常见集成开发环境。您会很高兴地知道，本书将使用完全免费（且功能丰富）的 IDE，因此您可以零成本开始探索 .NET 世界。

#### 第 2 章 构建 C# 应用程序

作为 C# 程序员，您可以从众多工具中选择来构建 .NET Core 应用程序。您选择的工具主要基于三个因素：任何相关成本、您用于开发软件的操作系统以及您所针对的计算平台。本章的目的是提供安装 .NET 6 SDK 和运行时所需的信息，并初步介绍微软的旗舰 IDE：Visual Studio Code 和 Visual Studio。

本章的第一部分将介绍如何使用 .NET 6 SDK 和运行时设置您的计算机。下一节将介绍如何使用 Visual Studio Code 和 Visual Studio Community Edition 构建您的第一个 C# 应用程序。



■ **注意** 本章及后续章节的截图均来自 Windows 系统上的 `Visual Studio Code v 1.61.2` 或 `Visual Studio 2022 Community Edition v17.0.0`。如果你打算在其他操作系统或 IDE 上构建应用程序，本章将为你指明方向；不过，你的 IDE 外观可能与本文中的各种截图有所不同。

##### 安装 .NET 6

要开始使用 `C# 10` 和 `.NET 6`（在 Windows、macOS 或 Linux 上）开发应用程序，需要安装 `.NET 6 SDK`（该 SDK 也会安装 `.NET 6` 运行时）。所有 `.NET` 和 `.NET Core` 的安装包都可以在便捷的 [www.dot.net](http://www.dot.net) 找到。在主页上，点击“下载”，然后点击“.NET”下的“所有 .NET 下载”。点击“所有 .NET 下载”后，你将看到 .NET 的 LTS 版本（6.0）以及 .NET 6.0 的链接。点击“.NET 6.0（推荐）”。进入该页面后，为你的操作系统选择正确的 .NET 6 SDK。对于本书，你需要安装 .NET Core 版本 6.0.100 或更高版本的 SDK，该 SDK 也会安装 .NET 和 ASP.NET Core 运行时。如果你使用的是 Windows 机器，它还会安装 .NET Desktop 运行时。

##### 理解 .NET 版本编号方案

在撰写本文时，.NET 6 SDK 的版本是 `6.0.100`。前两个数字（`6.0`）表示你可以定位的最高运行时版本。在这种情况下，是 `6.0`。这意味着该 SDK 也支持为更低版本的运行时进行开发，例如 `.NET 5` 或 `.NET Core 3.1`。下一个数字（`1`）是季度功能带。由于我们目前处于发布后的第一季度，所以是 `1`。最后两个数字（`00`）表示补丁版本。如果你在脑海中为版本号添加一个分隔符，并将当前版本视为 `6.0.1.00`，这一点会更清晰。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_2`](https://doi.org/10.1007/978-1-4842-7869-7_2#DOI)

##### 确认 .NET 6 安装

要确认 SDK 和运行时的安装，请打开一个命令窗口，并使用 .NET 命令行界面 (CLI) `dotnet.exe`。CLI 提供了 SDK 选项和命令。这些命令包括创建、构建、运行和发布项目与解决方案，你将在本文后面看到这些命令的示例。在本节中，我们将检查 SDK 选项，共有四个，如表 2-1 所示。

**表 2-1.** .NET 5 CLI SDK 选项

| 选项 | 含义 |
|--------|----------------|
| `--version` | 显示正在使用的 .NET SDK 版本 |
| `--info` | 显示 .NET 信息 |
| `--list-runtimes` | 显示已安装的运行时 |
| `--list-sdks` | 显示已安装的 SDK |

`--version` 选项会显示你机器上安装的最高 SDK 版本，或者当前目录或其上级目录中的 `global.json` 文件指定的版本。要检查机器上安装的 .NET SDK 的当前版本，请输入以下命令：

```
dotnet --version
```

对于本书，结果需要是 `6.0.100`（或更高版本）。

要显示机器上安装的所有 .NET Core 运行时，请输入以下命令：

```
dotnet --list-runtimes
```

有三种不同的运行时：

- `Microsoft.AspNetCore.App`（用于构建 ASP.NET Core 应用程序）
- `Microsoft.NETCore.App`（.NET 的基础运行时）
- `Microsoft.WindowsDesktop.App`（用于构建 WinForms 和 WPF 应用程序）

如果你运行的是 Windows 操作系统，每个运行时都必须是 `6.0.0` 版本（或更高）。如果你不在 Windows 上，则只需要前两个，即 `Microsoft.NETCore.App` 和 `Microsoft.AspNetCore.App`，并且也需要显示为 `6.0.0` 版本（或更高）。

最后，要显示所有已安装的 SDK，请输入以下命令：

```
dotnet --list-sdks
```

同样，版本必须是 `6.0.100`（或更高）。

##### 检查更新

.NET 6 新增了一个 CLI 命令，用于检查你已安装的 .NET/.NET Core 版本。



用于更新的 SDK 和运行时。此命令向后兼容，因此它也会检查 .NET Core 3.1 的更新。如果任何已安装的 SDK 或运行时已停止支持（例如 2.x 版本），它也会通知你。要检查版本，请输入以下命令：

`dotnet sdk check`

该命令不会为你更新任何版本，它仅报告状态。要进行更新，请按照上述相同步骤下载并安装新版本。

##### 使用 .NET (Core) SDK 的早期版本

有时你可能希望确保使用的是旧版本的 .NET SDK。例如，你正在使用 .NET 6 构建生产应用程序。.NET 7 的早期候选发布版已可用，并且你希望在不让生产工作面临风险的情况下开始尝试它。虽然微软声称你可以使用较新的 SDK 构建旧版本的 .NET 应用程序，但许多开发者和组织对候选发布版并不放心，更不用说早期的测试版/预览版了。

如果你需要将项目固定到早期版本的 .NET SDK，你可以使用 `global.json` 文件来实现。要创建此文件，你可以使用以下命令，该命令会将当前文件夹及其所有子文件夹固定到 SDK 版本 5.0.400：

`dotnet new globaljson –sdk-version 5.0.400`

这将创建一个如下所示的 `global.json` 文件：

```
{
  "sdk": {
    "version": "5.0.400"
  }
}
```

在此目录（或任何子目录）中运行 `dotnet.exe --version` 将返回 `5.0.400`。

##### 使用 Visual Studio 构建 .NET Core 应用程序

如果你有使用早期版本的微软技术构建应用程序的经验，你可能对 Visual Studio 很熟悉。版本名称和功能集在产品生命周期中发生了变化，但自 .NET Core 发布以来已趋于稳定。Visual Studio 提供以下版本（适用于 Windows 和 Mac）：

- Visual Studio 2022 Community（免费）
- Visual Studio 2022 Professional（付费）
- Visual Studio 2022 Enterprise（付费）

Community 和 Professional 版本*本质上*是相同的。最显著的区别在于许可模式。Community 版许可用于开源、学术和小型企业用途。Professional 和 Enterprise 是商业产品，许可用于任何开发，包括企业级开发。正如所料，Enterprise 版相比 Professional 版拥有许多额外功能。

> **注意** 有关具体的许可细节，[请访问 www.visualstudio.com](http://www.visualstudio.com)。微软产品的许可可能很复杂，本书不涵盖这些细节。就编写（和跟随）本书而言，使用 Community 版是合法的。

所有 Visual Studio 版本都配备了先进的代码编辑器、集成调试器、桌面应用程序的 GUI 设计器等等。由于它们都共享一套核心功能，好消息是你可以轻松地在它们之间切换，并且对其基本操作感到相当熟悉。

###### 安装 Visual Studio 2022（Windows）

在使用 Visual Studio 2022 开发、执行和调试 C# 应用程序之前，你需要先安装它。自 2017 版本以来，安装体验发生了巨大变化，值得更详细地讨论。如果你一直在使用 2019 版本，你会发现体验非常相似。

> **注意** 你可以从 [www.visualstudio.com/downloads](http://www.visualstudio.com/downloads) 下载 [Visual Studio 2022 Community](http://www.visualstudio.com/downloads)。

Visual Studio 2022 的安装过程现在按应用程序类型工作负载进行细分。这允许你仅安装计划构建的应用程序类型所需的组件。例如，如果你要构建 Web 应用程序，你将安装“ASP.NET 和 Web 开发”工作负载。

另一个（极其）重要的变化是 Visual Studio 2022 支持真正的并行安装。



####### 关于 Visual Studio 2022 版本的说明

请注意，我指的不只是 Visual Studio 的旧版本，而是 `Visual Studio 2022` 本身！例如，在我的主力工作电脑上，我安装了 `Visual Studio 2022 Enterprise` 用于专业工作，以及 `Visual Studio 2022 Community` 用于我的书籍、课程和会议演讲。如果你的雇主提供了 `Professional` 或 `Enterprise` 版本，你仍然可以安装 `Community` 版本来处理开源项目（或本书中的代码）。

当你启动 `Visual Studio 2022 Community` 的安装程序时，会看到如图 2-1 所示的界面。此界面列出了所有可用的工作负载、选择单个组件的选项，以及右侧显示已选内容的摘要。

![](img/index-92_1.jpg)

**图 2-1.** *新的 Visual Studio 安装程序*

对于本书，你需要安装以下工作负载：

- `.NET 桌面开发`
- `ASP.NET 和 Web 开发`
- `数据存储和处理`

在“单个组件”选项卡中，还要选择 `类设计器` 和 `Windows 版 Git`（均在“代码工具”下）。全部选定后，点击 `安装`。这将为你提供完成本书示例所需的一切。

####### 初试 Visual Studio 2022

`Visual Studio 2022` 是一个使用 `.NET` 和 `C#` 进行软件开发的完整 IDE。让我们通过构建一个简单的 `.NET 6 控制台` 应用程序来快速了解 `Visual Studio`。

![](img/index-93_1.jpg)

###### 使用新建项目对话框和 C# 代码编辑器

启动 `Visual Studio` 时，你会看到更新后的启动对话框，如图 2-2 所示。对话框左侧显示最近使用的解决方案，右侧则提供了启动 `Visual Studio` 的选项：从存储库启动代码、打开现有项目/解决方案、打开本地文件夹或创建新项目。还有一个“不打开任何代码”的选项，直接启动 `Visual Studio IDE`。

**图 2-2.** *新的 Visual Studio 启动对话框*

选择“创建新项目”选项，系统会提示你进入“创建新项目”对话框。如图 2-3 所示，左侧是最近使用的模板（如果有的话），右侧是所有可用的模板，包括一组筛选器和一个搜索框。

![](img/index-94_1.jpg)

**图 2-3.** *“创建新项目”对话框*

首先，创建一个新的 `控制台应用`，确保选择 `C#` 版本，而不是 `Visual Basic` 版本。

下一个界面是“配置新项目”对话框，如图 2-4 所示。在项目名称中输入 `SimpleCSharpConsoleApp`，并选择项目位置。向导还会创建一个 `Visual Studio` 解决方案，默认以项目名称命名。

![](img/index-95_1.png)

![](img/index-95_2.png)

**图 2-4.** *“配置新项目”对话框*

> **注意** 创建解决方案和项目也可以使用 `.NET Core 命令行界面 (CLI)` 完成。这将在 `Visual Studio Code` 中介绍。

下一个界面会提示选择要使用的 `.NET` 版本。确保选中“`.NET 6.0 (长期支持)`”，如图 2-5 所示。

**图 2-5.** *选择 .NET 版本*

项目创建完成后，你会看到初始的 `C#` 代码文件（名为 `Program.cs`）已在代码编辑器中打开。初始模板仅包含一条注释（以 `//` 开头的行）和一行代码，用于向控制台输出“Hello, World!”：

```
// See https://aka.ms/new-console-template for more information
Console.WriteLine("Hello, World!");
```

这两行代码被称为顶级语句，充当应用程序的入口点。



应用程序。下一章将详细讨论顶级语句和应用程序入口点。目前，只需知道这里是应用程序开始执行的地方，当所有代码行执行完毕后，执行结束。

将注释和单行代码替换为以下内容：

```csharp
// 设置控制台用户界面 (CUI)
Console.Title = "我的炫酷应用";
Console.ForegroundColor = ConsoleColor.Yellow;
Console.BackgroundColor = ConsoleColor.Blue;
Console.WriteLine("*************************************");
Console.WriteLine("***** 欢迎使用我的炫酷应用 *****");
Console.WriteLine("*************************************");
Console.BackgroundColor = ConsoleColor.Black;

// 等待按下回车键。
Console.ReadLine();
```

> **注意：** 你会注意到，在输入时，Visual Studio 会尝试为你补全单词。这称为 IntelliSense（代码补全帮助），已集成到 Visual Studio 和 Visual Studio Code 中。

在这里，你使用了定义在 `System` 命名空间中的 `Console` 类。`System` 命名空间作为全局隐式 using 语句的一部分被包含在内，因此无需显式引用。这个程序并没有做什么特别有趣的事情；不过，请注意最后对 `Console.ReadLine()` 的调用。这仅仅是为了确保用户必须按下一个键才能终止应用程序。在 Visual Studio 2022 中，这并非必要，因为 VS 调试器会暂停程序并阻止其退出。如果你导航到编译后的版本并运行它，在调试程序时，程序几乎会瞬间消失！

> **注意：** 如果你想更改 VS 调试体验，使其自动结束程序，请选择 **工具** ➤ **选项** ➤ **调试** ➤ **调试停止时自动关闭控制台**。

###### 更改目标 .NET Core 框架

创建此项目时，你选择了要使用的 .NET 版本。如果你选错了（或出于其他原因想要更改），请在解决方案资源管理器中双击项目名称。这将在编辑器中打开项目文件（此功能随 Visual Studio 2019 和 .NET Core 引入）。

你也可以通过右键单击解决方案资源管理器中的项目名称并选择“编辑项目文件”来编辑项目文件。你将看到以下内容：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

例如，要将 .NET 版本更改为版本 5，只需将 `TargetFramework` 值更改为 `net5.0`，如下所示：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net5.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

你也可以通过右键单击解决方案资源管理器中的项目名称并选择 **属性**，打开 **应用程序** 选项卡，然后更新 **目标框架** 值来更改目标框架，如图 2-6 所示。

**图 2-6.** 更改应用程序的目标框架

###### 使用 C# 10 功能

在 .NET 和 .NET Framework 的版本中，项目支持的 C# 版本是可以更改的。自 .NET Core 3.0（以及随后的每个 .NET 版本）发布以来，所使用的 C# 版本与 .NET Core/.NET 版本绑定。对于 .NET 6.0 项目，语言版本锁定为 C# 10。表 2-2 列出了目标框架（.NET、.NET Core、.NET Standard 和 .NET Framework）以及所使用的默认 C# 版本。

**表 2-2.** C# 8 版本与目标框架

| 目标框架       | 版本 | C# 语言版本默认值 |
|----------------|------|-------------------|
| .NET           | 6.x  | C# 10.0           |
| .NET           | 5.x  | C# 9.0            |
| .NET Core      | 3.x  | C# 8.0            |
| .NET Core      | 2.x  | C# 7.3            |
| .NET Standard  | 2.1  | C# 8.0            |
| .NET Standard  | 2.0  | C# 7.3            |
| .NET Standard  | 1.x  | C# 7.3            |
| .NET Framework | 全部 | C# 7.3            |

###### 运行和调试你的项目

要运行程序并查看输出，请按 `Ctrl+F5` 键盘命令（也可以通过 **调试** ➤ **开始执行（不调试）** 菜单选项访问）。执行后，你将看到一个 Windows 控制台窗口弹出在屏幕上，显示你自定义的（且色彩丰富的）消息。请注意，当你使用 `Ctrl+F5` “运行”程序时，会绕过集成的调试器。

> **注意：** .NET 应用程序也可以使用 CLI 进行编译和执行。要运行你的项目，请在项目文件（本例中为 `SimpleCSharpApp.csproj`）所在的目录中输入 `dotnet run`。`dotnet run` 命令也会自动构建项目。

如果你需要调试代码（这在构建大型程序时肯定很重要），第一步是在要检查的代码语句处设置断点。尽管此示例中没有太多代码，但可以通过单击代码编辑器最左侧的灰色栏来设置断点（请注意，断点用红色圆点图标标记；见图 2-7）。

**图 2-7.** 设置断点

如果你现在按下 `F5` 键（或使用 **调试** ➤ **开始调试** 菜单选项，或单击工具栏中带有 **开始** 字样的绿色箭头），你的程序将在每个断点处暂停。正如你所料，你可以使用 IDE 的各种工具栏按钮和菜单选项与调试器进行交互。一旦你评估了所有断点，应用程序最终将在语句执行完毕后终止。

> **注意：** Microsoft IDE 拥有复杂的调试器，你将在接下来的章节中学习各种技术。目前，请注意，当你在调试会话中时，**调试** 菜单下会出现大量有用的选项。请花点时间亲自验证一下。

###### 使用解决方案资源管理器

如果你查看文本编辑器的右侧，你会看到 **解决方案资源管理器** 窗口，它向你展示了一些重要信息。首先，请注意，新建项目向导已创建了一个解决方案以及单个项目。起初这可能会令人困惑，因为它们都被赋予了相同的名称（`SimpleCSharpConsoleApp`）。这里的理念是，“解决方案”可以包含多个协同工作的项目。例如，你的解决方案可能包含三个类库、一个 WPF 应用程序和一个 ASP.NET Core Web 服务。本书的前几章中，示例代码几乎总是只有一个项目；然而，当你构建一些更复杂的示例时，你将看到如何向初始解决方案中添加新项目。

> **注意：** 请注意，当你在 **解决方案资源管理器** 窗口中选择解决方案时，IDE 的菜单系统会显示与选择项目时不同的一组选项。如果你发现某个菜单项不见了，请仔细检查你是否意外选择了错误的节点。

###### 使用可视化类设计器工具

Visual Studio 还允许你以可视化的方式设计类和其他类型（如接口或委托）。**类设计器** 提供了允许你创建、查看和修改项目中的对象及其与其他对象关系的工具。使用此工具，你可以直观地向类型添加（或从中删除）成员，并且你的修改会反映在相应的 C# 文件中。同样，当你修改给定的 C# 文件时，更改也会反映在类设计器中。

> **注意：** 本书仅偶尔使用 **类设计器** 工具来强调某些概念。此处展示它是为了完整性，是否使用它或文本编辑器完全取决于你。绝大多数示例都使用 Visual Studio/Visual Studio Code 的文本编辑器。



####### 访问可视化类设计器工具

要访问可视化类设计器工具，第一步是插入一个新的类图文件。为此，请在解决方案资源管理器中选择项目，然后激活`Project ➤ Add New Item`菜单选项，并找到`Class Diagram`类型（图 2-8）。

***图 2-8.** 将类图文件插入到当前项目中*

最初，设计器将是空的；但是，您可以从解决方案资源管理器窗口将文件拖放到设计图面上，或者右键单击设计图面以创建新类。要开始操作，请在项目中右键单击并选择`Add ➤ Class`来创建一个新类。在`Add New Item – SimpleCSharpConsoleApp`对话框中，选择`Class`，并将其命名为`Car.cs`，如图 2-9 所示。

![](img/index-101_1.jpg)

***图 2-9.** 添加新项对话框*

将代码更新为以下内容以创建一个`Car`类（您将在接下来的几章中学习关于类的所有知识）：

```csharp
namespace SimpleCSharpConsoleApp;

public class Car
{
    public string PetName { get; set; }
    public string Make { get; set; }
}
```

保存文件后，将`Car.cs`文件从解决方案资源管理器拖放到类图上。完成此操作后，您将看到该类的可视化表示。如果单击某个类型的箭头图标，可以显示或隐藏该类型的成员。类图下方是类详细信息窗口，它显示所选类图的详细信息（见图 2-10）。

![](img/index-102_1.jpg)

***图 2-10.** 类图查看器*

■ **注意** 使用类设计器工具栏，您可以微调设计器图面的显示选项。

类详细信息窗口不仅显示图中当前选中项的详细信息，还允许您修改现有成员并即时插入新成员。

类设计器工具箱允许您以可视化方式将新类型（以及这些类型之间的关系）插入到项目中（见图 2-11）。请注意，您必须将类图作为活动窗口才能查看此工具箱。当您执行此操作时，IDE 会在后台自动创建新的 C#类型定义。

![](img/index-103_1.png)
![](img/index-103_2.jpg)

***图 2-11.** 类设计器工具箱*

举例来说，从类设计器工具箱中拖动一个新类到您的类设计器上。将此类命名为`Make`，访问权限设为`public`，并选择`Create new file`。这将导致创建一个名为`Make.cs`的新 C#文件，并自动添加到您的项目中。现在，使用类详细信息窗口，添加一个名为`Name`的`public string`属性（见图 2-12）。

***图 2-12.** 使用类详细信息窗口添加属性*

![](img/index-104_1.jpg)

如果您现在查看`Make`类的 C#定义，您会看到它已相应更新：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace SimpleCSharpConsoleApp
{
    public class Make
    {
        public int Name
        {
            get => default;
            set { }
        }
    }
}
```

■ **注意** 不要担心额外的`using`语句或属性的语法。这些将在后续章节中全部介绍。

现在，再次激活设计器文件，并将另一个新类拖放到设计器上，将其命名为`SportsCar`。单击类设计器工具箱中的`Inheritance`图标，然后单击`SportsCar`图标的顶部。接下来，单击鼠标在`Car`类图标上。如果您正确执行了这些步骤，您刚刚从`Car`类派生了`SportsCar`类（见图 2-13）。

***图 2-13.** 从现有类进行可视化派生*

■ **注意** 继承的概念将在[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)中全面探讨。

为了完成这个示例，用如下方式编写的名为`GetPetName()`的`public`方法更新生成的`SportsCar`类：

```csharp
public class SportsCar : Car
{
    public string GetPetName()
    {
        PetName = "red";
        return PetName;
    }
}
```

正如您所期望的，设计器显示了添加到`SportsCar`类的方法。

至此，您对 Visual Studio 的初步了解就结束了。现在让我们来看看 Visual Studio 家族的最新成员——Visual Studio Code。

## 使用 Visual Studio Code 构建.NET Core 应用程序

微软的另一款流行的 IDE 是 Visual Studio Code（VS Code）。Visual Studio Code 是微软家族中相对较新的成员；它是免费、开源且跨平台的，并且在.NET 生态系统内外都获得了开发者的广泛采用。Visual Studio Code 的重点（顾名思义）是您应用程序的代码。虽然它没有 Visual Studio 中包含的许多内置功能，但它非常快速，并且可以通过扩展添加额外的功能（如不同的语言支持）。这使您可以拥有一个针对您的工作流程进行定制的快速 IDE。本书中的许多示例都是使用 Visual Studio Code 构建和测试的。您可以在此处下载：

`https://code.visualstudio.com/download`

安装 VS Code 后，您需要添加在此处找到的 C#扩展：

`https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp`

■ **注意** Visual Studio Code 用于开发基于多种语言的不同类型的应用程序。有用于 Angular、Vue、PHP、Java 以及许多其他语言的扩展。

###### 试用 Visual Studio Code

让我们通过构建与 Visual Studio 示例中相同的.NET 6 控制台应用程序来快速了解一下 Visual Studio Code。

###### 创建解决方案和项目

当您启动 Visual Studio Code 时，您会看到一个空白界面。创建解决方案和项目必须通过.NET 6 命令行界面（也称为 CLI）来完成。首先，通过选择`File ➤ Open Folder`用 Visual Studio Code 打开一个文件夹，并通过资源管理器窗口导航到您希望解决方案和项目所在的位置。接下来，通过选择`Terminal ➤ New Terminal`或按`Ctrl+``打开一个终端窗口。

在终端窗口中，输入以下命令来创建一个空的.NET 5 解决方案文件：

```bash
dotnet new sln -n SimpleCSharpConsoleApp -o .\VisualStudioCode
```

这将在当前目录的子目录`VisualStudioCode`中创建一个名为（`-n`）`SimpleCSharpConsoleApp`的新解决方案文件。当将 Visual Studio Code 用于单项目应用程序时，无需创建解决方案文件。Visual Studio 是以解决方案为中心的；Visual Studio Code 是以代码为中心的。我们在这里创建解决方案文件是为了复制 Visual Studio 示例中的过程。

■ **注意** 这些示例使用 Windows 目录分隔符。请根据您的操作系统调整分隔符。

接下来，在相同名称的子目录（`-o`）中创建一个名为（`-n`）`SimpleCSharpConsoleApp`的新 C# 9/.NET 6（`-f net6.0`）控制台应用程序（请注意，此命令必须全部在一行上）：

```bash
dotnet new console -lang c# -n SimpleCSharpConsoleApp -o .\VisualStudioCode\SimpleCSharpConsoleApp -f net6.0
```

最后，使用以下命令将新创建的项目添加到解决方案中：

```bash
dotnet sln .\VisualStudioCode\SimpleCSharpConsoleApp.sln add .\VisualStudioCode\SimpleCSharpConsoleApp
```

■ **注意** 这只是 CLI 功能的一小部分示例。要了解 CLI 能做的所有事情，请输入`dotnet -h`。

###### 探索 Visual Studio Code 工作区



####### Visual Studio Code 工作区概览

如图 2-14 所示，Visual Studio Code 工作区以代码为核心，同时提供了大量辅助功能来提升你的工作效率。资源管理器（1）是一个集成的文件浏览器，图中已选中该功能。源代码管理（2）集成了 Git。调试图标（3）用于启动相应的调试器（前提是已安装正确的扩展）。再往下是扩展管理器（4）。扩展管理器具有上下文感知能力，会根据打开的目录及子目录中的代码类型提供建议。

![](img/index-107_1.jpg)

**图 2-14.** *Visual Studio Code 工作区*

代码编辑器（5）功能完备，支持代码着色和 IntelliSense 智能提示。代码地图（6）显示整个代码文件的映射，而“问题/输出/调试控制台/终端”窗口（7）则接收调试会话的输出并接受用户输入。

###### 还原包、生成和运行程序

.NET 6 CLI 具备创建和生成解决方案与项目、添加和还原 NuGet 包以及运行应用程序所需的所有功能。要还原解决方案和项目所需的所有 NuGet 包，请在终端窗口（或 VS Code 外部的命令窗口）中输入以下命令，并确保在包含解决方案文件的同一目录中运行该命令：

```
dotnet restore
```

> **注意：** 使用 `dotnet build` 也会还原所有 NuGet 包。

要还原并生成解决方案中的所有项目，请在终端/命令窗口中执行以下命令（同样，确保在包含解决方案文件的同一目录中执行该命令）：

```
dotnet build
```

![](img/index-108_1.jpg)

> **注意：** 当在包含解决方案文件的目录中执行 `dotnet restore` 和 `dotnet build` 时，解决方案中的所有项目都会受到影响。这些命令也可以通过直接在 C# 项目文件（`*.csproj`）所在的目录中运行，来针对单个项目执行。

要在不调试的情况下运行项目，请在项目文件（`SimpleCSharpConsoleApp.csproj`）所在的目录中执行以下 .NET CLI 命令：

```
dotnet run
```

###### 调试项目

设置断点后，若要调试程序，请单击“调试”图标（图 2-14 中的 2），然后单击“运行和调试”（图 2-15）。

**图 2-15.** *在 Visual Studio Code 中运行和调试*

###### 查找 .NET Core 和 C# 文档

C# 和 .NET Core 的文档都非常出色，可读性强，并且包含大量有用信息。鉴于预定义的 .NET 类型数量庞大（数以千计），你必须愿意撸起袖子深入钻研提供的文档。你可以在此处查看所有 Microsoft 文档：

[`docs.microsoft.com/en-us/dotnet/csharp/`](https://docs.microsoft.com/en-us/dotnet/csharp/)

在本书前半部分，你最常使用的领域是 C# 文档和 .NET Core 文档，它们位于以下位置：

[`docs.microsoft.com/en-us/dotnet/csharp/`](https://docs.microsoft.com/en-us/dotnet/csharp/)
[`docs.microsoft.com/en-us/dotnet/core/`](https://docs.microsoft.com/en-us/dotnet/core/)

#### 总结

本章的重点是为你提供相关信息，以便使用 .NET 6 SDK 和运行时设置开发环境，并带你了解 Visual Studio 2022 Community Edition 和 Visual Studio Code。如果你对构建跨平台的 .NET Core 应用程序感兴趣，你有很多选择。Visual Studio（仅限 Windows）、Visual Studio for Mac（仅限 Mac）和 Visual Studio Code（跨平台）均由 Microsoft 提供。构建 WPF 或 WinForms 应用程序仍然需要在 Windows 机器上使用 Visual Studio。

---

#### 第 3 章：核心 C# 编程结构，第 1 部分

本章通过介绍一系列短小精悍、独立的主题，正式开始你对 C# 编程语言的系统学习。在探索 .NET Core 框架时，你必须熟练掌握这些主题。首先要理解的是如何构建程序的*应用程序对象*，并检查可执行程序入口点的组成：`Main()` 方法以及 C# 9.0 的新特性——顶级语句。接下来，你将研究基本的 C# 数据类型（及其在 `System` 命名空间中的等效类型），包括对 `System.String` 和 `System.Text.StringBuilder` 类的检查。

在了解了基本的 .NET Core 数据类型细节之后，你将学习多种数据类型转换技术，包括收缩转换、扩展转换以及 `checked` 和 `unchecked` 关键字的使用。

本章还将探讨 C# `var` 关键字的作用，它允许你*隐式地*定义局部变量。正如你将在本书后面看到的，在使用 LINQ 技术集时，隐式类型非常有用，有时甚至是强制性的。本章最后将快速介绍 C# 关键字和运算符，它们允许你使用各种循环和决策结构来控制应用程序的流程。

##### 剖析一个简单的 C# 程序（C# 10 更新）

C# 要求所有程序逻辑都必须包含在类型定义中（回顾第 [1](https://doi.org/10.1007/978-1-4842-7869-7_1) 章，*类型*是一个通用术语，指代 {类、接口、结构、枚举、委托} 集合中的成员）。与许多其他语言不同，在 C# 中不能创建全局函数或全局数据点。相反，所有数据成员和所有方法都必须包含在类型定义中。为了开始学习，创建一个名为 `Chapter3_AllProject.sln` 的新空解决方案，其中包含一个名为 `SimpleCSharpApp` 的 C# 控制台应用程序。

在 Visual Studio 中，在“创建新项目”屏幕上选择“空白解决方案”模板。当解决方案打开后，在解决方案资源管理器中右键单击解决方案，然后选择“添加”➤“新建项目”。从模板中选择“C# 控制台应用”，将其命名为 **SimpleCSharpApp**，然后单击“下一步”。选择 .NET 6.0 作为框架，然后单击“创建”。

要从命令行（或 Visual Studio Code 终端窗口）创建解决方案和控制台应用程序，并将该控制台应用程序添加到解决方案中，请执行以下命令：

```
dotnet new sln -n Chapter3_AllProjects
dotnet new console -lang c# -n SimpleCSharpApp -o .\SimpleCSharpApp -f net6.0
dotnet sln .\Chapter3_AllProjects.sln add .\SimpleCSharpApp
```

© Andrew Troelsen, Phil Japikse 2022
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_3`](https://doi.org/10.1007/978-1-4842-7869-7_3#DOI)

在创建的项目中，你会看到一个文件（名为 `Program.cs`），其中包含一行代码。

```
Console.WriteLine("Hello, World!");
```

如果你是 C# 新手，这行代码看起来相当简单。它将消息 "Hello, World!" 写入标准控制台输出窗口。在 C# 10 之前，要达到同样的效果需要更多的代码。在 C# 10 之前的版本中创建相同的程序时，你需要编写以下代码：

```
using System;

namespace SimpleCSharpApp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

`Console` 类包含在 `System` 命名空间中，借助 .NET 6/C# 10 提供的隐式全局命名空间，不再需要 `using System;` 语句。下一行创建了一个自定义命名空间（将在第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章介绍）来包装 `Program` 类。由于 C# 9 引入的顶级语句功能（稍后介绍），命名空间和 `Program` 类都可以移除。这就回到了我们最初的那一行代码，用于将消息写入控制台。



##### 排版后的内容

目前，为了涵盖 C# 应用程序入口点的一些重要变体，我们将使用较旧（更冗长）的代码风格，而不是精简的 C# 10 版本。鉴于此，请用以下代码语句更新 `Program` 类的 `Main()` 方法：

```
class Program
{
    static void Main(string[] args)
    {
        // 向用户显示一条简单消息。
        Console.WriteLine("***** 我的第一个 C# 应用 *****");
        Console.WriteLine("Hello World!");
        Console.WriteLine();

        // 在关闭前等待按下 Enter 键。
        Console.ReadLine();
    }
}
```

第 3 章 ■ 核心 C# 编程结构，第 1 部分

**注意** C# 是一种区分大小写的编程语言。因此，`Main` 与 `main` 不同，`Readline` 与 `ReadLine` 也不同。请注意，所有 C# 关键字都是小写的（例如 `public`、`lock`、`class`、`dynamic`），而命名空间、类型和成员名称（按惯例）以大写字母开头，并且任何嵌入单词的首字母也大写（例如 `Console.WriteLine`、`System.Windows.MessageBox`、`System.Data.SqlClient`）。作为经验法则，每当你收到关于“未定义符号”的编译器错误时，务必首先检查拼写和大小写！

前面的代码包含一个类类型的定义，该类支持一个名为 `Main()` 的单一方法。默认情况下，不使用顶级语句的 C# 项目模板将包含 `Main()` 方法的类命名为 `Program`；不过，你也可以根据需要自由更改此名称。在 C# 9.0 之前，每个可执行的 C# 应用程序（控制台程序、Windows 桌面程序或 Windows 服务）都必须包含一个定义了 `Main()` 方法的类，该方法用于标识应用程序的入口点。

正式来说，定义 `Main()` 方法的类被称为*应用程序对象*。单个可执行应用程序可以有多个应用程序对象（这在执行单元测试时可能很有用），但此时编译器必须知道哪个 `Main()` 方法应作为入口点。这可以通过项目文件中的 `<StartupObject>` 元素，或通过 Visual Studio 项目属性窗口“应用程序”选项卡上的“启动对象”下拉列表框来完成。

请注意，`Main()` 的签名带有 `static` 关键字，这将在第 [5](https://doi.org/10.1007/978-1-4842-7869-7_5) 章中详细讨论。目前，只需理解 `static` 成员的作用域是类级别（而非对象级别），因此无需先创建新的类实例即可调用它们。

除了 `static` 关键字之外，这个 `Main()` 方法还有一个参数，恰好是一个字符串数组（`string[] args`）。虽然你现在没有处理这个数组，但该参数可以包含任意数量的传入命令行参数（稍后你将看到如何访问它们）。最后，这个 `Main()` 方法被设置为 `void` 返回值，这意味着在退出方法作用域之前，你不需要使用 `return` 关键字显式定义返回值。

`Program` 类的逻辑位于 `Main()` 方法中。在这里，你使用了 `Console` 类，该类定义在 `System` 命名空间中。在其成员集合中，有静态方法 `WriteLine()`，正如你可能猜测的那样，它会将文本字符串和回车符发送到标准输出。你还调用了 `Console.ReadLine()`，以确保 Visual Studio IDE 启动的命令提示符保持可见。当使用 Visual Studio（在调试或发布模式下）运行 .NET Core 控制台应用时，控制台窗口默认保持可见。可以通过启用“工具”➤“选项”➤“调试”下的“调试停止时自动关闭控制台”设置来更改此行为。`Console.ReadLine()` 方法的作用是，如果程序是通过在 Windows 资源管理器中双击生成的 `*.exe` 文件来执行的，则保持窗口打开。稍后你将了解更多关于 `System.Console` 类的知识。



##### 使用 `Main()` 方法的变体（更新于 7.1 版本）

默认情况下，.NET 控制台项目模板会生成一个 `Main()` 方法，该方法具有 `void` 返回值，并将 `string` 类型数组作为唯一输入参数。然而，这并不是 `Main()` 的唯一可能形式。

允许使用以下任意签名来构造应用程序的入口点（假设它包含在 C# 类或结构定义中）：

```
// int 返回类型，字符串数组作为参数。
static int Main(string[] args)
{
    // 退出前必须返回一个值！
    return 0;
}
```

```
// 无返回类型，无参数。
static void Main()
{
}
```

```
// int 返回类型，无参数。
static int Main()
{
    // 退出前必须返回一个值！
    return 0;
}
```

随着 C# 7.1 的发布，`Main()` 方法可以是异步的。异步编程将在第 15 章中介绍，但现在先了解还有四种额外的签名。

```
static Task Main()
static Task<int> Main()
static Task Main(string[])
static Task<int> Main(string[])
```

**注意：** `Main()` 方法也可以定义为 `public` 而非 `private`。请注意，如果你未提供特定的访问修饰符，则默认为 `private`。访问修饰符将在第 5 章中详细介绍。

显然，你选择如何构造 `Main()` 将基于三个问题。首先，当 `Main()` 执行完毕且程序终止时，你是否想向系统返回一个值？如果是，你需要返回 `int` 数据类型而不是 `void`。其次，你是否需要处理任何用户提供的命令行参数？如果是，它们将存储在字符串数组中。最后，你是否需要从 `Main()` 方法中调用异步代码？在介绍顶级语句之后，我们将更详细地研究前两个选项。异步选项将在第 15 章中介绍。

##### 使用顶级语句（新增于 9.0 版本）

虽然在 C# 9.0 之前，所有 C# .NET Core 应用程序都必须有一个 `Main()` 方法，但 C# 9.0 引入了顶级语句，从而消除了围绕 C# 应用程序入口点的大部分繁琐结构。类（`Program`）和 `Main()` 方法都可以移除。要查看实际效果，请将 `Program.cs` 类更新为以下内容：

```
// 向用户显示一条简单消息。
Console.WriteLine("***** 我的第一个 C# 应用程序 *****");
Console.WriteLine("Hello World!");
Console.WriteLine();

// 等待按下 Enter 键后再关闭。
Console.ReadLine();
```

你会看到，当你运行程序时，会得到相同的结果！关于使用顶级语句有一些规则：

- 应用程序中只能有一个文件可以使用顶级语句。
- 使用顶级语句时，程序不能有已声明的入口点。
- 顶级语句不能包含在命名空间中。
- 顶级语句仍然可以访问 `args` 字符串数组。
- 顶级语句通过使用 `return` 返回应用程序代码（请参阅下一节）。
- 原本会在 `Program` 类中声明的函数将成为顶级语句的局部函数。（局部函数将在第 4 章中介绍。）
- 顶级语句会编译成一个名为 `Program` 的类，从而允许添加一个分部 `Program` 类来包含常规方法。分部类将在第 5 章中介绍。
- 可以在所有顶级语句之后声明其他类型。在顶级语句结束之前声明的任何类型都会导致编译错误。

在幕后，编译器会填补空白。检查更新后代码生成的 IL，你会看到应用程序入口点的以下 TypeDef：

```
// TypeDef #1 (02000002)
// -------------------------------------------------------
```



// TypDefName: `<Program>$` (02000002)

// Flags : [NotPublic] [AutoLayout] [Class] [Abstract] [Sealed] [AnsiClass] [BeforeFieldInit] (00100180)

// Extends : 0100000D [TypeRef] System.Object

// Method #1 (06000001) [ENTRYPOINT]

// -------------------------------------------------------

// MethodName: `<Main>$` (06000001)

将此与第 [1](https://doi.org/10.1007/978-1-4842-7869-7_1) 章中入口点的 TypeDef 进行比较：

// TypeDef #1 (02000002)

// -------------------------------------------------------

// TypDefName: `CalculatorExamples.Program` (02000002)

// Flags : [NotPublic] [AutoLayout] [Class] [AnsiClass] [BeforeFieldInit] (00100000)

// Extends : 0100000C [TypeRef] System.Object

// Method #1 (06000001) [ENTRYPOINT]

// -------------------------------------------------------

// MethodName: `Main` (06000001)

请注意，对于第 [1](https://doi.org/10.1007/978-1-4842-7869-7_1) 章的示例，`TypDefName` 值显示为命名空间（`CalculatorExamples`）加上类名（`Program`），而 `MethodName` 值为 `Main`。在使用顶级语句的更新示例中，编译器已将 `TypDefName` 的值填充为 `<Program>$`，并将方法名填充为 `<Main>$`。

###### 第 3 章 ■ C# 核心编程结构，第 1 部分

####### 指定应用程序错误代码（更新至 9.0）

虽然你的大多数 `Main()` 方法（或顶级语句）会返回 `void` 作为返回值，但返回 `int`（或 `Task<int>`）的能力使 C# 与其他基于 C 的语言保持一致。按照惯例，返回值 `0` 表示程序已成功终止，而其他值（例如 `-1`）则表示错误状态（请注意，即使你构建了一个原型为返回 `void` 的 `Main()` 方法，也会自动返回值 `0`）。

当使用顶级语句（因此没有 `Main()` 方法）时，如果执行的代码返回一个整数，则该整数就是返回码。如果没有显式返回任何内容，它仍然会返回 `0`，就像显式使用 `Main()` 方法一样。

在 Windows 操作系统上，应用程序的返回值存储在一个名为 `%ERRORLEVEL%` 的系统环境变量中。如果你要创建一个以编程方式启动另一个可执行文件的应用程序（第 [18](https://doi.org/10.1007/978-1-4842-7869-7_18) 章将讨论此主题），则可以使用所启动进程的 `ExitCode` 属性获取 `%ERRORLEVEL%` 的值。

鉴于应用程序的返回值是在应用程序终止时传递给系统的，因此应用程序显然无法在运行时获取并显示其最终错误代码。然而，为了说明如何在程序终止时查看此错误级别，请首先更新顶级语句，如下所示：

```
// 注意我们显式返回一个 int，而不是 void。
// 显示一条消息并等待按下 Enter 键。
Console.WriteLine("***** 我的第一个 C# 应用 *****");
Console.WriteLine("Hello World!");
Console.WriteLine();
Console.ReadLine();

// 返回一个任意的错误代码。
return -1;
```

如果程序仍使用 `Main()` 方法作为入口点，请将方法签名改为返回 `int` 而不是 `void`，如下所示：

```
static int Main()
{
    ...
}
```

现在，让我们借助批处理文件来捕获程序的返回值。使用 Windows 资源管理器，导航到包含项目文件的文件夹（例如 `C:\SimpleCSharpApp`），并向该文件夹添加一个新的文本文件（命名为 `SimpleCSharpApp.cmd`）。将文件夹的内容更新为以下内容（如果你以前没有编写过 `*.cmd` 文件，不必担心细节）：

```
@echo off
rem 用于 SimpleCSharpApp.exe 的批处理文件
rem 用于捕获应用的返回值。

dotnet run

@if "%ERRORLEVEL%" == "0" goto success

:fail
echo 此应用程序已失败！
echo 返回值 = %ERRORLEVEL%
goto end

:success
echo 此应用程序已成功！
echo 返回值 = %ERRORLEVEL%
goto end

:end
echo 全部完成。
```



##### 排版后的文档

此时，打开命令提示符（或使用 Visual Studio Code 终端），导航到包含新 `*.cmd` 文件的文件夹。输入文件名并按回车键执行该文件。如果你的顶级语句（或 `Main()` 方法）返回 `-1`，你应该会看到如下输出。如果顶级语句（或 `Main()` 方法）返回 `0`，你将在控制台看到消息“此应用程序已成功！”。

```
***** My First C# App *****
Hello World!
This application has failed!
Return value = -1
All Done.
```

上述 `*.cmd` 文件对应的 PowerShell 版本如下：

```
dotnet run
if ($LastExitCode -eq 0) {
    Write-Host "This application has succeeded!"
} else {
    Write-Host "This application has failed!"
}
Write-Host "All Done."
```

要运行此脚本，请在 Visual Studio Code 终端中输入 `PowerShell`，然后输入以下命令执行脚本：

```
.\SimpleCSharpApp.ps1
```

你将在终端窗口中看到以下内容：

```
***** My First C# App *****
Hello World!
This application has failed!
All Done.
```

**注意：** 如果在运行 PowerShell 脚本时收到安全策略错误，可以通过在 PowerShell 中执行以下命令来设置策略，允许运行未签名的本地脚本：

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

你的 C# 应用程序中绝大多数（如果不是全部）都会使用 `void` 作为 `Main()` 的返回值，正如你所记得的，这隐式返回错误代码零。为此，本书中使用的 `Main()` 方法（当前示例之后）将返回 `void`。

###### 处理命令行参数（更新至 9.0）

现在你已经更好地理解了 `Main()` 方法或顶级语句的返回值，让我们来检查传入的字符串数组数据。假设你现在想要更新应用程序以处理任何可能的命令行参数。一种方法是使用 C# 的 `for` 循环。（请注意，C# 的迭代结构将在本章末尾附近详细讨论。）

```
// 显示一条消息并等待按下回车键。
Console.WriteLine("***** My First C# App *****");
Console.WriteLine("Hello World!");
Console.WriteLine();

// 处理任何传入的参数。
for (int i = 0; i < args.Length; i++)
{
    Console.WriteLine("Arg: {0}", args[i]);
}

Console.ReadLine();

// 返回一个任意的错误代码。
return 0;
```

**注意：** 此示例使用了顶级语句，并未使用 `Main()` 方法。稍后将介绍如何更新 `Main()` 方法以接受 `args` 参数。

再次检查使用顶级语句的程序生成的 IL，请注意 `<Main>$` 方法接受一个名为 `args` 的字符串数组，如下所示（为节省空间已做缩写）：

```
.class private abstract auto ansi sealed beforefieldinit '<Program>$'
    extends [System.Runtime]System.Object
{
    .custom instance void [System.Runtime]System.Runtime.CompilerServices.
        CompilerGeneratedAttribute::.ctor() =
        ( 01 00 00 00 )

    .method private hidebysig static
        int32 '<Main>$'(string[] args) cil managed
    {
        .entrypoint
        ...
    } // end of method '<Program>$'::'<Main>$'
} // end of class '<Program>$'
```

如果程序仍然使用 `Main()` 方法作为入口点，请确保方法签名接受一个名为 `args` 的字符串数组，如下所示：

```
static int Main(string[] args)
{
    ...
}
```

在这里，你使用 `System.Array` 的 `Length` 属性来检查字符串数组是否包含一定数量的项。正如你将在第 4 章中看到的，所有 C# 数组实际上都是 `System.Array` 类的别名，因此共享一组公共成员。当你遍历数组中的每个项时，其值会打印到控制台窗口。在命令行提供参数同样简单，如下所示：

```
C:\SimpleCSharpApp>dotnet run /arg1 -arg2
***** My First C# App *****
Hello World!
Arg: /arg1
Arg: -arg2
```



作为标准 `for` 循环的替代方案，你可以使用 C# 的 `foreach` 关键字来遍历传入的字符串数组。以下是一个示例用法（不过，你将在本章后续内容中详细了解循环结构的具体细节）：

```
// 注意：使用 "foreach" 时无需检查数组大小。
// 使用 foreach 处理任何传入的参数。
foreach(string arg in args)
{
    Console.WriteLine("参数: {0}", arg);
}
Console.ReadLine();
return 0;
```

最后，你还可以通过 `System.Environment` 类型的静态 `GetCommandLineArgs()` 方法来访问命令行参数。该方法的返回值是一个字符串数组。数组的第一个元素包含应用程序本身的名称，而其余元素则包含各个命令行参数。

```
// 使用 System.Environment 获取参数。
string[] theArgs = Environment.GetCommandLineArgs();
foreach(string arg in theArgs)
{
    Console.WriteLine("参数: {0}", arg);
}
Console.ReadLine();
return 0;
```

![](img/index-119_1.jpg)

**注意：** `GetCommandLineArgs` 方法并非通过 `Main()` 方法接收应用程序的参数，也不依赖于 `string[] args` 参数。

当然，你需要自行决定程序将响应哪些命令行参数（如果有的话），以及这些参数的格式要求（例如使用 `-` 或 `/` 前缀）。在这里，我只是简单传入了一系列直接打印到命令提示符的选项。不过，假设你正在开发一款新视频游戏，并编写程序来处理名为 `-godmode` 的选项。如果用户启动应用程序时使用了该标志，你就知道实际上他*是个作弊者*，并可以采取相应的措施。

###### 使用 Visual Studio 2022 指定命令行参数

在实际应用中，最终用户可以在启动程序时选择提供命令行参数。然而，在开发周期中，你可能希望为测试目的指定可能的命令行标志。要在 Visual Studio 中实现这一点，请在解决方案资源管理器中右键单击项目名称，选择“属性”，然后导航到左侧的“调试”选项卡。在那里，打开新的“启动配置文件 UI”，使用“命令行参数”文本框指定值（见图 3-1），然后保存更改。

***图 3-1.** 在 Visual Studio 中设置应用程序参数*

设置好这些命令行参数后，当你在 Visual Studio IDE 中调试或运行应用程序时，它们将自动传递给 `Main()` 方法。

###### `System.Environment` 类的其他成员（更新至 10.0 版本）

除了 `GetCommandLineArgs()` 方法之外，`Environment` 类还公开了许多极其有用的方法。具体来说，该类允许你通过各种静态成员获取有关当前托管 .NET 6 应用程序的操作系统的详细信息。为了说明 `System.Environment` 的实用性，请更新你的代码，调用一个名为 `ShowEnvironmentDetails()` 的本地方法。

```
// 顶级语句中的本地方法。
ShowEnvironmentDetails();
Console.ReadLine();
return -1;
```

在顶级语句之后实现此方法，以调用 `Environment` 类型的各种成员：

```
static void ShowEnvironmentDetails()
{
    // 打印此计算机上的驱动器，
    // 以及其他有趣的详细信息。
    foreach (string drive in Environment.GetLogicalDrives())
    {
        Console.WriteLine("驱动器: {0}", drive);
    }
    Console.WriteLine("操作系统: {0}", Environment.OSVersion);
    Console.WriteLine("处理器数量: {0}",
        Environment.ProcessorCount);
    Console.WriteLine(".NET Core 版本: {0}",
        Environment.Version);
}
```

以下输出展示了调用此方法的一个可能测试结果：

```
***** 我的第一个 C# 应用程序 *****
Hello World!
驱动器: C:\
操作系统: Microsoft Windows NT 10.0.19042.0
处理器数量: 16
.NET Core 版本: 6.0.0
```



####### 环境类型

`Environment` 类型定义了除前例所示成员之外的其他成员。表 3-1 记录了一些其他值得关注的属性；不过，请务必查阅在线文档以获取完整详情。

**第 3 章 ■ C# 核心编程结构，第一部分**

***表 3-1.** `System.Environment` 的精选属性*

| **属性** | **含义** |
| --- | --- |
| `ExitCode` | 获取或设置应用程序的退出代码 |
| `Is64BitOperatingSystem` | 返回一个 `bool` 值，表示主机是否运行 64 位操作系统 |
| `MachineName` | 获取当前计算机的名称 |
| `NewLine` | 获取当前环境的新行符号 |
| `ProcessId`（10.0 中新增） | 获取当前进程的唯一标识符 |
| `ProcessPath`（10.0 中新增） | 返回启动当前正在执行进程的可执行文件的路径；当路径不可用时返回 `null` |
| `SystemDirectory` | 返回系统目录的完整路径 |
| `UserName` | 返回启动此应用程序的用户名称 |
| `Version` | 返回一个 `Version` 对象，表示 .NET Core 平台的版本 |

##### 使用 `System.Console` 类

本书最初几章中创建的所有示例应用程序几乎都广泛使用了 `System.Console` 类。虽然控制台用户界面 (CUI) 可能不如图形用户界面 (GUI) 或 Web 应用程序那样吸引人，但将早期示例限制在控制台程序中，可以让您专注于 C# 语法和 .NET 6 平台的核心方面，而无需处理构建桌面 GUI 或网站的复杂性。

> **注意：** 现在，.NET 6 提供的全局 using 语句隐式提供了对 `Console` 类的访问，无需再添加 C#/.NET 先前版本中所需的 `using System;` 语句。

顾名思义，`Console` 类封装了基于控制台的应用程序的输入、输出和错误流操作。表 3-2 列出了一些（但绝非全部）值得关注的成员。如您所见，`Console` 类确实提供了一些可以为简单的命令行应用程序增添趣味的成员，例如更改背景和前景颜色以及发出蜂鸣声（具有多种频率！）的功能。

**第 3 章 ■ C# 核心编程结构，第一部分**

***表 3-2.** `System.Console` 的精选成员*

| **成员** | **含义** |
| --- | --- |
| `Beep()` | 此方法强制控制台发出指定频率和持续时间的蜂鸣声。 |
| `BackgroundColor` | 这些属性设置当前输出的背景/前景颜色。它们可以被分配 `ConsoleColor` 枚举中的任何成员。 |
| `ForegroundColor` | |
| `BufferHeight` | 这些属性控制控制台缓冲区区域的高度/宽度。 |
| `BufferWidth` | |
| `Title` | 此属性获取或设置当前控制台的标题。 |
| `WindowHeight` | 这些属性控制控制台相对于已建立缓冲区的尺寸。 |
| `WindowWidth` | |
| `WindowTop` | |
| `WindowLeft` | |
| `Clear()` | 此方法清除已建立的缓冲区和控制台显示区域。 |

###### 使用 `Console` 类执行基本输入和输出 (I/O)

除了表 3-2 中的成员之外，`Console` 类型还定义了一组用于捕获输入和输出的方法，所有这些方法都是静态的，因此通过将类名 (`Console`) 作为方法名称的前缀来调用。如您所见，`WriteLine()` 将文本字符串（包括回车符）输出到输出流。`Write()` 方法将文本输出到输出流，但不带回车符。`ReadLine()` 允许您从输入流接收信息，直到按下 Enter 键，而 `Read()` 用于从输入流捕获单个字符。

为了演示使用 `Console` 类进行简单的 I/O 操作，请创建一个名为 `BasicConsoleIO` 的新控制台应用程序项目，并使用以下 CLI 命令将其添加到您的解决方案中：

```
dotnet new console -lang c# -n BasicConsoleIO -o .\BasicConsoleIO -f net6.0
```



```bash
dotnet sln .\Chapter3_AllProjects.sln add .\BasicConsoleIO
```

将`Program.cs`中的代码替换为以下内容：

```csharp
Console.WriteLine("***** Basic Console I/O *****");

GetUserData();

Console.ReadLine();

static void GetUserData()
{

}
```

## 第 3 章 ■ 核心 C#编程结构（第一部分）

■ **注意** Visual Studio 和 Visual Studio Code 都支持许多“代码片段”，激活后会自动插入代码。`cw`代码片段在本书前几章中非常有用，因为它会自动扩展为`Console.WriteLine()`！要亲自测试，请在代码中某处输入`cw`并按 Tab 键。注意：在 Visual Studio Code 中，按一次 Tab 键；在 Visual Studio 中，必须按两次 Tab 键。

使用顶层语句后的逻辑实现此方法，提示用户输入一些信息并将每个条目回显到标准输出流。例如，您可以询问用户的姓名和年龄（为简单起见，年龄将作为文本值处理，而非预期的数值），如下所示：

```csharp
static void GetUserData()
{
    // 获取姓名和年龄。
    Console.Write("Please enter your name: ");
    string userName = Console.ReadLine();
    Console.Write("Please enter your age: ");
    string userAge = Console.ReadLine();

    // 更改回显颜色，仅供娱乐。
    ConsoleColor prevColor = Console.ForegroundColor;
    Console.ForegroundColor = ConsoleColor.Yellow;

    // 回显到控制台。
    Console.WriteLine("Hello {0}! You are {1} years old.",
        userName, userAge);

    // 恢复之前的颜色。
    Console.ForegroundColor = prevColor;
}
```

毫不意外，当您运行此应用程序时，输入的数据会打印到控制台（并且使用了自定义颜色！）。

####### 格式化控制台输出

在前几章中，您可能已经注意到各种字符串字面量中嵌入了诸如`{0}`和`{1}`之类的标记。.NET 6 平台支持一种字符串格式化风格，与 C 语言的`printf()`语句略有相似。简而言之，当您定义一个包含运行时值未知的数据段的字符串字面量时，可以使用这种花括号语法在字符串字面量中指定占位符。在运行时，传递给`Console.WriteLine()`的值会替换每个占位符。

`WriteLine()`的第一个参数表示一个字符串字面量，其中包含由`{0}`、`{1}`、`{2}`等指定的可选占位符。请注意，花括号占位符的第一个序号始终从 0 开始。`WriteLine()`的其余参数只是要插入到相应占位符中的值。

## 第 3 章 ■ 核心 C#编程结构（第一部分）

■ **注意** 如果您有比填充参数更多的唯一编号花括号占位符，则会在运行时收到格式异常。但是，如果填充参数多于占位符，则未使用的填充参数将被忽略。

允许在给定字符串中重复使用某个占位符。例如，如果您是披头士乐队的粉丝，并希望构建字符串`"9, Number 9, Number 9"`，可以这样编写：

```csharp
// John says...
Console.WriteLine("{0}, Number {0}, Number {0}", 9);
```

另外，请注意，可以将每个占位符放置在字符串字面量中的任何位置，并且不必遵循递增顺序。例如，考虑以下代码片段：

```csharp
// 输出：20, 10, 30
Console.WriteLine("{1}, {0}, {2}", 10, 20, 30);
```

字符串也可以使用字符串插值进行格式化，这将在本章后面介绍。

####### 格式化数值数据

如果您需要对数值数据进行更精细的格式化，每个占位符可以包含各种格式字符。表 3-3 显示了最常见的格式化选项。

***表 3-3.** .NET Core 数值格式字符*

| **字符串格式字符** | **含义** |
| --- | --- |
| `C` 或 `c` | 用于格式化货币。默认情况下，该标志会添加本地文化符号前缀（美式英语为美元符号`$`）。 |
| `D` 或 `d` | |



`C`或`c`  
用于格式化十进制数字。此标志还可指定用于填充数值的最小位数。

`E`或`e`  
用于指数表示法。大小写控制指数常量是大写（`E`）还是小写（`e`）。

`F`或`f`  
用于定点格式。此标志还可指定用于填充数值的最小位数。

`G`或`g`  
代表*通用*格式。此字符可用于将数字格式化为定点或指数格式。

`N`或`n`  
用于基本数字格式（带逗号）。

`X`或`x`  
用于十六进制格式。如果使用大写`X`，十六进制格式也将包含大写字符。

第 3 章 ■ 核心 C#编程结构，第 1 部分

这些格式字符通过冒号标记（例如，`{0:C}`、`{1:d}`、`{2:X}`）附加到给定的占位符值。为了说明这一点，更新顶级语句以调用一个名为`FormatNumericalData()`的新辅助函数。在`Program.cs`文件中实现此方法，以多种方式格式化一个固定的数值。

```csharp
// Now make use of some format tags.
static void FormatNumericalData()
{
    Console.WriteLine("The value 99999 in various formats:");
    Console.WriteLine("c format: {0:c}", 99999);
    Console.WriteLine("d9 format: {0:d9}", 99999);
    Console.WriteLine("f3 format: {0:f3}", 99999);
    Console.WriteLine("n format: {0:n}", 99999);
    // Notice that upper- or lowercasing for hex
    // determines if letters are upper- or lowercase.
    Console.WriteLine("E format: {0:E}", 99999);
    Console.WriteLine("e format: {0:e}", 99999);
    Console.WriteLine("X format: {0:X}", 99999);
    Console.WriteLine("x format: {0:x}", 99999);
}
```

以下输出显示了调用`FormatNumericalData()`方法的结果：

```
The value 99999 in various formats:
c format: $99,999.00
d9 format: 000099999
f3 format: 99999.000
n format: 99,999.00
E format: 9.999900E+004
e format: 9.999900e+004
X format: 1869F
x format: 1869f
```

在本书中，你将在需要时看到其他格式化示例；但是，如果你有兴趣进一步研究字符串格式化，请查阅.NET Core 文档中的“格式化类型”主题。

**在控制台应用程序之外格式化数值数据**

最后一点，请注意字符串格式字符的使用并不仅限于控制台程序。在调用静态方法`string.Format()`时也可以使用相同的格式化语法。当你需要在运行时为任何应用程序类型（例如，桌面 GUI 应用、ASP.NET Web 应用等）组合文本数据时，这会很有帮助。

`string.Format()`方法返回一个新的字符串对象，该对象根据提供的标志进行格式化。以下代码将一个字符串格式化为十六进制：

```csharp
// Using string.Format() to format a string literal.
string userMessage = string.Format("100000 in hex is {0:x}", 100000);
```

第 3 章 ■ 核心 C#编程结构，第 1 部分

**使用系统数据类型及对应的 C#关键字**

与任何编程语言一样，C#为基础数据类型定义了关键字，这些关键字用于表示局部变量、类数据成员变量、方法返回值以及参数。然而，与其他编程语言不同，这些关键字不仅仅是编译器识别的简单标记。实际上，C#数据类型关键字是`System`命名空间中完整类型的简写表示法。表 3-4 列出了每个系统数据类型、其范围、对应的 C#关键字以及该类型是否符合公共语言规范（CLS）。所有系统类型都在`System`命名空间中，为便于阅读，表中省略了该命名空间。

***表 3-4.** C#的内在数据类型*

| **C# 简写** | **符合 CLS？** | **System 类型** | **范围** | **含义** |
| :--- | :--- | :--- | :--- | :--- |
| `bool` | 是 | `Boolean` | `true` 或 `false` | 表示真或假 |
| `sbyte` | 否 | `SByte` | –128 到 127 | 有符号 8 位数字 |
| `byte` | 是 | `Byte` | 0 到 255 | 无符号 8 位数字 |
| `short` | 是 | `Int16` | –32,768 到 32,767 | 有符号 16 位数字 |
| `ushort` | 否 | `UInt16` | 0 到 65,535 | 无符号 16 位数字 |
| `int` | 是 | `Int32` | –2,147,483,648 到 2,147,483,647 | 有符号 32 位数字 |
| `uint` | 否 | `UInt32` | 0 到 4,294,967,295 | 无符号 32 位数字 |



##### C# 核心数据类型

###### 内置数据类型概览

| C# 类型 | 符合 CLS | .NET 类型 | 取值范围 | 说明 |
|---------|----------|-----------|----------|------|
| `long` | 是 | `Int64` | –9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 | 有符号 64 位整数 |
| `ulong` | 否 | `UInt64` | 0 到 18,446,744,073,709,551,615 | 无符号 64 位整数 |
| `char` | 是 | `Char` | U+0000 到 U+ffff | 单个 16 位 Unicode 字符 |
| `float` | 是 | `Single` | –3.4×10³⁸ 到 +3.4×10³⁸ | 32 位浮点数 |
| `double` | 是 | `Double` | ±5.0×10⁻³²⁴ 到 ±1.7×10³⁰⁸ | 64 位浮点数 |
| `decimal` | 是 | `Decimal` | (–7.9×10²⁸ 到 7.9×10²⁸) / (10⁰ 到 10²⁸) | 128 位有符号数 |
| `string` | 是 | `String` | 受系统内存限制 | 表示一组 Unicode 字符 |
| `object` | 是 | `Object` | 可在对象中存储任何数据类型 | .NET 宇宙中所有类型的基类 |

###### 变量声明与初始化

当声明局部变量（例如成员作用域内的变量）时，需要指定数据类型，后跟变量名。首先，创建一个名为 `BasicDataTypes` 的新控制台应用程序项目，并使用以下命令将其添加到解决方案中：

```bash
dotnet new console -lang c# -n BasicDataTypes -o .\BasicDataTypes -f net6.0
dotnet sln .\Chapter3_AllProjects.sln add .\BasicDataTypes
```

将代码更新为以下内容：

```csharp
using System.Numerics;

Console.WriteLine("***** Fun with Basic Data Types *****");
```

现在，添加以下静态局部函数并从顶级语句中调用它：

```csharp
static void LocalVarDeclarations()
{
    Console.WriteLine("=> Data Declarations:");
    // Local variables are declared as so:
    // dataType varName;
    int myInt;
    string myString;
    Console.WriteLine();
}
```

请注意，在赋值初始值之前使用局部变量会导致*编译器错误*。因此，最佳实践是在声明时即为局部数据点分配初始值。可以在单行上完成此操作，也可以将声明和赋值分成两条代码语句。

```csharp
static void LocalVarDeclarations()
{
    Console.WriteLine("=> Data Declarations:");
    // Local variables are declared and initialized as follows:
    // dataType varName = initialValue;
    int myInt = 0;
    // You can also declare and assign on two lines.
    string myString;
    myString = "This is my character data";
    Console.WriteLine();
}
```

也允许在同一行代码上声明多个相同基础类型的变量，如下面三个 `bool` 变量所示：

```csharp
static void LocalVarDeclarations()
{
    Console.WriteLine("=> Data Declarations:");
    int myInt = 0;
    string myString;
    myString = "This is my character data";
    // Declare 3 bools on a single line.
    bool b1 = true, b2 = false, b3 = b1;
    Console.WriteLine();
}
```

由于 C# 的 `bool` 关键字只是 `System.Boolean` 结构的简写符号，因此也可以使用其完整名称来分配任何数据类型（当然，这一点同样适用于任何 C# 数据类型关键字）。以下是 `LocalVarDeclarations()` 的最终实现，展示了声明局部变量的各种方式：

```csharp
static void LocalVarDeclarations()
{
    Console.WriteLine("=> Data Declarations:");
    // Local variables are declared and initialized as follows:
    // dataType varName = initialValue;
    int myInt = 0;
    string myString;
    myString = "This is my character data";
    // Declare 3 bools on a single line.
    bool b1 = true, b2 = false, b3 = b1;
    // Use System.Boolean data type to declare a bool.
    System.Boolean b4 = false;
    Console.WriteLine("Your data: {0}, {1}, {2}, {3}, {4}, {5}",
        myInt, myString, b1, b2, b3, b4);
    Console.WriteLine();
}
```

####### 默认字面量（C# 7.1 新增）

默认字面量将变量设置为其数据类型的默认值。这适用于标准数据类型以及自定义类（第 5 章）和泛型类型（第 10 章）。创建一个名为 `DefaultDeclarations()` 的新方法并添加以下代码：

```csharp
static void DefaultDeclarations()
{
    Console.WriteLine("=> Default Declarations:");
    int myInt = default;
    Console.WriteLine(myInt);
}
```

####### 使用内置数据类型和 new 运算符（C# 9.0 更新）

所有内置数据类型都支持所谓的*默认构造函数*（参见第 5 章）。此功能允许使用 `new` 关键字创建变量，该关键字会自动将变量设置为其默认值：

- `bool` 变量设置为 `false`
- 数值数据设置为 `0`（对于浮点数据类型则为 `0.0`）
- `char` 变量设置为单个空字符
- `BigInteger` 变量设置为 `0`
- `DateTime` 变量设置为 `1/1/0001 12:00:00 AM`
- 对象引用（包括字符串）设置为 `null`

> **注意**：前面列表中提到的 `BigInteger` 数据类型将在稍后解释。

虽然在使用基本数据类型变量时使用 `new` 关键字比较繁琐，但以下是语法上正确的 C# 代码：

```csharp
static void NewingDataTypes()
{
    Console.WriteLine("=> Using new to create variables:");
    bool b = new bool();   // Set to false.
    int i = new int();     // Set to 0.
    double d = new double(); // Set to 0.
    DateTime dt = new DateTime(); // Set to 1/1/0001 12:00:00 AM
    Console.WriteLine("{0}, {1}, {2}, {3}", b, i, d, dt);
    Console.WriteLine();
}
```

C# 9.0 添加了创建变量实例的快捷方式。这个快捷方式就是直接使用关键字 `new()` 而不指定数据类型。更新后的 `NewingDataTypes` 版本如下所示：

```csharp
static void NewingDataTypesWith9()
{
    Console.WriteLine("=> Using new to create variables:");
    bool b = new();        // Set to false.
    int i = new();         // Set to 0.
    double d = new();      // Set to 0.
    DateTime dt = new();   // Set to 1/1/0001 12:00:00 AM
    Console.WriteLine("{0}, {1}, {2}, {3}", b, i, d, dt);
    Console.WriteLine();
}
```

###### 理解数据类型类层次结构

有趣的是，即使是原始的 .NET 数据类型也排列在一个*类层次结构*中。如果你不熟悉继承的概念，将在第 6 章中了解完整细节。在此之前，只需理解层次结构顶部的类型提供了一些默认行为，这些行为会授予派生类型。

这些核心系统类型之间的关系可以如图 3-2 所示。

**图 3-2.** 系统类型的类层次结构

请注意，每种类型最终都派生自 `System.Object`，它定义了一组方法（例如 `ToString()`、`Equals()`、`GetHashCode()`），这些方法在 .NET Core 基类库中所有类型中通用（这些方法将在第 6 章中详细说明）。

还要注意，许多数值数据类型派生自名为 `System.ValueType` 的类。`ValueType` 的后代自动分配在栈上，因此具有可预测的生命周期且非常高效。另一方面，继承链中没有 `System.ValueType` 的类型（例如 `System.Type`、`System.String`、`System.Array`、`System.Exception` 和 `System.Delegate`）不是在栈上分配，而是在垃圾回收堆上分配。（关于这一区别的更多信息，请参见第 4 章。）

在不深入探讨 `System.Object` 和 `System.ValueType` 细节的前提下，只需理解...



因为 C# 关键字（如 `int`）只是对应系统类型（此处为 `System.Int32`）的简写符号，所以以下语法是完全合法的，因为 `System.Int32`（即 C# 的 `int`）最终派生自 `System.Object`，因此可以调用其任何公共成员，如下面的辅助函数所示：

```csharp
static void ObjectFunctionality()
{
    Console.WriteLine("=> System.Object Functionality:");

    // A C# int is really a shorthand for System.Int32,
    // which inherits the following members from System.Object.
    Console.WriteLine("12.GetHashCode() = {0}", 12.GetHashCode());
    Console.WriteLine("12.Equals(23) = {0}", 12.Equals(23));
    Console.WriteLine("12.ToString() = {0}", 12.ToString());
    Console.WriteLine("12.GetType() = {0}", 12.GetType());
    Console.WriteLine();
}
```

如果在顶级语句中调用此方法，你将看到如下输出：

```
=> System.Object Functionality:
12.GetHashCode() = 12
12.Equals(23) = False
12.ToString() = 12
12.GetType() = System.Int32
```

###### 理解数值数据类型的成员

为了继续实验 C# 的内置数据类型，需要了解 .NET Core 的数值类型支持 `MaxValue` 和 `MinValue` 属性，这些属性提供了关于给定类型可存储范围的信息。除了 `MinValue`/`MaxValue` 属性之外，给定的数值系统类型还可能定义其他有用的成员。例如，`System.Double` 类型允许你获取 epsilon 和无穷大的值（这对于有数学天赋的人来说可能很有兴趣）。为了说明这一点，请考虑以下辅助函数：

```csharp
static void DataTypeFunctionality()
{
    Console.WriteLine("=> Data type Functionality:");
    Console.WriteLine("Max of int: {0}", int.MaxValue);
    Console.WriteLine("Min of int: {0}", int.MinValue);
    Console.WriteLine("Max of double: {0}", double.MaxValue);
    Console.WriteLine("Min of double: {0}", double.MinValue);
    Console.WriteLine("double.Epsilon: {0}", double.Epsilon);
    Console.WriteLine("double.PositiveInfinity: {0}",
        double.PositiveInfinity);
    Console.WriteLine("double.NegativeInfinity: {0}",
        double.NegativeInfinity);
    Console.WriteLine();
}
```

当你定义一个整数字面量（例如 `500`）时，运行时会默认将数据类型设为 `int`。同样，浮点数字面量（例如 `55.333`）会默认设为 `double`。要将底层数据类型设为 `long`，请使用后缀 `l` 或 `L`（例如 `4L`）。要声明 `float` 变量，请在原始数值后使用后缀 `f` 或 `F`（例如 `5.3F`），并使用后缀 `m` 或 `M` 将浮点数声明为 `decimal`（例如 `300.5M`）。这在隐式声明变量时更为重要，本章稍后将介绍这一点。

###### 理解 System.Boolean 的成员

接下来，考虑 `System.Boolean` 数据类型。C# 的 `bool` 唯一有效的赋值来自集合 `{true || false}`。鉴于此，很明显 `System.Boolean` 不支持 `MinValue`/`MaxValue` 属性集，而是支持 `TrueString`/`FalseString`（分别返回字符串 `"True"` 或 `"False"`）。示例如下：

```csharp
Console.WriteLine("bool.FalseString: {0}", bool.FalseString);
Console.WriteLine("bool.TrueString: {0}", bool.TrueString);
```

###### 理解 System.Char 的成员

C# 的文本数据由 `string` 和 `char` 关键字表示，它们是 `System.String` 和 `System.Char` 的简单简写符号，两者在底层都是 Unicode。你可能已经知道，`string` 表示一组连续的字符（例如 `"Hello"`），而 `char` 可以表示字符串中的单个槽位（例如 `'H'`）。

`System.Char` 类型除了能够保存单个字符数据点之外，还提供了大量功能。使用 `System.Char` 的静态方法，你可以确定给定字符是数字、字母、标点符号还是其他类型。请考虑以下方法：

```csharp
static void CharFunctionality()
{
```



`Console.WriteLine("=> char 类型功能：");`

`char myChar = 'a';`

`Console.WriteLine("char.IsDigit('a'): {0}", char.IsDigit(myChar));`

`Console.WriteLine("char.IsLetter('a'): {0}", char.IsLetter(myChar));`

`Console.WriteLine("char.IsWhiteSpace('Hello There', 5): {0}", char.IsWhiteSpace("Hello There", 5));`

`Console.WriteLine("char.IsWhiteSpace('Hello There', 6): {0}", char.IsWhiteSpace("Hello There", 6));`

`Console.WriteLine("char.IsPunctuation('?'): {0}", char.IsPunctuation('?'));`

`Console.WriteLine();`

如前一个方法所示，`System.Char` 的许多成员有两种调用约定：单个字符，或一个字符串加上指定待测试字符位置的数值索引。

###### 从字符串数据中解析值

.NET 数据类型提供了根据文本等效项（即解析）生成其基础类型变量的能力。当你希望将某些用户输入数据（例如基于 GUI 的下拉列表框中的选项）转换为数值时，这种技术非常有用。请考虑一个名为 `ParseFromStrings()` 的方法中的以下解析逻辑：

```
static void ParseFromStrings()
{
    Console.WriteLine("=> 数据类型解析：");
    bool b = bool.Parse("True");
    Console.WriteLine("b 的值：{0}", b);
    double d = double.Parse("99.884");
    Console.WriteLine("d 的值：{0}", d);
    int i = int.Parse("8");
    Console.WriteLine("i 的值：{0}", i);
    char c = Char.Parse("w");
    Console.WriteLine("c 的值：{0}", c);
    Console.WriteLine();
}
```

###### 使用 TryParse 从字符串数据中解析值

上述代码的一个问题是，如果字符串无法干净地转换为正确的数据类型，则会抛出异常。例如，以下代码将在运行时失败：

`bool b = bool.Parse("Hello");`

一种解决方案是将每个对 `Parse()` 的调用包装在 `try-catch` 块中（异常处理将在第 7 章详细讨论），但这会增加大量代码；或者使用 `TryParse()` 语句。`TryParse()` 语句接受一个 `out` 参数（`out` 修饰符将在第 4 章详细讨论），并在解析成功时返回一个 `bool` 值。创建一个名为 `ParseFromStringWithTryParse()` 的新方法，并添加以下代码：

```
static void ParseFromStringsWithTryParse()
{
    Console.WriteLine("=> 使用 TryParse 进行数据类型解析：");
    if (bool.TryParse("True", out bool b))
    {
        Console.WriteLine("b 的值：{0}", b);
    }
    else
    {
        Console.WriteLine("b 的默认值：{0}", b);
    }
    string value = "Hello";
    if (double.TryParse(value, out double d))
    {
        Console.WriteLine("d 的值：{0}", d);
    }
    else
    {
        Console.WriteLine("无法将输入 ({0}) 转换为 double 类型，变量被赋值为默认值 {1}", value, d);
    }
    Console.WriteLine();
}
```

如果你是编程新手，还不了解 `if/else` 语句的工作原理，本章后面会详细讲解。从前面的示例中需要注意的重要一点是：如果字符串可以转换为请求的数据类型，`TryParse()` 方法会返回 `true`，并将解析后的值赋给传入方法的变量。如果无法解析该值，变量会被赋值为其默认值，并且 `TryParse()` 方法返回 `false`。

###### 使用 System.DateTime 和 System.TimeSpan（更新至 10.0 版）

`System` 命名空间定义了一些没有对应 C# 关键字的有用数据类型，例如 `DateTime` 和 `TimeSpan` 结构。

`DateTime` 类型包含表示特定日期（月、日、年）和时间值的数据，两者都可以使用提供的成员以多种方式格式化。`TimeSpan` 结构允许你使用各种成员轻松定义和转换时间单位。

```
static void UseDatesAndTimes()
{
    Console.WriteLine("=> 日期和时间：");
    // 此构造函数接受（年，月，日）。
    DateTime dt = new DateTime(2015, 10, 17);
    // 这个月是第几天？
```



`Console.WriteLine("The day of {0} is {1}", dt.Date, dt.DayOfWeek);`

`// Month is now December.`
`dt = dt.AddMonths(2);`

`Console.WriteLine("Daylight savings: {0}", dt.IsDaylightSavingTime());`

`// This constructor takes (hours, minutes, seconds).`
`TimeSpan ts = new TimeSpan(4, 30, 0);`
`Console.WriteLine(ts);`

第 3 章 ■ 核心 C#编程结构，第一部分

`// Subtract 15 minutes from the current TimeSpan and`
`// print the result.`
`Console.WriteLine(ts.Subtract(new TimeSpan(0, 15, 0)));`

`DateOnly` 和 `TimeOnly` 结构体是在 .NET 6/C# 10 中新增的，它们各自代表了 `DateTime` 类型的一半。`DateOnly` 结构体与 SQL Server 的 `Date` 类型对应，而 `TimeOnly` 结构体则与 SQL Server 的 `Time` 类型对应。以下代码展示了这些新类型的实际应用：

```
static void UseDatesAndTimes()
{
    Console.WriteLine("=> Dates and Times:");
    ...
    DateOnly d = new DateOnly(2021,07,21);
    Console.WriteLine(d);
    TimeOnly t = new TimeOnly(13,30,0,0);
    Console.WriteLine(t);
}
```

###### 使用 System.Numerics 命名空间

`System.Numerics` 命名空间定义了一个名为 `BigInteger` 的结构体。顾名思义，当你需要表示*巨大*的数值时，可以使用 `BigInteger` 数据类型，它不受固定的上限或下限约束。

**注意** `System.Numerics` 命名空间还定义了第二个名为 `Complex` 的结构体，它允许你对数学上的复数数据进行建模（例如，虚数单位、实数数据、双曲正切）。如果你感兴趣，请查阅 .NET Core 文档。

虽然你的许多 .NET Core 应用程序可能永远不需要使用 `BigInteger` 结构体，但如果你确实需要定义一个巨大的数值，第一步是在文件中添加以下 `using` 指令：

```
// BigInteger 就在这里！
using System.Numerics;
```

此时，你可以使用 `new` 运算符创建一个 `BigInteger` 变量。在构造函数中，你可以指定一个数值，包括浮点数。然而，C# 会隐式地将非浮点数类型化为 `int`，将浮点数类型化为 `double`。那么，如何在不让用于原始数值的默认数据类型溢出的情况下，将 `BigInteger` 设置为一个巨大的值呢？

最简单的方法是将这个巨大的数值设置为文本字面量，然后通过静态的 `Parse()` 方法将其转换为 `BigInteger` 变量。如果需要，你也可以直接将一个字节数组传递给 `BigInteger` 类的构造函数。

第 3 章 ■ 核心 C#编程结构，第一部分

**注意** 在给 `BigInteger` 变量赋值后，你无法更改它，因为该数据是不可变的。不过，`BigInteger` 类定义了许多成员，它们会根据你的数据修改返回新的 `BigInteger` 对象（例如，以下代码示例中使用的静态 `Multiply()` 方法）。

无论如何，在定义了一个 `BigInteger` 变量之后，你会发现这个类定义了与其他 C# 内置数据类型（例如 `float`、`int`）类似的成员。此外，`BigInteger` 类还定义了几个静态成员，允许你对 `BigInteger` 变量应用基本的数学表达式（例如加法和乘法）。以下是使用 `BigInteger` 类的一个示例：

```
static void UseBigInteger()
{
    Console.WriteLine("=> Use BigInteger:");
    BigInteger biggy =
        BigInteger.Parse("9999999999999999999999999999999999999999999999");
    Console.WriteLine("Value of biggy is {0}", biggy);
    Console.WriteLine("Is biggy an even value?: {0}", biggy.IsEven);
    Console.WriteLine("Is biggy a power of two?: {0}", biggy.IsPowerOfTwo);
    BigInteger reallyBig = BigInteger.Multiply(biggy,
        BigInteger.Parse("8888888888888888888888888888888888888888888"));
    Console.WriteLine("Value of reallyBig is {0}", reallyBig);
}
```

同样重要的是，`BigInteger` 数据类型能够响应 C# 的内置数学运算符，例如 `+`、`-` 和 `*`。因此，与其调用 `BigInteger.Multiply()` 来相乘两个巨大的数字，你可以编写以下代码：

```
BigInteger reallyBig2 = biggy * reallyBig;
```



##### C# 核心编程结构，第一部分

至此，我希望你已经理解，表示基本数据类型的 C# 关键字在 .NET Core 基类库中都有对应的类型，每个类型都公开了固定的功能。虽然我没有详细介绍这些数据类型的每个成员，但你已经具备了深入探究细节的良好基础。请务必查阅 .NET Core 文档，以获取关于各种 .NET 数据类型的完整详细信息——你可能会对其内置功能的丰富程度感到惊讶。

###### 使用数字分隔符（7.0 新特性）

有时，当为数值变量分配大数字时，数字位数会多到让人难以一眼看清。C# 7.0 引入了下划线（`_`）作为数字分隔符（适用于整数、长整型、十进制、双精度浮点数或十六进制类型）。C# 7.2 允许十六进制值（以及接下来要介绍的新二进制字面量）在起始声明后以下划线开头。以下是使用新数字分隔符的示例：

```csharp
static void DigitSeparators()
{
    Console.WriteLine("=> 使用数字分隔符：");
    Console.Write("整数：");
    Console.WriteLine(123_456);
    Console.Write("长整型：");
    Console.WriteLine(123_456_789L);
    Console.Write("浮点数：");
    Console.WriteLine(123_456.1234F);
    Console.Write("双精度浮点数：");
    Console.WriteLine(123_456.12);
    Console.Write("十进制数：");
    Console.WriteLine(123_456.12M);
    // 在 7.2 中更新，十六进制可以以 _ 开头
    Console.Write("十六进制：");
    Console.WriteLine(0x_00_00_FF);
}
```

###### 使用二进制字面量（7.0/7.2 新特性）

C# 7.0 为二进制值引入了一种新的字面量，例如用于创建位掩码。新的数字分隔符适用于二进制字面量，并且 C# 7.2 允许二进制和十六进制数字以下划线开头。现在，二进制数字可以按照你期望的方式编写。示例如下：

```csharp
0b_0001_0000
```

以下是一个展示如何将新字面量与数字分隔符结合使用的方法：

```csharp
static void BinaryLiterals()
{
    // 在 7.2 中更新，二进制可以以 _ 开头
    Console.WriteLine("=> 使用二进制字面量：");
    Console.WriteLine("十六：{0}", 0b_0001_0000);
    Console.WriteLine("三十二：{0}", 0b_0010_0000);
    Console.WriteLine("六十四：{0}", 0b_0100_0000);
}
```

##### 处理字符串数据

`System.String` 提供了许多你期望从这样一个实用类中获得的方法，包括返回字符数据长度的方法、在当前字符串中查找子字符串的方法，以及大小写转换的方法。表 3-5 列出了一些（但绝非全部）有趣的成员。

**表 3-5.** `System.String` 的精选成员

| 字符串成员 | 含义 |
|---------------|-----------------|
| `Length` | 此属性返回当前字符串的长度。 |
| `Compare()` | 此静态方法比较两个字符串。 |
| `Contains()` | 此方法确定一个字符串是否包含特定的子字符串。 |
| `Equals()` | 此方法测试两个字符串对象是否包含相同的字符数据。 |
| `Format()` | 此静态方法使用其他基元（例如数值数据、其他字符串）以及本章前面介绍的 `{0}` 表示法来格式化字符串。 |
| `Insert()` | 此方法在给定字符串中插入一个字符串。 |
| `PadLeft()` / `PadRight()` | 这些方法用于用某些字符填充字符串。 |
| `Remove()` / `Replace()` | 这些方法用于获取经过修改（字符被移除或替换）的字符串副本。 |
| `Split()` | 此方法返回一个 `String` 数组，其中包含此实例中由指定 `char` 数组或 `string` 数组的元素分隔的子字符串。 |
| `Trim()` | 此方法从当前字符串的开头和结尾移除所有出现的指定字符集。 |
| `ToUpper()` / `ToLower()` | 这些方法分别创建当前字符串的大写或小写格式副本。 |

###### 执行基本字符串操作

使用 `System.String` 的成员正如你所期望的那样。只需声明一个字符串变量，并通过点运算符使用提供的功能即可。请注意，`System.String` 的一些成员...



####### 字符串基础

`String` 是静态成员，因此是在类（而非对象）级别上调用的。

假设你已创建了一个名为 `FunWithStrings` 的新控制台应用程序项目，并将其添加到解决方案中。清除现有代码并添加以下内容：

```csharp
using System.Runtime.CompilerServices;
using System.Text;

BasicStringFunctionality();

static void BasicStringFunctionality()
{
    Console.WriteLine("=> 基本字符串功能：");
    string firstName = "Freddy";
    Console.WriteLine("firstName 的值：{0}", firstName);
    Console.WriteLine("firstName 有 {0} 个字符。", firstName.Length);
    Console.WriteLine("firstName 大写：{0}", firstName.ToUpper());
    Console.WriteLine("firstName 小写：{0}", firstName.ToLower());
    Console.WriteLine("firstName 是否包含字母 y？：{0}",
        firstName.Contains("y"));
    Console.WriteLine("新 firstName：{0}", firstName.Replace("dy", ""));
    Console.WriteLine();
}
```

这里没有太多可说的，因为该方法只是在本地字符串变量上调用各种成员（如 `ToUpper()` 和 `Contains()`），以生成各种格式和转换。以下是初始输出：

```
***** Fun with Strings *****
=> 基本字符串功能：
firstName 的值：Freddy
firstName 有 6 个字符。
firstName 大写：FREDDY
firstName 小写：freddy
firstName 是否包含字母 y？：True
替换后的 firstName：Fred
```

虽然这个输出看起来并不令人惊讶，但通过调用 `Replace()` 方法看到的输出有点误导性。实际上，`firstName` 变量根本没有改变；相反，你收到的是一个经过修改格式的新字符串。稍后你将重新审视字符串的不可变性。

###### 执行字符串拼接

字符串变量可以通过 C# 的 `+`（以及 `+=`）运算符连接起来，以构建更大的字符串。你可能知道，这种技术正式称为*字符串拼接*。考虑以下新的辅助函数：

```csharp
static void StringConcatenation()
{
    Console.WriteLine("=> 字符串拼接：");
    string s1 = "Programming the ";
    string s2 = "PsychoDrill (PTP)";
    string s3 = s1 + s2;
    Console.WriteLine(s3);
    Console.WriteLine();
}
```

你可能会感兴趣的是，C# 的 `+` 符号由编译器处理，以发出对静态 `String.Concat()` 方法的调用。因此，可以直接调用 `String.Concat()` 来执行字符串拼接，如下面的方法修改版本所示（尽管这样做实际上并没有获得任何好处——事实上，你多敲了几个键！）：

```csharp
static void StringConcatenation()
{
    Console.WriteLine("=> 字符串拼接：");
    string s1 = "Programming the ";
    string s2 = "PsychoDrill (PTP)";
    string s3 = String.Concat(s1, s2);
    Console.WriteLine(s3);
    Console.WriteLine();
}
```

###### 使用转义字符

与其他基于 C 的语言一样，C# 字符串字面量可能包含各种*转义字符*，这些字符决定了字符数据应如何打印到输出流。每个转义字符以反斜杠开头，后跟一个特定的标记。如果你对这些转义字符的含义有些生疏，表 3-6 列出了更常见的选项。

**表 3-6.** 字符串字面量转义字符

| 字符 | 含义 |
|-----------|-----------------|
| `\'` | 在字符串字面量中插入单引号。 |
| `\"` | 在字符串字面量中插入双引号。 |
| `\\` | 在字符串字面量中插入反斜杠。这在定义文件或网络路径时非常有用。 |
| `\a` | 触发系统警报（蜂鸣声）。对于控制台程序，这可以给用户一个音频提示。 |
| `\n` | 插入换行符（基于 Unix 的系统）。 |
| `\r\n` | 插入换行符（非 Unix 平台）。 |
| `\r` | 插入回车符。 |
| `\t` | 在字符串字面量中插入水平制表符。 |

例如，要打印一个每个单词之间包含制表符的字符串，可以使用 `\t` 转义字符。或者，假设你想创建一个包含引号的字符串字面量，另一个定义目录路径的字符串字面量，以及一个在打印字符数据后插入三个空行的字符串字面量。要在没有编译器错误的情况下做到这一点，你需要使用 `\"`、`\\` 和 `\n` 转义字符。以下方法演示了这一点：

```csharp
static void EscapeChars()
{
    Console.WriteLine("=> 转义字符：");
    string strWithTabs = "Model\tColor\tSpeed\tPet Name ";
    Console.WriteLine(strWithTabs);
    Console.WriteLine("Everyone loves \"Hello World\" ");
    Console.WriteLine("C:\\MyApp\\bin\\Debug ");
    // 总共添加 4 个空行（3 个来自转义，1 个来自 WriteLine）。
    Console.WriteLine("All finished.\n\n\n ");
    Console.WriteLine();
}
```

从表 3-6 中注意到，根据代码执行的操作系统，创建新行时存在差异。静态 `Environment` 类型的 `NewLine` 属性会添加适当的转义码，以便在文本中添加空行。考虑对 `EscapeChars()` 方法的以下补充：

```csharp
static void EscapeChars()
{
    // 为简洁起见省略
    // 再添加 4 个空行。
    Console.WriteLine("All finished for real this time.{0}{0}{0}", Environment.NewLine);
}
```

###### 执行字符串插值

本章中说明的花括号语法（`{0}`、`{1}` 等）自 .NET 平台 1.0 版本以来就已存在。从 C# 6 发布开始，C# 程序员可以使用另一种语法来构建包含变量占位符的字符串字面量。这正式称为*字符串插值*。虽然操作的输出与传统的字符串格式化语法相同，但这种新方法允许你直接嵌入变量本身，而不是将它们作为逗号分隔的列表附加在后面。

考虑 `Program` 类的以下附加方法（`StringInterpolation()`），它使用每种方法构建一个字符串变量：

```csharp
static void StringInterpolation()
{
    Console.WriteLine("=> 字符串插值：\a");
    // 一些我们将插入到更大字符串中的局部变量
    int age = 4;
    string name = "Soren";
    // 使用花括号语法。
    string greeting = string.Format("Hello {0} you are {1} years old.", name, age);
    Console.WriteLine(greeting);
    // 使用字符串插值
    string greeting2 = $"Hello {name} you are {age} years old.";
    Console.WriteLine(greeting2);
}
```

在 `greeting2` 变量中，请注意你正在构建的字符串以美元符号（`$`）前缀开头。接下来，请注意花括号仍然用于标记变量占位符；然而，你不再使用数字标签，而是能够将变量直接放入作用域中。假设的优势是，这种新的格式化语法在从左到右的线性阅读中更容易理解，因为你不需要“跳到末尾”去查看要在运行时插入的值列表。

这种新语法还有另一个有趣的方面：字符串插值中使用的花括号是一个有效的作用域。因此，你可以对变量使用点操作来改变它们的状态。考虑对每个组装字符串变量的更新：

```csharp
string greeting = string.Format("Hello {0} you are {1} years old.", name.ToUpper(), age);
string greeting2 = $"Hello {name.ToUpper()} you are {age} years old.";
```

在这里，我通过调用 `ToUpper()` 将名称大写。请注意，在字符串插值方法中，调用此方法时*不*添加分号终止符。因此，你不能将花括号作用域用作包含多行可执行代码的完整方法作用域。相反，你可以使用点运算符在对象上调用单个成员，以及定义一个简单的通用表达式，例如 `{age += 1}`。



同样值得注意的是，你仍然可以在这种新语法的字符串字面量中使用转义字符。

因此，如果你想插入一个制表符，可以像这样在 `\t` 标记前添加前缀：

```csharp
string greeting = string.Format("\tHello {0} you are {1} years old.", name.ToUpper(), age);
string greeting2 = $"\tHello {name.ToUpper()} you are {age} years old.";
```

###### 性能改进（更新于 10.0 版本）

在 C# 10 之前的版本中使用字符串插值时，编译器在底层会将插值字符串语句转换为 `Format()` 调用。例如，将上一个示例的简化版本放入 .NET 5（C# 9）控制台应用程序（名为 `CSharp9Strings`）的 `Main()` 方法中。

```csharp
using System;

namespace CSharp9Strings
{
    class Program
    {
        static void Main(string[] args)
        {
            int age = 4;
            string name = "Soren";
            string greeting = string.Format("\tHello {0} you are {1} years old.", name.ToUpper(), age);
            string greetings = $"\tHello {name.ToUpper()} you are {age} years old.";
        }
    }
}
```

当使用 `ILDasm` 检查 `Main()` 方法时，你可以看到对 `Format()` 的调用和字符串插值调用在 IL 中都被实现为相同的 `Format()` 调用（粗体行）：

```cil
.method private hidebysig static void Main(string[] args) cil managed
{
    .maxstack 3
    .entrypoint
    .locals init (int32 V_0, string V_1, string V_2)
    IL_0000: nop
    IL_0001: ldc.i4.4
    IL_0002: stloc.0
    IL_0003: ldstr "Soren"
    IL_0008: stloc.1
    IL_0009: ldstr "\tHello {0} you are {1} years old."
    IL_000e: ldloc.1
    IL_000f: callvirt instance string [System.Runtime]System.String::ToUpper()
    IL_0014: ldloc.0
    IL_0015: box [System.Runtime]System.Int32
    **IL_001a: call string [System.Runtime]System.String::Format(string, object, object)**
    IL_001f: stloc.2
    IL_0020: ldstr "\tHello {0} you are {1} years old."
    IL_0025: ldloc.1
    IL_0026: callvirt instance string [System.Runtime]System.String::ToUpper()
    IL_002b: ldloc.0
    IL_002c: box [System.Runtime]System.Int32
    **IL_0031: call string [System.Runtime]System.String::Format(string, object, object)**
    IL_0036: stloc.3
    IL_0037: ret
} // end of method Program::Main
```

这样做的问题是性能。当 `Format()` 在运行时被调用时，该方法会解析格式字符串以查找字面量、格式项、说明符和对齐方式，而编译器在编译时已经完成了这些工作。所有项都以 `System.Object` 形式传入，这意味着值类型会被装箱。如果参数超过三个，则会分配一个数组。除了性能问题外，`Format()` 仅适用于引用类型。

C# 10 中的一个重大变化是，所有可以在编译时完成的工作都通过 `DefaultInterpolatedStringHandler` 及其方法保留在 IL 中。这是插值字符串转换后的等效 C# 10 代码：

```csharp
static void StringInterpolationWithDefaultInterpolatedStringHandler()
{
    Console.WriteLine("=> 字符串插值的底层实现：\a");
    int age = 4;
    string name = "Soren";
    var builder = new DefaultInterpolatedStringHandler(3,2);
    builder.AppendLiteral("\tHello ");
    builder.AppendFormatted(name);
    builder.AppendLiteral(" you are ");
    builder.AppendFormatted(age);
    builder.AppendLiteral(" years old.");
    var greeting = builder.ToStringAndClear();
    Console.WriteLine(greeting);
}
```

此示例中使用的 `DefaultInterpolatedStringHandler` 构造函数版本接受两个整数。第一个是字面量的数量，第二个是变量的数量。这使得实例能够对要分配多少内存做出合理预估。字面量通过 `AppendLiteral()` 方法添加，变量通过 `AppendFormatted()` 方法添加。

基准测试显示，当你的代码包含字符串插值时，C# 10 中的字符串处理性能有了显著提升，这是个好消息。真正的好消息是，你无需编写所有这些额外代码。编译器在编译字符串插值时会自动处理这一切。

###### 定义逐字字符串（更新于 8.0 版本）



当你在字符串字面量前加上`@`符号时，就创建了所谓的*逐字字符串*。使用逐字字符串，你可以禁用字面量中转义字符的处理，并按原样输出字符串。这在处理表示目录和网络路径的字符串时最为有用。因此，无需使用`\\`转义字符，你可以直接编写如下代码：

```
// 以下字符串将按原样输出，
// 因此所有转义字符都会显示。
Console.WriteLine(@"C:\MyApp\bin\Debug");
```

另请注意，逐字字符串可用于保留跨越多行的字符串中的空白。

```
// 逐字字符串会保留空白。
string myLongString = @"这是一个非常
    非常
    非常
    长的字符串";
Console.WriteLine(myLongString);
```

使用逐字字符串时，你还可以通过重复`"`标记来直接在字面量字符串中插入双引号。

```
Console.WriteLine(@"Cerebus 说 ""Darrr! Pret-ty sun-sets""");
```

通过同时指定插值运算符（`$`）和逐字运算符（`@`），逐字字符串也可以是插值字符串。

```
string interp = "插值";
string myLongString2 = $@"这是一个非常
    非常
    长的字符串，包含 {interp}";
```

在 C# 8 中，顺序无关紧要。使用`$@`或`@$`均可。

###### 处理字符串与相等性

正如第 4 章将详细解释的，*引用类型*是在垃圾回收托管堆上分配的对象。默认情况下，当你对引用类型执行相等性测试时（通过 C# 的`==`和`!=`运算符），如果引用指向内存中的同一个对象，则会返回`true`。然而，尽管`string`数据类型确实是引用类型，但相等运算符已被重新定义，用于比较字符串对象的*值*，而不是它们所引用的内存中的对象。

```
static void StringEquality()
{
    Console.WriteLine("=> 字符串相等性：");
    string s1 = "Hello!";
    string s2 = "Yo!";
    Console.WriteLine("s1 = {0}", s1);
    Console.WriteLine("s2 = {0}", s2);
    Console.WriteLine();

    // 测试这些字符串的相等性。
    Console.WriteLine("s1 == s2: {0}", s1 == s2);
    Console.WriteLine("s1 == Hello!: {0}", s1 == "Hello!");
    Console.WriteLine("s1 == HELLO!: {0}", s1 == "HELLO!");
    Console.WriteLine("s1 == hello!: {0}", s1 == "hello!");
    Console.WriteLine("s1.Equals(s2): {0}", s1.Equals(s2));
    Console.WriteLine("Yo!.Equals(s2): {0}", "Yo!".Equals(s2));
    Console.WriteLine();
}
```

默认情况下，C# 的相等运算符对`string`对象执行区分大小写、不区分区域、逐字符的相等性测试。因此，`"Hello!"`不等于`"HELLO!"`，也不等于`"hello!"`。另外，请记住`string`和`System.String`之间的联系，注意你可以使用`String`的`Equals()`方法以及内置的相等运算符来测试相等性。最后，鉴于每个字符串字面量（例如`"Yo!"`）都是一个有效的`System.String`实例，你可以从固定字符序列中访问字符串相关的功能。

####### 修改字符串比较行为

如前所述，字符串相等运算符（`Compare()`、`Equals()`和`==`）以及`IndexOf()`函数默认是区分大小写且不区分区域的。如果你的程序不关心大小写，这可能会导致问题。一种解决方法是先将所有内容转换为大写或小写，然后再进行比较，如下所示：

```
if (firstString.ToUpper() == secondString.ToUpper())
{
    // 执行某些操作
}
```

这会创建每个字符串的全小写副本。在大多数情况下这可能不是问题，但对于非常大的字符串可能会影响性能，甚至可能因区域设置而失败。更好的做法是使用前面列出的方法的重载，这些重载接受一个



`StringComparison`枚举用于精确控制比较方式。表 3-7 描述了`StringComparison`的值。

**表 3-7.** `StringComparison`枚举的值

| **C# 相等性/关系运算符** | **含义** |
| --- | --- |
| `CurrentCulture` | 使用区分区域性的排序规则和当前区域性比较字符串 |
| `CurrentCultureIgnoreCase` | 使用区分区域性的排序规则和当前区域性比较字符串，并忽略字符串的大小写 |
| `InvariantCulture` | 使用区分区域性的排序规则和固定区域性比较字符串 |
| `InvariantCultureIgnoreCase` | 使用区分区域性的排序规则和固定区域性比较字符串，并忽略字符串的大小写 |
| `Ordinal` | 使用序号（二进制）排序规则比较字符串 |
| `OrdinalIgnoreCase` | 使用序号（二进制）排序规则比较字符串，并忽略字符串的大小写 |

为了查看使用`StringComparison`选项的效果，创建一个名为`StringEqualitySpecifyingCompareRules()`的新方法，并添加以下代码：

```csharp
static void StringEqualitySpecifyingCompareRules()
{
    Console.WriteLine("=> String equality (Case Insensitive:");
    string s1 = "Hello!";
    string s2 = "HELLO!";
    Console.WriteLine("s1 = {0}", s1);
    Console.WriteLine("s2 = {0}", s2);
    Console.WriteLine();
    // Check the results of changing the default compare rules.
    Console.WriteLine("Default rules: s1={0},s2={1}s1.Equals(s2): {2}", s1, s2,
        s1.Equals(s2));
    Console.WriteLine("Ignore case: s1.Equals(s2, StringComparison.OrdinalIgnoreCase): {0}",
        s1.Equals(s2, StringComparison.OrdinalIgnoreCase));
    Console.WriteLine("Ignore case, Invariant Culture: s1.Equals(s2, StringComparison.InvariantCultureIgnoreCase): {0}",
        s1.Equals(s2, StringComparison.InvariantCultureIgnoreCase));
    Console.WriteLine();
    Console.WriteLine("Default rules: s1={0},s2={1} s1.IndexOf(\"E\"): {2}", s1, s2,
        s1.IndexOf("E"));
    Console.WriteLine("Ignore case: s1.IndexOf(\"E\", StringComparison.OrdinalIgnoreCase): {0}",
        s1.IndexOf("E", StringComparison.OrdinalIgnoreCase));
    Console.WriteLine("Ignore case, Invariant Culture: s1.IndexOf(\"E\", StringComparison.InvariantCultureIgnoreCase): {0}",
        s1.IndexOf("E", StringComparison.InvariantCultureIgnoreCase));
    Console.WriteLine();
}
```

虽然这里的示例很简单，并且在大多数区域性中使用相同的字母，但如果您的应用程序需要考虑不同的区域性集合，则必须使用`StringComparison`选项。

###### 字符串是不可变的

`System.String`的一个有趣特性是，在您为字符串对象分配初始值后，字符数据**无法更改**。乍一看，这似乎是一个彻头彻尾的谎言，因为您总是将字符串重新分配给新值，并且`System.String`类型定义了许多似乎以某种方式修改字符数据的方法（例如大写和小写）。

然而，如果您更仔细地观察幕后发生的事情，您会注意到字符串类型的方法实际上是以修改后的格式返回给您一个新的字符串对象。

```csharp
static void StringsAreImmutable()
{
    Console.WriteLine("=> Immutable Strings:\a");
    // Set initial string value.
    string s1 = "This is my string.";
    Console.WriteLine("s1 = {0}", s1);
    // Uppercase s1?
    string upperString = s1.ToUpper();
    Console.WriteLine("upperString = {0}", upperString);
    // Nope! s1 is in the same format!
    Console.WriteLine("s1 = {0}", s1);
}
```

如果您检查相关的输出，可以验证原始字符串对象（`s1`）在调用`ToUpper()`时并未被大写。相反，您会得到一个修改格式后的字符串*副本*。

```
s1 = This is my string.
upperString = THIS IS MY STRING.
s1 = This is my string.
```

当您使用 C# 赋值运算符时，同样的不可变性法则也适用。为了说明这一点，实现以下`StringsAreImmutable2()`方法：

```csharp
static void StringsAreImmutable2()
{
    Console.WriteLine("=> Immutable Strings 2:\a");
    string s2 = "My other string";
    s2 = "New string value";
    Console.WriteLine(s2);
}
```

现在，编译您的应用程序并运行`ildasm.exe`（参见[第 1 章](https://doi.org/10.1007/978-1-4842-7869-7_1)）。以下输出显示了如果您为`StringsAreImmutable2()`方法生成 CIL 代码时会发现的内容：

```
.method assembly hidebysig static void '<<Main>$>g__StringsAreImmutable2()|0,8'()
cil managed
{
    // Code size 32 (0x20)
    .maxstack 1
    .locals init (string V_0)
    IL_0000: nop
    ...
    IL_000c: ldstr "My other string"
    IL_0011: stloc.0
    IL_0012: ldstr "New string value"
    IL_0017: stloc.0
    IL_0018: ldloc.0
    IL_0013: nop
    ...
    IL_0014: ret
} // end of method Program::StringsAreImmutable2
```

尽管您尚未检查 CIL 的低级细节，但请注意对`ldstr`（加载字符串）操作码的两次调用。简而言之，CIL 的`ldstr`操作码在托管堆上加载一个新的字符串对象。包含值`"My other string"`的先前字符串对象最终将被垃圾回收。

那么，您究竟应该从这一见解中得出什么结论？简而言之，`string`类如果使用不当，可能会效率低下并导致代码臃肿，尤其是在执行字符串连接或处理大量文本数据时。如果您需要表示基本的字符数据，例如美国社会安全号码、名字或姓氏，或应用程序中使用的简单文本片段，`string`类是最佳选择。

然而，如果您正在构建一个大量使用频繁变化的文本数据的应用程序（例如文字处理程序），那么使用`string`对象来表示文字处理数据将是一个坏主意，因为您几乎肯定（并且通常是间接地）会最终创建不必要的字符串数据副本。那么，程序员该怎么办？很高兴您问到这个问题。

## 使用`System.Text.StringBuilder`类型

鉴于`string`类型在滥用时可能效率低下，.NET Core 基类库提供了`System.Text`命名空间。在这个（相对较小的）命名空间中，有一个名为`StringBuilder`的类。与`System.String`类一样，`StringBuilder`定义了允许您替换或格式化段的方法，例如。当您想在 C# 代码文件中使用此类型时，第一步是确保将以下命名空间导入到您的代码文件中（对于新的 Visual Studio 项目，这应该已经完成）：

```csharp
// StringBuilder lives here!
using System.Text;
```

`StringBuilder`的独特之处在于，当您调用此类型的成员时，您直接修改对象的内部字符数据（使其更高效），而不是以修改后的格式获取数据的副本。当您创建`StringBuilder`的实例时，您可以通过多种*构造函数*之一提供对象的初始启动值。如果您不熟悉构造函数这一主题，只需理解构造函数允许您在应用`new`关键字时创建一个具有初始状态的对象。

考虑以下`StringBuilder`的用法：

```csharp
static void FunWithStringBuilder()
{
    Console.WriteLine("=> Using the StringBuilder:");
    StringBuilder sb = new StringBuilder("**** Fantastic Games ****");
    sb.Append("\n");
    sb.AppendLine("Half Life");
    sb.AppendLine("Morrowind");
    sb.AppendLine("Deus Ex" + "2");
    sb.AppendLine("System Shock");
    Console.WriteLine(sb.ToString());
    sb.Replace("2", " Invisible War");
    Console.WriteLine(sb.ToString());
    Console.WriteLine("sb has {0} chars.", sb.Length);
    Console.WriteLine();
}
```



这里，我构建了一个初始值为 `"**** Fantastic Games ****"` 的 `StringBuilder`。如你所见，我正在向内部缓冲区追加内容，并且可以随意替换或删除字符。默认情况下，`StringBuilder` 初始只能容纳不超过 16 个字符的字符串（但必要时会自动扩展）；不过，这个默认起始值可以通过额外的构造函数参数来更改。

```
// 创建一个初始大小为 256 的 StringBuilder。
StringBuilder sb = new StringBuilder("**** Fantastic Games ****", 256);
```

如果你追加的字符数超过了指定的限制，`StringBuilder` 对象会将其数据复制到一个新实例中，并按指定的限制大小扩展缓冲区。

##### 数据类型转换：缩窄与扩宽

现在你已经了解了如何使用 C# 内部数据类型，接下来我们来探讨数据类型转换的相关主题。假设你有一个名为 `TypeConversions` 的新控制台应用程序项目，并将其添加到了解决方案中。请将代码更新为以下内容：

```
Console.WriteLine("***** Fun with type conversions *****");

// 添加两个 short 类型变量并打印结果。
short numb1 = 9, numb2 = 10;
Console.WriteLine("{0} + {1} = {2}",
  numb1, numb2, Add(numb1, numb2));
Console.ReadLine();

static int Add(int x, int y)
{
  return x + y;
}
```

请注意，`Add()` 方法期望接收两个 `int` 类型的参数。然而，调用代码实际上传入的是两个 `short` 类型的变量。虽然这看起来像是完全的数据类型不匹配，但程序却能编译并成功执行，返回预期的结果 19。

编译器之所以认为这段代码在语法上是正确的，是因为不存在数据丢失的可能性。鉴于 `short` 的最大值（32,767）完全在 `int` 的最大范围（2,147,483,647）之内，编译器会隐式地将每个 `short` *扩宽*为 `int`。正式来说，*扩宽*这个术语用于定义一种隐式的*向上转换*，这种转换不会导致数据丢失。

> **注意** 如果你想了解每种 C# 数据类型允许的扩宽（以及接下来要讨论的缩窄）转换，请查阅 .NET Core 文档中的“类型转换表”。

尽管这种隐式扩宽在前面的例子中对你有帮助，但有时这种“特性”也可能成为编译时错误的根源。例如，假设你为 `numb1` 和 `numb2` 设置了值，使得它们相加的结果超过了 `short` 的最大值。同时，假设你将 `Add()` 方法的返回值存储在一个新的局部 `short` 变量中，而不是直接将结果打印到控制台。

```
Console.WriteLine("***** Fun with type conversions *****");

// 下面这行会报编译错误！
short numb1 = 30000, numb2 = 30000;
short answer = Add(numb1, numb2);
Console.WriteLine("{0} + {1} = {2}",
  numb1, numb2, answer);
Console.ReadLine();
```

在这种情况下，编译器会报告以下错误：

```
无法将类型“int”隐式转换为“short”。存在一个显式转换（是否缺少强制转换？）
```

问题在于，尽管 `Add()` 方法能够返回值为 60,000 的 `int`（该值在 `System.Int32` 的范围内），但这个值无法存储在 `short` 中，因为它超出了该数据类型的边界。正式来说，CoreCLR 无法执行*缩窄操作*。正如你所猜测的，缩窄是扩宽的逻辑对立面，即一个较大的值被存储在一个较小的数据类型变量中。

需要指出的是，所有缩窄转换都会导致编译错误，即使你能够推断出缩窄转换确实应该成功。例如，以下代码同样会导致编译错误：

```
// 又一个编译错误！
static void NarrowingAttempt()
{
  byte myByte = 0;
  int myInt = 200;
  myByte = myInt;
  Console.WriteLine("Value of myByte: {0}", myByte);
}
```



此处，`int` 变量（`myInt`）中包含的值安全地处于 `byte` 的范围内；因此，你可能会认为这个窄化操作不会导致运行时错误。然而，鉴于 C# 是一门注重类型安全的语言，你确实会收到一个编译器错误。

当你希望告知编译器你愿意承担因窄化操作可能造成的数据丢失时，必须使用 C# 的强制转换运算符 `()` 进行*显式强制转换*。请考虑对 `Program.cs` 文件进行如下更新：

```
Console.WriteLine("***** Fun with type conversions *****");

short numb1 = 30000, numb2 = 30000;

// 显式将 int 强制转换为 short（并允许数据丢失）。

short answer = (short)Add(numb1, numb2);

Console.WriteLine("{0} + {1} = {2}",

numb1, numb2, answer);

NarrowingAttempt();

Console.ReadLine();

static int Add(int x, int y)

{

return x + y;

}

static void NarrowingAttempt()

{

byte myByte = 0;

int myInt = 200;

// 显式将 int 强制转换为 byte（无数据丢失）。

myByte = (byte)myInt;

Console.WriteLine("Value of myByte: {0}", myByte);

}
```

此时，代码可以编译；但加法运算的结果完全错误。

```
***** Fun with type conversions *****

30000 + 30000 = -5536

Value of myByte: 200
```

正如你刚刚所见，显式强制转换允许你强制编译器应用窄化转换，即使这样做可能导致数据丢失。在 `NarrowingAttempt()` 方法中，这不成问题，因为值 `200` 可以完全容纳在 `byte` 的范围内。然而，在代码中对两个 `short` 进行加法运算时，最终结果完全不可接受（30,000 + 30,000 = –5536？）。

如果你正在构建一个绝不允许数据丢失的应用程序，C# 提供了 `checked` 和 `unchecked` 关键字，以确保数据丢失不会逃过检测。

##### 使用 `checked` 关键字

让我们先来了解 `checked` 关键字的作用。假设你在 `Program` 中有一个新方法，尝试将两个 `byte` 相加，每个 `byte` 都被赋了一个安全低于最大值（255）的值。如果你将这些类型的值相加（并将返回的 `int` 强制转换为 `byte`），你可能会认为结果就是每个成员值的精确总和。

```
static void ProcessBytes()
{
    byte b1 = 100;
    byte b2 = 250;
    byte sum = (byte)Add(b1, b2);
    // sum 应保存值 350。然而，我们发现值是 94！
    Console.WriteLine("sum = {0}", sum);
}
```

如果你查看此应用程序的输出，可能会惊讶地发现 `sum` 包含值 `94`（而不是预期的 `350`）。原因很简单。由于 `System.Byte` 只能保存 `0` 到 `255` 之间的值（包括边界，总共 256 个槽位），`sum` 现在包含了溢出值（350 – 256 = 94）。默认情况下，如果你不采取任何纠正措施，上溢/下溢情况会在不发生错误的情况下发生。

要在应用程序中处理上溢或下溢情况，你有两个选择。第一种选择是利用你的智慧和编程技能手动处理所有上溢/下溢情况。当然，这种技术的问题在于你只是凡人，即使尽了最大努力，也可能导致一些未被察觉的错误。

值得庆幸的是，C# 提供了 `checked` 关键字。当你将一条语句（或一个语句块）包裹在 `checked` 关键字的作用域内时，C# 编译器会发出额外的 CIL 指令，用于测试两个数值数据类型相加、相乘、相减或相除时可能发生的溢出情况。

如果发生溢出，你将收到一个运行时异常：`System.OverflowException`。第 7 章将详细讲解结构化异常处理以及 `try` 和 `catch` 关键字的使用。在不过多纠结于具体细节的情况下，请观察以下更新：


```csharp
static void ProcessBytes()
{
    byte b1 = 100;
    byte b2 = 250;

    // 这次，告诉编译器添加 CIL 代码，
    // 以便在发生溢出/下溢时抛出异常。
    try
    {
        byte sum = checked((byte)Add(b1, b2));
        Console.WriteLine("sum = {0}", sum);
    }
    catch (OverflowException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

请注意，`Add()` 的返回值已被包裹在 `checked` 关键字的作用域内。由于总和大于一个字节，这会触发运行时异常。注意通过 `Message` 属性打印出的错误消息。

`算术运算导致溢出。`

如果你希望对一组代码语句强制进行溢出检查，可以通过定义一个“checked 作用域”来实现，如下所示：

```csharp
try
{
    checked
    {
        byte sum = (byte)Add(b1, b2);
        Console.WriteLine("sum = {0}", sum);
    }
}
catch (OverflowException ex)
{
    Console.WriteLine(ex.Message);
}
```

无论采用哪种方式，相关代码都会自动评估可能的溢出情况，并在遇到溢出时触发溢出异常。

![](img/index-153_1.png)

###### 第 3 章 ■ C# 核心编程构造，第一部分

####### 设置项目级溢出检查（项目文件）

如果你正在创建一个绝不允许发生静默溢出的应用程序，你可能会发现自己不得不将大量代码行包裹在 `checked` 关键字的作用域内，这令人烦恼。作为替代方案，C# 编译器支持 `/checked` 标志。启用该标志后，所有算术运算都会进行溢出评估，而无需使用 C# 的 `checked` 关键字。如果发现溢出，你仍然会收到运行时异常。要为整个项目设置此标志，请在项目文件中输入以下内容：

```xml
<PropertyGroup>
    <CheckForOverflowUnderflow>true</CheckForOverflowUnderflow>
</PropertyGroup>
```

####### 设置项目级溢出检查（Visual Studio）

要启用“检查算术溢出”标志，请打开项目的属性页。请注意，Visual Studio 2022 对项目设置对话框进行了显著更新，与 Visual Studio 2019 相比变化很大。现在，对话框中的大多数选项都附带描述和设置。从 **生成** 菜单（位于对话框左侧）中选择 **常规**，然后选中“检查算术溢出/下溢”复选框（见图 3-3）。

在创建调试版本时，启用此设置会很有帮助。当所有溢出异常都从代码库中消除后，你可以自由地为后续版本禁用 `/checked` 标志（这可以提高应用程序的运行时性能）。

> **注意：** Visual Studio 2022 中更新了配置选择。齿轮图标仅在你将鼠标指针悬停在复选框或标题左侧时才会显示。接下来将介绍如何选择配置。

***图 3-3.** 启用项目级溢出/下溢数据检查*

![](img/index-154_1.png)

###### 第 3 章 ■ C# 核心编程构造，第一部分

####### 选择生成配置

要为生成选项选择所有配置或特定配置，请将鼠标悬停在复选框或标题左侧。点击出现的齿轮，你将看到如图 3-4 所示的生成配置选择器。

***图 3-4.** 为生成选项选择生成配置*

####### 使用 `unchecked` 关键字

现在，假设你已经启用了这个项目级设置，如果你有一段代码中数据丢失*是*可以接受的，该怎么办？鉴于 `/checked` 标志会评估所有算术逻辑，C# 提供了 `unchecked` 关键字，以便在个案基础上禁用溢出异常的抛出。该关键字的用法与 `checked` 关键字完全相同，你可以指定单个语句或一个语句块。

```csharp
// 假设已启用 /checked，
// 此块不会触发
// 运行时异常。
unchecked
{
    byte sum = (byte)(b1 + b2);
    Console.WriteLine("sum = {0} ", sum);
}
```


