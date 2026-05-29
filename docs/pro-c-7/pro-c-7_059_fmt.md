# WCF 绑定与地址

## 基于 HTTP 的绑定

顾名思义，`BasicHttpBinding` 是所有以 Web 服务为中心的协议中最简单的一种。具体来说，此绑定确保你的 WCF 服务符合名为 WS-I Basic Profile 1.1（由 WS-I 定义）的规范。使用此绑定的主要原因是与之前为与 ASP.NET Web 服务（自 1.0 版本起已成为 .NET 库的一部分）通信而构建的应用程序保持向后兼容性。

`WSHttpBinding` 协议不仅支持 WS-* 规范（事务、安全性和可靠会话）的子集，还支持使用消息传输优化机制（MTOM）处理二进制数据编码的能力。

`WSDualHttpBinding` 的主要优点是它增加了允许调用方和发送方使用双工消息传递进行通信的能力，通俗地说，就是它们可以进行双向对话。选择 `WSDualHttpBinding` 时，你可以接入 WCF 的发布/订阅事件模型。

最后，`WSFederationHttpBinding` 是一种基于 Web 服务的协议，当一组组织之间的安全性至关重要时，你可能需要考虑使用它。此绑定支持 WS-Trust、WS-Security 和 WS-SecureConversation 规范，这些规范由 WCF CardSpace API 表示。

## 基于 TCP 的绑定

如果你构建的分布式应用程序涉及配置了 .NET 4.5 库的机器（换句话说，所有机器都运行 Windows 操作系统），则可以通过绕过 Web 服务绑定并选择 TCP 绑定来获得性能优势，这可以确保所有数据都以紧凑的二进制格式（而非 XML）进行编码。同样，当你使用表 23-4 中所示的绑定时，客户端和主机必须是 .NET 应用程序。

**表 23-4. 以 TCP 为中心的 WCF 绑定**

| 绑定类 | 绑定元素 | 用途说明 |
| --- | --- | --- |
| `NetNamedPipeBinding` | `<netNamedPipeBinding>` | 作为 .NET 应用程序之间同机通信的安全、可靠、优化的绑定 |
| `NetPeerTcpBinding` | `<netPeerTcpBinding>` | 为 P2P 网络应用程序提供安全的绑定 |
| `NetTcpBinding` | `<netTcpBinding>` | 作为适用于 .NET 应用程序之间跨机器通信的安全且优化的绑定 |

`NetTcpBinding` 类使用 TCP 在客户端和 WCF 服务之间传输二进制数据。如前所述，这将比 Web 服务协议带来更高的性能，但会限制你使用内部 Windows 解决方案。有利的一面是，`NetTcpBinding` 支持事务、可靠会话和安全通信。

与 `NetTcpBinding` 类似，`NetNamedPipeBinding` 支持事务、可靠会话和安全通信；但是，它无法进行跨机器调用。如果你想找到在同一台机器上的 WCF 应用程序之间（例如，跨应用程序域通信）推送数据的最快方式，`NetNamedPipeBinding` 是冠军之选。有关 `NetPeerTcpBinding` 的更多信息，请查阅 .NET Framework 4.7 SDK 文档中关于 P2P 网络的详细信息。

## 基于 MSMQ 的绑定

最后，如果你想与 Microsoft MSMQ 服务器集成，`NetMsmqBinding` 和 `MsmqIntegrationBinding` 绑定会立即引起你的兴趣。本章不会详细讨论使用 MSMQ 绑定的细节，但表 23-5 记录了每个绑定的基本作用。

**表 23-5. 以 MSMQ 为中心的 WCF 绑定**

| 绑定类 | 绑定元素 | 用途说明 |
| --- | --- | --- |
| `MsmqIntegrationBinding` | `<msmqIntegrationBinding>` | 你可以使用此绑定使 WCF 应用程序能够与使用 COM、原生 C++ 或 `System.Messaging` 命名空间中定义的类型构建的现有 MSMQ 应用程序发送和接收消息。 |
| `NetMsmqBinding` | `<netMsmqBinding>` | 你可以将此队列绑定用于 .NET 应用程序之间的跨机器通信。这是以 MSMQ 为中心的绑定中的首选方法。 |

## 理解 WCF 地址

一旦你确定了协定和绑定，拼图的最后一块就是为 WCF 服务指定一个地址。这很重要，因为如果远程调用者无法定位远程类型，他们将无法与之通信！与 WCF 的大多数方面一样，地址可以硬编码在程序集中（使用 `System.Uri` 类型），也可以卸载到 `*.config` 文件中。

无论哪种情况，WCF 地址的确切格式都会根据你选择的绑定（基于 HTTP、命名管道、基于 TCP 或基于 MSMQ）而有所不同。从高层次来看，WCF 地址可以指定以下信息：

