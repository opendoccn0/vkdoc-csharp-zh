# 3. C# 核心编程结构，第一部分

本章通过介绍一系列短小精悍、独立成篇的主题，正式开启你对 C# 编程语言的探索之旅。在深入学习 .NET Core 框架之前，你必须熟练掌握这些内容。首要任务是理解如何构建程序的`应用程序对象`，并剖析可执行程序入口点（即`Main()`方法）的组成。接下来，你将研究 C# 的基本数据类型（及其在`System`命名空间中的对应类型），包括对`System.String`和`System.Text.StringBuilder`类的探讨。

在掌握了 .NET Core 基本数据类型的细节之后，你将学习多种数据类型转换技术，包括缩窄转换、扩宽转换，以及`checked`和`unchecked`关键字的使用。

本章还将探讨 C# 中`var`关键字的作用，它允许你*隐式*定义局部变量。正如你将在本书后面看到的，在使用`LINQ`技术集时，隐式类型即便不是必须的，也极其有用。最后，本章将快速介绍 C# 中用于通过各种循环和决策结构控制应用程序流程的关键字和运算符，以此作为本章的收尾。

## 简单 C# 程序剖析

C# 要求所有程序逻辑都必须包含在类型定义中（回顾第 1 章，*类型*是一个通用术语，指代 {类、接口、结构、枚举、委托} 集合中的成员）。与许多其他语言不同，在 C# 中无法创建全局函数或全局数据点。相反，所有数据成员和所有方法都必须包含在类型定义内。为了开始学习，创建一个名为`SimpleCSharpApp`的新 .NET Core C# 控制台应用程序项目。你可能会同意，初始`Program.cs`文件中的代码相当平淡无奇。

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

鉴于此，请用以下代码语句更新`Program`类中的`Main()`方法：

```
class Program
{
static void Main(string[] args)
{
// 向用户显示一条简单消息。
Console.WriteLine("***** 我的第一个 C# 应用程序 *****");
Console.WriteLine("Hello World!");
Console.WriteLine();
// 等待按下 Enter 键后再关闭。
Console.ReadLine();
}
}
```

**注意**
C# 是一种区分大小写的编程语言。因此，`Main`与`main`不同，`Readline`与`ReadLine`也不同。请注意，所有 C# 关键字都是小写的（例如`public`、`lock`、`class`、`dynamic`），而命名空间、类型和成员名称（按惯例）以大写字母开头，并且任何嵌入单词的首字母也大写（例如`Console.WriteLine`、`System.Windows.MessageBox`、`System.Data.SqlClient`）。一条经验法则是：每当你收到关于“未定义符号”的编译器错误时，请首先检查拼写和大小写！

前面的代码包含一个类类型的定义，该类支持一个名为`Main()`的单一方法。默认情况下，Visual Studio 将定义`Main()`的类命名为`Program`；但是，如果你愿意，可以自由更改此名称。每个可执行的 C# 应用程序（控制台程序、Windows 桌面程序或 Windows 服务）都必须包含一个定义了`Main()`方法的类，该方法用于标识应用程序的入口点。

正式来说，定义`Main()`方法的类被称为`应用程序对象`。单个可执行应用程序可以有多个应用程序对象（这在执行单元测试时很有用），但此时编译器必须知道哪个`Main()`方法应作为入口点。这可以通过项目文件中的`<startupobject>`元素，或通过 Visual Studio 项目属性窗口“应用程序”选项卡上的“启动对象”下拉列表框来完成。

请注意，`Main()`的签名带有`static`关键字，这将在第 5 章中详细讨论。目前，只需理解静态成员的作用域是类级别（而非对象级别），因此可以在无需先创建新类实例的情况下调用它们。

除了`static`关键字，这个`Main()`方法还有一个参数，恰好是一个字符串数组（`string[] args`）。虽然你目前没有处理这个数组，但此参数可以包含任意数量的传入命令行参数（稍后你将看到如何访问它们）。最后，这个`Main()`方法被设置为`void`返回值，这意味着在退出方法作用域之前，你不需要使用`return`关键字显式定义返回值。

`Program`类的逻辑位于`Main()`方法内。在这里，你使用了定义在`System`命名空间中的`Console`类。在其成员集合中，有静态方法`WriteLine()`，正如你可能猜到的，它会向标准输出发送一个文本字符串和回车符。你还调用了`Console.ReadLine()`以确保 Visual Studio IDE 启动的命令提示符保持可见。当使用 Visual Studio（在调试或发布模式下）运行 .NET Core 控制台应用程序时，控制台窗口默认保持可见。可以通过启用“工具”➤“选项”➤“调试”下的“调试停止时自动关闭控制台”设置来更改此行为。`Console.ReadLine`方法的作用是，如果程序是通过在 Windows 资源管理器中双击产品`*.exe`文件来执行的，则保持窗口打开。稍后你将了解更多关于`System.Console`类的信息。

### `Main()`方法的变体（更新至 7.1）

默认情况下，Visual Studio 会生成一个`Main()`方法，它具有`void`返回值和一个`string`类型的数组作为唯一的输入参数。然而，这并不是`Main()`唯一可能的形式。你可以使用以下任何签名来构建应用程序的入口点（假设它包含在 C# 类或结构定义中）：

```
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

随着 C# 7.1 的发布，`Main()`方法现在可以是异步的。异步编程将在第 15 章中介绍，但现在要知道还有四种额外的签名：

```
static Task Main()
static Task Main()
static Task Main(string[])
static Task Main(string[])
```

**注意**
`Main()`方法也可以定义为`public`而不是`private`，如果你没有提供特定的访问修饰符，则默认为`private`。Visual Studio 自动将程序的`Main()`方法定义为隐式的`private`。

显然，你选择如何构建`Main()`将基于三个问题。首先，当`Main()`执行完毕且程序终止时，你是否想向系统返回一个值？如果是，你需要返回`int`数据类型而不是`void`。其次，你是否需要处理任何用户提供的命令行参数？如果是，它们将存储在`string`数组中。最后，你是否需要从`Main`方法调用异步代码？让我们更详细地研究前两个选项，将异步选项留到第 15 章讨论。

### 指定应用程序错误代码

虽然绝大多数`Main()`方法会返回`void`作为返回值，但允许从`Main()`返回`int`值使得 C# 与其他基于 C 的语言保持一致。按照惯例，返回值`0`表示程序已成功终止，而其他值（例如`-1`）则表示错误状态（请注意，即使你构建了一个原型返回`void`的`Main()`方法，系统也会自动返回值`0`）。

在 Windows 操作系统上，应用程序的返回值存储在一个名为`%ERRORLEVEL%`的系统环境变量中。如果你创建一个以编程方式启动另一个可执行文件的应用程序（第 19 章将讨论此主题），则可以使用所启动进程的`ExitCode`属性获取`%ERRORLEVEL%`的值。

鉴于应用程序的返回值是在应用程序终止时传递给系统的，因此应用程序显然无法在运行时获取并显示其最终错误代码。然而，为了说明如何在程序终止时查看此错误级别，请首先更新`Main()`方法，如下所示：

```
// 注意我们现在返回的是 int，而不是 void。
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

现在，让我们借助批处理文件来捕获 `Main()` 的返回值。使用 Windows 资源管理器，导航到包含项目文件的文件夹（例如 `C:\SimpleCSharpApp\SimpleCSharpApp`）。在该文件夹中添加一个名为 `SimpleCSharpApp.cmd` 的新文本文件，其中包含以下指令（如果你以前没有编写过 `*.cmd` 文件，不必担心细节）：

