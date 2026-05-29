# 2. 构建 C# 应用程序

作为 C# 程序员，你可以从众多工具中选择来构建 .NET Core 应用程序。你选择的工具（或工具集）主要基于三个因素：相关成本、你用于开发软件的操作系统以及你针对的计算平台。本章的目的是概述支持 C# 语言的最常见的集成开发环境（IDE）。请理解，本章不会详细介绍每个 IDE 的每一个细节；它将为你提供足够的信息，以便你在阅读本书时选择编程环境，并为你打下基础。

本章的第一部分将介绍微软的一系列 IDE，这些 IDE 支持开发针对 Windows 操作系统的应用程序，以及针对 Windows、macOS 或 Linux 的 ASP.NET Core 应用程序。

**注意**
本章将概述相当多的 IDE。但是，本书将假设你使用的是（完全免费的）`Visual Studio 2019 Community` 版。如果你想在不同的操作系统（macOS 或 Linux）上构建应用程序，本章将为你指明正确的方向；但是，你的 IDE 将与本书中的各种截图有所不同。

## 安装 .NET Core

要开始使用 C# 8 和 .NET Core（在 Windows、macOS 或 Linux 上）开发应用程序，需要安装 .NET Core SDK（它也会安装 .NET Core 运行时）。所有 .NET 和 .NET Core 的安装程序都可以在方便的网址 [`www.dot.net`](http://www.dot.net) 找到。在下载页面上，你可以选择 .NET Framework 或 .NET Core。选择 .NET Core 后，可以直接从此页面下载最新版本，或者通过“所有 .NET Core 下载…”链接下载以前的版本。

对于本书，你需要安装 .NET Core 3.0 或更高版本的 SDK。我建议使用最新的 LTS 版本，在撰写本文时是 .NET Core 3.1。

**注意**
安装 `Visual Studio 2019` 也会安装 .NET Core SDK 和运行时。

### 确认 .NET Core 安装

要确认安装，请打开命令窗口并使用 .NET Core 命令行界面（CLI）`dotnet.exe`。要检查机器上安装的 .NET Core SDK 的当前版本，请输入：

```
dotnet --version
```

结果需要是 3.0.100（或更高）。

要显示所有已安装的 .NET Core 运行时，请输入：

```
dotnet --list-runtimes
```

有三个不同的运行时：

- `Microsoft.AspNetCore.App`
- `Microsoft.NETCore.App`
- `Microsoft.WindowsDesktop.App`

每个都必须是 3.0.0 或更高版本。

最后，要显示所有已安装的 SDK，请输入：

```
dotnet --list-sdks
```

同样，版本必须是 3.0.100 或更高。

## 使用 Visual Studio 构建 .NET Core 应用程序

正如你将在本章中看到的，你可以从多种 IDE 中选择来构建 C# 应用程序；有些来自微软，有些来自第三方供应商（其中许多是开源的）。现在，与你可能想象的相反，许多微软的 IDE 是完全免费的。因此，如果你主要想在 Windows 操作系统上构建 .NET Core 软件，你将看到以下主要选项：

- `Visual Studio 2019 Community`
- `Visual Studio 2019 Professional`
- `Visual Studio 2019 Enterprise`

`Community` 和 `Professional` 版本*本质上*是相同的。最显著的区别在于许可模式。`Community` 版许可用于开源、学术和小型企业用途。`Professional` 和 `Enterprise` 是商业产品，许可用于任何开发，包括企业级开发。正如所料，`Enterprise` 版在 `Professional` 版之上拥有许多额外功能。