- `Scheme`（方案）：这是传输协议（例如 HTTP）。
- `MachineName`（机器名）：这是机器的完全限定域名。
- `Port`（端口）：在许多情况下是可选的；例如，HTTP 绑定的默认端口是 80。
- `Path`（路径）：这是 WCF 服务的路径。

这些信息可以用以下通用模板表示（`Port` 值是可选的，因为某些绑定不使用端口）：

```
scheme://[:Port]/Path
```

当你使用基于 HTTP 的绑定（例如 `basicHttpBinding`、`wsHttpBinding`、`wsDualHttpBinding` 或 `wsFederationHttpBinding`）时，地址分解如下（回想一下，如果你不指定端口号，基于 HTTP 的协议默认使用端口 80）：

```
http://localhost:8080/MyWCFService
```

如果你使用以 TCP 为中心的绑定（例如 `NetTcpBinding` 或 `NetPeerTcpBinding`），URI 采用以下格式：

```
net.tcp://localhost:8080/MyWCFService
```

以 MSMQ 为中心的绑定（`NetMsmqBinding` 和 `MsmqIntegrationBinding`）的 URI 格式是独特的，因为 MSMQ 可以使用公共或私有队列，这些队列仅在本地机器上可用，并且端口号在以 MSMQ 为中心的 URI 中没有意义。考虑以下描述名为 `MyPrivateQ` 的私有队列的 URI：

```
net.msmq://localhost/private$/MyPrivateQ
```

最后但同样重要的是，用于命名管道绑定 `NetNamedPipeBinding` 的地址格式分解如下（回想一下，命名管道允许同一物理机器上的应用程序进行进程间通信）：

```
net.pipe://localhost/MyWCFService
```

虽然单个 WCF 服务可能只公开一个地址（基于单个绑定），但可以配置一组唯一的地址（使用不同的绑定）。你可以通过在 `*.config` 文件中定义多个 `<endpoint>` 元素来做到这一点。在这里，你可以为同一服务指定任意数量的 ABC。当你希望允许调用者选择在与服务通信时使用的协议时，这种方法会很有帮助。

## 构建 WCF 服务

既然你对 WCF 应用程序的构建块有了更好的理解，是时候创建你的第一个示例应用程序，并看看 ABC 是如何在代码和配置中体现的了。第一个示例避免使用 Visual Studio WCF 项目模板，以便你可以专注于构建 WCF 服务所涉及的具体步骤。

首先，创建一个名为 `MagicEightBallServiceLib` 的新 C# 类库项目，并将解决方案命名为 `MagicEightBallServiceHTTP`。接下来，将初始文件从 `Class1.cs` 重命名为 `MagicEightBallService.cs`，然后添加对 `System.ServiceModel.dll` 程序集的引用。在初始代码文件中，指定你正在使用 `System.ServiceModel` 命名空间。此时，你的 C# 文件应如下所示（注意，此时你有一个公共类）：

```
// 关键的 WCF 命名空间。
using System.ServiceModel;
namespace MagicEightBallServiceLib
{
public class MagicEightBallService
{
}
}
```

您的类类型实现了一个由强类型 CLR 接口`IEightBall`表示的单一 WCF 服务协定。您可能知道，Magic 8 Ball 是一种玩具，允许您查看对您可能提出的问题的少数固定答案之一。您的接口将定义一个单一方法，允许调用者向 Magic 8 Ball 提出问题以获得随机答案。

WCF 服务接口使用`[ServiceContract]`属性进行修饰，而每个接口成员则使用`[OperationContract]`属性进行修饰（您稍后将了解有关这两个属性的更多细节）。创建一个名为`IEightBall.cs`的新文件，并添加以下代码：

```
[ServiceContract]
public interface IEightBall
{
    // Ask a question, receive an answer!
    [OperationContract]
    string ObtainAnswerToQuestion(string userQuestion);
}
```

**注意**

允许定义一个服务协定接口，其中包含未使用`[OperationContract]`属性修饰的方法；但是，这些成员不会通过 WCF 运行时公开。

正如您从对接口类型的研究中所知（参见第 8 章），接口在由实现其功能的类或结构实现之前是毫无用处的。像真正的 Magic 8 Ball 一样，您的服务类型（`MagicEightBallService`）的实现将从一个字符串数组中随机返回一个预设答案。此外，您的默认构造函数将显示一条信息消息，该消息最终将显示在主机的控制台窗口中（用于诊断目的）。

```
public class MagicEightBallService : IEightBall
{
    // Just for display purposes on the host.
    public MagicEightBallService()
    {
        Console.WriteLine("The 8-Ball awaits your question...");
    }

    public string ObtainAnswerToQuestion(string userQuestion)
    {
        string[] answers = { "Future Uncertain", "Yes", "No",
            "Hazy", "Ask again later", "Definitely" };
        // Return a random response.
        Random r = new Random();
        return answers[r.Next(answers.Length)];
    }
}
```

