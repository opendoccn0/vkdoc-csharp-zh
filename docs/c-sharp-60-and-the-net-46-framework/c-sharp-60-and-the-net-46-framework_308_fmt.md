# C# 入门指南

![Image](img/image01664.jpeg) **注意** C# 是一种区分大小写的编程语言。因此，`Main` 与 `main` 不同，`Readline` 与 `ReadLine` 也不同。请注意，所有 C# 关键字都是小写的（例如 `public`、`lock`、`class`、`dynamic`），而命名空间、类型和成员名称（按惯例）以大写字母开头，并且任何嵌入单词的首字母也大写（例如 `Console.WriteLine`、`System.Windows.MessageBox`、`System.Data.SqlClient`）。一条经验法则是：每当你收到关于“未定义符号”的编译器错误时，务必首先检查你的拼写和大小写！

前面的代码包含一个类类型的定义，该类支持一个名为 `Main()` 的单一方法。默认情况下，Visual Studio 将定义 `Main()` 的类命名为 `Program`；不过，如果你愿意，可以自由更改此名称。每个可执行的 C# 应用程序（控制台程序、Windows 桌面程序或 Windows 服务）都必须包含一个定义了 `Main()` 方法的类，该方法用于标识应用程序的入口点。

正式来说，定义 `Main()` 方法的类被称为*应用程序对象*。虽然单个可执行应用程序可以有多个应用程序对象（这在执行单元测试时可能有用），但你必须通过命令行编译器的 `/main` 选项或通过 Visual Studio 项目属性编辑器的“应用程序”选项卡中的“启动对象”下拉列表框（参见第 2 章），告知编译器哪个 `Main()` 方法应作为入口点。

请注意，`Main()` 的签名带有 `static` 关键字，这将在第 5 章中详细讨论。目前，只需理解静态成员的作用域是类级别（而非对象级别），因此可以在无需先创建新类实例的情况下调用它们。

除了 `static` 关键字之外，这个 `Main()` 方法还有一个参数，恰好是一个字符串数组（`string[] args`）。虽然你目前没有处理这个数组，但此参数可以包含任意数量的传入命令行参数（稍后你将看到如何访问它们）。最后，这个 `Main()` 方法被设置为 `void` 返回值，这意味着在退出方法作用域之前，你不需要使用 `return` 关键字显式定义返回值。

`Program` 的逻辑位于 `Main()` 内部。在这里，你使用了 `Console` 类，该类定义在 `System` 命名空间中。在其成员集合中，有静态方法 `WriteLine()`，正如你可能猜到的，它会向标准输出发送一个文本字符串和回车符。你还调用了 `Console.ReadLine()`，以确保在调试会话期间，Visual Studio IDE 启动的命令提示符保持可见，直到你按下 Enter 键。（如果你没有添加这一行，你的应用程序将在调试会话期间立即终止，你将无法读取输出！）稍后你将了解更多关于 `System.Console` 类的知识。

## `Main()` 方法的变体

默认情况下，Visual Studio 会生成一个 `Main()` 方法，该方法具有 `void` 返回值和一个 `string` 类型的数组作为唯一的输入参数。然而，这并不是 `Main()` 唯一可能的形式。你可以使用以下任何签名来构造应用程序的入口点（假设它包含在 C# 类或结构定义中）：

```csharp
// int 返回类型，字符串数组作为参数。
static int Main(string[] args)
{
  // 必须在退出前返回一个值！
  return 0;
}

// 无返回类型，无参数。
static void Main()
{
}

// int 返回类型，无参数。
static int Main()
{
  // 必须在退出前返回一个值！
  return 0;
}
```

![Image](img/image01664.jpeg) **注意** `Main()` 方法也可以定义为 `public` 而不是 `private`，如果你没有提供特定的访问修饰符，则默认为 `private`。Visual Studio 会自动将程序的 `Main()` 方法定义为隐式私有。

显然，你选择如何构造 `Main()` 将基于两个问题。首先，当 `Main()` 完成且程序终止时，你是否想向系统返回一个值？如果是，你需要返回 `int` 数据类型而不是 `void`。其次，你是否需要处理任何用户提供的命令行参数？如果是，它们将存储在 `string` 数组中。让我们更详细地检查所有选项。

### 指定应用程序错误代码

虽然你的大多数 `Main()` 方法将返回 `void` 作为返回值，但从 `Main()` 返回 `int` 的能力使 C# 与其他基于 C 的语言保持一致。按照惯例，返回值 `0` 表示程序已成功终止，而其他值（例如 `-1`）表示错误条件（请注意，即使你构造了一个原型为返回 `void` 的 `Main()` 方法，值 `0` 也会自动返回）。

在 Windows 操作系统上，应用程序的返回值存储在一个名为 `%ERRORLEVEL%` 的系统环境变量中。如果你创建一个以编程方式启动另一个可执行文件的应用程序（这是第 18 章中讨论的主题），你可以使用静态属性 `System.Diagnostics.Process.ExitCode` 获取 `%ERRORLEVEL%` 的值。

鉴于应用程序的返回值在应用程序终止时传递给系统，应用程序显然不可能在运行时获取并显示其最终错误代码。然而，为了说明如何在程序终止时查看此错误级别，首先按如下方式更新 `Main()` 方法：

```csharp
// 注意我们现在返回 int，而不是 void。
static int Main(string[] args)
{
  // 显示一条消息并等待按下 Enter 键。
  Console.WriteLine("***** 我的第一个 C# 应用程序 *****");
  Console.WriteLine("Hello World!");
  Console.WriteLine();
  Console.ReadLine();

  // 返回一个任意的错误代码。
  return -1;
}
```

