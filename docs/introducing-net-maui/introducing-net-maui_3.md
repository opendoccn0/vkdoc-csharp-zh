# 2. 构建我们的第一个应用程序

在本章中，你将学习如何设置所有必需平台上的开发环境。然后，你将使用该环境来创建、构建和运行你的第一个 .NET MAUI 应用程序。最后，你将查看随着本书的推进你将构建的应用程序。

## 设置你的环境

在创建和构建应用程序之前，你必须确保你已经设置好了环境。

### macOS

你必须在 macOS 上安装几个工具，以支持构建 Mac Catalyst 应用程序，并提供从 Windows 环境构建 iOS 应用程序的能力。

如果你希望在 macOS 上开发或部署到 Mac 或 iOS 设备（即使是从 Windows 机器），则需要进行此设置。如果你只满意从 Windows 机器部署到 Windows 或 Android，那么你可以跳过这一部分，或者只是参考阅读。

#### Visual Studio for Mac

如前一章节所述，你将主要专注于在 Windows 上使用 Visual Studio。你将在稍后需要使用 Visual Studio for Mac，但现在会设置它。同时请注意，虽然本书主要关注在 Windows 上使用 Visual Studio，但如果那是你首选的环境，那么其中很多概念应该仍然可以很好地转换为 Visual Studio for Mac。