至此，您的 WCF 服务库已完成。但是，在为此服务构建主机之前，您需要检查`[ServiceContract]`和`[OperationContract]`属性的一些其他细节。

## `[ServiceContract]` 属性

为了使 CLR 接口参与 WCF 提供的服务，必须使用`[ServiceContract]`属性对其进行修饰。与许多其他.NET 属性一样，`ServiceContractAttribute`类型支持许多进一步限定其预期用途的属性。您可以设置`Name`和`Namespace`这两个属性，以控制服务类型的名称以及定义服务类型的 XML 命名空间的名称。如果您使用特定于 HTTP 的绑定，则可以使用这些值来定义相关 WSDL 文档中的`<portType>`元素。

在这里，您无需费心分配`Name`值，因为服务类型的默认名称直接基于 C#类名。但是，底层 XML 命名空间的默认名称就是`http://tempuri.org`（您应该为所有 WCF 服务更改此设置）。

当您构建一个将发送和接收自定义数据类型的 WCF 服务时（您目前尚未这样做），为底层 XML 命名空间建立一个有意义的名称非常重要，因为这可以确保您的自定义类型是唯一的。正如您从构建 XML Web 服务的经验中可能知道的，XML 命名空间提供了一种将自定义类型包装在唯一容器中的方法，以确保您的类型不会与另一个组织中的类型冲突。

因此，您可以使用更合适的定义来更新您的接口定义，这类似于在.NET Web 服务项目中定义 XML 命名空间的过程，通常是服务来源点的 URI，如下例所示：

```
[ServiceContract(Namespace = "http://MyCompany.com")]
public interface IEightBall
{
    ...
}
```

除了`Namespace`和`Name`之外，`[ServiceContract]`属性还可以配置表 23-6 中所示的附加属性。请注意，其中某些设置将被忽略，具体取决于您的绑定选择。

**表 23-6. `[ServiceContract]` 属性的各种命名属性**

| 属性 | 含义 |
| :--- | :--- |
| `CallbackContract` | 确定此服务协定是否需要用于双向消息交换（例如，双工绑定）的回调功能。 |
| `ConfigurationName` | 在应用程序配置文件中定位服务元素。默认值是服务实现类的名称。 |
| `ProtectionLevel` | 允许您指定协定绑定对于公开该协定的端点需要加密、数字签名或两者的程度。 |
| `SessionMode` | 确定此服务协定是允许、不允许还是需要会话。 |

## `[OperationContract]` 属性

您打算在 WCF 框架中使用的方法必须使用`[OperationContract]`属性进行修饰，该属性也可以使用各种命名属性进行配置。您可以使用表 23-7 中所示的属性来声明给定方法是单向的、支持异步调用、需要加密消息数据等（同样，其中许多值可能会根据您的绑定选择而被忽略）。

**表 23-7. `[OperationContract]` 属性的各种命名属性**

| 属性 | 含义 |
| :--- | :--- |
| `AsyncPattern` | 指示操作是否使用服务上的`Begin`/`End`方法对异步实现。这允许服务将处理卸载到另一个服务器端线程；这与客户端异步调用该方法无关！ |
| `IsInitiating` | 指定此操作是否可以成为会话中的初始操作。 |
| `IsOneWay` | 指示操作是否仅由单个输入消息组成（且没有关联的输出）。 |
| `IsTerminating` | 指定 WCF 运行时是否应在操作完成后尝试终止当前会话。 |

对于初始示例，您无需为`ObtainAnswerToQuestion()`方法配置额外的特性；这意味着您可以按当前定义使用`[OperationContract]`属性。

## 服务类型作为操作协定

最后，请记住，在构建 WCF 服务类型时，并不要求使用接口。实际上，可以直接将`[ServiceContract]`和`[OperationContract]`属性应用于服务类型本身，如下所示：

```
// This is only for illustrative purposes
// and not used for the current example.
[ServiceContract(Namespace = "http://MyCompany.com")]
public class ServiceTypeAsContract
{
    [OperationContract]
    void SomeMethod() { }
    [OperationContract]
    void AnotherMethod() { }
}
```

您可以采用这种方法；但是，如果显式定义一个接口类型来表示服务协定，您将获得许多好处。最明显的好处是，您可以将给定的接口应用于多个服务类型（以多种语言和架构编写），以实现高度的多态性。另一个好处是，您可以使用服务协定接口作为新协定的基础（使用接口继承），而无需携带任何实现负担。

无论如何，您的第一个 WCF 服务库现已完成。编译您的项目以确保没有拼写错误。

## 托管 WCF 服务

您现在准备定义一个主机。虽然您通常会从 Windows 服务或 IIS 虚拟目录托管生产级服务，但您将把第一个主机设为一个名为`MagicEightBallServiceHost`的简单控制台应用程序。
```