# 启用元数据交换

回想一下，WCF 客户端应用程序通过中间代理类型与 WCF 服务通信。虽然您可以完全手动编写代理代码，但这样做既繁琐又容易出错。理想情况下，您可以使用工具来生成必要的底层代码（包括客户端 `*.config` 文件）。值得庆幸的是，.NET Framework 4.7 SDK 为此提供了一个命令行工具（`svcutil.exe`）。此外，Visual Studio 通过其“项目”➤“添加服务引用”菜单选项提供了类似的功能。

然而，为了让这些工具生成必要的代理代码/`*.config` 文件，它们必须能够发现 WCF 服务接口和任何定义的数据合约的格式（例如方法名称和参数类型）。

元数据交换（MEX）是一种 WCF 服务行为，您可以使用它来微调 WCF 运行时如何处理您的服务。简而言之，每个 `<behavior>` 元素可以定义给定服务可以订阅的一组活动。WCF 提供了许多现成的行为，并且可以构建您自己的行为。

MEX 行为（默认情况下禁用）将拦截通过 HTTP GET 发送的任何元数据请求。如果您希望允许 `svcutil.exe` 或 Visual Studio 自动创建所需的客户端代理 `*.config` 文件，则必须启用 MEX。

启用 MEX 只需使用适当的设置调整主机的 `*.config` 文件（或编写相应的 C# 代码）。首先，您必须为 MEX 添加一个新的 `<endpoint>`。其次，您需要定义一个 WCF 行为以允许 HTTP GET 访问。第三，您需要使用 `<service>` 元素上的 `behaviorConfiguration` 属性将此行为按名称关联到您的服务。最后，您需要添加一个 `<host>` 元素来定义此服务的基址（MEX 将在此处查找要描述的类型的位）。

**注意**：如果您将表示基址的 `System.Uri` 对象作为参数传递给 `ServiceHost` 构造函数，则可以跳过最后一步。

考虑以下更新的主机 `*.config` 文件，该文件创建了一个自定义 `<behavior>` 元素（名为 `EightBallServiceMEXBehavior`），该元素通过 `<service>` 定义中的 `behaviorConfiguration` 属性关联到您的服务：

您现在可以重新运行您的服务主机应用程序，并使用您选择的 Web 浏览器查看其元数据描述。为此，请在主机仍在运行时将地址作为 URL 输入，如下所示：

```
http://localhost:8080/MagicEightBallService
```

一旦您进入 WCF 服务的主页（见图 23-5），您将获得有关如何以编程方式与此服务交互的基本详细信息，以及通过单击页面顶部的超链接查看 WSDL 合约的方法。回想一下，Web 服务描述语言（WSDL）是一种描述给定终结点上 Web 服务结构的语法。

![A340876_8_En_23_Fig5_HTML.jpg](img/A340876_8_En_23_Fig5_HTML.jpg)

**图 23-5.** 使用 MEX 准备查看元数据

您的主体现在公开了两个不同的终结点（一个用于服务，一个用于 MEX），因此您的主机控制台输出将如下所示：

```text
***** 基于控制台的 WCF 主机 *****
***** 主机信息 *****
地址: http://localhost:8080/MagicEightBallService
绑定: BasicHttpBinding
协定: IEightBall
地址: http://localhost:8080/MagicEightBallService/mex
绑定: MetadataExchangeHttpBinding
协定: IMetadataExchange
**********************
服务已就绪。
```

## 构建 WCF 客户端应用程序

现在主机已就绪，最后一项任务是构建一个软件来与此 WCF 服务类型通信。虽然你可以选择走一条漫长的道路，手动构建必要的基础设施（这是一项可行但劳动密集型的工作），但 .NET Framework 4.7 SDK 提供了多种方法来快速生成客户端代理。

### 使用 `svcutil.exe` 生成代理代码

构建客户端代理的第一种方法是使用 `svcutil.exe` 命令行工具。使用 `svcutil.exe`，你可以生成一个新的 C# 语言文件，该文件代表代理代码本身，以及一个客户端配置文件。你可以通过将服务端点指定为第一个参数来执行此操作。使用 `/out:` 标志来定义包含代理的 `*.cs` 文件的名称，并使用 `/config:` 选项来指定生成的客户端 `*.config` 文件的名称。

假设你的服务当前正在运行，以下传递给 `svcutil.exe` 的命令集将在工作目录中生成两个新文件（当然，应在开发人员命令提示符中作为单行输入）：

```
svcutil http://localhost:8080/MagicEightBallService
/out:myProxy.cs /config:app.config
```

如果你打开 `myProxy.cs` 文件，你将找到 `IEightBall` 接口的客户端表示形式，以及一个名为 `EightBallClient` 的新类，该类本身就是代理类。此类派生自泛型类 `System.ServiceModel.ClientBase<T>`，其中 `T` 是已注册的服务接口。

除了许多自定义构造函数之外，代理的每个方法（基于原始接口方法）都将实现为使用继承的 `Channel` 属性来调用正确的服务方法。以下是代理类型的部分快照：

```
[System.Diagnostics.DebuggerStepThroughAttribute()]
[System.CodeDom.Compiler.GeneratedCodeAttribute("System.ServiceModel",
"4.0.0.0")]
public partial class EightBallClient :
System.ServiceModel.ClientBase, IEightBall
{
...
public string ObtainAnswerToQuestion(string userQuestion)
{
return base.Channel.ObtainAnswerToQuestion(userQuestion);
}
}
```