现在，让我们借助批处理文件捕获 `Main()` 的返回值。使用 Windows 资源管理器，导航到包含已编译应用程序的文件夹（例如 `C:\SimpleCSharpApp\bin\Debug`）。向 `Debug` 文件夹添加一个包含以下指令的新文本文件（命名为 `SimpleCSharpApp.bat`）（如果你以前没有编写过 `*.bat` 文件，不必担心细节；这是一个测试……这只是一个测试）：

```batch
@echo off

rem 用于 SimpleCSharpApp.exe 的批处理文件
rem 用于捕获应用程序的返回值。

SimpleCSharpApp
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

此时，打开一个命令提示符，导航到包含你的可执行文件和新的 `*.bat` 文件的文件夹。通过输入批处理文件的名称并按 Enter 键来执行批处理逻辑。鉴于你的 `Main()` 方法返回 `-1`，你应该会看到如下所示的输出。如果 `Main()` 方法返回 `0`，你将在控制台看到消息“此应用程序已成功！”。

```
***** 我的第一个 C# 应用程序 *****
Hello World!

此应用程序已失败！
返回值 = -1
全部完成。
```

再次强调，绝大多数（如果不是全部）C# 应用程序将使用 `void` 作为 `Main()` 的返回值，正如你所记得的，这会隐式返回错误代码零。为此，本文中使用的 `Main()` 方法（除了当前示例之外）确实会返回 `void`（并且其余项目当然不需要使用批处理文件来捕获返回代码）。

## 处理命令行参数

现在你已经更好地理解了 `Main()` 方法的返回值，接下来我们来研究传入的 `string` 类型数组。假设你现在想要更新应用程序，使其能够处理任何可能的命令行参数。一种方法是使用 C# 的 `for` 循环。（请注意，C# 的迭代结构将在本章末尾进行详细讲解。）

```csharp
static int Main(string[] args)
{
...
  // 处理任何传入的参数。
  for(int i = 0; i < args.Length; i++)
    Console.WriteLine("Arg: {0}", args[i]);

Console.ReadLine();
  return -1;
}
```

在这里，你通过 `System.Array` 的 `Length` 属性来检查 `string` 数组是否包含一定数量的项。正如你将在第 4 章中看到的，所有 C# 数组实际上都是 `System.Array` 类的别名，因此共享一组通用的成员。当你遍历数组中的每一项时，其值会被打印到控制台窗口。在命令行中提供参数同样简单，如下所示：

```
C:\SimpleCSharpApp\bin\Debug>SimpleCSharpApp.exe /arg1 -arg2

***** 我的第一个 C# 应用程序 *****
Hello World!
Arg: /arg1
Arg: -arg2
```

作为标准 `for` 循环的替代方案，你可以使用 C# 的 `foreach` 关键字来遍历传入的 `string` 数组。以下是一些示例用法（但同样，你将在本章后面看到循环结构的具体细节）：

```
// 注意，使用 "foreach" 时无需检查数组的大小。
static int Main(string[] args)
{
...
  // 使用 foreach 处理任何传入的参数。
  foreach(string arg in args)
    Console.WriteLine("Arg: {0}", arg);

Console.ReadLine();
  return -1;
}
```

最后，你还可以使用 `System.Environment` 类型的静态方法 `GetCommandLineArgs()` 来访问命令行参数。该方法的返回值是一个 `string` 数组。第一个索引标识应用程序本身的名称，而数组中的其余元素则包含各个命令行参数。请注意，使用这种方法时，不再需要将 `Main()` 定义为接受 `string` 数组作为输入参数，不过这样做也无妨。

```
static int Main(string[] args)
{
...
  // 使用 System.Environment 获取参数。
  string[] theArgs = Environment.GetCommandLineArgs();
  foreach(string arg in theArgs)
    Console.WriteLine("Arg: {0}", arg);

Console.ReadLine();
  return -1;
}
```

当然，你需要自行决定程序将响应哪些命令行参数（如果有的话），以及这些参数的格式要求（例如使用 `-` 或 `/` 前缀）。在这里，我只是简单地传入了一系列选项，并直接打印到命令提示符中。不过，假设你正在创建一个新的视频游戏，并编写程序来处理一个名为 `-godmode` 的选项。如果用户使用该标志启动你的应用程序，你就知道实际上他是个作弊者，并可以采取相应的措施。

## 使用 Visual Studio 指定命令行参数

在实际应用中，最终用户可以在启动程序时选择提供命令行参数。然而，在开发周期中，你可能希望为测试目的指定可能的命令行标志。要在 Visual Studio 中实现这一点，请双击解决方案资源管理器中的“属性”图标，然后选择左侧的“调试”选项卡。在那里，使用命令行参数字段指定值（参见图 3-1）并保存更改。

![9781484213339_Fig03-01.jpg](img/image01696.jpeg)

图 3-1. 通过 Visual Studio 设置命令行参数

设置好这些命令行参数后，当你在 Visual Studio IDE 中调试或运行应用程序时，它们将自动传递给 `Main()` 方法。

## 一个有趣的题外话：System.Environment 类的其他成员

除了 `GetCommandLineArgs()` 之外，`Environment` 类还公开了许多非常有用的方法。具体来说，该类允许你通过各种静态成员获取有关当前托管 .NET 应用程序的操作系统的许多详细信息。为了说明 `System.Environment` 的实用性，请更新你的 `Main()` 方法，使其调用一个名为 `ShowEnvironmentDetails()` 的辅助方法。

```
static int Main(string[] args)
{
...
  // Program 类中的辅助方法。
  ShowEnvironmentDetails();

Console.ReadLine();
  return -1;
}
```

在 `Program` 类中实现此方法，以调用 `Environment` 类型的各种成员。

```
static void ShowEnvironmentDetails()
{
  // 打印此机器上的驱动器，
  // 以及其他有趣的详细信息。
  foreach (string drive in Environment.GetLogicalDrives())
    Console.WriteLine("Drive: {0}", drive);

Console.WriteLine("OS: {0}", Environment.OSVersion);
  Console.WriteLine("Number of processors: {0}",
    Environment.ProcessorCount);
  Console.WriteLine(".NET Version: {0}",
    Environment.Version);
}
```

以下输出显示了调用此方法的一个可能的测试运行结果。当然，如果你没有通过 Visual Studio 的“调试”选项卡指定命令行参数，则不会在控制台中看到它们被打印出来。

```
***** 我的第一个 C# 应用程序 *****

