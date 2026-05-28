# 二、编译并运行

## Visual Studio 编译

完成“Hello World”程序后，下一步是编译并运行它。为此，请打开“调试”菜单并选择“启动而不调试”，或者只需按`Ctrl+F5`。然后，Visual Studio 将编译并运行该应用，该应用在控制台窗口中显示该字符串。

## 控制台编译

如果您没有像 Visual Studio 这样的 IDE，您仍然可以编译程序，只要您有已安装网络。要尝试这样做，请打开命令提示符(`C:\Windows\System32\cmd.exe`)并导航到源文件所在的项目文件夹。然后，您需要找到名为`csc.exe`的 C# 编译器，它位于与此处所示类似的路径中。以源文件名作为参数运行编译器，它将在当前文件夹中生成一个可执行文件。

```cs
C:\MySolution\MyProject>
\Windows\Microsoft.NET\Framework64\v3.5\
csc.exe Program.cs
```

如果您尝试从控制台窗口运行编译后的程序，它将显示与 Visual Studio 创建的程序相同的输出。

```cs
C:\MySolution\MyProject> Program.exe
Hello World
```

## 评论

注释用于在源代码中插入注释。C# 使用标准的 C++注释符号，包括单行和多行注释。它们只是为了增强源代码的可读性，对最终程序没有影响。单行注释从`//`开始，延伸到行尾。多行注释可以跨越多行，由`/*`和`*/`分隔。

```cs
// single-line comment

/* multi-line
   comment */
```

除此之外，还有两个文档注释。有一个以`///`开头的单行文档注释，和一个由`/**`和`*/`分隔的多行文档注释。这些注释在生成类文档时使用。

```cs
/// <summary>Class level documentation.</summary>
class MyApp
{
  /** <summary>Program entry point.</summary>
      <param name="args">Command line arguments.</param>
   */
  static void Main(string[] args)
  {
    System.Console.WriteLine("Hello World");
  }
}
```