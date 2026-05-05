# 第 1 章

## 介绍 .NET Micro Framework

**本**章介绍`.NET Micro Framework`；我们将讨论其历史、动机、目标和架构。我们将了解`.NET Micro Framework`在微软嵌入式开发产品中的定位，你将了解`.NET Micro Framework`的优势和局限性。最后，本章将提供`.NET Micro Framework`的技术概述。

### 什么是 .NET Micro Framework？

微软`.NET Micro Framework`是一个小巧高效的`.NET`运行时环境，用于在那些对于`Windows CE`和`.NET Compact Framework`来说过于小巧且资源受限的设备上运行托管代码。

`.NET Micro Framework`使你能够使用`Visual Studio`和`C#`为小型、联网的嵌入式设备编写嵌入式应用程序。这意味着你现在可以使用与构建桌面和智能设备（PDA 和智能手机）应用程序相同的开发工具和语言，来开发微控制器应用程序。`.NET Micro Framework`还提供了一个可扩展的硬件模拟器，用于快速原型设计和调试。

`.NET Micro Framework`不需要底层操作系统。一个精简版的`公共语言运行时`（`TinyCLR`）直接位于硬件之上，因此该框架通常被称为可启动运行时。该运行时占用空间小；它仅使用几百 KB 的 RAM，并且不要求处理器具备内存管理单元（`MMU`）。因此，`.NET Micro Framework`可以在小型且廉价的 32 位处理器上运行，且功耗不高。

### .NET Micro Framework 历史

让我们来看看`.NET Micro Framework`的历史和版本：

- `智能个人对象技术`（`SPOT`）于 2001 年在微软研究院启动。David Massarenti 开发了第一个概念验证版本的精简且符合 ECMA 标准的 CLR，即`TinyCLR`。
- 智能手表于 2004 年首次发货（见图 1-1），微软电视顶盒于 2005 年发货。

**1**

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 8](img/index-26_1.jpg)

![Image 9](img/index-26_2.jpg)

![Image 10](img/index-26_3.png)

`Kuhner_973-XC01.fm Page 2 Wednesday, March 26, 2008 11:16 AM`

**2**

- 在 2006 年移动与嵌入式开发者大会（`MEDC`）上，展示了搭载`.NET Micro Framework 1.0`的相扑机器人（见图 1-2），其中包括一个相扑机器人模拟器；该会议还举办了一场相扑机器人竞赛。
- 2007 年 2 月，发布了带有可定制模拟器的`.NET Micro Framework 2.0`。一些开发板（见图 1-3）和设备（见图 1-4）已经可用，其他产品也在 2007 年相继推出。你将在下一章了解更多关于可用开发板和硬件平台的信息。
- 2007 年，微软推出了基于`.NET Micro Framework`的`Windows SideShow`，硬件制造商开始发货支持`Windows SideShow`的设备（见图 1-5）。
- 2007 年晚些时候，发布了`.NET Micro Framework 2.0`的 Service Pack 1。
- 2008 年 2 月，微软发布了`.NET Micro Framework 2.5`。

**图 1-1.** *一款智能手表* **图 1-2.** *一个相扑机器人* **图 1-3.** *一块 .NET Micro Framework 开发板（版权归飞思卡尔半导体公司所有，2008 年，经许可使用）*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 11](img/index-27_1.png)

![Image 12](img/index-27_2.png)

`Kuhner_973-XC01.fm Page 3 Wednesday, March 26, 2008 11:16 AM`

**3**

**图 1-4.** *一个支持网络的 .NET Micro Framework 设备*

**图 1-5.** *一台带有集成显示屏并利用 SideShow 的笔记本电脑*

### 动机

本节描述微软为何开发`.NET Micro Framework`以及在设备上使用托管代码的好处。

#### 过去的嵌入式开发

从头开始开发一个嵌入式设备，并使用`C++`、`C`甚至汇编语言进行编程可能充满挑战。嵌入式开发者习惯于编写直接与硬件交互的代码。为一个控制器编写的软件无法在另一个平台上运行，即使 CPU 核心相同。每个板卡都有不同的总线、中断控制器、内存和 I/O 接口。

即使到今天，用于嵌入式开发的工具和开发环境也并非十分舒适和完善。此外，每个 CPU 供应商都提供自己的编译器和开发工具，在你的开发 PC 上模拟硬件和调试嵌入式应用程序也很困难。

#### 一种不同的方法

已经搭载了`.NET Micro Framework`的标准硬件平台提供了一种不同的方法。`.NET Micro Framework`硬件提供了即用型单板计算机（见第 2 章），这些计算机配备了常见的硬件组件，如内存、通用输入/输出（`GPIO`）端口、串行端口和板载显示器。与硬件组件交互的代码已经完备。你只需编写你的应用程序，就可以专注于特定领域的问题。

`.NET Micro Framework`通过其基础类库抽象了硬件访问，并将硬件组件视为对象。这使你能够以面向对象的方式对硬件组件进行编程。你无需处理硬件细节和设置位掩码来配置外设硬件，只需设置对象的属性即可。这种方法也被称为*托管驱动程序*，它将有助于使你的嵌入式应用程序独立于特定平台。

`.NET Micro Framework`应用程序可以使用`Visual Studio`和`C#`进行编程。`Visual Studio`是一种广泛使用且最先进的开发工具。如果你已经在编程



### .NET Micro Framework 简介

对于桌面、智能手机或 PDA 的`.NET`应用程序，您可以继续使用日常的开发工具。`C#`是一种现代高级编程语言，允许您编写清晰且可重用的面向对象代码。借助`.NET Micro Framework`，任何熟悉`.NET`的开发人员也可以成为嵌入式开发人员！

与完整的`.NET Framework`和`.NET Compact Framework`一样，`.NET Micro Framework`运行托管代码。`C#`编译器生成与处理器无关的中间语言，`TinyCLR`在设备上执行该语言。下一节将介绍托管代码的优势。

#### 托管代码的优势

如前所述，`.NET Micro Framework`包含`TinyCLR`。针对`CLR`的代码被称为*托管代码*，而不针对`CLR`的代码被称为*非托管（本机）代码*。`CLR`执行中间语言代码，并提供以下核心服务和优势：

- 使用垃圾回收器自动管理内存
- 线程管理和同步
- 异常处理
- 严格的类型安全
- 安全且健壮的托管代码
- 调试服务

`CLR`使用垃圾回收器自动释放未使用的内存块，并通过为各个线程提供时间片以及同步访问共享资源的方法来管理线程。由于托管代码在`CLR`的控制下执行，`CLR`负责处理对象的引用，因此您无需处理本机编程中常见的不安全指针。使用托管代码，一旦内存块被释放，您就无法再访问它们，因为`CLR`仅在对象不再被引用时才释放它们。它还强制执行严格的类型安全，并且`TinyCLR`阻止执行不安全的自定义本机代码。结合异常处理（一种现代的错误处理方式），托管代码能够实现安全且健壮的应用程序。

托管代码程序集包含大量信息（元数据）。因此，使用托管代码还允许您使用像`FxCop`这样的静态代码分析工具来检测并强制执行以下规则，以编写更好的代码：

- 强制执行一致的类和方法命名
- 检测未使用的代码
- 检测性能问题
- 检测设计问题

#### .NET Micro Framework 的定位

现在我们已经讨论了托管代码的优势，让我们看看`.NET Micro Framework`在微软产品体系中的定位（见图 1-6）。`Windows XP`、`Windows XP Embedded`和`Windows Vista`支持完整的`.NET Framework`，而`Windows CE`支持`.NET Compact Framework`。这些产品之间可能存在重叠，因此两个系统可能都适合并且是某个应用程序的不错选择。

**扩展微软嵌入式故事**

| .NET Micro Framework | Windows Embedded CE | Windows XP Embedded |
| :--- | :--- | :--- |
| (仅托管代码) | (托管代码与.NET Compact Framework) | (托管代码与完整.NET Framework) |
| 辅助显示器 | GPS 手持设备 | 基于 Windows 的终端 |
| 健康监测 | PDA | 医疗设备 |
| 遥控器 | 智能手机 | 娱乐设备 |
| 数据记录器 | 可穿戴设备 | 机顶盒 |
| 家庭自动化 | 网关 | 便携式媒体播放器 |
| 工业控制 | VoIP 电话 | 自动售货机 |
| ... | ... | ... |

