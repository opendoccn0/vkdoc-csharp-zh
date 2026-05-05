# 1. Hello World

**摘要**  
要开始用 C# 编码，你需要一个支持 Microsoft .NET Framework 的集成开发环境（IDE）。最流行的选择是微软自家的 Visual Studio。该 IDE 也提供免费的精简版，名为 Visual Studio Express，可从微软官网下载。

## 选择 IDE

要开始用 C# 编码，你需要一个支持 Microsoft .NET Framework 的集成开发环境（IDE）。最流行的选择是微软自家的 Visual Studio。¹ 该 IDE 也提供免费的精简版，名为 Visual Studio Express，可从微软官网下载。²

自 2002 年 C# 1.0 首次发布以来，C# 语言经历了多次更新。在撰写本文时，当前版本是 2012 年发布的 C# 5.0。语言的每个版本都对应一个 Visual Studio 版本，因此要使用 C# 5.0 的功能，你需要 Visual Studio 2012 或 Visual Studio Express 2012。

## 创建项目

安装 IDE 后，启动它。然后你需要创建一个新项目，该项目将管理 C# 源文件和其他资源。要显示“新建项目”窗口，请在 Visual Studio 中转到“文件”➤“新建”➤“项目”，或在 Visual Studio Express 中转到“文件”➤“新建项目”。在左侧框架中选择“Visual C#”模板类型。然后在右侧框架中选择“控制台应用程序”模板。在窗口底部，你可以根据需要配置项目的名称和位置。完成后单击“确定”，项目向导将创建你的项目。

现在你已经创建了一个 C# 项目。在“解决方案资源管理器”窗格（“视图”➤“解决方案资源管理器”）中，你可以看到该项目包含一个应已打开的 C# 源文件（`.cs`）。如果没有打开，你可以在解决方案资源管理器中双击该文件以打开它。源文件中包含一些基本代码，可帮助你入门。不过，为了在此阶段保持简单，请将代码简化为以下内容。

```
class MyApp
{
  static void Main()
  {
  }
}
```

该应用程序现在包含一个名为 `MyApp` 的类，其中包含一个空的 `Main` 方法，两者都用花括号分隔。`Main` 方法是程序的入口点，必须采用此格式。由于 C# 区分大小写，因此大小写也很重要。花括号界定属于某个代码实体（如类或方法）的内容，并且必须包含。花括号及其内容被称为代码块，或简称为块。

## Hello World

正如学习新编程语言时的常见做法，第一个要编写的程序是显示“Hello World”文本字符串的程序。这可以通过在 `Main` 方法的花括号之间添加以下代码行来实现。

```
System.Console.WriteLine("Hello World");
```

这行代码使用了 `WriteLine` 方法，该方法接受一个由双引号分隔的字符串参数。该方法位于 `Console` 类中，该类属于 `System` 命名空间。请注意，点运算符（`.`）用于访问命名空间和类的成员。该语句必须以分号结尾，C# 中的所有语句都必须如此。你的代码现在应如下所示。

```
class MyApp
{
  static void Main()
  {
    System.Console.WriteLine("Hello World");
  }
}
```

## IntelliSense

在 Visual Studio 中编写代码时，只要存在多个预定义的选项可供选择，就会弹出一个名为 IntelliSense 的窗口。这个窗口非常有用，可以通过按 `Ctrl + Space` 手动调出。它让你能够快速访问程序中可使用的任何代码实体，包括 .NET Framework 的类和方法及其描述。这是一个非常强大的功能，你应该学会充分利用它。

**脚注**  
1 [`http://www.microsoft.com/visualstudio`](http://www.microsoft.com/visualstudio)  
2 [`http://www.microsoft.com/express`](http://www.microsoft.com/express)

