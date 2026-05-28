# 一、你好世界

## 选择 IDE

要开始用 C# 编码，你需要一个支持`.NET`的集成开发环境（IDE），最流行的选择是微软自己的`Visual Studio`。 <sup>1 <sup>22</sup></sup>

自 2002 年`C# 1.0`首次发布以来，C# 语言经历了多次更新。在撰写本文时，`C# 10`是当前版本，发布于 2021 年。每一个语言版本对应一个`Visual Studio`版本，所以为了使用`C# 10`的特性，你需要`Visual Studio 2022`（17.0 或更高版本）。安装`Visual Studio`时，请确保选择“.NET 桌面开发”的工作量，以便能够用 C# 开发。

## 创建项目

安装 IDE 后，继续运行它。然后，您需要创建一个新项目，它将管理 C# 源文件和其他资源。若要显示“新建项目”窗口，请转到`Visual Studio`中的“文件➤新➤项目”。从那里，选择 C# 控制台应用（`.NET Framework`）模板，然后单击“下一步”按钮。如果需要，配置项目的名称和位置，然后再次单击`Next`按钮。在这最后一页，请确保`.NET`被选中。为了使用`C# 10`的特性，项目需要面向`.NET 6.0`或更高版本。然后单击`Create`以允许项目向导创建您的项目。

您现在已经创建了一个 C# 项目。在解决方案资源管理器窗格（查看➤解决方案资源管理器）中，您可以看到该项目由一个应该已经打开的 C# 源文件（`.cs`）组成。如果没有，您可以在解决方案资源管理器中双击该文件来打开它。在源文件中，有一些基本代码，您可以用下面的代码替换：

```cs
class MyApp
{
  static void Main()
  {
  }
}
```

应用现在由一个名为`MyApp`的类组成，该类包含一个空的`Main`方法，两者都用花括号分隔。`Main`方法是程序的入口点，必须采用这种格式。大小写也很重要，因为 C# 区分大小写。花括号界定了属于代码实体的内容，比如类或方法，它们必须包含在内。括号及其内容被称为代码块，或简称为代码块。

## 你好世界

在学习一门新的编程语言时，第一个要编写的程序通常会显示“Hello World”文本字符串。这是通过在`Main`方法的花括号之间添加以下代码行来实现的：

```cs
System.Console.WriteLine("Hello World");
```

这一行代码使用了`WriteLine`方法，该方法接受由双引号分隔的单个字符串参数。该方法位于属于`System`名称空间的`Console`类中。注意，点运算符（`.`）用于访问名称空间和类的成员。语句必须以分号结尾，C# 中的所有语句也是如此。您的代码现在应该如下所示：

```cs
class MyApp
{
  static void Main()
  {
    System.Console.WriteLine("Hello World");
  }
}
```

`WriteLine`方法在打印字符串的末尾添加一个换行符。要显示不带换行符的字符串，可以使用`Write`方法。

## 智能感知

在`Visual Studio`中编写代码时，只要有多个预先确定的选项可供选择，就会弹出一个名为`IntelliSense`的窗口。这个窗口非常有用，按`Ctrl+Space`可以手动调出。它使您可以快速访问能够在程序中使用的任何代码实体，包括`.NET`以及它们的描述。这是一个非常强大的功能，你应该记得使用。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">Footnotes 1

[`www.visualstudio.com`](http://www.visualstudio.com)

  2

[`www.visualstudio.com/vs/community/`](http://www.visualstudio.com/vs/community/)

</aside>