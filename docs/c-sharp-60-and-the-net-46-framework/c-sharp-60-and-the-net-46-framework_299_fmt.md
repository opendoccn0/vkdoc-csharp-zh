# Microsoft .NET Core

.NET 的另一个主要跨平台发行版来自微软公司。从 2014 年开始，微软宣布了其完整版（Windows 专用）.NET 4.6 Framework 的一个开源版本，称为 .NET Core。.NET Core 发行版*并非* .NET 4.6 Framework 的完全复制品。相反，.NET Core 专注于构建可以在 Linux、Mac OS X 和 Windows 上运行的 ASP.NET Web 应用程序。因此，你基本上可以将 .NET Core 视为完整 .NET Framework 的一个子集。你可以在 MSDN .NET 博客网站上找到一篇很好的文章，比较和对比完整的 .NET Framework 与 .NET Core 框架。以下是直接链接（但如果链接发生变化，只需在网上搜索 *.NET Core is Open Source* 即可）：

```
http://blogs.msdn.com/b/dotnet/archive/2014/11/12/net-core-is-open-source.aspx
```

幸运的是，C# 的所有特性以及许多关键库都包含在 .NET Core 中。因此，本书的大部分内容将直接映射到这个发行版。但请记住，.NET Core 专注于构建 Web 应用程序，并且不提供桌面 GUI API（例如 WPF 或 Windows Forms）的实现。如果你需要构建跨平台的桌面 GUI 应用程序，Mono 项目是更好的选择。

同样值得注意的是，微软还发布了一个免费、轻量级且跨平台的代码编辑器，以支持 .NET Core 的开发。这个编辑器简称为 `Visual Studio Code`。虽然它肯定不如 Microsoft Visual Studio 或 Xamarin Studio 功能齐全，但它是一个以跨平台方式编辑 C# 代码的有用工具。虽然本书不会使用 `Visual Studio Code`，但你可能想通过以下网站了解更多信息：

```
https://code.visualstudio.com/
```

## 总结

本章的目的是为本书的其余部分奠定必要的概念框架。我首先审视了 .NET 之前技术中存在的一些局限性和复杂性，然后概述了 .NET 和 C# 如何试图简化当前状况。

.NET 基本上归结为一个运行时执行引擎（`mscoree.dll`）和基类库（`mscorlib.dll` 及其相关库）。公共语言运行时（`CLR`）能够托管任何遵循托管代码规则的 .NET 二进制文件（又称程序集）。正如你所见，程序集包含 CIL 指令（以及类型元数据和程序集清单），这些指令使用即时（`JIT`）编译器编译为特定于平台的指令。此外，你还探讨了公共语言规范（`CLS`）和公共类型系统（`CTS`）的作用。随后，我们考察了 `ildasm.exe` 对象浏览工具。

在下一章中，你将了解在构建 C# 编程项目时可以使用的常见集成开发环境（`IDE`）。你会很高兴地知道，在本书中，我将使用完全免费（且功能非常丰富）的 `IDE`，因此你可以零成本开始探索 .NET 世界。