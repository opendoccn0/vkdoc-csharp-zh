# 15. 调试与诊断

在应用程序开发过程中，即使应用正在测试或已投入生产，你通常也会遇到因逻辑或运行时错误导致的意外问题，并且你可能希望监控应用程序的运行状况，或收集识别错误或缺陷所需的额外信息。为了处理此类问题、识别并修复错误，或监控应用程序的健康状况，C# 和 Microsoft Visual Studio 在这方面为我们提供了用于调试和诊断的类与工具。

在本章中，我们将学习：

1. 调试
2. 编译器指令
3. 生成类型
4. 诊断
5. 日志记录与跟踪
6. 性能分析与性能计数器

我们将理解这些主要概念及其子概念（如下所述），这些概念对于调试和诊断非常有用。

## 调试

调试是识别并移除应用程序中错误的过程。它就像在你面前虚拟执行代码，你可以看到代码中发生的变化。Visual Studio 提供了与此类虚拟代码执行交互的功能，你可以观察执行过程和发生的变化，并执行其他提供的功能，如“断点”、“逐过程”和“逐语句”等。你面前发生的变化有助于识别错误或逻辑错误，因为你可以看到值的变化是否符合要求，最终识别出错误，并在停止调试过程后进行修正。

你可以通过在 Visual Studio 中按 `F11` 来启动应用程序的调试过程，或者设置断点从特定位置开始调试。

图 15-1 展示了简单代码的调试过程：

![A430224_1_En_15_Fig1_HTML.jpg](img/A430224_1_En_15_Fig1_HTML.jpg)

图 15-1. 调试

例如，我们有一个场景，其中必须打印出“Control should be here”这一行。为此，`age` 的值必须为 10，但实际赋的值是 10，然而开发者错误地将 `age` 的检查条件设为了 15 而不是 10；因此，他/她无法理解为什么“Control should be here”没有被打印出来。在这种情况下，开发者将通过按 `F11` 或通过将光标放在特定位置并按 `F9` 标记断点来调试代码，以查找错误或失误，从而确定问题发生的位置，或者代码在哪个条件下未按预期运行。在调试过程中，他/她可以通过将鼠标悬停在变量上来观察变化，如上图所示。在上图中，当开发者将鼠标悬停在 `age` 变量上时（显示 `age=10`，开发者立刻知道 `age` 的值是 10），这就是条件判断错误的原因。现在错误已被识别。识别后，他/她就知道问题出在哪里，然后能够修正它。

调试是逐行（逐步）进行的。你可以执行其他功能来遍历代码，例如逐过程、逐语句和跳出。

Visual Studio 提供了许多与调试相关的功能。它们的详细信息不在 70-483 考试范围内。你可以从以下链接找到更多详细信息：

