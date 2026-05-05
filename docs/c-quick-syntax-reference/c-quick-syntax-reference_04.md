# 2. 编译与运行

**摘要**  
完成 Hello World 程序后，下一步是编译并运行它。为此，请打开“调试”菜单并选择“开始执行（不调试）”，或直接按 `Ctrl + F5`。Visual Studio 将编译并运行该应用程序，并在控制台窗口中显示该字符串。

## Visual Studio 编译

完成 Hello World 程序后，下一步是编译并运行它。为此，请打开“调试”菜单并选择“开始执行（不调试）”，或直接按 `Ctrl + F5`。Visual Studio 将编译并运行该应用程序，并在控制台窗口中显示该字符串。

不选择“开始调试”命令（`F5`）的原因是，程序执行完毕后控制台窗口会立即关闭。

## 控制台编译

如果你没有 Visual Studio 这样的 IDE，只要安装了 .NET Framework，仍然可以编译该程序。要尝试此操作，请打开一个控制台窗口（`C:\Windows\System32\cmd.exe`）并导航到源文件所在的项目文件夹。然后你需要找到名为 `csc.exe` 的 C# 编译器，它位于类似于下面所示的路径中。以源文件名作为参数运行编译器，它将在当前文件夹中生成一个可执行文件。

```
C:\MySolution\MyProject> \Windows\Microsoft.NET\Framework64\v2.0.50727\
csc.exe Program.cs
```

如果你尝试运行编译后的程序，它将显示与 Visual Studio 创建的相同输出。

```
C:\MySolution\MyProject> Program.exe
Hello World
```

## 注释

注释用于在源代码中插入说明。C# 使用标准的 C++ 注释符号，包括单行注释和多行注释。它们仅用于增强源代码的可读性，对最终程序没有影响。单行注释以“`//`”开头，一直延伸到行尾。多行注释可以跨越多行，由“`/*`”和“`*/`”分隔。

```
// 单行注释
/* 多行
   注释 */
```

除此之外，还有两种文档注释。一种是以“`///`”开头的单行文档注释，另一种是由“`/**`”和“`*/`”分隔的多行文档注释。这些注释用于生成类文档。

```
/// <summary>类级别文档。</summary>
class MyApp
{
  /** <summary>程序入口点。</summary>
      <param name="args">命令行参数。</param>
   */
  static void Main(string[] args)
  {
    System.Console.WriteLine("Hello World");
  }
}
```