```
@echo off
rem 用于 SimpleCSharpApp.exe 的批处理文件
rem 用于捕获应用程序的返回值。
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

此时，打开命令提示符并导航到包含新 `*.cmd` 文件的文件夹。通过键入文件名并按 Enter 键来执行该文件。鉴于你的 `Main()` 方法返回 `-1`，你应该会看到如下所示的输出。如果 `Main()` 方法返回 `0`，你将在控制台看到“此应用程序已成功！”的消息。

```
***** 我的第一个 C# 应用程序 *****
Hello World!
此应用程序已失败！
返回值 = -1
全部完成。
```

上述 `*.cmd` 文件的 PowerShell 等效版本是：

```
dotnet run
if (&LastExitCode -eq 0) {
    Write-Host "此应用程序已成功！"
} else
{
    Write-Host "此应用程序已失败！"
}
Write-Host "全部完成。"
```

绝大多数（如果不是全部）C# 应用程序将使用 `void` 作为 `Main()` 的返回值，正如你所记得的，这会隐式返回错误代码零。为此，本书中使用的 `Main()` 方法（除了当前示例之外）确实会返回 `void`（并且其余项目当然不需要使用批处理文件来捕获返回代码）。

### 处理命令行参数

既然你已经更好地理解了 `Main()` 方法的返回值，让我们来检查传入的 `string` 数据数组。假设你现在想要更新应用程序以处理任何可能的命令行参数。一种方法是使用 C# `for` 循环。（请注意，C# 的迭代结构将在本章末尾附近进行详细讨论。）

```
static int Main(string[] args)
{
    // 显示一条消息并等待按下 Enter 键。
    Console.WriteLine("***** 我的第一个 C# 应用程序 *****");
    Console.WriteLine("Hello World!");
    Console.WriteLine();
    // 处理任何传入的参数。
    for (int i = 0; i < args.Length; i++)
    {
        Console.WriteLine("参数: {0}", args[i]);
    }
    Console.ReadLine();
    // 返回一个任意的错误代码。
    return -1;
}
```

在这里，你使用 `System.Array` 的 `Length` 属性检查 `string` 数组是否包含一定数量的项。正如你将在第 4 章中看到的，所有 C# 数组实际上都是 `System.Array` 类的别名，因此共享一组公共成员。当你遍历数组中的每个项时，其值会打印到控制台窗口。在命令行提供参数同样简单，如下所示：

```
C:\SimpleCSharpApp>dotnet run /arg1 -arg2
***** 我的第一个 C# 应用程序 *****
Hello World!
参数: /arg1
参数: -arg2
```

作为标准 `for` 循环的替代方案，你可以使用 C# `foreach` 关键字遍历传入的 `string` 数组。以下是一些示例用法（但同样，你将在本章后面看到循环结构的具体细节）：

```
// 注意，使用 "foreach" 时无需检查数组的大小。
static int Main(string[] args)
{
    ...
    // 使用 foreach 处理任何传入的参数。
    foreach(string arg in args)
    {
        Console.WriteLine("参数: {0}", arg);
    }
    Console.ReadLine();
    return -1;
}
```

最后，你还可以使用 `System.Environment` 类型的静态 `GetCommandLineArgs()` 方法访问命令行参数。此方法的返回值是一个 `string` 数组。第一个索引标识应用程序本身的名称，而数组中的其余元素包含各个命令行参数。请注意，使用此方法时，不再需要将 `Main()` 定义为接受 `string` 数组作为输入参数，尽管这样做也无妨。

```
static int Main(string[] args)
{
    ...
    // 使用 System.Environment 获取参数。
    string[] theArgs = Environment.GetCommandLineArgs();
    foreach(string arg in theArgs)
        Console.WriteLine("参数: {0}", arg);
    Console.ReadLine();
    return -1;
}
```

当然，由你决定程序将响应哪些命令行参数（如果有的话）以及它们的格式（例如使用 `-` 或 `/` 前缀）。在这里，我只是简单地传入了一系列直接打印到命令提示符的选项。然而，假设你正在创建一个新的视频游戏，并编写程序来处理一个名为 `-godmode` 的选项。如果用户使用此标志启动你的应用程序，你就知道他实际上是一个*作弊者*，并且你可以采取适当的行动。

### 使用 Visual Studio 指定命令行参数

在现实世界中，最终用户可以选择在启动程序时提供命令行参数。然而，在开发周期中，你可能希望为测试目的指定可能的命令行标志。要在 Visual Studio 中执行此操作，请在解决方案资源管理器中右键单击项目名称，然后选择左侧的“调试”选项卡。在那里，使用“应用程序参数”文本框指定值（参见图 3-1）并保存更改。

![../images/340876_9_En_3_Chapter/340876_9_En_3_Fig1_HTML.jpg](img/340876_9_En_3_Fig1_HTML.jpg)

图 3-1. 在 Visual Studio 中设置应用程序参数

在你设置了此类命令行参数后，当在 Visual Studio IDE 中调试或运行应用程序时，它们将自动传递给 `Main()` 方法。

## 趣味补充：`System.Environment` 类的其他成员

`Environment` 类除了 `GetCommandLineArgs()` 之外，还公开了许多非常有用的方法。具体来说，该类允许你通过多种静态成员获取当前托管 .NET Core 应用程序的操作系统的详细信息。为了说明 `System.Environment` 的实用性，请更新你的 `Main()` 方法，使其调用一个名为 `ShowEnvironmentDetails()` 的辅助方法。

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

在你的 `Program` 类中实现此方法，以调用 `Environment` 类型的各种成员。

```
static void ShowEnvironmentDetails()
{
    // 打印本机的驱动器信息以及其他有趣的详细信息。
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

以下输出展示了调用此方法的一个可能测试结果。当然，如果你没有通过 Visual Studio 的“调试”选项卡指定命令行参数，你将不会在控制台中看到它们被打印出来。

```
***** 我的第一个 C# 应用程序 *****
Hello World!
驱动器: C:\
操作系统: Microsoft Windows NT 6.2.9200.0
处理器数量: 16
.NET Core 版本: 3.1\. 0
```

`Environment` 类型定义的成员不止前面示例中展示的那些。表 3-1 记录了一些其他值得关注的属性；不过，请务必查阅在线文档以获取完整详细信息。

**表 3-1.** `System.Environment` 的精选属性

| 属性 | 含义 |
| --- | --- |
| `ExitCode` | 获取或设置应用程序的退出代码 |
| `Is64BitOperatingSystem` | 返回一个 `bool` 值，表示主机是否运行 64 位操作系统 |
| `MachineName` | 获取当前计算机的名称 |
| `NewLine` | 获取当前环境的新行符号 |
| `SystemDirectory` | 返回系统目录的完整路径 |
| `UserName` | 返回启动此应用程序的用户名 |
| `Version` | 返回一个 `Version` 对象，表示 .NET Core 平台的版本 |

## `System.Console` 类

本书最初几章中创建的所有示例应用程序几乎都广泛使用了 `System.Console` 类。虽然控制台用户界面 (CUI) 可能不如图形用户界面 (GUI) 或 Web 应用程序那样吸引人，但将早期示例限制在控制台程序中，可以让你专注于 C# 语法和 .NET Core 平台的核心方面，而无需处理构建桌面 GUI 或网站的复杂性。

顾名思义，`Console` 类封装了基于控制台的应用程序的输入、输出和错误流操作。表 3-2 列出了一些（但肯定不是全部）值得关注的成员。如你所见，`Console` 类确实提供了一些可以为简单的命令行应用程序增添趣味的成员，例如更改背景和前景色以及发出蜂鸣声（以各种频率！）的功能。

**表 3-2.** `System.Console` 的精选成员

| 成员 | 含义 |
| --- | --- |
| `Beep()` | 此方法强制控制台发出指定频率和持续时间的蜂鸣声。 |
| `BackgroundColor` | 这些属性设置当前输出的背景/前景色。 |
| `ForegroundColor` | 它们可以被赋值为 `ConsoleColor` 枚举中的任何成员。 |
| `BufferHeight` / `BufferWidth` | 这些属性控制控制台缓冲区区域的高度/宽度。 |
| `Title` | 此属性获取或设置当前控制台的标题。 |
| `WindowHeight` / `WindowWidth` / `WindowTop` / `WindowLeft` | 这些属性控制控制台相对于已建立缓冲区的尺寸。 |
| `Clear()` | 此方法清除已建立的缓冲区和控制台显示区域。 |

### 使用 `Console` 类进行基本输入和输出

除了表 3-2 中的成员之外，`Console` 类型还定义了一组用于捕获输入和输出的方法，所有这些方法都是静态的，因此通过将类名 (`Console`) 作为方法名的前缀来调用。如你所见，`WriteLine()` 将文本字符串（包括回车符）输出到输出流。`Write()` 方法将文本输出到输出流，不带回车符。`ReadLine()` 允许你从输入流接收信息，直到按下 Enter 键，而 `Read()` 用于从输入流捕获单个字符。

为了演示使用 `Console` 类进行基本 I/O 操作，请创建一个名为 `BasicConsoleIO` 的新控制台应用程序项目，并更新你的 `Main()` 方法，使其调用一个名为 `GetUserData()` 的辅助方法。

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 基本控制台 I/O *****");
        GetUserData();
        Console.ReadLine();
    }
    private static void GetUserData()
    {
    }
}
```

**注意：** Visual Studio 支持许多“代码片段”，这些片段在激活后会插入代码。`cw` 代码片段在本书的前几章中非常有用，因为它会自动扩展为 `Console.WriteLine()`！要亲自测试，请在 `Main()` 方法中的某处输入 `cw`，然后按两次 Tab 键（遗憾的是，`Console.ReadLine()` 没有对应的代码片段）。要查看所有代码片段，请在 C# 代码文件中右键单击，然后选择“代码片段”菜单选项。

在 `Program` 类中实现此方法，其逻辑是提示用户输入一些信息，并将每个项目回显到标准输出流。例如，你可以询问用户的姓名和年龄（为简单起见，将其视为文本值，而不是预期的数值），如下所示：

```
static void GetUserData()
{
    // 获取姓名和年龄。
    Console.Write("请输入您的姓名: ");
    string userName = Console.ReadLine();
    Console.Write("请输入您的年龄: ");
    string userAge = Console.ReadLine();
    // 更改回显颜色，只是为了好玩。
    ConsoleColor prevColor = Console.ForegroundColor;
    Console.ForegroundColor = ConsoleColor.Yellow;
    // 回显到控制台。
    Console.WriteLine("您好 {0}！您今年 {1} 岁。",
        userName, userAge);
    // 恢复之前的颜色。
    Console.ForegroundColor = prevColor;
}
```

毫不奇怪，当你运行此应用程序时，输入的数据会打印到控制台（并且还使用了自定义颜色！）。

### 格式化控制台输出

在前几章中，你可能已经注意到，许多字符串字面量中嵌入了诸如 `{0}` 和 `{1}` 之类的标记。.NET Core 平台支持一种字符串格式化风格，与 C 语言的 `printf()` 语句略有相似。简而言之，当你定义一个包含数据段的字符串字面量，而这些数据段的值在运行时才能确定时，你可以使用这种花括号语法在字面量中指定占位符。在运行时，传递给 `Console.WriteLine()` 的值会替换每个占位符。

`WriteLine()` 的第一个参数代表一个字符串字面量，其中包含由 `{0}`、`{1}`、`{2}` 等指定的可选占位符。请注意，花括号占位符的第一个序号始终从 `0` 开始。`WriteLine()` 的其余参数就是将要插入到各个占位符中的值。

**注意**

如果你有比填充参数数量更多的、编号唯一的花括号占位符，则会在运行时收到格式异常。但是，如果填充参数多于占位符，则未使用的填充参数会被忽略。

允许在给定的字符串中重复使用同一个占位符。例如，如果你是披头士乐队的粉丝，并且想要构建字符串 `"9, Number 9, Number 9"`，你可以这样写：

```
// John says...
Console.WriteLine("{0}, Number {0}, Number {0}", 9);
```

此外，要知道，可以将每个占位符放置在字符串字面量中的任何位置，并且不必遵循递增的顺序。例如，考虑以下代码片段：

```
// Prints: 20, 10, 30
Console.WriteLine("{1}, {0}, {2}", 10, 20, 30);
```

字符串也可以使用字符串插值进行格式化，这将在本章后面介绍。

### 格式化数值数据

如果你需要对数值数据进行更精细的格式化，每个占位符可以选择性地包含各种格式字符。表 3-3 显示了最常见的格式化选项。

**表 3-3.** .NET Core 数值格式字符

| 字符串格式字符 | 含义 |
| --- | --- |
| `C` 或 `c` | 用于格式化货币。默认情况下，该标志会添加本地文化符号（美式英语为美元符号 [$]）。 |
| `D` 或 `d` | 用于格式化十进制数。此标志还可以指定用于填充该值的最小位数。 |
| `E` 或 `e` | 用于指数表示法。大小写控制指数常量是大写 (`E`) 还是小写 (`e`)。 |
| `F` 或 `f` | 用于定点格式化。此标志还可以指定用于填充该值的最小位数。 |
| `G` 或 `g` | 代表*常规*。此字符可用于将数字格式化为定点格式或指数格式。 |
| `N` 或 `n` | 用于基本数值格式化（带逗号）。 |
| `X` 或 `x` | 用于十六进制格式化。如果你使用大写 `X`，你的十六进制格式也将包含大写字符。 |

这些格式字符使用冒号标记（例如，`{0:C}`、`{1:d}`、`{2:X}`）附加到给定的占位符值。为了说明这一点，请更新 `Main()` 方法以调用一个名为 `FormatNumericalData()` 的新辅助函数。在你的 `Program` 类中实现此方法，以多种方式格式化一个固定的数值。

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

以下输出显示了调用 `FormatNumericalData()` 方法的结果：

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

在本书中，你会在需要时看到更多的格式化示例；但是，如果你有兴趣进一步深入研究字符串格式化，请查阅 .NET Core 文档中的“格式化类型”主题。

### 在控制台应用程序之外格式化数值数据

最后一点，请注意，字符串格式字符的使用并不仅限于控制台程序。在调用静态的 `string.Format()` 方法时，也可以使用相同的格式化语法。当你需要在运行时组合文本数据以用于任何应用程序类型（例如，桌面 GUI 应用、ASP.NET Web 应用等）时，这会很有帮助。

`string.Format()` 方法返回一个新的 `string` 对象，该对象根据提供的标志进行格式化。以下代码以十六进制格式格式化一个字符串：

```
// Using string.Format() to format a string literal.
string userMessage = string.Format("100000 in hex is {0:x}", 100000);
```

## 系统数据类型及对应的 C# 关键字

与任何编程语言一样，C# 为基本数据类型定义了关键字，这些数据类型用于表示局部变量、类数据成员变量、方法返回值和参数。然而，与其他编程语言不同，这些关键字不仅仅是简单的编译器可识别的标记。实际上，C# 数据类型关键字是 `System` 命名空间中完整类型的简写符号。表 3-4 列出了每个系统数据类型、其范围、对应的 C# 关键字以及该类型是否符合公共语言规范 (CLS)。所有系统类型都在 `System` 命名空间中，为了可读性，表中省略了该命名空间。

**表 3-4.** C# 的内置数据类型

| C# 简写 | 符合 CLS？ | 系统类型 | 范围 | 含义 |
| --- | --- | --- | --- | --- |
| `bool` | 是 | `Boolean` | true 或 false | 表示真或假 |
| `sbyte` | 否 | `SByte` | –128 到 127 | 有符号 8 位数字 |
| `byte` | 是 | `Byte` | 0 到 255 | 无符号 8 位数字 |
| `short` | 是 | `Int16` | –32,768 到 32,767 | 有符号 16 位数字 |
| `ushort` | 否 | `UInt16` | 0 到 65,535 | 无符号 16 位数字 |
| `int` | 是 | `Int32` | –2,147,483,648 到 2,147,483,647 | 有符号 32 位数字 |
| `uint` | 否 | `UInt32` | 0 到 4,294,967,295 | 无符号 32 位数字 |
| `long` | 是 | `Int64` | –9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 | 有符号 64 位数字 |
| `ulong` | 否 | `UInt64` | 0 到 18,446,744,073,709,551,615 | 无符号 64 位数字 |
| `char` | 是 | `Char` | U+0000 到 U+ffff | 单个 16 位 Unicode 字符 |
| `float` | 是 | `Single` | –3.4 × 10³⁸ 到 +3.4 × 10³⁸ | 32 位浮点数 |
| `double` | 是 | `Double` | ±5.0 × 10^(–324) 到 ±1.7 × 10³⁰⁸ | 64 位浮点数 |
| `decimal` | 是 | `Decimal` | (–7.9 × 10²⁸ 到 7.9 × 10²⁸) / (10^(0 到 28)) | 128 位有符号数字 |
| `string` | 是 | `String` | 受系统内存限制 | 表示一组 Unicode 字符 |
| `object` | 是 | `Object` | 可以在对象变量中存储任何数据类型 | .NET 宇宙中所有类型的基类 |

**注意**

回顾第 1 章，符合 CLS 的 .NET Core 代码可以被任何其他 .NET Core 编程语言使用。如果你的程序公开了不符合 CLS 的数据，其他 .NET Core 语言可能无法使用它。

### 变量声明与初始化

当声明局部变量（例如成员作用域内的变量）时，需指定数据类型，后跟变量名。首先，创建一个名为 `BasicDataTypes` 的新控制台应用程序项目。将 `Program` 类更新为以下从 `Main()` 内部调用的辅助方法：

```
static void LocalVarDeclarations()
{
Console.WriteLine("=> Data Declarations:");
// 局部变量的声明方式如下：
// dataType varName;
int myInt;
string myString;
Console.WriteLine();
}
```

请注意，在赋值初始值之前使用局部变量属于*编译器错误*。因此，最佳实践是在声明时即为局部数据点分配初始值。你可以在单行中完成此操作，或将声明和赋值分为两条代码语句。

```
static void LocalVarDeclarations()
{
Console.WriteLine("=> Data Declarations:");
// 局部变量的声明和初始化方式如下：
// dataType varName = initialValue;
int myInt = 0;
// 你也可以分两行进行声明和赋值。
string myString;
myString = "This is my character data";
Console.WriteLine();
}
```

在同一行代码中声明多个相同基础类型的变量也是允许的，如下面三个 `bool` 变量所示：

```
static void LocalVarDeclarations()
{
Console.WriteLine("=> Data Declarations:");
int myInt = 0;
string myString;
myString = "This is my character data";
// 在同一行声明 3 个 bool 变量。
bool b1 = true, b2 = false, b3 = b1;
Console.WriteLine();
}
```

由于 C# 的 `bool` 关键字只是 `System.Boolean` 结构的简写形式，因此也可以使用其完整名称来分配任何数据类型（当然，这一点同样适用于任何 C# 数据类型关键字）。以下是 `LocalVarDeclarations()` 的最终实现，展示了声明局部变量的各种方式：

# C# 数据类型

## 默认字面量（C# 7.1 新增）

`default` 字面量为变量分配其数据类型的默认值。这适用于标准数据类型以及自定义类（第 5 章）和泛型类型（第 10 章）。创建一个名为 `DefaultDeclarations()` 的新方法，并添加以下代码：

```csharp
static void DefaultDeclarations()
{
    Console.WriteLine("=> Default Declarations:");
    int myInt = default;
}
```

## 内部数据类型与 new 运算符

所有内部数据类型都支持所谓的*默认构造函数*（参见第 5 章）。此功能允许你使用 `new` 关键字创建变量，该关键字会自动将变量设置为其默认值：

*   `bool` 变量被设置为 `false`。
*   数值数据被设置为 `0`（对于浮点数据类型则为 `0.0`）。
*   `char` 变量被设置为单个空字符。
*   `BigInteger` 变量被设置为 `0`。
*   `DateTime` 变量被设置为 `1/1/0001 12:00:00 AM`。
*   对象引用（包括 `string`）被设置为 `null`。

> **注意**
> 前面列表中提到的 `BigInteger` 数据类型稍后将进行解释。

尽管在创建基本数据类型变量时使用 `new` 关键字较为繁琐，但以下是语法上正确的 C# 代码：

```csharp
static void NewingDataTypes()
{
    Console.WriteLine("=> Using new to create variables:");
    bool b = new bool();              // 设置为 false。
    int i = new int();                // 设置为 0。
    double d = new double();          // 设置为 0。
    DateTime dt = new DateTime();     // 设置为 1/1/0001 12:00:00 AM
    Console.WriteLine("{0}, {1}, {2}, {3}", b, i, d, dt);
    Console.WriteLine();
}
```

## 数据类型类层次结构

有趣的是，即使是 .NET Core 的基本数据类型也排列在*类层次结构*中。如果你不熟悉继承的概念，将在第 6 章中了解全部细节。在此之前，只需理解类层次结构顶部的类型提供了一些默认行为，这些行为会授予派生类型。这些核心系统类型之间的关系可以如图 3-2 所示理解。

![图 3-2. 系统类型的类层次结构](img/340876_9_En_3_Fig2_HTML.jpg)

请注意，每种类型最终都派生自 `System.Object`，它定义了一组方法（例如 `ToString()`、`Equals()`、`GetHashCode()`），这些方法在 .NET Core 基类库中的所有类型中通用（这些方法将在第 6 章中详细说明）。

还要注意，许多数值数据类型派生自名为 `System.ValueType` 的类。`ValueType` 的后代会自动分配在栈上，因此具有可预测的生命周期且非常高效。另一方面，继承链中没有 `System.ValueType` 的类型（例如 `System.Type`、`System.String`、`System.Array`、`System.Exception` 和 `System.Delegate`）不会分配在栈上，而是分配在垃圾回收堆上。（你可以在第 4 章中找到关于此区别的更多信息。）

不必过分纠结于 `System.Object` 和 `System.ValueType` 的细节，只需理解由于 C# 关键字（例如 `int`）只是相应系统类型（此处为 `System.Int32`）的简写形式，因此以下语法完全合法，因为 `System.Int32`（C# 的 `int`）最终派生自 `System.Object`，因此可以调用其任何公共成员，如下面的辅助函数所示：

```csharp
static void ObjectFunctionality()
{
    Console.WriteLine("=> System.Object Functionality:");
    // C# 的 int 实际上是 System.Int32 的简写，
    // 它从 System.Object 继承了以下成员。
    Console.WriteLine("12.GetHashCode() = {0}", 12.GetHashCode());
    Console.WriteLine("12.Equals(23) = {0}", 12.Equals(23));
    Console.WriteLine("12.ToString() = {0}", 12.ToString());
    Console.WriteLine("12.GetType() = {0}", 12.GetType());
    Console.WriteLine();
}
```

如果你在 `Main()` 中调用此方法，将看到如下输出：

```
=> System.Object Functionality:
12.GetHashCode() = 12
12.Equals(23) = False
12.ToString() = 12
12.GetType() = System.Int32
```

## 数值数据类型的成员

为了继续探索 C# 的内置数据类型，需要了解 .NET Core 的数值类型支持 `MaxValue` 和 `MinValue` 属性，这些属性提供了关于给定类型可存储范围的信息。除了 `MinValue`/`MaxValue` 属性之外，特定的数值系统类型还可能定义其他有用的成员。例如，`System.Double` 类型允许你获取 epsilon 和无穷大的值（这对于有数学天赋的人来说可能很有用）。为了说明这一点，请考虑以下辅助函数：

```csharp
static void DataTypeFunctionality()
{
    Console.WriteLine("=> 数据类型功能:");
    Console.WriteLine("int 的最大值: {0}", int.MaxValue);
    Console.WriteLine("int 的最小值: {0}", int.MinValue);
    Console.WriteLine("double 的最大值: {0}", double.MaxValue);
    Console.WriteLine("double 的最小值: {0}", double.MinValue);
    Console.WriteLine("double.Epsilon: {0}", double.Epsilon);
    Console.WriteLine("double.PositiveInfinity: {0}",
        double.PositiveInfinity);
    Console.WriteLine("double.NegativeInfinity: {0}",
        double.NegativeInfinity);
    Console.WriteLine();
}
```

当你定义一个整数字面量（例如 `500`）时，运行时默认将其数据类型设为 `int`。同样，浮点数字面量（例如 `55.333`）默认设为 `double`。要将底层数据类型设为 `long`，请使用后缀 `l` 或 `L`（`4L`）。要声明 `float` 变量，请在原始数值后使用后缀 `f` 或 `F`（`5.3F`），并在浮点数后使用后缀 `m` 或 `M` 来声明 `decimal` 类型（`300.5M`）。这在隐式声明变量时变得更加重要，本章稍后会介绍。

## System.Boolean 的成员

接下来，考虑 `System.Boolean` 数据类型。C# 的 `bool` 类型唯一有效的赋值来自集合 {`true | false`}。鉴于此，应该清楚 `System.Boolean` 不支持 `MinValue`/`MaxValue` 属性集，而是支持 `TrueString`/`FalseString`（分别生成字符串 `"True"` 或 `"False"`）。示例如下：

```csharp
Console.WriteLine("bool.FalseString: {0}", bool.FalseString);
Console.WriteLine("bool.TrueString: {0}", bool.TrueString);
```

## System.Char 的成员

C# 的文本数据由 `string` 和 `char` 关键字表示，它们是 `System.String` 和 `System.Char` 的简单简写形式，两者在底层都是 Unicode 编码。你可能已经知道，`string` 表示一组连续的字符（例如 `"Hello"`），而 `char` 可以表示 `string` 中的单个位置（例如 `'H'`）。

`System.Char` 类型除了能够保存单个字符数据外，还提供了大量功能。使用 `System.Char` 的静态方法，你可以确定给定字符是数字、字母、标点符号还是其他类型。请考虑以下方法：

```csharp
static void CharFunctionality()
{
    Console.WriteLine("=> char 类型功能:");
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

如前面的方法所示，`System.Char` 的许多成员有两种调用约定：传入单个字符，或传入一个字符串及一个指定要测试字符位置的数值索引。

## 从字符串数据解析值

.NET Core 数据类型提供了根据文本等效项（例如解析）生成其底层类型变量的能力。当你想要将某些用户输入数据（例如，基于 GUI 的下拉列表框中的选择）转换为数值时，此技术非常有用。请考虑名为 `ParseFromStrings()` 的方法中的以下解析逻辑：

```csharp
static void ParseFromStrings()
{
    Console.WriteLine("=> 数据类型解析:");
    bool b = bool.Parse("True");
    Console.WriteLine("b 的值: {0}", b);
    double d = double.Parse("99.884");
    Console.WriteLine("d 的值: {0}", d);
    int i = int.Parse("8");
    Console.WriteLine("i 的值: {0}", i);
    char c = Char.Parse("w");
    Console.WriteLine("c 的值: {0}", c);
    Console.WriteLine();
}
```

## 使用 TryParse 从字符串数据解析值

前面代码的一个问题是，如果字符串无法干净地转换为正确的数据类型，则会抛出异常。例如，以下代码将在运行时失败：

```csharp
bool b = bool.Parse("Hello");
```

一种解决方案是将每次对 `Parse()` 的调用包装在 `try-catch` 块中（异常处理在第 7 章中详细介绍），但这可能会增加大量代码，或者使用 `TryParse()` 语句。`TryParse()` 语句接受一个 `out` 参数（`out` 修饰符在第 4 章中详细介绍），如果解析成功，则返回 `bool`。创建一个名为 `ParseFromStringWithTryParse()` 的新方法，并添加以下代码：

```csharp
static void ParseFromStringsWithTryParse()
{
    Console.WriteLine("=> 使用 TryParse 进行数据类型解析:");
    if (bool.TryParse("True", out bool b))
    {
        Console.WriteLine("b 的值: {0}", b);
    }
    else
    {
        Console.WriteLine("b 的默认值: {0}", b);
    }
    string value = "Hello";
    if (double.TryParse(value, out double d))
    {
        Console.WriteLine("d 的值: {0}", d);
    }
    else
    {
        Console.WriteLine("无法将输入 ({0}) 转换为 double，变量已被分配默认值 {1}", value,d);
    }
    Console.WriteLine();
}
```

如果你是编程新手，不了解 `if-else` 语句的工作原理，本章稍后会详细介绍。从前面的示例中需要注意的重要一点是，如果字符串可以转换为请求的数据类型，则 `TryParse()` 方法返回 `true`，并将解析后的值分配给传入该方法的变量。如果无法解析该值，则变量被分配其默认值，并且 `TryParse()` 方法返回 `false`。

## System.DateTime 和 System.TimeSpan

`System` 命名空间定义了一些有用的数据类型，这些类型没有对应的 C# 关键字，例如 `DateTime` 和 `TimeSpan` 结构。（我将把对 `System.Guid` 和 `System.Void` 的研究留给感兴趣的读者，如图 3-2 所示，但请注意，`System` 命名空间中的这两种数据类型在大多数应用程序中很少有用。）

`DateTime` 类型包含表示特定日期（月、日、年）和时间值的数据，两者都可以使用提供的成员以各种方式格式化。`TimeSpan` 结构允许你使用各种成员轻松定义和转换时间单位。

```csharp
static void UseDatesAndTimes()
{
    Console.WriteLine("=> 日期和时间:");
    // 此构造函数接受 (年, 月, 日)。
    DateTime dt = new DateTime(2015, 10, 17);
    // 这是该月的第几天？
    Console.WriteLine("{0} 的这一天是 {1}", dt.Date, dt.DayOfWeek);
    // 月份现在变为十二月。
    dt = dt.AddMonths(2);
    Console.WriteLine("夏令时: {0}", dt.IsDaylightSavingTime());
    // 此构造函数接受 (小时, 分钟, 秒)。
    TimeSpan ts = new TimeSpan(4, 30, 0);
    Console.WriteLine(ts);
    // 从当前 TimeSpan 中减去 15 分钟并
    // 打印结果。
    Console.WriteLine(ts.Subtract(new TimeSpan(0, 15, 0)));
}
```

## `System.Numerics` 命名空间

`System.Numerics` 命名空间定义了一个名为 `BigInteger` 的结构体。顾名思义，当你需要表示*巨大*的数值，且该数值不受固定上限或下限约束时，可以使用 `BigInteger` 数据类型。

**注意**

`System.Numerics` 命名空间还定义了第二个名为 `Complex` 的结构体，它允许你对数学上的复数数据进行建模（例如，虚数单位、实数数据、双曲正切）。如果你感兴趣，请查阅 .NET Core 文档。

虽然你的许多 .NET Core 应用程序可能永远不需要使用 `BigInteger` 结构体，但如果你确实需要定义一个巨大的数值，第一步是在文件中添加以下 `using` 指令：

```csharp
// BigInteger 在此处！
using System.Numerics;
```

此时，你可以使用 `new` 运算符创建一个 `BigInteger` 变量。在构造函数中，你可以指定一个数值，包括浮点数。然而，C# 会隐式地将非浮点数类型化为 `int`，将浮点数类型化为 `double`。那么，如何在不让用于原始数值的默认数据类型溢出的情况下，将 `BigInteger` 设置为一个巨大的值呢？

最简单的方法是将巨大的数值设置为文本字面量，然后通过静态的 `Parse()` 方法将其转换为 `BigInteger` 变量。如果需要，你也可以直接将一个字节数组传递给 `BigInteger` 类的构造函数。

`注意`

为 `BigInteger` 变量赋值后，你无法更改它，因为该数据是不可变的。但是，`BigInteger` 类定义了许多成员，这些成员会根据你的数据修改返回新的 `BigInteger` 对象（例如，以下代码示例中使用的静态 `Multiply()` 方法）。

无论如何，在定义了一个 `BigInteger` 变量之后，你会发现该类定义了与其他 C# 内置数据类型（例如 `float`、`int`）相似的成员。此外，`BigInteger` 类还定义了几个静态成员，允许你对 `BigInteger` 变量应用基本的数学表达式（例如加法和乘法）。以下是使用 `BigInteger` 类的示例：

```
static void UseBigInteger()
{
Console.WriteLine("=> 使用 BigInteger:");
BigInteger biggy =
BigInteger.Parse("9999999999999999999999999999999999999999999999");
Console.WriteLine("biggy 的值是 {0}", biggy);
Console.WriteLine("biggy 是偶数吗？: {0}", biggy.IsEven);
Console.WriteLine("biggy 是 2 的幂吗？: {0}", biggy.IsPowerOfTwo);
BigInteger reallyBig = BigInteger.Multiply(biggy,
BigInteger.Parse("8888888888888888888888888888888888888888888"));
Console.WriteLine("reallyBig 的值是 {0}", reallyBig);
}
```

同样重要的是要注意，`BigInteger` 数据类型可以响应 C# 的内置数学运算符，例如 `+`、`-` 和 `*`。因此，与其调用 `BigInteger.Multiply()` 来相乘两个巨大的数字，你可以编写以下代码：

```
BigInteger reallyBig2 = biggy * reallyBig;
```

至此，我希望你明白，表示基本数据类型的 C# 关键字在 .NET Core 基类库中都有对应的类型，每个类型都公开了固定的功能。虽然我没有详细介绍这些数据类型的每个成员，但你已经具备了根据需要深入探究细节的良好基础。请务必查阅 .NET Core 文档，以获取有关各种 .NET 数据类型的完整详细信息——你可能会对其内置功能的丰富程度感到惊讶。

### 数字分隔符（C# 7.0 新特性）

有时，当给数值变量分配大数字时，数字位数之多可能让人难以一目了然。C# 7.0 引入了下划线 (`_`) 作为数字分隔符（用于 `integer`、`long`、`decimal`、`double` 数据或十六进制类型）。C# 7.2 允许十六进制值（以及接下来要介绍的新二进制字面量）以下划线开头（在声明符之后）。以下是使用新数字分隔符的示例：

```
static void DigitSeparators()
{
Console.WriteLine("=> 使用数字分隔符:");
Console.Write("整数:");
Console.WriteLine(123_456);
Console.Write("长整数:");
Console.WriteLine(123_456_789L);
Console.Write("浮点数:");
Console.WriteLine(123_456.1234F);
Console.Write("双精度浮点数:");
Console.WriteLine(123_456.12);
Console.Write("十进制数:");
Console.WriteLine(123_456.12M);
// 在 7.2 中更新，十六进制可以以 _ 开头
Console.Write("十六进制:");
Console.WriteLine(0x_00_00_FF);
}
```

### 二进制字面量（C# 7.0/7.2 新特性）

C# 7.0 为二进制值引入了一种新的字面量，例如，用于创建位掩码。新的数字分隔符适用于二进制字面量，并且 C# 7.2 允许二进制和十六进制数字以下划线开头。现在，二进制数字可以按你期望的方式编写。示例如下：

```
0b_0001_0000
```

以下是一个展示如何将新字面量与数字分隔符结合使用的方法：

```
private static void BinaryLiterals()
{
// 在 7.2 中更新，二进制可以以 _ 开头
Console.WriteLine("=> 使用二进制字面量:");
Console.WriteLine("十六: {0}",0b_0001_0000);
Console.WriteLine("三十二: {0}",0b_0010_0000);
Console.WriteLine("六十四: {0}",0b_0100_0000);
}
```

## 使用字符串数据

`System.String` 提供了许多你期望从这样一个工具类中获得的方法，包括返回字符数据长度的方法、在当前字符串中查找子字符串的方法，以及大小写转换的方法。表 3-5 列出了一些（但绝非全部）有趣的成员。

**表 3-5.** `System.String` 的精选成员

| 字符串成员 | 含义 |
| --- | --- |
| `Length` | 此属性返回当前字符串的长度。 |
| `Compare()` | 此静态方法比较两个字符串。 |
| `Contains()` | 此方法确定一个字符串是否包含特定的子字符串。 |
| `Equals()` | 此方法测试两个字符串对象是否包含相同的字符数据。 |
| `Format()` | 此静态方法使用其他基元（例如，数值数据、其他字符串）以及本章前面介绍的 `{0}` 表示法来格式化字符串。 |
| `Insert()` | 此方法将一个字符串插入到给定的字符串中。 |
| `PadLeft()` / `PadRight()` | 这些方法用于用某些字符填充字符串。 |
| `Remove()` / `Replace()` | 这些方法用于获取经过修改（字符被移除或替换）的字符串副本。 |
| `Split()` | 此方法返回一个 `String` 数组，其中包含此实例中由指定的 `char` 数组或 `string` 数组的元素分隔的子字符串。 |
| `Trim()` | 此方法从当前字符串的开头和结尾移除所有出现的指定字符集。 |
| `ToUpper()` / `ToLower()` | 这些方法分别创建当前字符串的大写或小写格式副本。 |

### 基本字符串操作

使用 `System.String` 的成员与预期一致。只需声明一个 `string` 变量，并通过点运算符使用其提供的功能。请注意，`System.String` 的少数成员是静态成员，因此需要在类（而非对象）级别调用。假设你已创建一个名为 `FunWithStrings` 的控制台应用程序项目。编写以下方法，该方法应在 `Main()` 中调用：

```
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
Console.WriteLine("替换后的 firstName：{0}", firstName.Replace("dy", ""));
Console.WriteLine();
}
```

# 字符串操作概述

这里无需赘述，因为该方法只是在本地 `string` 变量上调用了各种成员（如 `ToUpper()` 和 `Contains()`），以生成不同的格式和转换。以下是初始输出：

```
***** 字符串乐趣 *****
=> 基本字符串功能：
firstName 的值：Freddy
firstName 有 6 个字符。
firstName 大写：FREDDY
firstName 小写：freddy
firstName 是否包含字母 y？：True
替换后的 firstName：Fred
```

虽然这个输出看起来并不令人惊讶，但通过调用 `Replace()` 方法看到的输出有点误导性。实际上，`firstName` 变量根本没有改变；相反，你收到的是一个经过修改格式的新 `string`。稍后你将重新审视字符串的不可变性。

## 字符串拼接

`String` 变量可以通过 C# 的 `+`（以及 `+=`）运算符连接起来，构建更大的 `string`。你可能知道，这种技术正式名称为字符串拼接。考虑以下新的辅助函数：

```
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

你可能感兴趣的是，C# 编译器会将 `+` 符号处理为对静态 `String.Concat()` 方法的调用。因此，可以直接调用 `String.Concat()` 来执行字符串拼接（尽管这样做实际上并没有带来任何好处——事实上，你还多敲了几个键！）。

```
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

## 转义字符

与其他基于 C 的语言一样，C# 字符串字面量可以包含各种转义字符，这些字符限定了字符数据应如何打印到输出流。每个转义字符以反斜杠开头，后跟一个特定标记。如果你对转义字符的含义有些生疏，表 3-6 列出了更常见的选项。

**表 3-6.** 字符串字面量转义字符

| 字符 | 含义 |
| --- | --- |
| `\'` | 在字符串字面量中插入单引号。 |
| `\"` | 在字符串字面量中插入双引号。 |
| `\\` | 在字符串字面量中插入反斜杠。这在定义文件或网络路径时非常有用。 |
| `\a` | 触发系统警报（蜂鸣声）。对于控制台程序，这可以给用户一个音频提示。 |
| `\n` | 插入新行（在 Windows 平台上）。 |
| `\r` | 插入回车符。 |
| `\t` | 在字符串字面量中插入水平制表符。 |

例如，要打印一个单词之间包含制表符的字符串，可以使用 `\t` 转义字符。或者，假设你想创建一个包含引号的字符串字面量，另一个定义目录路径，以及最后一个在打印字符数据后插入三个空行的字符串字面量。要在没有编译器错误的情况下做到这一点，你需要使用 `\"`、`\\` 和 `\n` 转义字符。另外，为了惹恼你周围 10 英尺内的任何人，请注意我在每个字符串字面量中都嵌入了一个警报（以触发蜂鸣声）。考虑以下代码：

```
static void EscapeChars()
{
Console.WriteLine("=> 转义字符：\a");
string strWithTabs = "Model\tColor\tSpeed\tPet Name\a ";
Console.WriteLine(strWithTabs);
Console.WriteLine("Everyone loves \"Hello World\"\a ");
Console.WriteLine("C:\\MyApp\\bin\\Debug\a ");
// 总共添加 4 个空行（然后再次蜂鸣！）。
Console.WriteLine("All finished.\n\n\n\a ");
Console.WriteLine();
}
```

## 字符串插值

本章中介绍的花括号语法（`{0}`、`{1}` 等）自 .NET 平台 1.0 版本以来就已存在。从 C# 6 版本开始，C# 程序员可以使用另一种语法来构建包含变量占位符的字符串字面量。这正式称为字符串插值。虽然操作的输出与传统字符串格式化语法相同，但这种新方法允许你直接嵌入变量本身，而不是将它们作为逗号分隔的列表附加在后面。

考虑 `Program` 类的以下附加方法（`StringInterpolation()`），它使用每种方法构建一个 `string` 变量：

```
static void StringInterpolation()
{
// 我们将插入到较大字符串中的一些局部变量
int age = 4;
string name = "Soren";
// 使用花括号语法。
string greeting = string.Format("Hello {0} you are {1} years old.", name, age);
// 使用字符串插值
string greeting2 = $"Hello {name} you are {age} years old.";
}
```

在 `greeting2` 变量中，请注意你正在构建的字符串以美元符号（`$`）前缀开头。接下来，请注意花括号仍然用于标记变量占位符；然而，你不再使用数字标签，而是能够将变量直接放入作用域中。假设的优势在于，这种新的格式化语法在按线性（从左到右）阅读时更容易理解，因为你无需“跳到最后”来查看要在运行时插入的值列表。

这种新语法还有另一个有趣的方面：字符串插值中使用的花括号是一个有效的作用域。因此，你可以对变量使用点操作来改变它们的状态。考虑对每个组装的 `string` 变量进行更新。

```
string greeting = string.Format("Hello {0} you are {1} years old.", name.ToUpper(), age);
string greeting2 = $"Hello {name.ToUpper()} you are {age} years old.";
```

在这里，我通过调用 `ToUpper()` 将名称大写。请注意，在字符串插值方法中，调用此方法时*不*需要添加分号终止符。因此，你不能将花括号作用域用作包含多行可执行代码的完整方法作用域。相反，你可以使用点运算符在对象上调用单个成员，以及定义一个简单的通用表达式，例如 `{age += 1}`。

同样值得注意的是，你仍然可以在这种新语法的字符串字面量中使用转义字符。因此，如果你想插入一个制表符，可以像这样添加 `\t` 标记：

```
string greeting = string.Format("\tHello {0} you are {1} years old.", name.ToUpper(), age);
string greeting2 = $"\tHello {name.ToUpper()} you are {age} years old.";
```

## 定义逐字字符串（C# 8 更新）

当你在字符串字面量前加上 `@` 符号时，就创建了所谓的逐字字符串。使用逐字字符串，你可以禁用字面量中转义字符的处理，并按原样打印出 `string`。这在处理表示目录和网络路径的 `string` 时最为有用。因此，无需使用 `\\` 转义字符，你可以直接编写如下代码：

```
// 以下字符串将按原样打印，
// 因此所有转义字符都会显示出来。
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

使用逐字字符串，你还可以通过重复 `"` 标记来直接在字面量字符串中插入双引号。

```
Console.WriteLine(@"Cerebus 说 ""Darrr! Pret-ty sun-sets""");
```

通过同时指定插值运算符（`&`）和逐字运算符（`@`），逐字字符串也可以是内插字符串。

```
string interp = "插值";
string myLongString2 = &@"这是一个非常
非常
长的字符串，包含 {interp}";
```

C# 8 中的新特性是，顺序无关紧要。使用 `&@` 或 `@&` 都可以。

### 字符串与相等性

正如将在第 4 章中详细解释的那样，`引用类型`是分配在垃圾回收托管堆上的对象。默认情况下，当你对引用类型执行相等性测试时（通过 C# 的 `==` 和 `!=` 运算符），如果引用指向内存中的同一个对象，则会返回 `true`。然而，尽管 `string` 数据类型确实是一种引用类型，但相等性运算符已被重新定义，用于比较 `string` 对象的`值`，而不是它们所引用的内存中的对象。

```csharp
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
    Console.WriteLine("Yo.Equals(s2): {0}", "Yo!".Equals(s2));
    Console.WriteLine();
}
```

默认情况下，C# 的相等性运算符对 `string` 对象执行区分大小写、不区分区域、逐字符的相等性测试。因此，`"Hello!"` 不等于 `"HELLO!"`，后者也不同于 `"hello!"`。另外，请记住 `string` 和 `System.String` 之间的联系，注意你可以使用 `String` 的 `Equals()` 方法以及内置的相等性运算符来测试相等性。最后，鉴于每个字符串字面量（例如 `"Yo"`）都是一个有效的 `System.String` 实例，你可以从固定的字符序列中访问以字符串为中心的功能。

#### 修改字符串比较行为

如前所述，字符串相等性运算符（`Compare()`、`Equals()` 和 `==`）以及 `IndexOf()` 函数默认是区分大小写且不区分区域设置的。如果你的程序不关心大小写，这可能会导致问题。解决这个问题的一种方法是将所有内容转换为大写或小写，然后进行比较，如下所示：

```csharp
if (firstString.ToUpper() == secondString.ToUpper())
{
    // 执行某些操作
}
```

这会创建每个字符串的副本，其中所有字母都是小写。在大多数情况下这可能不是问题，但对于非常大的字符串，可能会影响性能。即使不是性能问题，每次都要这样写也有点麻烦。而且如果你忘记调用 `ToUpper()` 呢？这可能会导致程序中难以发现的错误。

更好的做法是使用前面列出的方法的重载，这些重载接受 `StringComparison` 枚举的值，以精确控制比较的方式。表 3-7 描述了 `StringComparison` 的值。

**表 3-7. `StringComparison` 枚举的值**

| C# 相等性/关系运算符 | 含义 |
| --- | --- |
| `CurrentCulture` | 使用区分区域设置的排序规则和当前区域设置比较字符串 |
| `CurrentCultureIgnoreCase` | 使用区分区域设置的排序规则和当前区域设置比较字符串，并忽略所比较字符串的大小写 |
| `InvariantCulture` | 使用区分区域设置的排序规则和固定区域设置比较字符串 |
| `InvariantCultureIgnoreCase` | 使用区分区域设置的排序规则和固定区域设置比较字符串，并忽略所比较字符串的大小写 |
| `Ordinal` | 使用序号（二进制）排序规则比较字符串 |
| `OrdinalIgnoreCare` | 使用序号（二进制）排序规则比较字符串，并忽略所比较字符串的大小写 |

要查看使用 `StringComparison` 选项的效果，请创建一个名为 `StringEqualitySpecifyingCompareRules()` 的新方法，并添加以下代码：

```csharp
static void StringEqualitySpecifyingCompareRules()
{
    Console.WriteLine("=> 字符串相等性（不区分大小写）：");
    string s1 = "Hello!";
    string s2 = "HELLO!";
    Console.WriteLine("s1 = {0}", s1);
    Console.WriteLine("s2 = {0}", s2);
    Console.WriteLine();
    // 检查更改默认比较规则的结果。
    Console.WriteLine("默认规则：s1={0},s2={1}s1.Equals(s2): {2}", s1, s2, s1.Equals(s2));
    Console.WriteLine("忽略大小写：s1.Equals(s2, StringComparison.OrdinalIgnoreCase): {0}",
        s1.Equals(s2, StringComparison.OrdinalIgnoreCase));
    Console.WriteLine("忽略大小写，固定区域设置：s1.Equals(s2, StringComparison.InvariantCultureIgnoreCase): {0}",
        s1.Equals(s2, StringComparison.InvariantCultureIgnoreCase));
    Console.WriteLine();
    Console.WriteLine("默认规则：s1={0},s2={1} s1.IndexOf(\"E\"): {2}", s1, s2, s1.IndexOf("E"));
    Console.WriteLine("忽略大小写：s1.IndexOf(\"E\", StringComparison.OrdinalIgnoreCase): {0}", s1.IndexOf("E",
        StringComparison.OrdinalIgnoreCase));
    Console.WriteLine("忽略大小写，固定区域设置：s1.IndexOf(\"E\", StringComparison.InvariantCultureIgnoreCase): {0}",
        s1.IndexOf("E", StringComparison.InvariantCultureIgnoreCase));
    Console.WriteLine();
}
```

虽然这里的示例很简单，并且在大多数区域设置中使用相同的字母，但如果你的应用程序需要考虑不同的区域设置，则必须使用 `StringComparison` 选项。

### 字符串是不可变的

`System.String` 的一个有趣特性是，当你为 `string` 对象赋予初始值后，其字符数据就`无法被更改`。乍一看，这似乎完全是谎言，因为你总是在将字符串重新赋值为新值，而且 `System.String` 类型定义了许多看似会以某种方式修改字符数据的方法（例如转换为大写或小写）。然而，如果你更仔细地观察幕后发生的事情，你会注意到 `string` 类型的方法实际上是以修改后的格式返回给你一个新的 `string` 对象。

```csharp
static void StringsAreImmutable()
{
    // 设置初始字符串值。
    string s1 = "This is my string.";
    Console.WriteLine("s1 = {0}", s1);
    // 将 s1 转换为大写？
    string upperString = s1.ToUpper();
    Console.WriteLine("upperString = {0}", upperString);
    // 不！s1 的格式保持不变！
    Console.WriteLine("s1 = {0}", s1);
}
```

如果你检查下面相关的输出，可以验证原始的 `string` 对象 (`s1`) 在调用 `ToUpper()` 时并未被转换为大写。相反，你得到的是该字符串的一个`副本`，且格式已被修改。

```
s1 = This is my string.
upperString = THIS IS MY STRING.
s1 = This is my string.
```

当你使用 C# 赋值运算符时，同样的不可变性法则也适用。为了说明这一点，请实现以下 `StringsAreImmutable2()` 方法：

## 字符串的不可变性与 StringBuilder

```csharp
static void StringsAreImmutable2()
{
    string s2 = "My other string";
    s2 = "New string value";
}
```

现在，编译你的应用程序并运行 `ildasm.exe`（参见第 1 章）。以下输出展示了如果你为 `StringsAreImmutable2()` 方法生成 CIL 代码时会发现的内容：

```csharp
.method private hidebysig static void  StringsAreImmutable2() cil managed
{
    // Code size       21 (0x15)
    .maxstack  1
    .locals init (string V_0)
    IL_0000:  nop
    IL_0001:  ldstr      "My other string"
    IL_0006:  stloc.0
    IL_0007:  ldstr      "New string value" /* 70000B3B */
    IL_000c:  stloc.0
    IL_000d:  ldloc.0
    IL_0013:  nop
    IL_0014:  ret
} // end of method Program::StringsAreImmutable2
```

尽管你尚未研究 CIL 的底层细节，但请注意对 `ldstr`（加载字符串）操作码的多次调用。简而言之，CIL 的 `ldstr` 操作码会在托管堆上加载一个新的 `string` 对象。之前包含值 `"My other string"` 的 `string` 对象最终将被垃圾回收。

那么，你究竟应该从这一见解中得出什么结论呢？简而言之，如果使用不当，`string` 类可能会效率低下并导致代码臃肿，尤其是在执行字符串拼接或处理大量文本数据时。如果你需要表示基本的字符数据，例如美国社会安全号码、名字或姓氏，或者应用程序中使用的简单文本片段，`string` 类是完美的选择。

然而，如果你正在构建一个大量使用频繁变化的文本数据的应用程序（例如文字处理程序），那么使用 `string` 对象来表示文字处理数据将是一个糟糕的主意，因为你几乎肯定（而且通常是间接地）会最终创建不必要的字符串数据副本。那么，程序员该怎么办呢？很高兴你问到这个问题。

### System.Text.StringBuilder 类型

鉴于 `string` 类型在随意使用时可能效率低下，.NET Core 基类库提供了 `System.Text` 命名空间。在这个（相对较小的）命名空间中，有一个名为 `StringBuilder` 的类。与 `System.String` 类类似，`StringBuilder` 也定义了允许你替换或格式化片段等方法。当你想在 C# 代码文件中使用此类型时，第一步是确保将以下命名空间导入到你的代码文件中（对于新的 Visual Studio 项目，这应该已经完成）：

```csharp
// StringBuilder 位于此处！
using System.Text;
```

`StringBuilder` 的独特之处在于，当你调用此类型的成员时，你是在直接修改对象的内部字符数据（使其更高效），而不是获取一个格式已被修改的数据副本。当你创建 `StringBuilder` 的实例时，你可以通过众多*构造函数*之一来提供对象的初始启动值。如果你不熟悉构造函数，只需理解构造函数允许你在使用 `new` 关键字时创建一个具有初始状态的对象。请考虑以下 `StringBuilder` 的用法：

```csharp
static void FunWithStringBuilder()
{
    Console.WriteLine("=> 使用 StringBuilder:");
    StringBuilder sb = new StringBuilder("**** Fantastic Games ****");
    sb.Append("\n");
    sb.AppendLine("Half Life");
    sb.AppendLine("Morrowind");
    sb.AppendLine("Deus Ex" + "2");
    sb.AppendLine("System Shock");
    Console.WriteLine(sb.ToString());
    sb.Replace("2", " Invisible War");
    Console.WriteLine(sb.ToString());
    Console.WriteLine("sb 有 {0} 个字符。", sb.Length);
    Console.WriteLine();
}
```

在这里，我构造了一个 `StringBuilder`，并将其初始值设置为 `"**** Fantastic Games ****"`。如你所见，我正在向内部缓冲区追加内容，并且可以随意替换或删除字符。默认情况下，`StringBuilder` 最初只能容纳 16 个或更少的字符（但必要时会自动扩展）；然而，这个默认起始值可以通过额外的构造函数参数来更改。

```csharp
// 创建一个初始大小为 256 的 StringBuilder。
StringBuilder sb = new StringBuilder("**** Fantastic Games ****", 256);
```

如果你追加的字符数超过了指定的限制，`StringBuilder` 对象会将其数据复制到一个新实例中，并将缓冲区按指定的限制大小进行增长。

## 数据类型转换：收缩与拓宽

现在你已经了解了如何使用 C# 内置数据类型，让我们来探讨相关的*数据类型转换*主题。假设你有一个名为 `TypeConversions` 的新控制台应用程序项目，其中定义了以下类：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 有趣的类型转换 *****");
        // 将两个 short 相加并打印结果。
        short numb1 = 9, numb2 = 10;
        Console.WriteLine("{0} + {1} = {2}",
            numb1, numb2, Add(numb1, numb2));
        Console.ReadLine();
    }
    static int Add(int x, int y)
    {
        return x + y;
    }
}
```

请注意，`Add()` 方法期望接收两个 `int` 参数。然而，`Main()` 方法实际上传入的是两个 `short` 变量。虽然这看起来像是数据类型的完全不匹配，但程序却编译并执行无误，返回了预期的结果 19。

编译器将此代码视为语法正确的原因在于不存在数据丢失的可能性。由于 `short` 的最大值（32,767）完全在 `int` 的最大范围（2,147,483,647）之内，编译器会隐式地将每个 `short` *拓宽*为 `int`。正式来说，*拓宽*是指一种不会导致数据丢失的隐式*向上转换*。

**注意**

如果你想了解每种 C# 数据类型允许的拓宽（以及接下来要讨论的收缩）转换，请查阅 .NET Core 文档中的“类型转换表”。

虽然这种隐式拓宽在前面的示例中对你有利，但有时这种“特性”也可能成为编译时错误的根源。例如，假设你为 `numb1` 和 `numb2` 设置了值，使得它们相加后超过了 `short` 的最大值。同时，假设你将 `Add()` 方法的返回值存储在一个新的局部 `short` 变量中，而不是直接将结果打印到控制台。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 有趣的类型转换 *****");
    // 下面这行会报编译错误！
    short numb1 = 30000, numb2 = 30000;
    short answer = Add(numb1, numb2);
    Console.WriteLine("{0} + {1} = {2}",
        numb1, numb2, answer);
    Console.ReadLine();
}
```