[`csharp.net-tutorials.com/debugging/introduction/`](http://csharp.net-tutorials.com/debugging/introduction/)

### 选择合适的生成类型

Visual Studio 中的项目有两种默认生成配置。当你生成项目时，会使用所选配置中的设置。你也可以定义自己的生成配置。默认配置是：

1. **调试模式**：在此配置模式下，会创建额外的代码信息，这有助于调试过程。在此模式下，代码不会进行优化。此模式通常在开发期间用于调试目的。
2. **发布模式**：在此配置模式下，代码会被优化，并且不会为调试目的生成额外代码；因此无法在此模式下进行调试，通常用于项目的最终生成。

清单 15-1 说明了两种配置模式之间的区别。

代码片段

```
int age = 10;
if (age == 10)
{
    Debug.Write("Condition is True");
    Console.WriteLine("Age is: " + age);
}
else
{
    Debug.Write("Condition is False");
    Console.WriteLine("Age is: " + 0);
}
```

清单 15-1. 一个说明两种配置之间差异的简单程序。

当此代码在“生成”模式下执行时，“Condition is True”会输出到“输出窗口”（Visual Studio 中的一个工具窗口），而“Age is: 10”会输出到控制台屏幕。`Debug` 是一个在“调试模式”下用于调试代码以报告错误的类，并且只能在“调试”模式下执行或生成。该类的详细信息将在“诊断”主题中解释。

![A430224_1_En_15_Fig3_HTML.jpg](img/A430224_1_En_15_Fig3_HTML.jpg)

图 15-3. 控制台输出

![A430224_1_En_15_Fig2_HTML.jpg](img/A430224_1_En_15_Fig2_HTML.jpg)

图 15-2. 输出窗口结果

当相同的代码在“发布”模式下执行时，它不会在输出窗口中输出“Condition is True”，因为 `Debug` 类及其函数会被发布模式忽略或移除，并通过优化来执行剩余的代码。“Age is: 10”会输出到控制台屏幕。

**注意**：在发布配置中，大量代码可能会被移除或重写；这就是为什么发布模式比调试模式更快，并且在性能方面更好的原因。它主要用于生产环境。

### 创建和管理编译器指令

C# 支持编译器指令或预处理器编译器指令，这些指令是给编译器的指示，有助于编译过程。这些指令告诉编译器如何处理代码。通常，它们用于辅助条件编译。在 C# 中，它们不像 C 或 C++ 那样用于创建宏（代码片段）。

指令以 `#` 开头，并且不以分号结尾，因为它们不是语句。一行只能有一个预处理器指令。

C# 提供了以下指令供使用：

**表 15-1.** 编译器指令

| 指令 | 描述 |
| --- | --- |
| `#define` | `#define` 指令用于定义一个符号，该符号可以是一个字符或字符序列。 |
| `#undef` | `#undef` 指令用于取消定义已通过 `#define` 指令或在编译器选项中定义的符号。它必须位于非指令代码的顶部。 |
| `#if` | `#if` 指令用于评估已定义的符号，如果发现该符号已定义，则执行其代码。此指令后必须紧跟 `#endif` 指令。 |
| `#else` | `#else` 用于与 `#if` 或 `#elif` 创建复合指令，并在 `#if` 或 `#elif` 为 false 时执行其代码。 |
| `#elif` | `#elif` 指令也与 `#if` 或 `#elif` 创建复合指令，并在其条件或符号为 true 时执行其代码。 |
| `#endif` | 此指令与 `#if` 指令一起使用，用于指示条件指令的结束。 |
| `#error` | `#error` 指令用于从代码中的特定位置生成错误。 |
| `#warning` | 其用法与 `#error` 指令相同，但生成一级警告。 |
| `#line` | `#line` 指令用于修改编译器的现有行号以及错误和警告的输出文件名。 |

#### `#define`

它仅用于定义一个符号。你不能使用 `#define` 指令为已定义的符号赋值。符号通常是用于 `#if` 或 `#elif` 中测试编译条件的条件。

> **注意**
>
> `#define` 指令必须位于文件的顶部。

以下代码片段展示了如何定义一个符号：

```
#define Hamza
```

符号名称和变量名称之间不应存在冲突。

你也可以通过导航到项目属性并在编译器选项中定义一个符号：

![A430224_1_En_15_Fig4_HTML.jpg](img/A430224_1_En_15_Fig4_HTML.jpg)

**图 15-4.** 项目属性

> **注意**
>
> 在 C# 中，你不能像在 C++ 中那样使用 `#define` 指令定义常量。

#### `#if`、`#elif`、`#else` 和 `#endif`

这些指令被称为条件指令。`#if` 或 `#elif` 用于评估使用 `#define` 指令或在编译器选项中定义的符号或条件。`#if` 指令基于布尔值操作，检查符号或条件是否已定义（true）或未定义（false），并据此执行其代码。`#if` 指令必须以 `#endif` 指令结束。

清单 15-2 展示了如何使用 `#if` 和 `#endif` 指令。

**代码片段**

```
#define hamza
using System;
namespace BookSnippets
{
class Program
{
static void Main(string[] args)
{
#if hamza
Console.WriteLine("hamza (Symbol) is defined");
#elif ali
Console.WriteLine("ali (symbol) is defined");
#else
Console.WriteLine("No Symbol Defined");
#endif
Console.ReadLine();
}
}
}
```

**清单 15-2.** `#if` 和 `#endif` 指令

`#if` 或 `#elif` 指令评估布尔值或已定义的符号以决定是否继续。如果定义了符号，意味着布尔值为 true，`#if` 或 `#elif` 指令将执行其主体。如果没有定义任何符号，则将执行 `#else` 的主体。

条件指令中可以使用以下运算符：

1. `==`

2. `!=`

3. `&&`

4. `||`

你可以从以下链接查看并了解 C# 中预处理器指令的完整列表：[`https://msdn.microsoft.com/en-us/library/ed8yd1ha.aspx`](https://msdn.microsoft.com/en-us/library/ed8yd1ha.aspx)

#### `#error`

`#error` 通常用于条件指令中。此指令在特定位置生成特定错误，并显示在“错误列表”（Visual Studio 中的工具窗口）中。以下代码片段展示了如何使用 `#error` 指令：

```
#if hamza
Console.WriteLine("hamza (Symbol) is defined");
#else
Console.WriteLine("No Symbol Defined");
#error No Symbol Defined
#endif
```

“错误列表”窗口会显示错误“No Symbol Defined”以及行号和文件名等信息。

![A430224_1_En_15_Fig5_HTML.jpg](img/A430224_1_En_15_Fig5_HTML.jpg)

**图 15-5.** 错误列表

此指令生成用户定义的错误。`#warning` 指令的使用方式相同。

#### `#line`

你可以使用此指令重新编号编译器的行号，指定一个行号，并可选地通过提供代码所在文件的名称（字符串格式）来重命名文件名。你还可以通过 `#line hidden` 隐藏行号（这将使后续行对调试器隐藏），并通过使用 `#line default` 恢复为正常的行号行为。

它可用于调试，当你希望跳转到特定行号或跳过该行号时。你也可以使用此指令显示带有自定义行号的自定义警告，例如，如果你有一个值需要验证，当其验证失败时，你可以按照自己的意愿输出带有定义行号的消息（你认为在开发过程中应该在该行号显示警告）。

清单 15-3 展示了如何使用 `#line` 指令及其行为：

**代码片段**

```
static void Main(string[] args)
{
Console.WriteLine("Default/Normal Line No")
#line 100
Console.WriteLine("Override Line No");
#line hidden
Console.WriteLine("Hidden Line No");
#line default
Console.WriteLine("Default/Noraml Line No");
}
```

**清单 15-3.** `#line` 指令

按 `F11` 键调试此代码，你将逐行移动，但调试器不会遇到以下语句 `Console.WriteLine("Hidden Line No");`，因为其行号已被隐藏；这就是为什么调试器会跳过它，并移动到第 101 行（如果有的话），然后导航回默认行为。

### 理解 PDB 和符号

程序数据库文件 (PDB) 是在编译代码或项目时，根据您创建的项目名称生成的文件，扩展名为 `.pdb`。PDB 文件包含有关代码或程序的信息，供调试器用于调试目的。它存储了模块（DLL 或 EXE）中所有符号的列表，以及它们被声明的行号和存储的地址。这些信息有助于在特定位置进行调试或抛出错误。

可以通过项目属性来控制 PDB 文件中包含的信息。为此，请右键单击项目并选择“属性”。在“生成”选项卡中，单击“高级”按钮。将打开一个对话框，您可以在其中指定 PDB 文件中包含的信息；要使用“调试信息”，请下拉选择“完整”或“仅限 PDB”。

“完整”选项是调试模式下 PDB 文件的默认选择，“仅限 PDB”是发布模式下的选择。这两个“调试信息”选项控制存储在 PDB 文件中用于调试的程序或代码的信息。“调试信息”还有一个可用选项是“无”，它不会生成 PDB 文件，因此即使选择“无”并在调试模式下，也无法调试代码。

当您为“调试信息”选择“完整”选项（这是调试模式下的默认选择）时，会生成一个 PDB 文件，并且程序集包含调试信息；但对于“仅限 PDB”选择，会生成一个 PDB 文件，但程序集未做修改，并且 Visual Studio 不会包含 `Debuggable` 属性，因此无法在发布模式或“仅限 PDB”选择下进行调试。

在发布模式下生成 PDB 文件的原因是为了获取有关错误发生位置的异常信息，例如堆栈跟踪或错误目标等。最重要的是，如果没有 PDB 文件，您将无法追踪错误或消息。

**注意**

PDB 文件是为特定生成创建的，并且只能用于该生成。PDB 文件无法调试来自其他生成的代码。

## 诊断

如何应对应用程序处于生产环境，而用户遇到与应用程序相关的某些错误或性能问题，或者如何追踪问题发生的位置？诊断可以帮助您应对这种情况，因为调试在生产环境中并不方便。

调试在调试模式下为您提供帮助，我们通常在开发阶段使用调试模式来发现并纠正错误；但是，如果在应用程序发布后或应用程序实际使用时发生同样的问题，那么我们可以通过诊断应用程序来解决这些问题。虽然可以进行远程调试（您可以为应用程序执行此操作，但应用程序必须已托管），这意味着您无法为离线应用程序进行调试。此外，对于远程调试，发布应用程序时必须处于调试模式，这对于发布应用程序来说是不可取的。

要诊断应用程序，我们通常会对应用程序进行检测，其中可以使用不同的方法。

### 检测应用程序

为了检测应用程序，会向其中添加诊断功能以研究其行为。诊断功能意味着添加用于日志记录和跟踪的代码，或监控应用程序的运行状况。这使您能够跟踪程序执行（例如，在代码的哪个位置发生了何种错误），并无需进行调试即可找出性能相关问题的原因。

有几种方法可以检测您的应用程序以执行诊断：

1. 日志记录和跟踪

2. 分析应用程序

### 日志记录和跟踪

跟踪应用程序意味着追踪应用程序以了解其中正在发生的事情。通过跟踪应用程序并遵循程序执行流程，您可以了解错误发生的位置。您可以遵循程序执行流程来了解它将调用哪些方法、做出哪些决策、发生的错误和警告等。当应用程序出现任何问题时，它提供详细信息以调查问题。

日志记录使您能够记录错误或报告错误。通常，它应用于正在运行的应用程序（实际使用中），以接收有关应用程序执行的信息消息。

跟踪包含三个主要阶段：

1. 检测：在应用程序中添加跟踪代码。

2. 跟踪和日志记录：跟踪代码追踪问题并写入指定的目标。目标可能是输出窗口、文件、数据库或事件日志。

3. 分析：在获取以特定格式描述或写入特定目标的问题后，您分析详细信息并识别问题。

C# 提供了用于跟踪和记录错误的类：`Debug` 和 `Trace`。

#### 使用 Debug 和 Trace 类

`Debug` 和 `Trace` 类可用于跟踪和记录应用程序中发生的错误。通常，`Debug` 和 `Trace` 类使用 `Listeners` 来记录跟踪到的错误。这些类提供了多种跟踪方法，并能将跟踪到的错误写入文件、数据库或 `EventLogs` 中。

`Debug` 类通常用于调试模式下的跟踪和记录，但如果需要在实际使用的应用程序中执行跟踪和记录，该怎么办呢？在这种情况下，`Trace` 类就派上用场了。它用于发布模式。

这些类提供了一些功能相同且通用的方法：

**表 15-2.** Debug 和 Trace 的通用方法

| Debug | Trace | 描述 |
| --- | --- | --- |
| `Assert` | `Assert` | 检查布尔条件，如果条件为假，则抛出异常并附带调用堆栈（关于错误的跟踪信息）。 |
| `Flush` | `Flush` | 刷新缓冲区，并将写缓冲的数据放入 `Listeners` 中。 |
| `Indent` | `Indent` | 将缩进增加一个级别。 |
| `UnIndent` | `UnIndent` | 将缩进减少一个级别。 |
| `Write` | `Write` | 将消息写入跟踪侦听器。 |
| `WriteIf` | `WriteIf` | 接受一个条件，如果条件为真，则将消息写入跟踪侦听器。 |
| `WriteLine` | `WriteLine` | 通过行终止符将消息写入 `Debug` 的 `Listeners` 集合。它是一个重载函数，为记录跟踪到的错误提供了更强的交互性。 |
| `WriteLineIf` | `WriteLineIf` | 行为与 `WriteLine` 方法相同，但根据条件决定是否执行。 |

> **提示**
>
> 这些类还有其他一些方法。在实践时，你也应该尝试使用它们。

你可以使用这些函数来跟踪并输出错误（日志），并使用`Listener`实例（C# 中提供的`TraceListeners`）将跟踪到的信息记录到特定目标。

清单 15-4 展示了如何使用`Debug`类进行跟踪和基本日志记录：

**代码片段**

```
static void Main(string[] args)
{
try
{
Debug.WriteLine("Tracing Start");
int age = 10;
Debug.WriteLineIf(age.GetType() == typeof(int), "Age is Valid");
for (int i = 0; i < 5; i++)
{
Debug.WriteLine("Loop executed Successfully");
}
Debug.Print("Tracing Finished");
}
catch (Exception)
{
Debug.Assert(false);
}
}
```

清单 15-4. 用于跟踪和日志记录的`Debug`类

`Debug`类默认使用 Visual Studio 的输出窗口（目标侦听器）作为默认的跟踪侦听器。

你也可以将`Trace`类用于此类目的。例如，我们有两个数字，需要评估它们必须是 int 类型，并且除数不能为零，如果为零则更改该值并提供信息。清单 15-5 解释了这个示例。

**代码片段**

```
static void Main(string[] args)
{
try
{
Trace.WriteLine("Tracing Start:Numbers must be Int");
int num1 = 10;
int num2 = 0;
Trace.WriteLineIf(num1.GetType() == typeof(int) && num2.GetType() ==  typeof(int), "Numbers are valid");
if (num2 < 1)
{
num2 = num1;
Trace.TraceInformation("num2 has been changed due to zero value");
}
int result = num1 / num2;
Trace.Indent();
}
catch (Exception ex)
{
Trace.Assert(false);
Trace.TraceError(ex.Message);
}
}
```

清单 15-5. 用于跟踪和记录数据的`Trace`类

`TraceInformation`提供关于已发生或你希望发生的错误的信息。如果移除`if`条件再次执行相同的代码，则会因除数为 0 而引发异常，并且`Assert`方法会在消息框中显示错误的调用堆栈。但是，如果你想记录此类跟踪到的错误（记录你的错误），在这种情况下，你应该使用`TraceError`方法。它会将调用堆栈记录到输出窗口（默认侦听器）。

> **注意**
>
> 默认情况下，`Debug`和`Trace`类将其输出显示在输出窗口（Visual Studio 工具窗口）中。

另一个有用的类是`TraceSource`，它比静态的`Trace`类更推荐使用。清单 15-6 展示了如何使用`TraceSource`类跟踪和记录应用程序中的问题：

**代码片段**

```
TraceSource ts = new TraceSource("TraceSource1", SourceLevels.All);
ts.TraceInformation("Tracing  the application..");
ts.TraceEvent(TraceEventType.Error, 0, "Error trace Event");
ts.TraceData(TraceEventType.Information, 1, new string[]{ "Info1","Info2" });
ts.Flush();//flush the buffers
ts.Close();//close the listeners (in this case listener is outout window)
```

清单 15-6. 用于跟踪和记录数据的`TraceSource`类

`TraceSource`类有一些额外的功能。这里使用了其中的一些，例如`TraceEvent`和`TraceData`。`TraceEvent`会将跟踪事件消息/错误连同事件类型和数字标识符写入跟踪侦听器，而`TraceData`会将跟踪数据连同事件类型、事件标识符和数组形式的跟踪数据写入侦听器。`TraceEvent`和`TraceData`方法中提供的事件类型是枚举：`Critical`、`Error`、`Warning`、`Information`、`Verbose`、`Stop`、`Start`、`Suspend`、`Resume`、`Transfer`。`TraceSource`类有两个重载构造函数，你可以在其中指定`TraceSouce`的名称，或者名称连同`SourceLevel`（跟踪到哪个级别）。它也是一个枚举：`ActivityTracing`、`All`、`Critical`、`Error`、`Information`、`Off`、`Verbose`、`Warning`。

与`Debug`类相比，`Trace`或`TraceSource`类在应用程序实际使用时，能让你与应用程序中的问题进行更深入的交互。

> **注意**
>
> `Trace`类既可以在发布模式下使用，也可以在调试模式下使用。它在不同的线程中运行，而`Debug`在主线程中运行。

### 使用跟踪侦听器

跟踪侦听器接收来自`Debug`、`Trace`或`TraceSource`类的跟踪信息或错误。它们用于记录错误。它们将跟踪数据定向到目标，例如`EventLog`、`Console`、输出窗口或文本文件。除了输出窗口（默认的跟踪侦听器）之外，还有其他几种跟踪侦听器。

.NET 框架提供了以下侦听器：

1. `ConsoleTraceListener`

2. `DelimitedTraceListener`

3. `EventLogTraceListener`

4. `TextWriterTraceListener`

5. `XmlWriterTraceListener`

要使用这些侦听器，必须首先清除默认侦听器。你可以根据需要添加任意数量的侦听器。

以下是一些跟踪侦听器（用于记录错误或问题）的详细信息和用法：

#### ConsoleTraceListener

此侦听器将错误记录或输出到控制台屏幕（目标），即标准输出。

清单 15-7 展示了如何在控制台上记录错误。

**代码片段**

```
//specify the trace source
TraceSource ts = new TraceSource("ConsoleTraceSource", SourceLevels.All);
//Specify the listener (Console would be the Target)
ConsoleTraceListener listener = new ConsoleTraceListener();
//clear the default listener
ts.Listeners.Clear();
//adding the listener
ts.Listeners.Add(listener);
//tracing the information/issue which will log into added listener
ts.TraceInformation("Tracing  the application..");
ts.TraceData(TraceEventType.Error, 1, new string[] { "Error1", "Error2" });
ts.Flush();
ts.Close();
```

清单 15-7. `ConsoleTraceListener`的使用

#### TextWriterTraceListener

此侦听器将调试或跟踪的数据记录到文本文件（目标）中。你也可以从文件中读取跟踪数据。清单 15-8 展示了如何使用`TextWriterTraceListener`。

**代码片段**

```csharp
//specify the trace source
TraceSource ts = new TraceSource("SampleTraceSource", SourceLevels.All);
//Specify the target for TextWriterTraceListener
Stream file = new FileStream("TraceFile.txt", FileMode.Append);
//Specify the listener
TextWriterTraceListener txtListener = new TextWriterTraceListener(file);
//clear the default listener
ts.Listeners.Clear();
//adding the listener
ts.Listeners.Add(txtListener);
//tracing the information/issue which will log into added listener
ts.TraceInformation("Tracing  the application..");
ts.TraceData(TraceEventType.Error, 1, new string[] { "Error1", "Error2" });
ts.TraceInformation("Tracing complete");
ts.Flush();
ts.Close();
```

**Listing 15-8. Use of TextWriterTraceListener**

跟踪数据的输出如下：

![A430224_1_En_15_Fig6_HTML.jpg](img/A430224_1_En_15_Fig6_HTML.jpg)

**图 15-6. 文件中的跟踪数据输出**

你也可以在配置文件中指定侦听器，这比在代码中指定更有利，因为可以在应用程序部署后轻松更改它们。

以下配置代码展示了如何在配置文件中指定侦听器：

你可以在`sources`标签内指定跟踪侦听器的源，其中指定了侦听器的源。此源可以使用两个跟踪侦听器：文本和控制台。

还定义了`switch`标签，它由跟踪源使用；这也是我们在代码中通过在`TraceSource`构造函数中指定源标签所做的。其值指定了如何处理传入的消息：“All”表示所有类型的消息。你可以通过这种方式指定可以查看的消息类型。`Switch`在`TraceSource`级别工作，因此其影响将作用于在跟踪源下定义的所有侦听器。要指定可以查看的消息类型，或确定为特定侦听器处理哪个事件，你可以应用过滤器。这在跟踪源下有多个侦听器的情况下常用。

**注意**

将上述代码添加到`system.diagnostics`标签中，并将其放置在`configuration`标签内。

### `EventLogTraceListener`

事件日志接收跟踪信息并记录有关应用程序重要事件的信息。此跟踪侦听器将跟踪或调试的数据记录到 Windows 的事件日志（目标）中。你也可以使用提供的`EventLog`类，在管理权限下读取事件日志。

`EventLog`是一个用于访问事件日志的类，它记录有关应用程序重要事件的信息。你可以从现有日志中读取、创建新日志并写入，或者创建和删除事件源。

**清单 15-9 展示了如何将示例数据写入事件日志：**

**代码片段**

```csharp
string sourceName = "Sample Log";
string logName = "Application";
string machineName = ".";// . means local machine
string entryTowritten = "Some random entry into Event Log";
if (!EventLog.SourceExists(sourceName, machineName))
{
    EventLog.CreateEventSource(sourceName, logName);
}
EventLog.WriteEntry(sourceName, entryTowritten, EventLogEntryType.Information);
```

**Listing 15-9. Create Event source**

`CreateEventSource`方法用于创建具有指定名称的事件源（创建新的事件日志）。日志名称（此处为“Application”）是可选的。日志是一个类别，类似于一个文件，源条目将被写入其中。日志有三种类型：`Application`、`System`或自定义日志。

要写入数据或条目到事件日志，请使用`WriteEntry`方法，在该方法中，你需要知道要写入什么、写入到哪里以及要写入的数据级别。

要查看创建的日志，请通过转到 Windows 中的“开始”➤ 搜索“管理工具”来打开事件查看器。窗口打开后，打开“事件查看器”应用程序。

在事件查看器的左侧（菜单面板）中，有一个文件夹（“Windows 日志”），其中包含类型为`Application`和`System`的所有日志（我们在代码中指定的日志名称）。具有自定义日志名称的日志会进入“应用程序和服务日志”文件夹。

点击“Application”日志，因为我们在代码中将日志名称指定为“Application”。使用给定的源名称（代码中给定的名称，即“Sample Log”）搜索所有日志。点击它。它将如下所示：

![A430224_1_En_15_Fig7_HTML.jpg](img/A430224_1_En_15_Fig7_HTML.jpg)

**图 15-7. 事件查看器**

上图中的标记显示了我们在代码中指定的信息已存在于事件日志中。

每当代码运行时，都会在给定的日志中创建一个包含特定消息的新条目。

你也可以读取事件日志。例如，我需要读取“Sample Log”的最新信息。以下代码可以帮助你：

```csharp
string sourceName = "Sample Log";
string logName = "Application";
string machineName = ".";// . means local machine
EventLog log = new EventLog(logName, machineName, sourceName);
Console.WriteLine("Total entries: " + log.Entries.Count);
EventLogEntry last = log.Entries[log.Entries.Count - 1];//last(latest) log with "Sample Log" name
Console.WriteLine("Index: " + last.Index);
Console.WriteLine("Source: " + last.Source);
Console.WriteLine("Type: " + last.EntryType);
Console.WriteLine("Time: " + last.TimeWritten);
Console.WriteLine("Message: " + last.Message);
Console.WriteLine("Machine Name: " + last.MachineName);
Console.WriteLine("Category: " + last.Category);
```

当需要记录跟踪时，我们使用`EventLogTraceListener`将跟踪或调试的数据记录到相应的目标（事件日志）中。

**清单 15-10 展示了如何使用此侦听器将信息写入事件日志：**

**代码片段**

```csharp
string sourceName = "Sample Log";
string logName = "Application";
string machineName = ".";// . means local machine
//Creation of log
if (!EventLog.SourceExists(sourceName, machineName))
{
EventLog.CreateEventSource(sourceName, logName);//EventLog created
}
//Specifing created log (target)
EventLog log = new EventLog();
log.Source = sourceName;
log.Log = logName;
log.MachineName = machineName;
//specify the EventLog trace listener
EventLogTraceListener eventLogListener = new EventLogTraceListener();
//specify the target to listener
eventLogListener.EventLog = log;
//specifing the Trace class
TraceSource trace = new TraceSource("Sample Source",SourceLevels.Information);//just to trace information
//Clearing default listener
trace.Listeners.Clear();
//assigning new listener
trace.Listeners.Add(eventLogListener);
//Start tracing
trace.TraceInformation("Tracing start to Event Log");
trace.Flush();
trace.Close();
```

Listing 15-10. Use of `EventLogTraceListener`

你可以像我们之前所做的那样读取此跟踪信息：读取事件日志的代码。

**注意**

Visual Studio 应以“以管理员身份运行”方式启动，以便读取事件日志。

### 分析应用程序

分析是一种收集关于某事物的信息以进行描述或分析的活动。

在应用程序中进行分析是为了收集关于它的信息，以分析或研究其性能或健康状况：应用程序的速度、消耗的内存、磁盘空间使用情况或其他与性能相关的特性。

有两种主要方法可以对应用程序进行分析：

1.  使用 Visual Studio 工具进行分析

2.  手动分析

#### 使用 Visual Studio 工具进行性能分析

Visual Studio 2012 及更高版本的 Ultimate、Premium 或 Professional 版本包含多个与性能分析相关的工具，例如内存使用情况、CPU 使用情况、性能资源管理器等，这些工具统称为探查器。使用探查器时，最简单的方法是使用性能向导（Visual Studio 中的性能分析工具）。

要使用性能向导，请单击 `分析` 菜单 ➤ 选择 `启动性能向导`。该向导如下图所示：

![A430224_1_En_15_Fig8_HTML.jpg](img/A430224_1_En_15_Fig8_HTML.jpg)

图 15-8. 性能向导

使用性能向导进行性能分析有四种方法：

1.  **CPU 采样**：这是最推荐的性能分析方法，用于初步搜索与性能相关的问题。

2.  **检测**：如前所述，检测意味着在程序中添加代码。基本上，您添加一些代码来收集每个被调用函数的计时信息并对其进行检查。

3.  **.NET 内存分配**：此方法在垃圾回收器创建或销毁新对象时提供相关信息。

4.  **资源争用数据**：此方法适用于多线程环境。

选择 `CPU 采样` 并单击 `下一步`。在下一个窗口中，单击 `完成`。完成向导后，探查器将启动。这可能需要几秒钟才能启动。

探查器将分析显示在各自面板中的数据。最常调用的函数和方法路径会显示在这些面板中。

**注意**：Visual Studio 应以 `以管理员身份运行` 方式启动，因为探查器的某些功能需要管理权限。

#### 手动性能分析

手动性能分析即检测，也就是插入一些代码来监控应用程序的性能。在此方法中，您通常使用 `StopWatch` 并记录程序的执行时间。您会捕获每个被调用函数的计时信息。

清单 15-11 展示了如何执行此操作：

代码片段

```csharp
static void Main(string[] args)
{
    Stopwatch watch = new Stopwatch();
    //Time taken by LoadData method
    watch.Start();
    LoadData();
    watch.Stop();
    //Time Taken by FetchData method
    Console.WriteLine("Time Taken by LoadData method: " + watch.Elapsed);
    //Reset watch
    watch.Reset();
    //Time taken by FetchData method
    watch.Start();
    var data = FetchData();
    watch.Stop();
    Console.WriteLine("Time taken by FetchData method: " + watch.Elapsed);
    Console.WriteLine("Profiling by Hand is Done");
    Console.ReadLine();
}
static void LoadData()
{
    for (int i = 0; i < 100; i++)
    {
        Debug.Write("Loading");
    }
}
static int FetchData()
{
    int data=0;
    for (int i = 0; i < 10; i++)
    {
        for (int j = 0; j < 10; j++)
        {
            data = j;
        }
    }
    return data;
}
```

清单 15-11. 手动性能分析

此代码的输出如下所示：

![A430224_1_En_15_Fig9_HTML.jpg](img/A430224_1_En_15_Fig9_HTML.jpg)

图 15-9. 输出（手动性能分析）

`StopWatch` 具有不同的方法，您也可以获取以毫秒为单位的时间。

#### 使用性能计数器进行性能分析

性能计数器允许您监控应用程序的性能。您可以跟踪计算机正在执行的操作，即计算机的活动、CPU 性能等。密切关注应用程序或硬件。这也是手动性能分析的另一种方法。

显示 CPU 使用率是性能计数器的一个示例，因为它显示了 CPU 的活动，您可以跟踪正在发生的事情。

这些性能计数器由 Windows 像管理事件日志一样进行管理，您可以使用 `Perfmon.exe` 程序查看它们。

要查看性能监视器，请按 `Windows 键 + R` 打开 `运行` 命令，键入 `perfmon` 并按回车键。这将打开性能监视器：

![A430224_1_En_15_Fig10_HTML.jpg](img/A430224_1_En_15_Fig10_HTML.jpg)

图 15-10. 性能监视器

该图显示了关于 CPU 的数据检查。

##### 创建性能计数器

有两种创建性能计数器的方法。

1.  使用服务器资源管理器

2.  使用代码

C# 提供了 `PerformanceCounterCategory` 类来创建性能计数器，以及 `PerformanceCounter` 类来与之交互。您也可以使用服务器资源管理器手动创建性能计数器。

清单 15-12 展示了如何在 C# 中创建性能计数器。

代码片段

```
if (!PerformanceCounterCategory.Exists("ShoppingCounter"))
{
    CounterCreationDataCollection counters = new CounterCreationDataCollection();
    /* 1. counter for counting totals(ShoppingDone): PerformanceCounterType.NumberOfItems32 */
    CounterCreationData totalDone = new CounterCreationData();
    totalDone.CounterName = "ShoppingDone";
    totalDone.CounterHelp = "Total number of Shoppings Done";
    totalDone.CounterType = PerformanceCounterType.NumberOfItems32;
    counters.Add(totalDone);
    /* 2. counter for counting totals (ShoppingNotDone): PerformanceCounterType.NumberOfItems32 */
    CounterCreationData totalNotDone = new CounterCreationData();
    totalNotDone.CounterName = "ShoppingNotDone";
    totalNotDone.CounterHelp = "Total number of Shoppings not Done";
    totalNotDone.CounterType = PerformanceCounterType.NumberOfItems32;
    counters.Add(totalNotDone);
    // create new category with the counters above
    PerformanceCounterCategory.Create("ShoppingCounter",
    "Shopping counters help out to monitor how many shoppings are done and how many are not. ", counters);
    Console.WriteLine("Performance Counter Created.");
}
else
    Console.WriteLine("Performance Counter already Created.");
```

清单 15-12. 创建性能计数器

`PerformanceCounterCategory` 类用于为特定类别创建性能计数器。它接受一个要创建的计数器列表。它也用于删除性能计数器或检查它们是否存在。

使用 `CounterCreationData` 类为特定类别定义性能计数器。

`CounterCreationDataCollection` 接受 `CounterCreationData` 类的实例。

上述代码将创建性能类别 `ShoppingCounter`，并向其中添加两个计数器：`ShoppingDone` 和 `ShoppingNotDone`。

您可以通过导航到 `服务器资源管理器` ➤ `服务器` ➤ `性能计数器` 并向下搜索已创建的类别来查看它们。

![A430224_1_En_15_Fig11_HTML.jpg](img/A430224_1_En_15_Fig11_HTML.jpg)

图 15-11. 性能计数器类别

右键单击 `ShoppingCounter` 并单击 `编辑`。您也可以通过这种方式添加新的计数器，或者编辑或查看它们。详细信息如下所示：

![A430224_1_En_15_Fig12_HTML.jpg](img/A430224_1_En_15_Fig12_HTML.jpg)

图 15-12. 性能生成器

我们在代码中创建的细节与此相同，即两个具有指定名称和描述等的性能计数器。

##### 使用性能计数器

创建 `Performance Counter` 后，应使用它们来监控应用程序的性能。

清单 15-13 展示了如何在应用程序中使用它们。

代码片段

```
// 成功完成购物（计数器）
PerformanceCounter successfullCounter = new PerformanceCounter();
successfullCounter.CategoryName = "ShoppingCounter";
successfullCounter.CounterName = "ShoppingDone";
successfullCounter.MachineName = ".";
successfullCounter.ReadOnly = false;
// 未成功完成购物（计数器）
PerformanceCounter NotsuccessfullCounter = new PerformanceCounter();
NotsuccessfullCounter.CategoryName = "ShoppingCounter";
NotsuccessfullCounter.CounterName = "ShoppingsNotDone";
NotsuccessfullCounter.MachineName = ".";
NotsuccessfullCounter.ReadOnly = false;
int noOfShoppingsDone = 15;
int noOfShoppingsNotDone = 20;
for (int i = 0; i < noOfShoppingsDone; i++)
{
Console.WriteLine("购物成功完成..");
successfullCounter.Increment();
}
for (int i = 0; i < noOfShoppingsNotDone; i++)
{
Console.WriteLine("购物未完成..");
NotsuccessfullCounter.Increment();
}
```

清单 15-13. 使用性能计数器

在应用程序的某个位置，你需要根据逻辑（即购物可能无法进行或可以进行的情况）将计数器设置为成功和失败状态。为此，你必须初始化已创建的性能计数器，并使用提供的函数：

1. `Increment()`：将计数器的值增加 1。

2. `IncrementBy()`：将计数器的值增加指定的数值。

3. `Decrement()`：将计数器的值减少 1。

4. `DecrementBy()`：将计数器的值减少指定的数值。

你可以通过进入 `性能监视器` 来查看更改或监控这些性能计数器。

打开应用程序。从左侧菜单栏中选择 `性能监视器`。点击绿色的加号按钮（位于顶部）。一个“添加计数器”窗口会弹出在你面前。向下搜索你的计数器类别 ➤，点击它，然后点击 `添加` 按钮。这会将选定的计数器添加到同一窗口的“已添加计数器”面板中（你可以根据需要添加任意数量的计数器进行查看）。点击 `确定` 按钮：

![A430224_1_En_15_Fig13_HTML.jpg](img/A430224_1_En_15_Fig13_HTML.jpg)

图 15-13. 添加计数器

点击 `确定` 按钮后，所选计数器的性能将在 `性能计数器` 中显示。通过这种方式，你可以监控应用程序的运行状况。

**提示**

你可以通过以下链接进一步学习 `性能计数器`：[`https://msdn.microsoft.com/en-us/library/w8f5kw2e(v=vs.110).aspx`](https://msdn.microsoft.com/en-us/library/w8f5kw2e(v=vs.110).aspx)

## 总结

1. 调试是从应用程序中查找并移除错误/缺陷的过程。

2. 跟踪是追踪应用程序中发生的错误或问题的过程。

3. 日志记录是记录已跟踪或调试的错误或问题的过程。日志记录是错误报告。

4. 调试模式更适合开发目的，在此模式下执行调试以查找或移除错误。

5. 发布模式更适合发布环境中的应用程序，可以应用跟踪来追踪/识别错误。

6. 对应用程序进行分析或检测意味着插入一些代码来监控应用程序的性能。

7. `性能计数器` 让你能够监控应用程序的性能。你可以跟踪计算机正在执行的操作，例如计算机的活动、CPU 性能等。密切关注应用程序或硬件。

## 代码挑战

### 挑战 1：在应用程序中执行跟踪和日志记录。

构建一个用于两个数字相除的应用程序。除数必须为零。以适当的方式跟踪代码并记录到 `事件日志` 中，以便你能找出被跟踪和记录的内容、位置以及数据类型。

### 挑战 2：在应用程序中实现性能计数器。

创建一个控制台应用程序，该应用程序应为用户提供 2 个选项：1- 输入，2- 输出。当用户输入 1 并按回车键时，应接受输入（任何类型的单个输入）并计数为 100，依此类推。当用户输入 2 并按回车键时，应显示用户到目前为止输入的次数。实现`性能计数器`来跟踪用户输入。如果用户错误地输入了任何其他类型的输入，请处理代码。

**提示**

从`性能计数器`主题中编写的代码获取提示。

## 实践考试题

### 问题 1

在发布模式下进行跟踪时，你应优先使用哪个类？

1. `Debug`

2. `Trace`

3. `TraceSource`

4. 以上所有

### 问题 2

要构建一个项目，你需要哪个版本的 PDB 文件？

1. 上一个构建版本

2. 任何构建版本

3. 不需要 PDB 文件

4. 相同的构建版本

### 问题 3

如果你对问题毫无头绪，哪种方法是找出问题的最简单方法？

1. 使用分析器

2. 手动分析

3. 使用性能计数器

4. 调试

### 答案

1. C

2. D

3. A