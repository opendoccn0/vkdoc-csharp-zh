# 部署

我们在实现持续交付流程方面已经取得了长足的进步。我们在第 16 章中研究了单元测试，并在第 22 章中介绍了其他类型的自动化测试。我们在第 26 章中涵盖了生成自动化以及在生成服务器上运行测试。因此，现在是时候完成我们的工作，实现完全自动化的交付流程了。

在本章中，我们将重点介绍应用程序部署以及在专用测试服务器上运行自动化测试。图 27-1 展示了整体的构建-部署-测试流程，我们将通过尽可能少的努力，在默认模板中添加测试服务器上的部署和测试活动。

![9781430243441_Fig27-01.jpg](img/9781430243441_Fig27-01.jpg)

图 27-1. 构建-部署-测试流程

## 设计部署解决方案

部署存在一个大问题：所有解决方案都是独一无二的。很可能很少有构建的应用程序能够使用完全相同的解决方案来安装它们。

但当然，如果我们审视需求，会发现许多相似之处，并且构成部署解决方案的步骤大多相当简单。通常，我们需要将一组文件组装成一个发布包。我们需要处理配置数据，例如连接字符串和 Web 服务地址。然后，我们可能需要设置目标环境，例如通过创建和配置 Web 服务或网站。最后，我们通常有一个数据库需要在部署过程中安装或升级。

实现部署解决方案有许多不同的选择，例如，我们可以使用以下工具来打包和部署我们的应用程序：

- `XCopy` 或 `RoboCopy`：最简单的解决方案通常是正确的选择。对于内部应用程序，只需将应用程序文件复制到目标环境即可成为一种简单且合适的解决方案。

有关 `RoboCopy` 的更多信息，请访问 [`technet.microsoft.com/en-us/library/cc733145`](http://technet.microsoft.com/en-us/library/cc733145)。

- `ClickOnce`：对于希望在 Intranet 上提供的 Windows 应用程序来说，这是一个不错的选择。使用 `ClickOnce`，我们可以让生成流程创建一个 `ClickOnce` 包，然后将该包复制到文件共享，用户从该共享运行应用程序。`ClickOnce` 会在客户端计算机上安装和更新应用程序。

您可以在 [`msdn.microsoft.com/en-us/library/t71a733d(v=vs.110).aspx`](http://msdn.microsoft.com/en-us/library/t71a733d(v=vs.110).aspx) 阅读有关 `ClickOnce` 部署的更多信息。

- `Windows Installer`：Visual Studio 2012 中没有内置创建 `Windows Installer` 包的支持，因此我们必须使用第三方产品来创建安装程序。使用第三方解决方案（如 `Wix` 或 `InstallShield LE`）来创建 `Windows Installer` `MSI` 安装包，当然是打包应用程序最灵活的解决方案。然后可以将 `MSI` 文件复制到目标环境，并使用 Visual Studio Lab Management 代理或支持远程执行的工具（如 `PsExec`、`WMI` 或 `PowerShell`）进行安装。

有关使用 `Wix` 创建安装包的信息，请访问 [`wixtoolset.org/`](http://wixtoolset.org/)。

- `WebDeploy`：对于 Web 应用程序，我们可以使用 Visual Studio 2010 引入的 `WebDeploy` 框架。`WebDeploy` 框架允许我们直接部署到目标环境，或者创建一个安装包，我们可以将其分发到目标环境并在那里运行（例如，当我们想要部署到运行在不同网络上的生产服务器时）。`WebDeploy` 包含许多部署功能，包括文件复制、网站配置和数据库管理。还有一个用于管理特定环境 Web 配置的功能，称为 Web 配置转换，它使用 `Xslt` 模式修改 Web 配置文件以适应目标环境。

有关 `WebDeploy` 的更多信息，请访问产品网站 [`www.iis.net/download/WebDeploy`](http://www.iis.net/download/WebDeploy)。

- `PowerShell`：`PowerShell` 环境提供高级脚本功能，可用于从简单的文件复制操作到完整的网站远程配置等各种任务。

在 [`technet.microsoft.com/en-us/library/bb978526.aspx`](http://technet.microsoft.com/en-us/library/bb978526.aspx) 阅读有关 `PowerShell` 的更多信息。

- 数据库：要创建或更新数据库，我们可以使用 Visual Studio 2010 或 SQL Server 2012 Data Tools 中的数据库部署工具。这些工具既可以部署新数据库，也可以根据两个数据库之间的差异自动生成升级脚本。

## 部署到 Windows Azure