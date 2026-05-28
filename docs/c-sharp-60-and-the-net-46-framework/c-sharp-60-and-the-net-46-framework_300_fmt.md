# 第 2 章：构建 C# 应用程序

![image](img/image01666.jpeg)

作为 C# 程序员，你可以从众多工具中选择来构建 .NET 应用程序。你选择的工具主要基于三个因素：相关成本、你用于开发软件的操作系统以及你针对的计算平台。本章的目的是概述支持 C# 语言的最常见的集成开发环境（IDE）。请理解，本章不会详细介绍每个 IDE 的每一个细节；它将为你提供足够的信息，以便你在阅读本书时选择你的编程环境，并为你打下进一步学习的基础。

本章的第一部分将考察微软的一系列 IDE，这些 IDE 支持在 Windows 操作系统（`7`、`8.x` 和 `10`）上开发 .NET 应用程序。正如你将看到的，其中一些 IDE 仅用于构建以 Windows 为中心的应用程序，而另一些则支持为其他操作系统和设备（如 Mac OS X、Linux 或 Android）构建 C# 应用程序。本章的后半部分将考察一些可以在非 Windows 操作系统上运行的 IDE。这使得开发人员能够使用苹果电脑以及 Linux 发行版来构建 C# 程序。

![Image](img/image01664.jpeg) **注意** 本章将概述相当多的 IDE。然而，本书将假设你使用的是（完全免费的）`Visual Studio Community Edition` IDE。如果你想在不同的操作系统（Mac OS X 或 Linux）上构建你的应用程序，本章将为你指明正确的方向；但是，你的 IDE 将与本书中的各种截图有所不同。

## 在 Windows 操作系统上构建 C# 应用程序

正如你将在本章中看到的，你可以选择多种 IDE 来构建 C# 应用程序；有些来自微软，有些来自第三方（其中许多是开源的）供应商。现在，不管你怎么想，许多微软 IDE 是完全免费的。因此，如果你主要感兴趣的是在 Windows 操作系统（`7`、`8.x` 或 `10`）上构建 .NET 软件，你将发现以下主要选项：

*   `Visual Studio Express`

*   `Visual Studio Community`

*   `Visual Studio Professional`（或更高版本）

虽然这些 IDE 提供类似的功能，但它们的主要区别在于企业级功能的数量和支持的项目类型数量。例如，`Visual Studio` 的 Express 版本缺少一些复杂的数据库集成工具和 `Visual Studio 2015 Professional` 中包含的针对其他 .NET 语言（如 `F#` 和 `Python`）的专门项目模板。`Visual Studio Community Edition` 支持与 `Visual Studio 2015 Professional` 相同的项目类型，但它仍然缺少一些在企业开发环境中最有用的功能（例如与 `Team Foundation Server` 的完全集成）。幸运的是，每个 IDE 都配备了复杂的代码编辑器、关键的数据库设计器、集成的可视化调试器、用于桌面和 Web 应用程序的 GUI 设计器等。首先，让我们从考察 Express 系列 IDE 的作用开始。