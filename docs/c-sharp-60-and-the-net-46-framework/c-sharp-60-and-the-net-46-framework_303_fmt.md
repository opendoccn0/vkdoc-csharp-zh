# 项目属性窗口与 Visual Studio 系列 IDE 概述

在阅读本书的过程中，您将看到`Project Properties`窗口的各个方面。不过，如果您花些时间探索一下，就会发现您可以设置各种安全设置、为程序集赋予强名称（参见第 14 章）、部署应用程序、插入应用程序资源，以及配置生成前和生成后事件。

以上是对`Express for Windows Desktop`的简要概述。可以肯定的是，这个工具拥有的功能远比我目前展示的要多。回想一下，`Visual Studio Community`版本拥有与`Express for Windows Desktop`相同的核心 GUI。随着您阅读本书的深入，您将了解到适用于这两种 IDE 的其他功能，但请务必花些时间熟悉菜单选项、对话框和属性设置。

![Image](img/image01664.jpeg) `源代码` 您可以在`第 2 章`子目录中找到`SimpleCSharpConsoleApp`项目。

## Express for Web 简要概述

如果您想使用 Express 工具集在 .NET 平台上构建 Web 应用程序，可以下载并安装免费的`Express for Web` IDE。本书的最后几章（第 31 章至第 34 章）将深入探讨在 .NET 平台下构建 Web 应用程序的许多重要细节，因此现在只需查看图 2-7，该图展示了通过`New` ![image](img/image01665.jpeg) `Project`菜单选项可以使用此 IDE 创建的项目类型。

![9781484213339_Fig02-07.jpg](img/image01683.jpeg)

图 2-7. Express for Web 的项目属性窗口

如您所见，`Express for Web`允许您构建 ASP.NET Web 应用程序和 Silverlight Web GUI，并支持 Microsoft Azure 云服务。此外，此 IDE 还提供了一个 WCF 模板，允许您构建面向服务的分布式解决方案。同样，您将在本书的最后几章中学习 ASP.NET。

以上是对 Express 系列部分成员的快速概述。如前所述，您会发现这些工具为您的编码工作提供了“恰到好处”的功能。接下来，让我们看看`Visual Studio Community`的作用。

## Visual Studio Community 版本 IDE

每个 Express 工具都有其局限性，它们只允许您构建在 Windows 操作系统（7、8.*x* 或 10）上运行的 .NET 软件。然而，正如第 1 章中提到的，.NET 平台可以在多种操作系统和硬件设备上运行。因此，如果您需要构建一个可以在（例如）Android 或 Apple 产品上运行的 .NET 程序，Express 产品将无法提供太多帮助。幸运的是，微软提供了另一个完全免费的 IDE，它允许您使用更多的 .NET 语言构建更广泛的项目类型：`Visual Studio Community` IDE。

![Image](img/image01664.jpeg) `注意` 您可以从`https://www.visualstudio.com/products/visual-studio-community-vs`下载`Visual Studio Community`。

首先需要注意的是，`Visual Studio Community`为构建桌面*和* Web 应用程序（以及“通用”.NET 应用程序）提供了单一环境。因此，与 Express 系列不同，您无需下载多个产品。

此外，此 IDE 还支持许多其他编程语言（F#、Python 和 JavaScript）和项目类型。您不仅会找到更多专门的 Windows 操作系统项目类型，还会找到针对非 Microsoft 平台的项目类型。以下是一些值得注意的例子：

*   针对 Windows Phone 和 Windows 8.*x* 应用程序的项目

*   针对 Android 设备的项目

*   针对 iOS 系列（iPad、iPhone 和 Apple Watch）的项目

*   针对底层 C++ API（如 MFC 和 ATL）的项目

*   针对在各种设备上构建视频游戏的几种项目类型

*   允许您通过可扩展性插件为`Visual Studio Community`（以及`Visual Studio Professional`）添加新功能的项目

*   用于构建自定义 PowerShell 脚本的项目

为了更好地了解`Visual Studio Community`提供的所有语言和项目类型，请查看图 2-8，该图展示了此 IDE 的`New Project`对话框。

![9781484213339_Fig02-08.jpg](img/image01684.jpeg)

图 2-8. Visual Studio Community 的新建项目对话框

## 可视化类设计器

