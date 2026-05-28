# 12. 为 Windows 商店构建

在本章中，你将亲身体验加速度计代码及其功能，当然，前提是你拥有一台支持该功能的 Windows 10 设备。我们假定你将使用 Windows 10 进行开发。Windows 8 和 8.1 的流程和要求有所不同，但如果你需要，这些差异在 Windows 开发中心有详细文档说明。加速度计功能要求你走出（目前已经熟悉的）Unity 环境，探索 Windows 商店、Windows 开发中心以及一系列新的术语、流程和参考资料。

本章还假定你已经完成了第 1 章中关于移植的部分。其中包含一个非常小的项目，将帮助你完成设置过程。如果你尚未完成，请现在花点时间完成，因为安装 Visual Studio 时可能没有加载一些支持文件和 Visual Studio 工具。在撰写本文时，Visual Studio Service Pack 3 似乎并非 Unity 安装的一部分。明显缺失的是 Windows SDK 和一套 Visual Studio 工具。通常，当你缺少 Windows 10 或 Visual Studio 组件或工具时，系统会提供一个链接供你获取。收集所有必要的工具和安装程序的过程可能很耗时，因此请做好相应计划。

一切准备就绪后，你将添加加速度计功能，处理与应用内购买相关的问题，并学习一些测试流程，包括模拟测试和通过 Windows 商店进行的测试。之后，你将初步了解其他盈利方式以及更多的 UWP 平台和 Visual Studio 功能。