**注意**
关于具体的许可细节，请访问 [`www.visualstudio.com`](http://www.visualstudio.com)。微软产品的许可可能很复杂，本书不涵盖这些细节。就编写（和跟随）本书而言，使用 `Community` 版是合法的。

除了 Visual Studio 系列的 IDE 之外，还有 `Visual Studio Code`，这是微软提供的一款免费开源的 IDE。它比 Visual Studio 轻量得多，主要用于构建 ASP.NET Core 和/或跨平台服务应用程序。`Visual Studio Code` 也可以在 macOS 和 Linux 上运行，但请注意，你不能使用 `Visual Studio Code` 构建 Windows 应用程序（WinForms 或 WPF）。

每个 IDE 都配备了复杂的代码编辑器、关键的数据库设计器、集成的可视化调试器、用于桌面和 Web 应用程序的 GUI 设计器等。由于它们都共享一套共同的核心功能，好消息是，你可以在它们之间轻松切换，并对其基本操作感到相当熟悉。

### 安装 Visual Studio 2019

在使用 `Visual Studio 2019` 开发、执行和调试 C# 应用程序之前，你需要先安装它。自 2017 版本以来，安装体验发生了巨大变化，值得更详细地讨论。

**注意**
你可以从 [`www.visualstudio.com/downloads`](http://www.visualstudio.com/downloads) 下载 `Visual Studio 2019 Community`。请确保你下载并安装的版本至少是 16.4 或更高版本。

`Visual Studio 2019` 的安装过程现在按应用程序类型的工作负载进行划分。这允许你只安装计划进行的工作所需的组件。例如，如果你要构建 Web 应用程序，你可以安装“ASP.NET 和 Web 开发”工作负载。

另一个（极其）重要的变化是 `Visual Studio 2019` 支持真正的并行安装。请注意，我指的不只是 Visual Studio 的先前版本，而是 `Visual Studio 2019` 本身！例如，在我的主要工作电脑上，我安装了 `Visual Studio 2019 Enterprise` 用于我的专业咨询工作，同时也安装了 `Visual Studio 2019 Community` 用于我的书籍、课程和会议讲座。如果你的雇主提供了 `Professional` 或 `Enterprise` 版，你仍然可以安装 `Community` 版来处理开源项目（或本书中的代码）。

当你启动 `Visual Studio 2019 Community` 的安装程序时，会看到如图 2-1 所示的屏幕。此屏幕显示了所有可用的工作负载、选择单个组件的选项，以及右侧显示已选内容的摘要。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig1_HTML.jpg](img/340876_9_En_2_Fig1_HTML.jpg)

**图 2-1.** 新的 Visual Studio 安装程序

对于本书，你需要安装以下工作负载：

- `.NET 桌面开发`
- `ASP.NET 和 Web 开发`
- `数据存储和处理`
- `.NET Core 跨平台开发`

选择所有这些工作负载后，单击“安装”。这将为你提供完成本书示例所需的一切。

### 初试 Visual Studio 2019

`Visual Studio 2019` 是使用 .NET 平台和 C# 进行软件开发的一站式工具。让我们通过构建一个简单的 .NET Core 控制台应用程序来快速了解一下 Visual Studio。

### 新建项目对话框与 C# 代码编辑器

启动 Visual Studio 时，你将看到更新后的启动对话框，如图 2-2 所示。对话框左侧显示最近使用的解决方案，右侧则提供了启动 Visual Studio 的选项：从存储库启动代码、打开现有项目/解决方案、打开本地文件夹或创建新项目。此外，还有一个“不加载任何代码继续”的选项，该选项仅启动 Visual Studio IDE。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig2_HTML.jpg](img/340876_9_En_2_Fig2_HTML.jpg)

图 2-2. 新的 Visual Studio 启动对话框

选择“创建新项目”选项后，系统将弹出“创建新项目”对话框。如图 2-3 所示，左侧显示最近使用的模板（如果有），右侧则显示所有可用模板，包括一组筛选器和一个搜索框。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig3_HTML.jpg](img/340876_9_En_2_Fig3_HTML.jpg)

图 2-3. “创建新项目”对话框

首先，创建一个新的“控制台应用 (.NET Core)”C# 项目，务必选择 C# 版本，而非 Visual Basic 版本。

下一个界面是“配置新项目”对话框，如图 2-4 所示。在项目名称中输入 `SimpleCSharpConsoleApp`，并选择项目位置。向导还会创建一个 Visual Studio 解决方案，默认以项目名称命名。