在这种情况下，编译器会报告以下错误：

```
无法将类型“int”隐式转换为“short”。存在一个显式转换（是否缺少强制转换？）
```

问题在于，虽然 `Add()` 方法能够返回值为 60,000 的 `int`（因为该值在 `System.Int32` 的范围内），但该值无法存储在 `short` 中，因为它溢出了此数据类型的边界。正式来说，CoreCLR 无法应用*收缩操作*。正如你所猜测的，收缩是拓宽的逻辑对立面，即将一个较大的值存储在一个较小的数据类型变量中。

需要指出的是，所有收缩转换都会导致编译错误，即使你能够推断出收缩转换确实应该成功。例如，以下代码也会导致编译错误：

```csharp
// 又一个编译错误！
static void NarrowingAttempt()
{
    byte myByte = 0;
    int myInt = 200;
    myByte = myInt;
    Console.WriteLine("myByte 的值: {0}", myByte);
}
```

这里，`int` 变量（`myInt`）中包含的值安全地处于 `byte` 的范围内；因此，你可能会认为收缩操作不会导致运行时错误。然而，由于 C# 是一种注重类型安全的语言，你确实会收到一个编译错误。

当你想要告知编译器你愿意处理因收缩操作可能产生的数据丢失时，必须使用 C# 的强制转换运算符 `()` 应用*显式强制转换*。请考虑对 `Program` 类型进行如下更新：

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 有趣的类型转换 *****");
        short numb1 = 30000, numb2 = 30000;
        // 显式地将 int 强制转换为 short（并允许数据丢失）。
        short answer = (short)Add(numb1, numb2);
        Console.WriteLine("{0} + {1} = {2}",
            numb1, numb2, answer);
        NarrowingAttempt();
        Console.ReadLine();
    }
    static int Add(int x, int y)
    {
        return x + y;
    }
    static void NarrowingAttempt()
    {
        byte myByte = 0;
        int myInt = 200;
        // 显式地将 int 强制转换为 byte（无数据丢失）。
        myByte = (byte)myInt;
        Console.WriteLine("myByte 的值: {0}", myByte);
    }
}
```

此时，代码可以编译；然而，加法运算的结果是完全错误的。

```
***** 有趣的类型转换 *****
30000 + 30000 = -5536
myByte 的值: 200
```

正如你刚刚所见，显式强制转换允许你强制编译器应用收缩转换，即使这样做可能导致数据丢失。在 `NarrowingAttempt()` 方法的情况下，这不是问题，因为值 200 可以完美地容纳在 `byte` 的范围内。然而，在 `Main()` 中将两个 `short` 相加的情况下，最终结果是完全不可接受的（30,000 + 30,000 = -5536？）。

如果你正在构建一个绝不允许数据丢失的应用程序，C# 提供了 `checked` 和 `unchecked` 关键字，以确保数据丢失不会在未被察觉的情况下发生。

## `checked` 关键字

首先，我们来学习 `checked` 关键字的作用。假设你在 `Program` 中有一个新方法，它尝试将两个 `byte` 值相加，每个 `byte` 都被赋了一个安全低于最大值（255）的值。如果你将这些类型的值相加（将返回的 `int` 强制转换为 `byte`），你可能会认为结果就是每个成员值的精确总和。

```
static void ProcessBytes()
{
    byte b1 = 100;
    byte b2 = 250;
    byte sum = (byte)Add(b1, b2);
    // sum 应该等于 350。然而，我们发现它的值是 94！
    Console.WriteLine("sum = {0}", sum);
}
```

如果你查看这个应用程序的输出，你可能会惊讶地发现 `sum` 的值是 94（而不是预期的 350）。原因很简单。由于 `System.Byte` 只能保存 0 到 255 之间的值（包括 0 和 255，总共 256 个槽位），`sum` 现在包含了溢出值（350 – 256 = 94）。默认情况下，如果你不采取任何纠正措施，上溢/下溢情况会发生而不会报错。

要在应用程序中处理上溢或下溢情况，你有两个选择。第一种选择是利用你的智慧和编程技能手动处理所有上溢/下溢情况。当然，这种技术的问题在于你只是凡人，即使你尽了最大努力，也可能导致一些被你忽略的错误。

幸运的是，C# 提供了 `checked` 关键字。当你将一条语句（或一个语句块）包裹在 `checked` 关键字的作用域内时，C# 编译器会生成额外的 CIL 指令，用于测试两个数值数据类型相加、相乘、相减或相除时可能发生的溢出情况。

如果发生了溢出，你将收到一个运行时异常：`System.OverflowException`。第 7 章将详细讲解结构化异常处理以及 `try` 和 `catch` 关键字的使用。在不过多纠结于具体细节的情况下，请观察以下更新后的代码：

```
static void ProcessBytes()
{
    byte b1 = 100;
    byte b2 = 250;
    // 这次，告诉编译器添加 CIL 代码，
    // 以便在发生上溢/下溢时抛出异常。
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

请注意，`Add()` 的返回值被包裹在了 `checked` 关键字的作用域内。因为总和大于 `byte` 的最大值，这会触发一个运行时异常。注意通过 `Message` 属性打印出的错误信息。

```
算术运算导致溢出。
```

如果你想强制对一段代码语句进行溢出检查，可以像下面这样定义一个“checked 作用域”：

```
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

无论采用哪种方式，相关代码都会自动被评估是否存在溢出情况，如果发现溢出，则会触发一个溢出异常。

## 设置项目级溢出检查

如果你正在创建一个绝不允许发生静默溢出的应用程序，你可能会发现自己不得不将大量代码行包裹在 `checked` 关键字的作用域内，这很烦人。作为替代方案，C# 编译器支持 `/checked` 标志。启用该标志后，你所有的算术运算都会被评估是否溢出，而无需使用 C# 的 `checked` 关键字。如果发现溢出，你仍然会收到一个运行时异常。

要使用 Visual Studio 启用此标志，请打开项目的属性页，然后在“生成”选项卡上单击“高级”按钮。在出现的对话框中，选中“检查算术上溢/下溢”复选框（见图 3-3）。

![../images/340876_9_En_3_Chapter/340876_9_En_3_Fig3_HTML.jpg](img/340876_9_En_3_Fig3_HTML.jpg)

图 3-3. 启用项目级上溢/下溢数据检查

在创建调试版本时，启用此设置会很有帮助。当所有溢出异常都从代码库中消除后，你可以自由地为后续版本禁用 `/checked` 标志（这可以提高应用程序的运行时性能）。

## `unchecked` 关键字

现在，假设你已经启用了这个项目级设置，如果你有一段代码，其中的数据丢失*是*可以接受的，你该怎么办？鉴于 `/checked` 标志会评估所有算术逻辑，C# 提供了 `unchecked` 关键字，用于在个别情况下禁用溢出异常的抛出。这个关键字的用法与 `checked` 关键字相同，你可以指定单个语句或一个语句块。

```
// 假设 /checked 已启用，
// 此块不会触发
// 运行时异常。
unchecked
{
    byte sum = (byte)(b1 + b2);
    Console.WriteLine("sum = {0} ", sum);
}
```

所以，总结一下 C# 的 `checked` 和 `unchecked` 关键字，请记住 .NET Core 运行时的默认行为是忽略算术上溢/下溢。当你想要有选择地处理离散语句时，请使用 `checked` 关键字。如果你想在整个应用程序中捕获溢出错误，请启用 `/checked` 标志。最后，如果你有一段代码，其中的溢出是可以接受的（因此不应触发运行时异常），则可以使用 `unchecked` 关键字。

## 理解隐式类型局部变量

在本章之前的内容中，定义局部变量时，都需要*显式*指定每个被声明变量的底层数据类型。

```
static void DeclareExplicitVars()
{
    // 显式类型局部变量
    // 声明方式如下：
    // 数据类型 变量名 = 初始值;
    int myInt = 0;
    bool myBool = true;
    string myString = "Time, marches on...";
}
```

# C# 中的隐式类型

尽管许多人（包括笔者在内）认为始终显式指定每个变量的数据类型是一种良好实践，但 C# 语言确实提供了使用 `var` 关键字对局部变量进行隐式类型定义的支持。`var` 关键字可用于替代指定具体数据类型（如 `int`、`bool` 或 `string`）。当这样做时，编译器会根据用于初始化局部数据点的初始值自动推断其底层数据类型。

为了说明隐式类型的作用，创建一个名为 `ImplicitlyTypedLocalVars` 的新控制台应用程序项目。请注意，之前方法中的局部变量现在可以按如下方式声明：

```csharp
static void DeclareImplicitVars()
{
    // 隐式类型局部变量
    // 声明方式如下：
    // var 变量名 = 初始值;
    var myInt = 0;
    var myBool = true;
    var myString = "Time, marches on...";
}
```

## 注意

严格来说，`var` 并非 C# 关键字。允许声明名为 `var` 的变量、参数和字段而不会产生编译时错误。但是，当 `var` 标记用作数据类型时，编译器会将其按上下文视为关键字。

在这种情况下，编译器能够根据初始赋值推断出 `myInt` 实际上是 `System.Int32`，`myBool` 是 `System.Boolean`，而 `myString` 确实是 `System.String` 类型。你可以通过反射打印类型名称来验证这一点。你将在第 17 章中更详细地了解到，反射是在运行时确定类型构成的行为。例如，使用反射，你可以确定隐式类型局部变量的数据类型。用以下代码语句更新你的方法：

```csharp
static void DeclareImplicitVars()
{
    // 隐式类型局部变量。
    var myInt = 0;
    var myBool = true;
    var myString = "Time, marches on...";

    // 打印底层类型。
    Console.WriteLine("myInt is a: {0}", myInt.GetType().Name);
    Console.WriteLine("myBool is a: {0}", myBool.GetType().Name);
    Console.WriteLine("myString is a: {0}", myString.GetType().Name);
}
```

## 注意

请注意，你可以对任何类型使用这种隐式类型，包括数组、泛型类型（见第 10 章）以及你自己的自定义类型。你将在本书中看到隐式类型的其他示例。

如果你从 `Main()` 方法中调用 `DeclareImplicitVars()` 方法，将会看到如下输出：

```
***** Fun with Implicit Typing *****
myInt is a: Int32
myBool is a: Boolean
myString is a: String
```

### 隐式声明数值类型

如前所述，整数默认为 `int`，浮点数默认为 `double`。创建一个名为 `DeclareImplicitNumerics` 的新方法，并添加以下代码来演示数值类型的隐式声明：

```csharp
static void DeclareImplicitNumerics()
{
    // 隐式类型数值变量。
    var myUInt = 0u;
    var myInt = 0;
    var myLong = 0L;
    var myDouble = 0.5;
    var myFloat = 0.5F;
    var myDecimal = 0.5M;

    // 打印底层类型。
    Console.WriteLine("myUInt is a: {0}", myUInt.GetType().Name);
    Console.WriteLine("myInt is a: {0}", myInt.GetType().Name);
    Console.WriteLine("myLong is a: {0}", myLong.GetType().Name);
    Console.WriteLine("myDouble is a: {0}", myDouble.GetType().Name);
    Console.WriteLine("myFloat is a: {0}", myFloat.GetType().Name);
    Console.WriteLine("myDecimal is a: {0}", myDecimal.GetType().Name);
}
```

### 隐式类型变量的限制

使用 `var` 关键字存在各种限制。首先，隐式类型仅适用于方法或属性作用域内的局部变量。使用 `var` 关键字定义自定义类型的返回值、参数或字段数据是非法的。例如，以下类定义将导致各种编译时错误：

```csharp
class ThisWillNeverCompile
{
    // 错误！var 不能用作字段数据！
    private var myInt = 10;

    // 错误！var 不能用作返回值
    // 或参数类型！
    public var MyMethod(var x, var y){}
}
```

此外，使用 `var` 关键字声明的局部变量必须在声明时立即赋予初始值，并且不能将 `null` 作为初始值。最后这个限制是合理的，因为编译器无法仅基于 `null` 推断变量将指向内存中的哪种类型。

```csharp
// 错误！必须赋值！
var myData;

// 错误！必须在声明时立即赋值！
var myInt;
myInt = 0;

// 错误！不能将 null 作为初始值！
var myObj = null;
```

但是，允许在初始赋值后将推断出的局部变量赋值为 `null`（前提是它是一个引用类型）。

```csharp
// 正确，如果 SportsCar 是引用类型！
var myCar = new SportsCar();
myCar = null;
```

此外，允许将隐式类型局部变量的值赋给其他变量，无论这些变量是否是隐式类型的。

```csharp
// 同样正确！
var myInt = 0;
var anotherInt = myInt;
string myString = "Wake up!";
var myData = myString;
```

同时，允许将隐式类型局部变量返回给调用者，前提是方法的返回类型与 `var` 定义的数据点的底层类型相同。

```csharp
static int GetAnInt()
{
    var retVal = 9;
    return retVal;
}
```

### 隐式类型数据是强类型数据

请注意，局部变量的隐式类型会产生强类型数据。因此，使用 `var` 关键字与脚本语言（如 JavaScript 或 Perl）或 COM 的 `Variant` 数据类型所使用的技术不同，后者允许变量在其生命周期内持有不同类型的值（通常称为动态类型）。

## 注意

C# 确实允许使用一个名为——你猜对了——`dynamic` 的关键字进行动态类型。你将在第 18 章中了解语言的这一方面。

相反，类型推断保持了 C# 语言的强类型特性，并且仅在编译时影响变量的声明。之后，该数据点将被视为已使用该类型声明；将不同类型的值赋给该变量将导致编译时错误。

```csharp
static void ImplicitTypingIsStrongTyping()
{
    // 编译器知道 "s" 是 System.String 类型。
    var s = "This variable can only hold string data!";
    s = "This is fine...";

    // 可以调用底层类型的任何成员。
    string upper = s.ToUpper();

    // 错误！不能将数值数据赋给字符串！
    s = 44;
}
```

#### 隐式类型局部变量的实用性

现在你已经了解了声明隐式类型局部变量的语法，我相信你一定想知道何时使用这种结构。首先，仅仅为了使用 `var` 而用它来声明局部变量，几乎没什么实际价值。这样做可能会让阅读你代码的人感到困惑，因为更难快速确定底层数据类型，从而更难理解变量的整体功能。所以，如果你知道自己需要一个 `int`，就直接声明一个 `int`！

然而，正如你将在第 13 章中看到的，LINQ 技术集使用了查询表达式，这些表达式可以根据查询本身的格式生成动态创建的结果集。在这些情况下，隐式类型非常有用，因为你无需显式定义查询可能返回的类型，在某些情况下这几乎是不可能做到的。先别纠结于下面的 LINQ 示例代码，看看你是否能找出 `subset` 的底层数据类型：

# LINQ查询与隐式类型

```csharp
static void LinqQueryOverInts()
{
    int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };
    // LINQ 查询！
    var subset = from i in numbers where i < 10 select i;
    Console.Write("Values in subset: ");
    foreach (var i in subset)
    {
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    // 嗯...subset 是什么类型？
    Console.WriteLine("subset is a: {0}", subset.GetType().Name);
    Console.WriteLine("subset is defined in: {0}", subset.GetType().Namespace);
}
```

你可能会认为`subset`的数据类型是一个整数数组。看起来确实如此，但实际上，它是一个底层的 LINQ 数据类型，除非你长期使用 LINQ，或者用`ildasm.exe`打开编译后的镜像，否则你根本不会知道。好消息是，当你使用 LINQ 时，你很少（甚至从不）关心查询返回值的底层类型；你只需将该值赋给一个隐式类型的局部变量即可。

事实上，可以说你*唯一*需要使用`var`关键字的时候，就是定义从 LINQ 查询返回的数据时。记住，如果你知道自己需要一个`int`，就直接声明一个`int`！大多数开发者认为，在生产代码中过度使用隐式类型（通过`var`关键字）是一种不良风格。

## C# 迭代结构

所有编程语言都提供了重复执行代码块直到满足终止条件的方法。无论你过去使用过哪种语言，我猜 C# 的迭代语句应该不会让你感到太陌生，也几乎不需要过多解释。C# 提供了以下四种迭代结构：

* `for` 循环

* `foreach/in` 循环

* `while` 循环

* `do/while` 循环

接下来，我们使用一个名为`IterationsAndDecisions`的新控制台应用程序项目，快速逐一检查每种循环结构。

**注意：** 我会让本章的这一部分保持简短扼要，因为我假设你在当前使用的编程语言中已经有过使用类似关键字（`if`、`for`、`switch`等）的经验。如果你需要更多信息，请在 C# 文档中查找“迭代语句（C# 参考）”、“跳转语句（C# 参考）”和“选择语句（C# 参考）”这些主题。

### `for` 循环

当你需要固定次数地迭代一个代码块时，`for` 语句提供了很大的灵活性。本质上，你可以指定代码块重复的次数以及终止条件。无需赘述，这里给出一个语法示例：

```csharp
// 一个基本的 for 循环。
static void ForLoopExample()
{
    // 注意！"i" 仅在 for 循环的作用域内可见。
    for(int i = 0; i < 4; i++)
    {
        Console.WriteLine("Number is: {0} ", i);
    }
    // 此处 "i" 不可见。
}
```

在构建 C# `for` 语句时，你在 C、C++ 和 Java 中使用的所有技巧仍然适用。你可以创建复杂的终止条件、构建无限循环、反向循环（通过`--`运算符），以及使用`goto`、`continue`和`break`这些跳转关键字。

### `foreach` 循环

C# 的`foreach`关键字允许你遍历容器中的所有项，而无需测试上限。然而，与`for`循环不同，`foreach`循环只能以线性（n+1）方式遍历容器（因此，你不能反向遍历容器、跳过每隔一个元素等）。

但是，当你只需要逐项遍历集合时，`foreach`循环是完美的选择。以下是使用`foreach`的两个示例——一个用于遍历字符串数组，另一个用于遍历整数数组。注意，`in`关键字前面的数据类型代表容器中数据的类型。

```csharp
// 使用 foreach 迭代数组项。
static void ForEachLoopExample()
{
    string[] carTypes = {"Ford", "BMW", "Yugo", "Honda" };
    foreach (string c in carTypes)
    {
        Console.WriteLine(c);
    }
    int[] myInts = { 10, 20, 30, 40 };
    foreach (int i in myInts)
    {
        Console.WriteLine(i);
    }
}
```

`in`关键字后面的项可以是一个简单的数组（如这里所示），或者更具体地说，可以是任何实现了`IEnumerable`接口的类。正如你将在第 10 章中看到的，.NET Core 基类库提供了许多集合，这些集合包含了常见抽象数据类型（ADT）的实现。这些集合中的任何一个（例如泛型`List<T>`）都可以在`foreach`循环中使用。

### 在 `foreach` 结构中使用隐式类型

在`foreach`循环结构中使用隐式类型也是可行的。正如你所料，编译器会正确地推断出正确的“类型类型”。回想一下本章前面展示的 LINQ 示例方法。既然你不知道`subset`变量的确切底层数据类型，你可以使用隐式类型来遍历结果集。确保在文件顶部添加以下 using 语句：

```csharp
using System.Linq;
static void LinqQueryOverInts()
{
    int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };
    // LINQ 查询！
    var subset = from i in numbers where i < 10 select i;
    Console.Write("Values in subset: ");
    foreach (var i in subset)
    {
        Console.Write("{0} ", i);
    }
}
```

### `while` 和 `do/while` 循环结构

当你希望执行一组语句直到达到某个终止条件时，`while`循环结构非常有用。在`while`循环的作用域内，你需要确保这个终止事件确实会发生；否则，你将陷入无限循环。在下面的示例中，消息`"In while loop"`会持续打印，直到用户在命令提示符下输入`yes`终止循环：

```csharp
static void WhileLoopExample()
{
    string userIsDone = "";
    // 对字符串的小写副本进行测试。
    while(userIsDone.ToLower() != "yes")
    {
        Console.WriteLine("In while loop");
        Console.Write("Are you done? [yes] [no]: ");
        userIsDone = Console.ReadLine();
    }
}
```

与`while`循环密切相关的是`do/while`语句。和简单的`while`循环一样，`do/while`用于需要执行某个不确定次数的操作时。区别在于，`do/while`循环保证至少执行一次相应的代码块。相比之下，如果终止条件从一开始就为假，简单的`while`循环可能永远不会执行。

```csharp
static void DoWhileLoopExample()
{
    string userIsDone = "";
    do
    {
        Console.WriteLine("In do/while loop");
        Console.Write("Are you done? [yes] [no]: ");
        userIsDone = Console.ReadLine();
    }while(userIsDone.ToLower() != "yes"); // 注意分号！
}
```

## 关于作用域的快速讨论

与所有基于 C 的语言（C#、Java 等）一样，*作用域*是通过花括号创建的。到目前为止，你在许多示例中都已经看到过这一点，包括命名空间、类和方法。迭代和决策结构也在作用域内运行，如下例所示：

```csharp
for(int i = 0; i < 4; i++)
{
    Console.WriteLine("Number is: {0} ", i);
}
```

对于这些结构（无论是在上一节还是下一节中），允许不使用花括号。换句话说，以下代码与前面的示例*完全*相同：

```csharp
for(int i = 0; i < 4; i++)
    Console.WriteLine("Number is: {0} ", i);