`Visual Studio Community`还允许您以可视化方式设计类和其他类型（如接口或委托）（此功能不包含在 Express IDE 中）。`Class Designer`实用程序允许您查看和修改项目中类型（类、接口、结构、枚举和委托）之间的关系。使用此工具，您可以直观地向类型添加（或从类型中删除）成员，并且您的修改将反映在相应的 C# 文件中。同样，当您修改给定的 C# 文件时，更改也会反映在类图中。

假设您已安装`Visual Studio Community`，创建一个名为`VisualTypeDesignerApp`的新 C# 控制台应用程序项目。要访问可视化类型设计器工具，第一步是插入一个新的类图文件。为此，请激活`Project` ![image](img/image01665.jpeg) `Add New Item`菜单选项，并找到`Class Diagram`类型（图 2-9）。

![9781484213339_Fig02-09.jpg](img/image01685.jpeg)

图 2-9. 将类图文件插入当前项目

最初，设计器将是空的；但是，您可以将`Solution Explorer`窗口中的文件拖放到设计图面上。例如，一旦将`Program.cs`拖到设计器上，您将看到`Program`类的可视化表示。如果您单击某个类型的箭头图标，可以显示或隐藏该类型的成员（参见图 2-10）。

![Image](img/image01664.jpeg) `注意` 使用`Class Designer`工具栏，您可以微调设计图面的显示选项。

![9781484213339_Fig02-10.jpg](img/image01686.jpeg)

图 2-10. 类图查看器

`Class Designer`实用程序与 Visual Studio 的其他两个方面协同工作：`Class Details`窗口（使用`View` ![image](img/image01665.jpeg) `Other Windows`菜单激活）和`Class Designer Toolbox`（使用`View` ![image](img/image01665.jpeg) `Toolbox`菜单项激活）。`Class Details`窗口不仅显示图中当前选中项的详细信息，还允许您修改现有成员并即时插入新成员（参见图 2-11）。

![9781484213339_Fig02-11.jpg](img/image01687.jpeg)

图 2-11. 类详细信息窗口

`Class Designer Toolbox`（也可以使用`View`菜单激活）允许您以可视方式将新类型（以及在这些类型之间创建关系）插入到项目中（参见图 2-12）。（请注意，您必须将类图作为活动窗口才能查看此工具箱。）当您这样做时，IDE 会在后台自动创建新的 C# 类型定义。

![9781484213339_Fig02-12.jpg](img/image01688.jpeg)

图 2-12. 类设计器工具箱

例如，从类设计器工具箱中拖动一个新类到类设计器上。在出现的对话框中，将这个类命名为`Car`。这将创建一个名为`Car.cs`的新 C#文件，并自动添加到项目中。现在，使用类详细信息窗口，添加一个名为`petName`的公共`string`字段（参见图 2-13）。

![9781484213339_Fig02-13.jpg](img/image01689.jpeg)

图 2-13. 使用类详细信息窗口添加字段

如果现在查看`Car`类的 C#定义，你会发现它已经相应更新（此处省略了额外的代码注释）。

```
public class Car
{
   // 公共数据通常不是一个好主意；然而，
   // 它使这个示例保持简单。
   public string petName;
}
```

现在，再次激活设计器文件，将另一个新类拖到设计器上，并将其命名为`SportsCar`。从类设计器工具箱中选择继承图标，然后点击`SportsCar`图标的顶部。接下来，将鼠标点击到`Car`类图标的顶部。如果这些步骤操作正确，你就已经让`SportsCar`类继承自`Car`类（参见图 2-14）。

![9781484213339_Fig02-14.jpg](img/image01690.jpeg)

图 2-14. 可视化地继承现有类

![Image](img/image01664.jpeg) **注意** 继承的概念将在第 6 章中详细讲解。

为了完成这个示例，更新生成的`SportsCar`类，添加一个名为`GetPetName()`的公共方法，编写如下：

```csharp
public class SportsCar : Car
{
   public string GetPetName()
   {
     petName = "Fred";
     return petName;
   }
}
```

正如你所料，可视化类型设计器是`Visual Studio Community`的众多功能之一。如前所述，本书的这一版将假设你使用`Visual Studio Community`作为首选 IDE。在接下来的章节中，你将学习此工具的更多功能。

![Image](img/image01664.jpeg) **源代码** 你可以在`Chapter 2`子目录中找到`VisualTypeDesignerApp`项目。

## Visual Studio 2015 Professional IDE