> **注意**
>
> 也可以使用 .NET Core CLI 创建解决方案和项目。例如，要创建新解决方案，请输入 `dotnet new sln -n SimpleCSharpConsoleApp`。要创建新的 .NET Core C# 控制台应用程序，请输入 `dotnet new console -lang C# -n test`。要将新的控制台应用添加到解决方案，请输入 `dotnet sln add SimpleCSharpConsoleApp`。这只是 CLI 功能的一小部分示例。要了解 CLI 的所有功能，请输入 `dotnet -h`。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig4_HTML.jpg](img/340876_9_En_2_Fig4_HTML.jpg)

图 2-4. “配置新项目”对话框

项目创建完成后，你会看到初始的 C# 代码文件（名为 `Program.cs`）已在代码编辑器中打开。将 `Main` 方法中的单行代码替换为以下 C# 代码。你会注意到，在输入代码时，当你应用 `点运算符` 时，`IntelliSense` 会自动激活。

```csharp
static void Main(string[] args)
{
    // 设置控制台 UI (CUI)
    Console.Title = "My Rocking App";
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.BackgroundColor = ConsoleColor.Blue;
    Console.WriteLine("*************************************");
    Console.WriteLine("***** Welcome to My Rocking App *****");
    Console.WriteLine("*************************************");
    Console.BackgroundColor = ConsoleColor.Black;
    // 等待按下 Enter 键。
    Console.ReadLine();
}
```

这里，你使用了 `System` 命名空间中定义的 `Console` 类。由于 `System` 命名空间已通过 `using` 语句自动包含在文件顶部，因此你无需在类名之前限定命名空间（例如，`System.Console.WriteLine()`）。这个程序并没有做什么特别有趣的事情；不过，请注意最后对 `Console.ReadLine()` 的调用。这仅仅是为了确保用户必须按下一个键才能终止应用程序。如果不这样做，调试程序时，程序几乎会瞬间消失！

### 更改目标 .NET Core 框架

在撰写本文时，.NET Core 应用程序的默认 .NET Core 版本是 3.0。要使用 .NET Core 3.1（或仅检查应用程序所针对的 .NET Core 版本），请在解决方案资源管理器中双击项目。这将在编辑器中打开项目文件（这是 Visual Studio 2019 和 .NET Core 的新功能）。你也可以通过右键单击解决方案资源管理器中的项目名称并选择“编辑项目文件”来编辑项目文件。你将看到以下内容：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp3.1</TargetFramework>
  </PropertyGroup>
