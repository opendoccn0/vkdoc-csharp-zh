# Visual Studio Express 系列 IDE

`Visual Studio Express` 系列 IDE 完全免费。在 `.NET` 平台的早期版本中，Express 版本根据其支持的 `.NET` 语言进行划分；例如，微软曾提供名为 `C# Express`、`VB Express`、`Web Developer Express` 和 `C++ Express` 的工具。然而，最近 Express 系列已根据你感兴趣创建的应用程序类型（Web 应用、桌面应用等）重新划分。具体来说，`Visual Studio Express` 系列包含以下成员：

*   `Express for Windows Desktop`：支持为 Windows 操作系统开发基于控制台和桌面 GUI 的应用程序（Windows Forms 和 Windows Presentation Foundation）。支持 `C#`、`VB` 和 `C++`。
*   `Express for Windows 10`：支持为 Windows 10“通用”应用程序类型开发核心软件，此类应用可在多种微软设备（Windows 操作系统、Xbox、Windows Mobile 设备、HoloLens 等）上运行。支持 `C#`、`VB` 和 `C++`。
*   `Express for Web`：支持开发 ASP.NET Web 应用程序、Azure 云应用程序和 Microsoft Silverlight 应用程序。支持 `C#`、`VB` 和 `C++`。
*   `Team Foundation Server 2015 Express`：此 Express 版本专注于提供 GUI 界面，用于版本控制代码、创建和处理故事与任务，并促进软件团队的协作。此版本仅提供有限的开发工具，因此我不再进一步评论。

![Image](img/image01664.jpeg) **注意** 你可以从 `https://www.visualstudio.com/products/visual-studio-express-vs` 下载 Express 产品（或直接在线搜索 `Visual Studio Express`）。

Express 工具对于刚接触 `.NET` 开发的用户非常有用，因为它们提供了你期望找到的所有重要功能（可视化 GUI 设计器、调试器、功能丰富的代码编辑器等），但不会用大量辅助或高级功能让你感到不知所措。可以肯定的是，Express 工具非常适合编程爱好者或任何希望使用“最小但完整”IDE 的人。

如果你愿意，可以下载 `Express for Windows Desktop` 和 `Express for Web` IDE，并顺利阅读本书。粗略来说，第 2 章 至 第 30 章 可以使用 `Express for Windows Desktop` 完成，因为本书将重点介绍控制台应用、WPF 应用以及偶尔出现的 Windows Forms 应用。本书其余部分涵盖 Web 应用程序开发（第 31 章 起），可以使用 `Express for Web` IDE 或 `Visual Studio Community Edition`（本章稍后介绍）。

请记住，Express IDE、`Visual Studio 2015 Community` 和 `Visual Studio 2015 Professional` 都共享一套共同的核心功能。因此，好消息是，在这些 IDE 之间切换很容易，并且对其基本操作会感到相当熟悉。鉴于此，让我们更深入地了解一些 Express IDE（再次强调，它们都是完全免费的）。

## Express for Windows Desktop 简要概述

此 Express 版本允许你构建直接在 Windows 操作系统（版本 7、8.*x* 或 Windows 10）上运行的桌面应用程序。为了让你初步了解，让我们花些时间使用 `Express for Windows Desktop` 构建一个简单的 C# 应用程序，并记住此处说明的主题对所有 Microsoft IDE 都很有用。

### “新建项目”对话框和 C# 代码编辑器

假设你已经下载并安装了此 IDE，请激活“文件”![image](img/image01665.jpeg)“新建项目”菜单选项。如图 2-1 所示，此 IDE 支持控制台应用、WPF/Windows Forms 应用以及一些较低级别的 C++ 项目类型。首先，创建一个名为 `SimpleCSharpConsoleApp` 的新 C# 控制台应用程序项目。

![9781484213339_Fig02-01.jpg](img/image01677.jpeg)

图 2-1. “新建项目”对话框



项目创建完成后，您会看到初始的 C# 代码文件（名为 `Program.cs`）已在代码编辑器中打开。请将以下 C# 代码添加到您的 `Main()` 方法中。您会注意到，在输入代码时，当您应用点运算符时，IntelliSense 会自动激活。

```
static void Main(string[] args)
{
  // 设置控制台用户界面 (CUI)
  Console.Title = "我的炫酷应用";
  Console.ForegroundColor = ConsoleColor.Yellow;
  Console.BackgroundColor = ConsoleColor.Blue;
  Console.WriteLine("*************************************");
  Console.WriteLine("***** 欢迎使用我的炫酷应用 *****");
  Console.WriteLine("*************************************");
  Console.BackgroundColor = ConsoleColor.Black;

  // 等待按下 Enter 键
  Console.ReadLine();
}
```

这里，您使用了定义在 `System` 命名空间中的 `Console` 类。由于 `System` 命名空间已通过 `using` 语句自动包含在文件顶部，因此您无需在类名之前限定命名空间（例如，`System.Console.WriteLine()`）。这个程序并没有做什么特别有趣的事情；不过，请注意最后对 `Console.ReadLine()` 的调用。这仅仅是为了确保用户必须按下一个键才能终止应用程序。如果不这样做，调试程序时，程序窗口几乎会立刻消失！

## 运行和调试您的项目