```

虽然这是允许的，但通常不是一个好主意。问题不在于单行语句，而在于从一行扩展到多行的语句。如果没有花括号，在扩展迭代/决策结构内的代码时可能会出错。例如，以下两个示例**并不**相同：

```
for(int i = 0; i < 4; i++)
{
Console.WriteLine("Number is: {0} ", i);
Console.WriteLine("Number plus 1 is: {0} ", i+1)
}
for(int i = 0; i < 4; i++)
Console.WriteLine("Number is: {0} ", i);
Console.WriteLine("Number plus 1 is: {0} ", i+1)
```

如果你运气好（就像这个例子一样），额外的代码行会产生编译错误，因为变量 `i` 仅在 `for` 循环的作用域内定义。如果运气不好，你执行的代码不会被标记为编译器错误，但却是逻辑错误，这种错误更难发现和调试。

## 决策结构与关系/相等运算符

现在你已经可以迭代一组语句了，下一个相关的概念是如何控制程序执行的流程。C# 定义了两种简单的结构，用于根据各种条件来改变程序的流程：

*   `if/else` 语句

*   `switch` 语句

注意

C# 7 通过一种称为*模式匹配*的技术扩展了 `is` 表达式和 `switch` 语句。此处展示这些扩展如何影响 `if/else` 和 `switch` 语句的基础知识，以保持完整性。在阅读第 6 章（该章涵盖了基类/派生类规则、类型转换和标准 `is` 运算符）之后，这些扩展将更有意义。

### if/else 语句

首先是 `if/else` 语句。与 C 和 C++ 不同，C# 中的 `if/else` 语句仅对布尔表达式进行操作，而不是对诸如 `–1` 或 `0` 之类的临时值进行操作。

### 相等和关系运算符

C# `if/else` 语句通常涉及使用表 3-8 中所示的 C# 运算符来获取字面布尔值。

表 3-8. C# 关系运算符和相等运算符

| C# 相等/关系运算符 | 示例用法 | 含义 |
| --- | --- | --- |
| `==` | `if(age == 30)` | 仅当每个表达式相同时返回 `true` |
| `!=` | `if("Foo" != myStr)` | 仅当每个表达式不同时返回 `true` |
| `<` | `if(bonus < 2000)` | 如果表达式 A (`bonus`) 小于表达式 B (`2000`)，则返回 `true` |
| `>` | `if(bonus > 2000)` | 如果表达式 A (`bonus`) 大于表达式 B (`2000`)，则返回 `true` |
| `<=` | `if(bonus <= 2000)` | 如果表达式 A (`bonus`) 小于或等于表达式 B (`2000`)，则返回 `true` |
| `>=` | `if(bonus >= 2000)` | 如果表达式 A (`bonus`) 大于或等于表达式 B (`2000`)，则返回 `true` |

再次提醒，C 和 C++ 程序员需要注意，测试条件值是否不等于零的老技巧在 C# 中行不通。假设你想检查正在处理的 `string` 长度是否大于零个字符。你可能会倾向于这样写：

```
static void IfElseExample()
{
// 这是非法的，因为 Length 返回的是 int，而不是 bool。
string stringData = "My textual data";
if(stringData.Length)
{
Console.WriteLine("string is greater than 0 characters");
}
else
{
Console.WriteLine("string is not greater than 0 characters");
}
Console.WriteLine();
}
```

如果你想使用 `String.Length` 属性来确定真或假，你需要修改你的条件表达式，使其解析为布尔值。

```
// 合法，因为这会解析为 true 或 false。
If (stringData.Length > 0)
{
Console.WriteLine("string is greater than 0 characters");
}
```

### 带模式匹配的 if/else（C# 7.0 新特性）

C# 7.0 的新特性是，`if/else` 语句中允许使用*模式匹配*。模式匹配允许代码检查对象的特定特征和属性，并根据这些属性和特征的（不）存在性做出决策。如果你是面向对象编程的新手，请不要担心；后面的章节会详细解释前面的句子。现在只需知道，你可以使用 `is` 关键字检查对象的类型，如果模式匹配，则将该对象赋值给一个变量，然后使用该变量。

`IfElsePatternMatching` 方法检查两个对象变量，判断它们是 `string` 还是 `int`，然后将结果打印到控制台：

```
static void IfElsePatternMatching()
{
Console.WriteLine("===If Else Pattern Matching ===/n");
object testItem1 = 123;
object testItem2 = "Hello";
if (testItem1 is string myStringValue1)
{
Console.WriteLine(&"{myStringValue1} is a string");
}
if (testItem1 is int myValue1)
{
Console.WriteLine(&"{myValue1} is an int");
}
if (testItem2 is string myStringValue2)
{
Console.WriteLine(&"{myStringValue2} is a string");
}
if (testItem2 is int myValue2)
{
Console.WriteLine(&"{myValue2} is an int");
}
Console.WriteLine();
}
```

### 条件运算符（更新于 7.2 版本）

条件运算符（`?:`），也称为三元条件运算符，是编写简单 `if-else` 语句的一种简写方式。其语法如下：

```
condition ? first_expression : second_expression;
```

其中 `condition` 是条件测试（即 `if-else` 语句中的 `if` 部分）。如果测试通过，则执行问号（`?`）后面的代码。如果测试结果不为 true，则执行冒号（`:`）后面的代码（即 `if-else` 语句中的 `else` 部分）。之前的代码示例可以使用条件运算符改写如下：

```
private static void ExecuteIfElseUsingConditionalOperator()
{
string stringData = "My textual data";
Console.WriteLine(stringData.Length > 0
? "string is greater than 0 characters"
: "string is not greater than 0 characters");
Console.WriteLine();
}
```

条件运算符存在一些限制。首先，`first_expression` 和 `second_expression` 的类型必须相同。其次，条件运算符只能用于赋值语句中。以下代码会导致编译器错误：“Only assignment, call, increment, decrement, and new object expressions can be used as a statement”：

```
stringData.Length > 0
? Console.WriteLine("string is greater than 0 characters")
: Console.WriteLine("string is not greater than 0 characters");
```

C# 7.2 新增功能：条件运算符可用于返回对条件结果的引用。请看以下示例，该示例通过 `ref` 使用了两种形式的条件运算符：
```

