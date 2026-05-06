# 引言

微软 Windows 8 提供了一个新的多功能平台，用于开发 Windows 8 应用商店应用程序，这些应用程序采用“现代”触摸优化的用户界面概念，可在不同的 Windows 8 设备（PC、平板电脑和手机）上运行。

本书提供了使用 XAML 和 C# 以及 HTML5、JavaScript 和 CSS3，遵循模型-视图-视图模型（MVVM）设计模式开发 FinanceHub Windows 8 应用商店应用程序的分步说明。

本书是一本快节奏的指南，介绍如何为 PC、平板电脑和手机创建 Windows 8 应用程序。无论您使用 C# 还是 JavaScript、XAML 还是 HTML5 和 CSS3，本书都将教您如何使用 MVVM 模式为您的 Windows 8 应用程序带来优雅、强大、快速和可重用性。具备 XAML 和 C# 或 HTML5、CSS3 和 JavaScript 的经验将有助于快速掌握这些概念。

在我们深入开发 FinanceHub Windows 8 应用程序之前，让我们快速了解以下内容：

- 模型-视图-视图模型（MVVM）模式
- Windows 8 应用商店应用程序
- 我们将作为本书一部分开发的 FinanceHub Windows 8 应用商店应用程序
- 本书结构

## 模型-视图-视图模型（MVVM）模式



我们已建立了诸如模型-视图-控制器（MVC）和模型-视图-展示器（MVP）等设计模式，这些模式使应用程序设计能够将应用程序的外观（用户界面的观感）与应用程序对用户操作的响应方式（实现业务逻辑并与数据源集成）分离开来。随着基于 XAML 的框架及其数据绑定、数据模板、命令和行为等功能的引入，一种增强型的 MVVM 设计模式应运而生，该模式能够利用上述基于 XAML 的框架功能，并在表示层与业务层之间实现分离。

MVVM 模式主要源自 MVC 设计模式的概念。因此，如果你熟悉 MVC 设计模式，就会发现 MVVM 与 MVC 设计模式的概念有许多相似之处。MVVM 模式通过允许用户为表示层和业务层定义并实现明确的角色与职责，并在这些层之间执行集成，从而实现了层与层之间的分离。

图 1 展示了 MVVM 设计模式的三个核心类——`View`类、`ViewModel`类和`Model`类。

![9781430249085_unFM-02.jpg](img/9781430249085_unFM-02.jpg)

图 1. MVVM 设计模式的核心类

- `View`类——定义应用程序的用户界面。它表示应用程序用户界面的结构、布局、视觉行为及样式。对于 Windows 8 应用商店应用程序，你可以使用 XAML 或 HTML5 来定义应用程序的视图。根据应用程序的需求和设计，应用程序可以包含一个或多个`View`类。
- `ViewModel`类——封装视图的表示逻辑和数据。它通过实现`ViewModel`中所需的属性和命令，来管理视图与所需模型类的交互，以支持数据绑定和变更通知事件。`ViewModel`类不包含任何用户界面。根据应用程序的需求和设计，应用程序可以包含一个或多个`ViewModel`类。我们将使用 C#（针对基于 XAML 的视图）和 JavaScript（针对基于 HTML5 的视图）来实现本书后续将开发的 FinanceHub 应用程序所需的`ViewModel`类。
- `Model`类——封装应用程序数据和相关的业务逻辑，以实现最大程度的数据完整性和一致性。它主要实现应用程序数据模型，与数据源集成，并实现数据检索和验证所需的业务逻辑，以确保数据的完整性和一致性。`Model`类不包含任何用户界面。根据应用程序的需求和设计，应用程序可以包含一个或多个`Model`类。我们将使用 C#（针对基于 XAML 的视图）和 JavaScript（针对基于 HTML5 的视图）来实现本书后续将开发的 FinanceHub 应用程序所需的`Model`类。

## Windows 8 应用商店应用程序

微软发布了最新版本的操作系统 Windows 8，该操作系统旨在提供下一代触控优化的应用程序，这些应用程序可以在从个人电脑、平板电脑到支持不同形态的 Windows 8 手机等各种 Windows 设备上无缝运行。这些触控优化的下一代 Windows 8 应用程序被称为 Windows 8 应用商店应用程序。

Windows 8 平台引入了一个新的 Windows 运行时（WinRT）框架，该框架为 XAML 和 JavaScript（WinJS）提供了一套新的 API 和用户控件，以支持 Windows 8 应用商店应用程序的开发。Windows 8 平台还引入了新的用户界面概念，例如超级按钮栏和应用栏，这些应在应用程序设计时予以考虑。



## Windows 8 开发平台