提示：一个专门讨论 Windows 商店应用和 Windows Phone 的 Unity 论坛可以通过 [`http://forum.unity3d.com/forums/50-Windows-Development`](http://forum.unity3d.com/forums/50-Windows-Development) 访问。

## 审查要求

为了顺利支持本章内容，并为 Windows 10 构建和测试你的游戏，你应该运行 Windows 10（尽管你可以在 Windows 8 上打包但无法运行 Windows 10 应用），并且安装了 Visual Studio Community 版或更高版本。当你安装最新版本的 Unity 时，你将有几个选项可供选择（图 12-1）。

![A323847_1_En_12_Fig1_HTML.jpg](img/A323847_1_En_12_Fig1_HTML.jpg)

图 12-1. Windows 10 的 Unity 安装选项

图 12-1 中的对话框可能会根据你安装的 Unity 版本略有变化，因此请选择最适合的选项。下面我们来介绍这些选项：

*   **Microsoft Visual Studio Community**：此选项仅在未检测到 Visual Studio 时出现，用于安装 Microsoft 完全免费的 Visual Studio 版本，称为 Visual Studio Community 版。如果你尚未安装 Visual Studio，请选择此选项。
*   **Microsoft Visual Studio Tools for Unity**：如果已安装 Visual Studio，则会显示此选项。此选项安装一个 Visual Studio 插件，并配置 Visual Studio 使其能够与 Unity 通信，以便在 Unity 中运行时也能开发和调试你的游戏。它还包含下面将介绍的几个非常有用的辅助工具。如果你已经安装了 Visual Studio，请选择此选项。
*   **Windows Store .NET Scripting Backend**：这是 Windows 商店应用的标准 .NET 编译后端。将来，这将是“过时”的做法，尽管它目前仍是主要方法。在撰写本文时，如果你想使用 Unity 的应用内购买系统（而不是编写代码直接与 Microsoft 的商业系统集成），则必须安装 .NET Scripting 后端，因为 Unity 的 IAP 库尚不支持 IL2CPP（尽管在你阅读本文时可能已经支持）。请选择此选项。
*   **Windows Store IL2CPP Scripting Backend**：此播放器会将你所有编译好的 C# 代码转换为 C++，这意味着你在安装 Visual Studio 时还需要安装（或已经安装）Visual C++。它与 Unity 的 API 兼容性更好，但在撰写本文时仍处于测试阶段。此外，如果你想从 Visual Studio 调试在设备上运行的代码，IL2CPP 尚不支持（在你阅读本文时可能已经改变）。在撰写本文时，这是可选的；建议今后尝试使用。需要预先警告的是，某些 Asset Store 购买的内容可能仅适用于 IL2CPP。在将其整合到你的游戏之前，请务必测试你的购买内容，或联系作者了解与 .NET 的兼容性。

要完成本章，你需要以下内容：

*   Visual Studio 2015 Community 版（或更高版本）及 Update 3 或更高版本。如果你尚未安装，Unity 默认会在 Windows 上为你安装。（见图 12-1。）
*   Windows 10 SDK。
*   一台安装并运行 Windows 10 的计算机。
*   （可选）一台带有加速度计的 Windows 10 移动设备。
*   一个用于使用 Visual Studio 的 Microsoft 帐户（免费）。你可以在 [`http://account.live.com`](http://account.live.com) 获取一个。
*   如果你想完成整章内容并将自己的应用发布到 Windows 商店，你还需要获取一个开发者帐户。费用约为 19 美元，是一次性收费。请访问 [`http://dev.microsoft.com`](http://dev.microsoft.com) 获取，或者，如果你参与了 Microsoft 的任何创业计划（如 BizSpark），他们通常有免费代码可用于注册 Windows 商店。
*   在你的系统上启用开发者模式。

如果你不具备这些先决条件，但仍想尝试为 Windows 10 构建，你可以在 Microsoft Azure（Microsoft 的云服务）中创建一个已安装 Visual Studio 的 Windows 10 虚拟机（图 12-2），只需点击几下即可。然后你可以在其上安装 Unity，并准备好为 Windows 10 进行构建。

![A323847_1_En_12_Fig2_HTML.jpg](img/A323847_1_En_12_Fig2_HTML.jpg)

图 12-2. 在 Microsoft Azure（Microsoft 的云服务）的虚拟机上运行 Visual Studio 的选项

### 启用开发者模式

你需要在计算机上启用开发者模式，才能从 Visual Studio 将 Windows 10 应用部署（运行）到你的计算机上。如果 Unity 已为你安装了 Visual Studio，则首次运行时，系统应提示你启用开发者设置。如果没有，或者你已经安装了 Visual Studio，你可以手动启用开发者模式：

1.  单击 Windows 任务栏上的“开始”按钮，然后单击“设置”图标以加载 Windows 设置。
2.  输入 `developer` 并选择其中一个结果选项。在图 12-3 中，两个选项的作用相同。

    ![A323847_1_En_12_Fig3_HTML.jpg](img/A323847_1_En_12_Fig3_HTML.jpg)

    图 12-3. 从 Windows 设置中搜索开发者

3.  选择“开发者模式”单选按钮（图 12-4），并在出现的提示中单击“是”。然后你可能会看到一条重新启动的消息；如果提示，请重新启动。

    ![A323847_1_En_12_Fig4_HTML.jpg](img/A323847_1_En_12_Fig4_HTML.jpg)

    图 12-4. 在开发者设置中激活开发者模式

#### 安装 Windows 10 SDK

如果你已经安装了 Visual Studio 但尚未安装 Windows 10 SDK，请阅读本节。如果不确定，请参阅下面的“验证安装”部分。Windows 10 SDK 可以从 [`https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk`](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk) 下载并安装。快速检查是否已安装的方法是打开 Visual Studio，选择“文件”➤“新建项目”，然后在“新建项目”对话框中导航到“通用”部分。你也可以从这里启动安装，这将会启动 Visual Studio 并选中 SDK 的新选项（图 12-5）。

![A323847_1_En_12_Fig5_HTML.jpg](img/A323847_1_En_12_Fig5_HTML.jpg)

图 12-5.

# 安装 Windows 10 SDK

这将启动 `Visual Studio` 安装程序，你可以在其中接受默认设置，然后单击“下一步”安装 `Windows 10 SDK`（图 12-6）。

![A323847_1_En_12_Fig6_HTML.jpg](img/A323847_1_En_12_Fig6_HTML.jpg)
图 12-6. `Visual Studio` 安装程序

## 验证安装

验证安装是否成功的一个好方法是使用 `Windows 10` PC 上的“设置”面板，具体步骤如下：

1.  从 `Windows`“开始”菜单中，键入“设置”或单击“设置”图标（图 12-7）。
    ![A323847_1_En_12_Fig7_HTML.jpg](img/A323847_1_En_12_Fig7_HTML.jpg)
    图 12-7. 在 `Windows 10` 中访问设置

2.  在“设置”中，选择“系统”➤“应用和功能”。如果看不到此选项，只需键入“功能”，然后选择“应用和功能”（图 12-8）。现在你应该会看到已安装的应用程序列表。
    ![A323847_1_En_12_Fig8_HTML.jpg](img/A323847_1_En_12_Fig8_HTML.jpg)
    图 12-8. 定位“应用和功能”

3.  向下滚动到 `Microsoft Visual Studio C++ Redistributable`。你应该会看到 2015 (x64) 和 (x86) 的版本以及内部版本号。

4.  在这些版本下方，你应该会看到 `Microsoft Visual Studio Community 2015（带更新）`（图 12-9）。
    ![A323847_1_En_12_Fig9_HTML.jpg](img/A323847_1_En_12_Fig9_HTML.jpg)
    图 12-9. 检查已安装的 `Visual Studio C++ Redistributable` 和 `Microsoft Visual Studio` 版本
    提示 如果你有不同年份的多个 `Redistributable` 版本，系统可能会提示你将其删除。

5.  继续向下滚动，找到 `Windows` 条目。

此处应有 `Windows SDK AddOn` 和 `Windows Software Development Kit`（图 12-10）。

![A323847_1_En_12_Fig10_HTML.jpg](img/A323847_1_En_12_Fig10_HTML.jpg)
图 12-10. 检查已安装的 `Windows SDK AddOn` 和 `Windows Software Development Kit` 版本

显然，此软件会定期更新，因此你应该使用最新版本。

如果发现缺少任何组件，可以按照下文所示修改 `Visual Studio` 安装以选择新选项。同样，请确保你至少安装了 `Visual Studio` 的 `Update 3`。你始终可以通过 `Visual Studio` 中的“帮助”➤“关于”菜单进行检查。

要手动打开 `Visual Studio` 安装程序以添加尚未安装的 `Windows 10 SDK`，请执行以下操作：

1.  在之前打开的“应用和功能”中，找到 `Visual Studio` 并单击“修改”按钮（图 12-11）。
    ![A323847_1_En_12_Fig11_HTML.jpg](img/A323847_1_En_12_Fig11_HTML.jpg)
    图 12-11. 修改已安装的 `Microsoft Visual Studio` 版本

2.  当 `Visual Studio` 加载后，再次单击“修改”（图 12-12）。
    ![A323847_1_En_12_Fig12_HTML.jpg](img/A323847_1_En_12_Fig12_HTML.jpg)
    图 12-12. `Visual Studio` 更新程序

3.  选择对你可用的最新 `SDK` 版本。

如果列表中除了此处显示的内容外还选择了其他项目，也没关系（图 12-13）。

![A323847_1_En_12_Fig13_HTML.jpg](img/A323847_1_En_12_Fig13_HTML.jpg)
图 12-13. 选择要更新的最新 `Windows 10 SDK` 功能

现在应该已安装 `Windows 10 SDK`。

## 设置构建默认值

现在是设置 `Unity` 用于为 `Windows` 应用商店打包应用程序的默认构建设置的好时机。每次构建都称为一个 `Player`。如果你为 `Windows` 应用商店构建，那就是 `Windows` 应用商店 `Player`。

1.  在 `Unity` 中通过“文件”➤“构建设置”打开“构建设置”（图 12-14）。
    ![A323847_1_En_12_Fig14_HTML.jpg](img/A323847_1_En_12_Fig14_HTML.jpg)
    图 12-14. `Unity` 构建设置

2.  在列表中选择 `Windows Store`，然后单击“切换平台”将 `Windows` 应用商店设置为默认构建平台（图 12-14，1）。

3.  将 `SDK` 选择为 `Universal 10`，`UWP` 构建类型选择为 `XAML`，最后单击“构建”（图 12-14，2）。
    提示 如果你注意到当前选择的脚本后端未安装的错误（图 12-14，3），请确保已按照前面所述在你的 `Unity` 设置中安装了它。

4.  可选：激活 `Unity C# Projects` 复选框（图 12-14，4）。激活 `Unity C# Projects` 复选框可使你的构建包含 `Unity` 源代码，以便在设备（手机、PC、`HoloLens`、`Xbox`）上运行应用程序时进行调试。有关此主题的更多信息将在下文使用 `Visual Studio` 时提供。如果你希望在目标设备（如手机或 PC）上运行时使用 `Unity` 的分析器支持，可以选择“Development Build”。这将在你导出的 `Windows 10` 项目中启用此功能，但请注意，这会在应用程序窗口中留下“Development Build”水印，直到该选项被关闭。

## 自定义 Player Settings

现在是查看 `Player Settings` 并根据你的喜好进行自定义的好时机。你将添加一个光标和几个特定于 `Windows` 应用商店的图像。由于剩余许多最终任务都与 `Player Settings` 有关，因此值得为 `Inspector` 创建一个重复的标签页，你可以将其锁定并浮动以便于访问。

1.  在 `Inspector` 标签页的右上角，单击“选项”图标并选择“添加标签页”➤“Inspector”（图 12-15）。
    ![A323847_1_En_12_Fig15_HTML.jpg](img/A323847_1_En_12_Fig15_HTML.jpg)
    图 12-15. 添加另一个 `Inspector` 标签页

2.  选择“文件”➤“构建设置”，然后单击“Player Settings”按钮（图 12-16）。或者，选择“编辑”➤“项目设置”➤“Player”。
    ![A323847_1_En_12_Fig16_HTML.jpg](img/A323847_1_En_12_Fig16_HTML.jpg)
    图 12-16. 通过构建设置访问 `Player Settings`

3.  正如你在前面章节中所做的那样，打开锁定图标以防止此标签页切换到其他对象或资源（图 12-17）。
    ![A323847_1_En_12_Fig17_HTML.jpg](img/A323847_1_En_12_Fig17_HTML.jpg)
    图 12-17. 锁定新的 `Inspector` 标签页

4.  可选：将标签页拖出以创建一个浮动窗口（向上拖动）、一个新列（向下拖动），或者根据你可用工作区域的大小，将其保留为与原始 `Inspector` 标签页并列的标签页。

### 添加更多美术资源

根据安装 `Unity` 时选择的平台，你会在“玩家设置”中看到代表每个已安装且可构建平台的选项卡（图 12-18）。

![A323847_1_En_12_Fig18_HTML.jpg](img/A323847_1_En_12_Fig18_HTML.jpg)
图 12-18. “玩家设置”显示每个已安装平台的选项卡

此示例显示已安装以下播放器：独立 `EXE`（图 12-18，1）、`Windows` 应用商店（图 12-18，2）和 `WebGL`（图 12-18，3）。当前选中了 `Windows` 应用商店的设置。

当你将构建设置设为特定平台时，其对应的选项卡将在“玩家设置”中处于活动状态。在将应用提交到 `Windows` 应用商店之前，应仔细检查每个部分，确保所有内容都已涵盖。

在顶部区域，你添加了产品名称、Tipboard Teaser 和一个虚构的公司名称 LostMyMarbles。当你获得开发者帐户后，你将创建一个发布者名称。该名称应作为公司名称填入。

你已为桌面部署添加了一个图标，但尚未添加自定义光标。对于支持触摸的设备，光标显然不是必需的，实际上会被隐藏。在早期版本的 Unity 中，自定义光标需要仔细关注图层，以确保它们最后绘制，或绘制在场景其余部分之上。然而，现在 Unity 支持真正的操作系统类型光标（即硬件光标），使得使用简单的自定义光标变得极其容易。

快速查阅 Unity 文档不会告诉你，无论图像大小或 Windows 指针方案如何，硬件光标的大小都将是 32 × 32 像素。过大的光标必须通过代码作为精灵来创建和处理。对于此游戏，一个简单的硬件光标就足够了。

现在让我们继续创建一个光标：

1.  在“构建图像”文件夹中找到 Tipboard Cursor 图像。
2.  将其纹理类型设置为 Cursor。在预览窗口中，注意图像是 32 × 32 像素。
3.  点击 Apply，然后将新的光标纹理拖入“玩家设置”顶部区域的 Default Cursor 插槽中。
4.  移动鼠标，使光标位于游戏视图上。光标会发生变化。由于光标比操作系统提供的光标更不通用，你可能希望在棋盘关卡中拖动鼠标时隐藏它。光标通过 `Cursor` 类处理，并可从任何脚本访问。因为你希望在棋盘倾斜时打开和关闭它，所以你将把代码添加到 `Tiltboard` 脚本中。
5.  打开 `Tiltboard` 脚本。
6.  在 `OnMouseDown` 函数的顶部，添加以下内容：
    ```
    Cursor.visible = false;
    ```
    要重新显示光标，你将添加 `OnMouseDown` 函数的对应函数 `OnMouseUp`。
7.  添加 `OnMouseUp` 函数：
    ```
    void OnMouseUp()
    {
        Cursor.visible = true;
    }
    ```
8.  保存脚本并测试倾斜功能。

光标在鼠标拖动期间按预期消失。然而，该代码与鼠标按下无关，因此也适用于屏幕上的任何其他位置。UI 元素可能会覆盖隐藏功能，具体取决于元素的焦点和状态。

“玩家设置”顶部区域的最后一项是光标热点。像素位置以图像的左上角为 0, 0。Tipboard Cursor 图像也设计为使用该位置作为热点，因此你可以放心使用。

### 为 Windows 构建

现在你已经准备好使用 Tipboard 项目创建你的第一个 UWP 构建。正如你在第 1 章中的第一个测试构建一样，Unity 将生成一个 UWP Visual Studio 解决方案，你将使用 Visual Studio 打开并完成构建。你本可以在之前将玩家设置默认设为 Windows 应用商店后立即执行此步骤，但你之后所做的任何额外更改都不会修改已生成的 Visual Studio 解决方案。

**提示**

Unity 不会覆盖已生成的 Visual Studio 解决方案。它会更新自己的文件（例如游戏内资源），但不会覆盖名称或图标等内容。不过，Unity 会在你的构建文件夹（或你选择的任何名称）中生成一个名为 `UnityOverwrite.txt` 的文件。此文件可以自定义，以便在构建时覆盖文件。例如，如果你希望 Unity 覆盖包含项目名称、图标（徽标）等的 `package.appxmanifest` 文件，你可以更改 `UnityOverwrite.txt` 文件中的行，如下所示。下次你从 Unity 创建构建时，该文件将被覆盖。

旧：`Tipboard Teaser\Package.appxmanifest: modified`

新：`Tipboard Teaser\Package.appxmanifest: overwrite`

1.  通过文件 ➤ 构建设置再次加载构建设置。
2.  确保已选中 Windows 应用商店，如本章前面设置的默认值。
3.  点击 Build，当文件夹选择对话框打开时，选择一个新文件夹来写入你的构建（除非这是重复步骤，那么你可以写入同一文件夹）。一个好的做法是创建一个名为 Builds 的文件夹（在你的项目文件夹之外）。Unity 将在构建你的应用程序（即播放器）时显示一个状态栏。如果成功，你应该会看到一个文件夹打开，或者在你的任务栏上看到它高亮显示。
4.  打开该文件夹。如果文件夹没有出现，它是空的，或者构建完成得很快，那么你的应用程序构建可能出现了问题。
5.  如果构建出现问题，点击状态行打开控制台窗口，或从 Windows 菜单中打开它并检查消息。希望你在第 1 章中通过测试构建解决了所有安装问题。如果没有，请仔细阅读错误消息，并根据上一节内容仔细检查你的安装。
6.  如果构建失败，而你确信它不应该失败，请重新启动 Unity 并再次尝试构建。

假设现在你已经成功构建，并且你创建的文件夹已填充并打开，那么你可以继续使用 Visual Studio 来完成构建过程。

1.  如果你的资源管理器没有显示文件扩展名，建议你现在将其设置为显示。
2.  要在 Visual Studio 中打开你的 UWP 应用程序的新构建，请双击生成的 Visual Studio 解决方案，该解决方案具有 `.sln` 扩展名（图 12-19）。

![A323847_1_En_12_Fig19_HTML.jpg](img/A323847_1_En_12_Fig19_HTML.jpg)

图 12-19. 在 Visual Studio 中打开你的 UWP 应用程序

当解决方案在 Visual Studio 中打开时，通常你会看到一到三个项目（图 12-20）。如果你在 Unity 的构建设置中选择了 Unity C# 项目，你应该会看到三个项目。根据你在项目中的代码位置，Unity 将生成几个额外的 C# 项目。你看到的第一个项目 `Assembly-CSharp` 包含你所有不在 Plugins 文件夹中的 Unity C# 游戏代码。如果你在设置构建设置时选择了 Unity C# 项目，你可以进入其中进行微小修改并重新编译，而无需打开 Unity。

![A323847_1_En_12_Fig20_HTML.jpg](img/A323847_1_En_12_Fig20_HTML.jpg)

图 12-20. 在 Visual Studio 中选择正确的项目

你也可以在此代码中设置断点，并调试在设备上运行的 Unity 代码。断点会暂停代码在特定行处的执行进度，让你能够检查变量和其他信息的状态。从断点处开始，你可以逐行单步执行代码，查看其是否按预期运行。当你追踪到问题或想检查其他位置时，可以指示 Visual Studio 继续执行。有关断点和单步执行代码的更多信息，请参阅开发人员中心中的“Visual Studio 入门”。

接下来，你需要选择处理器类型（图 12-21）。默认生成设置将处理器类型设置为 `ARM`——仅当你在 Windows Phone 物理设备上生成或测试时才需要此设置。如果你使用 Windows Phone 模拟器测试 Windows Phone，或为 Windows 10 PC（包括 HoloLens 和 Xbox）进行测试，则应选择 `x86`。如果你确定使用的是 64 位设备（大多数 Windows 10 设备），也可以选择 `x64`。如果你想优化生成并进行测试，可以在处理器下拉菜单左侧选择 `Release` 或 `Master` 而非 `Debug`（称为调试生成）。

![A323847_1_En_12_Fig21_HTML.jpg](img/A323847_1_En_12_Fig21_HTML.jpg)

图 12-21. 处理器类型选项

**提示**

`Release` 生成已优化，并且仍支持你从 Unity 内部运行的 Unity 分析器，而 `Master` 则使用 .NET Native 编译并完全优化。`Master` 生成所需时间明显更长（几分钟），用于最终测试和商店提交。

1.  要在本地 PC 上进行测试，请将处理器设置为 `x64`，并保持选中 `Debug`（图 12-22）。

![A323847_1_En_12_Fig22_HTML.jpg](img/A323847_1_En_12_Fig22_HTML.jpg)

图 12-22. 选择 `x64` 处理器类型

2.  单击“本地计算机”播放按钮，将此 UWP 编译并部署到本地计算机。你可以在 Visual Studio 的右下角查看生成状态（图 12-23）。

![A323847_1_En_12_Fig23_HTML.jpg](img/A323847_1_En_12_Fig23_HTML.jpg)

图 12-23. 监控生成状态

当应用程序启动时，你会在右下角看到“开发生成”字样（图 12-24，右下角），因为这是一个调试生成（即你在上一步中选中了 `Debug`），或者你在 Unity 的 Windows 应用商店应用播放器设置中仍选中了“开发生成”。

![A323847_1_En_12_Fig24_HTML.jpg](img/A323847_1_En_12_Fig24_HTML.jpg)

图 12-24.

已启动的开发生成 屏幕顶部还有一个用于 XAML Windows 应用程序的调试工具栏。它在你的 Master 生成中不存在——因此最终用户看不到它。此调试工具箱仅在从 Visual Studio 运行应用时可见，你可以通过单击其栏将其折叠（图 12-24，顶部）。部署完成后，游戏现在正在运行。

3.  尝试一下，确保一切按预期工作。

4.  要关闭应用程序，请将鼠标移到右上角，单击窗口的关闭按钮 X（图 12-25，左侧）。

![A323847_1_En_12_Fig25a_HTML.jpg](img/A323847_1_En_12_Fig25a_HTML.jpg)![A323847_1_En_12_Fig25b_HTML.jpg](img/A323847_1_En_12_Fig25b_HTML.jpg)

图 12-25.

关闭开发生成

或者，你也可以单击 Visual Studio 中的“停止”按钮（图 12-25，右侧），但通常安全的做法是尽可能让应用程序自行安全关闭。虽然“退出”按钮也会停止应用程序，但 Windows 应用商店应用或播放器的惯例是使用窗口的“关闭”按钮。你最终将替换“退出”按钮，以提供更好的游戏操作说明。

### 探索屏幕设置和方向

让我们看看播放器可用的选项。你可以选择尝试让应用程序以全屏模式运行，但无法强制其保持全屏。这取决于用户，这也是为什么 GUI 关卡比 3D 世界需要更多时间和思考。3D 空间会受到宽高比变化的影响，从而为玩家提供更宽或更窄的环境视野。2D 屏幕空间会受到缩放的影响，在小屏幕上可能变得难以阅读，在大屏幕上则可能显得过大且笨重，因此最新的 Unity UI 系统允许你进行补偿，甚至为不同尺寸的屏幕指定不同的配置。

通用 Windows 应用程序也能够以各种旋转方向运行。它们可以支持单一默认方向或自动旋转，当设备旋转时（前提是设备支持），应用程序会自动旋转。选择自动旋转意味着你需要为应用程序选择支持的旋转方向。如果应用程序在支持旋转的设备上运行，它不会为任何未激活的旋转方向重新绘制。换句话说，如果你将设备上下颠倒旋转，但未在以下对话框中支持“纵向倒置”，则应用程序不会旋转。这个小型的 Tiltboard 游戏需要横向方向，以便玩家访问 HUD。

如果设备不支持旋转，则无论你指定的设置如何，应用程序都可能以该设备的默认方向显示。如果我在一台不支持旋转的设备上，其默认方向是纵向，而我仅指定了横向，那么应用程序可能会以纵向启动，因为这是设备唯一支持的方向。这些首选项适用于启动画面和运行中的游戏，在设置旋转选项时应牢记。

让我们将默认设置为全屏，默认旋转（方向）设置为横向右侧：

1.  通过选择“文件”➤“生成设置”打开生成设置。

2.  单击“播放器设置”，并确保“默认全屏”复选框已激活（图 12-26）。

    ![A323847_1_En_12_Fig26_HTML.jpg](img/A323847_1_En_12_Fig26_HTML.jpg)

    图 12-26.

    播放器设置中的分辨率、呈现和方向

3.  对于“默认方向”，选择“自动旋转”，并选中“横向右侧”和“横向左侧”。

### 提供图标和徽标

如果你在将构建目标设置为 Windows 应用商店后，出于好奇去查看了“玩家设置”中的“图标”（在 Windows 应用商店应用中称为“徽标”）部分，你可能会被所需图片的数量和尺寸之多所吓到。实际上只有少数图片是必需的（Unity 会在你首次构建时生成这些图片）。其余图片则是为了增强用户体验，以支持可能在各种屏幕分辨率和像素密度下运行的用户。Windows 应用商店应用的图片在 Windows 应用商店中充当徽标（图标），在“开始”菜单中充当徽标（包括动态磁贴），等等。因此，它们是吸引玩家和支持尽可能多硬件的重要工具。

**提示**

磁贴是 Windows 10 开始屏幕中 UWP 应用程序的图标。它们可以有多种尺寸：小、中、大和宽。小和中尺寸始终可用，其他尺寸为可选，用户可以选择它们来自定义开始屏幕。作为开发者，如果你愿意，可以选择使用更详细、更宽的磁贴。你有能力（通过代码）在运行时自定义磁贴，向用户显示自定义信息。

![A323847_1_En_12_Figa_HTML.jpg](img/A323847_1_En_12_Figa_HTML.jpg)

快速查看一下 Windows 10 设备上已有的磁贴，你会发现大多数在设计风格和颜色选择上都很相似（图 12-27）。文本是可选的，可以添加在磁贴上方，有些人则选择在图片中放置自己的徽标。其他应用程序的磁贴中没有任何文本。

![A323847_1_En_12_Fig27_HTML.jpg](img/A323847_1_En_12_Fig27_HTML.jpg)

图 12-27.

Windows 10 中磁贴上方添加的文本

通过选择不同的宽徽标，当用户选择在你的应用开始屏幕上使用宽徽标时，你可以提供更好的布局。图 12-28 展示了一个中磁贴和宽磁贴的示例。

![A323847_1_En_12_Fig28a_HTML.jpg](img/A323847_1_En_12_Fig28a_HTML.jpg)![A323847_1_En_12_Fig28b_HTML.jpg](img/A323847_1_En_12_Fig28b_HTML.jpg)

图 12-28.

常规宽度和宽宽度磁贴

通过在“玩家设置”中分配这些图标（也称为徽标和磁贴），它们将自动被推送到 Visual Studio。请注意，如果你在 Unity 内部设置这些图片，Unity 期望的是 `Texture 2D` 类型的图像。由于你将生成大量图片，建议此时不要在 Unity 的“玩家设置”中进行设置，而是等到你在 Visual Studio 中工作时再进行。

逐个生成这些图片可能是一项繁琐的任务，但你可以使用多种工具来生成所需的各种图标尺寸。最重要的是要理解，你不应该使用单个图像并调整其大小以适应各种尺寸。对于 UWP，缩放还包括必须遵守的各种边距尺寸。这使得 Windows 10 能够在为目标设备下载时自动选择正确的图标或磁贴尺寸，并根据用途和设备进行裁剪。

有关当前指南，请访问 [`https://msdn.microsoft.com/windows/uwp/controls-and-patterns/tiles-and-notifications-app-assets`](https://msdn.microsoft.com/windows/uwp/controls-and-patterns/tiles-and-notifications-app-assets) 或在 Windows 开发中心搜索“磁贴和图标资产指南”。强烈建议你至少通读一遍该文章。你至少必须拥有的最小磁贴如下：

*   小：71 × 71，用于“开始”屏幕
*   中：150 × 150，“开始”屏幕
*   宽：310 × 150，“开始”屏幕
*   大（仅限桌面，不适用于移动设备）：310 × 310，“开始”屏幕
*   应用列表（图标）：44 × 44，用于搜索结果、快捷方式、资源管理器

微软建议，对于每种磁贴尺寸，你不仅要提供这些尺寸（称为 100 或 100%），还要提供 200 和 400 缩放因子。因此，对于小徽标，你至少应有 71 × 71、142 × 142 和 284 × 284 这些尺寸。

Unity 会为 100%比例生成占位图像。不过，你会很高兴地知道，Visual Studio 中有一个扩展可以为你生成所有图像。UWP 磁贴生成器，可在 [`https://visualstudiogallery.msdn.microsoft.com/09611e90-f3e8-44b7-9c83-18dba8275bb2`](https://visualstudiogallery.msdn.microsoft.com/09611e90-f3e8-44b7-9c83-18dba8275bb2) 获取，它安装到 Visual Studio 中（它也在 [`https://github.com/shenchauhan/UWPTileGenerator`](https://github.com/shenchauhan/UWPTileGenerator) 开源）。

如果你想快速查看这些徽标的效果，可以查看 Paul Thomson（感谢 Paul！）在 GitHub 上提供的仓库，地址为 [`https://github.com/adamtuliper/uwp-visual-assets`](https://github.com/adamtuliper/uwp-visual-assets)（图 12-29）。这将允许你运行一个示例项目，并查看各种徽标/图标在何时被使用。打开此项目的 `package.appxmanifest` 文件，如果忘记了某个图标的用途，可以点击它来查看。

![A323847_1_En_12_Fig29_HTML.jpg](img/A323847_1_En_12_Fig29_HTML.jpg)

图 12-29.

# Paul Thomson 的图标查看器

该示例项目提供了一种很好的方式来查看 Windows 将选择的缩放尺寸，因为它列出了大多数图标上的尺寸。在图 12-30 中，你看到一个开始屏幕使用了 150%比例下的 44 × 44 方形（因此为 66 × 66）和 150%比例下的 150 方形（因此为 225 × 225）。Windows 会根据显示设置自动选择缩放因子。

![A323847_1_En_12_Fig30_HTML.jpg](img/A323847_1_En_12_Fig30_HTML.jpg)
图 12-30. 在 Windows 中加载的测试项目图标

如果你熟悉并能使用基于矢量的创作程序（如 Adobe Illustrator），那么生成图标的最简单方法是创建一个基于矢量的主文件（`.svg`扩展名），然后让 Visual Studio 扩展为你完成其余工作。如果你更喜欢更复杂的栅格类型图像（推荐使用`.png`扩展名），你也可以使用该扩展生成尺寸，然后在需要的地方手动润色图像。为了获得最佳效果，建议你使用 SVG 图像，并确保其内边距非常小，并且能在各种分辨率下实现最佳缩放。

## 提示

如果你没有 Adobe Illustrator，一个免费的替代方案是开源矢量绘图程序 Inkscape。虽然它可能不如完全商业化的产品功能齐全，但它拥有你所需的大部分功能，并且学习曲线相当平缓。不幸的是，UWP 磁贴生成器目前无法读取 Inkscape 版本的`.svg`格式，但一些用户已经设计出了一种方法来生成你的应用程序所需的各种尺寸。

让我们尝试使用 UWP 磁贴生成器处理矢量图像，并配置图标选项：

1.  点击提供的链接下载 UWP 磁贴生成器。
2.  确保 Visual Studio 未运行，然后双击下载的`UWPTileGenerator.vsix`文件进行安装。
3.  打开 Visual Studio，然后打开 Tipboard 项目的 Visual Studio 解决方案。你需要手动将 SVG 文件引入 Visual Studio 解决方案，因为 Unity 不会自动添加它。有两种方法可以做到这一点；两种方法都会介绍，以便你了解文件是如何添加到项目中的。项目早期在 Unity 中加载的图标更适合桌面解决方案。在 12 章的 Assets 文件夹中找到图像`TileIcon.svg`。
4.  切换回 Visual Studio，并将资源管理器窗口置于视图中。
5.  将`TileIcon.svg`从资源管理器窗口拖放到 Visual Studio 的 Assets 文件夹中（图 12-31）。

![A323847_1_En_12_Fig31_HTML.jpg](img/A323847_1_En_12_Fig31_HTML.jpg)
图 12-31. 将 SVG 文件导入 Visual Studio 时，请勿将 Visual Studio 中名为 Assets 的文件夹与 Unity 项目中的 Assets 文件夹混淆。两者并无关联。或者，你也可以在 Visual Studio 中右键单击 Assets 文件夹，选择“添加/现有项”，然后导航至第 12 章的 Assets 文件夹。选择 `TileIconP.svg` 将其添加到 Visual Studio 的 Assets 文件夹中。
6.  在 Visual Studio 中，右键单击 `Assets/TileIconP.svg`，然后选择“生成 UWP 磁贴”（图 12-32）。

![A323847_1_En_12_Fig32_HTML.jpg](img/A323847_1_En_12_Fig32_HTML.jpg)
图 12-32. 加载 SVG 文件的右键菜单方法
7.  双击 Visual Studio 文件列表（解决方案资源管理器窗口）中的 `Package.appxmanifest` 文件，然后导航至“视觉资产”选项卡，查看项目中已设置的所有图像。
8.  通过激活“显示名称”下已停用的复选框，启用“开始”屏幕中徽标上显示应用程序名称的功能。徽标上显示的名称即复选框正上方“短名称”字段中输入的内容，此处为 `Tipboard Teaser`（图 12-33）。

![A323847_1_En_12_Fig33_HTML.jpg](img/A323847_1_En_12_Fig33_HTML.jpg)
图 12-33. 与徽标关联的应用“短名称”
9.  保存 `package.appxmanifest` 文件。

每次通过 Unity 的构建流程生成 Visual Studio 解决方案时，这些图标设置都不会被覆盖。如果出于某种原因你偶尔需要删除生成的项目，那么你需要重复上述图像生成过程，或者将生成的文件导入 Unity 项目，并在“Player Settings”的“图标”部分进行分配。（一种使用场景是：你在 Unity 的“Player Settings”中设置了希望下推到 Visual Studio 解决方案的设置。）

再次强调，Windows 应用商店并不要求包含所有生成的图像。你可能已经注意到，Unity 最初会为你生成五个图像。从技术上讲，这些就足够了。然而，拥有所有图像将能更有效地支持多种显示分辨率。

将图像添加到 Visual Studio 中已构建的解决方案后，就无需再将其添加到 Unity 项目中了。如果你仍想这样做，只是为了将所有资源放在同一位置，请按照以下步骤操作。同样，如果你已在 Visual Studio 中成功生成了磁贴，此步骤是可选的。

1.  在 Unity 的“项目”视图窗口中，于 Assets 下创建一个文件夹，并将其命名为 `Windows Images`。
2.  从 Visual Studio 解决方案的 Assets 文件夹中复制新图像，并将其粘贴到新文件夹中。如果你选择不执行图像生成过程，也可以导入包含所有已处理图像的 Unity 包 `WindowsIcons.unitypackage`。该包可在第 12 章的 Assets 文件夹中找到。
3.  打开 Unity，转到“文件”➤“构建设置”，然后点击“Player Settings”。
4.  打开“图标”部分。图 12-34 显示了可以分配将显示在磁贴上的名称以及所有单个磁贴尺寸的位置。如果你愿意，可以随意添加名称。

![A323847_1_En_12_Fig34_HTML.jpg](img/A323847_1_En_12_Fig34_HTML.jpg)
图 12-34. 在 Unity 的“Player Settings”中分配的 Unity 磁贴和名称
5.  从“构建图像”文件夹中，通过点击每个 `Texture 2D` 空图像预览上的小“选择”按钮，或直接从“项目”视图中拖放，找到并应用相应的纹理到每个磁贴或徽标类型。

## 添加启动画面

如果你拥有 Pro 或 Plus 版 Unity 许可证，则可以选择自定义甚至移除应用加载时显示的（由 Unity 提供技术支持）启动画面。这些设置位于“Player Settings”中（图 12-35）。如果你只有 Unity 个人版，此选项将呈灰色不可用状态，但你仍然可以自定义启动画面。如果此选项对你可用，你可以在此处分配启动画面图像。

![A323847_1_En_12_Fig35_HTML.jpg](img/A323847_1_En_12_Fig35_HTML.jpg)
图 12-35. “Player Settings”中的启动画面选项

如果你确实选择使用 Unity 启动画面（并且你拥有 Plus 或 Pro 版 Unity 许可证），你还可以选择使用浅色或深色配色方案。在“启动画面”部分的底部，你还可以选择设置 Unity 启动画面的颜色。

现在，让我们自定义应用程序的启动画面，使其独立于 Unity 的启动画面。如果你只有一个图标图像可用，可以在 Visual Studio 中生成的 UWP 解决方案内轻松自定义启动画面。

1.  在 Visual Studio 中，右键单击 `Assets/TileIconP.svg` 文件，然后选择“生成 UWP 启动画面”（图 12-36）。

    ![A323847_1_En_12_Fig36_HTML.jpg](img/A323847_1_En_12_Fig36_HTML.jpg)
    图 12-36. 在 Visual Studio 中自定义 UWP 启动画面
2.  打开 `Package.appxmanifest` 文件，并验证为你生成的各种尺寸的启动画面（图 12-37）。

    ![A323847_1_En_12_Fig37_HTML.jpg](img/A323847_1_En_12_Fig37_HTML.jpg)
    图 12-37. 在 Visual Studio 中生成的启动画面

下次运行应用程序时，你的自定义启动画面将与 Unity 的启动画面一同显示，除非你选择不显示 Unity 的启动画面。

# 启用陀螺仪功能

# 陀螺仪代码开发

现在大部分基础工作已经完成。既然已经确信应用能够成功为 UWP 构建，并且可以在支持陀螺仪的设备上进行测试，那么就可以着手处理陀螺仪代码了。此时 `Tiltboard` 项目过于复杂，不适合用来测试新功能，因此你将复用 `Board Test` 场景的早期部分来开发基本的陀螺仪代码。除了让陀螺仪代码正常工作外，最重要的目标是确保摄像机具有正确的朝向，以匹配你完成的场景。这将决定哪些板轴映射到陀螺仪返回的陀螺值。

## 基础设置

1.  从第 12 章的 `Assets` 文件夹中，将 `BasicBoard.Unitypackage` 加载到你的 `Porting Tests` 项目中。
2.  将 `Basic Board` 预制体拖入 `Button Test` 场景的 `Hierarchy` 视图中。
3.  从场景中删除原始的主摄像机，并将导入的摄像机和方向光拖出 `Basic Board` 组，同意断开预制体实例。
4.  在 `Scene` 视图中，设置为顶视图，将 `Marble` 移动到板的顶部，并检查它是否出现在摄像机视图的同一位置。
5.  创建一个新的 C# 脚本，并将其命名为 `GyroTest`。
6.  将其添加到 `Basic Board` 组。由于这个简单场景没有死亡区域或 `Marble` 重置功能，当倾斜失控时，你将使用 `Reset` 按钮重新加载场景。
7.  在脚本顶部添加以下路径：

```
using UnityEngine.SceneManagement;
using UnityEngine.UI;
```

8.  添加以下函数：

```
public void ResetScene () {
    SceneManager.LoadScene(0); // 加载索引为 0 的场景
}
```

## 陀螺仪代码实现

接下来你将添加陀螺仪代码。根据平台的不同，陀螺仪可能自动启用，也可能不会。由于游戏必须构建成解决方案才能在目标设备上测试，因此花时间构建一些控制功能以使测试更容易是非常值得的。你最终将允许玩家在触摸/鼠标拖动、游戏手柄和陀螺仪之间切换。

1.  在 `Start` 函数中，添加以下代码：

```
Input.gyro.enabled = true;
```

2.  添加以下变量：

```
float yRotation;
float xRotation;
float zRotation;
float speed = 1f; // 灵敏度调整
public bool xOn;
public bool yOn;
public bool zOn;
public Slider slider;
public Text text;
```

你可能已经猜到，你需要一种调整陀螺仪灵敏度的方法。`speed` 变量将允许你通过滑块来实现这一点。布尔变量将允许你在测试时隔离各个轴。

3.  在 `Update` 函数中添加以下代码：

```
if (xOn) xRotation += -Input.gyro.rotationRateUnbiased.x * speed;
else   xRotation = 0;
if (yOn) yRotation += -Input.gyro.rotationRateUnbiased.y * speed;
else   yRotation = 0;
if (zOn) zRotation += -Input.gyro.rotationRateUnbiased.z * speed;
else   zRotation = 0;
transform.eulerAngles = new Vector3(xRotation, yRotation, zRotation);
```

在这段代码中，每个轴的 `gyro.rotationRateUnbiased` 值被添加到现有的旋转中，然后乘以或通过 `speed` 值进行调整。最后一行使用新值设置板的旋转。接下来，你将添加一个函数，该函数将在访问滑块时更新速度，并将数值报告给文本对象。

4.  添加速度调整函数：

```
public void SetSpeed (float value) {
    speed = value;
    text.text = value.ToString();
}
```

5.  以及用于开关轴的函数：

```
public void SetX (bool state) {
    xOn = state;
}
public void SetY (bool state) {
    yOn = state;
}
public void SetZ (bool state) {
    zOn = state;
}
```

6.  保存脚本。

此时，你可能急于测试陀螺仪代码，为了节省时间，你可以从 Unity 包中添加额外的 UI 控件：

1.  从场景中删除 `Button`，但保留 `Event System`。
2.  将 `TestCanvas.unitypackage` 导入到你的项目中。
3.  将 `Canvas` 拖入 `Hierarchy` 视图。
4.  选择 `Reset Button`。在现有的 `On Click` 事件中，将 `Basic Board` 加载为 `Object`，并将 `GyroTest` ➤ `ResetScene()` 作为函数。
5.  选择 `Toggle X`。在现有的 `On Value Changed` 事件中，将 `Basic Board` 加载为 `Object`，并将 `GyroTest` ➤ `SetX` 作为函数。请注意，还有一个 `SetX (bool)` 选项。在第一个选项中，复选框状态直接传递给 `SetX` 的参数 `state`。在第二个选项 `SetX (bool)` 中，你会在所选脚本/函数下方看到一个复选框，你可以在其中指定发送给函数的值。虽然这对于简单的 `true/false` 切换状态来说可能没有意义，但如果你将切换用作选项或单选按钮，你可以将适当的值（无论何种类型）直接传递给将启动相应任务的函数。
6.  选择 `Toggle Y`，在现有的 `On Value Changed` 事件中，将 `Basic Board` 加载为 `Object`，并将 `GyroTest` ➤ `SetY` 作为函数。
7.  选择 `Toggle Z`，在现有的 `On Value Changed` 事件中，将 `Basic Board` 加载为 `Object`，并将 `GyroTest` ➤ `SetZ` 作为函数。
8.  选择 `Slider`，在现有的 `On Value Changed` 事件中，将 `Basic Board` 加载为 `Object`，并将 `GyroTest` ➤ `SetSpeed` 作为函数。
9.  选择 `Basic Board`，并将 `Slider` UI 对象指定为 `Slider` 参数，将 `Message` UI 对象指定为 `Text` 参数。
10. 保存场景并保存项目。
11. 点击 `Play` 并测试复选框、滑块，最后测试 `Reset` 按钮。

## 构建与测试

测试场景准备就绪后，就可以构建解决方案并将其部署以进行测试了：

1.  打开 `Build Settings` 并点击 `Build`。
2.  选择你在第 1 章中为第一个测试项目创建的同一文件夹。
3.  Unity 会覆盖其自身的数据，但不会覆盖你进行的任何自定义更改。高级用户可以通过编辑 `Build` 文件夹中的 `UnityOverwrite.txt` 文件来覆盖 Unity 的覆盖行为，如本章前面所述。
4.  在 Visual Studio 中再次打开解决方案。如果它已经打开，你可能会被提示重新加载它；在这种情况下，选择 `Reload All`。
5.  由于你正在复用该解决方案，`x86` 设置保持不变。
6.  点击 Visual Studio 顶部工具栏上的 `Debug` 按钮，通过一次打开一个轴并调整速度滑块，直到 `Marble` 具有合理的响应度来测试陀螺仪。你首先会注意到的是，陀螺仪轴对于摄像机指向的方向映射错误。实验表明，`Update` 函数中的最后一行应如下所示：

```
transform.eulerAngles = new Vector3(xRotation, zRotation, yRotation);
```

7.  如果你愿意，可以随意进行更改，但现在你已经掌握了将加速度代码添加到 `Tiltboard` 项目所需的信息。

**提示**

在运行 `Debug` 构建时，任何由 `Debug.Log()` 产生的输出都将写入 `UnityPlayer.log` 文件。请注意，`print()` 语句的输出将不会包含在内。播放器日志位于 `<user>\AppData\Local\Packages\<productname>\TempState`。另请参阅日志文件。这些输出值以及其他有用的诊断信息也可以在运行时在 Visual Studio 的输出窗口中查看，可通过 `Debug/Windows/Output` 访问。

![A323847_1_En_12_Fig38_HTML.jpg](img/A323847_1_En_12_Fig38_HTML.jpg)

图 12-38. Visual Studio 的 Unity Player 日志

## 完成倾斜板项目

你还需要完成几项工作来完善倾斜板项目的功能，并为其在 Windows 商店上架做好准备。最显而易见的工作当然是添加加速度计代码。不那么明显的工作则是优雅地处理来自其他应用（如 Skype、来电或短信）的中断。第三个需要考虑的事项是测试 `tipCoins` 的应用内购买。Windows 商店的一个不错的功能是，你可以允许玩家免费“购买”物品。

### 添加陀螺仪代码

让我们首先为项目添加陀螺仪代码。当你首次测试游戏时，可能会注意到陀螺仪会消耗相当多的资源。这意味着你应该允许玩家调整倾斜灵敏度，以更好地匹配他们的设备。这也意味着速度值应在关卡之间保留，这样玩家就不必为每个新游戏都进行调整。

你还会发现，用于倾斜面板的鼠标拖拽功能同样支持触摸拖拽。虽然这可能会是一个惊喜，但你需要限制玩家在任何时候只能使用其中一种输入方式。

大部分代码将添加到 `TiltBoard` 脚本中，因此我们从这里开始：

1.  打开 `Tiltboard` 项目。

2.  打开 `TiltBoard` 脚本。

3.  添加以下变量：

```
    // gyroscope ***
    bool gyroEnabled = false;
    internal float yRotation;
    internal float xRotation;
    internal float zRotation;
    float speed = .065f; // sensitivity adjustment for gyroscope
    public MarbleManager marbleManager; // to repress tilt when over tilted
    public GameObject aCButton; //gyroscope/drag toggle
    public GameObject aCSpeed; // gyroscope sensitivity slider
    Slider slider; // the Slider component
    Persistent persistent; // holder of data
    ```

第一个变量控制是由陀螺仪还是拖拽来控制面板倾斜。三个浮点数用于管理陀螺仪的变化。速度值设置为在 Surface Pro 上表现良好的数值，你可以随意调整此数值。`MarbleManager` 负责在弹珠逃脱时重置面板，因此它需要告知 `TiltBoard` 脚本在重置期间抑制陀螺仪功能。其他变量用于 UI 新增功能。`Persistent` 用于存储玩家的速度偏好。

4.  在 `Start` 函数中，识别并赋值两个变量的值：

```
    slider = aCSpeed.GetComponent();
    persistent = GameObject.FindWithTag("Holder").GetComponent();
    ```

5.  同样在 `Start` 函数中，添加以下代码：

```
    if (SystemInfo.supportsGyroscope) {// check for acceleromter support
    Input.gyro.enabled = true; // enable hte acceleromter
    gyroEnabled = true;
    aCButton.SetActive(true); // show the toggle for acc/drag
    aCSpeed.SetActive(true); // show the speed slider
    GetACInfo(); // update the speed variable
    }
    else aCButton.SetActive(false);
    ```

在这段代码中，你首先检查设备是否支持陀螺仪。如果支持，则启用它。接着，你设置用于跟踪当前倾斜功能状态的变量，然后显示仅在陀螺仪功能存在时才可见的 UI 控件。最后，你将滑块值更新为 `Persistent` 脚本中存储的值。设置倾斜的代码相当直接。请注意，旋转方向始终设置为 0。`allowTilt` 标志用于面板重置期间，而 `gyroEnabled` 标志用于过滤倾斜方法。

6.  在 `Update` 函数中，添加以下代码：

```
    if (!allowTilt || !gyroEnabled) return;
    xRotation += -Input.gyro.rotationRateUnbiased.x * speed;
    yRotation += -Input.gyro.rotationRateUnbiased.y * speed;
    transform.eulerAngles = new Vector3(xRotation, 0, yRotation);
    ```

现在，你将创建三个支持 UI 并管理数据的函数。第一个函数管理倾斜方法。

7.  添加以下函数：

```
    // gyroscope ***
    public void ToggleGyroscope (bool state) {
    gyroEnabled = state;
    aCSpeed.SetActive(state); // if ac is on, show the slider
    persistent.gyroEnabled = gyroEnabled; // update enabled state
    }
    ```

8.  添加管理灵敏度的函数：

```
    // gyroscope ***
    public void UpdateSpeed (float newSpeed) {
    speed = newSpeed;
    persistent.speed = speed; // update stored setting
    }
    ```

9.  添加在启动时获取数据的函数：

```
    // gyroscope ***
    void GetACInfo () {
    speed = persistent.speed; // get stored setting
    gyroEnabled = persistent.gyroEnabled;
    slider.value = speed; // update the slider
    }
    ```

请注意，你也在跟踪倾斜功能的当前状态。

下一部分将完成其他脚本中的功能：

1.  打开 `Persistent` 脚本。

2.  添加以下变量：

```
    //gyroscope ***
    internal float speed = .065f; // sensistivity adjustment
    internal bool gyroEnabled ; // ac enabled state
    ```

3.  保存脚本。

4.  打开 `BoardManager` 脚本并添加以下变量：

```
    public TiltBoard tiltBoard; // gyroscope ***
    ```

5.  在 `Update` 函数中，`tiltBoard.UpdateBoard()` 行下方，添加以下代码：

```
    tiltBoard.allowTilt = true; // gyroscope ***
    ```

6.  在 `StartBoardReset` 函数中，`resetBoard = true` 行下方，添加以下代码：

```
    tiltBoard.allowTilt = false; // gyroscope ***
    ```

7.  保存脚本。

8.  打开 `PathCellManager` 脚本。

9.  在 `ProcessWinner` 函数中，`marbleManager.repressInput = true` 行下方，添加以下代码：

```
    Input.gyro.enabled = false; // gyroscope ***
    ```

10. 保存脚本。

接下来，你将添加新的 UI 元素。为了加快速度，你可以从 Unity 包中导入这些元素，并完成它们与代码的连接：

1.  打开 `Board Level` 场景。

2.  导入 `GyroscopeUI.unitypackage` 包。

3.  在 `Prefabs` 文件夹中找到 `Gyroscope Group`，并将其拖入 `Game Level GUI` 的 `Canvas` 中。

## 构建与测试

4.  在`Gyroscope Group`中选择`Toggle AC`对象，并在`On Value Changed`事件中将`Board Group`指定为`Object`。

5.  将函数设置为`TiltBoard` ➤ `ToggleGyroscope`。

6.  在`Gyroscope Group`中选择`AC Slider Speed`对象，并在`On Value Changed`事件中将`Board Group`指定为`Object`。

7.  将函数设置为`TiltBoard` ➤ `UpdateSpeed`。

8.  保存场景并保存项目。

现在，你将构建更新后的项目，并在你的 Windows 10 设备上测试新功能。本次测试使用了 Surface Pro 4，允许将构建部署到本地计算机。如果你要部署到安装 Visual Studio 不现实的设备，请选择`Device`并确保它通过 USB 线连接到你的开发计算机。

1.  再次从 Unity 创建构建。

2.  打开生成的 Visual Studio 解决方案，并从`Build`菜单中选择`Start Debugging`。

3.  点击`Play`，或按键盘上的`F5`键。Unity 加载屏幕出现，新更新的游戏被加载。

4.  通过打开和关闭陀螺仪切换按钮来测试游戏。请注意，当陀螺仪关闭时，你可以通过手指触摸和拖拽来倾斜面板。另请注意，没有光标。

5.  退出调试构建。

现在你已经了解了游戏机制在具有陀螺仪功能的设备上的工作方式，是时候考虑管理应用内和游戏内购买的问题了。

### 应用内购买

在本节中，你将探讨与应用内购买相关的实际问题。虽然你需要测试从外部来源进行购买，但你也需要考虑如果游戏出现故障，玩家的购买记录会发生什么情况。

#### 保存商店与游戏数据

在本节引言所描述的场景中，你已了解到通过 Windows 商店购买`tipCoins`、以及游戏内购买手推车（用于移动香蕉皮）和粉碎机（摧毁薄荷糖的守卫角色）时可能存在的潜在问题。

在网络游戏中，尤其是多人游戏，你会将玩家数据存储在服务器上，这样玩家就能登录并从不同设备运行游戏。尽管许多服务（如 Microsoft Azure）提供云服务，但服务器数据存储超出了本书的讨论范围。

虽然不如服务器上的数据存储灵活，但你可以将数据存储在应用部署的本地设备上。Unity 的`PlayerPrefs`允许你以一种普通休闲玩家不易破解的格式存储数据。Windows 商店应用也具备写入漫游数据的能力，这些数据会在你的设备之间同步，不过这超出了本书的讨论范围，因为它并未集成到 Unity 中。

`PlayerPrefs`易于更新，但重要的是要知道，只有当你调用`PlayerPrefs.Save()`或应用程序正常退出（非崩溃）时，它们才会被写回磁盘。最好显式保存这些值，以防止数据丢失（以及玩家的愤怒）。

在开始编写保存和加载功能代码之前，你将接触到一个稍微高级的话题。虽然涉及购买的大部分代码都位于`StoreManager`和`Persistent`脚本中，但这些变量会被多个脚本访问和更新。这里的风险在于，理论上你可能会在较早的调用更改值之前，就更改了这些值。

为了防止这种情况发生，你将创建主要变量（当前为字段）的副本，这些副本将成为属性。属性为你提供了一种略有不同的方式来处理对变量的访问。首先要做的是将三个主要变量设置为`private`。现在，其他脚本只能通过它们对应的属性的`get`和`set`访问器（方法）来访问它们。请注意，属性名称使用字段名称，并将首字母改为大写，以保持清晰，不过你会发现 Unity 对其属性名称使用了非标准的 C# 命名约定。

1.  打开`Persistent`脚本。

2.  将`cash`、`wheelbarrows`和`candyCrushers`变量更改为`private`：

```csharp
    private float cash;
    private int wheelbarrows = 0; // 可用的香蕉搬运器
    private int candyCrushers = 0; // 可用的薄荷粉碎机
```

3.  在原始变量下方，创建`Cash`属性：

```csharp
    public float Cash {
    get {
    return cash;
    }
    set {
    cash = value;
    PlayerPrefs.SetFloat("cash", Cash);
    }
    }
```

使用`get`时，会立即返回现在为`private`的`cash`的值。要更改它，通过`set`发送的值会立即分配给私有的`cash`。接下来，你将通过`PlayerPrefs`将值保存到设备。有关`PlayerPrefs`的更多信息，请务必查看 Unity 文档。这里需要说明它们具体保存在哪里。

4.  创建`Wheelbarrows`属性：

```csharp
    public int Wheelbarrows {
    get {
    return wheelbarrows;
    }
    set {
    wheelbarrows = value;
    PlayerPrefs.SetInt("wheelbarrows", Wheelbarrows);
    }
    }
```

5.  创建`CandyCrushers`属性：

```csharp
    public int CandyCrushers {
    get {
    return candyCrushers;
    }
    set {
    candyCrushers = value;
    PlayerPrefs.SetInt("candycrushers", CandyCrushers);
    }
    }
```

在`CalculateWinCash`函数中，每次玩家完成游戏/关卡时，你都将保存这三个重要值。

6.  在`CalculateWinCash`函数中，在`Cash = Cash + winCash`这一行下方，添加以下内容：

```csharp
    //用户可能有更多积分，但关卡
    //也已结束，保存他们当前的设置
    SaveSettings();
```

`SaveSettings`函数非常简单。这会强制更新包含玩家偏好的文件。请注意，在发生此操作之前，你的偏好设置不会被保存！

7.  当调用`SaveSettings`时，将玩家偏好设置保存到磁盘：

```csharp
    //将玩家偏好设置保存到磁盘
    public void SaveSettings()  {
    //确保在调用此函数时保存设置（到磁盘）
    //Unity 会在正常退出时保存设置，但让我们确保
    //用户现在不会丢失购买内容。
    PlayerPrefs.Save();
    }
```

现在你将了解如何从磁盘检索属性。

1.  创建以下函数来加载存储的玩家偏好设置：

```csharp
    public void LoadSettings() {
    Cash = PlayerPrefs.GetFloat("cash", 0);
    Wheelbarrows = PlayerPrefs.GetInt("wheelbarrows", 0);
    CandyCrushers = PlayerPrefs.GetInt("candycrushers", 0);
    }
```

这些`PlayerPrefs`值存储在一个所谓的字典中。它只是一个键/值查找。你请求一个键（例如`wheelbarrows`），如果存在则返回对应的值，否则返回默认值 0。你需要在应用启动时加载已保存的数据。

2.  在`Awake`函数的`if`子句底部，添加以下内容：

```csharp
    //加载最后保存的值（如果存在）
    LoadSettings();
```

3.  保存脚本。现在，数据会在关卡完成时保存，但也应该在每次购买`tipCoins`、手推车和`candyCrushers`后保存。因为每次交易都会调用`TransactionComplete`，所以只需简单添加即可。

4.  打开`StoreManager`脚本。

5.  在`TransactionComplete`函数的顶部，添加以下内容，以确保我们在成功购买后立即保存硬币数量：

```csharp
    persistent.SaveSettings();
```

6.  保存脚本。

数据将很好地保存在本地设备上。接下来，你将研究一种使用“真实”货币测试购买`tipCoins`的实用方法。

#### 测试购买

此时，您需要测试来自外部来源的购买。您有两种选择。第一种可以使用模拟器，这需要修改 Windows 10 模拟器的代码来模拟真实购买。第二种通过 Windows 商店进行，正如您可能猜到的，这需要应用开发者许可证。

Windows 商店支持多种类型的应用内购买（IAP），涵盖消耗品（例如金币）、订阅等。您将在 Tiltboard 中实现应用内购买，以支持购买金币——一种消耗品。

集成应用内购买是一个有多种实现方法的问题。微软在其开发者文档中相当详尽地记录了此过程，并发布了从 Unity 实现此功能的源代码示例，地址为 [`https://github.com/Microsoft/unityplugins`](https://github.com/Microsoft/unityplugins) 。不过，更简单的是，Unity 已经添加了应用内购买支持，并且可以轻松扩展以支持其他平台。

要使用内置的应用内购买支持，您需要做几件事。首先，在项目中启用 IAP 服务。IAP 包可能已经安装，但您可能需要更新到较新版本。

提示

Unity IAP 由于服务于多个平台，因此会不断更新。Unity 建议保持最新版本，其服务中的对话框将帮助您完成此操作，但请务必在更新前备份您的项目，以确保您的自定义 IAP 代码不会被覆盖。

1.  从 **窗口** 菜单中，选择 **服务**（图 12-39）。

    ![A323847_1_En_12_Fig39_HTML.jpg](img/A323847_1_En_12_Fig39_HTML.jpg)

    图 12-39. 选择服务

2.  在出现的 **服务** 窗口中，创建一个 Unity 项目 ID——这通常是您的 Unity 用户 ID（图 12-40）。

    ![A323847_1_En_12_Fig40_HTML.jpg](img/A323847_1_En_12_Fig40_HTML.jpg)

    图 12-40. 创建 Unity 项目 ID

3.  点击以在 **应用内购买** 下开启 IAP（图 12-41）。

    ![A323847_1_En_12_Fig41_HTML.jpg](img/A323847_1_En_12_Fig41_HTML.jpg)

    图 12-41. 开启应用内购买

4.  点击 **启用** 按钮确认启用 IAP（图 12-42）。

    ![A323847_1_En_12_Fig42_HTML.jpg](img/A323847_1_En_12_Fig42_HTML.jpg)

    图 12-42. 确认应用内购买

5.  现在为您的应用选择年龄范围。Tiltboard 的目标用户不是 13 岁及以下儿童，因此该选项保持未激活状态（图 12-43）。

    ![A323847_1_En_12_Fig43_HTML.jpg](img/A323847_1_En_12_Fig43_HTML.jpg)

    图 12-43. 选择年龄范围 请注意系统会提示您关于《儿童在线隐私保护法》（COPPA）合规性的更改。这会影响可能根据 COPPA 合规性投放的广告，前提是您集成了广告网络（例如 Microsoft Ads）。

6.  如果 Unity 提示您有应用内购买库的更新，请点击 **导入** 或 **重新导入** 按钮（图 12-44）。

    ![A323847_1_En_12_Fig44_HTML.jpg](img/A323847_1_En_12_Fig44_HTML.jpg)

    图 12-44. 检查应用内购买库的更新

## 配置应用内购买名称

请遵循商店提交流程中关于在提交期间设置应用内购买的具体说明。必须遵循这些步骤，以确保它们与应用程序中配置的名称相匹配。

在 `Game Scripts ➤ WindowsStore/InAppPurchases` 文件中，您会注意到其中有一个 `Coin75` 及其特定的字符串。这个值需要在 Windows 商店中设置，并在我们的应用内购买 API 中定义。

1.  检查 `InAppPurchases` 脚本的内容。

    ```
    public class InAppPurchases
    {
    //注意字符串右侧是需要注册到商店的内容
    public const string Coins75 = "75.Coins";
    }
    ```

2.  请注意，在 `InAppPurchaseManager` 脚本的 `InitializeIAP` 方法中，您让系统知道您拥有的 IAP：

    ```
    // 定义产品
    builder.AddProduct(InAppPurchases.Coins75, ProductType.Consumable, new IDs
    {
    {InAppPurchases.Coins75, WindowsStore.Name}
    });
    ```

3.  如果您要添加更多购买类型（例如，解锁新的关卡包），您可以执行如下操作：

    ```
    builder.AddProduct("LevelPack1", ProductType.NonConsumable, new IDs
    {
    //您希望用户购买以解锁新关卡的某个关卡包
    {"LevelPack1", WindowsStore.Name}
    });
    ```

4.  文件中还有两个其他区域需要特别提及。如果用户重新安装应用程序，当前计算机不会立即知道该用户已进行的购买。当用户运行应用程序时，这些购买将被恢复。您必须处理这种情况，代码中已经包含了处理逻辑。

    ```
    public PurchaseProcessingResult ProcessPurchase(PurchaseEventArgs e){
    //......
    //如果他们购买了现金，增加金额并保存
    if (String.Equals(e.purchasedProduct.definition.id, InAppPurchases.Coins75, StringComparison.Ordinal))    {
    Persistent.instance.Cash += 75;
    //确保这些被保存
    Persistent.instance.SaveSettings();
    }
    }
    ```

## 模拟购买

为了对购买流程进行本地化测试，您需要使用内置的模拟器。模拟器允许您在开发时在本地模拟应用内购买，而无需访问 Windows 商店。这使您能够强制生成不同的结果代码用于测试，例如成功和失败。

1.  打开 `Game Scripts ➤ WindowsStore ➤ InAppPurchaseManager` 脚本，并导航到 `InitializeIAP` 方法。

2.  在该方法中，将以下代码行更改为 `true`，以启用应用内购买的模拟系统。

    ```
    //*************************************
    // 在构建发布包之前必须移除这行代码，
    // 否则您将无法进行真实的应用内购买。
    //*************************************
    builder.Configure().useMockBillingSystem = true;
    ```

3.  保存脚本。

重要！

在发布您的应用程序之前，必须将此值 `useMockBillingSystem` 设置为 `false`，否则认证将失败。

在调试时尝试应用内购买时，运行模拟器将得到如图 12-45 所示的结果。

![A323847_1_En_12_Fig45_HTML.jpg](img/A323847_1_En_12_Fig45_HTML.jpg)

图 12-45. 调试时来自模拟器的消息

## 做出承诺

测试应用内购买的第二个选项是将开发者构建版本上传到 Windows 商店。在此之前，您需要注册为应用开发者。开发者帐户允许您向 Microsoft 市场（包括 Windows 商店、Office 商店和 Azure 市场）提交应用和加载项。但是，在您的设备上开发和测试应用程序并不需要开发者帐户，只需要一个免费的开发者许可证。请注意 Visual Studio 中的区别，它允许您通过 `项目 ➤ 商店` 菜单进行注册，特别是当您在 Visual Studio 中打开一个通用 Windows 应用程序项目时（否则，`项目 ➤ 商店` 菜单选项将不可见，因为它是上下文相关的）。参见图 12-46。

![A323847_1_En_12_Fig46_HTML.jpg](img/A323847_1_En_12_Fig46_HTML.jpg)

图 12-46. 从 Visual Studio 内部注册开发者帐户

## 获取开发者帐户

目前，个人开发者需一次性支付 19 美元，公司则需支付 99 美元。要注册成为开发者并了解更多关于通用 Windows 平台的信息，您可以访问 [`https://developer.microsoft.com`](https://developer.microsoft.com) 并点击“立即注册”链接。在那里，您将了解到注册过程中的预期事项以及必须提供的信息。系统会要求您输入联系信息、选择发布者显示名称，并提供一种付款方式。

要正式开始注册流程，您必须使用要与开发者帐户关联的 [Microsoft 帐户](https://go.microsoft.com/fwlink/p/?LinkID=254486) 登录。如果您还没有 Microsoft 帐户，系统会提供一个创建帐户的链接。如果您在 Unity 安装之外还下载了 Visual Studio 组件，那么您可能已经被要求创建 Microsoft 帐户了。

点击下一个“立即注册”提示后，您将被引导至 Microsoft 开发人员中心网关，您需要在此处登录或创建一个新帐户。如果您创建了新帐户，则必须返回 Microsoft 开发人员中心网关才能继续。该流程有详细文档说明，但此处也概述如下：

1.  访问 [`https://develop.microsoft.com`](https://develop.microsoft.com)，或者在 Visual Studio 中打开 UWP 应用程序时（如上一节所示），从 Visual Studio 中选择“打开开发者帐户”。
2.  点击左侧栏中的“Windows 应用”。
3.  点击“开始使用”。
4.  在“注册为应用开发者”中，选择“立即注册”。您将被引导至 Windows 开发人员中心，并要求使用您想要关联应用开发者帐户的帐户登录。然后，您将进入购买页面。
5.  选择您的帐户类型：个人或公司。大多数小型开发者选择“个人”，因为公司帐户需要额外费用（99 美元）和业务验证。请通过以下提示中的链接研究帐户类型，并选择最适合您的类型。
6.  提供发布者显示名称。提示：此时点击“了解更多”链接是个好主意。它将带您访问 [`https://msdn.microsoft.com/windows/uwp/publish/opening-a-developer-account#the-account-signup-process`](https://msdn.microsoft.com/windows/uwp/publish/opening-a-developer-account#the-account-signup-process)，在那里您可以获得关于开发者帐户的更深入信息。如果您当前不在线，关于发布者显示名称的段落如下：
    > 输入您希望使用的发布者显示名称（50 个字符或更少）。请注意，如果您输入的名称已被他人选用，或者似乎他人有权使用该名称，我们将不允许您选择该名称。对于公司帐户，发布者显示名称必须是您组织的注册企业名称或商号。请谨慎选择，因为客户在浏览时会看到此名称，并会通过此名称了解您的应用。
7.  返回注册页面，填写您的联系信息。
8.  支付一次性注册费（不允许使用预付信用卡）。通过许多学校名为 DreamSpark 的项目，学生可能可以获得 Windows 应用商店令牌来抵消此费用。参加 Microsoft BizSpark 项目的人也可能在其权益下获得此令牌。
9.  在下一个屏幕上，阅读并接受应用开发者协议的条款和条件。
10. 选中复选框以表明您已阅读并接受条款。
11. 点击“完成”以确认购买。

您将被引导至您的帐户页面，其中状态将显示为“正在处理”。然后，您将收到一封电子邮件，您必须回复该邮件以确认电子邮件地址正确无误。

回复邮件后，您的开发者帐户状态应变为“活跃”！

## 打包 UWP 应用

要测试或提交您的应用，您必须首先在 Visual Studio 中选择“创建应用包”来打包它。此过程将创建一个 `appxupload` 文件以发送到 Windows 应用商店，或创建一个可通过双击安装（旁加载）到其他机器上的 `appxbundle` 文件。您将创建 `appxupload` 文件以发送到商店。

1.  确保在 Visual Studio 中选中了“Tipboard Teaser 通用 Windows”项目（图 12-47）。
    ![A323847_1_En_12_Fig47_HTML.jpg](img/A323847_1_En_12_Fig47_HTML.jpg)
    图 12-47. 在 Visual Studio 中选择项目
2.  如果您要在本地机器上构建运行，请选择 `x64`（如果您知道自己在 32 位机器上运行，请选择 `x86`）。
3.  选择“项目” ➤ “商店” ➤ “创建应用包”，以告知 Visual Studio 创建一个可以安装到设备上的包（图 12-48）。
    ![A323847_1_En_12_Fig48_HTML.jpg](img/A323847_1_En_12_Fig48_HTML.jpg)
    图 12-48. 创建可安装到设备上的包 如果您想分发此应用，最终需要将此包上传到 Windows 应用商店。
4.  在下一个屏幕上选择“是”，确认您要构建包。
5.  为您的应用程序输入一个名称（图 12-49）。
    ![A323847_1_En_12_Fig49_HTML.jpg](img/A323847_1_En_12_Fig49_HTML.jpg)
    图 12-49. 在 Windows 应用商店中保留应用名称 该名称必须唯一。点击“保留”，系统将为您处理并保留该应用程序名称。在未使用的名称被释放回可用状态之前，您有一年的时间来发布您的应用程序。
6.  从“现有应用名称”列表中选择您的应用程序，然后点击“下一步”（图 12-50）。
    ![A323847_1_En_12_Fig50_HTML.jpg](img/A323847_1_En_12_Fig50_HTML.jpg)
    图 12-50. 从您保留的名称列表中选择一个名称
7.  在图 12-51 所示的对话框中，选择以下选项以针对多个平台进行构建。
    ![A323847_1_En_12_Fig51_HTML.jpg](img/A323847_1_En_12_Fig51_HTML.jpg)
    图 12-51. 配置包 这将创建您的应用程序的多个构建版本，可在 32 位、64 位和 `ARM` 处理器上运行。如果您知道目前仅在 32 位机器上运行，则仅选择 32 位。
8.  选择或接受构建包的位置（图 12-51，1）。
9.  选择 `Master x86`（图 12-51，2）。
10. 选择 `Master x64`（图 12-51，3）。
11. 选择 `Master ARM`（图 12-51，4）。完成后，您要么会在 Visual Studio 中看到需要解决的错误（这应该很少见），要么会看到完成对话框。
12. 点击“输出位置”的链接（图 12-52）。
    ![A323847_1_En_12_Fig52_HTML.jpg](img/A323847_1_En_12_Fig52_HTML.jpg)
    图 12-52. 选择输出位置 稍后提交到商店时需要用到它。

生成的位置现在应该有一个 `.appxupload` 文件，您可以将其上传到 Windows 应用商店（图 12-53）。
![A323847_1_En_12_Fig53_HTML.jpg](img/A323847_1_En_12_Fig53_HTML.jpg)
图 12-53. 生成的 `appxupload` 文件

您可能已经注意到，在前面的对话框中，有“启动 Windows 应用认证工具包”。Microsoft 建议您点击它并阅读下一节内容。

## Windows 应用认证套件

在将应用提交到商店进行测试、购买、免费获取或获得 Windows 认证之前，您应安装并运行 `Windows 应用认证套件` (`WACK`)。这有助于您在提交认证之前，在本地进行验证和测试。由于您使用的是 Visual Studio，因此在创建应用包时即可运行 `Windows 应用认证套件`。

先决条件如下：
*   您必须安装并运行已安装 `Windows 10 SDK` 的 `Windows 10`。
*   您必须拥有计算机的有效开发人员许可证（如果您已完成“创建应用包”流程，则已满足此条件）。

现在，您将通过交互方式使用 `Windows 应用认证套件` 来验证您的 Windows 应用。

1.  您可以在上一步完成包创建后，通过单击“启动 `Windows 应用认证工具包`”来运行 `WACK`；如果这样操作，则可以跳过步骤 2。
2.  从“开始”菜单中，搜索“应用”，找到“Windows 工具包”，然后单击“`Windows 应用认证工具包`”。
    1.  在 `Windows 应用认证套件` 中，选择要执行的验证类别；在此情况下，选择“`验证 Windows 应用`”。
    2.  直接浏览到您正在测试的应用，或从 UI 的列表中选择该应用。

### 首次运行 Windows 应用认证套件

1.  首次运行 Windows 应用认证套件时，UI 会列出您计算机上安装的所有 Windows 应用。下次运行认证套件时，UI 将显示您最近验证过的 Windows 应用。如果您要测试的应用未列出，可以单击“我的应用未列出”以获取系统上安装的所有应用的完整列表。

2.  输入或选择要测试的应用后，单击“下一步”。在下一个屏幕上，您将看到与您正在测试的应用类型相对应的测试工作流。如果列表中的某个测试呈灰色显示，则该测试不适用于您的环境。例如，如果您在 Windows 7 上测试 Windows 10 应用，则只有静态测试会应用于该工作流。请注意，Windows 商店可能会应用此工作流中的所有测试。

3.  选择要运行的测试，然后单击“下一步”。如果不确定，请保持全部选中状态（图 12-54）。

    ![A323847_1_En_12_Fig54_HTML.jpg](img/A323847_1_En_12_Fig54_HTML.jpg)
    *图 12-54. 选择要运行的测试*

4.  测试开始运行后，请勿操作计算机，直至测试完成（图 12-55）。

    ![A323847_1_En_12_Fig55_HTML.jpg](img/A323847_1_En_12_Fig55_HTML.jpg)
    *图 12-55. 测试进度报告 这可能需要几分钟时间。*

5.  在测试后的提示符处，输入要保存测试报告的文件夹路径。Windows 应用认证套件开始验证应用。请注意，包含 `&` 符号的路径可能导致失败。Windows 应用认证套件会创建一个 HTML 文件以及一个 XML 报告，并将其保存在您指定的文件夹中。

    如果报告显示成功，则无需进一步操作。如果失败，如图 12-56 所示，则需要通过单击链接查看结果并确定错误原因来执行进一步操作。听起来很简单，但请在网上搜索您可能遇到的相同错误。另外，请仔细检查您是否创建了 `Master` 版本（而不是 `Release` 或 `Debug` 版本）。

    ![A323847_1_En_12_Fig56_HTML.jpg](img/A323847_1_En_12_Fig56_HTML.jpg)
    *图 12-56. 失败的结果*

## 上传到 Windows 商店

接下来，您需要将应用程序发送到 Windows 商店。此过程假定您已获得一个开发人员帐户，该帐户使您能够发布到 Windows 商店。

下一步是上下文相关的，需要选中此项目。

1.  确保您已打开 Visual Studio 并突出显示您的通用 Windows 项目（图 12-57）。

    ![A323847_1_En_12_Fig57_HTML.jpg](img/A323847_1_En_12_Fig57_HTML.jpg)
    *图 12-57. 在 Visual Studio 的解决方案资源管理器中再次选中的项目*

2.  在 Visual Studio 中，选择“项目” ➤ “商店” ➤ “上传应用包”（图 12-58）。

    ![A323847_1_En_12_Fig58_HTML.jpg](img/A323847_1_En_12_Fig58_HTML.jpg)
    *图 12-58. 上传应用包 这将启动您的 Web 浏览器，并转到专门针对您已预留的应用名称的 Windows 开发中心。*

3.  单击“开始提交”按钮（图 12-59）。

    ![A323847_1_En_12_Fig59_HTML.jpg](img/A323847_1_En_12_Fig59_HTML.jpg)
    *图 12-59. 开始提交*

4.  在继续之前，请花点时间注意右上角的通知图标（图 12-60）。

    ![A323847_1_En_12_Fig60_HTML.jpg](img/A323847_1_En_12_Fig60_HTML.jpg)
    *图 12-60. 检查通知图标 当您的应用程序发布后，它将包含信息和有用的提示。*

您需要为您的游戏填写许多部分（图 12-61）。

![A323847_1_En_12_Fig61_HTML.jpg](img/A323847_1_En_12_Fig61_HTML.jpg)
*图 12-61. 需要填写的部分*

在“定价和可用性”中（图 12-62），您将为您的应用程序设置价格以及可用的国家/地区。选择多个国家/地区可以扩大您的市场，但可能会增加商店的审批时间。Tipboard Teaser 被标记为“免费”且“无免费试用”，但如果您想将其设为付费应用，您可以允许玩家拥有免费试用期。

![A323847_1_En_12_Fig62_HTML.jpg](img/A323847_1_En_12_Fig62_HTML.jpg)
*图 12-62. 设置定价和可用性*

这里值得一提的是“分发和可见性”部分。您可以在应用获得批准后使其在商店中可见，或者选择不公开。这样，您可以将应用程序的 URL 发送给用户，他们可以在您进行更大规模发布之前安装并使用真实的应用内购买进行测试。这通常被称为软启动。

提交的“属性”部分用于指定应用程序的类别和任何系统要求（图 12-63）。Tipboard Teaser 是一款面向家庭和儿童的游戏。

![A323847_1_En_12_Fig63_HTML.jpg](img/A323847_1_En_12_Fig63_HTML.jpg)
*图 12-63. 设置类别和系统要求*

Tipboard Teaser 支持触控、键盘、操纵杆和鼠标，因此您可以添加“推荐硬件”条目（图 12-64）。

![A323847_1_En_12_Fig64_HTML.jpg](img/A323847_1_En_12_Fig64_HTML.jpg)
*图 12-64. 交互式硬件最低要求和需求*

下一个类别“年龄分级”将引导您回答一些问题，以确定您游戏的分级（图 12-65）。

![A323847_1_En_12_Fig65_HTML.jpg](img/A323847_1_En_12_Fig65_HTML.jpg)
*图 12-65. 开始年龄分级流程*

完成后，您将获得跨多个国家/地区使用的各种分级组织分配的年龄分级，以确定您应用程序的适当受众（图 12-66）。在继续之前，您需要查看结果。

![A323847_1_En_12_Fig66_HTML.jpg](img/A323847_1_En_12_Fig66_HTML.jpg)
*图 12-66. 生成的分级*

“包”部分用于上传生成的 `appxupload` 文件。

1.  导航至执行“为 Windows 商店生成”部分时生成“创建应用包”输出的文件夹。

2.  在其中找到 `appxupload` 文件，并将其拖入网页浏览器以进行上传（图 12-67）。

    ![A323847_1_En_12_Fig67_HTML.jpg](img/A323847_1_En_12_Fig67_HTML.jpg)
    *图 12-67. 将包拖入浏览器 等待片刻，让上传处理完成。你必须使用 `appxupload` 文件，而不是 `appx` 或其他类型的文件。确保只上传 `Master` 构建版本，因为 `Release` 构建版本中仍会包含 Unity 分析器代码。*

3.  为你的应用程序选择适当的设备系列。

    **提示板趣题**已在桌面和移动设备系列上经过测试（图 12-68）。不过，它也可以轻松地在 Xbox 或 HoloLens 上进行测试（也有 HoloLens 模拟器可用于测试）。

    ![A323847_1_En_12_Fig68_HTML.jpg](img/A323847_1_En_12_Fig68_HTML.jpg)
    *图 12-68. 选择适当的设备系列*

“商店列表”部分是你为游戏创建良好描述的地方。创建良好的描述是一项极其重要的任务。可以随意查看其他成功游戏的描述，从中获取灵感。构思一个引人入胜的描述是一门艺术，需要认真思考。

此部分也是你需要截取屏幕截图的地方。Windows 有一个截图工具，你可以用它来截取屏幕截图（在开始屏幕中搜索即可）。此外，你还可以从 Visual Studio 启动模拟器，并使用模拟器截取屏幕截图。模拟器可以从 Visual Studio 启动，其侧边栏有一个用于截取屏幕截图的工具栏，这些截图可用于上传到商店（图 12-69）。

![A323847_1_En_12_Fig69_HTML.jpg](img/A323847_1_En_12_Fig69_HTML.jpg)
*图 12-69. 使用模拟器截取屏幕截图*

在网页浏览器的左侧栏中，有一个“加载项”部分。这是需要配置应用内购买的地方（图 12-70）。

1.  点击“加载项”选项，然后点击创建新的加载项。你的应用内购买项目是 75 个提示币，这是一个消耗品，意味着玩家可以将其用完。

2.  将其选择为“开发人员管理的消耗品”，并确保指定与“游戏脚本” ➤ “Windows 商店” ➤ “应用内购买”中使用的名称相同，此处为 `75.Coins`。在撰写本文时，Unity 不支持“商店管理的消耗品”，因此请确保你选择了“开发人员管理的”。

3.  完成后，检查你的认证信息，如果一切正常，点击“提交到商店”。将显示你的若干设置列表（图 12-71）。

![A323847_1_En_12_Fig71_HTML.jpg](img/A323847_1_En_12_Fig71_HTML.jpg)

图 12-71.

# 应用设置的简要摘要

![A323847_1_En_12_Fig70_HTML.jpg](img/A323847_1_En_12_Fig70_HTML.jpg)

图 12-70.

选择“开发人员管理的消耗品”

你可以当时就查看进度，或者等待一封通知你提交已获批准的电子邮件（图 12-72）。

![A323847_1_En_12_Fig72_HTML.jpg](img/A323847_1_En_12_Fig72_HTML.jpg)

图 12-72.

提交批准进度报告

认证完成后，你的应用程序就会出现在 Windows 商店中（图 12-73）。它将类似于下图所示，显示了`提示板趣题`以及支持的 x86、x64 和 ARM 平台。它还显示了 Windows 10 最低版本——这与你用于在 Visual Studio 中构建应用程序的 Windows 10 SDK 相关联。

![A323847_1_En_12_Fig73_HTML.jpg](img/A323847_1_En_12_Fig73_HTML.jpg)

图 12-73.

Windows 商店中已批准的提交

## 盈利

如果你对盈利方式感到好奇，你会发现目前有四种流行的通过应用赚钱的方法。第一种是在 Windows 商店中直接出售应用。价格从 99 美分到几美元不等是常态，但最近，许多开发者选择免费提供游戏，并通过应用内购买或广告来赚钱。你已经对 IAP 进行了测试，现在是时候看看游戏内广告了。基本上有两种类型：横幅广告和插页式视频广告。要使用这两种类型中的任何一种，你必须访问 Windows 开发人员中心，搜索 Microsoft Store Services SDK，并将其安装到你的开发机器上。它包含了 Visual Studio 所需的库和工具，让你能够向通用 Windows 平台 (UWP) 应用添加广告。

1.  如果 Visual Studio 正在运行，请将其关闭。

2.  下载并安装 Microsoft Store Services SDK。

安装完成后，它将在你每次更新 Visual Studio 时自动更新。始终确保你拥有两者的最新版本，并且版本匹配。

提示

为了获得可观的收入，你可能希望利用你的开发人员中心仪表板。它将使你能够轻松运行 A/B 测试、记录和评估结果。这超出了本书的范围，但在开发人员中心有详细文档说明，当你处于开发者职业生涯的那个阶段时，值得研究一下。

横幅广告要求你设计应用，使得广告不会干扰你的游戏或其 UI。由于你的小提示谜题游戏已经相当拥挤，你将不会尝试这种广告。横幅广告的编码需要大量使用 XAML 和布局编码，这超出了本书的范围。如果你熟悉并擅长 XAML，可以随意尝试横幅广告。像往常一样，它们在开发人员中心文档中有详细说明。

插页式视频广告比横幅广告更容易管理，因为它们使用整个屏幕，因此无需进行位置编码。插页式意味着它们在场景、关卡或其他逻辑断点之间运行，或者由玩家选择运行。作为开发者，由你决定它们出现的位置和频率，或者玩家可以访问它们的频率。Unity 有一个简单的系统用于添加 Unity 管理的视频广告，但不幸的是，它尚不支持 Windows 商店。

你可能已经猜到，视频广告在开发人员中心也有详细文档说明。它们有两种基本功能类型。付费墙广告通常插入在关卡或场景之间。玩家必须先观看它们，才能获得下一关的奖励。这是两种视频广告中较为被动的一种，但可以设置为允许玩家花费一些提示币来缩短视频时间，从而回到游戏。

对于基于奖励的广告，你通常让玩家按需访问它们，并且作为观看的回报，玩家会获得某种奖励。由于玩家可以主动追求奖励，你需要设置一个限制，规定他们可以这样做多少次以及多久一次。

由于时间限制，我们无法提供测试 Windows 10 广告的逐步流程。有关此主题的更多信息，请访问 Windows 开发人员中心，并在“盈利”部分搜索插页式广告。

## 退出应用

Windows 应用商店应用将退出权交给用户。建议不允许应用自行关闭。所有 Windows 应用商店应用均由用户关闭窗口来退出。在手机上，当应用处于根页面时，点击返回键会关闭应用，这是预期行为。在桌面上，用户会点击右上角的 X 来关闭应用。如果应用已被暂停，操作系统会决定关闭它以释放资源。

既然退出按钮已无用处，你应将其移除并替换为有用的功能。这个空位很适合放置更深入的游戏说明入口，而且现在它也能灵活适配使用游戏手柄的设备。

1.  在 Unity 中打开开始菜单，停用退出按钮（你可能希望为独立构建保留它）。

2.  从第 12 章的 Assets 文件夹中导入 `NewInstructions.unitypackage`。

3.  将“更多按钮”预制体拖入开始菜单。

4.  保存场景，点击播放，并通过鼠标、触摸或虚拟回车键（针对游戏手柄）测试新说明和退出功能。

## 暂停应用

当用户切换到其他应用时（任何 Windows 10 设备都可能发生此事件），你的应用会被暂停。Unity 提供了 `OnApplicationPause(bool paused)` 事件。如果找到该代码，它会调用它。你将利用此事件在应用被外部中断时暂停应用。你已在游戏中实现了暂停功能，此处将非常相似。

1.  从第 12 章的 Assets 文件夹中导入 `PauseApp.Unitypackage`。该包包含一个新的 Canvas，上面有一个用于阻止意外输入的遮罩面板，以及一个在暂停触发后用于恢复的按钮。

2.  打开游戏关卡场景。开始菜单和商店关卡已在等待用户输入，因此无需暂停功能。

3.  将 `PauseScreen` 预制体拖入场景。

4.  从 `Game Scripts/WindowsStore` 中打开 `ScreenManager` 并检查代码。

这里唯一需要处理的情况是 `OnApplicationPause(true)` 发生时。即暂停被触发时。当用户准备好重新加入游戏时，他点击或轻触新屏幕覆盖层上的暂停按钮，或者按 Escape 键或返回键（在手机或游戏手柄上）。这两种操作都由输入管理器映射到 Escape 键。

以下是针对各种暂停场景所采取操作的概要。暂停后，仅通过接受用户输入（点击屏幕上的暂停按钮或按 Escape/返回键）来处理恢复：

*   游戏首次加载 ➤ Unity 调用 `OnApplicationPause(false)` ➤ 不执行任何操作

*   按下 Escape 键且未暂停 ➤ `Pause()`

*   应用失去焦点 ➤ Unity 调用 `OnApplicationPause(true)` ➤ `Pause()`

*   焦点回到应用 ➤ Unity 调用 `OnApplicationPause(false)` ➤ 不执行任何操作

*   按下 Escape/返回键/暂停按钮且已暂停 ➤ `Resume()`

通常，应用会显示一个暂停屏幕，这不过是一个覆盖 Canvas（用于阻止用户输入），中间有一个按钮（用于恢复游戏）。与你为玩家整理香蕉皮时创建的暂停类似，你将通过将时间缩放设置为 0 来停止时间：

```
public void Pause(){
// 将游戏的时间缩放设置为 0 以暂停
originalTimeScale = Time.timeScale;
Time.timeScale = 0;
paused = true;
Paused.SetActive(paused);
}
```

请注意，在暂停时间之前，你将当前时间缩放保存在 `originalTimeScale` 中。这样，如果你的玩家已经处于移动香蕉皮的暂停模式，将恢复正确的时间缩放。

ScreenManager 的暂停代码还必须激活导入的 Canvas 对象。由于该对象在启动时被停用，无法通过 `GameObject.Find` 识别。因此，在这种情况下，你必须在层级视图中手动分配 Canvas。

你已经在第 10 章和第 11 章中设置了好几个按钮点击事件，因此将暂停按钮连接到 `Resume()` 函数将很容易：

1.  选择暂停按钮并添加一个新的 Button OnClick 事件。

2.  将 ScreenManager（ScreenManager 脚本所在位置）指定为对象。

3.  选择 ScreenManager 的 `Resume()` 函数。

现在，当按钮被点击时，`Resume()` 方法会将 `Time.timeScale` 恢复为原始值，并禁用 Canvas。

在此实例中，你能够禁用 Canvas 并手动设置对其的引用，以便稍后需要激活时能找到它。在某些情况下，这不是一个选项，会使常规编辑变得痛苦。一个专业技巧是，你可以将 Canvas 分配到不同的层，并通过 Unity 右上角的层下拉菜单在编辑器中仅隐藏该层。此方法通常用于 HUD GUI 元素，因为它们会自动位于 GUI 层。

## 清理未使用的代码

在本书的编写过程中，你创建了许多新脚本。由于你在多个章节中基于其中一些脚本进行了构建，除少数例外，默认的空 `Start` 和 `Update` 函数被保留以供将来使用。但现在，随着代码的最终确定，你需要遍历并删除任何空函数，尤其是 `Update`，因为它每帧都会被检查。考虑到这一点，一旦你创建自己的脚本，最佳实践是从永远不会使用它们的脚本中删除默认的空 `Start` 和 `Update` 函数。废弃的代码则不那么直接。你可能希望在删除之前将其存档在某处，以便在其他项目中使用。

在遍历脚本时，请随意删除已注释掉的旧代码。它不会造成性能影响，但会使你的代码更整洁、更易读。

具有空 `Start` 和/或 `Update` 函数的脚本列表如下：

*   `BaseCells.cs`
*   `BoardManager.cs`
*   `ColliderSwitch.cs`
*   `Crusher.cs`
*   `DeathZoneReset.cs`
*   `GameManager.cs`
*   `GridManager.cs`
*   `HotSpotBooster.cs`
*   `Neutralizer.cs`
*   `PathCells.cs`
*   `PathLister.cs`
*   `PortalHopper.cs`
*   `Rotator.cs`
*   `SimplePool.cs`
*   `StoreManager.cs`
*   `WaypointManager.cs`

### 在 Windows 10 手机上测试

如果你想在物理设备（如 Windows 10 手机）上测试游戏，需要遵循几个不同的步骤。与你的开发机器一样，如果要进行调试，设备必须设置为调试模式。否则，你可以像之前那样，在 `Visual Studio` 中选择 `Release` 或 `Master` 作为生成配置。

1.  在手机上找到开发者设置：设置 ➤ 更新和安全，然后选择“针对开发人员”。提示 在任务栏的 Cortana 搜索框中输入“开发者设置”。
2.  启用开发人员模式。
3.  使用 USB 数据线连接设备。
4.  在 `Visual Studio` 中，转到“开始调试”按钮旁边的调试目标下拉菜单。
5.  选择“设备”，告诉 `Visual Studio` 将应用部署到已连接的手机。“设备”会将应用部署到通过 USB 连接的设备。该设备必须已进行开发人员解锁（参见步骤 1）。
6.  在“调试”旁边，如果尚未显示 `ARM`，请选择它。
7.  按 `F5` 键，或从“调试”菜单中选择“开始调试”。

或者，你也可以在 Windows Phone 模拟器中进行测试。

1.  在“设备”下拉菜单中，选择“下载新模拟器”（图 12-74）。
    ![A323847_1_En_12_Fig74_HTML.jpg](img/A323847_1_En_12_Fig74_HTML.jpg)
    图 12-74. 从“设备”下拉菜单中选择“下载新模拟器”
2.  在打开的网站中，选择安装模拟器（图 12-75）。
    ![A323847_1_En_12_Fig75_HTML.jpg](img/A323847_1_En_12_Fig75_HTML.jpg)
    图 12-75. 安装模拟器 安装包大小约为 4 GB。
3.  安装完成后，重启 `Visual Studio`，并再次打开 Tipboard Teaser 通用 Windows 应用项目。
4.  这次，选择其中一个“移动模拟器”，而不是“设备”。由于你在本地硬件上使用模拟器，因此还需要在生成配置类型中选择 `x86` 而不是 `ARM`（图 12-76）。
    ![A323847_1_En_12_Fig76_HTML.jpg](img/A323847_1_En_12_Fig76_HTML.jpg)
    图 12-76. 选择 `x86` 以配合模拟器使用

模拟器将加载，并最终将你的应用部署到其中并运行（图 12-77）。
![A323847_1_En_12_Fig77_HTML.jpg](img/A323847_1_En_12_Fig77_HTML.jpg)
图 12-77. Windows Phone 模拟器

## 扩展 UWP

在本书中，你创建了一个针对可能包含加速度计的常规 UWP 设备量身定制的小游戏。这些设备包括手机、平板电脑、混合平板/笔记本电脑，当然还有常规的笔记本电脑和台式机（以应用而非 EXE 形式）。但你也偶尔听到过 Xbox One 和 HoloLens 的提及，因为它们也使用了 UWP。在本节中，你将更深入地了解为这两种设备进行创作所需的条件。对于这两种设备，你都可以从常规的 Windows 10 开发机器上进行构建。虽然两者都有可用的模拟器，但还有其他一些因素你需要了解。

### Xbox One

对于 Xbox One，其过程与你刚刚完成的操作类似，直到测试应用这一步。Xbox 现在允许你直接在硬件上进行实验，而无需购买开发人员帐户。`Unity` 甚至有一个可以在 Xbox 本身上运行的编辑器。要真正为 Xbox 进行开发，你需要申请 `ID@Xbox`。系统会询问你的公司、学校或组织信息，你是否有一款准备在 Xbox 上销售的游戏，以及各种公司和其他信息。虽然有一个“家庭爱好者”复选框，但它显然面向的是希望为 Xbox 制作应用和/或游戏的个人或团队。

有趣的部分来了。如果你想在 PC 上进行开发，有一个可用的模拟器，但目前，你必须获得批准的 Xbox 开发人员身份才能访问它。因此，你可以直接在 Xbox 上免费测试你的应用或游戏，但要使用模拟器，你必须经过成为被认可的 Xbox 开发人员的过程。要开始尝试开发模式，你只需在 Xbox One 上下载“开发模式激活”应用即可。

根据开发中心所述：“你无需成为 `ID@Xbox` 开发人员即可在 Xbox 上实验、创建和测试游戏，但如果你想在 Xbox One 上发布和销售你的游戏，或利用 Windows 10 上的 Xbox Live，则必须注册 `ID@Xbox`。”

另一种选择是将你的游戏构建为 UWP，然后在 `Visual Studio` 中完成构建，并将其部署到 Xbox 进行测试。这需要一个不同的 SDK，你可以轻松地从开发中心下载并安装。

就输入而言，显然，游戏手柄是游戏的主要设备，但手柄也很重要，尤其是在非游戏应用中。正如你已经发现的，`Unity` 的输入管理器使得为这两种输入设备进行创作几乎无缝衔接。

有关使用 Xbox One 创建应用的优秀指南，请查看 @schmosif 的 [`http://forum.unity3d.com/threads/tips-and-tricks-for-building-for-uwp-and-deploying-to-xbox-one.395150/`](http://forum.unity3d.com/threads/tips-and-tricks-for-building-for-uwp-and-deploying-to-xbox-one.395150/) 。

### HoloLens

对于 HoloLens，最大的障碍是目前的价格点，高达 3,000 美元。有利的一面是，现在美国任何有能力负担的人都可以购买 HoloLens 的开发版（但他们不能转售）。如果价格超出你的预算，HoloLens 有一个免费的模拟器可用。你已经拥有了 HoloLens 所需的大部分软件：`Visual Studio 2015 Update 3` 和 Windows 10 SDK（版本 1511 或更高）。推荐使用 `Unity` 游戏引擎作为开发 HoloLens 应用的首选游戏引擎。`Unity` 对 HoloLens 的支持通过 `Unity` 编辑器和运行时的自定义版本提供，该版本可在 `Unity` 网站上免费下载。因此，你可以在没有 HoloLens 的情况下安装 HoloLens 模拟器来构建全息应用。

唯一的限制是，你计划使用的机器必须支持 `Hyper-V`，模拟器才能成功安装。HoloLens 模拟器基于 `Hyper-V`，并使用 `RemoteFX` 实现硬件加速图形。64 位 Windows 10 专业版、企业版或教育版支持 `Hyper-V`，家庭版不支持 `Hyper-V` 或 HoloLens 模拟器。要确定你的系统是否支持 `Hyper-V`，请转到控制面板 ➤ 程序 ➤ 程序和功能。打开或关闭 Windows 功能，确保 `Hyper-V` 存在并已选中。

另请注意，HoloLens 配备了多种非传统的输入方式，称为“人类理解”。它们包括：

*   空间音效
*   视线追踪
*   手势输入
*   语音支持

模拟器模拟了这些输入类型，但显然，最终确定游戏流程和可用性，没有什么能替代使用实际设备进行测试。

研究 HoloLens 的一个好的起点是 [`https://developer.microsoft.com/en-us/windows/holographic/install_the_tools`](https://developer.microsoft.com/en-us/windows/holographic/install_the_tools) 。

## 总结

在最后一章中，你首先回顾了构建 Visual Studio 解决方案以准备部署到 Windows 应用商店的要求。

随着具备加速度计功能的 Windows 10 设备的引入，你制作了一个简单的测试文件来测试陀螺仪代码。在此过程中，你发现将陀螺仪输入映射到正确的坐标轴需要测试和调整。

下一步是将代码添加到 `Tiltboard` 项目中，并允许玩家在触摸拖拽和加速度计之间进行选择。通过为倾斜木板的两种方法添加切换开关，你让游戏变得更加灵活，尤其是当发现加速度计似乎消耗更多电量时。

接下来的重点是应用内购买。为了保留玩家在 Windows 应用商店和游戏内的购买记录，你添加了代码，在关键时刻将三项关键购买数据保存到本地设备。这不仅保护了玩家在崩溃或断电时不会丢失购买内容，还能在游戏会话之间保留这些数据。虽然不如将数据保存到服务器那样全局化，但这在小规模范围内是一个不错的解决方案，并让你有机会尝试使用属性进行更高级的编码，以及利用 Unity 的 `PlayerPrefs` 进行数据存储。

在数据保存得到控制后，你继续测试购买流程。首次测试涉及在本地机器上模拟购买。

下一步需要投入精力获取应用开发者账户，在此过程中你还在 Windows 开发中心文档中发现了大量信息。拥有了新的发布者显示名称后，你准备提交游戏进行 Beta 测试。这让你能够邀请他人（包括你自己）在私密环境中测试游戏，观察其表现，而无需担心因存在待修复的漏洞而招致差评。

处理完棘手部分后，你将注意力转向填充 `Player Settings` 中的一些空白项，包括添加图标和磁贴图、光标，并调整了一些设置。

最后，你鼓起勇气将应用提交到 Windows 应用商店。在等待审核结果的同时，你简要了解了其他几个 Visual Studio 将非常实用的平台。

# 索引

## A
动画视图
资源菜单
音频片段
2D/3D 格式选项（PC 加载类型）
OGGVORBIS
PongBeep 片段
音频源组件
`Awake` 函数

## B
香蕉皮
`BaseCells` 脚本
布尔值
加速器
加速器脚本
加速器的 FX 盒碰撞体
按钮的锚点

## C
C# 命名约定
新测试项目
脚本作用域（在 Unity 中）
变量（在 Unity 中）
`CalculateWinCash` 函数
摄像机组件
画布边界
`CellTiles`
儿童在线隐私保护法案（COPPA）合规性
COLLADA
碰撞体组件
碰撞体类型参数
组件菜单
五彩纸屑粒子系统
Cubemap 天空材质

## D
2D 显示（切换关闭）
死亡区域对象
`DeathZoneReset` 脚本
细节网格
3D Gizmos
复选框
数字内容创作（DCC）程序
3D 网格
3D 网格资源
3D 对象（导入）
导入资源
DuckInflatable 模型（设置动画片段）
Guard 模型（设置动画类型）
Guard House 模型（设置基本属性）
Guard House 模型
Wooden Barrel 模型
支持的 3D 网格格式
多普勒效应
拖放方法
绘制调用
DreamSpark
2D 切换

## E
效果下拉菜单
环境（创建）
激活路径
添加新游戏棋子
更改瓦片
设置顺序进度
处理外部影响
生成路径
流程图
引入单元格
加载路径
制作路径
路径生成场景
路径起始瓦片
准备资源
保存路径
脚本编写
撤销

## F
Free Aspect 下拉菜单
功能（实验）
创建传送门
GameObject 图标
弹珠物理（添加跳跃、添加涡轮加速）

## G
游戏元素
绘制调用
游戏棋子
游戏功能
合并环境
路径进度调整
优化传送门
生命值
`GameHUD` 脚本
`GameObject` 菜单
`GameObjects`（Unity）
排列组件
使用摄像机
碰撞体
网格过滤器
网格渲染器
创建基本体
复制
设置父子关系
使用变换
游戏手柄映射
测试轴
测试按钮
倾斜面板
`GamepadMapping`
游戏物理
游戏棋子
多普勒效应
Rolloff 曲线
游戏（原型制作）
创建死亡区域
创建预制体
第一步
重置面板
脚本编写
用户交互
抑制玩家输入
调整物理
使用协程
使用继承
游戏视图
最大化播放切换
选项
统计窗口
Gizmos 下拉菜单
光泽度
网格
图形

## H
抬头显示（HUD）
`HealthPoints` 值
`HealthType`
层级视图
主摄像机
场景视图
搜索功能的过滤器
高动态范围（HDR）
HoloLens 应用
HoloLens 模拟器

## I, J, K
IAP（应用内购买）
`IEnumerator`
图像资源（导入）
探索纹理尺寸
设置纹理类型
导入资源
3D 对象
DuckInflatable 模型
Guard House 模型（动画类型）
导入资源
设置动画片段
设置动画类型
设置基本属性
支持的 3D 网格格式
Wooden Barrel 模型
图像资源
探索纹理尺寸
设置纹理类型
映射与顶点数
蘑菇模型
纹理与批处理
使用材质与着色器
标准着色器
使用法线贴图
应用内购买（IAP）
持久化数据
管理新数据
购买功能
压碎薄荷糖
移动香蕉
商店（制作）
完成
开始菜单
连接
交互
添加更多功能
添加用户输入
创建用户定义函数
循环
使用条件语句
使用脚本编辑器
等距（Iso）视图
`isReady` 变量

## L
`LoadGameLevel()` 函数
`LoadPath` 函数
标志

## M, N
`MarbleManager` 脚本
弹珠网格
弹珠物理
添加跳跃
添加涡轮加速
Mecanim
网格碰撞体
网格
网格过滤器组件
网格渲染器组件
微软 BizSpark 计划
微软 Visual Studio Community 50
MIP 贴图
`MiscAssetsTexture`
移动市场
MonoDevelop 编辑器
MonoDevelop 脚本编辑器
`MoveIt` 函数
`MyFirstScript`

## O
`OnCollisionEnter`
单列布局
`OnMouseDown` 函数
`OnMouseDrag` 函数
`OnMouseUp` 函数
`OnTriggerEnter` 事件
`OnTriggerEnter` 函数
`OnTriggerEnter` 方法
`OnValueChanged` 函数

## P, Q
绘制细节工具
绘制高度工具
绘制纹理工具
粒子效果
粒子效果编辑器
父效果
第二效果
第三效果
`PathCellManager` 脚本
`PathCells` 脚本
路径瓦片
`PauseToggle` 函数
薄荷糖（IAP）
隐藏守卫
雇佣帮手
中和旋转器
薄荷旋转器
基于物理的着色（PBS）
放置树木工具
`PlayerPrefs.Save()`
插件
PongBeep 片段
Popper
Popper 粒子系统
Poppers
添加函数
添加变量函数
`MoveIt` 函数
打开
`GridManager` 脚本
开始函数
更新函数
Poppers SeeGumdrops
Popper 的 FX
`PortalHopper` 脚本
基本体对象
`ProcessWinner` 函数
项目视图
资源商店
单列布局
步骤
缩略图显示
双列布局

## R
升高/降低地形
Rect Transform 辅助图标
`ResetInputAxes()` 函数
`ReturnAndPush` 函数
Rolloff 曲线
根运动

## S
场景辅助图标
场景灯光切换
场景文件夹
场景视图
Alpha 通道
延迟
显示选项
效果下拉菜单
网格
MIP 贴图
过度绘制
显示
着色线框
工具与选项
脚本（构建）
检查功能
引入函数
研究语法
理解错误信息与控制台
脚本编辑器
检查内容
MonoDevelop
Unity 偏好设置
脚本沙盒
`ScriptingTests`
`SetToStart` 函数
Shuriken 粒子系统
简单池系统
`SimpleTransforms` 脚本
单列布局
天空（Unity 环境）
雾
使用天空盒
Sliced BlueButton 精灵
平滑高度工具
解决方案资源管理器窗口
光泽度
球体碰撞体
Spinner 的 FX
AudioSource 图标（切换关闭）
粒子 生命周期大小
Shuriken 粒子系统
起始速度
堆栈
开始函数
`StartDelay` 函数
开始函数
开始屏幕
起始速度
商店应用
Stretched BlueButton 精灵

## T
地形碰撞体
地形编辑器
`GameObject` 菜单
绘制细节工具
绘制高度工具
绘制纹理工具
放置树木工具
升高/降低地形
平滑高度工具
Xbox One 游戏手柄
`Time.deltaTime`
`Time.timeSinceLevelLoad`
双列布局

## U
Unity 应用图标
资源菜单
资源商店
点击
下载安装程序
组件菜单
组件选项
控制台
创建用户账户
创建项目
开发者模式
编辑菜单
环境（创建）
添加水
天空
地形编辑器
90–92, 94–96, 97, 98, 100, 102–103, 108
文件菜单
`GameObject` 菜单
`GameObjects`（使用）
排列组件
创建基本体
复制
设置父子关系
使用变换
帮助菜单
检查器布局
深色主题
编辑器皮肤选项
图层下拉菜单
主要功能
加载示例项目
Mac 菜单栏
产品图标
项目结构
文件结构
加载/保存
项目管理
选择部分
开始屏幕
窗口菜单
Windows 机器
Unity Answers
Unity 资源商店
Unity C# 项目复选框
Unity 许可证选项
`UnityOverwrite.txt`
`UnityScript`
Unity 的 UI 系统
`Application.LoadLevel`
`Awake` 函数
后台管理
3D 对象
`DontDestroyOnLoad()`
游戏关卡
`GUI`
`GameObject.Find()`
游戏手柄
GUI 元素
GUI 系统
生命值
游戏内统计数据
布局
加载面板
关卡
`PathCellsManager` 脚本
暂停游戏
再玩一次按钮的 Animator 组件
`SceneManager.LoadScene`
精灵纹理
游戏计时器
通用 Windows 应用
通用 Windows 平台（UWP）
应用生命周期
应用
设备系列
应用
`Update` 函数
`UpdateHealthGUI` 函数

## V
`Vector3` 值
顶点捕捉
Visual Studio
Visual Studio Community
Visual Studio Community 版
Visual Studio 脚本编辑器
Visual Studio 解决方案
Visual Studio 工具
Visual Studio Tools for Unity（VSTU）

## W, X, Y, Z
While 循环
窗口菜单
Windows 10
Windows 10 SDK
Windows 应用认证工具包（WACK）
Windows 运行时（WinRT）
Windows 商店
加速度计代码
加速度计功能
美术资源
构建
默认构建设置
启用开发者模式
探索屏幕设置与方向
历史
HoloLens 图标与标志
应用内购买
清理未使用代码
配置开发者账户
开发者许可证
退出应用
变现
保存商店与游戏数据
模拟挂起应用
测试
上传 UWP 应用
Windows 10 Phone
Windows 应用认证工具包
安装 Windows 10 SDK
加载模块
微软 Visual Studio Community
微软 Visual Studio Tools for Unity
玩家设置
自定义玩家购买
启动画面
Tiltboard 项目
Unity 安装选项（Windows 10）
Unity 的 PlayerPrefs 用于数据存储
UWP 构建
验证安装
Visual Studio Service Pack 3
Windows 10
Windows 商店
IL2CPP 脚本后端
Windows 商店
.NET 脚本后端
Xbox One