# 条件引用与选择语句

## 条件引用

```csharp
private static void ConditionalRefExample()
{
    var smallArray = new int[] { 1, 2, 3, 4, 5 };
    var largeArray = new int[] { 10, 20, 30, 40, 50 };
    int index = 7;
    ref int refValue = ref ((index < 5)
        ? ref smallArray[index]
        : ref largeArray[index - 5]);
    refValue = 0;
    index = 2;
    ((index < 5)
        ? ref smallArray[index]
        : ref largeArray[index - 5]) = 100;
    Console.WriteLine(string.Join(" ", smallArray));
    Console.WriteLine(string.Join(" ", largeArray));
}
```

如果你不熟悉 `ref` 关键字，目前不必过于担心，下一章将深入介绍。简而言之，第一个示例返回一个指向条件所检查的数组位置的`引用`，并将 `refValue` 变量赋值为该引用。可以将引用概念性地理解为指向数组位置的指针，而不是数组位置的实际值。这样，通过更改赋给变量的值，可以直接修改该位置的数组值。将 `refValue` 变量赋值为 0 的结果是，第二个数组的值变为 10, 20, **0**, 40, 50。

第二个示例将第一个数组的第二个值更新为 100，结果为 1, 2, **100**, 4, 5。

## 逻辑运算符