为了结束对仅在 Windows 操作系统上运行的 IDE 的探讨，让我们快速了解一下`Visual Studio 2015 Professional`。如果你目前是一名软件工程师，你的公司很可能已经为你购买了此 IDE 作为首选工具。`Visual Studio 2015 Professional`拥有`Visual Studio Community`的所有相同功能（相同的项目类型、相同的语言选择和相同的可视化设计器）。此外，此 IDE 还具有许多面向企业级协作开发的功能。举例来说，使用`Visual Studio Professional`，你可以获得以下功能：

*   与`Team Foundation Server (TFS)`集成，以管理敏捷和看板
*   用于创建和管理故事、任务和史诗的工具
*   `SharePoint`集成和开发者聊天室
*   用于管理冲刺计划的工具

可以肯定的是，深入探讨软件开发生命周期的细节超出了本书的范围。因此，关于`Visual Studio 2015 Professional`我不会再多说。如果你选择使用此 IDE，那完全没问题。请记住，除了这些以团队为中心的开发工具外，`Community`和`Professional`的功能是相同的。

![Image](img/image01664.jpeg) **注意** 你可以在`https://www.visualstudio.com/products/compare-visual-studio-2015-products-vs`在线找到`Community`与`Professional`的并排比较。

## .NET Framework 文档系统

Visual Studio 中你从一开始就*必须*熟练掌握的最后一个方面是集成的帮助系统。.NET Framework 文档非常出色，可读性很强，并且包含大量有用信息。鉴于预定义的.NET 类型数量庞大（数以千计），你必须愿意卷起袖子深入研究提供的文档。如果你抗拒，那么作为.NET 开发者，你将注定要经历漫长、沮丧且痛苦的过程。

如果你有网络连接，可以在以下网址在线查看.NET Framework SDK 文档：

```
http://msdn.microsoft.com/library
```

进入此主页后，找到页面上的“开发工具和语言”部分，点击“.NET Framework 类库”。然后，点击你感兴趣的框架版本（我假设是 4.6）的“.NET Framework 类库”链接。此时，你可以使用树形导航窗口查看平台的每个命名空间、类型和成员。查看`System`命名空间的类型示例，请参见图 2-15。

![9781484213339_Fig02-15.jpg](img/image01691.jpeg)

图 2-15. 在线查看.NET Framework 文档

![Image](img/image01664.jpeg) **注意** 微软将来某天更改在线.NET Framework 类库文档的位置也不足为奇。如果发生这种情况，通过网络搜索相同主题（*.NET Framework 类库文档*）应该能快速帮你找到当前位置。

除了在线文档，Visual Studio 还提供了将相同帮助系统本地安装到计算机的选项（当你没有活跃的网络连接时，这会很有帮助）。如果你想在安装`Visual Studio Community`后本地安装帮助系统，请访问“帮助”![image](img/image01665.jpeg) “添加和删除帮助内容”菜单选项。在这里，你可以选择要本地安装的每个帮助系统（如果硬盘空间允许，我建议添加所有可能的文档）。参见图 2-16。

![9781484213339_Fig02-16.jpg](img/image01692.jpeg)

图 2-16. 安装本地帮助系统

安装完所有文档后，你可以使用“帮助”菜单启动帮助查看器应用程序（以及设置 Visual Studio 如何显示帮助[本地或在线]）。此外，与文档交互的更简单方法是在 Visual Studio 代码窗口中高亮显示一个 C#关键字、类型名称或成员名称，然后按`F1`键。这将自动打开所选项目的文档窗口。例如，在你的`Car`类定义中选择`string`关键字。按`F1`后，你将看到`string`类型的帮助页面。

文档的另一个有用方面是显示窗口的“搜索”选项卡。在这里，你可以输入任何命名空间、类型或成员的名称，并导航到正确的位置。如果你尝试搜索`System.Reflection`命名空间，你将能够了解此命名空间的详细信息，检查包含的类型，查看代码示例等。

![Image](img/image01664.jpeg) **注意** 冒着听起来像老生常谈的风险，我无论如何强调学习使用.NET Framework SDK 文档的重要性都不为过。没有哪本书，无论多厚，能涵盖.NET 平台的每一个方面。请确保花些时间熟悉帮助系统——你以后会感谢自己的。

## 在 Windows 操作系统之外构建.NET 应用程序