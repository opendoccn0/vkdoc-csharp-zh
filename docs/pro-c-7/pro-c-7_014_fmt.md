# 2. 构建 C# 应用程序

作为 C# 程序员，你可以从众多工具中选择来构建 .NET 应用程序。你选择的工具（或工具集）主要基于三个因素：相关成本、你用于开发软件的操作系统以及你针对的计算平台。本章的目的是概述支持 C# 语言的最常见的集成开发环境（IDE）。请理解，本章不会详细介绍每个 IDE 的每一个细节；它将为你提供足够的信息，以便你在阅读本书时选择你的编程环境，并为你打下进一步学习的基础。

本章的第一部分将考察微软的一系列 IDE，这些 IDE 支持在 Windows 操作系统（7、8.x 和 10）上开发 .NET 应用程序。正如你将看到的，其中一些 IDE 只能用于构建以 Windows 为中心的应用程序，而另一些则支持为其他操作系统和设备（如 macOS、Linux 或 Android）构建 C# 应用程序。本章的后半部分将考察一些可以在非 Windows 操作系统上运行的 IDE。这使得开发人员能够使用苹果电脑以及 Linux 发行版来构建 C# 程序。

**注意**

本章将概述相当多的 IDE。但是，本书将假设你使用的是（完全免费的）Visual Studio 2017 Community IDE。如果你想在不同的操作系统（macOS 或 Linux）上构建应用程序，本章将为你指明正确的方向；但是，你的 IDE 将与本书中的各种截图有所不同。

## 在 Windows 上构建 .NET 应用程序

正如你将在本章中看到的，你可以从多种 IDE 中选择来构建 C# 应用程序；有些来自微软，有些来自第三方（其中许多是开源的）供应商。现在，不管你怎么想，许多微软 IDE 是完全免费的。因此，如果你主要感兴趣的是在 Windows 操作系统（7、8.x 或 10）上构建 .NET 软件，你将发现以下主要选项：

*   Visual Studio Community
*   Visual Studio Professional
*   Visual Studio Enterprise

Express 版本已被移除，剩下三个版本的 Visual Studio 2017。Community 和 Professional 版本基本相同，主要的技术区别在于 Professional 有 CodeLens 而 Community 没有。更显著的区别在于许可模式。Community 许可用于开源、学术和小型企业用途。Professional 许可用于企业开发。正如人们所料，Enterprise 版本在 Professional 版本之上拥有许多额外的功能。

**注意**