`if` 语句也可以由复杂表达式构成，并且可以包含 `else` 语句来执行更复杂的测试。其语法与 C（及 C++）和 Java 相同。为了构建复杂表达式，C# 提供了一组常见的逻辑运算符，如表 3-9 所示。

**表 3-9.** C# 逻辑运算符

| 运算符 | 示例 | 含义 |
| --- | --- | --- |
| `&&` | `if(age == 30 && name == "Fred")` | 与运算符。所有表达式均为 true 时返回 `true` |
| `\|\|` | `if(age == 30 \|\| name == "Fred")` | 或运算符。至少一个表达式为 true 时返回 `true` |
| `!` | `if(!myBool)` | 非运算符。表达式为 false 时返回 `true`，为 true 时返回 `false` |

**注意**
`&&` 和 `||` 运算符在必要时都会“短路”。这意味着一旦复杂表达式被确定为 false，将不再检查剩余的子表达式。如果你需要无论结果如何都测试所有表达式，可以使用对应的 `&` 和 `|` 运算符。

## switch 语句

C# 提供的另一种简单选择结构是 `switch` 语句。与其他基于 C 的语言一样，`switch` 语句允许你根据一组预定义的选择来处理程序流程。例如，以下 `Main()` 逻辑根据两种可能的选择之一打印特定的字符串消息（`default` 分支处理无效选择）：

