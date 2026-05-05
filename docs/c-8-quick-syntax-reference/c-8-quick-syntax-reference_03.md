# 2. 编译与运行

## Visual Studio 编译

完成 Hello World 程序后，下一步就是编译并运行它。为此，请打开“调试”菜单并选择“开始执行(不调试)”，或者直接按 `Ctrl+F5`。然后 Visual Studio 将编译并运行该应用程序，并在控制台窗口中显示该字符串。

## 控制台编译

如果你没有像 Visual Studio 这样的 IDE，只要安装了 .NET Framework，仍然可以编译该程序。要尝试此操作，请打开一个控制台窗口（`C:\Windows\System32\cmd.exe`）并导航到源文件所在的项目文件夹。然后你需要找到名为 `csc.exe` 的 C# 编译器，它位于类似此处所示的路径中。以源文件名作为参数运行编译器，它将在当前文件夹中生成一个可执行文件。

```
C:\MySolution\MyProject>
\Windows\Microsoft.NET\Framework64\v3.5\
csc.exe Program.cs
```

如果你尝试从控制台窗口运行编译后的程序，它将显示与 Visual Studio 创建的程序相同的输出。

```
C:\MySolution\MyProject> Program.exe
Hello World
```

## 语言版本

从 Visual Studio 2019 开始，所使用的 C# 默认版本由项目目标框架的 .NET 版本决定。你可以通过右键单击解决方案资源管理器中的项目节点并选择“属性”来更改此版本。在那里，在“应用程序”选项卡下，有一个标记为“目标框架”的下拉列表。要使用 C# 8.0 的最新功能，项目需要以 .NET Core 3.0 或更高版本为目标，因此请确保已选中它。要使此选项可用，在安装 Visual Studio 2019 时必须已选择 .NET Core 工作负载，并且必须使用其中一个 .NET Core 模板创建项目。

## 注释

注释用于在源代码中插入说明。C# 使用标准的 C++ 注释符号，包括单行注释和多行注释。它们仅用于提高源代码的可读性，对最终程序没有影响。单行注释以 `//` 开头并延伸到行尾。多行注释可以跨越多行，并由 `/*` 和 `*/` 分隔。

```
// 单行注释
/* 多行
注释 */
```

除此之外，还有两种文档注释。一种是以 `///` 开头的单行文档注释，另一种是由 `/**` 和 `*/` 分隔的多行文档注释。这些注释用于生成类文档时使用。

```
/// 类级别文档。
class MyApp
{
/** 程序入口点。
命令行参数。
*/
static void Main(string[] args)
{
System.Console.WriteLine("Hello World");
}
}
```