**增加功能**

**图 1-6.** *微软的嵌入式产品*

`.NET Micro Framework`是迄今为止最小的`.NET`平台，仅提供完整`.NET Framework`和`.NET Compact Framework`的一个子集。虽然支持托管代码和`.NET Compact Framework`的`Windows CE`配置至少需要 12MB 的 RAM，但直接在硬件上运行的`.NET Micro Framework`仅需约 300KB 的 RAM。例如，智能手表采用 ARM7 芯片组，主频为 27 MHz，拥有 384KB RAM 和 1MB 闪存（建议的最小配置）。目前可用的`.NET Micro Framework`设备从 55 MHz 起步，需要 8MB RAM 和 1MB 闪存。

`.NET Micro Framework`需要 32 位处理器。尽管使用汇编语言或`C`进行的常见嵌入式编程仍然在 16 位甚至 8 位处理器上进行，但改进的生产技术已经降低了 32 位处理器的制造成本和功耗要求。然而，由于`.NET Micro Framework`不需要`MMU`，它可以在比`Windows CE`更便宜的处理器上运行。

#### 该框架不是什么

`.NET Micro Framework`不是一个实时系统。尽管它非常快并且适用于大多数应用程序，但不要期望它具有实时的确定性行为。定时器事件可能不会在指定的时间后精确触发（会有几毫秒的偏差），或者运行时环境可能需要几毫秒才能通过调用中断服务程序来响应中断。

此外，当内存不足时，垃圾回收器会运行以释放未使用的内存。垃圾回收可能会阻塞所有线程几毫秒。

另外，执行托管代码比执行本机代码稍慢。在`.NET Micro Framework`中，所有托管代码都将被解释执行。没有像完整`.NET Framework`和`.NET Compact Framework`那样的即时编译器，在首次执行时将托管代码部分编译为本机机器码。

#### 许可

`.NET Micro Framework SDK`可免费下载。要为`.NET Micro Framework`进行开发，您需要`Visual Studio 2005 Standard Edition`或更高版本（不包括`Express Edition`）。每个包含`.NET Micro Framework`的设备都需要支付许可费，但该费用低于`Windows CE`的许可费。此外，您无需直接支付该费用。当您购买包含`.NET Micro Framework`的即用型预构建模块或开发板时，许可费已支付给微软。

#### .NET Micro Framework 的优势

对于嵌入式开发，`.NET Micro Framework`的优势可以总结如下：

- 比其他嵌入式平台更低的开发成本
- 比其他嵌入式平台更快的上市时间
- 比其他托管平台更低的硬件成本
- 比其他托管平台更小的硬件尺寸
- 比其他托管平台更低的功耗
- 不绑定于特定的芯片组或板卡供应商
- 微软嵌入式战略的重要组成部分

与其他传统嵌入式平台相比，`.NET Micro Framework`的以下功能使您能够降低开发成本并更快地将产品推向市场：

- 托管代码
- 使用`Visual C#`的现代语言
- 丰富的基类库（通用`.NET`的子集以及针对嵌入式开发的扩展）
- 使用托管驱动程序操作硬件的能力
- 与一流的、广泛使用的开发工具`Visual Studio`集成
- 大量可用的`.NET`开发人员
- 与现有解决方案共享代码
- 使用可扩展的模拟器进行快速原型设计和调试
- 在设备上进行实时调试

#### .NET Micro Framework 与 Windows SideShow

您经常听到`Microsoft Windows SideShow`与`.NET Micro Framework`一起被提及。



SideShow 是一个基于 `.NET Micro Framework` 的环境，运行在包含该框架的设备上；它可以从主机获取内容，并将这些内容显示在小型设备上（见图 1-7）。支持 SideShow 的设备可以永久连接到计算机，也可以独立于提供内容的主机使用。例如，笔记本外壳上支持 SideShow 的辅助显示屏，让你在笔记本关机时也能浏览日程安排或阅读电子邮件（见图 1-5）。下次笔记本开机时，两个设备会进行同步。

**图 1-7.** *SideShow 屏幕*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 14](img/index-32_1.png)

Kuhner_973-XC01.fm 第 8 页 2008 年 3 月 26 日星期三 上午 11:16

**8**

第 1 章 ■ 介绍 .NET Micro Framework

支持使用 SideShow 的设备包括：

- PC 或笔记本的辅助显示屏（见图 1-5）
- 带显示屏的遥控器（见图 1-8）
- 内置显示屏的设计师手袋（见图 1-9）
- 无绳电话
- 数码相框
- 便携式媒体播放器

你可以在 [www.SideShowDevices.com.](http://www.SideShowDevices.com) 查看更多支持 SideShow 的设备。

**图 1-8.** *支持 SideShow 的遥控器*

SideShow 设备显示的内容采用基于 XML 的简单内容格式（SCF）进行描述。你可以使用本机代码或托管代码为 SideShow 创建自定义小工具应用程序，该应用程序运行在 Windows 主机上，并向连接的 SideShow 设备提供 SCF 内容。设备上使用 `.NET Micro Framework` 编写的 SideShow 环境，不仅显示 SCF 内容，还支持交互操作，例如菜单导航和响应用户的其他输入。

理论上，设备上的 SideShow 环境可以移植到 `.NET Micro Framework` 以外的平台。但目前尚无其他移植版本，而 `.NET Micro Framework` 能够很好地完成这项工作。

微软为 `.NET Micro Framework` 提供了 Windows SideShow 设备 SDK，允许原始设备制造商（OEM）使用 `.NET Micro Framework` 编写内置应用程序，并将其安装到支持 SideShow 的设备上（见图 1-10）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 15](img/index-33_1.png)

![Image 16](img/index-33_2.png)

Kuhner_973-XC01.fm 第 9 页 2008 年 3 月 26 日星期三 上午 11:16

第 1 章 ■ 介绍 .NET Micro Framework

**9**

**图 1-9.** *使用 SideShow 的内置显示屏设计师手袋* **图 1-10.** *使用 .NET Micro Framework 编写的 SideShow 内置应用程序*

#### 技术概述

既然你已经了解了微软开发 `.NET Micro Framework` 的原因，让我们来看看它是如何工作的。

##### 介绍可启动运行时环境

`.NET Micro Framework` 不需要底层操作系统，可以直接在硬件上运行。它提供了通常由操作系统提供的以下服务：

- 启动代码
- 代码执行

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC01.fm 第 10 页 2008 年 3 月 26 日星期三 上午 11:16

**10**

第 1 章 ■ 介绍 .NET Micro Framework

- 线程管理
- 内存管理
- 硬件 I/O

然而，`.NET Micro Framework` 并非一个功能完备的操作系统；它是一个专为嵌入式开发量身定制的可启动运行时环境。这就是 `.NET Micro Framework` 能够无需底层操作系统而直接在硬件上运行的原因。不过，`.NET Micro Framework` 仍然可以使用底层操作系统及其服务；在 Windows 上运行的可扩展模拟器就是一个例子。

##### 架构

正如我所说，`.NET Micro Framework` 并非功能完备的操作系统，而是一个专为嵌入式开发量身定制的可启动运行时环境；它由图 1-11 所示的四个层组成。

用户代码层



### 用户应用程序与库

#### 托管代码

### 基类库层

系统库 .NET

硬件

绘图

WPF

. . .

#### 本机代码

##### CLR

执行引擎

类型系统

垃圾回收器

内置函数

##### TinyCLR 层

###### PAL

定时器

（部分 CLR 调用使用

RAM

I/O

HAL 而不经过 PAL）

###### HAL

与硬件和外设的交互

### 硬件层

设备

处理器

I/O

外设

**图 1-11.** *.NET Micro Framework 的分层架构*

### 用户代码层

最顶层是用户代码层。该层包含你用 `C#` 编写的托管应用程序。你的应用程序可以使用与其他项目共享的可重用类库。

### 基类库层

下一层是 .NET Micro 基类库层，它提供了通用 .NET 库的子集以及特定领域的扩展，例如用于接触硬件、简单绘图、复杂图形用户界面和网络通信的库。

