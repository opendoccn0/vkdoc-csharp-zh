# .NET Core 的起源与目标

正如 Rich Lander 在 .NET 博客（[`https://blogs.msdn.microsoft.com/dotnet/2016/06/27/announcing-net-core-1-0/`](https://blogs.msdn.microsoft.com/dotnet/2016/06/27/announcing-net-core-1-0/)）中所言，微软收到了大量关于 ASP.NET 在非 Windows 平台上运行的请求。基于这些请求以及与 Windows 团队关于 Windows Nano 的并行讨论，Project K 应运而生，旨在支持更多平台。

最初的工作重点集中在 ASP.NET 上。为了在其他操作系统上运行，必须移除对 `System.Web` 的依赖。这最终变得相当复杂，并实质上成为了对该框架的一次重写。必须决定哪些内容将被包含在内，在审视不同的 ASP.NET 平台（Web Forms、ASP.NET MVC 和 ASP.NET Web API）后，确定最佳方法是创建一个可用于 Web 应用程序和 RESTful 服务的统一平台。MVC 和 Web API 最终被完全合并到一个框架中（而不是像它们在完整 .NET Framework 中那样是紧密相关的兄弟）。这个新的 Web 开发平台最初被命名为 ASP.NET 5。

新的 Web 平台需要一个数据访问层，Entity Framework 是显而易见的选择。这同样是对 EF 6 的一次实质性重写，最初被命名为 Entity Framework 7。

在我看来，这些是可能选出的最糟糕的名称。我无法告诉你我花了多少时间向客户和会议参与者解释，ASP.NET 5 并不是完整 .NET Framework 的下一个版本，尽管 5 大于 4.6（当时完整 .NET Framework 的版本），而 EF 7 也不是 EF 的下一个版本，尽管 7 大于 6。

好消息是，这一切最终都得到了解决，.NET 平台的跨平台版本被重新命名为“Core”，即 .NET Core、ASP.NET Core 和 Entity Framework Core。这一区分在很大程度上（但不幸的是，并非全部）澄清了围绕不同框架及其在开发者生态系统中定位的困惑。

## 完整 .NET Framework 的未来

那么完整 .NET Framework 及相关框架呢？它们是否已处于维护状态？我是否必须在支持结束前重写所有应用程序？绝对不，两个问题的答案都是否定的！如果对 C# 和 .NET 的持续发展有任何疑问，这本书应该能打消这些疑虑。如果 .NET 没有更新，这本书就不会有涵盖 C# 7.1 和 .NET 4.7 的第八版。

关于不同框架（如 WinForms、Web Forms、WPF、WCF 等）的未来，不断有新的问题出现。诚然，与许多 .NET 框架相关的突破性新闻并不多，但这并不意味着它们已被抛弃。可以说，这些技术已经“完成”。WinForms 和 Web Forms 至今仍被广泛使用，它们没有出现在本书的主要章节中，并不意味着我认为它们不可行；只是除了之前的版本之外，没有什么可报告的新内容。

> **注意**
>
> 完整 .NET Framework 的下一个主要版本是什么，这个问题仍然存在。逻辑上的下一个版本号是 5，但不幸的是，这个数字已经被用过了。我相信一切都会在适当的时候揭晓，而这本书将随时为您提供全面的报道。

## .NET Core 的目标

在 Windows 之外的其他操作系统上运行是一个足够宏大的目标，但这并不是新平台的唯一目标。作为一个生产级框架，.NET 自 2002 年就已存在，自那以后发生了很多变化。开发者变得更聪明，计算机变得更快，用户的需求增加了，移动端已成为主导力量（仅举几例）。

以下是 .NET Core 的一些目标：

- **跨平台支持**：.NET Core 可以在 Windows、Linux 和 macOS 上运行。.NET Core 应用程序可以使用 Visual Studio Code 或 Visual Studio for Mac 跨平台构建。此外，Xamarin 的加入将 iOS 和 Android 也纳入了支持的部署平台。
- **性能**：.NET Core 的性能始终位居所有相关性能排行榜的前列，并且每个版本都带来了额外的改进。
- **可移植类库**：可在所有 .NET 运行时上使用。.NET Core 引入了 .NET Standard，这是一个正式的规范，旨在为 .NET 运行时行为建立统一性。
- **可移植或独立部署**：.NET Core 应用程序可以随框架一起部署，也可以使用机器范围的 .NET Core 安装。
- **完整的命令行支持**：.NET Core 将完整的命令行支持作为首要目标。
- **开源**：如前所述，.NET Core 及其文档完全开源，并接受来自全球开发者社区的拉取请求。
- **与完整 .NET Framework 的互操作性**：.NET Core 2.0 版本允许引用 .NET Framework 库。

我相信微软审视了完整 .NET Framework 中的现有代码库，并在考虑既定目标后，意识到既要改变完整 .NET Framework 又要保持所有生产应用程序继续运行是不可能的。这几乎要求对 .NET 进行完全重写，而不仅仅是 ASP.NET。

现在，让我们更详细地看看这些目标。

### 跨平台支持

如前所述，.NET Core 应用程序不限于在基于 Windows 的操作系统上运行。这为使用 .NET 和 C# 部署（和开发）应用程序提供了广泛的选择。.NET Core 的初始版本支持 Windows（当然）、macOS、多个 Linux 发行版，以及通过 Xamarin 支持的 iOS 和 Android。随后的每个版本都包含了新的发行版并扩展了对 Linux 的版本支持。要查看最新的受支持操作系统列表，请参考 [`https://github.com/dotnet/core/blob/master/roadmap.md#technology-roadmaps`](https://github.com/dotnet/core/blob/master/roadmap.md#technology-roadmaps)。

您可能想知道跨平台版本的 .NET 将如何帮助您。毕竟，您可能已经专注于 Windows，并在 Windows 机器上（或在使用虚拟化技术的 Mac 上）进行开发。

#### 在任何地方开发 .NET Core 应用程序

使用 .NET Core，您可以在任何地方构建 Web 和移动应用程序。Visual Studio 仍然在 Windows 上运行（当然），但现在有了 Visual Studio for Mac，因此您可以直接在 Mac 上开发 .NET Core 应用程序。并且，借助基于文件的项目系统（稍后介绍），您可以使用像 Visual Studio Code 这样的跨平台工具进行 .NET Core 开发。

#### 额外的部署选项

虽然经验丰富的 .NET 开发者已经让他们的应用程序在 Windows 上运行，但 .NET Core 带来了额外的部署选项。Linux 服务器通常比 Windows 服务器维护成本更低，尤其是在云环境中，因此能够将您的 Web 应用程序和服务部署到 Linux 可以显著节省成本。这对于初创公司以及希望减少 Windows 服务器数量的公司尤其有利。

#### 容器化

除了对 Linux 发行版的支持外，.NET Core 还支持 .NET Core 应用程序的容器化。像 Docker 这样的流行容器供应商显著降低了将应用程序发布到不同环境（例如，从开发环境到测试环境）的复杂性。应用程序和必要的运行时文件（包括操作系统）都捆绑在一个（请原谅这个循环引用）容器中。然后，这个容器被从一个环境复制到另一个环境，无需担心安装问题。随着 Windows 和 Azure 增加对 Docker 的支持，这一方案变得更加出色。