Hello World!

Arg: -godmode
Arg: -arg1
Arg: /arg2

Drive: C:\
Drive: D:\
OS: Microsoft Windows NT 6.2.9200.0
Number of processors: 8
.NET Version: 4.0.30319.42000
```

`Environment` 类型定义的成员不止前面示例中展示的那些。表 3-1 记录了一些其他值得关注的属性；不过，请务必查阅 .NET Framework 4.6 SDK 文档以获取完整详细信息。

### 表 3-1. System.Environment 的精选属性

| 属性 | 含义 |
| --- | --- |
| `ExitCode` | 获取或设置应用程序的退出代码 |
| `Is64BitOperatingSystem` | 返回一个 bool 值，表示主机是否运行 64 位操作系统 |
| `MachineName` | 获取当前机器的名称 |
| `NewLine` | 获取当前环境的换行符 |
| `SystemDirectory` | 返回系统目录的完整路径 |
| `UserName` | 返回启动此应用程序的用户名 |
| `Version` | 返回一个 `Version` 对象，表示 .NET 平台的版本 |

![Image](img/image01664.jpeg) **源代码**  SimpleCSharpApp 项目位于 `第 3 章` 子目录中。

## System.Console 类

本书前几章中创建的大多数示例应用程序都广泛使用了 `System.Console` 类。虽然控制台用户界面 (CUI) 可能不如图形用户界面 (GUI) 或 Web 应用程序那样吸引人，但将早期示例限制在控制台程序中，可以让你专注于 C# 语法和 .NET 平台的核心方面，而无需处理构建桌面 GUI 或网站的复杂性。

顾名思义，`Console` 类封装了基于控制台的应用程序的输入、输出和错误流操作。表 3-2 列出了一些（但肯定不是全部）值得关注的成员。如你所见，`Console` 类确实提供了一些可以为简单的命令行应用程序增添趣味的成员，例如更改背景和前景颜色以及发出蜂鸣声（以各种频率！）的能力。

### 表 3-2. System.Console 的精选成员

| 成员 | 含义 |
| --- | --- |
| `Beep()` | 此方法强制控制台发出指定频率和持续时间的蜂鸣声。 |
| `BackgroundColor` | 这些属性用于设置当前输出的背景/前景色。 |
| `ForegroundColor` | 它们可以被赋值为 `ConsoleColor` 枚举中的任意成员。 |
| `BufferHeight` | 这些属性用于控制控制台缓冲区区域的高度/宽度。 |
| `BufferWidth` | |
| `Title` | 此属性用于获取或设置当前控制台的标题。 |
| `WindowHeight` | 这些属性用于控制控制台相对于已建立缓冲区的窗口尺寸。 |
| `WindowWidth` | |
| `WindowTop` | |
| `WindowLeft` | |
| `Clear()` | 此方法用于清除已建立的缓冲区和控制台显示区域。 |

## 使用 Console 类进行基本输入与输出

除了表 3-2 中的成员外，`Console` 类型还定义了一组用于捕获输入和输出的方法，这些方法都是静态的，因此调用时需要在方法名前加上类名（`Console`）。如你所见，`WriteLine()` 用于将文本字符串（包含回车符）输出到输出流。`Write()` 方法用于将文本输出到输出流，但不包含回车符。`ReadLine()` 允许你从输入流接收信息，直到按下 Enter 键为止，而 `Read()` 则用于从输入流捕获单个字符。

为了演示如何使用 `Console` 类进行基本的输入/输出操作，请创建一个名为 `BasicConsoleIO` 的控制台应用程序项目，并将你的 `Main()` 方法更新为调用一个名为 `GetUserData()` 的辅助方法。

```
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** 基本控制台输入/输出 *****");
    GetUserData();
    Console.ReadLine();
  }

