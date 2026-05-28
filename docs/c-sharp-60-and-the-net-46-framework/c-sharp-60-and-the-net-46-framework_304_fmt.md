# Microsoft Visual Studio 家族成员

Microsoft Visual Studio 家族成员功能强大且相当复杂。事实上，如果你主要（甚至唯一）的兴趣是在 Windows 机器上构建 .NET 程序并在 Windows 机器上运行它们，那么 Visual Studio 很可能就是你唯一需要的 IDE。然而，回顾第 1 章，.NET 平台可以在多种操作系统上运行。鉴于此，请允许我指出一个关键的跨平台 IDE。

## Xamarin Studio 的作用

第 1 章 提到了 Mono 平台的作用。回顾一下，这个 .NET 的跨平台实现附带了大量用于构建软件的命令行工具。虽然你可以使用简单的文本编辑器和命令行 C# 编译器构建一个完整的 .NET 程序，但这很快就会变得非常繁琐！

`Xamarin Studio` 是一个免费的 .NET IDE，可在 Windows、Mac OS X 和 Linux 上运行。它与 `Visual Studio Community` 类似，支持多种编程语言（包括 `C#`），并提供功能丰富的代码编辑器、可视化调试器和 GUI 设计器。如果你打算在非 Microsoft 操作系统上构建 .NET 软件，这个 IDE 将是你的不二之选。你可以从以下网址下载（并阅读相关文档）此工具：

```
http://xamarin.com/
```

![Image](img/image01664.jpeg) **注意** 在已安装 `Visual Studio Community` 的机器上安装 `Xamarin Studio` 是完全可行的。但是，请务必在安装 `Xamarin Studio` 之前关闭 Visual Studio IDE，以确保安装过程顺利。

安装此 IDE 后，你可以通过“文件”![image](img/image01665.jpeg)“新建”![image](img/image01665.jpeg)“解决方案”菜单选项创建新项目。在这里，你可以从各种模板中进行选择，并选择你喜欢的编程语言。在图 2-17 中，你可以看到熟悉的 `C#` 控制台应用程序类型。

![9781484213339_Fig02-17.jpg](img/image01693.jpeg)

图 2-17. 在 `Xamarin Studio` 中创建新解决方案

创建新项目后，鉴于你到目前为止对 Visual Studio IDE 的探索，你会发现此 IDE 的基本功能相当熟悉。在图 2-18 中，你可以看到 IntelliSense 和项目导航功能运行良好。

![9781484213339_Fig02-18.jpg](img/image01694.jpeg)

图 2-18. `Xamarin Studio` 代码编辑器

由于 `Xamarin Studio` 能够在非 Microsoft 操作系统上运行，因此如果此 IDE 在 Mac OS X 或 Linux 上使用，它将使用 Mono 运行时和 Mono 工具集，这并不令人意外。然而，`Xamarin Studio` 也可以在 Windows 操作系统上完美运行。鉴于此，你可以针对 Microsoft .NET 平台或 Mono 平台（前提是你确实安装了 Mono）编译你的 `C#` 代码。要选择你的目标平台，请使用“工具”![image](img/image01665.jpeg)“选项”菜单选项，然后选择“.NET 运行时”（参见图 2-19）。

![9781484213339_Fig02-19.jpg](img/image01695.jpeg)

图 2-19. 在 `Xamarin Studio` 中选择 .NET 运行时

虽然我不会在本书中使用 `Xamarin Studio`，但你会很高兴地知道，本书中创建的大部分编码项目在非 Microsoft 系统上都能完美运行。因此，如果你想在 Mac OS X 或 Linux 上学习本书内容，你将能够相当顺利地进行。但请注意，Mono 平台不支持 Windows Presentation Foundation (`WPF`) `API`，因此你将无法在非 Microsoft 操作系统上构建 `WPF` 应用程序。然而，Mono 确实支持本书中使用的大部分 `API`（你学习第 3 章 到第 24 章 以及大部分 Web 开发内容时不会有任何问题）。

![Image](img/image01664.jpeg) **注意** 有关 Microsoft .NET 哪些方面得到完全支持的详细信息，请参阅 Mono 文档（`www.mono-project.com/docs/`）。

## 总结

如你所见，你有很多新工具可供使用！本章的目的是向你介绍 `C#` 程序员在开发过程中可能用到的主要编程工具。如前所述，如果你只对在 Windows 开发机器上构建 .NET 应用程序感兴趣，那么最好的选择是下载 `Visual Studio Community` 版。同样如前所述，本书的这一版将使用这个特定的 IDE 进行后续讲解。因此，后续的截图、菜单选项和可视化设计器都将假设你使用的是 `Visual Studio Community`。

如果你想使用 Mono 平台构建 .NET 应用程序，或者想在非 Windows 操作系统上构建软件，那么 `Xamarin Studio` 将是你最好的选择。虽然此 IDE 与 `Visual Studio Community` 不完全相同，但在本书的大部分内容中使用此工具应该不会有什么问题。至此，第 3 章 将开始讲解 `C#` 编程语言。