Windows 8 开发平台使您能够开发 Windows 8 应用商店应用程序，不仅可以使用 `.NET` 语言（如 `Visual Basic .NET` 和 `C#`）以及 `XAML` 来定义表示层，还可以使用更通用的语言（如 `C++` 和 `JavaScript`）以及 `HTML5` 和 `CSS3` 来定义表示层。您必须安装 Windows 8 和 `Visual Studio 2012` 才能开发 Windows 8 应用程序。

请注意，在本书中，我将交替使用“Windows 8 应用商店应用程序”和“Windows 8 应用程序”这两个词。

## FinanceHub Windows 8 应用商店应用程序

我们将使用 `XAML` 和 `C#` 以及 `HTML5`、`CSS3` 和 `JavaScript`，并利用 Visual Studio Windows 应用商店默认的 `XAML` 和 `JavaScript` 应用程序项目模板，开发一个 FinanceHub Windows 8 应用商店应用程序，以演示如何为 Windows 8 应用程序最佳地实现 MVVM 设计模式。

FinanceHub 应用程序允许您添加/删除股票以创建股票观察列表，从而监控您喜爱的股票。该应用程序包含两个主要视图：

*   第一个视图是主页，显示您喜爱的股票及其最新的股价更新。
*   第二个视图是股票详情视图，提供所选股票的详细信息。

它还将实现一个 Windows 8 应用栏，允许从您的观察列表中添加或删除一只或多只股票。

图 2 显示了主页，图 3 显示了 FinanceHub Windows 8 应用程序的股票详情页面。

![9781430249085_unFM-03.jpg](img/9781430249085_unFM-03.jpg)

图 2.  *FinanceHub Windows 8 应用商店应用程序的主页，显示股票观察列表以及带有“添加股票”浮出控件的应用栏*

![9781430249085_unFM-04.jpg](img/9781430249085_unFM-04.jpg)

图 3.  *FinanceHub Windows 8 应用商店应用程序的股票详情页面，显示所选股票信息*

## 本书结构

本书包含六章。

*   前四章专注于使用 `XAML` 和 `C#` 并遵循 MVVM 设计模式开发 FinanceHub Windows 8 应用程序。
*   第 5 章和第 6 章将描述如何使用 `HTML5`、`CSS3` 和 `JavaScript` 并遵循 MVVM 设计模式开发 FinanceHub Windows 8 应用程序。

### 第 1 章：设置 Windows 8 应用程序项目

第一章提供有关如何设置开发环境以开始 Windows 8 应用程序开发的信息。它还将创建一个 FinanceHub `XAML` Windows 8 应用程序的骨架，该骨架要求用户遵循并实现 MVVM 设计模式。

### 第 2 章：实现视图

第二章将实现所需的视图类，以按照分层导航模式构建 FinanceHub 应用程序的用户界面（主页、股票详情视图、应用栏以及添加和删除股票视图）。在构建用户界面的同时，我们将探讨 `XAML` 中的一些关键增强功能以及 WinRT 中引入的一些新属性。

### 第 3 章：实现模型

第三章将实现轻量级模型类，这些类定义了可序列化和可反序列化的股票数据模型，并将实现添加和删除股票操作功能的先决条件。在实现过程中，我们将探索并使用 `.NET Framework 4.5` 中引入的一些新特性。

### 第 4 章：实现 ViewModel

第四章将实现 ViewModel 类，以支持股票信息绑定到 `StocksPage`、`StockDetails` 和 `RemoveStock` 视图，以及应用程序导航。它还将实现操作命令以支持股票选择以及添加和删除股票操作。我们还将重新审视项目的早期实现，以移除硬编码信息并将其绑定到 ViewModel 属性和命令。

### 第 5 章：HTML5、JavaScript 和 Windows 8 应用程序

第五章将快速概述 `HTML5`、`JavaScript` 以及开发 JavaScript 程序的最佳实践。我们还将了解 Microsoft Windows 8 开发平台和开发工具，以支持使用 `HTML5` 和 `JavaScript` 开发 Windows 8 应用商店应用程序。

### 第 6 章：HTML5 和 JavaScript 中的视图、模型和 ViewModel 结构

第六章也是本书的最后一章，将创建一个基于导航模板的 Windows 8 JavaScript 应用程序项目，并设置支持基于 MVVM 实现的结构。我们将实现 FinanceHub 应用程序的视图、模型和 ViewModel，并包含本书前几章中使用 `XAML` 和 `C#` 实现的所有功能。

## 源代码

您可以从 Apress 网站下载本书的完整源代码。源代码包含每章的相关章节编号文件夹中的代码。某些章节可能包含子文件夹，以演示逐步实现过程。