private static void GetUserData()
  {
  }
}
```

![Image](img/image01664.jpeg) **注意** Visual Studio 支持许多“代码片段”，激活后会自动插入代码。`cw` 代码片段在本书前几章中非常有用，因为它会自动扩展为 `Console.WriteLine()`！要亲自测试，请在 `Main()` 方法中的某处输入 `cw`，然后按两次 Tab 键（遗憾的是，`Console.ReadLine()` 没有对应的代码片段）。要查看所有代码片段，请在 C# 代码文件中右键单击，然后选择“插入代码片段”菜单选项。

在 `Program` 类中实现此方法，其逻辑应提示用户输入一些信息，并将每个项目回显到标准输出流。例如，你可以询问用户的姓名和年龄（为简单起见，将其视为文本值，而非预期的数值），如下所示：

```
static void GetUserData()
{
  // 获取姓名和年龄。
  Console.Write("请输入您的姓名：");
  string userName = Console.ReadLine();
  Console.Write("请输入您的年龄：");
  string userAge = Console.ReadLine();

// 更改回显颜色，纯属娱乐。
  ConsoleColor prevColor = Console.ForegroundColor;
  Console.ForegroundColor = ConsoleColor.Yellow;

// 回显到控制台。
  Console.WriteLine("您好 {0}！您今年 {1} 岁。",
  userName, userAge);

// 恢复之前的颜色。
  Console.ForegroundColor = prevColor;
}
```

毫不意外，当你运行此应用程序时，输入的数据会打印到控制台（并且使用了自定义颜色！）。

## 格式化控制台输出

在前几章中，你可能已经注意到各种字符串字面量中嵌入了大量诸如 `{0}` 和 `{1}` 之类的标记。.NET 平台支持一种字符串格式化风格，与 C 语言的 `printf()` 语句略有相似。简单来说，当你定义一个包含运行时才知道值的字符串字面量时，可以使用这种花括号语法在字面量中指定占位符。在运行时，传递给 `Console.WriteLine()` 的值会替换每个占位符。

`WriteLine()`的第一个参数代表一个字符串字面量，其中包含由`{0}`、`{1}`、`{2}`等指定的可选占位符。请注意，花括号占位符的起始序号始终为`0`。`WriteLine()`的其余参数只是要插入到各个占位符中的值。

![Image](img/image01664.jpeg) **注意** 如果你有比填充参数更多的唯一编号花括号占位符，运行时将引发格式异常。但是，如果填充参数多于占位符，则未使用的填充参数将被忽略。

允许在给定字符串中重复使用某个占位符。例如，如果你是披头士乐队的粉丝，并想构建字符串`"9, Number 9, Number 9"`，可以这样编写：

```
// John says...
Console.WriteLine("{0}, Number {0}, Number {0}", 9);
```

此外，要知道每个占位符可以放置在字符串字面量中的任何位置，并且不必遵循递增顺序。例如，考虑以下代码片段：

```
// Prints: 20, 10, 30
Console.WriteLine("{1}, {0}, {2}", 10, 20, 30);
```

## 格式化数值数据

如果你需要对数值数据进行更复杂的格式化，每个占位符可以选择性地包含各种格式字符。表 3-3 显示了最常见的格式化选项。

表 3-3. .NET 数值格式字符

| 字符串格式字符 | 含义 |
| --- | --- |
| `C` 或 `c` | 用于格式化货币。默认情况下，该标志会添加本地文化符号（美式英语为美元符号`$`）。 |
| `D` 或 `d` | 用于格式化十进制数。此标志还可以指定用于填充值的最小位数。 |
| `E` 或 `e` | 用于指数表示法。大小写控制指数常量是大写（`E`）还是小写（`e`）。 |
| `F` 或 `f` | 用于定点格式化。此标志还可以指定用于填充值的最小位数。 |
| `G` 或 `g` | 代表*常规*。此字符可用于将数字格式化为定点或指数格式。 |
| `N` 或 `n` | 用于基本数值格式化（带逗号）。 |
| `X` 或 `x` | 用于十六进制格式化。如果使用大写`X`，十六进制格式也将包含大写字符。 |

这些格式字符使用冒号标记（例如，`{0:C}`、`{1:d}`、`{2:X}`）附加到给定的占位符值。为了说明这一点，更新`Main()`方法以调用一个名为`FormatNumericalData()`的新辅助函数。在`Program`类中实现此方法，以多种方式格式化一个固定的数值。

```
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

你将在本书中看到更多需要的格式化示例；但是，如果你想进一步深入研究 .NET 字符串格式化，请查阅 .NET Framework 4.6 SDK 文档中的“格式化类型”主题。

![Image](img/image01664.jpeg) **源代码** `BasicConsoleIO`项目位于`Chapter 3`子目录中。

## 控制台应用程序之外的数值格式化

最后一点，请注意 .NET 字符串格式化字符的使用不仅限于控制台程序。在调用静态`string.Format()`方法时，也可以使用相同的格式化语法。当你需要在运行时为任何应用程序类型（例如，桌面 GUI 应用、ASP.NET Web 应用等）组合文本数据时，这会很有帮助。

`string.Format()` 方法返回一个新的 `string` 对象，该对象根据提供的标志进行格式化。之后，你可以根据需要自由使用该文本数据。例如，假设你正在构建一个图形化的 WPF 桌面应用程序，并且需要格式化一个字符串以在消息框中显示。以下代码说明了如何执行此操作，但请注意，在引用 `PresentationFramework.dll` 程序集供项目使用之前，此代码将无法编译（有关使用 Visual Studio 引用库的信息，请参见第 2 章）。

```csharp
static void DisplayMessage()
{
  // Using string.Format() to format a string literal.
  string userMessage = string.Format("100000 in hex is {0:x}", 100000);

  // You need to reference PresentationFramework.dll
  // in order to compile this line of code!
  System.Windows.MessageBox.Show(userMessage);
}
```

![Image](img/image01664.jpeg) **注意** .NET 4.6 引入了一种替代花括号占位符的语法，称为*字符串插值语法*。你将在本章后面部分学习这种方法。

## 系统数据类型和对应的 C# 关键字

像任何编程语言一样，C# 为基本数据类型定义了关键字，这些关键字用于表示局部变量、类数据成员变量、方法返回值和参数。然而，与其他编程语言不同，这些关键字不仅仅是编译器识别的简单标记。实际上，C# 数据类型关键字是 `System` 命名空间中完整类型的简写表示法。表 3-4 列出了每个系统数据类型、其范围、对应的 C# 关键字以及该类型是否符合公共语言规范（CLS）。

### 表 3-4. C# 的内在数据类型

![Table3-4](img/image01697.jpeg)

![Image](img/image01664.jpeg) **注意** 从第 1 章回顾，符合 CLS 的 .NET 代码可以被任何托管编程语言使用。如果你的程序公开了不符合 CLS 的数据，其他 .NET 语言可能无法使用它。