现在，要运行程序并查看输出，您只需按下 `Ctrl+F5` 键盘快捷键（也可以通过“调试”菜单访问）。按下后，您会看到一个 Windows 控制台窗口弹出在屏幕上，显示您自定义的（且色彩丰富的）消息。请注意，当您“运行”程序时，会绕过集成的调试器。

如果您需要调试代码（在构建大型程序时这当然非常重要），第一步是在您想要检查的代码语句处设置断点。尽管此示例中的代码不多，但您可以通过单击代码编辑器最左侧的灰色条来设置一个断点（请注意，断点会用红色圆点图标标记；参见图 2-2）。

![9781484213339_Fig02-02.jpg](img/image01678.jpeg)

图 2-2. 设置断点

如果您现在按下 `F5` 键（或使用“调试”菜单），您的程序将在每个断点处暂停。正如您所期望的，您可以使用 IDE 的各种工具栏按钮和菜单选项与调试器进行交互。在评估完所有断点后，一旦 `Main()` 方法执行完毕，应用程序最终将终止。

![Image](img/image01664.jpeg) **注意**  Microsoft IDE 拥有复杂的调试器，您将在后续章节中学习各种调试技巧。现在，请记住，当您处于调试会话中时，“调试”菜单下会出现大量有用的选项。请花点时间亲自验证一下。

## 解决方案资源管理器

如果您查看 IDE 的右侧，您会看到一个名为“解决方案资源管理器”的窗口，它向您展示了一些重要的内容。首先，请注意 IDE 创建了一个包含单个项目的解决方案（参见图 2-3）。这起初可能会让人困惑，因为两者都被赋予了相同的名称（`SimpleCSharpConsoleApp`）。这里的理念是，一个“解决方案”可以包含多个协同工作的项目。例如，您的解决方案可能包含三个类库、一个 WPF 应用程序和一个 WCF Web 服务。本书的前面章节将始终只包含一个项目；但是，当您构建一些更复杂的示例时，您将看到如何向初始解决方案空间添加新项目。

![Image](img/image01664.jpeg) **注意**  请注意，当您在解决方案资源管理器窗口中选择最顶层的解决方案时，IDE 的菜单系统会显示与选择项目时不同的一组选项。如果您发现某个菜单项不见了，请仔细检查您是否意外选择了错误的节点。

![9781484213339_Fig02-03.jpg](img/image01679.jpeg)

图 2-3. 解决方案资源管理器

您还会注意到一个“引用”图标。当您的应用程序需要引用项目类型默认包含之外的 .NET 库时，可以使用此节点。由于您创建了一个 C# 控制台应用程序项目，您会注意到许多库已被自动添加，例如 `System.dll`、`System.Core.dll`、`System.Data.dll` 等（请注意，“引用”节点下列出的项目不显示 `.dll` 文件扩展名）。您很快就会看到如何向项目添加库。

![Image](img/image01664.jpeg) **注意**  回顾第 1 章，所有 .NET 项目都可以访问一个名为 `mscorlib.dll` 的基础库。这个库非常必要，以至于它甚至没有在解决方案资源管理器中明确列出。

## 对象浏览器

如果您双击“引用”节点下的任何库，将会打开集成的对象浏览器（您也可以通过“视图”菜单打开它）。使用此工具，您可以查看程序集中的各种命名空间、命名空间中的类型以及每个类型的成员。图 2-4 显示了始终存在的 `mscorlib.dll` 程序集的一些命名空间。

![9781484213339_Fig02-04.jpg](img/image01680.jpeg)

图 2-4. 对象浏览器

当您想查看 .NET 库的内部组织结构，或者想获取某个项目的简要说明时，此工具非常有用。另外，请注意窗口顶部的 `<搜索>` 栏。当您知道要使用的类型名称但不知道它位于何处时，这会很有帮助。与此相关，请记住，默认情况下，搜索功能只会搜索当前解决方案中使用的库（您可以通过更改“浏览”下拉框中的选项来搜索整个 .NET Framework）。

## 引用其他程序集

为了继续测试，让我们添加一个控制台应用程序项目未自动包含的程序集（即代码库）。为此，请右键单击解决方案资源管理器中的“引用”选项卡，然后选择“添加引用”（或选择“项目”![image](img/image01665.jpeg) “添加引用”菜单选项）。在出现的对话框中，找到一个名为 `System.Windows.Forms.dll` 的库（同样，这里您不会看到文件扩展名）并勾选它（图 2-5）。

![9781484213339_Fig02-05.jpg](img/image01681.jpeg)

图 2-5. “添加引用”对话框

单击“确定”按钮后，这个新库就会被添加到您的引用集中（您会看到它列在“引用”节点下）。然而，正如第 1 章中所述，引用库只是第一步。要在给定的 C# 代码文件中使用这些类型，您需要定义一个 `using` 语句。将以下行添加到代码文件的 `using` 指令中：

```
using System.Windows.Forms;
```

然后，在 `Main()` 方法中 `Console.ReadLine()` 调用的正下方添加以下代码行：

```
MessageBox.Show("全部完成！");
```

当您再次运行或调试程序时，您会发现程序在终止前会显示一个简单的消息框。

## 查看项目属性

接下来，请注意解决方案资源管理器中的“属性”图标。双击此项，您将看到一个复杂的项目配置编辑器。例如，在图 2-6 中，请注意您可以更改解决方案所针对的 .NET Framework 版本。

![9781484213339_Fig02-06.jpg](img/image01682.jpeg)

图 2-6. 项目属性窗口