```csharp
// 根据数值进行 switch。
static void SwitchExample()
{
    Console.WriteLine("1 [C#], 2 [VB]");
    Console.Write("请选择你偏好的语言：");
    string langChoice = Console.ReadLine();
    int n = int.Parse(langChoice);
    switch (n)
    {
        case 1:
            Console.WriteLine("好选择，C# 是一门优秀的语言。");
            break;
        case 2:
            Console.WriteLine("VB：面向对象、多线程等等！");
            break;
        default:
            Console.WriteLine("嗯……祝你好运！");
            break;
    }
}
```

**注意**
C# 要求每个包含可执行语句的 `case`（包括 `default`）都必须有一个终止的 `return`、`break` 或 `goto`，以避免落入下一个语句。

C# `switch` 语句的一个不错特性是，除了数值数据外，你还可以对 `string` 数据进行求值。事实上，所有版本的 C# 都可以对 `char`、`string`、`bool`、`int`、`long` 和 `enum` 数据类型进行求值。正如你将在下一节中看到的，C# 7 增加了更多功能。以下是一个对字符串变量进行求值的更新版 `switch` 语句：

```csharp
static void SwitchOnStringExample()
{
    Console.WriteLine("C# 或 VB");
    Console.Write("请选择你偏好的语言：");
    string langChoice = Console.ReadLine();
    switch (langChoice.ToUpper())
    {
        case "C#":
            Console.WriteLine("好选择，C# 是一门优秀的语言。");
            break;
        case "VB":
            Console.WriteLine("VB：面向对象、多线程等等！");
            break;
        default:
            Console.WriteLine("嗯……祝你好运！");
            break;
    }
}
```