默认情况下，浮点数被视为 `double`。要声明 `float` 变量，请对原始数值使用后缀 `f` 或 `F`（`5.3F`），并对浮点数使用后缀 `m` 或 `M` 来声明 `decimal`（`300.5M`）。最后，原始整数默认为 `int` 数据类型。要将基础数据类型设置为 `long`，请使用后缀 `l` 或 `L`（`4L`）。

## 变量声明和初始化

声明局部变量（例如，成员作用域内的变量）时，需要指定数据类型，后跟变量名。首先，创建一个名为 `BasicDataTypes` 的新控制台应用程序项目。使用以下从 `Main()` 内部调用的辅助方法更新 `Program` 类：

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

请注意，在分配初始值之前使用局部变量是*编译器错误*。因此，最好在声明时为局部数据点分配一个初始值。你可以在一行中完成此操作，也可以将声明和赋值分成两个代码语句。

```csharp
static void LocalVarDeclarations()
{
  Console.WriteLine("=> 数据声明：");
  // 局部变量的声明和初始化方式如下：
  // dataType varName = initialValue;
  int myInt = 0;

  // 你也可以分两行进行声明和赋值。
  string myString;
  myString = "这是我的字符数据";

  Console.WriteLine();
}
```

在同一行代码中声明多个相同基础类型的变量也是允许的，例如以下三个 `bool` 变量：

```csharp
static void LocalVarDeclarations()
{
  Console.WriteLine("=> 数据声明：");
  int myInt = 0;
  string myString;
  myString = "这是我的字符数据";

  // 在同一行声明三个 bool 变量。
  bool b1 = true, b2 = false, b3 = b1;
  Console.WriteLine();
}
```

由于 C# 的 `bool` 关键字只是 `System.Boolean` 结构的简写形式，因此也可以使用其完整名称来分配任何数据类型（当然，这一点同样适用于任何 C# 数据类型关键字）。以下是 `LocalVarDeclarations()` 的最终实现，展示了声明局部变量的各种方式：

```csharp
static void LocalVarDeclarations()
{
  Console.WriteLine("=> 数据声明：");
  // 局部变量的声明和初始化方式如下：
  // dataType varName = initialValue;
  int myInt = 0;

  string myString;
  myString = "这是我的字符数据";

  // 在同一行声明三个 bool 变量。
  bool b1 = true, b2 = false, b3 = b1;

  // 使用 System.Boolean 数据类型声明一个 bool 变量。
  System.Boolean b4 = false;

  Console.WriteLine("您的数据：{0}, {1}, {2}, {3}, {4}, {5}",
      myInt, myString, b1, b2, b3, b4);

  Console.WriteLine();
}
```

## 内部数据类型与 `new` 运算符

所有内部数据类型都支持所谓的*默认构造函数*（参见第 5 章）。此功能允许你使用 `new` 关键字创建变量，该关键字会自动将变量设置为其默认值。

*   `bool` 变量被设置为 `false`。

*   数值数据被设置为 `0`（对于浮点数据类型，则为 `0.0`）。

*   `char` 变量被设置为单个空字符。

*   `BigInteger` 变量被设置为 `0`。

*   `DateTime` 变量被设置为 `1/1/0001 12:00:00 AM`。

*   对象引用（包括 `string`）被设置为 `null`。

![Image](img/image01664.jpeg) **注意** 前面列表中提到的 `BigInteger` 数据类型稍后将进行解释。

虽然在创建基本数据类型变量时使用 `new` 关键字比较繁琐，但以下是语法上格式正确的 C# 代码：

```csharp
static void NewingDataTypes()
{
  Console.WriteLine("=> 使用 new 创建变量：");
  bool b = new bool();              // 设置为 false。
  int i = new int();                // 设置为 0。
  double d = new double();          // 设置为 0。
  DateTime dt = new DateTime();     // 设置为 1/1/0001 12:00:00 AM
  Console.WriteLine("{0}, {1}, {2}, {3}", b, i, d, dt);
  Console.WriteLine();
}
```

## 数据类型类层次结构

有趣的是，即使是原始的 .NET 数据类型也排列在一个*类层次结构*中。如果你不熟悉继承的世界，你将在第 6 章中发现完整的细节。在此之前，只需理解类层次结构顶部的类型提供了一些默认行为，这些行为会授予派生类型。这些核心系统类型之间的关系可以如图 图 3-2 所示。

![9781484213339_Fig03-02.jpg](img/image01698.jpeg)

图 3-2. 系统类型的类层次结构

请注意，每种类型最终都派生自 `System.Object`，它定义了一组 .NET 基类库中所有类型通用的方法（例如 `ToString()`、`Equals()`、`GetHashCode()`）（这些方法在第 6 章中有详细说明）。

# C# 数据类型与成员详解

还要注意，许多数值数据类型派生自一个名为 `System.ValueType` 的类。`ValueType` 的后代自动在栈上分配，因此具有可预测的生命周期并且非常高效。另一方面，在其继承链中没有 `System.ValueType` 的类型（例如 `System.Type`、`System.String`、`System.Array`、`System.Exception` 和 `System.Delegate`）不是在栈上分配，而是在垃圾回收堆上分配。（你可以在第 4 章中找到关于此区别的更多信息。）

不必过分纠结于 `System.Object` 和 `System.ValueType` 的细节，只需理解，因为 C# 关键字（例如 `int`）只是相应系统类型（在本例中为 `System.Int32`）的简写形式，所以以下语法是完全合法的，因为 `System.Int32`（C# 的 `int`）最终派生自 `System.Object`，因此可以调用其任何公共成员，如下面的附加辅助函数所示：