当你在客户端应用程序中创建代理类型的实例时，基类将使用客户端应用程序配置文件中指定的设置建立到端点的连接。与服务器端配置文件非常相似，生成的客户端 `App.config` 文件包含一个 `<endpoint>` 元素以及用于与服务通信的 `basicHttpBinding` 的详细信息。

你还会发现以下 `<client>` 元素，它（再次）从客户端角度建立了 ABC：

此时，你可以将这两个文件包含到客户端项目中（并引用 `System.ServiceModel.dll` 程序集），然后使用代理类型与远程 WCF 服务通信。但是，这里将采用不同的方法，看看 Visual Studio 如何帮助你进一步自动化创建客户端代理文件。

### 使用 Visual Studio 生成代理代码

像任何优秀的命令行工具一样，`svcutil.exe` 提供了大量选项，可用于控制客户端代理的生成方式。如果你不需要这些高级选项，可以使用 Visual Studio IDE 生成相同的两个文件。对于客户端项目，向解决方案添加一个名为 `MagicEightBallServiceClient` 的新控制台应用程序项目，然后运行（而非调试）该应用程序。在服务运行时，从“项目”菜单中选择“添加服务引用”选项。

激活此菜单选项后，从下拉列表中选择 `MagicEightBallService`，然后单击“前往”按钮以查看服务描述（见图 23-6）。

![A340876_8_En_23_Fig6_HTML.jpg](img/A340876_8_En_23_Fig6_HTML.jpg)

**图 23-6.** 使用 Visual Studio 生成代理文件

除了创建代理文件并将其插入到当前项目中之外，此工具还会自动为你引用 WCF 程序集。根据命名约定，代理类定义在名为 `ServiceReference1` 的命名空间中，该命名空间嵌套在客户端的命名空间中（以避免可能的名称冲突）。以下是完整的客户端代码：

```
// 代理的位置。
using MagicEightBallServiceClient.ServiceReference1;
namespace MagicEightBallServiceClient
{
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** 询问魔法 8 球 *****\n");
using (EightBallClient ball = new EightBallClient())
{
Console.Write("你的问题：");
string question = Console.ReadLine();
string answer =
ball.ObtainAnswerToQuestion(question);
Console.WriteLine("8 球说：{0}", answer);
}
Console.ReadLine();
}
}
}
```

右键单击解决方案并选择“设置启动项目”。选择“多个启动项目”，将 `MagicEightBallServiceHost` 移动到列表顶部，并将 `MagicEightBallServiceHost` 和 `MagicEightBallServiceClient` 项目设置为“启动”，如图 23-7 所示。

![A340876_8_En_23_Fig7_HTML.jpg](img/A340876_8_En_23_Fig7_HTML.jpg)

**图 23-7.** 刷新代理和客户端 `*.config` 文件

现在，当你单击“启动”（并给服务一分钟时间启动）时，你可以在客户端窗口中提问，并在客户端控制台窗口中获取随机答案。以下是可能的输出之一：

```
***** 询问魔法 8 球 *****
你的问题：我什么时候能通关《辐射 4》？
8 球说：不可能
按任意键继续 . . .
```

### 源代码

你可以在 `Chapter 23` 文件夹中找到 `MagicEightBallServiceHTTP` 解决方案。

## 配置基于 TCP 的绑定

此时，主机和客户端应用程序都已配置为使用最简单的基于 HTTP 的绑定 `basicHttpBinding`。回想一下，将设置卸载到配置文件的好处是，你可以以声明方式更改底层管道，并为同一服务公开多个绑定。

为了说明这一点，你可以尝试一个小实验。在你的 `C:` 驱动器（或你保存代码的任何位置）上创建一个名为 `EightBallTCP` 的新文件夹；在此新文件夹中，创建两个名为 `Host` 和 `Client` 的子目录。

接下来，使用 Windows 资源管理器导航到主机项目的 `\bin\Debug` 文件夹（来自本章前面部分），并将 `MagicEightBallServiceHost.exe`、`MagicEightBallServiceHost.exe.config` 和 `MagicEightBallServiceLib.dll` 复制到 `C:\EightBallTCP\Host` 文件夹。现在使用简单的文本编辑器打开 `*.config` 文件进行编辑，并按如下方式修改现有内容：

本质上，此主机的 `*.config` 文件删除了所有 MEX 设置（因为你已经构建了代理），并确定它正在通过唯一端口使用 `netTcpBinding` 绑定类型。现在通过双击 `*.exe` 运行应用程序。如果一切顺利，你应该会看到如下所示的主机输出：

```
***** 基于控制台的 WCF 主机 *****
***** 主机信息 *****
地址: net.tcp://localhost:8090/MagicEightBallService
绑定: NetTcpBinding
协定: IEightBall
**********************
服务已就绪。
按 Enter 键终止服务。
```

为了完成测试，将 `MagicEightBallServiceClient.exe` 和 `MagicEightBallServiceClient.exe.config` 文件从客户端应用程序的 `\bin\Debug` 文件夹（来自本章前面部分）复制到 `C:\EightBallTCP\Client` 文件夹。像这样更新客户端配置文件：