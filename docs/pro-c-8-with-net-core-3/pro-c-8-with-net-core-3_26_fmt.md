# 理解 CIL 与动态程序集的作用

在构建完整的 .NET Core 应用程序时，考虑到 C#（或 Visual Basic 等类似托管语言）固有的生产力和易用性，你几乎肯定会使用它。然而，正如你在本书开头所学到的，托管编译器的作用是将 `*.cs` 代码文件转换为 CIL 代码、类型元数据和程序集清单。事实证明，CIL 是一门功能完备的 .NET Core 编程语言，拥有自己的语法、语义和编译器（`ilasm.exe`）。

在本章中，你将了解 .NET Core 的母语。你将理解 CIL 指令、CIL 特性和 CIL 操作码之间的区别。然后，你将学习 .NET Core 程序集的往返工程以及各种 CIL 编程工具的作用。本章的剩余部分将引导你了解使用 CIL 语法定义命名空间、类型和成员的基础知识。最后，本章将考察 `System.Reflection.Emit` 命名空间的作用，并解释如何在运行时动态构建程序集（包含 CIL 指令）。

当然，很少有程序员需要日常处理原始的 CIL 代码。因此，我将从探讨几个理由开始本章，说明为什么了解这种底层 .NET Core 语言的语法和语义可能值得你投入时间。

## 学习 CIL 语法的动机

CIL 是 .NET Core 平台真正的母语。当你使用所选的托管语言（C#、VB、F# 等）构建 .NET Core 程序集时，相应的编译器会将你的源代码转换为 CIL 代码。与任何编程语言一样，CIL 提供了大量面向结构和实现的标记。鉴于 CIL 只是另一种 .NET Core 编程语言，因此可以直接使用 CIL 和 CIL 编译器（`ilasm.exe`）来构建 .NET Core 程序集，这并不令人意外。

