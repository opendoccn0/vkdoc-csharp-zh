# 当 ASP.NET 发布时……

多年前 ASP.NET 发布时，其宣传的优势之一便是跨浏览器支持。开发者只需维护一套代码库，这套代码库就能在所有现代浏览器中运行。在大多数情况下，这确实是真的。无论你使用哪种浏览器，应用程序都能正常运行。然而，要想获得 ASP.NET 控件提供的所有高级功能，你必须使用最新版本的 Internet Explorer。如果你使用任何其他浏览器，实际上会获得一个功能较少的降级版网站。

验证控件就是一个典型的例子。如果你使用的浏览器被 ASP.NET 识别为“高级”浏览器，你就可以利用客户端验证。如果你使用任何其他浏览器，验证控件仍然有效，但需要回发到服务器才能进行验证。因此，尽管 ASP.NET 具备跨浏览器能力，但用户根据所使用的浏览器不同，会获得不同的体验。

有了 Silverlight，这种情况就改变了。微软再次提出了“跨浏览器”这个术语，并且还增加了“跨平台”——而这一次他们是认真的。作为开发者，你可以创建 Silverlight 应用程序，并确信它在所有受支持的平台和浏览器上运行效果完全相同。

目前，有两个平台得到支持。自然，第一个是基于 Windows 的平台，第二个是 Mac OS 平台。至于浏览器支持，目前涵盖了 Internet Explorer、Firefox、Safari 和 Google Chrome。

这留下了一个大型平台未获支持：Linux。尽管微软没有计划支持 Linux，但其他组织有计划。Moonlight 是 Silverlight 的一个开源实现，主要针对基于 Linux 的操作系统。Moonlight 是 Mono 项目的一部分，这是一个开源计划，旨在 Linux、Solaris、Mac OS X、Windows 和 Unix 上开发和运行 .NET 客户端和服务器应用程序。

尽管 Moonlight 将 Silverlight 的功能带到了 Linux，但该项目落后于微软激进的发布周期。

## .NET Framework 的跨平台版本

Silverlight 1.0 由微软于 2007 年夏季发布，但这个版本只支持在客户端解释执行的 Ecma 语言。尽管对于已经熟悉客户端脚本的开发者来说，Silverlight 1.0 运行良好，但许多开发者将目光投向了 Silverlight 的第二个版本，即版本 2。Silverlight 1.0 或多或少直接与 Flash 竞争——有人称其为微软的“Flash 杀手”。然而，真正令人兴奋的是 Silverlight 2。

Silverlight 2 及更高版本包含其自身的 .NET Framework 跨平台版本，这意味着它拥有自己的公共语言运行时 (CLR)、完整的类型系统，以及一个 .NET Framework 编程库，你可以在 Visual Studio 2010 中使用它来在浏览器中构建丰富的用户体验。

## 使用熟悉的技术

微软非常擅长创建使应用程序开发变得简单的工具。Visual Studio 集成开发环境 (IDE) 已经存在了相当长一段时间，尽管新功能不断添加到该工具中，但环境本身始终保持高度一致。

Silverlight 开发也不例外。开发 Silverlight 应用程序的核心是 Visual Studio 2010，这是 Visual Studio 漫长历史中的最新版本。这赋予了 Silverlight 一个明显的优势，因为开发者无需学习如何使用新的开发环境。

除了 Visual Studio，微软还有一套名为 Expression Studio 的工具。这套工具中包含了 Microsoft Expression Blend，用于编辑和创建 Silverlight 应用程序的 XAML。

尽管 Expression Blend 看起来完全不同，但它仍然拥有许多与 Visual Studio 相同的元素。此外，Expression Blend 基于与 Visual Studio 相同的项目工作。这意味着

[www.it-ebooks.info](http://www.it-ebooks.info/)

![img/00115.jpeg](img/00115.jpeg)