也可以对枚举数据类型进行 switch。正如你将在第 4 章中看到的，C# 的 `enum` 关键字允许你定义一组自定义的名称-值对。为了吊起你的胃口，请看以下最终的辅助函数，它对 `System.DayOfWeek` 枚举执行了 `switch` 测试。你会注意到一些我尚未讲解的语法，但请将注意力集中在如何对 `enum` 本身进行 switch 上；缺失的部分将在后续章节中补充。

```csharp
static void SwitchOnEnumExample()
{
    Console.Write("请输入你最喜欢的一周中的某一天：");
    DayOfWeek favDay;
    try
    {
        favDay = (DayOfWeek) Enum.Parse(typeof(DayOfWeek), Console.ReadLine());
    }
    catch (Exception)
    {
        Console.WriteLine("输入错误！");
        return;
    }
    switch (favDay)
    {
        case DayOfWeek.Sunday:
            Console.WriteLine("橄榄球！！");
            break;
        case DayOfWeek.Monday:
            Console.WriteLine("又是一天，又是一块钱");
            break;
        case DayOfWeek.Tuesday:
            Console.WriteLine("至少不是周一");
            break;
        case DayOfWeek.Wednesday:
            Console.WriteLine("美好的一天。");
            break;
        case DayOfWeek.Thursday:
            Console.WriteLine("快到周五了……");
            break;
        case DayOfWeek.Friday:
            Console.WriteLine("是的，周五最棒！");
            break;
        case DayOfWeek.Saturday:
            Console.WriteLine("确实是美好的一天。");
            break;
    }
    Console.WriteLine();
}
```

不允许从一个 `case` 语句落入到另一个 `case` 语句，但如果多个 `case` 语句应该产生相同的结果该怎么办？幸运的是，它们可以合并，如下面的代码片段所示：

```csharp
case DayOfWeek.Saturday:
case DayOfWeek.Sunday:
    Console.WriteLine("周末到了！");
    break;
```

如果在 `case` 语句之间包含了任何代码，编译器会抛出错误。只要它们是连续的语句（如上所示），`case` 语句就可以合并以共享公共代码。

除了前面代码示例中展示的`return`和`break`语句外，`switch`语句还支持使用`goto`来退出一个`case`条件并执行另一个`case`语句。虽然支持这种用法，但普遍认为这是一种反模式，通常不会使用。以下是在`switch`块中使用`goto`语句的示例：

```csharp
public static void SwitchWithGoto()
{
    var foo = 5;
    switch (foo)
    {
        case 1:
            //do something
            goto case 2;
        case 2:
            //do something else
            break;
        case 3:
            //yet another action
            goto default;
        default:
            //default action
            break;
    }
}
```

### Switch 语句模式匹配（C# 7.0 新特性）

在 C# 7 之前，`switch`语句中的匹配表达式仅限于将变量与常量值进行比较，这有时被称为`常量模式`。在 C# 7 中，`switch`语句还可以使用`类型模式`，其中`case`语句可以评估被检查变量的`类型`，并且`case`表达式不再局限于常量值。每个`case`语句必须以`return`或`break`结束的规则仍然适用；但是，使用类型模式时不支持`goto`语句。

注意：如果你不熟悉面向对象编程，本节可能会有些令人困惑。当你将在第 6 章中，在类和基类的上下文中重新学习 C# 7 的新模式匹配功能时，一切都会变得清晰。现在，只需理解有一种编写`switch`语句的强大新方法即可。

添加另一个名为`ExecutePatternMatchingSwitch()`的方法，并添加以下代码：

```
static void ExecutePatternMatchingSwitch()
{
Console.WriteLine("1 [Integer (5)], 2 [String (\"Hi\")], 3 [Decimal (2.5)]");
Console.Write("Please choose an option: ");
string userChoice = Console.ReadLine();
object choice;
//This is a standard constant pattern switch statement to set up the example
switch (userChoice)
{
case "1":
choice = 5;
break;
case "2":
choice = "Hi";
break;
case "3":
choice = 2.5;
break;
default:
choice = 5;
break;
}
//This is new the pattern matching switch statement
switch (choice)
{
case int i:
Console.WriteLine("Your choice is an integer.");
break;
case string s:
Console.WriteLine("Your choice is a string.");
break;
case decimal d:
Console.WriteLine("Your choice is a decimal.");
break;
default:
Console.WriteLine("Your choice is something else");
break;
}
Console.WriteLine();
}
```

第一个`switch`语句使用的是标准常量模式，仅用于设置这个（非常简单的）示例。在第二个`switch`语句中，变量被类型化为`object`，并且根据用户的输入，可以解析为`int`、`string`或`decimal`数据类型。根据变量的`类型`，匹配不同的`case`语句。除了检查数据类型外，每个`case`语句（除了`default`情况）中都会分配一个变量。将代码更新为以下内容以使用变量中的值：

```
//This is new the pattern matching switch statement
switch (choice)
{
case int i:
Console.WriteLine("Your choice is an integer {0}.",i);
break;
case string s:
Console.WriteLine("Your choice is a string. {0}", s);
break;
case decimal d:
Console.WriteLine("Your choice is a decimal. {0}", d);
break;
default:
Console.WriteLine("Your choice is something else");
break;
}
```

除了根据匹配表达式的类型进行评估外，还可以在`case`语句中添加`when`子句来评估变量的条件。在此示例中，除了检查类型外，还会检查转换后类型的值是否匹配：

```
static void ExecutePatternMatchingSwitchWithWhen()
{
Console.WriteLine("1 [C#], 2 [VB]");
Console.Write("Please pick your language preference: ");
object langChoice = Console.ReadLine();
var choice = int.TryParse(langChoice.ToString(), out int c) ? c : langChoice;
switch (choice)
{
case int i when i == 2:
case string s when s.Equals("VB", StringComparison.OrdinalIgnoreCase):
Console.WriteLine("VB: OOP, multithreading, and more!");
break;
case int i when i == 1:
case string s when s.Equals("C#", StringComparison.OrdinalIgnoreCase):
Console.WriteLine("Good choice, C# is a fine language.");
break;
default:
Console.WriteLine("Well...good luck with that!");
break;
}
Console.WriteLine();
}
```

这为`switch`语句增加了一个新的维度，因为`case`语句的顺序现在变得重要了。使用常量模式时，每个`case`语句必须是唯一的。使用类型模式时，情况不再如此。例如，以下代码将在第一个`case`语句中匹配每个整数，并且永远不会执行第二个或第三个（实际上，以下代码将无法编译）：

```
switch (choice)
{
case int i:
//do something
break;
case int i when i == 0:
//do something
break;
case int i when i == -1:
// do something
break;
}
```

在 C# 7 的初始版本中，模式匹配在使用泛型类型时存在一个小问题。此问题已在 C# 7.1 中解决。泛型类型将在第 10 章中介绍。

### Switch 表达式（C# 8.0 新特性）

C# 8 中的新特性是 switch 表达式，允许以简洁的语句为变量赋值。考虑这个 C# 7 版本的方法，它接受一种颜色并返回该颜色名称的十六进制值：

```
static string FromRainbowClassic(string colorBand)
{
switch (colorBand)
{
case "Red":
return "#FF0000";
case "Orange":
return "#FF7F00";
case "Yellow":
return "#FFFF00";
case "Green":
return "#00FF00";
case "Blue":
return "#0000FF";
case "Indigo":
return "#4B0082";
case "Violet":
return "#9400D3";
default:
return "#FFFFFF";
};
}
```

使用 C# 8 中新的 switch 表达式，前面的方法可以编写如下，这要简洁得多：

```
static string FromRainbow(string colorBand)
{
return colorBand switch
{
"Red" => "#FF0000",
"Orange" => "#FF7F00",
"Yellow" => "#FFFF00",
"Green" => "#00FF00",
"Blue" => "#0000FF",
"Indigo" => "#4B0082",
"Violet" => "#9400D3",
_ => "#FFFFFF",
};
}
```

这个示例中有很多内容需要解析，从 lambda（`=>`）语句到弃元（`_`）。这些都将在后续章节中介绍，这个示例也会更详细地讨论。

在结束 switch 表达式主题之前，还有一个涉及元组的示例。元组将在第 4 章中详细介绍，现在可以将元组视为一个简单的构造，它包含多个值，并用括号定义，如下所示包含一个字符串和一个整数的元组：

```
(string, int)
```

在以下示例中，传递给`RockPaperScissors`方法的两个值被转换为一个元组，然后 switch 表达式在单个表达式中评估这两个值。这种模式允许在 switch 语句中比较多个值。

```
//Switch expression with Tuples
static string RockPaperScissors(string first, string second)
{
    return (first, second) switch
    {
        ("rock", "paper") => "Paper wins.",
        ("rock", "scissors") => "Rock wins.",
        ("paper", "rock") => "Paper wins.",
        ("paper", "scissors") => "Scissors wins.",
        ("scissors", "rock") => "Rock wins.",
        ("scissors", "paper") => "Scissors wins.",
        (_, _) => "Tie.",
    };
}
```

要调用此方法，请在`Main`方法中添加以下代码行：

```
Console.WriteLine(RockPaperScissors("paper","rock"));
Console.WriteLine(RockPaperScissors("scissors","rock"));
```

此示例将在第 4 章介绍元组时再次讨论。

## 总结

本章的目标是向你介绍 C# 编程语言的众多核心方面。我们考察了你可能感兴趣构建的任何应用程序中常见的构造。在探讨了应用程序对象的作用后，你了解到每个 C# 可执行程序都必须有一个定义了 `Main()` 方法的类型，该方法作为程序的入口点。在 `Main()` 的作用域内，你通常会创建任意数量的对象，它们协同工作，为你的应用程序注入生命力。

接下来，你深入研究了 C# 内置数据类型的细节，并了解到每个数据类型关键字（例如 `int`）实际上都是 `System` 命名空间中一个完整类型（此处为 `System.Int32`）的简写符号。因此，每个 C# 数据类型都拥有许多内置成员。同样，你还了解了扩宽转换和缩窄转换的作用，以及 `checked` 和 `unchecked` 关键字的作用。

本章最后介绍了使用 `var` 关键字进行隐式类型化的作用。如前所述，隐式类型化最常用的场景是在使用 LINQ 编程模型时。最后，你快速了解了 C# 支持的各种迭代和决策构造。

既然你已经掌握了一些基本要素，下一章（第 4 章）将完成你对核心语言特性的考察。之后，你将做好充分准备，从第 5 章开始学习 C# 的面向对象特性。