.NET Micro Framework 提供了完整 .NET Framework 基类库（BCL）的一个子集。微软尽可能保持与完整 .NET Framework 类库的一致性。如果某个类或接口的功能或接口与完整 .NET Framework 不同，则该类或接口会被移至新的命名空间 `Microsoft.SPOT`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC01.fm 第 11 页 2008 年 3 月 26 日星期三 上午 11:16

第 1 章 ■ 介绍 .NET MICRO FRAMEWORK

**11**

.NET Micro Framework 基类库混合使用了托管代码和本机代码。类库本身不包含本机代码。本机方法内置于运行时环境中，用于执行时间关键型任务或访问硬件。

### TinyCLR

TinyCLR 层由以下三个组件组成：

- *硬件抽象层（HAL）*：HAL 与硬件紧密耦合，提供访问硬件和外设的功能。当在操作系统上运行时，HAL 通过使用底层操作系统的服务来提供功能。
- *平台抽象层（PAL）*：PAL 提供了 HAL 的进一步抽象，例如定时器和内存块。
- *.NET Micro Framework CLR*：CLR 包含在执行时管理代码的执行引擎。托管类型系统确保严格的类型安全。CLR 还包含负责自动释放未使用内存块的垃圾回收器，以及由基类库调用的内部本机方法。此外，还有一个引导加载程序，用于加载和启动 TinyCLR。

### 硬件层

硬件层由实际的硬件平台组成。这可以是目标设备（微处理器和外设），也可以是运行在 Windows PC 上的硬件模拟器。

### 为 .NET Micro Framework 编译

在 .NET 中，编译器（例如 `C#` 编译器）将源代码转换为程序集——可执行文件（`.exe` 文件）和库（`.dll` 文件）——其中包含通用中间语言和用于自描述代码的元数据。然后 CLR 执行托管代码。

.NET Micro Framework 使用一种针对大小优化的特殊中间语言表示形式。使用全局共享的字符串表来存储文本和元数据（如类型、方法和字段名称），以减少设备上的 ROM 和 RAM 使用量。

因此，.NET Micro Framework 元数据处理器工具会生成优化的 `pe-files`，以便从托管的 .NET 程序集中进行部署。Visual Studio 和 .NET Micro Framework 插件为你隐藏了所有这些步骤（见图 1-12）。你不会看到元数据处理器的使用，但你应该知道 Visual Studio 实际上部署了 .NET Micro Framework CLR 将解释的特殊优化程序集。

目前，.NET Micro Framework 仅支持 Visual `C#`。理论上，可以支持每一种 .NET 语言编译器，因为元数据处理器会解析每个 .NET 编译器都应该能够生成的通用 .NET 程序集。实际上，Visual Basic 使用了一个特殊的 Visual Basic 运行时库，该库尚未移植到 .NET Micro Framework。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC01.fm 第 12 页 2008 年 3 月 26 日星期三 上午 11:16

**12**

第 1 章 ■ 介绍 .NET MICRO FRAMEWORK

```
C# 源代码
C# 编译器
.NET 程序集
元数据处理器
.NET Micro Framework 程序集
部署
设备
```

**图 1-12.** *为 .NET Micro Framework 编译*

### 目标平台

目前，.NET Micro Framework 运行在 ARM7 和 ARM9 芯片组上。已宣布支持来自 Analog Devices 的 Blackfin 处理器。可扩展模拟器是 CLR 在 X86 处理器上的另一个移植；它使用底层操作系统，例如 Windows XP 或 Vista。

### 平台移植

.NET Micro Framework 将所有与硬件交互的代码分离到硬件抽象层和平台抽象层（HAL 和 PAL）中。理论上，移植到新平台似乎应该是一项简单的任务，但实际上它很复杂，并且需要完全理解所使用的硬件。在实践中，完整的移植工作将由硬件平台供应商完成，而不是由单个嵌入式开发人员完成。

微软提供了一个移植套件和移植研讨会。移植套件包含参考 HAL 和 PAL 实现的源代码。移植套件需要签署移植协议并支付相关费用。

在使用 .NET Micro Framework 进行编程时，芯片组本身并不那么重要，因为代码是与处理器无关的。有多个平台可用，它们提供了 .NET Micro Framework 支持的所有外设硬件。这些设备仅在显示和网络支持方面有所不同。这是一个活跃的开发领域，我们肯定会在未来看到有趣的新平台。下一章将介绍支持 .NET Micro Framework 的可用模块和开发板。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC01.fm 第 13 页 2008 年 3 月 26 日星期三 上午 11:16

第 1 章 ■ 介绍 .NET MICRO FRAMEWORK

**13**

### 更多信息的链接

有关更多一般信息，请访问以下网站：