从 [`https://visualstudio.microsoft.com/vs/mac/`](https://visualstudio.microsoft.com/vs/mac/) 下载并安装 Visual Studio 2022 for Mac。

![](img/530210_1_En_2_Fig1_HTML.jpg)

macOS Visual Studio 安装程序的截图。一个 Visual Studio 图标带有下载图标，下方文字为“安装 Visual Studio for Mac”。

图 2-1

Visual Studio for Mac 安装程序

1.  打开下载的 `VisualStudioForMacInstaller.dmg` 文件。

2.  双击 **安装 Visual Studio for Mac** 选项。图 2-1 显示了 Visual Studio for Mac 安装程序。

![](img/530210_1_En_2_Fig2_HTML.jpg)

Visual Studio for Mac 安装程序的窗口。一个问题是“你想安装什么？”，下方列出了目标下载内容，包括 dot net、android、iOS 和 macOS。下方有一个安装和更新按钮，以及取消选项。

图 2-2

Visual Studio for Mac 安装选项

1.  你可能会看到一个安全对话框，确保你希望运行此安装程序。仔细检查详细信息，如果一切正常，请继续。

2.  通过点击 **继续** 接受条款和条件。

3.  在下一个窗口中，选择 **.NET、Android、iOS** 和 **macOS (Cocoa)**，然后点击 **安装**。图 2-2 显示了安装程序，其中选中了 .NET MAUI 所需的选项。

如果安装选项有任何变化，请参考微软文档页面 [`https://learn.microsoft.com/dotnet/maui/get-started/installation?tabs=vsmac`](https://learn.microsoft.com/dotnet/maui/get-started/installation%253Ftabs%253Dvsmac)。



#### Xcode

Xcode 是苹果公司用于构建 iOS 和 macOS 应用的集成开发环境（IDE）。你不需要直接使用 Xcode，但 Visual Studio 编译 iOS 和 macOS 应用时需要它。

幸运的是，尽管下载量很大，但安装过程相当简单。

![](img/530210_1_En_2_Fig3_HTML.png)

一个应用商店窗口的截图。左侧显示选项列表，右侧是一个显示“X code 结果”文本的窗口。Xcode 应用的搜索结果被突出显示。

图 2-3

App Store 上的 Xcode

1.  打开 **App Store** 应用。

2.  在 **搜索** 框中输入 *Xcode* 并按回车键。

3.  点击 **获取**。图 2-3 显示 Xcode 在 Apple App Store 上可用。

1.  下载后，打开 Xcode 并等待它安装命令行工具。请注意，这通常需要在每次 Xcode 大版本更新后执行。

    我建议在安装今天要安装的应用套件时谨慎应用更新。通常，当 .NET MAUI 发布新的大版本时，它可能需要更新 Xcode。我个人喜欢保持这些预期版本同步，因此我建议先在 Visual Studio 中检查更新，并确认它期望 Xcode 的新版本后再进行更新。

#### 远程访问

设置 macOS 环境的最后一个步骤是启用远程登录，以便 Visual Studio（Windows）可以与 Mac 通信以构建和运行 iOS 和 macOS 应用。

![](img/530210_1_En_2_Fig4_HTML.jpg)

一个 macOS 系统设置窗口的截图。左侧面板选中了 **常规** 选项卡，右侧面板突出显示了日期和时间选项下方的共享选项。

图 2-4

macOS 系统设置

1.  打开 **系统设置**（macOS Ventura 13.0+）或较旧 macOS 版本的 **系统偏好设置**。

2.  在左侧面板中选择 **常规**，然后选择 **共享**，如图 2-4 所示。此图像显示了 macOS 系统设置对话框，其中突出显示了共享菜单选项。

![](img/530210_1_En_2_Fig5_HTML.jpg)

一个 macOS 系统设置窗口的截图。左侧面板选中了 **常规** 选项卡，右侧面板在共享下选中并启用了 **远程登录** 选项。

图 2-5

macOS 共享选项

1.  启用 **远程登录**。图 2-5 显示了已启用的远程登录选项。

![](img/530210_1_En_2_Fig6_HTML.jpg)

一个远程登录窗口。选中了“允许远程用户完全磁盘访问”选项。在“允许访问”选项中，选中了“仅这些用户”，其中包含 **管理员**。

图 2-6

macOS 远程登录选项

1.  将你的用户添加到远程登录的允许用户列表中。我的用户是 **管理员**，因此 **管理员** 用户组为该用户启用了远程登录访问。图 2-6 显示了 macOS 远程登录编辑器，用于为用户启用访问权限。

1.  就这样！你的 Mac 现在应该可以使用了。

### Windows

#### Visual Studio

首先，你必须安装 Visual Studio 2022。这些步骤将指导你完成准备工作，以便构建 .NET MAUI 应用：

![](img/530210_1_En_2_Fig7_HTML.jpg)

Visual Studio 安装的工作负载窗口的截图。页面分为 Web 和云、桌面和移动类别。在桌面和移动类别下，选中了 **.NET 多平台应用 UI 开发** 选项。

图 2-7

Visual Studio Windows 安装选项

1.  下载并安装 Visual Studio 2022。可以从 [`https://visualstudio.microsoft.com/downloads/`.](https://visualstudio.microsoft.com/downloads) 访问。

2.  运行安装程序，你会看到工作负载选择屏幕。选择 **使用 .NET 进行移动开发** 工作负载。图 2-7 显示了带有所需 .NET MAUI 工作负载的 Visual Studio Windows 安装程序。

请参考 Microsoft 文档页面 [`https://learn.microsoft.com/dotnet/maui/get-started/installation?tabs=vswin`](https://learn.microsoft.com/dotnet/maui/get-started/installation%253Ftabs%253Dvswin)，如果安装选项有任何变化。

### Visual Studio 到 macOS

在 Windows 环境中需要配置的最后一项是设置 Visual Studio 与你的 macOS 之间的连接，以便 iOS 和 macOS 构建 可以编译。

![](img/530210_1_En_2_Fig8_HTML.jpg)

一个 Windows 安全警告窗口的截图。选中了“私有网络”选项。最后有两个选项：**允许访问** 和 **取消**。

图 2-8

Windows 防火墙请求

1.  在 Visual Studio 中选择 **工具** 菜单项。

2.  选择 iOS ➤ **配对到 Mac**。

3.  检查并确认防火墙访问。图 2-8 显示了在 Windows 上首次运行 Visual Studio 时显示的防火墙请求对话框。

![](img/530210_1_En_2_Fig9_HTML.jpg)

一个 **配对到 Mac** 窗口的截图。Shaun 的 mac mini 在选项列表下方被选中。底部有 **添加 Mac** 和 **断开连接** 选项。

图 2-9

配对到 Mac 屏幕

1.  注意，你也可能看到第二个防火墙弹出窗口，用于 Xamarin Broker。

2.  从列表中选择你的 Mac。

3.  点击 **连接**。图 2-9 显示了 **配对到 Mac** 对话框，允许你将运行在 Windows 上的 Visual Studio 连接到你的 macOS 机器。

![](img/530210_1_En_2_Fig10_HTML.jpg)

一个 **配对到 Mac** 窗口的截图。Shaun 的 mac mini 在选项列表下方被突出显示。底部有 **添加 Mac** 和 **断开连接** 选项。

图 2-10

带有确认的配对到 Mac 屏幕

1.  输入你用于登录 Mac 的用户名和密码。

2.  等待工具连接并确保在 Mac 上配置了所有内容。

3.  当你看到图 2-10 中所示的符号时，你的设置就完成了。图 2-10 显示了带有 macOS 机器连接符号的 **配对到 Mac** 对话框。

![](img/530210_1_En_2_Fig11_HTML.png)

一个窗口菜单栏的截图。左侧选中了 **调试** 和 **任意 CPU**。右侧突出显示了 PC、显示器和向下箭头的图标。

图 2-11

带有配对到 Mac 按钮的 Visual Studio 工具栏

1.  Visual Studio 应该在你打开 .NET MAUI 解决方案时自动连接。图 2-11 显示了 Windows 上的 Visual Studio 中的 **配对到 Mac** 按钮。

## 解决安装问题

由于构建 .NET MAUI 应用时开发生态系统中有多个可移动部分，因此可能会出现问题。在本节中，我将概述一些常见问题以及如何检查是否正确配置。

### .NET MAUI 工作负载缺失

要检查 .NET MAUI 工作负载是否已安装，你可以在 Visual Studio 安装程序或通过命令行进行检查。

#### Visual Studio 安装程序

目前这仅适用于 Windows，但你可以按照以下步骤操作。

1.  打开 **开始** 菜单。

2.  输入 *Visual Studio 安装程序*。

3.  打开安装程序。

4.  在 Visual Studio 2022 安装中选择 **修改**。

5.  查看工作负载并确认 **使用 .NET 进行移动开发** 工作负载已被选中。



#### 命令行

这种方式的好处是它既适用于 Windows 也适用于 macOS。

1.  打开一个终端会话。

2.  运行以下命令：

1.  验证结果中包含 **maui**。

    ```
    Installed Workload Id Manifest Version Installation Source
    ------------------------------------------------------
    maui                 7.0.49/7.0.100  SDK 7.0.100
    ```

```
dotnet workload list
```

## 创建您的第一个应用程序

您将使用用户界面来创建应用程序、构建并运行它。我也会包含 dotnet 命令行命令，因为我发现它们在构建和调试时非常有用。

### 在 Visual Studio 中创建

![](img/530210_1_En_2_Fig12_HTML.jpg)

Visual Studio 2022 中项目窗口的截图。右侧有一个开始菜单，其中突出显示了创建新项目的选项。

图 2-12

在 Visual Studio 中创建项目

1.  启动 Visual Studio 2022。在打开的窗口中，选择 **创建新项目** 选项。图 2-12 显示了 Windows 上运行的 Visual Studio 的初始启动屏幕，其中突出显示了 **创建新项目** 选项。

![](img/530210_1_En_2_Fig13_HTML.jpg)

项目窗口的截图。左侧的文本为“创建新项目”。右侧是搜索结果，其中突出显示了 dot net M A U I app 选项。

图 2-13

选择 .NET MAUI App 项目类型

1.  在下一个窗口中，在搜索模板框中输入 *.NET MAUI*。然后选择 **.NET MAUI App** 选项并点击 **下一步**。图 2-13 显示了已选择 .NET MAUI App 项目的新建项目屏幕。

![](img/530210_1_En_2_Fig14_HTML.jpg)

配置新项目窗口的截图。它要求输入项目名称、位置和解决方案名称，并提供返回和下一步的选项。

图 2-14

配置新项目对话框

1.  在下一个窗口中，输入您的项目名称。我选择了 WidgetBoard。如果您希望将项目存储在默认位置以外的位置，请选择一个位置，然后点击 **创建**。图 2-14 显示了 Visual Studio 中的配置新项目屏幕。

请注意，Windows 对位置路径的长度有限制。如果路径长度超过 255 个字符，则会发生奇怪的行为。Visual Studio 将无法完美地构建有效的代码等等。这可以通过禁用路径限制 ([`https://learn.microsoft.com/windows/win32/fileio/maximum-file-path-limitation?tabs=cmd#enable-long-paths-in-windows-10-version-1607-and-later`](https://learn.microsoft.com/windows/win32/fileio/maximum-file-path-limitation%253Ftabsxyscmd%2523enable-long-paths-in-windows-10-version-1607-and-later)) 来解决。

![](img/530210_1_En_2_Fig15_HTML.jpg)

附加信息窗口的截图。它包含一个用于 .NET 框架的下拉菜单，并提供返回和创建的选项。

图 2-15

.NET 框架选择对话框

1.  选择您希望使用的 .NET 版本。在编写本书时，.NET 7.0 是当前版本，因此我使用此版本。图 2-15 显示了附加信息对话框，您可以在其中选择应用程序的 .NET 框架版本。

1.  等待项目创建以及任何后台还原和构建任务完成。

现在欣赏我们共同创建的第一个 .NET MAUI 应用程序。

### 在命令行中创建

虽然命令行可能感觉更复杂，但在某些时候，实际上所需的步骤可能比使用 Visual Studio 更少。

1.  打开一个终端/命令行会话。

2.  切换到您希望创建应用程序的位置：

    `cd c:\work\`

3.  创建应用程序，并给项目命名：

    `dotnet new maui --name WidgetBoard`

4.  切换到新文件夹，`WidgetBoard`：

    `cd WidgetBoard`

5.  拉取应用程序的所有依赖项：

    `dotnet restore`

现在您已经拥有了一个 .NET MAUI 应用程序。让我们继续学习如何构建并最终运行它。

## 构建和运行您的第一个应用程序

现在您已经创建了项目，让我们继续构建并运行它，以便熟悉工具。.NET MAUI 应用程序的单一项目方法的引入可能会改变您构建应用程序时的思维方式。在过去，包含 .NET 项目的解决方案通常只有一个启动项目，但这些项目只有一个输出。现在，单一项目实际上有多个输出，您需要学习如何为您的构建配置这些输出。事实上，这是通过点击图 2-16 中所示的向下箭头来完成的。

![](img/530210_1_En_2_Fig16_HTML.jpg)

widget board 的 23 行代码的截图。顶部有菜单栏。右上角选中并突出显示了 android 模拟器选项，并提供了一个下拉菜单。

图 2-16

Visual Studio 中的构建目标选择下拉菜单

您可能还会注意到上述图像中的下拉菜单当前显示为 **WidgetBoard (net7.0-android)**。这允许您在可见文件中显示适用于该特定目标的项，但它不会影响您当前正在编译的内容。图 2-17 更清晰地显示了这一点。

![](img/530210_1_En_2_Fig17_HTML.jpg)

widget board 的 29 行代码的截图。顶部有菜单栏。右上角突出显示了 windows machine 下拉选项。

图 2-17

显示当前正在编译的目标与当前编辑器中显示的目标之间的差异

1.  这是在此处设置当前目标以编译和运行的地方。

2.  这是在代码文件中突出显示将编译为下拉菜单中选择的目标的项。请注意，此处您正在为 Windows 编译，但显示的是将编译为 Android 的内容。

图 2-17 突出了上述列表中的项目 1 和项目 2，以突出显示已编译内容与目标内容在 Visual Studio 中的差异。

## 了解您的应用程序

我们将一起从最初的阶段构建应用程序，直到将其部署到商店供公众使用。鉴于应用程序在本书中将扮演如此关键的角色，我想首先介绍您这个概念。

我想尝试一些与本书或课程中通常构建的正常类型应用程序略有不同的事情。一些需要大量功能，许多现实世界应用程序也需要的功能。一些可以帮助利用潜在的旧硬件，从而让它们焕发新生的事情。



### WidgetBoard

我们将共同构建的应用程序将允许用户将旧平板电脑或计算机转变为他们自己独特的数字板。图 2-18 展示了用户配置后该应用程序可能的外观。

![](img/530210_1_En_2_Fig18_HTML.jpg)

5 个应用原型的插图。不同的模块描绘了应用的各个方面，例如 15 摄氏度多云、NASA 每日图片、2022 年 5 月 24 日 11:30、每日名言和今天，写一本书。

图 2-18

我们将构建的应用程序的草图原型

我们将构建可以放置在屏幕上的“小部件”。这些小部件将包括显示当前时间、从 Web API 获取天气信息以及显示您库中的图像等。用户还可以自定义颜色等选项，并最终保存这些更改，以便在用户下次打开应用程序时记住这些设置。

我计划将其作为家庭中的数字日历/相框使用。我很想听听或看看您能构建什么。

## 摘要

在本章中，您已经

*   设置了开发环境，以便您能够创建、构建并最终运行/部署应用程序。

*   创建、构建并运行了您的第一个.NET MAUI 应用程序

*   认识了我们将要共同构建的应用程序

在下一章中，您将

*   解构您刚刚创建的应用程序。

*   了解.NET MAUI 应用程序的关键组件。

*   学习.NET MAUI 应用程序的生命周期。

### 源代码

本章生成的源代码可以在 GitHub 存储库中找到 [`https://github.com/Apress/Introducing-MAUI/tree/main/ch02`](https://github.com/Apress/Introducing-MAUI/tree/main/ch02)。