注意
`ildasm.exe` 程序不再随 .NET Core 运行时一起提供，但必须从 CoreCLR/Core Runtime 源代码编译，这些源代码位于 [`https://github.com/dotnet/coreclr`](https://github.com/dotnet/coreclr)（.NET Core 3.1）或 [`https://github.com/dotnet/runtime`](https://github.com/dotnet/runtime)（.NET 5）。.NET 5 仓库的主页提供了构建该工具的特定平台说明。我已将 `ildasm.exe` 包含在本书 GIT 仓库的第 19 章文件夹中。

虽然确实很少有（如果有的话！）程序员会选择直接用 CIL 构建整个 .NET Core 应用程序，但 CIL 仍然是一项极其有趣的智力追求。简而言之，你对 CIL 语法理解得越深，就越能进入高级 .NET Core 开发的领域。通过一些具体示例，掌握 CIL 知识的人能够做到以下几点：
*   反编译现有的 .NET Core 程序集，编辑 CIL 代码，并将更新后的代码库重新编译为修改后的 .NET Core 二进制文件。例如，在某些场景下，你可能需要修改 CIL 以与某些高级 COM 功能进行互操作。
*   使用 `System.Reflection.Emit` 命名空间构建动态程序集。此 API 允许你生成内存中的 .NET Core 程序集，并可选择将其持久化到磁盘。对于需要即时生成程序集的工具构建者来说，这是一项有用的技术。
*   理解 CTS 中那些不被高级托管语言支持，但确实存在于 CIL 层面的方面。可以肯定的是，CIL 是唯一允许你访问 CTS 所有方面的 .NET Core 语言。例如，使用原始 CIL，你可以定义全局级别的成员和字段（这在 C# 中是不允许的）。

再次明确说明，如果你选择*不*关注 CIL 代码的细节，你仍然完全能够掌握 C# 和 .NET Core 基类库。在许多方面，CIL 知识类似于 C（和 C++）程序员对汇编语言的理解。那些了解底层“粘合剂”细节的人能够为手头的任务创建相当高级的解决方案，并对底层编程（和运行时）环境有更深入的理解。所以，如果你准备好迎接挑战，让我们开始研究 CIL 的细节。

注意
请理解，本章并非旨在全面介绍 CIL 的语法和语义。

## 检查 CIL 指令、特性和操作码

当你开始研究像 CIL 这样的底层语言时，你一定会为熟悉的概念找到新的（而且常常听起来令人生畏的）名称。例如，在本文的这一点上，如果向你展示以下一组项目：
```
{new, public, this, base, get, set, explicit, unsafe, enum, operator, partial}
```
你肯定会理解它们是 C# 语言的关键字（这是正确的）。然而，如果你更仔细地观察这组项目的成员，你可能会发现，虽然每个项目确实是 C# 关键字，但它们具有截然不同的语义。例如，`enum` 关键字定义了一个派生自 `System.Enum` 的类型，而 `this` 和 `base` 关键字分别允许你引用当前对象或对象的父类。`unsafe` 关键字用于建立一段不能由 CLR 直接监控的代码块，而 `operator` 关键字允许你构建一个隐藏的（特殊命名的）方法，当应用特定的 C# 运算符（如加号）时，该方法将被调用。

与 C# 这样的高级语言形成鲜明对比的是，CIL 并不仅仅定义一组通用的关键字。相反，CIL 编译器理解的标记集根据语义被细分为以下三大类：
*   CIL 指令
*   CIL 特性
*   CIL 操作码

每一类 CIL 标记都使用特定的语法表示，并且这些标记组合起来构建一个有效的 .NET 程序集。

### CIL 指令的作用

首先，有一组众所周知的 CIL 标记用于描述 .NET 程序集的整体结构。这些标记被称为*指令*。CIL 指令用于告知 CIL 编译器如何定义将填充程序集的命名空间、类型和成员。

指令在语法上使用单个点号（`.`）前缀表示（例如，`.namespace`、`.class`、`.publickeytoken`、`.method`、`.assembly` 等）。因此，如果你的 `*.il` 文件（包含 CIL 代码的文件的常规扩展名）包含一个 `.namespace` 指令和三个 `.class` 指令，CIL 编译器将生成一个程序集，该程序集定义一个包含三个 .NET Core 类类型的 .NET Core 命名空间。

### CIL 特性的作用

在许多情况下，CIL 指令本身不足以完全描述给定 .NET 类型或类型成员的定义。鉴于此，许多 CIL 指令可以通过各种 CIL *特性* 进一步指定，以限定应如何处理指令。例如，`.class` 指令可以用 `public` 特性（用于建立类型可见性）、`extends` 特性（用于显式指定类型的基类）和 `implements` 特性（用于列出类型支持的接口集）来修饰。

注意
不要将 .NET 特性（参见第 17 章）与 CIL 特性混淆，这是两个截然不同的概念。

### CIL 操作码的作用

一旦使用 CIL 指令和相关属性定义了 .NET Core 程序集、命名空间和类型集，最后剩下的任务就是提供类型的实现逻辑。这项工作由*操作码*（*opcodes*）来完成。与其他低级语言的传统一样，许多 CIL 操作码对于我们普通人来说往往晦涩难懂且完全无法发音。例如，如果你需要将一个 `string` 变量加载到内存中，你不会使用一个友好的操作码 `LoadString`，而是使用 `ldstr`。

公平地说，一些 CIL 操作码确实与它们对应的 C# 操作码很自然地对应（例如 `box`、`unbox`、`throw` 和 `sizeof`）。正如你将看到的，CIL 操作码总是在成员实现的范围内使用，并且与 CIL 指令不同，它们从不以点号前缀书写。

### CIL 操作码与 CIL 助记符的区别

如上所述，诸如 `ldstr` 之类的操作码用于实现给定类型的成员。然而，实际上，像 `ldstr` 这样的标记是实际*二进制 CIL 操作码*的 *CIL 助记符*。为了澄清这种区别，假设你在 C# 中编写了以下方法：
```
static int Add(int x, int y)
{
    return x + y;
}
```
两个数相加的操作由 CIL 操作码 `0X58` 表示。类似地，两个数相减的操作由操作码 `0X59` 表示，而在托管堆上分配新对象的操作则由操作码 `0X73` 完成。鉴于这一事实，需要理解的是，由 JIT 编译器处理的“CIL 代码”实际上不过是一堆二进制数据。

幸运的是，对于每个 CIL 二进制操作码，都有一个对应的助记符。例如，可以使用助记符 `add` 代替 `0X58`，使用 `sub` 代替 `0X59`，使用 `newobj` 代替 `0X73`。鉴于这种操作码/助记符的区别，需要认识到，像 `ildasm.exe` 这样的 CIL 反编译器会将程序集的二进制操作码转换为其对应的 CIL 助记符。例如，以下是 `ildasm.exe` 为之前的 C# `Add()` 方法呈现的 CIL 代码（你的确切输出可能因 .NET Core 版本而异）：

```
.method private hidebysig static int32 Add(int32 x,
int32 y) cil managed
{
// Code size 9 (0x9)
.maxstack 2
.locals init ([0] int32 int32 V_0)
IL_0000: nop
IL_0001: ldarg.0
IL_0002: ldarg.1
IL_0003: add
IL_0004: stloc.0
IL_0005: br.s IL_0007
IL_0007: ldloc.0
IL_0008: ret
}
```

除非你在构建一些极其底层的 .NET Core 软件（例如自定义托管编译器），否则你永远不需要关心 CIL 的字面数值二进制操作码。出于所有实际目的，当 .NET Core 程序员谈论“CIL 操作码”时，他们指的是友好的字符串标记助记符集（正如我在本文中以及本章剩余部分所做的那样），而不是底层的数值。

## 压栈与弹栈：CIL 的基于栈的本质

高级 .NET Core 语言（例如 C#）试图尽可能多地隐藏底层的 CIL 细节。.NET Core 开发中一个特别隐蔽的方面是 CIL 是一种基于栈的编程语言。回顾对集合命名空间的探讨（参见第 10 章），`Stack<T>` 类可用于将值压入栈，以及将栈顶的值弹出以供使用。当然，CIL 开发者不会使用 `Stack<T>` 类型的对象来加载和卸载要计算的值；然而，相同的压栈和弹栈思维模式仍然适用。

### 虚拟执行栈与加载/存储

正式地说，用于保存一组待计算值的实体被称为*虚拟执行栈*。正如你将看到的，CIL 提供了许多用于将值压入栈的操作码；这个过程称为*加载*。同样，CIL 还定义了许多额外的操作码，这些操作码通过一个称为*存储*的过程，将栈顶的值传输到内存中（例如，传输到局部变量中）。

在 CIL 的世界中，不可能直接访问数据点，包括局部定义的变量、传入的方法参数或类型的字段数据。相反，你需要显式地将该项加载到栈上，然后才能将其弹出以供后续使用（请记住这一点，因为它将有助于解释为什么给定的 CIL 代码块看起来可能有些冗余）。

**注意**

请记住，CIL 不是直接执行的，而是按需编译的。在 CIL 代码的编译过程中，许多这些实现上的冗余会被优化掉。此外，如果你为当前项目启用了代码优化选项（使用 Visual Studio 项目属性窗口的“生成”选项卡），编译器也会移除各种 CIL 冗余。

### 示例：`PrintMessage()` 方法

为了理解 CIL 如何利用基于栈的处理模型，考虑一个简单的 C# 方法 `PrintMessage()`，它不接受任何参数并返回 `void`。在此方法的实现中，你只需将一个局部字符串变量的值打印到标准输出流，如下所示：

```csharp
public void PrintMessage()
{
    string myMessage = "Hello.";
    Console.WriteLine(myMessage);
}
```

如果你检查 C# 编译器如何将此方法转换为 CIL，你首先会发现 `PrintMessage()` 方法使用 `.locals` 指令为局部变量定义了一个存储槽。然后，使用 `ldstr`（加载字符串）和 `stloc.0` 操作码（可以理解为“将当前值存储在存储槽 0 的局部变量中”）将局部字符串加载并存储到该局部变量中。

然后，使用 `ldloc.0`（“加载索引 0 处的局部参数”）操作码将该值（同样，位于索引 0 处）加载到内存中，以供 `System.Console.WriteLine()` 方法调用使用（使用 `call` 操作码指定）。最后，函数通过 `ret` 操作码返回。以下是 `PrintMessage()` 方法的（带注释的）CIL 代码（为简洁起见，我已从此列表中删除了 `nop` 操作码）：

```cil
.method public hidebysig instance void PrintMessage() cil managed
{
    .maxstack 1
    // 定义一个局部字符串变量（位于索引 0）。
    .locals init ([0] string V_0)
    // 将值为 "Hello." 的字符串加载到栈上。
    ldstr " Hello."
    // 将栈上的字符串值存储到局部变量中。
    stloc.0
    // 加载索引 0 处的值。
    ldloc.0
    // 使用当前值调用方法。
    call void [System.Console]System.Console::WriteLine(string)
    ret
}
```

**注意**

如你所见，CIL 支持使用双斜杠语法（以及 `/*...*/` 语法）的代码注释。与 C# 一样，代码注释会被 CIL 编译器完全忽略。

现在你已经了解了 CIL 指令、属性和操作码的基础知识，让我们看看 CIL 编程的一个实际应用，从往返工程的话题开始。

## 理解往返工程

你已经知道如何使用 `ildasm.exe` 查看 C# 编译器生成的 CIL 代码（参见第 1 章）。然而，你可能不知道的是，`ildasm.exe` 允许你将加载到 `ildasm.exe` 中的程序集所包含的 CIL 代码转储到外部文件。一旦你获得了 CIL 代码，就可以自由地编辑它，并使用 CIL 编译器 `ilasm.exe` 重新编译整个代码库。

正式来说，这种技术被称为*往返工程*，在特定情况下非常有用，例如：

-   你需要修改一个已丢失源代码的程序集。

-   你正在使用一个不太完美的 .NET Core 语言编译器，它生成了低效（或完全错误）的 CIL 代码，而你想要修改代码库。

-   你正在构建一个 COM 互操作库，并希望处理在转换过程中丢失的一些 COM IDL 属性（例如 COM `[helpstring]` 属性）。

### 演示往返过程

为了演示往返过程，首先使用 .NET Core 命令行界面（CLI）创建一个名为 `RoundTrip` 的新 C# .NET Core 控制台应用程序：

```shell
dotnet new console -n RoundTrip -f netcoreapp3.1
```

将 `Main` 方法更新为以下内容：

```csharp
// 一个简单的 C# 控制台应用。
using System;
static void Main(string[] args)
{
    Console.WriteLine("Hello CIL code!");
    Console.ReadLine();
}
```

使用 .NET Core CLI 编译你的程序：

```shell
dotnet build
```

**注意**

回顾第 1 章，所有 .NET Core 程序集（类库或控制台应用）都被编译成扩展名为 `*.dll` 的程序集。它们使用 .NET Core CLI 执行。在 .NET Core 3（及更高版本）中新增的功能是，`dotnet.exe` 文件会被复制到输出目录并重命名为与程序集名称匹配。因此，虽然*看起来*你的项目被编译成了 `RoundTrip.exe`，但实际上它被编译成了 `RoundTrip.dll`，同时 `dotnet.exe` 被复制为 `RoundTrip.exe`。

现在，用 `ildasm.exe` 打开 `RoundTrip.dll`，并使用 **文件** ➤ **转储** 菜单选项，将原始 CIL 代码保存为一个新的 `*.il` 文件（`HelloProgram.il`），放在包含已编译程序集的同一文件夹中（结果对话框中的所有默认值保持不变即可）。

**注意**

当将程序集内容转储到文件时，`ildasm.exe` 还会生成一个 `*.res` 文件。在本章中，这些资源文件可以忽略（并删除），因为你不会用到它们。该文件包含一些底层的 CLR 安全信息（以及其他内容）。

现在，你可以使用你喜欢的文本编辑器查看 `RoundTrip.il`。以下是结果（经过轻微重新格式化和注释）：
```

# CIL 代码结构与交互

## CIL 文件结构

首先，请注意 `*.il` 文件以声明当前程序集所编译时引用的每个外部程序集开头。如果你的类库在其他引用的程序集中使用了额外的类型（除了 `System.Runtime` 和 `System.Console` 之外），你会看到更多的 `.assembly extern` 指令。

接下来，你会看到 `RoundTrip.dll` 程序集的正式定义，它使用各种 CIL 指令（例如 `.module`、`.imagebase` 等）进行描述。

在记录了外部引用的程序集并定义了当前程序集之后，你会看到 `Program` 类型的定义。请注意，`.class` 指令具有各种属性（其中许多实际上是可选的），例如这里显示的 `extends`，它标记了该类型的基类：

```il
.class private auto ansi beforefieldinit RoundTrip.Program
extends [System.Runtime]System.Object
{ ... }
```

CIL 代码的主体部分代表了类的默认构造函数和 `Main()` 方法的实现，这两者都（部分地）使用 `.method` 指令定义。一旦使用正确的指令和属性定义了成员，它们就会使用各种操作码来实现。

理解这一点至关重要：在 CIL 中与 .NET Core 类型（例如 `System.Console`）交互时，你*始终*需要使用该类型的完全限定名称。此外，类型的完全限定名称*必须始终*以定义该程序集的友好名称（放在方括号内）作为前缀。请看下面 `Main()` 的 CIL 实现：

```il
.method private hidebysig static void Main(string[] args) cil managed
{
.entrypoint
.maxstack 8
IL_0000: nop
IL_0001: ldstr "Hello CIL code!"
IL_0006: call void [System.Console]System.Console::WriteLine(string)
IL_000b: nop
IL_000c: call string [System.Console]System.Console::ReadLine()
IL_0011: pop
IL_0012: ret
}
```

就 CIL 代码而言，默认构造函数的实现使用了另一种“加载中心”指令（`ldarg.0`）。在这种情况下，加载到栈上的值不是你指定的自定义变量，而是当前对象的引用（稍后会详细介绍）。还要注意，默认构造函数显式调用了基类构造函数，如下所示（在本例中，基类是你的老朋友 `System.Object`）：

```il
.method public hidebysig specialname rtspecialname
instance void .ctor() cil managed
{
.maxstack 8
IL_0000: ldarg.0
IL_0001: call instance void [System.Runtime]System.Object::.ctor()
IL_0006: ret
}
```

### CIL 代码标签的作用

你一定注意到了，每一行实现代码前面都有一个形如 `IL_XXX:` 的标记（例如 `IL_0000:`、`IL_0001:` 等）。这些标记被称为*代码标签*，你可以随意命名（只要在同一成员作用域内不重复即可）。当你使用 `ildasm.exe` 将程序集转储到文件时，它会自动生成遵循 `IL_XXX:` 命名约定的代码标签。不过，你可以将它们修改为更具描述性的标记。示例如下：

```il
.method private hidebysig static void Main(string[] args) cil managed
{
.entrypoint
.maxstack 8
Nothing_1: nop
Load_String: ldstr "Hello CIL code!"
PrintToConsole: call void [System.Console]System.Console::WriteLine(string)
Nothing_2: nop
WaitFor_KeyPress: call string [System.Console]System.Console::ReadLine()
RemoveValueFromStack: pop
Leave_Function: ret
}
```

事实上，大多数代码标签完全是可选的。只有在编写使用各种分支或循环结构的 CIL 代码时，代码标签才是真正必需的，因为你可以通过这些代码标签指定逻辑流程的跳转目标。对于当前示例，你可以完全删除这些自动生成的标签，而不会产生任何不良影响，如下所示：

```il
.method private hidebysig static void Main(string[] args) cil managed
{
.entrypoint
.maxstack 8
nop
ldstr "Hello CIL code!"
call void [System.Console]System.Console::WriteLine(string)
nop
call string [System.Console]System.Console::ReadLine()
pop
ret
}
```

### 与 CIL 交互：修改 `*.il` 文件

现在你已经对基本 CIL 文件的构成有了更好的理解，让我们来完成这个往返实验。目标非常简单：更改输出到控制台的消息。你可以做更多事情，比如添加程序集引用或创建新的类和方法，但我们会保持简单。

要进行更改，你需要修改 `Main()` 方法的当前实现。在 `*.il` 文件中找到此方法，并将消息更改为“Hello from altered CIL Code!”。

实际上，你刚刚更新了 CIL 代码，使其对应于以下 C# 类定义：

```csharp
static void Main(string[] args)
{
Console.WriteLine("Hello from altered CIL code!");
Console.ReadLine();
}
```

### 编译 CIL 代码

早期版本的 .NET 允许你使用 `ilasm.exe` 编译 `*.il` 文件。这在 .NET Core 中发生了变化。要编译 `*.il` 文件，你必须使用 `Microsoft.NET.Sdk.IL` 项目类型，并且在撰写本文时，这还不是标准 SDK 的一部分。

首先，在你的机器上创建一个新目录。在此目录中，创建一个 `global.json` 文件。`global.json` 文件适用于当前目录及其下的所有子目录。它用于定义在运行 .NET Core 命令行界面 (CLI) 命令时将使用的 SDK 版本。将文件更新为以下内容：

```json
{
  "msbuild-sdks": {
    "Microsoft.NET.Sdk.IL": "3.0.0-preview1-27101-02"
  }
}
```

**注意**

当前版本（在撰写本文时）仍为预览版。请将你的版本更新为与此 URL 上的版本一致：[`https://dotnet.myget.org/feed/dotnet-core/package/nuget/Microsoft.NET.Sdk.IL`](https://dotnet.myget.org/feed/dotnet-core/package/nuget/Microsoft.NET.Sdk.IL)。

接下来，添加一个 `NuGet.config` 文件，以添加 IL SDK 的额外 MyGet 位置，并确认 .NET Core NuGet 源的位置。将文件更新为以下内容：

最后一步是创建项目文件。创建一个名为 `RoundTrip.ilproj` 的文件，并将其更新为以下内容：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <MicrosoftNetSdkILVersion>3.0.0-preview1-27101-02</MicrosoftNetSdkILVersion>
  </PropertyGroup>
</Project>
```

最后，将更新后的 `RoundTrip.il` 文件复制到该目录中。使用 .NET Core CLI 编译程序集：

```
dotnet build
```

你将在通常的 `bin\debug\netcoreapp3.1` 文件夹中找到生成的文件。此时，你可以运行你的新应用程序。果然，你会看到更新后的消息显示在控制台窗口中。虽然这个简单示例的输出并不那么引人注目，但它确实说明了在 CIL 中编程的一个实际用途：往返。

## 理解 CIL 指令和特性

现在你已经了解了如何将 .NET Core 程序集转换为 IL 以及将 IL 编译为程序集，你可以开始研究 CIL 本身的语法和语义了。接下来的部分将引导你完成创建一个包含一组类型的自定义命名空间的过程。但是，为了简单起见，这些类型暂时不包含其成员的任何实现逻辑。在你理解如何创建空类型之后，就可以将注意力转向使用 CIL 操作码定义“真正”成员的过程。

### 在 CIL 中指定外部引用的程序集

在一个新目录中，复制上一个示例中的 `global.json` 和 `NuGet.config` 文件。创建一个名为 `CILTypes.ilproj` 的新项目文件，并将其更新为以下内容：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Library</OutputType>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <MicrosoftNetSdkILVersion>3.0.0-preview1-27101-02</MicrosoftNetSdkILVersion>
  </PropertyGroup>
</Project>
```

接下来，使用你选择的编辑器创建一个名为 `CILTypes.il` 的新文件。CIL 项目需要完成的第一项任务是列出当前程序集使用的外部程序集集合。对于此示例，你只会使用 `System.Runtime.dll` 中的类型。为此，`.assembly` 指令将使用 `external` 特性进行限定。当你引用一个强名称程序集（例如 `System.Runtime.dll`）时，你还需要指定 `.publickeytoken` 和 `.ver` 指令，如下所示：

```cil
.assembly extern System.Runtime
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
  .ver 4:2:2:0
}
```

### 在 CIL 中定义当前程序集

接下来的任务是使用 `.assembly` 指令定义你希望构建的程序集。在最简单的层面上，可以通过指定二进制的友好名称来定义程序集，如下所示：

```cil
// 我们的程序集。
.assembly CILTypes { }
```

虽然这确实定义了一个新的 .NET Core 程序集，但你通常会在程序集声明的作用域内放置额外的指令。对于此示例，请更新你的程序集定义，使用 `.ver` 指令包含版本号 1.0.0.0（请注意，每个数字标识符由*冒号*分隔，而不是 C# 中使用的点符号），如下所示：

```cil
// 我们的程序集。
.assembly CILTypes
{
  .ver 1:0:0:0
}
```

鉴于 `CILTypes` 程序集是一个单文件程序集，你将使用以下单个 `.module` 指令完成程序集定义，该指令标记了你的 .NET 二进制文件 `CILTypes.dll` 的正式名称：

```cil
.assembly CILTypes
{
  .ver 1:0:0:0
}
// 我们单文件程序集的模块。
.module CILTypes.dll
```

除了 `.assembly` 和 `.module` 之外，还有一些 CIL 指令可以进一步限定你正在编写的 .NET 二进制文件的整体结构。表 19-1 列出了一些更常见的程序集级别指令。

**表 19-1.** 其他以程序集为中心的指令

| 指令 | 含义 |
| --- | --- |
| `.mresources` | 如果你的程序集使用内部资源（例如位图或字符串表），则此指令用于标识包含要嵌入资源的文件名。 |
| `.subsystem` | 此 CIL 指令用于建立程序集希望在其中执行的优选 UI。例如，值 `2` 表示程序集应在 GUI 应用程序中运行，而值 `3` 表示控制台可执行文件。 |

### 在 CIL 中定义命名空间

既然已经定义了程序集的外观（以及所需的外部引用），就可以使用 `.namespace` 指令创建一个 .NET Core 命名空间（`MyNamespace`），如下所示：

```cil
// 我们的程序集只有一个命名空间。
.namespace MyNamespace {}
```

与 C# 类似，CIL 命名空间定义可以嵌套在更深层的命名空间中。这里无需定义根命名空间；但为了便于讨论，假设你想创建以下名为 `MyCompany` 的根命名空间：

```cil
.namespace MyCompany
{
  .namespace MyNamespace {}
}
```

与 C# 类似，CIL 允许你按如下方式定义嵌套命名空间：

```cil
// 定义一个嵌套命名空间。
.namespace MyCompany.MyNamespace {}
```

### 在 CIL 中定义类类型

空的命名空间没什么意思，现在让我们来看看如何使用 CIL 定义类类型。不出所料，`.class` 指令用于定义一个新类。然而，这个简单的指令可以附加许多额外的属性，以进一步限定类型的性质。为了说明这一点，在你的命名空间中添加一个名为 `MyBaseClass` 的公共类。与 C# 一样，如果你没有指定显式的基类，你的类型将自动派生自 `System.Object`。

```cil
.namespace MyNamespace
{
  // 假定基类为 System.Object。
  .class public MyBaseClass {}
}
```

当你构建一个派生自 `System.Object` 以外任何类的类类型时，需要使用 `extends` 属性。每当需要引用同一程序集中定义的类型时，CIL 要求你使用完全限定名称（但是，如果基类型在同一程序集中，你可以省略程序集的友好名称前缀）。因此，以下尝试扩展 `MyBaseClass` 的操作会导致编译器错误：

```cil
// 这不会编译通过！
.namespace MyNamespace
{
  .class public MyBaseClass {}
  .class public MyDerivedClass
    extends MyBaseClass {}
}
```

要正确定义 `MyDerivedClass` 的父类，你必须按如下方式指定 `MyBaseClass` 的完整名称：

```cil
// 这样更好！
.namespace MyNamespace
{
  .class public MyBaseClass {}
  .class public MyDerivedClass
    extends MyNamespace.MyBaseClass {}
}
```

除了 `public` 和 `extends` 属性之外，CIL 类定义还可以使用许多额外的限定符来控制类型的可见性、字段布局等。表 19-2 列举了可以与 `.class` 指令结合使用的一些（但不是全部）属性。

**表 19-2.** 与 `.class` 指令结合使用的各种属性

| 属性 | 含义 |
| --- | --- |
| `public` | 类型是公共的。 |
| `private` | 类型是私有的。 |
| `nested` | 类型是嵌套类型。 |
| `auto` | 运行时决定字段布局。 |
| `sequential` | 字段按声明顺序布局。 |
| `explicit` | 字段布局由 `field` 指令的偏移量显式指定。 |
| `interface` | 类型是接口。 |
| `abstract` | 类型是抽象的。 |
| `sealed` | 类型是密封的。 |
| `ansi` | 字符串封送为 ANSI 字符串。 |
| `unicode` | 字符串封送为 Unicode 字符串。 |
| `autochar` | 字符串封送由平台决定。 |
| `import` | 类型从 COM DLL 导入。 |
| `serializable` | 类型是可序列化的。 |
| `beforefieldinit` | 类型可以在首次访问静态字段之前初始化。 |
| `specialname` | 类型具有特殊名称（例如，用于事件）。 |
| `rtspecialname` | 运行时检查特殊名称。 |
| `security` | 类型具有安全属性。 |
| `forwarder` | 类型是转发器。 |
| `forwardref` | 类型尚未定义。 |
| `runtime` | 类型由运行时定义。 |
| `windowsruntime` | 类型是 Windows 运行时类型。 |
| `delegate` | 类型是委托。 |
| `enum` | 类型是枚举。 |

# CIL类型定义与数据类型映射

| `public`, `private`, `nested assembly`, `nested famandassem`, `nested family`, `nested famorassem`, `nested public`, `nested private` | CIL 定义了多种用于指定给定类型可见性的属性。如你所见，原始 CIL 提供了比 C# 更多的可能性。如果你感兴趣，请参阅 ECMA 335 了解详情。 |
| --- | --- |
| `abstract`, `sealed` | 这两个属性可以附加到 `.class` 指令上，分别用于定义抽象类或密封类。 |
| `auto`, `sequential`, `explicit` | 这些属性用于指示 CLR 如何在内存中布局字段数据。对于类类型，默认的布局标志（`auto`）是合适的。如果你需要使用 P/Invoke 调用非托管 C 代码，更改此默认值可能会有所帮助。 |
| `extends`, `implements` | 这些属性允许你定义类型的基类（通过 `extends`）或在类型上实现接口（通过 `implements`）。 |

### 在 CIL 中定义和实现接口

尽管看起来可能很奇怪，但接口类型在 CIL 中也是使用 `.class` 指令定义的。然而，当 `.class` 指令附加了 `interface` 属性时，该类型就被实现为 CTS 接口类型。一旦定义了接口，就可以使用 CIL 的 `implements` 属性将其绑定到类或结构类型，如下所示：

```
.namespace MyNamespace
{
// 一个接口定义。
.class public interface IMyInterface {}
// 一个简单的基类。
.class public MyBaseClass {}
// MyDerivedClass 现在实现了 IMyInterface，
// 并扩展了 MyBaseClass。
.class public MyDerivedClass
extends MyNamespace.MyBaseClass
implements MyNamespace.IMyInterface {}
}
```

`extends` 子句必须位于 `implements` 子句之前。同样，`implements` 子句可以包含一个逗号分隔的接口列表。

正如你从第 10 章回忆起的，接口可以作为其他接口类型的基接口，以构建接口层次结构。然而，与你可能想的相反，`extends` 属性不能用于从接口 A 派生接口 B。`extends` 属性仅用于限定类型的基类。当你想要扩展一个接口时，你将再次使用 `implements` 属性。示例如下：

```
// 在 CIL 中扩展接口。
.class public interface IMyInterface {}
.class public interface IMyOtherInterface
implements MyNamespace.IMyInterface {}
```

### 在 CIL 中定义结构

如果类型扩展了 `System.ValueType`，则可以使用 `.class` 指令定义 CTS 结构。此外，`.class` 指令必须附加 `sealed` 属性（因为结构永远不能作为其他值类型的基结构）。如果你尝试其他操作，`ilasm.exe` 将发出编译器错误。

```
// 结构定义始终是密封的。
.class public sealed MyStruct
extends [System.Runtime]System.ValueType{}
```

请注意，CIL 提供了一种简写符号来定义结构类型。如果你使用 `value` 属性，新类型将自动从 `[System.Runtime]System.ValueType` 派生。因此，你可以按如下方式定义 `MyStruct`：

```
// 声明结构的简写符号。
.class public sealed value MyStruct{}
```

### 在 CIL 中定义枚举

.NET Core 枚举（如你所记）派生自 `System.Enum`，而 `System.Enum` 是一个 `System.ValueType`（因此也必须是密封的）。当你想用 CIL 定义枚举时，只需扩展 `[System.Runtime]System.Enum`，如下所示：

```
// 一个枚举。
.class public sealed MyEnum
extends [System.Runtime]System.Enum{}
```

与结构定义类似，枚举可以使用 `enum` 属性以简写符号定义。示例如下：

```
// 枚举简写。
.class public sealed enum MyEnum{}
```

稍后你将看到如何指定枚举的名称-值对。

### 在 CIL 中定义泛型

泛型类型在 CIL 语法中也有特定的表示形式。回顾第 10 章，一个给定的泛型类型或泛型成员可能有一个或多个类型参数。例如，`List<T>` 类型有一个类型参数，而 `Dictionary<TKey, TValue>` 有两个。在 CIL 中，类型参数的数量使用一个后引号（`` ` ``）后跟一个表示类型参数数量的数值来指定。与 C# 类似，类型参数的实际值被括在尖括号中。

`注意`

在大多数键盘上，你可以在 Tab 键上方（以及 1 键左侧）的按键上找到 `` ` `` 字符。

例如，假设你想创建一个 `List<T>` 变量，其中 `T` 的类型是 `System.Int32`。在 C# 中，你会输入以下代码：

```
void SomeMethod()
{
    List<int> myInts = new List<int>();
}
```

在 CIL 中，你会编写以下代码（它可以出现在任何 CIL 方法作用域内）：

```
// 在 C# 中：List<int> myInts = new List<int>();
newobj instance void class [System.Collections]
System.Collections.Generic.List`1<int32>::.ctor()
```

请注意，这个泛型类被定义为 ``List`1<int32>``，因为 `List<T>` 有一个类型参数。然而，如果你需要定义一个 `Dictionary<string, int>` 类型，你会这样做：

```
// 在 C# 中：Dictionary<string, int> d = new Dictionary<string, int>();
newobj instance void class [System.Collections]
System.Collections.Generic.Dictionary`2<string, int32>
::.ctor()
```

再举一个例子，如果你有一个泛型类型，它使用另一个泛型类型作为类型参数，你会编写如下 CIL 代码：

```
// 在 C# 中：List<List<int>> myInts = new List<List<int>>();
newobj instance void class [mscorlib]
System.Collections.Generic.List`1<!!0>
::.ctor()
```

### 编译 CILTypes.il 文件

尽管你还没有为你定义的类型添加任何成员或实现代码，但你能够将这个 `*.il` 文件编译成一个 .NET Core DLL 程序集（你必须这样做，因为你没有指定 `Main()` 方法）。打开一个命令提示符并输入以下命令：

```
dotnet build
```

完成此操作后，你现在可以在 `ildasm.exe` 中打开你编译好的程序集，以验证每个类型的创建。要理解如何用内容填充一个类型，你首先需要检查 CIL 的基本数据类型。

## .NET 基类库、C# 和 CIL 数据类型映射

表 19-3 说明了 .NET 基类类型如何映射到相应的 C# 关键字，以及每个 C# 关键字如何映射到原始 CIL。此外，表 19-3 还记录了每种 CIL 类型使用的简写常量表示法。稍后你将看到，这些常量经常被许多 CIL 操作码引用。

**表 19-3.** 将 .NET 基类类型映射到 C# 关键字，以及将 C# 关键字映射到 CIL

| .NET Core 基类类型 | C# 关键字 | CIL 表示 | CIL 常量表示法 |
| --- | --- | --- | --- |
| `System.SByte` | `sbyte` | `int8` | `I1` |
| `System.Byte` | `byte` | `unsigned int8` | `U1` |
| `System.Int16` | `short` | `int16` | `I2` |
| `System.UInt16` | `ushort` | `unsigned int16` | `U2` |
| `System.Int32` | `int` | `int32` | `I4` |

| `System.UInt32` | `uint` | `unsigned int32` | `U4` |
| `System.Int64` | `long` | `int64` | `I8` |
| `System.UInt64` | `ulong` | `unsigned int64` | `U8` |
| `System.Char` | `char` | `char` | `CHAR` |
| `System.Single` | `float` | `float32` | `R4` |
| `System.Double` | `double` | `float64` | `R8` |
| `System.Boolean` | `bool` | `bool` | `BOOLEAN` |
| `System.String` | `string` | `string` | 不适用 |
| `System.Object` | `object` | `object` | 不适用 |
| `System.Void` | `void` | `void` | `VOID` |

**注意**

`System.IntPtr` 和 `System.UIntPtr` 类型映射到本机 `int` 和本机 `unsigned int`（了解这一点很有用，因为许多 COM 互操作性和 P/Invoke 场景会广泛使用它们）。

## 在 CIL 中定义类型成员

正如你已经知道的，.NET Core 类型可能支持各种成员。枚举有一组名称-值对。结构和类可以有构造函数、字段、方法、属性、静态成员等等。在本书前 18 章中，你已经看到了前面提到的项的局部 CIL 定义，但无论如何，这里快速回顾一下各种成员如何映射到 CIL 原语。

### 在 CIL 中定义字段数据

枚举、结构和类都可以支持字段数据。在每种情况下，都会使用 `.field` 指令。例如，让我们为 `MyEnum` 枚举骨架注入一些活力，并定义以下三个名称-值对（注意值在括号内指定）：

```
.class public sealed enum MyEnum
{
.field public static literal valuetype
MyNamespace.MyEnum A = int32(0)
.field public static literal valuetype
MyNamespace.MyEnum B = int32(1)
.field public static literal valuetype
MyNamespace.MyEnum C = int32(2)
}
```

位于 .NET Core `System.Enum` 派生类型作用域内的字段使用 `static` 和 `literal` 属性进行限定。正如你所猜测的，这些属性将字段数据设置为可从类型本身访问的固定值（例如，`MyEnum.A`）。

**注意**

分配给枚举值的值也可以使用 `0x` 前缀的十六进制表示。

当然，当你想在类或结构中定义一个字段数据点时，你并不局限于一个公共静态字面量数据点。例如，你可以更新 `MyBaseClass` 以支持两个私有实例级字段数据点，并设置为默认值：

```
.class public MyBaseClass
{
.field private string stringField = "hello!"
.field private int32 intField = int32(42)
}
```

与 C# 一样，类字段数据将自动初始化为适当的默认值。如果你希望允许对象用户在创建时为每个私有字段数据点提供自定义值，你（当然）需要创建自定义构造函数。

### 在 CIL 中定义类型构造函数

CTS 支持实例级和类级（静态）构造函数。在 CIL 中，实例级构造函数使用 `.ctor` 标记表示，而静态级构造函数通过 `.cctor`（类构造函数）表示。这两个 CIL 标记都必须使用 `rtspecialname`（返回类型特殊名称）和 `specialname` 属性进行限定。简而言之，这些属性用于标识一个特定的 CIL 标记，该标记可以被给定的 .NET Core 语言以独特的方式处理。例如，在 C# 中，构造函数不定义返回类型；然而，在 CIL 中，构造函数的返回值确实是 `void`。

```
.class public MyBaseClass
{
.field private string stringField
.field private int32 intField
.method public hidebysig specialname rtspecialname
instance void .ctor(string s, int32 i) cil managed
{
// TODO: 添加实现代码...
}
}
```

请注意，`.ctor` 指令已使用 `instance` 属性进行限定（因为它不是静态构造函数）。`cil managed` 属性表示此方法的作用域包含 CIL 代码，而不是非托管代码，非托管代码可能在平台调用请求期间使用。

### 在 CIL 中定义属性

属性和方法也有特定的 CIL 表示形式。举例来说，如果 `MyBaseClass` 被更新以支持一个名为 `TheString` 的公共属性，你需要编写以下 CIL（再次注意 `specialname` 属性的使用）：

```
.class public MyBaseClass
{
...
.method public hidebysig specialname
instance string get_TheString() cil managed
{
// TODO: 添加实现代码...
}
.method public hidebysig specialname
instance void set_TheString(string 'value') cil managed
{
// TODO: 添加实现代码...
}
.property instance string TheString()
{
.get instance string
MyNamespace.MyBaseClass::get_TheString()
.set instance void
MyNamespace.MyBaseClass::set_TheString(string)
}
}
```

在 CIL 中，一个属性映射到一对以 `get_` 和 `set_` 为前缀的方法。`.property` 指令利用相关的 `.get` 和 `.set` 指令，将属性语法映射到正确的“特殊命名”方法。

> **注意**
> 请注意，属性 `set` 方法的传入参数被放在单引号中，这表示在方法作用域内赋值运算符右侧要使用的标记名称。

### 定义成员参数

简而言之，在 CIL 中指定参数与在 C# 中（或多或少）相同。例如，每个参数通过指定其数据类型，后跟参数名称来定义。此外，与 C# 一样，CIL 提供了一种定义输入、输出和按引用传递参数的方法。同样，CIL 允许你定义参数数组参数（即 C# 的 `params` 关键字）以及可选参数。

为了说明在原始 CIL 中定义参数的过程，假设你想构建一个方法，该方法接受一个 `int32`（按值传递）、一个 `int32`（按引用传递）、一个 `[mscorlib]System.Collection.ArrayList` 以及一个输出参数（类型为 `int32`）。用 C# 表示，这个方法大致如下：

```
public static void MyMethod(int inputInt,
ref int refInt, ArrayList ar, out int outputInt)
{
outputInt = 0; // 只是为了满足 C# 编译器...
}
```

如果你将此方法映射为 CIL 术语，你会发现 C# 的引用参数用后缀在参数底层数据类型（`int32&`）上的与符号（`&`）标记。

输出参数也使用 `&` 后缀，但它们进一步使用 CIL 的 `[out]` 标记进行限定。还要注意，如果参数是引用类型（本例中为 `[mscorlib]System.Collections.ArrayList` 类型），则 `class` 标记会作为数据类型的前缀（不要与 `.class` 指令混淆！）。

```
.method public hidebysig static void MyMethod(int32 inputInt,
int32& refInt,
class [System.Runtime.Extensions]System.Collections.ArrayList ar,
[out] int32& outputInt) cil managed
{
...
}
```

### 检查 CIL 操作码

本章你将学习的 CIL 代码的最后一个方面涉及各种操作码的作用。回顾一下，操作码只是一个 CIL 标记，用于构建给定成员的实现逻辑。完整的 CIL 操作码集合（相当庞大）可以分为以下几大类：

-   控制程序流程的操作码

-   计算表达式的操作码

-   访问内存中值（通过参数、局部变量等）的操作码

# 为了深入了解通过 CIL 实现成员的世界，表 19-4 定义了一些与成员实现逻辑直接相关的更有用的操作码，并按相关功能分组。

## 表 19-4. 各种特定于实现的 CIL 操作码

| 操作码 | 含义 |
| --- | --- |
| `add`, `sub`, `mul`, `div`, `rem` | 这些 CIL 操作码允许你对两个值进行加、减、乘、除运算（`rem` 返回除法运算的余数）。 |
| `and`, `or`, `not`, `xor` | 这些 CIL 操作码允许你对两个值执行按位运算。 |
| `ceq`, `cgt`, `clt` | 这些 CIL 操作码允许你以多种方式比较栈上的两个值。以下是一些示例：`ceq`：比较是否相等；`cgt`：比较是否大于；`clt`：比较是否小于。 |
| `box`, `unbox` | 这些 CIL 操作码用于在引用类型和值类型之间进行转换。 |
| `ret` | 此 CIL 操作码用于退出方法并向调用者返回值（如果需要）。 |
| `beq`, `bgt`, `ble`, `blt`, `switch` | 这些 CIL 操作码（以及许多其他相关操作码）用于控制方法内的分支逻辑。以下是一些示例：`beq`：如果相等则跳转到代码标签；`bgt`：如果大于则跳转到代码标签；`ble`：如果小于或等于则跳转到代码标签；`blt`：如果小于则跳转到代码标签。所有以分支为中心的操作码都要求你指定一个 CIL 代码标签，以便在测试结果为真时跳转。 |
| `call` | 此 CIL 操作码用于调用给定类型上的成员。 |
| `newarr`, `newobj` | 这些 CIL 操作码允许你分别在内存中分配新的数组或新的对象类型。 |

下一大类 CIL 操作码（表 19-5 显示了其中的一个子集）用于将参数加载（压入）到虚拟执行栈上。请注意这些特定于加载的操作码如何采用 `ld`（加载）前缀。

## 表 19-5. CIL 的主要以栈为中心的操作码

| 操作码 | 含义 |
| --- | --- |
| `ldarg`（有多种变体） | 将方法的参数加载到栈上。除了通用的 `ldarg`（它与标识参数的给定索引一起使用）之外，还有许多其他变体。例如，带有数字后缀的 `ldarg` 操作码（`ldarg.0`）硬编码了要加载哪个参数。同样，`ldarg` 操作码的变体允许你使用表 19-4 中所示的 CIL 常量表示法硬编码数据类型（`ldarg_I4`，用于 `int32`），以及数据类型和值（`ldarg_I4_5`，用于加载值为 `5` 的 `int32`）。 |
| `ldc`（有多种变体） | 将一个常量值加载到栈上。 |
| `ldfld`（有多种变体） | 将实例级字段的值加载到栈上。 |
| `ldloc`（有多种变体） | 将局部变量的值加载到栈上。 |
| `ldobj` | 获取基于堆的对象收集的所有值，并将它们放置在栈上。 |
| `ldstr` | 将一个字符串值加载到栈上。 |

除了特定于加载的操作码之外，CIL 还提供了许多*显式*弹出栈顶值的操作码。如本章前几个示例所示，弹出栈顶值通常涉及将该值存储到临时本地存储中以供进一步使用（例如，作为即将进行的方法调用的参数）。鉴于此，请注意许多弹出当前虚拟执行栈顶值的操作码都带有`st`（存储）前缀。表 19-6 重点列出了这些操作码。

## 表 19-6. 各种以弹出为中心的操作码

| 操作码 | 含义 |
| --- | --- |
| `pop` | 移除当前位于计算栈顶的值，但不存储该值 |
| `starg` | 将栈顶的值存储到指定索引的方法参数中 |
| `stloc`（有多种变体） | 从计算栈顶弹出当前值，并将其存储到指定索引的局部变量列表中 |
| `stobj` | 将指定类型的值从计算栈复制到提供的内存地址 |
| `stsfld` | 用计算栈中的值替换静态字段的值 |

请注意，各种 CIL 操作码会*隐式*弹出栈中的值来执行手头的任务。例如，如果你尝试使用`sub`操作码对两个数字进行减法，那么很明显`sub`必须先弹出接下来的两个可用值，然后才能执行计算。计算完成后，结果值（意料之中）会再次被压入栈中。

### `.maxstack`指令

当你使用原始 CIL 编写方法实现时，需要注意一个名为`.maxstack`的特殊指令。顾名思义，`.maxstack` 规定了在方法执行期间，任何时刻可以压入栈中的最大变量数量。好消息是，`.maxstack` 指令有一个默认值（`8`），对于你可能编写的大多数方法来说，这个值应该是安全的。然而，如果你想明确指定，你可以手动计算栈上的局部变量数量并显式定义该值，如下所示：

```
.method public hidebysig instance void
Speak() cil managed
{
// 在此方法的作用域内，栈上恰好有 1 个值（字符串字面量）。
.maxstack 1
ldstr "Hello there..."
call void [mscorlib]System.Console::WriteLine(string)
ret
}
```

### 在 CIL 中声明局部变量

让我们先看看如何声明一个局部变量。假设你想在 CIL 中构建一个名为`MyLocalVariables()`的方法，该方法不接受参数并返回`void`。在该方法内部，你想定义三个类型分别为`System.String`、`System.Int32`和`System.Object`的局部变量。在 C# 中，这个成员看起来如下所示（回想一下，局部作用域的变量不会获得默认值，应在进一步使用前设置初始状态）：

```
public static void MyLocalVariables()
{
string myStr = "CIL code is fun!";
int myInt = 33;
object myObj = new object();
}
```

如果你要直接在 CIL 中构造`MyLocalVariables()`，可以编写以下代码：

```
.method public hidebysig static void
MyLocalVariables() cil managed
{
.maxstack 8
// 定义三个局部变量。
.locals init (string myStr, int32 myInt, object myObj)
// 将一个字符串加载到虚拟执行栈上。
ldstr "CIL code is fun!"
// 弹出当前值并存储到局部变量 [0] 中。
stloc.0
// 加载一个类型为 "i4"（int32 的简写）且值为 33 的常量。
ldc.i4.s 33
// 弹出当前值并存储到局部变量 [1] 中。
stloc.1
// 创建一个新对象并放置到栈上。
newobj instance void [mscorlib]System.Object::.ctor()
// 弹出当前值并存储到局部变量 [2] 中。
stloc.2
ret
}
```

如你所见，在原始 CIL 中分配局部变量的第一步是使用`.locals`指令，该指令与`init`属性配对使用。如你所见，每个变量都由其数据类型和一个可选的变量名标识。定义局部变量后，你可以将值加载到栈上（使用各种以加载为中心的操作码），然后将该值存储到局部变量中（使用各种以存储为中心的操作码）。

### 在 CIL 中将参数映射到局部变量

你已经看到了如何使用`.locals init`指令在原始 CIL 中声明局部变量；但是，你还没有看到如何将传入参数映射到局部方法。考虑以下静态 C# 方法：

```
public static int Add(int a, int b)
{
return a + b;
}
```

这个看似简单的方法在 CIL 方面有很多内容。首先，必须使用`ldarg`（加载参数）操作码将传入的参数（`a`和`b`）压入虚拟执行栈。接下来，将使用`add`操作码弹出栈顶的两个值，计算它们的和，然后将该值再次存储到栈上。最后，通过`ret`操作码弹出这个和并将其返回给调用者。如果你使用`ildasm.exe`反汇编这个 C# 方法，你会发现构建过程注入了许多额外的标记，但 CIL 代码的核心非常简单。

```
.method public hidebysig static int32 Add(int32 a,
int32 b) cil managed
{
.maxstack 2
ldarg.0 // 将 "a" 加载到栈上。
ldarg.1 // 将 "b" 加载到栈上。
add     // 将两个值相加。
ret
}
```

### 隐藏的`this`引用

请注意，两个传入参数（`a`和`b`）在 CIL 代码中是通过它们的索引位置（索引 0 和索引 1）来引用的，因为虚拟执行栈从位置 0 开始索引。

在检查或编写 CIL 代码时，需要注意的一点是，每个接受传入参数的非静态方法都会自动接收一个隐式的额外参数，该参数是对当前对象的引用（类似于 C# 中的`this`关键字）。鉴于此，如果`Add()`方法被定义为*非静态*，如下所示：

# CIL 方法与参数加载

```csharp
// 不再是静态的！
public int Add(int a, int b)
{
    return a + b;
}
```

那么传入的`a`和`b`参数将使用`ldarg.1`和`ldarg.2`（而不是预期的`ldarg.0`和`ldarg.1`操作码）来加载。原因同样是，槽位 0 实际上包含了隐式的`this`引用。请考虑以下伪代码：

```
// 这仅仅是伪代码！
.method public hidebysig static int32 AddTwoIntParams(
    MyClass_HiddenThisPointer this, int32 a, int32 b) cil managed
{
    ldarg.0 // 将 MyClass_HiddenThisPointer 加载到栈上。
    ldarg.1 // 将 "a" 加载到栈上。
    ldarg.2 // 将 "b" 加载到栈上。
    ...
}
```

## CIL 中迭代结构的表示

C# 编程语言中的迭代结构使用 `for`、`foreach`、`while` 和 `do` 关键字表示，每个关键字在 CIL 中都有特定的表示形式。考虑以下经典的 `for` 循环：

```csharp
public static void CountToTen()
{
    for(int i = 0; i < 10; i++)
    {
    }
}
```

现在，你可能还记得，`br` 操作码（`br`、`blt` 等）用于在满足某个条件时控制流程的中断。在此示例中，你设置了一个条件，即当局部变量 `i` 等于或大于 10 时，`for` 循环应跳出其循环。每次循环，`i` 的值都会增加 1，此时会再次评估测试条件。

还要记住，当你使用任何 CIL 分支操作码时，都需要定义一个（或两个）特定的代码标签，用于标记条件为真时要跳转到的位置。基于这些要点，请思考以下通过 `ildasm.exe` 生成的（已编辑的）CIL 代码（包括自动生成的代码标签）：

```
.method public hidebysig static void CountToTen() cil managed
{
    .maxstack 2
    .locals init (int32 V_0, bool V_1)
    IL_0000: ldc.i4.0     // 将此值加载到堆栈上。
    IL_0001: stloc.0      // 将此值存储在索引 "0" 处。
    IL_0002: br.s IL_000b // 跳转到 IL_0008。
    IL_0003: ldloc.0      // 加载索引 0 处的变量值。
    IL_0004: ldc.i4.1     // 将值 "1" 加载到堆栈上。
    IL_0005: add   // 将堆栈上索引 0 处的当前值相加。
    IL_0006: stloc.0
    IL_0007: ldloc.0      // 加载索引 "0" 处的值。
    IL_0008: ldc.i4.s 10  // 将值 "10" 加载到堆栈上。
    IL_0009: clt          // 检查是否小于堆栈上的值
    IL_000a: stloc.1      // 将结果存储在索引 "1" 处
    IL_000b: ldloc.1      // 加载索引 "1" 处的值
    IL_000c: brtrue.s IL_0002 // 如果为真，则跳转回 IL_0002
    IL_000d: ret
}
```

简而言之，这段 CIL 代码首先定义局部 `int32` 并将其加载到堆栈上。此时，你在代码标签 `IL_0008` 和 `IL_0004` 之间来回跳转，每次将 `i` 的值增加 1，并测试 `i` 是否仍小于 10。如果是，则退出该方法。

## CIL 的最终结论

既然你已经了解了从 `*.IL` 文件创建可执行文件的过程，你可能会想“这工作量也太大了”，然后疑惑“这有什么好处呢”。对于绝大多数人来说，你永远不会从 IL 创建 .NET Core 可执行文件。然而，如果你试图深入研究一个没有源代码的程序集，能够理解 IL 会非常有帮助。

话虽如此，也有一些商业项目可以将 .NET Core 程序集逆向工程为源代码。如果你曾经使用过这些工具之一，现在你知道它们是如何工作的了！

## 理解动态程序集

可以肯定的是，用 CIL 构建一个复杂的 .NET Core 应用程序将是一项充满热爱的劳动。一方面，CIL 是一种极具表现力的编程语言，允许你与 CTS 允许的所有编程结构进行交互。另一方面，编写原始的 CIL 是繁琐、易错且痛苦的。虽然知识就是力量，但你可能会想，将 CIL 语法的规则牢记于心到底有多重要。答案是“视情况而定”。可以肯定的是，你大部分的 .NET Core 编程工作都不需要你查看、编辑或编写 CIL 代码。然而，在掌握了 CIL 基础知识之后，你现在可以准备研究动态程序集（相对于静态程序集）的世界以及 `System.Reflection.Emit` 命名空间的作用。

你可能首先会问：“静态程序集和动态程序集之间到底有什么区别？”根据定义，静态程序集是直接从磁盘存储加载的 .NET 二进制文件，这意味着在 CLR 请求它们时，它们位于硬盘驱动器上某个物理文件（或者在多文件程序集的情况下可能是一组文件）中。正如你可能猜到的，每次编译 C# 源代码时，最终都会得到一个静态程序集。

另一方面，动态程序集是在内存中即时创建的，使用的是 `System.Reflection.Emit` 命名空间提供的类型。`System.Reflection.Emit` 命名空间使得在运行时创建程序集及其模块、类型定义和 CIL 实现逻辑成为可能。完成这些操作后，你可以自由地将内存中的二进制文件保存到磁盘。当然，这会生成一个新的静态程序集。可以肯定的是，使用 `System.Reflection.Emit` 命名空间构建动态程序集的过程确实需要对 CIL 操作码的本质有一定程度的理解。

尽管创建动态程序集是一项相当高级（且不常见）的编程任务，但它们在各种情况下都很有用。以下是一个示例：

- 你正在构建一个 .NET 编程工具，需要根据用户输入按需生成程序集。
- 你正在构建一个程序，需要根据获取的元数据，在运行时动态生成远程类型的代理。
- 你想要加载一个静态程序集，并动态地将新类型插入到二进制映像中。

话虽如此，让我们来看看 `System.Reflection.Emit` 中的类型。

### 探索 System.Reflection.Emit 命名空间

创建动态程序集需要你对 CIL 操作码有一定的熟悉程度，但 `System.Reflection.Emit` 命名空间的类型会尽可能地隐藏 CIL 的复杂性。例如，你无需直接指定定义类类型所需的 CIL 指令和属性，而可以简单地使用 `TypeBuilder` 类。同样，如果你想定义一个新的实例级构造函数，你无需发出 `specialname`、`rtspecialname` 或 `.ctor` 标记；相反，你可以使用 `ConstructorBuilder`。表 19-7 记录了 `System.Reflection.Emit` 命名空间的关键成员。

**表 19-7.** `System.Reflection.Emit` 命名空间的选定成员

| 成员 | 含义 |
| --- | --- |
| `AssemblyBuilder` | 用于在运行时创建程序集（`*.dll` 或 `*.exe`）。`*.exe` 必须调用 `ModuleBuilder.SetEntryPoint()` 方法来设置作为模块入口点的方法。如果未指定入口点，将生成 `*.dll`。 |
| `ModuleBuilder` | 用于定义当前程序集中的模块集。 |
| `EnumBuilder` | 用于创建 .NET 枚举类型。 |
| `TypeBuilder` | 可用于在运行时在模块内创建类、接口、结构和委托。 |
| `MethodBuilder`、`LocalBuilder`、`PropertyBuilder`、`FieldBuilder`、`ConstructorBuilder`、`CustomAttributeBuilder`、`ParameterBuilder`、`EventBuilder` | 用于在运行时创建类型成员（例如方法、局部变量、属性、构造函数和属性）。 |
| `ILGenerator` | 将 CIL 操作码发射到给定的类型成员中。 |
| `OpCodes` | 提供映射到 CIL 操作码的众多字段。此类型与 `System.Reflection.Emit.ILGenerator` 的各种成员结合使用。 |

通常，`System.Reflection.Emit` 命名空间的类型允许你在构建动态程序集的过程中以编程方式表示原始的 CIL 标记。你将在接下来的示例中看到其中许多成员；不过，`ILGenerator` 类型值得立即研究一下。

### System.Reflection.Emit.ILGenerator 的作用

# ILGenerator 类型概述

顾名思义，`ILGenerator` 类型的作用是将 CIL 操作码注入到给定的类型成员中。但是，你不能直接创建 `ILGenerator` 对象，因为该类型没有公共构造函数；相反，你需要通过调用以构建器为中心的类型（例如 `MethodBuilder` 和 `ConstructorBuilder` 类型）的特定方法来获取 `ILGenerator` 类型。示例如下：

```csharp
// 从名为 "myCtorBuilder" 的 ConstructorBuilder 对象获取 ILGenerator。
ConstructorBuilder myCtorBuilder = /* */;
ILGenerator myCILGen = myCtorBuilder.GetILGenerator();
```

一旦你拥有了一个 `ILGenerator`，你就可以使用任意数量的方法来发出原始的 CIL 操作码。表 19-8 记录了 `ILGenerator` 的部分（而非全部）方法。

**表 19-8.** `ILGenerator` 的各种方法

| 方法 | 含义 |
| --- | --- |
| `BeginCatchBlock()` | 开始一个 `catch` 块 |
| `BeginExceptionBlock()` | 开始一个异常的作用域 |
| `BeginFinallyBlock()` | 开始一个 `finally` 块 |
| `BeginScope()` | 开始一个词法作用域 |
| `DeclareLocal()` | 声明一个局部变量 |
| `DefineLabel()` | 声明一个新标签 |
| `Emit()` | 被多次重载，允许你发出 CIL 操作码 |
| `EmitCall()` | 将 `call` 或 `callvirt` 操作码推入 CIL 流 |
| `EmitWriteLine()` | 发出对 `Console.WriteLine()` 的调用，并附带不同类型的值 |
| `EndExceptionBlock()` | 结束一个异常块 |
| `EndScope()` | 结束一个词法作用域 |
| `ThrowException()` | 发出指令以抛出异常 |
| `UsingNamespace()` | 指定用于评估当前活动词法作用域的局部变量和监视的命名空间 |

`ILGenerator` 的关键方法是 `Emit()`，它与 `System.Reflection.Emit.OpCodes` 类类型协同工作。正如本章前面提到的，该类型公开了许多只读字段，这些字段映射到原始的 CIL 操作码。这些成员的完整集合都在在线帮助文档中，你将在后续页面中看到各种示例。

## 发出动态程序集

为了说明在运行时定义 .NET Core 程序集的过程，让我们逐步完成创建单文件动态程序集的过程。此程序集中包含一个名为 `HelloWorld` 的类。`HelloWorld` 类支持一个默认构造函数和一个自定义构造函数，用于为 `string` 类型的私有成员变量（`theMessage`）赋值。此外，`HelloWorld` 还支持一个名为 `SayHello()` 的公共实例方法（用于向标准 I/O 流打印问候语）和另一个名为 `GetMsg()` 的实例方法（用于返回内部的私有字符串）。实际上，你将通过编程方式生成以下类类型：

```csharp
// 此类将在运行时使用 System.Reflection.Emit 创建。
public class HelloWorld
{
    private string theMessage;
    HelloWorld() {}
    HelloWorld(string s) {theMessage = s;}
    public string GetMsg() {return theMessage;}
    public void SayHello()
    {
        System.Console.WriteLine("Hello from the HelloWorld class!");
    }
}
```

假设你已经创建了一个名为 `DynamicAsmBuilder` 的新控制台应用程序项目，并添加了 `System.Reflection.Emit` NuGet 包。接下来，导入 `System.Reflection` 和 `System.Reflection.Emit` 命名空间。在 `Program` 类中定义一个名为 `CreateMyAsm()` 的静态方法。此单一方法负责以下事项：

*   定义动态程序集的特性（名称、版本等）
*   实现 `HelloClass` 类型
*   将 `AssemblyBuilder` 返回给调用方法

以下是完整的代码，随后进行分析：

# 动态程序集创建示例

```csharp
public static AssemblyBuilder CreateMyAsm()
{
    // 建立程序集的一般特性。
    AssemblyName assemblyName = new AssemblyName
    {
        Name = "MyAssembly",
        Version = new Version("1.0.0.0")
    };
    // 创建新程序集。
    var builder = AssemblyBuilder.DefineDynamicAssembly(
        assemblyName,AssemblyBuilderAccess.Run);
    // 定义模块的名称。
    ModuleBuilder module =
        builder.DefineDynamicModule("MyAssembly");
    // 定义一个名为 "HelloWorld" 的公共类。
    TypeBuilder helloWorldClass =
        module.DefineType("MyAssembly.HelloWorld",
            TypeAttributes.Public);
    // 定义一个名为 "theMessage" 的私有 String 变量。
    FieldBuilder msgField = helloWorldClass.DefineField(
        "theMessage",
        Type.GetType("System.String"),
        attributes: FieldAttributes.Private);
    // 创建自定义构造函数。
    Type[] constructorArgs = new Type[1];
    constructorArgs[0] = typeof(string);
    ConstructorBuilder constructor =
        helloWorldClass.DefineConstructor(
            MethodAttributes.Public,
            CallingConventions.Standard,
            constructorArgs);
    ILGenerator constructorIl = constructor.GetILGenerator();
    constructorIl.Emit(OpCodes.Ldarg_0);
    Type objectClass = typeof(object);
    ConstructorInfo superConstructor =
        objectClass.GetConstructor(new Type[0]);
    constructorIl.Emit(OpCodes.Call, superConstructor);
    constructorIl.Emit(OpCodes.Ldarg_0);
    constructorIl.Emit(OpCodes.Ldarg_1);
    constructorIl.Emit(OpCodes.Stfld, msgField);
    constructorIl.Emit(OpCodes.Ret);
    // 创建默认构造函数。
    helloWorldClass.DefineDefaultConstructor(
        MethodAttributes.Public);
    // 现在创建 GetMsg() 方法。
    MethodBuilder getMsgMethod = helloWorldClass.DefineMethod(
        "GetMsg",
        MethodAttributes.Public,
        typeof(string),
        null);
    ILGenerator methodIl = getMsgMethod.GetILGenerator();
    methodIl.Emit(OpCodes.Ldarg_0);
    methodIl.Emit(OpCodes.Ldfld, msgField);
    methodIl.Emit(OpCodes.Ret);
    // 创建 SayHello 方法。
    MethodBuilder sayHiMethod = helloWorldClass.DefineMethod(
        "SayHello", MethodAttributes.Public, null, null);
    methodIl = sayHiMethod.GetILGenerator();
    methodIl.EmitWriteLine("Hello from the HelloWorld class!");
    methodIl.Emit(OpCodes.Ret);
    // "烘焙" HelloWorld 类。
    // （烘焙是发出类型的正式术语。）
    helloWorldClass.CreateType();
    return builder;
}
```

## 发出程序集和模块集

方法体首先使用 `AssemblyName` 和 `Version` 类型（定义在 `System.Reflection` 命名空间中）建立程序集的最小特性集。接下来，通过静态方法 `AssemblyBuilder.DefineDynamicAssembly()` 获取一个 `AssemblyBuilder` 类型。

调用 `DefineDynamicAssembly()` 时，必须指定要定义的程序集的访问模式，最常见的值如表 19-9 所示。

**表 19-9.** `AssemblyBuilderAccess` 枚举的常用值

| 值 | 含义 |
| --- | --- |
| `RunAndCollect` | 程序集将在不再可访问时立即卸载并回收其内存。 |
| `Run` | 表示动态程序集可以在内存中执行，但不能保存到磁盘。 |

下一个任务是为你的新程序集定义模块集（及其名称）。一旦 `DefineDynamicModule()` 方法返回，你将获得一个有效的 `ModuleBuilder` 类型的引用。

```csharp
// 创建新程序集。
var builder = AssemblyBuilder.DefineDynamicAssembly(
    assemblyName,AssemblyBuilderAccess.Run);
```

## `ModuleBuilder` 类型的作用

`ModuleBuilder` 是在开发动态程序集时使用的关键类型。正如你所料，`ModuleBuilder` 支持许多成员，允许你定义给定模块中包含的类型集（类、接口、结构等）以及其中包含的嵌入资源集（字符串表、图像等）。表 19-10 描述了其中两个以创建为中心的方法。（请注意，每个方法都会返回一个与你想要构造的类型相关的类型。）

**表 19-10.** `ModuleBuilder` 类型的部分成员

| 方法 | 含义 |
| --- | --- |
| `DefineEnum()` | 用于发出一个 .NET 枚举定义 |
| `DefineType()` | 构造一个 `TypeBuilder`，它允许你定义值类型、接口和类类型（包括委托） |

`ModuleBuilder` 类中需要了解的关键成员是 `DefineType()`。除了指定类型的名称（通过一个简单的字符串）之外，你还需要使用 `System.Reflection.TypeAttributes` 枚举来描述类型本身的格式。表 19-11 列出了 `TypeAttributes` 枚举中的一些（但不是全部）关键成员。

**表 19-11.** `TypeAttributes` 枚举的部分成员

| 成员 | 含义 |
| --- | --- |
| `Abstract` | 指定该类型是抽象的 |
| `Class` | 指定该类型是一个类 |
| `Interface` | 指定该类型是一个接口 |
| `NestedAssembly` | 指定该类是嵌套的，具有程序集可见性，因此只能由其程序集内部的方法访问 |
| `NestedFamANDAssem` | 指定该类是嵌套的，具有程序集和家族可见性，因此只能由其家族和程序集交集内的方法访问 |
| `NestedFamily` | 指定该类是嵌套的，具有家族可见性，因此只能由其自身类型及其任何子类型中的方法访问 |
| `NestedFamORAssem` | 指定该类是嵌套的，具有家族或程序集可见性，因此只能由其家族和程序集并集内的方法访问 |
| `NestedPrivate` | 指定该类是嵌套的，具有私有可见性 |
| `NestedPublic` | 指定该类是嵌套的，具有公共可见性 |

# CIL与动态程序集

| `NotPublic` | 指定该类不是公共的 |
| `Public` | 指定该类是公共的 |
| `Sealed` | 指定该类是具体的，不能被扩展 |
| `Serializable` | 指定该类可以被序列化 |

### 发出 `HelloClass` 类型和字符串成员变量

现在你已经对 `ModuleBuilder.CreateType()` 方法的作用有了更好的理解，让我们来看看如何发出公共的 `HelloWorld` 类类型和私有的字符串变量。

```
// 定义一个名为 "HelloWorld" 的公共类。
TypeBuilder helloWorldClass =
module.DefineType("MyAssembly.HelloWorld",
TypeAttributes.Public);
// 定义一个名为 "theMessage" 的私有 String 变量。
FieldBuilder msgField = helloWorldClass.DefineField(
"theMessage",
Type.GetType("System.String"),
attributes: FieldAttributes.Private);
```

请注意 `TypeBuilder.DefineField()` 方法如何提供对 `FieldBuilder` 类型的访问。`TypeBuilder` 类还定义了其他方法，这些方法提供对其他“构建器”类型的访问。例如，`DefineConstructor()` 返回一个 `ConstructorBuilder`，`DefineProperty()` 返回一个 `PropertyBuilder`，等等。

### 发出构造函数

如前所述，`TypeBuilder.DefineConstructor()` 方法可用于为当前类型定义一个构造函数。然而，在实现 `HelloClass` 的构造函数时，你需要将原始的 CIL 代码注入到构造函数体中，该代码负责将传入的参数赋值给内部的私有字符串。要获取 `ILGenerator` 类型，你需要从你所引用的相应“构建器”类型（在本例中是 `ConstructorBuilder` 类型）调用 `GetILGenerator()` 方法。

`ILGenerator` 类的 `Emit()` 方法是负责将 CIL 放入成员实现中的实体。`Emit()` 本身频繁使用 `OpCodes` 类类型，该类使用只读字段公开 CIL 的操作码集。例如，`OpCodes.Ret` 表示方法调用的返回，`OpCodes.Stfld` 用于对成员变量进行赋值，`OpCodes.Call` 用于调用给定的方法（在本例中是基类构造函数）。话虽如此，请思考以下构造函数逻辑：

```
// 创建接受单个字符串参数的自定义构造函数。
Type[] constructorArgs = new Type[1];
constructorArgs[0] = typeof(string);
ConstructorBuilder constructor =
helloWorldClass.DefineConstructor(
MethodAttributes.Public,
CallingConventions.Standard,
constructorArgs);
// 将必要的 CIL 代码发出到构造函数中
ILGenerator constructorIl = constructor.GetILGenerator();
constructorIl.Emit(OpCodes.Ldarg_0);
Type objectClass = typeof(object);
ConstructorInfo superConstructor =
objectClass.GetConstructor(new Type[0]);
constructorIl.Emit(OpCodes.Call, superConstructor);
// 将 this 指针加载到堆栈上
constructorIl.Emit(OpCodes.Ldarg_0);
constructorIl.Emit(OpCodes.Ldarg_1);
// 将参数加载到虚拟堆栈并存储到 msgField 中
constructorIl.Emit(OpCodes.Stfld, msgField);
constructorIl.Emit(OpCodes.Ret);
```

现在，你很清楚，一旦为类型定义了自定义构造函数，默认构造函数就会被静默移除。要重新定义无参数构造函数，只需按如下方式调用 `TypeBuilder` 类型的 `DefineDefaultConstructor()` 方法：

```
// 创建默认构造函数。
helloWorldClass.DefineDefaultConstructor(
MethodAttributes.Public);
```

### 发出 `SayHello()` 方法

最后但同样重要的是，让我们检查一下发出 `SayHello()` 方法的过程。第一个任务是从 `helloWorldClass` 变量中获取一个 `MethodBuilder` 类型。完成此操作后，你定义该方法并获取底层的 `ILGenerator` 来注入 CIL 指令，如下所示：

```
// 创建 SayHello 方法。
MethodBuilder sayHiMethod = helloWorldClass.DefineMethod(
"SayHello", MethodAttributes.Public, null, null);
methodIl = sayHiMethod.GetILGenerator();
// 写入控制台
methodIl.EmitWriteLine("Hello from the HelloWorld class!");
methodIl.Emit(OpCodes.Ret);
```

这里你建立了一个公共方法（`MethodAttributes.Public`），它不接受任何参数且不返回任何内容（由 `DefineMethod()` 调用中包含的 null 条目标记）。还要注意 `EmitWriteLine()` 调用。`ILGenerator` 类的这个辅助成员可以轻松地将一行文本自动写入标准输出。

### 使用动态生成的程序集

既然已经具备了创建程序集的逻辑，接下来只需执行生成的代码即可。`Main()` 方法中的逻辑会调用 `CreateMyAsm()` 方法，并获取所创建 `AssemblyBuilder` 的引用。

接下来，你将通过后期绑定（参见第 17 章）来创建 `HelloWorld` 类的实例，并与其成员进行交互。请按如下方式更新你的 `Main()` 方法：

```
static void Main(string[] args)
{
Console.WriteLine("***** 神奇的动态程序集生成器应用 *****");
// 使用辅助函数创建程序集生成器。
AssemblyBuilder builder = CreateMyAsm();
// 获取 HelloWorld 类型。
Type hello = builder.GetType("MyAssembly.HelloWorld");
// 创建 HelloWorld 实例并调用正确的构造函数。
Console.Write("-> 输入要传递给 HelloWorld 类的消息：");
string msg = Console.ReadLine();
object[] ctorArgs = new object[1];
ctorArgs[0] = msg;
object obj = Activator.CreateInstance(hello, ctorArgs);
// 调用 SayHello 并显示返回的字符串。
Console.WriteLine("-> 通过后期绑定调用 SayHello()。");
MethodInfo mi = hello.GetMethod("SayHello");
mi.Invoke(obj, null);
// 调用方法。
mi = hello.GetMethod("GetMsg");
Console.WriteLine(mi.Invoke(obj, null));
}
```

实际上，你刚刚创建了一个能够在运行时创建并执行 .NET Core 程序集的 .NET Core 程序集！至此，我们对 CIL 和动态程序集角色的探讨就告一段落了。希望本章能加深你对 .NET Core 类型系统、CIL 语法和语义，以及 C# 编译器在编译时如何处理代码的理解。

## 本章小结

本章概述了 CIL 的语法和语义。与 C# 等高级托管语言不同，CIL 不仅定义了一组关键字，还提供了指令（用于定义程序集及其类型的结构）、特性（用于进一步限定给定指令）和操作码（用于实现类型成员）。

你了解了一些以 CIL 为核心的编程工具，并学习了如何使用往返工程通过新的 CIL 指令来修改 .NET 程序集的内容。之后，你花时间学习了如何建立当前（及被引用）程序集、命名空间、类型和成员。最后，我通过一个简单的示例，演示了如何仅使用 CIL、命令行工具和一点手动操作来构建 .NET 代码库和可执行文件。

最后，你初步了解了创建`动态程序集`的过程。利用 `System.Reflection.Emit` 命名空间，可以在运行时于内存中定义一个 .NET Core 程序集。正如你所亲身体验到的，使用这个特定的 API 需要你对 CIL 代码的语义有相当详细的了解。虽然构建动态程序集对于大多数 .NET Core 应用程序来说并非常见任务，但对于那些需要构建支持工具和其他编程实用程序的人来说，它可能会非常有用。