</Project>
```

要更改为不同的 .NET Core 版本（例如 .NET Core 2.1），只需更改 `TargetFramework` 值。你也可以通过右键单击解决方案资源管理器中的项目名称并选择“属性”来更改目标框架。

### 使用 C# 8 功能

在 .NET 的早期版本中，可以更改项目支持的 C# 版本。对于 .NET Core 3.0+，所使用的 C# 版本与框架版本绑定。要确认这一点，请右键单击解决方案资源管理器中的项目名称，然后选择“属性”。在“属性”对话框中，单击左侧导航栏中的“生成”，然后单击右下角的“高级”。这将弹出如图 2-5 所示的对话框。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig5_HTML.jpg](img/340876_9_En_2_Fig5_HTML.jpg)

图 2-5. 高级生成设置

对于 .NET Core 3.x 项目，语言版本锁定为 C# 8。表 2-1 列出了目标框架（.NET Core、.NET Standard 和 .NET Framework）以及所使用的默认 C# 版本。

**表 2-1.** C# 8 版本与目标框架

| 目标框架 | 版本 | C# 语言版本默认值 |
| --- | --- | --- |
| .NET Core | 3.x | C# 8.0 |
| .NET Core | 2.x | C# 7.3 |
| .NET Standard | 2.1 | C# 8.0 |
| .NET Standard | 2.0 | C# 7.3 |
| .NET Standard | 1.x | C# 7.3 |
| .NET Framework | 全部 | C# 7.3 |

### 运行和调试项目

要运行程序并查看输出，请按 `Ctrl+F5` 键盘命令（也可以通过“调试”➤“开始执行(不调试)”菜单选项访问）。执行此操作后，你将看到一个 Windows 控制台窗口弹出在屏幕上，显示你自定义的（彩色）消息。请注意，当你使用 `Ctrl+F5` “运行”程序时，会绕过集成调试器。

> **注意**
>
> .NET Core 应用程序也可以使用 CLI 进行编译和执行。要运行项目，请在项目文件（本例中为 `SimpleCSharpApp.csproj`）所在的目录中输入 `dotnet run`。`run` 命令也会自动生成项目。

如果需要调试代码（在构建大型程序时这无疑非常重要），第一步是在要检查的代码语句处设置断点。尽管此示例中没有太多代码，但可以通过单击代码编辑器最左侧的灰色栏来设置断点（请注意，断点用红色圆点图标标记；参见图 2-6）。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig6_HTML.jpg](img/340876_9_En_2_Fig6_HTML.jpg)

图 2-6. 设置断点

如果现在按 `F5` 键（或使用“调试”➤“开始调试”菜单选项，或单击工具栏中旁边带有“开始”字样的绿色箭头），程序将在每个断点处暂停。正如你所期望的那样，你可以使用 IDE 的各种工具栏按钮和菜单选项与调试器进行交互。评估完所有断点后，一旦 `Main()` 执行完毕，应用程序最终将终止。

> **注意**
>
> Microsoft IDE 拥有复杂的调试器，你将在后续章节中学习各种调试技术。现在，请注意，在调试会话期间，“调试”菜单下会出现大量有用的选项。请花点时间亲自验证一下。

### 解决方案资源管理器

如果你查看 IDE 的右侧，会看到一个名为 `Solution Explorer` 的窗口，它向你展示了一些重要内容。首先，请注意 IDE 已创建一个包含单个项目的解决方案。起初这可能会让人困惑，因为两者都被赋予了相同的名称（`SimpleCSharpConsoleApp`）。这里的理念是，一个“解决方案”可以包含多个协同工作的项目。例如，你的解决方案可能包含三个类库、一个 WPF 应用程序和一个 ASP.NET Core Web 服务。本书的前几章将始终只包含一个项目；但是，当你构建一些更复杂的示例时，你将看到如何向初始解决方案空间添加新项目。

> **注意**
>
> 请注意，当你在 `Solution Explorer` 窗口中选择最顶层的解决方案时，IDE 的菜单系统会显示与选择项目时不同的选项集。如果你发现某个菜单项不见了，请仔细检查你是否意外选择了错误的节点。

### 可视化类设计器

Visual Studio 还允许你以可视化的方式设计类和其他类型（如接口或委托）。`Class Designer` 工具允许你查看和修改项目中类型（类、接口、结构、枚举和委托）之间的关系。使用此工具，你可以直观地向类型添加（或从中删除）成员，并且你的修改会反映在相应的 C# 文件中。同样，当你修改给定的 C# 文件时，更改也会反映在类图中。

要访问可视化类型设计器工具，第一步是插入一个新的类图文件。为此，请激活 `Project ➤ Add New Item` 菜单选项，并找到 `Class Diagram` 类型（图 2-7）。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig7_HTML.jpg](img/340876_9_En_2_Fig7_HTML.jpg)

**图 2-7.** 将类图文件插入到当前项目中

最初，设计器将是空的；但是，你可以从 `Solution Explorer` 窗口将文件拖放到设计图面上。例如，一旦你将 `Program.cs` 拖到设计器上，你就会看到 `Program` 类的可视化表示。如果你单击某个类型的箭头图标，可以显示或隐藏该类型的成员（见图 2-8）。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig8_HTML.jpg](img/340876_9_En_2_Fig8_HTML.jpg)

**图 2-8.** 类图查看器

> **注意**
>
> 使用 `Class Designer` 工具栏，你可以微调设计器图面的显示选项。

`Class Designer` 工具与 Visual Studio 的其他两个方面协同工作：`Class Details` 窗口（使用 `View ➤ Other Windows` 菜单激活）和 `Class Designer Toolbox`（使用 `View ➤ Toolbox` 菜单项激活）。`Class Details` 窗口不仅显示你在图中当前选中项的详细信息，还允许你修改现有成员并即时插入新成员（见图 2-9）。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig9_HTML.jpg](img/340876_9_En_2_Fig9_HTML.jpg)

**图 2-9.** 类详细信息窗口

`Class Designer Toolbox`（也可以使用 `View` 菜单激活）允许你以可视化的方式向项目中插入新类型（并在这些类型之间创建关系）（见图 2-10）。（请注意，你必须将类图设为活动窗口才能查看此工具箱。）当你这样做时，IDE 会在后台自动创建新的 C# 类型定义。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig10_HTML.jpg](img/340876_9_En_2_Fig10_HTML.jpg)

**图 2-10.** 类设计器工具箱

举例来说，从 `Class Designer Toolbox` 中拖出一个新类到你的 `Class Designer` 上。在出现的对话框中，将这个类命名为 `Car`。这将导致创建一个名为 `Car.cs` 的新 C# 文件，并自动添加到你的项目中。现在，使用 `Class Details` 窗口，添加一个名为 `PetName` 的公共 `string` 字段（见图 2-11）。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig11_HTML.jpg](img/340876_9_En_2_Fig11_HTML.jpg)

**图 2-11.** 使用类详细信息窗口添加字段

如果你现在查看 `Car` 类的 C# 定义，你会看到它已相应更新（此处省略了额外的代码注释）：

```csharp
public class Car
{
    // 公共数据通常不是一个好主意；然而，
    // 它使这个示例保持简单。
    public string PetName;
}
```

现在，再次激活设计器文件，将另一个新类拖到设计器上，并将其命名为 `SportsCar`。从 `Class Designer Toolbox` 中选择 `Inheritance` 图标，然后单击 `SportsCar` 图标的顶部。接下来，单击鼠标在 `Car` 类图标的顶部。如果你正确执行了这些步骤，你就刚刚从 `Car` 派生了 `SportsCar` 类（见图 2-12）。

![../images/340876_9_En_2_Chapter/340876_9_En_2_Fig12_HTML.jpg](img/340876_9_En_2_Fig12_HTML.jpg)

**图 2-12.** 从现有类进行可视化派生

> **注意**
>
> 继承的概念将在第 6 章中详细讨论。

为了完成这个示例，用名为 `GetPetName()` 的公共方法更新生成的 `SportsCar` 类，编写如下：

```csharp
public class SportsCar : Car
{
    public string GetPetName()
    {
        PetName = "Fred";
        return PetName;
    }
}
```

正如你所料，设计器会显示添加到 `SportsCar` 类的方法。

### .NET Framework 文档

C# 和 .NET Core 文档非常出色，可读性极强，并且充满了有用的信息。鉴于预定义的 .NET 类型数量庞大（数以千计），你必须愿意卷起袖子深入研读提供的文档。你可以在以下网址查看所有 Microsoft 文档：

[`https://docs.microsoft.com/en-us/dotnet/csharp/`](https://docs.microsoft.com/en-us/dotnet/csharp/)