```csharp
static void ObjectFunctionality()
{
  Console.WriteLine("=> System.Object 功能：");

  // C# 的 int 实际上是 System.Int32 的简写，
  // 它从 System.Object 继承了以下成员。
  Console.WriteLine("12.GetHashCode() = {0}", 12.GetHashCode());
  Console.WriteLine("12.Equals(23) = {0}", 12.Equals(23));
  Console.WriteLine("12.ToString() = {0}", 12.ToString());
  Console.WriteLine("12.GetType() = {0}", 12.GetType());
  Console.WriteLine();
}
```

如果你在 `Main()` 中调用此方法，你将看到如下所示的输出：

```
=> System.Object 功能：

12.GetHashCode() = 12
12.Equals(23) = False
12.ToString() = 12
12.GetType() = System.Int32
```

## 数值数据类型的成员

为了继续试验 C# 内部数据类型，需要了解 .NET 的数值类型支持 `MaxValue` 和 `MinValue` 属性，这些属性提供了有关给定类型可以存储的范围的信息。除了 `MinValue`/`MaxValue` 属性之外，给定的数值系统类型可能定义更多有用的成员。例如，`System.Double` 类型允许你获取 epsilon 和无穷大的值（这可能会引起具有数学天赋的人的兴趣）。为了说明这一点，请考虑以下辅助函数：

```csharp
static void DataTypeFunctionality()
{
  Console.WriteLine("=> 数据类型功能：");

  Console.WriteLine("int 的最大值：{0}", int.MaxValue);
  Console.WriteLine("int 的最小值：{0}", int.MinValue);
  Console.WriteLine("double 的最大值：{0}", double.MaxValue);
  Console.WriteLine("double 的最小值：{0}", double.MinValue);
  Console.WriteLine("double.Epsilon：{0}", double.Epsilon);
  Console.WriteLine("double.PositiveInfinity：{0}",
    double.PositiveInfinity);
  Console.WriteLine("double.NegativeInfinity：{0}",
    double.NegativeInfinity);
  Console.WriteLine();
}
```

## `System.Boolean` 的成员

接下来，考虑 `System.Boolean` 数据类型。C# 的 `bool` 唯一有效的赋值来自集合 {`true` | `false`}。鉴于此，应该清楚 `System.Boolean` 不支持 `MinValue`/`MaxValue` 属性集，而是支持 `TrueString`/`FalseString`（分别产生字符串 `"True"` 或 `"False"`）。示例如下：

```csharp
Console.WriteLine("bool.FalseString：{0}", bool.FalseString);
Console.WriteLine("bool.TrueString：{0}", bool.TrueString);
```

## `System.Char` 的成员

C# 的文本数据由 `string` 和 `char` 关键字表示，它们是 `System.String` 和 `System.Char` 的简单简写形式，两者在底层都是 Unicode。你可能已经知道，`string` 表示一组连续的字符（例如 `"Hello"`），而 `char` 可以表示 `string` 中的单个位置（例如 `'H'`）。

`System.Char` 类型提供了远超于仅保存单个字符数据的功能。通过使用 `System.Char` 的静态方法，你可以判断一个给定字符是数字、字母、标点符号或其他类型。请考虑以下方法：

```csharp
static void CharFunctionality()
{
  Console.WriteLine("=> char type Functionality:");
  char myChar = 'a';
  Console.WriteLine("char.IsDigit('a'): {0}", char.IsDigit(myChar));
  Console.WriteLine("char.IsLetter('a'): {0}", char.IsLetter(myChar));
  Console.WriteLine("char.IsWhiteSpace('Hello There', 5): {0}",
    char.IsWhiteSpace("Hello There", 5));
  Console.WriteLine("char.IsWhiteSpace('Hello There', 6): {0}",
    char.IsWhiteSpace("Hello There", 6));
  Console.WriteLine("char.IsPunctuation('?'): {0}",
    char.IsPunctuation('?'));
  Console.WriteLine();
}
```

如上方法所示，`System.Char` 的许多成员有两种调用约定：单个字符，或一个字符串加上指定待测试字符位置的数值索引。

## 从字符串数据中解析值

.NET 数据类型提供了根据文本等效项（例如，解析）生成其基础类型变量的能力。当你想要将某些用户输入数据（例如，基于 GUI 的下拉列表框中的选择）转换为数值时，此技术非常有用。请考虑一个名为 `ParseFromStrings()` 的方法中的以下解析逻辑。

```csharp
static void ParseFromStrings()
{
  Console.WriteLine("=> Data type parsing:");
  bool b = bool.Parse("True");
  Console.WriteLine("Value of b: {0}", b);
  double d = double.Parse("99.884");
  Console.WriteLine("Value of d: {0}", d);
  int i = int.Parse("8");
  Console.WriteLine("Value of i: {0}", i);
  char c = Char.Parse("w");
  Console.WriteLine("Value of c: {0}", c);
  Console.WriteLine();
}
```

## `System.DateTime` 和 `System.TimeSpan`

`System` 命名空间定义了一些有用的数据类型，它们没有对应的 C# 关键字，例如 `DateTime` 和 `TimeSpan` 结构。（我将把对 `System.Guid` 和 `System.Void`（如图 3-2 所示）的研究留给感兴趣的读者，但请注意，`System` 命名空间中的这两种数据类型在大多数应用程序中很少有用。）

`DateTime` 类型包含表示特定日期（月、日、年）和时间值的数据，两者都可以使用提供的成员以多种方式格式化。`TimeSpan` 结构允许你使用各种成员轻松定义和转换时间单位。

# 使用日期和时间

```csharp
static void UseDatesAndTimes()
{
  Console.WriteLine("=> Dates and Times:");

// This constructor takes (year, month, day).
  DateTime dt = new DateTime(2015, 10, 17);

// What day of the month is this?
  Console.WriteLine("The day of {0} is {1}", dt.Date, dt.DayOfWeek);

// Month is now December.
  dt = dt.AddMonths(2);
  Console.WriteLine("Daylight savings: {0}", dt.IsDaylightSavingTime());

// This constructor takes (hours, minutes, seconds).
  TimeSpan ts = new TimeSpan(4, 30, 0);
  Console.WriteLine(ts);

// Subtract 15 minutes from the current TimeSpan and
// print the result.
  Console.WriteLine(ts.Subtract(new TimeSpan(0, 15, 0)));
}
```