- *官方 .NET Micro Framework 网站*：微软开发者网络（MSDN）上的官方 .NET Micro Framework 网站包含新闻（如移植公告）、最新 SDK 的下载链接以及 MSDN 上 .NET Micro Framework 新闻组的链接：[www.microsoft.com/netmf](http://www.microsoft.com/netmf)。
- *.NET Micro Framework 团队博客*：.NET Micro Framework 团队的博客可以在这里找到：[`blogs.msdn.com/netmfteam`](http://blogs.msdn.com/netmfteam)。
- 以下是一些与 .NET Micro Framework 相关的页面和博客：
  - *Jan Kuera 的网站*：[www.microframework.eu](http://www.microframework.eu)
  - *Pavel Bánský 的博客*：[`bansky.net/blog`](http://bansky.net/blog)
  - *Sean Liming 的网页*：[www.seanliming.com/NETMicroFramework.html](http://www.seanliming.com/NETMicroFramework.html)
  - *我的博客*：[`bloggingabout.net/blogs/jens`](http://bloggingabout.net/blogs/jens)
- *Windows SideShow 相关页面*：有关 Windows SideShow 的更多信息，请访问以下网页：
  - *Windows SideShow 团队博客*：[`blogs.msdn.com/sideshow`](http://blogs.msdn.com/sideshow)
  - *Windows SideShow 开发论坛*：[`forums.microsoft.com/MSDN/ShowForum.aspx?ForumID=1296&SiteID=1`](http://forums.microsoft.com/MSDN/ShowForum.aspx?ForumID=1296&SiteID=1)
  - *Windows SideShow 设备示例*：[www.SideShowDevices.com](http://www.SideShowDevices.com)

### 总结

现在你知道了什么是 .NET Micro Framework。本章讨论了该框架的历史和背景，包括促成其创建的动机。



## 第 2 章：设备

本章将向您介绍一些可用的 .NET Micro Framework 设备和开发板。在后续章节深入探讨具体编程之前，本章将让您了解当前的可能性，并帮助您为项目选择合适的设备。

适用于 .NET Micro Framework 的嵌入式开发设备列表正在快速变化和增长。因此，本章提供的信息自然只是撰写时的快照。请参阅官方 .NET Micro Framework 和制造商页面（本章稍后提供）以获取最新信息。

### 飞思卡尔 i.MXS 开发套件

飞思卡尔 i.MXS 开发套件（见图 2-1）使开发人员能够快速为 .NET Micro Framework 和 Windows SideShow 创建应用程序，它是该平台的参考平台。

i.MXS 参考板的主要特性如下：

- 飞思卡尔 i.MXS 100 MHz (ARM920T) 处理器
- 32MB SDRAM
- 8MB 闪存
- 2.5 英寸 QVGA (320 × 240 × 16 bpp) TFT LCD 面板
- 十个通用输入/输出 (GPIO) 端口
- 一个板载 RS232 通用异步收发器 (UART) 串行端口
- 一个可通过扩展卡使用的 UART 串行端口
- 一个串行外设接口 (SPI) 总线
- 一个内部集成电路 (I²C) 总线
- 一个用于调试和部署应用程序的 USB 端口
- 5V 输入电源
- 可通过 USB 或电源插孔供电

**图 2-1.** *飞思卡尔 i.MXS 开发套件（版权归飞思卡尔半导体公司所有，2008 年，经许可使用）*

该开发板包含一个板载 LCD 显示屏，售价约为 500 美元。

您可以在 `www.freescale.com/imx` 找到更多产品信息。在此网站上，您还可以免费下载开发套件的内容。它包含一个 SDK，其中包含图 2-2 所示的 i.MXS 板模拟器。

**图 2-2.** *飞思卡尔 i.MXS 板模拟器*

### Device Solutions Meridian 和 Tahoe

本节介绍 Device Solutions（已收购 EmbeddedFusion）的 Meridian CPU 和 Tahoe 开发套件。Meridian CPU 专为高产量设计，目标设备是利用 .NET Micro Framework 图形和用户界面功能的设备。虽然 .NET Micro Framework 不支持，但您可以将内置的脉宽调制 (PWM) 与 Meridian 模块和 Tahoe 板一起使用。

该开发套件提供了一个 SDK，其中包含大量示例、扩展（例如 PWM）以及 Tahoe 开发板的模拟器。您可以在 Device Solutions 网站 `www.DeviceSolutions.net` 找到更多产品信息，并单独免费下载最新的 SDK。此外，Device Solutions 的人员经常出现在 .NET Micro Framework 新闻组中。

#### Meridian CPU

Meridian CPU 将飞思卡尔 i.MXS 处理器、RAM、闪存和电源集成到一个 35 毫米 × 35 毫米的表面贴装组件中（见图 2-3）。

**图 2-3.** *Meridian CPU*

Meridian CPU 的主要特性如下：

- 飞思卡尔 i.MXS 100 MHz (ARM920T) 处理器
- 8MB SDRAM
- 4MB 闪存
- 一个用于 2.7 英寸 QVGA (320 × 240 × 16 bpp) TFT LCD 面板的连接器
- 16 到 32 个 GPIO 端口
- 两个 RS232 UART 串行端口
- 一个 SPI 总线
- 一个 I²C 总线
- 一个 PWM 通道
- 一个用于调试和部署应用程序的 USB 端口
- 5V 输入电源
- 可通过 USB 供电
- 为外设提供 3.3V 输出能力

此外，Meridian CPU 使您能够使用其板载脉宽调制器与托管驱动程序，尽管 .NET Micro Framework 目前不支持 PWM。

#### Tahoe 开发套件

Tahoe 开发套件包括一个开发板（见图 2-4），该开发板配备 Meridian CPU 和板载 LCD 显示屏。所有可用的外设，包括 SPI、I²C 和 UART 端口，都已引出。其售价约为 300 美元。

**图 2-4.** *Tahoe 开发板*

### Digi International 的嵌入式开发产品

以下各节重点介绍 Digi International 的主要兼容 .NET Micro Framework 的设备。

您可以在 `www.digi.com/dotnet` 找到关于 Digi Connect .NET Micro Framework 产品的最新信息。

#### Digi Connect ME

本节介绍 Digi Connect ME 模块和开发套件。Digi Connect ME 设备旨在利用 .NET Micro Framework 的网络（以太网局域网 [LAN] 和无线局域网 [WLAN]）功能。

##### Digi Connect 模块

Digi Connect ME 设备是第一款带有以太网网络适配器和板载 TCP/IP（传输控制协议/网际协议）栈的 .NET Micro Framework 设备（见图 2-5）。

Digi Connect Wi-ME（见图 2-6）是当前支持 802.11b WLAN 的无线型号。下一代产品 Digi Connect Wi-ME 9210 将支持 802.11b/g，预计在 2008 年底支持 .NET Micro Framework。Digi Connect Wi-ME 9210 模块基于 32 位 ARM9 架构的 Digi NS9210 处理器构建，运行频率为 75 MHz，具有集成的 10/100 Mb/s 以太网接口、片上 AES 加速器、灵活接口模块 (FIM) 和电源管理功能。该模块还将支持多达十个共享 GPIO、外部中断请求 (IRQ)、SPI 和 I2C。

下一版本的 Digi Connect ME，称为 Digi Connect ME 9210，基于相同的 Digi NS9210 处理器，并将支持与 Digi Connect Wi-ME 9210 相同的外设接口。预计同样在 2008 年底支持 .NET Micro Framework。



所有 Digi Connect ME 系列模块均引脚兼容，可插接到同一块开发板和/或客户的载板上。此外，还有几种 Digi Connect EM 变体，但这些变体并未预装 .NET Micro Framework。

**图 2-5.** *Digi Connect ME*

**图 2-6.** *Digi Connect Wi-ME*

Digi Connect ME 模块的主要特性如下：

- 55-MHz ARM7 (Digi NS7520) 处理器
- 8MB SDRAM
- 2MB 闪存
- 五个 GPIO 端口
- 一个 RS232 UART 串行端口
- 集成 10/100 Mb/s 以太网适配器
- 3.3V 输入电源

调试和部署 .NET Micro Framework 应用程序通过网络连接进行，这意味着 .NET Micro Framework 应用程序可以使用设备的串行端口。

带以太网功能的 Digi Connect ME 工作温度范围为 –40°C 至 85°C。

图 2-7 展示了 Digi Connect ME 模块的尺寸。起售价约为 50 美元。

**图 2-7.** *Digi Connect ME 的尺寸*

#### 开发套件

用于 Microsoft .NET Micro Framework 的 Digi JumpStart 套件为嵌入式开发提供了完整且易于使用的解决方案。该套件包括一个 Digi Connect ME 嵌入式模块、一块带电源的开发板（见图 2-8）、示例代码和用户文档。随附的 Microsoft .NET Micro Framework SDK 以及功能齐全的 90 天试用版 Microsoft Visual Studio 2005 让您开箱即可进行专业的嵌入式 C# 开发。该套件售价约为 250 美元。

**图 2-8.** *Digi Connect ME 和 Wi-ME 的开发板*

#### Digi ConnectCore 9P 9215

ConnectCore 9P 9215 模块（见图 2-9）是 Digi International 的另一款嵌入式设备，它提供了功能强大的网络化核心处理器解决方案，具有丰富的外设和灵活性。

对带以太网功能的 ConnectCore 9P 9215 的 .NET Micro Framework 支持预计将于 2008 年 6 月提供，而对无线变体 ConnectCore Wi-9P 9215 的支持预计将在 2008 年底提供。

5 厘米 × 5 厘米的 ConnectCore 9P 9215 模块的核心是运行在 150 MHz 的 32 位基于 ARM 的 Digi NS9215 处理器。9P 9215 系列模块上的 Digi ARM 处理器未提供片上 LCD 控制器。然而，作为 ConnectCore 9P 9215 系列 .NET Micro Framework 实现的一部分，该模块将完全支持外部 Epson LCD 控制器，客户可以将该控制器连接到模块的内存总线。该特定 Epson 控制器的优势在于，客户有两种使用方式：直接集成到现有载板上（成本最低的方案），或者直接购买性价比高且广泛可用的现成 LCD 模块进行设计集成。

**图 2-9.** *Digi ConnectCore 9P 9215 模块*

ConnectCore 9P 9215 硬件提供以下主要特性和优势：

- Digi NS9215 150-MHz 处理器（带 ARM926EJ-S 内核）
- 高达 16MB 的 SDRAM（默认 8MB）
- 高达 16MB 的闪存（默认 4MB）
- 板载 10/100 Mb/s 以太网适配器（或 802.11b/g WLAN）
- 高达 64 个共享 GPIO 端口
- 四个串行端口（一个 RS232/422/485、一个 RS232 和两个晶体管-晶体管电平 [TTL] 端口）
- 一个 I2C 总线
- 一个 SPI 总线
- 支持外部 Epson LCD 控制器
- 带电池备份的板载实时时钟
- 五个 PWM 通道
- 两个基于 DRPIC165x 的片上 FIM



### SJJ 嵌入式微解决方案 嵌入式开发套件

SJJ 的首个 .NET Micro Framework 平台是面向微软 .NET Micro Framework 的嵌入式开发套件（EDK）（见图 2-10）。EDK 提供了开始使用 .NET Micro Framework 所需的核心硬件和培训材料，非常适合学习为嵌入式系统编写代码或希望开发小型设备的工程专业学生、爱好者以及专业工程师。

**图 2-10.** *SJJ 的嵌入式开发套件（EDK）*

[www.it-ebooks.info](http://www.it-ebooks.info/)

EDK 采用了一款特殊版本的 EMAC `iPac-9302` 单板计算机（SBC），该计算机支持 .NET Micro Framework。

EDK 平台的主要特性如下：

- Cirrus Logic `EP9302` ARM9 处理器，主频 200 MHz
- 8MB 闪存
- 8MB SDRAM
- 16 个 GPIO 端口
- 一个 SPI 总线
- 一个用于调试和部署应用程序的 RS232 串行端口
- 内部实时时钟（无电池备份）
- 板载 10/100 Mb/s 以太网适配器
- 两个 PWM 通道
- 一个五通道 12 位模数转换器
- 一个八通道 12 位模数转换器
- 两个 USB 2.0 主机端口
- 一个 SD/MMC 热插拔卡槽
- 尺寸为 96 × 90 mm（PC/104 尺寸）
- 5V 电源
- 一根 9 针排线和一个空调制解调器线缆

此外，还有一款 EDKplus 版本，它增加了一个用于应用程序的串行端口和一个带电池备份的实时时钟。

EDK 包含一个 `iPac-9302`、一张包含分步开发指南、示例应用程序和实用工具的 CD。其售价低于 200 美元。

您可以在 [www.sjjmicro.com](http://www.sjjmicro.com) 找到微软 .NET Micro Framework EDK 的网站。

第一版 *EDK 分步指南* 可在 [www.sjjmicro.com/Docs/EDK_Step_By_Step_Guide.pdf](http://www.sjjmicro.com/Docs/EDK_Step_By_Step_Guide.pdf) 免费获取，更多信息和白皮书可在 [www.seanliming.com/NETMicroFramework.html](http://www.seanliming.com/NETMicroFramework.html) 找到。

### Crossbow Imote2.NET 版

本节介绍 Crossbow Technology 的 Imote2.NET 版产品，包括模块、传感器板和开发套件。Imote2 平台为无线传感器网络的处理器和无线电平台带来了新的性能和容量水平。Imote2 平台通过克服当前平台的计算和内存限制来实现这一性能水平，从而为电池供电、数据密集型的传感器网络应用实现低功耗运行，这类应用同时需要高性能和高带宽。

您可以在 [www.xbow.com](http://www.xbow.com) 找到关于 Crossbow 无线传感器网络产品的更多信息。

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### 模块

Imote2.NET 版是一个先进的无线传感器节点平台（见图 2-11）。它围绕低功耗 `PXA271` XScale 处理器构建，并集成了带有内置 2.4 GHz 天线的 802.15.4 无线电。Imote2.NET 版是一个模块化可堆叠平台，可以通过扩展板进行扩展，以针对特定应用定制系统。通过扩展板连接器，传感器板可以提供特定的模拟或数字接口。

系统电源可由连接的电池板或 USB 端口提供。该模块在出厂时已配置为运行 .NET Micro Framework，并作为 Imote2.Builder 套件的一部分出售。

**图 2-11.** *Crossbow Imote2.NET 模块*

Imote2.NET 模块的主要特性和优势如下：

- Marvell `PXA271` 416 MHz XScale 处理器
- Marvell Wireless MMX DSP 协处理器
- 256KB SRAM
- 32MB SDRAM
- 32MB 闪存
- GPIO 端口
- 三个 RS232 UART 串行端口
- 两个 SPI 总线
- 一个 I²C 总线
- 一个 SDIO 卡接口



### 多传感器板

Crossbow 多传感器板允许开发人员从开发周期一开始就着手使用实际传感器。它包含用于光照、湿度和温度的数字校准环境传感器。此外，该板还配备了一个低噪声的数字三轴加速度计，可用于倾斜角度和运动检测。

此外，一个外部连接器提供了四个外部 0V 至 3V 的模拟通道，具有 12 位分辨率，以及一个用于添加数字传感器的 `I2C` 总线。这款独特且多功能的传感器板可插入 Imote2 平台上的扩展板连接器。

多传感器板的功能包括以下内容：

- Sensirion `SHT15` 双温度与湿度传感器
- Texas Instruments `TMP175` 数字温度传感器
- TAOS `TSL265` 可见光与红外光传感器
- ST Micro `LISL02DQ` 三轴加速度计
- Maxim `MAX1363` 模数转换器
- 用于连接外围硬件的 `I²C` 总线接口

#### 开发套件

来自 Crossbow Technology 的 Imote2.Builder 开发套件（见图 2-12）简化并加速了无线传感器应用的设计。该开发套件售价为 990 美元。

**图 2-12.** *Imote2.Builder*

Imote2.Builder 包含以下功能：

- 三个 Imote2 模块（`IPR2410CA`，板载 .NET Micro Framework）
- 两个 Imote2 电池板（`IBB2400`）
- 两个 Imote2 传感器板（`ITS400CA`）
- 一张包含 .NET Micro Framework 和 Crossbow SDK 的光盘
- 一张包含 Microsoft Visual Studio 2005 评估版的光盘

用于 .NET Micro Framework 的 Crossbow SDK 提供以下软件扩展：

- 用于操作 `ITS400` 多传感器板上所有传感器和接口的驱动程序
- 支持星型网络拓扑的无线网络，使 Imote2 模块集群能够形成自组织无线网络
- 支持 Imote2 模块作为基于 USB 的网关，通过 802.15.4 无线电从单个 Imote2 模块或模块集群中提取丰富数据到 PC
- 嵌入在 Imote2 上的高级电源管理软件，以延长电池寿命

### Adeneo 移植

Adeneo 是完整硬件和定制软件设计的领先者。Adeneo 为嵌入式市场提供完整的交钥匙解决方案，包括医疗、航空电子、交通、零售和工业控制市场。凭借在 Windows Embedded CE 方面九年的经验，以及与硬件供应商和微软的合作关系，Adeneo 是面向功能丰富的高端产品的完整硬件和软件设计的关键合作伙伴。

Adeneo 是微软的移植合作伙伴，它将 .NET Micro Framework 移植到支持 NXP Semiconductors 流行的基于 ARM9 的 NXP `LPC3180` 微控制器，以及 Atmel 基于 ARM9 的 `AT91SAM9261` 处理器。

有关 Adeneo 的更多信息，请访问 [www.adeneo-embedded.com](http://www.adeneo-embedded.com)。从他们的 FTP 服务器，您可以下载一个带有每个开发板示例应用程序的自定义模拟器。

### PHYTEC phyCORE-LPC3180

Adeneo 已将 .NET Micro Framework 移植到属于 PHYTEC `phyCORE` 单板计算机模块系列的 `phyCORE-LPC3180` 硬件上，该模块将微控制器系统的所有核心元件集成在一块超小型板上，旨在确保易于扩展和嵌入到外围硬件中。`phyCORE-LPC3180` 即插即用型单板计算机搭载了 NXP Semiconductors（由飞利浦创立）的 `LPC3180` 微控制器。

`phyCORE-LPC3180` 硬件提供以下主要功能：

- NXP Semiconductors `LPC3180` 208-MHz ARM9 微控制器
- 高达 128MB 的闪存（默认 32MB）
- 高达 128MB 的 SDRAM
- 超小型（60 × 53 mm）单板计算机
- 通过多层印刷电路板（PCB）技术和专用接地引脚实现改进的抗干扰安全性
- GPIO 端口
- 七个 UART 串行端口（三个 RS232 电平端口和四个 TTL 端口）
- 电池缓冲实时时钟
- 两个 SPI 总线
- 两个 `I²C` 总线
- 一个 32-KB `I²C` EEPROM
- 两个 PWM 通道
- 支持多达 64 个按键的 8 × 8 矩阵键盘
- 一个 SD/MMC 卡接口
- 一个 USB On-The-Go (OTG) 接口
- 一个高速捕获端口

PHYTEC 为图 2-13 所示的 PHYTEC `phyCORE-LPC3180` 提供开发板。

**图 2-13.** *PHYTEC phyCORE-LPC3180 开发板*

您可以在 [www.phytec.com](http://www.phytec.com) 找到有关 PHYTEC `phyCORE-LPC3180` 的更多产品信息。

### Atmel AT91SAM9261

`AT91SAM9261` 是 Adeneo 移植了 .NET Micro Framework 的另一个硬件组件，它是一个围绕 `ARM926EJ-S` ARM Thumb 处理器构建的完整片上系统。

`AT91SAM9261` 是一款针对带 LCD 显示屏的应用进行了优化的基于 ARM9 的主机处理器。

`AT91SAM9261` 硬件的主要功能包括以下内容：

- 200-MHz 基于 ARM9 的 `ARM926EJ` 处理器
- 用于 QVGA（320 × 240 × 16 bpp）LCD 面板的 LCD 控制器
- GPIO 端口
- 三个 RS232 USART 串行端口
- 两个 SPI 总线
- 10/100 Mb/s 以太网能力
- 一个用于调试和部署应用程序的 USB 端口
- 一个 USB 设备端口
- 一个 PWM 通道
- 一个 SD/MMC 卡接口

图 2-14 显示了用于 `AT91SAM9261` 模块的 Atmel 开发板，板载 LCD 显示屏。

**图 2-14.** *AT91SAM9261 模块开发板*

您可以在 [www.atmel.com/products/at91](http://www.atmel.com/products/at91) 的 AT91SAM9 系列下找到有关 `AT91SAM9261` 模块的更多信息；此页面仅描述通用硬件。有关 .NET Micro Framework 的相关信息，请访问移植合作伙伴 Adeneo 的页面 [www.adeneo-embedded.com](http://www.adeneo-embedded.com)。

### GHI Electronics Embedded Master

本节介绍 GHI Electronics 的 Embedded Master 模块和开发套件。

Embedded Master 是第一个也是唯一一个将 .NET Micro Framework 的优势与 FAT 文件系统和 USB 主机功能相结合的设备，同时还提供对 .NET Micro Framework 不直接支持的 PWM 和控制器局域网（CAN）的支持。

您可以在 [www.ghielectronics.com](http://www.ghielectronics.com) 和 [www.EmbeddedMaster.com](http://www.EmbeddedMaster.com) 找到有关 Embedded Master 产品的最新信息，您还可以在那里找到包含本机驱动程序的最新固件以及包含托管包装器的 Embedded Master 库。

#### Embedded Master 模块

GHI Electronics Embedded Master 在一个非常小的（1.55 英寸 × 1.55 英寸）OEM 模块上实现了微软的 .NET Micro Framework（见图 2-15）。除了 .NET Micro Framework 的众多优势之外，Embedded Master 还增加了许多其他软件和硬件功能。



### 嵌入式大师

`Embedded Master` 是首款且唯一一款添加了 FAT 文件系统支持（通过 `System.IO` 类的子集实现）和 USB 主机功能的 .NET Micro Framework OEM 设备，允许托管代码访问 SD/MMC 卡以及 U 盘、硬盘等 USB 存储设备上的文件。此外，借助嵌入式 USB 主机/设备协议栈，您还可以使用鼠标、键盘、游戏手柄、打印机和蓝牙适配器等其它 USB 设备。

此外，还原生添加了其它外设库，例如模拟输入（模数转换器）、模拟输出（数模转换器）、`PWM`、`CAN` 总线等。

所有库都编写在 `CLR` 之下、`HAL` 层中，且没有托管库，这使得它们运行速度更快。在 `CLR` 之上，托管包装器允许用户访问非托管库。

#### 硬件特性

`Embedded Master` 硬件提供以下主要特性：

- `LPC2468` 72-MHz ARM7 处理器
- 高达 64MB 的 SDRAM（默认 8MB）
- 4.5MB 闪存
- 一个专用于图形 LCD 的 `SPI` 端口
- 45 个 `GPIO` 端口（其中 30 个可用作中断端口）
- 一个 `SPI` 总线
- 一个 `I²C` 总线
- 4 个 `UART` TTL 串行端口
- 10/100 Mb/s 以太网功能
- 带电池备份的板载实时时钟
- 基于硬件的单调发生器（压电蜂鸣器）
- 支持 USB 主机和 USB 设备
- 两个 `CAN` 通道
- 一个四通道 10 位模数转换器
- 一个 10 位数模转换器
- 一个 SD/MMC 卡接口
- 三个 `PWM` 通道
- –40° 至 85° 工业温度等级

**图 2-15.** *嵌入式大师模块*

#### 开发套件

该开发系统将一个 `Embedded Master 模块` 与一块功能齐全的主板相结合（见图 2-16）。所有可用的外设，包括 `SPI`、`I²C` 和 `UART` 端口，均已引出。

`Embedded Master` 开发套件的主要特性包括：

- 板载 `Embedded Master 模块`
- 板载 128 × 64 像素显示屏（显示 16 级黄色）
- 一个用于 128 × 128 像素彩色显示屏的连接器
- 一个板载 10/100 Mb/s 以太网适配器
- 一个 USB 主机端口
- 两个 USB 设备端口（一个用于应用程序调试和部署，另一个可从嵌入式应用程序作为虚拟 `COM1` 访问）
- 一个带 `RTC` 和 `CTS` 的 `RS232` 串行端口
- 一个 `CAN` 连接器
- 一个 SD/MMC 卡连接器
- 一个压电蜂鸣器
- 七个用户按钮和一个复位按钮

**图 2-16.** *嵌入式大师开发套件*

### emtrion HiCO.ARM9

本节介绍 emtrion 公司基于 ARM9 的 `HiCO.ARM9-Core` 模块和 `HiCO.ARM9-SBC` 开发套件。更多信息，请访问 [www.emtrion.com/hicoarm9_core_en.php](http://www.emtrion.com/hicoarm9_core_en.php)。

#### HiCO.ARM9-Core 模块

emtrion 的 `HiCO.ARM9-Core` 模块（见图 2-17）提供以下主要硬件特性：

- 180-MHz `ATMEL AT91RM9200` ARM9 处理器
- 高达 64MB 的 SDRAM
- 高达 32MB 的闪存
- 一个支持触摸的 QVGA（320 × 240 × 16 bpp）TFT LCD 面板
- 四个 `UART` 串行端口（一个 `RS232` 和三个 TTL 端口）
- `GPIO` 端口
- 一个 `SPI` 总线
- 一个 `I²C` 总线
- 一个板载 10/100 Mb/s 以太网适配器
- 一个带电池缓冲的实时时钟
- 使用串行端口进行应用程序调试和部署
- 支持 USB 主机和 USB 设备
- 一个 SD/MMC 卡接口
- 5V 输入电源

**图 2-17.** *HiCO.ARM9-Core 模块*

#### 开发套件

开发板 `HiCO.ARM9-SBC`（图 2-18）是一款单板计算机，板载 `HiCO.ARM9-Core` 模块和连接器。



## 第 2 章：设备

**图 2-18.** *HiCO.ARM9-SBC*

### 本章小结

现在，您已经了解了可用于.NET Micro Framework 编程的设备及其功能。尽管您可能已经为应用程序选定（甚至订购）了开发板，但您完全可以不使用真实硬件，而是通过可扩展的硬件仿真器来使用.NET Micro Framework。无论如何，了解现有设备的特性与功能都将大有裨益。

是时候编写我们的第一个.NET Micro Framework 应用程序了。在下一章中，我们将介绍.NET Micro Framework SDK、工具和开发环境，您将学习如何编写、编译、部署、执行和调试您的第一个.NET Micro Framework 应用程序。

---

## 第 3 章：入门

在本章中，您将开始使用.NET Micro Framework，并创建您的第一个应用程序。本章涵盖了使用.NET Micro Framework 进行开发的系统要求，并介绍了 Visual Studio，解释了.NET Micro Framework 扩展如何集成并与之配合使用。本章还概述了.NET Micro Framework SDK 中的文件和工具。

### 准备您的系统

请按照本节中的步骤设置您的系统，以便创建.NET Micro Framework 应用程序。

#### 系统要求

为.NET Micro Framework 进行开发需要满足以下条件：

- Microsoft Windows XP 或 Vista
- Microsoft Visual Studio 2005 Standard Edition 或更高版本，并安装 Service Pack 1
- .NET Micro Framework SDK 2.0 版（含 Service Pack 1）或 2.5 版

免费的 Visual Studio Express 版本无法与.NET Micro Framework 一起使用，因为它们完全不允许安装扩展。请务必安装 Visual Studio 2005 Service Pack 1。

> **注意：** 尽管.NET Micro Framework 2.5 SDK 在 Visual Studio 2008 发布数月后才推出，但该 SDK 仅针对 Visual Studio 2005。这是因为 Visual Studio 2008 的集成机制发生了显著变化。微软决定将 Visual Studio 2008 的支持优先级置于其他功能之后，因为 Visual Studio 2005 和 2008 可以并排安装在同一台机器上。

#### 安装 .NET Micro Framework SDK

在设置好开发 PC 并安装 Visual Studio 后，您就可以安装 .NET Micro Framework SDK 了。您可以在 MSDN 官方 .NET Micro Framework 页面 [www.microsoft.com/netmf](http://www.microsoft.com/netmf) 上找到最新 SDK 的链接。

### 使用 Visual Studio 和 .NET Micro Framework

在本节中，您将学习如何使用 Visual Studio 来构建、部署、执行和调试您的第一个 .NET Micro Framework 应用程序。

#### 创建新项目

安装 Visual Studio 和 .NET Micro Framework SDK 后，您可以启动 Visual Studio 并创建一个新的 .NET Micro Framework 项目。选择 **文件** ➤ **新建** ➤ **项目** 将打开一个对话框，您可以在其中输入项目详细信息（见图 3-1）。此对话框允许您输入项目类型、名称和位置。

**图 3-1.** *在“新建项目”对话框中选择新项目类型*

.NET Micro Framework SDK 将 Micro Framework 项目类型集成在 Visual C# 下。您可以从四个与 .NET Micro Framework 相关的项目模板中进行选择：

- **类库**：用于分组和共享代码
- **控制台应用程序**：包含核心库的应用程序
- **窗口应用程序**：使用特殊版本的 Windows Presentation Foundation (WPF) 提供图形用户界面的应用程序
- **设备仿真器**：自定义设备仿真器

#### 您的第一个 .NET Micro Framework 应用程序

现在，是时候创建您的第一个 .NET Micro Framework 应用程序了；我们将按照上一节所述，创建一个 .NET Micro Framework 控制台应用程序。

使用向导创建的新控制台应用程序包含一个 C# 源文件（见清单 3-1），其中包含应用程序的主入口点。`Program.cs` 文件中的代码仅将文本“Hello World!”打印到 Visual Studio 输出窗口。

**清单 3-1.** *新控制台应用程序的默认 C# 代码*

```csharp
using System;
using Microsoft.SPOT;

namespace MFConsoleApplication1
{
    public class Program
    {
        public static void Main()
        {
            Debug.Print(
                Resources.GetString(Resources.StringResources.String1));
        }
    }
}
```

一个新的控制台应用程序包含对核心库 `mscorlib.dll` 和 `Microsoft.SPOT.dll` 的引用。您可以通过 **项目** ➤ **添加引用** 来引用更多的类库。

`Debug` 类的 `Print` 方法接受要打印到输出窗口的文本。您将在下一章中了解更多关于此类的内容。

`Resources.GetString` 方法调用从应用程序的嵌入资源中获取要打印的字符串。您将在第 8 章中了解更多关于资源的内容。模板默认的 C# 代码与 `Debug.Print("Hello World!");` 功能相同。

#### Visual Studio 工作区

Visual Studio 工作区（见图 3-2）包含多个子窗口，包括：

- 源代码编辑器窗口
- 解决方案资源管理器窗口
- 错误列表窗口
- 输出窗口

**图 3-2.** *Visual Studio 工作区*

图 3-2 显示了我们在 Visual Studio 集成开发环境 (IDE) 中的第一个 .NET Micro Framework 项目。解决方案资源管理器以层次结构视图显示项目的文件。引用子项显示所有引用的类库程序集。右键单击引用子项将打开添加更多引用的对话框（见图 3-3）。

在输出窗口中，当您使用调试模式（按 F5）执行第一个应用程序时，可以看到打印出的文本“Hello World!”。

**图 3-3.** *添加类库引用*

#### 设置项目属性

.NET Micro Framework SDK 在项目设置中安装了一个名为 **Micro Framework** 的新页面（见图 3-4），允许您配置 .NET Micro Framework 特定的设置，例如部署。在解决方案资源管理器中，右键单击您的项目项，然后选择 **属性** 以显示配置详细信息。

**图 3-4.** *.NET Micro Framework 项目设置*

图 3-4 中的页面允许您选择用于部署应用程序的目标设备或仿真器。**传输** 下拉列表包含以下传输机制：

- 仿真器
- USB
- 串行
- TCP/IP

根据您选择的传输方式，您可以从 **设备** 下拉列表中选择设备、仿真器或 COM 端口。.NET Micro Framework 提供了一个名为 **Microsoft 仿真器** 的默认仿真器。对于我们的第一个示例，请确保传输设置为 **仿真器**，并且设备选择 **Microsoft 仿真器**。

### 构建、部署、执行和调试



### .NET Micro Framework 入门指南

现在我们已经了解了开发环境并创建了第一个 .NET Micro Framework 应用程序，接下来该运行它了。按 `F5` 或选择**调试 ➤ 开始调试**来运行并调试你的应用程序。实际上，此命令将在模拟器或设备上生成、部署、执行并调试你的应用程序。

若要设置断点，请转到所需的源代码行，然后按 `F9` 或选择**调试 ➤ 切换断点**。当执行在断点处停止后，你可以将鼠标悬停在变量或其他标识符上以获取值或其他信息。若要继续执行，请再次按 `F5`。若要单步执行下一条语句，请按 `F10` 或选择**调试 ➤ 逐过程**。

> **注意：** 如果你选择生成发布版本，断点将不起作用。

#### .NET Micro Framework SDK

现在，我们将更详细地了解随 .NET Micro Framework SDK 一起安装的文件、库和工具。你还将学习如何使用这些提供的工具。

##### 文件结构

.NET Micro Framework SDK 将根据版本号安装到 `Program Files` 文件夹下的一个子目录中。出于兼容性考虑，SDK 2.5 版使用与 2.0 版相同的子文件夹（`v2.0.3036`）。SDK 安装包含以下文件夹：

- **Assemblies：** 此文件夹包含基类库 (BCL) 的所有运行时程序集。
- **Fonts：** `Fonts` 子目录包含两种 `.tinyfnt` 文件格式的字体，可直接用于 .NET Micro Framework。
- **Tools：** 此文件夹包含默认模拟器、共享模拟器库以及 `MFDeploy` 和 `TFConvert` 工具。`Tools` 文件夹还包含一个 `Fonts` 子文件夹，其中包含多个 TrueType 示例字体，可供 `TFConvert` 转换使用。
- **Documentation：** .NET Micro Framework 帮助文件存储在此文件夹中，这些文件已集成到通用 Visual Studio 文档中，并可通过其访问。

.NET Micro Framework SDK 安装还在 `Documents` 文件夹的 `Micro Framework` 子文件夹中提供了一些示例项目。

##### 基类库运行时程序集

你可以在 .NET Micro Framework 安装目录的 `Assemblies` 子目录中找到的运行时库包括：

- `Mscorlib.dll`：核心 .NET 类的一个子集。
- `System.dll`：仅包含 `System.Net` 命名空间。
- `System.Xml.dll`：读取 XML 文件所需的核心 .NET XML 类的一个子集。
- `Microsoft.SPOT.Native.dll`：核心 .NET Micro Framework 类。
- `Microsoft.SPOT.Hardware.dll`：托管硬件驱动程序。
- `Microsoft.SPOT.Graphics.dll`：低级图形类。
- `Microsoft.SPOT.TinyCore.dll`：用于复杂 WPF GUI 的用户界面元素。
- `Microsoft.SPOT.Net.dll`：内部套接字驱动程序。使用网络套接字时，你需要包含 `System.dll` 和 `Microsoft.SPOT.Net.dll`。

此外，还包含了用于 Web 服务设备配置文件 (DPWS) 堆栈的更多程序集。尽管随 .NET Micro Framework 2.5 SDK 版本提供，但 DPWS 堆栈的实现仍处于测试阶段，因此，DPWS 库不会随 .NET Micro Framework SDK 默认安装。安装 SDK 时，你需要选择**全部安装**选项或选择 DPWS 的**自定义安装**选项。

##### MFDeploy 工具

.NET Micro Framework 提供了 .NET Micro Framework 部署工具 (`MFDeploy`)，你可以在 SDK 的 `Tools` 子文件夹中找到它。`MFDeploy` 的主要用途是将你的应用程序复制到设备上。`MFDeploy` 提供 GUI（参见图 3-5），可以从命令行调用，并提供一个 .NET API，因此你可以在生产环境中使用 `MFDeploy`，无需 Visual Studio 即可在设备上复制标准部署。

`MFDeploy` 的功能包括：

- 发现设备并对其执行 ping 操作以测试其是否响应
- 从主设备创建标准部署



[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 39](img/index-66_1.png)

Kuhner_973-XC03.fm 第 42 页 2008 年 3 月 24 日，星期一，下午 3:14

**42**

第 3 章 ■ 入门

- 将应用程序复制到设备
- 升级固件
- 创建和更新设备密钥
- 签名代码
- 设置网络参数和 USB 名称
- 通过 UI 使用，或通过命令行或编程方式自动使用

**图 3-5.** *MFDeploy 工具*

关于此工具的更详细描述，请参阅 MFDeploy 帮助文件。

### 使用 MFDeploy 部署

当你使用 MFDeploy 将应用程序复制到设备时，托管程序集和 `.pe` 文件并不会直接复制到设备上。相反，你需要先使用 Visual Studio 将应用程序部署到主设备。之后，你可以使用 MFDeploy 工具（通过 `目标 ➤ 应用程序部署 ➤ 创建应用程序部署` 菜单命令）从该主设备创建一个应用程序部署映像文件。一旦你以硬盘上的映像文件形式获得了这个标准应用程序部署，你就可以将其复制到多个设备上（通过在 `映像文件` 字段中输入文件路径并点击 `部署` 按钮）。

要升级 .NET Micro Framework 固件，你需要从微软或你的硬件平台供应商处获取映像文件。

映像文件需要采用 Motorola S-record (SREC) 格式，即 `.hex` 格式，并且可以包含你的应用程序和库，或者 .NET Micro Framework 固件。安装映像文件时，MFDeploy 将根据映像文件直接更新设备闪存中的部署扇区。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC03.fm 第 43 页 2008 年 3 月 24 日，星期一，下午 3:14

第 3 章 ■ 入门

**43**

你可以向设备安装多个映像文件。所有包含应用程序的映像文件都有一个入口点，用于描述从何处开始执行你的应用程序代码。

### 签名代码

制造商可能希望防止他人在其设备上市后安装未经授权的代码，因此 MFDeploy 提供了一种对代码进行签名以验证其创建者的方法。

你可以在设备上存储最多两个公钥：一个用于固件，一个用于应用程序。一旦分配了密钥，你只能更新使用正确私钥进行数字签名的设备上的固件或应用程序映像。如果设备上没有固件密钥，你可以安装任何固件。如果没有应用程序密钥，你可以安装任何应用程序。

你可以使用 `目标 ➤ 管理设备密钥 ➤ 创建密钥对` 创建密钥对，并使用 `目标 ➤ 应用程序部署 ➤ 签名部署文件` 对映像文件进行签名。

你也可以使用 `目标 ➤ 管理设备密钥 ➤ 更新设备密钥` 来更新或移除你的设备密钥。这样做需要你拥有私钥，这与签名时的要求相同。

> **注意** 一旦你在设备上存储了应用程序密钥，就无法再使用 Visual Studio 进行部署。Visual Studio 不提供在项目设置中指定密钥的方法，因此你不能将 Visual Studio 用于包含锁定应用程序的设备。要继续使用 Visual Studio 进行部署和调试，你需要先移除该密钥。

### 自动化 MFDeploy

MFDeploy 工具可以通过编程方式实现自动化，这使你在生产环境中拥有比命令行界面更大的灵活性。

为了实现 MFDeploy 的自动化，你需要创建一个 Windows 控制台或 Windows GUI 应用程序项目。你需要向项目中添加对 `MFDeployEngine.dll` 程序集的引用；你可以在 .NET Micro Framework 安装目录的 `Tools` 子目录中找到该程序集。

以下代码行允许你获取所有通过 USB 端口连接到 PC 的 .NET Micro Framework 设备：

```
IList<MFPortDefinition> portDefs = deploy.EnumPorts(TransportType.USB);
```

除了 USB 之外，还有 `Serial` 和 `TCPIP` 传输类型。



一旦发现设备，您就可以连接到该设备。以下代码将连接到找到的第一个设备：

`MFDevice device = deploy.Connect(portDefs[0]);`

`Deploy` 方法会将映像文件部署到已连接的设备。该方法接受一个部署映像文件路径。您可以使用 `MFDeploy` GUI 创建映像文件，如本章前面所述。如果您已对映像文件进行签名，则可以选择指定签名文件的路径；您也可以通过使用 `MFDeploy` GUI 对映像进行签名来创建签名文件，这也已在前面章节中介绍过。

```
if (device.Deploy("c:\\myapp.hex", // 部署映像
    "c:\\myapp.sig", // 签名文件（可选）
    ref entryPoint // 返回应用程序的入口点
    ))
```

`Deploy` 方法返回部署映像文件的入口点。该入口点可用于执行已部署的应用程序：

`device.Execute(entryPoint);`

清单 3-2 中的代码将获取并列出所有连接到 USB 端口的设备。如果至少找到一个设备，应用程序会将已签名的部署映像部署到第一个可用设备，并在该设备上执行已部署的代码。

**清单 3-2.** *自动化 .NET Micro Framework 部署工具*

```
using System;
using Microsoft.NetMicroFramework.Tools.MFDeployTool.Engine;
using System.Collections.Generic;

namespace MFDeployAutomation
{
    class Program
    {
        static void Main(string[] args)
        {
            using (MFDeploy deploy = new MFDeploy())
            {
                // 获取连接到 USB 端口的设备
                IList<MFPortDefinition> portDefs =
                    deploy.EnumPorts(TransportType.USB);

                // 列出设备
                Console.WriteLine("USB 设备：");
                foreach (MFPortDefinition portDef in portDefs)
                {
                    Console.WriteLine(portDef.Name);
                }

                // 如果未找到设备则返回
                if (portDefs.Count == 0)
                {
                    Console.WriteLine("未找到设备。");
                    return;
                }

                // 连接到找到的第一个设备
                using (MFDevice device = deploy.Connect(portDefs[0]))
                {
                    uint entryPoint = 0;
                    if (device.Deploy(
                        "c:\\myapp.hex", // 部署映像
                        "c:\\myapp.sig", // 签名文件（可选）
                        ref entryPoint // 返回应用程序的入口点
                        ))
                    {
                        Console.WriteLine("部署成功。");
                        if (entryPoint != 0) // 检查映像是否有入口点
                        {
                            Console.WriteLine("正在执行应用程序。");
                            device.Execute(entryPoint);
                        }
                    }
                    else
                        Console.WriteLine("部署失败。");
                }
            }
        }
    }
}
```

### TFConvert 工具

.NET Micro Framework 使用 `.tinyfnt` 文件格式来处理字体。这种特殊格式使用固定大小的位图，以更简单的方式渲染字体。在 .NET Micro Framework 安装目录的 `Fonts` 子目录中，包含了两个示例 `.tinyfnt` 字体。要创建适合您应用程序的大小、样式和语言的其他字体，您可以使用 `TFConvert` 工具，从 TrueType 或 OpenType 字体文件创建 `.tinyfnt` 字体。这使您能够选择字符集，甚至可以创建用于显示西里尔文和中文字符的字体。

在 `Tools\Fonts` 子目录中，您可以找到一些来自 Ascender Corporation 的示例 TrueType 字体，您可以将其转换以满足需求。这些免费的示例字体提供了缩减的字符集；完整版本可以从该公司购买。

`TFConvert` 命令行工具位于 .NET Micro Framework 安装目录的 `Tools` 子目录中。`TFConvert` 接受一个字体定义文件的路径，该文件描述了要转换的字体大小、样式和字符。

Windows 安装中提供的系统工具字符映射表（`charmap.exe`）可以帮助您确定要转换的字符或字符范围。

要获取有关使用 `TFConvert` 工具创建 `.tinyfnt` 字体的更多信息，请参阅 .NET Micro Framework SDK 文档，其中对此进行了详细描述。