在本书前半部分，你最常使用的领域是 C# 文档和 .NET Core 文档，它们位于以下网址：

```
https://docs.microsoft.com/en-us/dotnet/csharp/
https://docs.microsoft.com/en-us/dotnet/core/
```

## 在非 Windows 操作系统上构建 .NET Core 应用程序

在非 Windows 操作系统上构建 .NET 应用程序有几种选择。除了 Visual Studio Code（本章前面提到过），还有适用于 Mac 的 Visual Studio（以前称为 Xamarin Studio）以及商业 IDE，例如 JetBrains 的 Rider。这些开发环境能够构建的应用程序类型仅限于使用 .NET Core 开发的应用程序或使用 Xamarin 开发的移动应用程序。

## 总结

如你所见，你现在拥有许多新工具可供使用！本章的目的是向你介绍 C# 程序员在开发过程中可能用到的主要编程工具。如前所述，如果你只对在 Windows 开发机器上构建 .NET Core 应用程序感兴趣，那么最好的选择是下载 Visual Studio Community。同样，本书的这一版将使用这个特定的 IDE 进行后续讲解。因此，接下来的截图、菜单选项和可视化设计器都将假设你正在使用 Visual Studio Community。

如果你想在非 Windows 操作系统上构建 .NET Core 应用程序或跨平台移动应用程序，那么适用于 Mac 的 Visual Studio 或 Visual Studio Code 将是你最好的选择。