有关具体的许可细节，请访问 [`https://www.visualstudio.com`](https://www.visualstudio.com/)。微软产品的许可可能很复杂，本书不涵盖这些细节。就编写（和跟随）本书而言，使用 Community 版本是合法的。

每个 IDE 都配备了复杂的代码编辑器、关键的数据库设计器、集成的可视化调试器、用于桌面和 Web 应用程序的 GUI 设计器等。由于它们都共享一套共同的核心功能，好消息是，在它们之间切换很容易，并且对其基本操作会感到相当熟悉。

### 安装 Visual Studio 2017

在使用 Visual Studio 2017 开发、执行和调试 C# 应用程序之前，你需要先完成安装。其安装体验与之前的版本截然不同，值得详细讨论。

**注意**

你可以从 [`https://www.visualstudio.com/downloads`](https://www.visualstudio.com/downloads) 下载 Visual Studio 2017 Community 版本。

Visual Studio 2017 的安装过程现已按应用程序类型的工作负载进行划分。这样，你只需安装计划开展工作所需的组件即可。例如，如果你要构建 Web 应用程序，则应安装“ASP.NET 和 Web 开发”工作负载。

另一个（极其）重大的变化是，Visual Studio 2017 支持真正的并行安装。请注意，我指的不只是 Visual Studio 的早期版本，而是 Visual Studio 2017 本身！在我的主力工作站上，我安装了 Visual Studio 2017 Enterprise。而本书将使用 Visual Studio Community。使用 Visual Studio 2015（以及本书的上一版）时，我不得不在另一台机器上工作，而不是用于服务客户的那台。现在，所有工作都在同一台机器上完成。如果你的雇主提供了 Professional 或 Enterprise 版本，你仍然可以安装 Community 版本来处理开源项目（或本书中的代码）。

当你启动 Visual Studio 2017 Community 的安装程序时，会看到如图 2-1 所示的界面。此界面列出了所有可用的工作负载、选择单个组件的选项，以及右侧显示已选内容的摘要。请注意底部的红色警告：“必须提供安装别名以区分此安装。”这是因为我的机器上已安装了其他 Visual Studio 2017 实例。如果这是你首次安装，则不会看到此提示。

![A340876_8_En_2_Fig1_HTML.jpg](img/A340876_8_En_2_Fig1_HTML.jpg)

**图 2-1.** 全新的 Visual Studio 安装程序

对于本书，你需要安装以下工作负载：

* .NET 桌面开发
* ASP.NET 和 Web 开发
* 数据存储和处理
* .NET Core 跨平台开发

我还需要添加一个安装别名 `ProC#`。这些选择如图 2-2 所示。

![A340876_8_En_2_Fig2_HTML.jpg](img/A340876_8_En_2_Fig2_HTML.jpg)

**图 2-2.** 已选的工作负载

从安装程序顶部选择“单个组件”，然后选择以下附加项：

* .NET Core 运行时
* .NET Framework 4.6.2 SDK
* .NET Framework 4.6.2 目标包
* .NET Framework 4.7 SDK
* .NET Framework 4.7 目标包
* 类设计器
* 测试工具核心功能
* Visual Studio Tools for Office (VSTO)

全部选定后，单击“安装”。这将为你提供完成本书示例（包括关于 .NET Core 的新章节）所需的一切。

### 初试 Visual Studio 2017

Visual Studio 2017 是使用 .NET 平台和 C# 进行软件开发的一站式工具。让我们通过构建一个简单的 Windows 控制台应用程序来快速了解 Visual Studio。

#### 构建 .NET 应用程序

为了初步体验，让我们花点时间构建一个简单的 C# 应用程序，并记住此处阐述的主题对所有版本的 Visual Studio 都适用。

##### “新建项目”对话框和 C# 代码编辑器

既然已经安装了 Visual Studio，请激活 `文件 ➤ 新建 ➤ 项目` 菜单选项。如图 2-3 所示，此 IDE 支持控制台应用、WPF/Windows Forms 应用、Windows 服务以及更多类型。首先，创建一个名为 `SimpleCSharpConsoleApp` 的新 C# 控制台应用程序项目，确保将框架版本更改为 4.7。

![A340876_8_En_2_Fig3_HTML.jpg](img/A340876_8_En_2_Fig3_HTML.jpg)

**图 2-3.** “新建项目”对话框

从图 2-3 可以看出，Visual Studio 能够创建多种应用程序类型，包括 Windows 桌面、Web、.NET Core 等。这些将在本书中逐一介绍。

**注意**

如果看不到 .NET Framework 4.7 的选项，则需要安装 4.7 开发人员包，可从 [`https://www.microsoft.com/en-us/download/details.aspx?id=55168`](https://www.microsoft.com/en-us/download/details.aspx?id=55168) 获取。你也可以单击下拉列表中的“安装其他框架…”选项来获取开发人员包。

项目创建完成后，你会看到初始的 C# 代码文件（名为 `Program.cs`）已在代码编辑器中打开。将以下 C# 代码添加到你的 `Main()` 方法中。你会注意到，在键入时，当你应用点运算符时，IntelliSense 会自动激活。

# 使用 C# 7.1 特性

在撰写本文时，Visual Studio 尚未直接支持创建 C# 7.1 项目。要使用新特性，有两种选择。第一种是手动更新项目文件，第二种是让 Visual Studio（以快速修复灯泡的形式）帮你更新项目文件。虽然后者听起来最简单，但目前并不可靠，但我相信在未来的 Visual Studio 版本中会有所改进。

要更新项目文件，请在任意文本编辑器（Visual Studio 除外）中打开 `SimpleCSharpConsoleApp.csproj` 文件，并将 `Debug` 和 `Release` 属性组更新为以下内容：

```xml
<PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Debug|AnyCPU' ">
    <DebugSymbols>true</DebugSymbols>
    <DebugType>full</DebugType>
    <Optimize>false</Optimize>
    <OutputPath>bin\Debug\</OutputPath>
    <DefineConstants>DEBUG;TRACE</DefineConstants>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
    <LangVersion>7.1</LangVersion>
</PropertyGroup>
<PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|AnyCPU' ">
    <DebugType>pdbonly</DebugType>
    <Optimize>true</Optimize>
    <OutputPath>bin\Release\</OutputPath>
    <DefineConstants>TRACE</DefineConstants>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
    <LangVersion>7.1</LangVersion>
</PropertyGroup>
```

## 运行和调试项目

现在，要运行程序并查看输出，只需按下 `Ctrl+F5` 键盘命令（也可以通过 **调试 ➤ 开始执行(不调试)** 菜单选项访问）。执行此操作后，您将看到一个 Windows 控制台窗口弹出，其中显示您自定义（且色彩丰富）的消息。请注意，当您“运行”程序时，会绕过集成的调试器。

如果需要调试代码（在构建大型程序时这无疑很重要），第一步是在要检查的代码语句处设置断点。尽管此示例中代码不多，但您可以通过单击代码编辑器最左侧的灰色栏来设置断点（请注意，断点会以红色圆点图标标记；参见图 2-4）。

![A340876_8_En_2_Fig4_HTML.jpg](img/A340876_8_En_2_Fig4_HTML.jpg)

图 2-4. 设置断点

如果现在按下 `F5` 键（或使用 **调试 ➤ 开始调试** 菜单选项，或单击工具栏中带有 **启动** 字样的绿色箭头），程序将在每个断点处暂停。正如您所料，您可以使用 IDE 的各种工具栏按钮和菜单选项与调试器进行交互。当您评估完所有断点后，应用程序最终将在 `Main()` 方法执行完毕后终止。

> **注意：** Microsoft IDE 拥有复杂的调试器，您将在后续章节中学习各种调试技巧。目前，请注意，在调试会话期间，**调试**菜单下会出现大量有用的选项。请花点时间自行验证这一点。

## 解决方案资源管理器

如果您查看 IDE 的右侧，会看到一个名为**解决方案资源管理器**的窗口，它显示了一些重要信息。首先，请注意 IDE 创建了一个包含单个项目的解决方案（参见图 2-5）。这起初可能会令人困惑，因为两者被赋予了相同的名称（`SimpleCSharpConsoleApp`）。其理念是，“解决方案”可以包含多个协同工作的项目。例如，您的解决方案可能包含三个类库、一个 WPF 应用程序和一个 WCF Web 服务。本书的前几章将始终只包含单个项目；但是，当您构建一些更复杂的示例时，您将看到如何向初始解决方案空间添加新项目。

![A340876_8_En_2_Fig5_HTML.jpg](img/A340876_8_En_2_Fig5_HTML.jpg)

图 2-5. 解决方案资源管理器

> **注意：** 请注意，当您在**解决方案资源管理器**窗口中选择最顶层的解决方案时，IDE 的菜单系统会显示与选择项目时不同的选项集。如果您发现某个菜单项不见了，请仔细检查是否意外选择了错误的节点。

您还会注意到一个**引用**图标。当您的应用程序需要引用项目类型默认包含之外的 .NET 库时，可以使用此节点。由于您创建的是 C# 控制台应用程序项目，您会注意到许多库已自动添加，例如 `System.dll`、`System.Core.dll`、`System.Data.dll` 等（请注意，**引用**节点下列出的项目不显示 `.dll` 文件扩展名）。您很快就会看到如何向项目添加库。

> **注意：** 回顾第 1 章，所有 .NET 项目都可以访问一个名为 `mscorlib.dll` 的基础库。这个库至关重要，以至于它甚至没有在**解决方案资源管理器**中明确列出。

## 对象浏览器

如果您右键单击**引用**节点下的任何库，并选择**在对象浏览器中查看**，将打开集成的**对象浏览器**（您也可以通过**视图**菜单打开它）。使用此工具，您可以查看程序集中的各种命名空间、命名空间中的类型以及每个类型的成员。图 2-6 显示了始终存在的 `mscorlib.dll` 程序集的一些命名空间。

![A340876_8_En_2_Fig6_HTML.jpg](img/A340876_8_En_2_Fig6_HTML.jpg)

图 2-6. 对象浏览器

当您想查看 .NET 库的内部组织结构，或者想获取某个项目的简要说明时，此工具非常有用。另外，请注意窗口顶部的 `<搜索>` 栏。当您知道要使用的类型名称但不知道它位于何处时，这会很有帮助。与此相关，请记住，默认情况下，搜索功能仅搜索当前解决方案中使用的库（您可以通过更改**浏览**下拉框中的选项来搜索整个 .NET Framework）。

## 引用其他程序集

为了继续测试，让我们添加一个控制台应用程序项目未自动包含的程序集（即代码库）。为此，请右键单击**解决方案资源管理器**中的**引用**选项卡，然后选择**添加引用**（或选择**项目 ➤ 添加引用**菜单选项）。在出现的对话框中，找到一个名为 `System.Windows.Forms.dll` 的库（同样，这里不会显示文件扩展名）并勾选它（图 2-7）。

![A340876_8_En_2_Fig7_HTML.jpg](img/A340876_8_En_2_Fig7_HTML.jpg)

图 2-7. 添加引用

单击**确定**按钮后，这个新库就会被添加到您的引用集中（您会看到它列在**引用**节点下）。然而，如第 1 章所述，引用库只是第一步。要使用给定 C# 代码文件中的类型，您需要定义一个 `using` 语句。将以下行添加到代码文件的 `using` 指令中：

```csharp
using System.Windows.Forms;
```

然后在 `Main()` 方法中调用 `Console.ReadLine()` 之后直接添加以下代码行：

```csharp
MessageBox.Show("All done!");
```

当您再次运行或调试程序时，您会发现程序终止前会弹出一个简单的消息框。

## 查看项目属性

接下来，请注意**解决方案资源管理器**中有一个名为**属性**的图标。双击此项，将打开一个复杂的项目配置编辑器。例如，在图 2-8 中，请注意您可以更改解决方案所针对的 .NET Framework 版本。

![A340876_8_En_2_Fig8_HTML.jpg](img/A340876_8_En_2_Fig8_HTML.jpg)

图 2-8. 项目属性窗口

随着您阅读本书的深入，您将看到**项目属性**窗口的各个方面。但是，如果您花点时间探索一下，您会发现可以建立各种安全设置、为程序集赋予强名称（参见第 14 章）、部署应用程序、插入应用程序资源以及配置生成前和生成后事件。

## 可视化类设计器

Visual Studio 还允许你以可视化方式设计类和其他类型（例如接口或委托）。`Class Designer` 实用工具允许你查看和修改项目中类型（类、接口、结构、枚举和委托）之间的关系。使用此工具，你可以直观地向类型添加（或从中移除）成员，并且你的修改会反映在相应的 C# 文件中。同样，当你修改某个 C# 文件时，所做的更改也会反映在类图中。

要访问可视化类型设计器工具，第一步是插入一个新的类图文件。为此，请激活`项目 ➤ 添加新项`菜单选项，并找到`类图`类型（图 2-9）。

![A340876_8_En_2_Fig9_HTML.jpg](img/A340876_8_En_2_Fig9_HTML.jpg)

**图 2-9.** 向当前项目插入类图文件

最初，设计器将是空的；但是，你可以从`解决方案资源管理器`窗口中将文件拖放到设计图面上。例如，一旦你将`Program.cs`拖到设计器上，你就会看到`Program`类的可视化表示。如果你单击某个类型的箭头图标，可以显示或隐藏该类型的成员（见图 2-10）。

![A340876_8_En_2_Fig10_HTML.jpg](img/A340876_8_En_2_Fig10_HTML.jpg)

**图 2-10.** 类图查看器

> **注意：** 使用`类设计器`工具栏，你可以微调设计器图面的显示选项。

`Class Designer`实用工具与 Visual Studio 的其他两个方面协同工作：`类详细信息`窗口（使用`视图 ➤ 其他窗口`菜单激活）和`类设计器工具箱`（使用`视图 ➤ 工具箱`菜单项激活）。`类详细信息`窗口不仅显示图中当前选中项的详细信息，还允许你修改现有成员并即时插入新成员（见图 2-11）。

![A340876_8_En_2_Fig11_HTML.jpg](img/A340876_8_En_2_Fig11_HTML.jpg)

**图 2-11.** 类详细信息窗口

`类设计器工具箱`（也可通过`视图`菜单激活）允许你以可视方式向项目中插入新类型（并在这些类型之间创建关系）（见图 2-12）。（请注意，你必须将类图作为活动窗口才能查看此工具箱。）当你这样做时，IDE 会在后台自动创建新的 C# 类型定义。

![A340876_8_En_2_Fig12_HTML.jpg](img/A340876_8_En_2_Fig12_HTML.jpg)

**图 2-12.** 类设计器工具箱

举例来说，从`类设计器工具箱`中拖动一个新类到你的`类设计器`上。在出现的对话框中，将这个类命名为`Car`。这将导致创建一个名为`Car.cs`的新 C# 文件，并自动添加到你的项目中。现在，使用`类详细信息`窗口，添加一个名为`PetName`的公共`string`字段（见图 2-13）。

![A340876_8_En_2_Fig13_HTML.jpg](img/A340876_8_En_2_Fig13_HTML.jpg)

**图 2-13.** 使用类详细信息窗口添加字段

如果你现在查看`Car`类的 C# 定义，你会看到它已经相应地更新了（不包括此处显示的额外代码注释）。

```
public class Car
{
    // 公共数据通常不是一个好主意；然而，
    // 它使这个例子保持简单。
    public string PetName;
}
```

现在，再次激活设计器文件，将另一个新类拖到设计器上，并将其命名为`SportsCar`。从`类设计器工具箱`中选择`继承`图标，然后点击`SportsCar`图标的顶部。接下来，将鼠标点击到`Car`类图标的顶部。如果你正确执行了这些步骤，你就刚刚从`Car`派生了`SportsCar`类（见图 2-14）。

![A340876_8_En_2_Fig14_HTML.jpg](img/A340876_8_En_2_Fig14_HTML.jpg)

**图 2-14.** 从现有类进行可视化派生

> **注意：** 继承的概念将在第 6 章中全面探讨。

为了完成这个示例，用名为`GetPetName()`的公共方法更新生成的`SportsCar`类，编写如下：

```
public class SportsCar : Car
{
    public string GetPetName()
    {
        PetName = "Fred";
        return PetName;
    }
}
```

正如你所料，可视化类型设计器是 Visual Studio Community 的众多功能之一。如前所述，本书的这一版将假设你使用 Visual Studio Community 作为你首选的 IDE。在接下来的章节中，你将学习此工具的更多功能。

**源代码**

你可以在第`2`章的子目录中找到`SimpleCSharpConsoleApp`项目。

### Visual Studio 2017 Professional

如前所述，Community 版和 Professional 版之间的主要区别在于允许的使用场景。如果你目前是一名软件工程师，你的公司很可能已经为你购买了此版本作为你的首选工具。

### Visual Studio 2017 Enterprise

为了结束我们对运行在 Windows 上的 Visual Studio 版本的探讨，让我们快速看一下 Visual Studio 2017 Enterprise。Visual Studio 2017 Enterprise 拥有 Visual Studio Professional 中的所有功能，以及针对企业级协作开发的其他功能，并且完全支持使用 Xamarin 进行跨平台移动开发。

关于 Visual Studio 2017 Enterprise 版，我不会再多说什么。就本书而言，这三个版本（Community、Professional 和 Enterprise）中的任何一个都可以使用。

> **注意：** 你可以在[`https://www.visualstudio.com/vs/compare/`](https://www.visualstudio.com/vs/compare/)找到 Community、Professional 和 Enterprise 的并排比较。

### .NET Framework 文档系统

你必须从一开始就熟悉的 Visual Studio 的最后一个方面是全面集成的帮助系统。.NET Framework 文档非常好，可读性极强，并且包含大量有用的信息。鉴于预定义的 .NET 类型数量巨大（数以千计），你必须愿意卷起袖子深入研究提供的文档。如果你抗拒，那么作为 .NET 开发者，你将注定要经历漫长、沮丧和痛苦的存在。

你可以通过以下网址查看 .NET Framework SDK 文档：

[`https://docs.microsoft.com/en-us/dotnet/`](https://docs.microsoft.com/en-us/dotnet/)

> **注意：** 如果微软某天更改了在线 .NET Framework 类库文档的位置，这并不奇怪。如果发生这种情况，对同一主题（.NET Framework 类库文档）进行网络搜索应该能迅速帮你找到当前位置。

进入此主页后，点击“切换到库 TOC 视图”。这会将页面更改为更易于导航的视图。在 TOC 中找到`.NET 开发`节点，然后点击箭头展开 TOC。接下来，点击`.NET Framework 4.7、4.6 和 4.5`节点旁边的箭头。最后，点击“.NET Framework 类库”条目。此时，你可以使用树形导航窗口查看平台的每个命名空间、类型和成员。有关查看`System`命名空间类型的示例，请参见图 2-15。

![A340876_8_En_2_Fig15_HTML.jpg](img/A340876_8_En_2_Fig15_HTML.jpg)

**图 2-15.** 在线查看 .NET Framework 文档

> **注意：** 即使听起来像老生常谈，我也要强调学会使用 .NET Framework SDK 文档是多么重要。没有哪本书，无论多厚，能够涵盖 .NET 平台的方方面面。请务必花些时间熟悉帮助系统——你以后会感谢自己的。

### 在非 Windows 操作系统上构建 .NET 应用程序

在非 Windows 操作系统上构建 .NET 应用程序有几种选择。除了 Xamarin Studio，还有 Visual Studio for Mac 和 Visual Studio Code（它也可以在 Linux 上运行）。这些开发环境能够构建的应用程序类型仅限于使用 .NET Core（Visual Studio Code 和 Visual Studio for Mac）或为移动平台（Visual Studio for Mac、Xamarin Studio）开发的应用程序。

关于非 Windows 开发工具，本书中我只会提及这些。但请放心，微软正在拥抱所有开发者，而不仅仅是使用 Windows 电脑的开发者。

### 总结

如你所见，你现在有许多新工具可供使用！本章的目的是带你概览 C# 程序员在开发过程中可能用到的主要编程工具。如前所述，如果你只关心在 Windows 开发机器上构建 .NET 应用程序，最佳选择是下载 Visual Studio Community。同样如前所述，本书后续内容将使用这个特定的 IDE。因此，后续的截图、菜单选项和可视化设计器都将假设你使用的是 Visual Studio Community。

如果你想在非 Windows 操作系统上构建 .NET Core 应用程序或跨平台移动应用程序，那么 Visual Studio for Mac、Visual Studio Code 或 Xamarin Studio 将是你的最佳选择。