# `System.Numerics.dll` 程序集

`System.Numerics` 命名空间定义了一个名为 `BigInteger` 的结构。顾名思义，当你需要表示不受固定上限或下限约束的*巨大*数值时，可以使用 `BigInteger` 数据类型。

![Image](img/image01664.jpeg) **注意** `System.Numerics` 命名空间定义了第二个名为 `Complex` 的结构，它允许你对数学上复杂的数值数据进行建模（例如，虚数单位、实数数据、双曲正切）。如果你感兴趣，请查阅 .NET Framework 4.6 SDK 文档。

虽然你的许多 .NET 应用程序可能永远不需要使用 `BigInteger` 结构，但如果你确实需要定义一个巨大的数值，第一步是将 `System.Numerics.dll` 程序集引用到你的项目中。如果你想跟随当前示例，请执行以下任务：

1.  选择 Visual Studio 的“项目”![image](img/image01665.jpeg)“添加引用”菜单选项。
2.  在左侧“框架”选项卡中显示的库列表中，找到并选择 `System.Numerics.dll` 程序集。
3.  单击“确定”按钮。

完成此操作后，将以下 `using` 指令添加到文件中，该文件将使用 `BigInteger` 数据类型：

```csharp
// BigInteger lives here!
using System.Numerics;
```

此时，你可以使用 `new` 运算符创建一个 `BigInteger` 变量。在构造函数中，你可以指定一个数值，包括浮点数据。但是，请记住，当你定义一个整数字面量（例如 `500`）时，运行时会将数据类型默认为 `int`。同样，浮点数字面量（例如 `55.333`）将默认为 `double`。那么，如何将 `BigInteger` 设置为一个巨大的值，同时又不溢出用于原始数值的默认数据类型呢？

最简单的方法是将巨大的数值建立为文本字面量，然后通过静态的 `Parse()` 方法将其转换为 `BigInteger` 变量。如果需要，你也可以直接将一个字节数组传递给 `BigInteger` 类的构造函数。

![Image](img/image01664.jpeg) **注意** 在将值分配给 `BigInteger` 变量后，你无法更改它，因为数据是不可变的。但是，`BigInteger` 类定义了许多成员，这些成员将根据你的数据修改返回新的 `BigInteger` 对象（例如，后续代码示例中使用的静态 `Multiply()` 方法）。

无论如何，在定义了一个 `BigInteger` 变量之后，你会发现这个类定义了与 C# 其他内部数据类型（例如 `float`、`int`）类似的成员。此外，`BigInteger` 类定义了几个静态成员，允许你对 `BigInteger` 变量应用基本的数学表达式（例如加法和乘法）。以下是使用 `BigInteger` 类的示例：

```csharp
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

同样重要的是要注意，`BigInteger` 数据类型响应 C# 的内置数学运算符，例如 `+`、`-` 和 `*`。因此，你可以编写以下代码，而不是调用 `BigInteger.Multiply()` 来将两个巨大的数字相乘：

```csharp
BigInteger reallyBig2 = biggy * reallyBig;
```

至此，我希望你理解，表示基本数据类型的 C# 关键字在 .NET 基类库中都有对应的类型，每个类型都公开了固定的功能。虽然我没有详细介绍这些数据类型的每个成员，但你已经处于一个很好的位置，可以根据需要深入研究细节。请务必查阅 .NET Framework 4.6 SDK 文档，以获取有关各种 .NET 数据类型的完整详细信息——你可能会对其内置功能的丰富程度感到惊讶。

![Image](img/image01664.jpeg) **源代码** `BasicDataTypes` 项目位于 `Chapter 3` 子目录中。

# 处理字符串数据

`System.String` 提供了你期望从这样一个实用类中获得的大量方法，包括返回字符数据长度、在当前字符串中查找子字符串以及进行大小写转换的方法。表 3-5 列出了其中一些（但绝非全部）有趣的成员。

**表 3-5. `System.String` 的精选成员**

| String 成员 | 含义 |
| --- | --- |
| `Length` | 此属性返回当前字符串的长度。 |
| `Compare()` | 此静态方法比较两个字符串。 |
| `Contains()` | 此方法确定一个字符串是否包含特定的子字符串。 |
| `Equals()` | 此方法测试两个字符串对象是否包含相同的字符数据。 |
| `Format()` | 此静态方法使用其他基元（例如，数值数据、其他字符串）以及本章前面介绍的 `{0}` 表示法来格式化字符串。 |
| `Insert()` | 此方法在给定字符串中插入一个字符串。 |
| `PadLeft()` | 这些方法用于使用某些字符填充字符串。 |
| `PadRight()` |  |
| `Remove()` | 这些方法用于获取经过修改（删除或替换字符）的字符串副本。 |
| `Replace()` |  |
| `Split()` | 此方法返回一个 `String` 数组，其中包含此实例中由指定的 `char` 数组或 `string` 数组的元素分隔的子字符串。 |
| `Trim()` | 此方法从当前字符串的开头和结尾移除所有出现的指定字符集。 |
| `ToUpper()` | 这些方法分别创建当前字符串的大写或小写格式副本。 |
| `ToLower()` |  |

# 基本字符串操作

使用 `System.String` 的成员正如你所期望的那样。只需声明一个 `string` 变量，并通过点运算符使用提供的功能。请注意，`System.String` 的少数成员是静态成员，因此需要在类级别（而不是对象级别）调用。假设你已经创建了一个名为 `FunWithStrings` 的新控制台应用程序项目。编写以下方法，该方法应从 `Main()` 内部调用：

# 字符串基础

```csharp
static void BasicStringFunctionality()
{
  Console.WriteLine("=> 基本字符串功能:");
  string firstName = "Freddy";
  Console.WriteLine("firstName 的值: {0}", firstName);
  Console.WriteLine("firstName 有 {0} 个字符。", firstName.Length);
  Console.WriteLine("firstName 大写: {0}", firstName.ToUpper());
  Console.WriteLine("firstName 小写: {0}", firstName.ToLower());
  Console.WriteLine("firstName 包含字母 y?: {0}",
    firstName.Contains("y"));
  Console.WriteLine("firstName 替换后: {0}", firstName.Replace("dy", ""));
  Console.WriteLine();
}
```

这里无需多言，因为此方法只是在本地 `string` 变量上调用了各种成员，例如 `ToUpper()` 和 `Contains()`，以产生各种格式和转换。以下是初始输出：

```
***** Fun with Strings *****

=> 基本字符串功能:
firstName 的值: Freddy
firstName 有 6 个字符。
firstName 大写: FREDDY
firstName 小写: freddy
firstName 包含字母 y?: True
firstName 替换后: Fred
```

虽然这个输出看起来并不太令人惊讶，但通过调用 `Replace()` 方法看到的输出有点误导性。实际上，`firstName` 变量根本没有改变；相反，你收到的是一个修改格式后的新 `string`。稍后你将重新审视字符串的不可变性。

## 字符串连接

`string` 变量可以通过 C# 的 `+`（以及 `+=`）运算符连接在一起，以构建更大的 `string`。如你所知，这种技术正式称为字符串连接。考虑以下新的辅助函数：

```csharp
static void StringConcatenation()
{
  Console.WriteLine("=> 字符串连接:");
  string s1 = "Programming the ";
  string s2 = "PsychoDrill (PTP)";
  string s3 = s1 + s2;
  Console.WriteLine(s3);
  Console.WriteLine();
}
```

你可能会感兴趣的是，C# 编译器会将 `+` 符号处理为对静态 `String.Concat()` 方法的调用。鉴于此，可以直接调用 `String.Concat()` 来执行字符串连接（尽管这样做实际上并没有获得任何好处——事实上，你多敲了几个键！）。

```csharp
static void StringConcatenation()
{
  Console.WriteLine("=> 字符串连接:");
  string s1 = "Programming the ";
  string s2 = "PsychoDrill (PTP)";
  string s3 = String.Concat(s1, s2);
  Console.WriteLine(s3);
  Console.WriteLine();
}
```

## 转义字符

与其他基于 C 的语言一样，C# 字符串字面量可能包含各种转义字符，这些字符决定了字符数据应如何打印到输出流。每个转义字符都以反斜杠开头，后跟一个特定的标记。如果你对这些转义字符背后的含义有些生疏，表 3-6 列出了更常见的选项。

表 3-6. 字符串字面量转义字符

| 字符 | 含义 |
| --- | --- |
| `\'` | 在字符串字面量中插入单引号。 |
| `\"` | 在字符串字面量中插入双引号。 |
| `\\` | 在字符串字面量中插入反斜杠。这在定义文件或网络路径时非常有用。 |
| `\a` | 触发系统警报（蜂鸣声）。对于控制台程序，这可以是对用户的音频提示。 |
| `\n` | 插入新行（在 Windows 平台上）。 |
| `\r` | 插入回车符。 |
| `\t` | 在字符串字面量中插入水平制表符。 |

例如，要打印一个每个单词之间包含制表符的字符串，可以使用 `\t` 转义字符。或者，假设你想创建一个包含引号的字符串字面量，另一个定义目录路径的字符串字面量，以及最后一个在打印字符数据后插入三个空行的字符串字面量。要在没有编译器错误的情况下做到这一点，你需要使用 `\"`、`\\` 和 `\n` 转义字符。另外，为了惹恼你周围 10 英尺范围内的任何人，请注意我在每个字符串字面量中都嵌入了一个警报（以触发蜂鸣声）。考虑以下代码：

```csharp
static void EscapeChars()
{
  Console.WriteLine("=> 转义字符:\a");
  string strWithTabs = "Model\tColor\tSpeed\tPet Name\a ";
  Console.WriteLine(strWithTabs);
  Console.WriteLine("Everyone loves \"Hello World\"\a ");
  Console.WriteLine("C:\\MyApp\\bin\\Debug\a ");
  // 总共添加 4 个空行（然后再次蜂鸣！）。
  Console.WriteLine("All finished.\n\n\n\a ");
  Console.WriteLine();
}
```

## 定义逐字字符串

当你为字符串字面量添加 `@` 符号前缀时，就创建了所谓的逐字字符串。使用逐字字符串，你可以禁用字面量转义字符的处理，并按原样打印 `string`。这在处理表示目录和网络路径的 `string` 时最为有用。因此，无需使用 `\\` 转义字符，你可以直接编写以下代码：

```csharp
// 以下字符串按原样打印，
// 因此所有转义字符都会显示出来。
Console.WriteLine(@"C:\MyApp\bin\Debug");
```

还要注意，逐字字符串可用于保留跨越多行的字符串的空白。

```csharp
// 逐字字符串会保留空白。
string myLongString = @"This is a very
     very
          very
               long string";
Console.WriteLine(myLongString);
```

使用逐字字符串，你还可以通过将 `"` 标记加倍来直接在字面量字符串中插入双引号。

```csharp
Console.WriteLine(@"Cerebus said ""Darrr! Pret-ty sun-sets""");
```

## 字符串与相等性