# ADO.NET 数据服务基础

发送的消息必须符合服务规定的契约。该契约精确定义了服务接受的数据结构以及数据的使用方式。消息的格式（如 XML）和编码（如文本）可能不同，用于通信的底层协议（传输层）也可能不同；然而，通过将数据通信视为在传输层上使用既定契约发送和接收的编码消息，服务导向实现了发送方和接收方的松散耦合，并承认传输层和编码的技术实现会随时间变化。事实上，我们可能还需要为不同的客户端使用不同的传输层和编码。例如，我们可能希望通过互联网使用超文本传输协议（HTTP）传输层和文本编码向外部客户公开服务，但在内部，我们可能希望使用 TCP/IP 和二进制编码进行通信，因为内部我们可以控制自己客户端的开发以及网络的安全性。

在 .NET 中，服务导向的概念是通过 Windows Communication Foundation (WCF) 实现的，而 ADO.NET 数据服务则构建在此基础之上。本章稍后在“Windows Communication Foundation 的 ABC”一节中会详细介绍 WCF。

### RESTful 思维

如果你过去设计过组件或服务，你很可能会开发一个接口或服务契约，在其中定义组件允许执行的操作。例如，你可能设计一个包含三个操作的契约：`CapLnk`q_p>uÈ( LanoeopLnk`q_p` 和 `@ahapaLnk`q_p`。每个操作都处理一个产品实体，并定义了你可以对该产品执行的操作。换句话说，每个操作都是一个动词，它处理的是产品实体，即一个名词。

为什么我们要编写包含描述客户端可以对服务执行哪些操作的服务契约呢？这是因为通常没有其他机制可以理解如何使用服务。但大多数 Web 服务都使用 HTTP 作为其传输层。

该协议规定了必须在请求消息中发送的 HTTP 动词。因此，如果我们只通过 HTTP 公开服务，就可以利用协议本身来理解意图。这就是 Roy Fielding 首次描述一种称为表述性状态转移（REST）的服务导向架构（SOA）风格时所提出的架构。

REST 服务不需要你设计自己的服务契约，因为你可以依赖 HTTP 动词来描述意图。这极大地简化了服务的设计。HTTP 定义了 `GET`、`PUT`、`POST` 和 `DELETE` 这些动词。通过使用这些内置动词，REST 服务通过统一资源标识符（URI）和 HTTP 动词提供对资源（我们的名词）的访问。例如，你可以通过指定 `dppl6++iuoanre_a*_ki+Lnk`q_po$-%` 并使用 HTTP `GET` 动词来根据产品 ID 获取产品。

通过关注资源而非意图，REST 服务展现出这种 SOA 风格独有的行为；如果客户端决定寻址，服务公开的每个资源都可以被客户端访问。这种开放的服务架构更类似于整个世界使用互联网的方式：一个资源池，消费者决定他们想要访问什么。

### Windows Communication Foundation 的 ABC

任何构建过一定规模软件的人，都可能需要处理用于在两台或多台计算机之间通信信息的 API。所有形式的通信都涉及创建消息，这些消息通过网络从一台计算机传输到另一台计算机。如果你从足够远的距离来看这个概念，所有应用程序都有相似的通信需求，然而直到最近，开发人员还不得不为不同的通信形式学习不同的 API。例如，使用 .NET 1.1 的开发人员会使用 ASMX Web 服务（`Ouopai*Sa^*Oanre_ao`）通过 HTTP 进行基于 SOAP 消息的通信，使用 `Ouopai*Iaoss]cejc` 命名空间通过 TCP/IP 或 RPC 进行基于 MSMQ 消息的通信，以及使用远程处理（`Ouopai*Naikpejc`）通过 TCP/IP 进行基于二进制消息的远程应用程序通信。

虽然 API 的激增使开发人员的生活更加艰难，意味着他们必须学习和重新学习一个随着通信协议演变而不断增长的 API 列表，但这对你软件所有者的投资产生了更具破坏性的影响；随着业务的变化，你对软件的需求不可避免地会改变，这可能包括改变你的解决方案与其他解决方案通信的方式。这不可避免地意味着要切换通信 API，并抛弃你现有的大部分投资。此外，如果你想扩展应用程序以支持多种通信形式，你将不得不通过支持多个 API 来在架构中重复投入精力。

在 .NET 3.0 中，微软引入了 WCF，为进出 Windows 平台的通信提供了一个通用 API。这个丰富的框架之所以能够充当这样的 API，是因为它将通信协议共有的所有常见行为抽象到其架构中，并提供了扩展点以适应通信协议未来的变化和新增内容。

你可能很想知道为什么以前没有进行过这样的尝试。虽然通过消息进行通信的概念很容易理解，但每种通信协议之间细微的差异使得抽象工作成为一项艰巨的任务。WCF 在第一个版本发布之前已经开发了两年多。当这项工作于 2003 年开始时，业内许多人认为所有 Web 服务都将采用基于 HTTP 的 SOAP 作为 Web 服务的标准通信协议。

#### 什么是 SOAP？

SOAP，代表简单对象访问协议，是一种基于 XML 的 W3C 消息规范。该规范定义了消息结构的三个主要部分：信封、标头和正文。SOAP 标头和正文都包含在信封内，信封是 SOAP 消息的根元素。标头包含与服务应如何使用消息相关的重要元数据。例如，一个常见的标头是用于寻址 SOAP 消息的 Action 标头。正文包含服务消费的核心信息。

然而，近年来，作为互联网上可用的公共服务的标准，REST 已经变得比 SOAP 更加普及。幸运的是，WCF 团队在抽象通信概念方面的投入获得了回报，因为他们能够轻松地满足 .NET 3.5 中 REST 的通信需求。



### WCF 核心概念：地址、绑定和契约

WCF 将消息通信抽象为三个关键支柱：地址（address）、绑定（binding）和契约（contract），即“ABC”。**地址**标识消息的预期接收者**是谁**。在互联网世界中，这通常是一个`URI`，但在其他通信协议中，地址可能采用其他形式。**绑定**描述消息将**如何**被通信，包括使用哪种传输和编码，以及适用于消息通信方式的任何其他策略（如安全性）。例如，一个`SOAP`格式的消息可以通过`HTTP`传输并使用文本编码发送。**契约**描述消息将采用**什么**格式、服务能做什么，以及服务中的任何错误将采用什么格式。

#### 地址

对于任何使用互联网的人来说，地址的概念最容易与在浏览器中输入统一资源定位符（`URL`）以检索网页相关联。`URL`指向互联网上资源的位置。`URL`是`URI`的子集，`URI`定义了资源的位置和统一资源名称（`URN`）。这个`URI`是网页的地址，它与您正在使用的传输（`HTTP`）相关联。`REST`服务（例如使用`ADO.NET Data Services`开发的服务）完全依赖于`HTTP`的寻址能力；一旦剥离使用`HTTP`发送的消息的语义，消息的内容就不包含预期接收者的地址。

虽然`REST`服务的寻址只是理解`URI`就是地址那么简单，但理解寻址在更广泛的消息传递架构和消息拓扑中的重要性是值得的。基于`REST`的服务被采用请求-回复消息交换模式的消费者广泛使用；这意味着客户端（如浏览器）向一个`URI`地址发送请求消息，并等待来自该`URI`的响应。然而，还存在其他重要的消息交换模式，例如单向（数据报）消息传递，其中客户端发送消息而不等待回复。单向消息传递是一种重要的模式，因为它允许在客户端无需等待服务响应的情况下进行大规模消息传递。

一种常用于单向消息传递的消息拓扑是**服务中介**。可以将服务中介视为类似于邮递员的概念，他递送您的邮件而不了解或关心其内容。例如，服务中介可用于接收通过`HTTP`在互联网上发送的文本编码消息，并通过`TCP/IP`使用二进制编码转发该消息。服务中介只关心消息的接收者是谁，因此它们必须理解消息的地址。由于`REST`服务依赖`URI`进行寻址，因此假定该`URI`是消息的最终接收者，因为消息不包含任何其他地址。因此，仅使用基于`REST`的架构很难轻松地使用中介。

> **注意**：另一个严重依赖寻址概念的重要消息拓扑是**服务代理拓扑**，其中代理充当发布给它的消息的枢纽，然后将消息广播给已发布消息的订阅者。`BizTalk Server`是服务代理的一个重要示例。

#### 绑定

在`WCF`中，绑定描述了消息的发送和接收方式。绑定用于创建**通道堆栈**，其中堆栈中的每个通道都是整体通信方法的一个方面。通道堆栈必须始终包含编码和传输（例如通过`HTTP`发送的文本），但它也可以包含其他信息，例如绑定所描述的安全性或`WS-*`策略。

#### 什么是 WS-*？



### WS-* 策略与 WCF 绑定

`WS-*`是一组基于 SOAP 消息的标准化 Web 服务策略。这些策略由多个贡献者（包括 Microsoft、IBM 和 Sun Microsystems）共同制定，确保了它们在不同平台上的采用。

`WS-*`策略处理 SOAP 协议本身未标准化的常见消息传递需求。此类策略包括：`WS-Addressing`（标准化消息寻址方法）、`WS-Security`（应用消息级安全性）以及`WS-ReliableMessaging`（可用于保证发送方和接收方之间的消息顺序）。

在 WCF 中，你可以从头创建绑定，但一些常用的绑定是开箱即用的，包括`WebHttpBinding`（自 .NET 3.5 起），它被 ADO.NET Data Services 用于描述 RESTful 消息的发送和接收方式。绑定可以在代码中配置，或者更常见的是在配置文件中配置。清单 1-1 展示了`WebHttpBinding`（用于 REST 服务）和`BasicHttpBinding`（用于使用`WS-*`策略的 SOAP 服务）的示例绑定。

**清单 1-1.** *REST 和 WS-* 服务的示例 WCF 配置*

```xml
<system.serviceModel>
  <bindings>
    <basicHttpBinding>
      <binding name="SampleBasicHttpBinding">
        <reliableSession enabled="true" />
      </binding>
    </basicHttpBinding>
    <webHttpBinding>
      <binding name="SampleWebHttpBinding">
        <security mode="None">
          <transport clientCredentialType="None" />
        </security>
      </binding>
    </webHttpBinding>
  </bindings>
  <services>
    <service behaviorConfiguration="SampleWebServiceBehavior" name="SampleWebService">
      <endpoint address="http://localhost/SampleWebService" binding="webHttpBinding" bindingConfiguration="SampleWebHttpBinding" contract="SampleWebService" />
      <endpoint address="http://localhost/SampleSoapService" binding="basicHttpBinding" bindingConfiguration="SampleBasicHttpBinding" contract="SampleSoapService" />
    </service>
  </services>
  <behaviors>
    <serviceBehaviors>
      <behavior name="SampleWebServiceBehavior">
        <serviceMetadata httpGetEnabled="true" />
        <serviceDebug includeExceptionDetailInFaults="true" />
      </behavior>
    </serviceBehaviors>
  </behaviors>
</system.serviceModel>
```

`WebHttpBinding`定义了一个以 HTTP/HTTPS 作为传输协议、文本作为编码方式的通道栈。它与其他基于 HTTP 的绑定（如`BasicHttpBinding`）的不同之处在于，它不假定 SOAP 消息的语义。因此，它不会将消息内容包装在信封中，也不会使用操作头中定义的 URI 来设置消息的地址。相反，它依赖 HTTP 协议本身使用的 URI 来寻址消息。

编码是 WCF 为任何绑定创建的所有通道栈的核心部分。理解编码与序列化不是同一个概念非常重要。**序列化**是将内存中的对象取出并将对象内容写入消息的过程。

在对象序列化期间，序列化器会以特定方式格式化消息，例如 XML 或 JSON 格式。一旦消息被序列化，就需要编码来指定消息如何在网络上进行流式传输。例如，一个对象可能被序列化为 XML，然后编码为二进制消息通过网络发送。在 ADO.NET Data Services 的上下文中，所有数据都使用文本编码进行传输，并序列化为 JSON 或 Atom 格式。这通过在请求消息上指定`Accept` HTTP 头来控制。

#### 协定

协定描述了客户端和服务之间交换的消息。WCF 使你能够设计协定，这些协定使用数据协定定义传递的数据类型，并通过服务协定（包含一个或多个描述服务支持哪些方法的操作）定义如何使用这些数据。考虑服务协定的一种简单方式是，它们是描述服务做什么的动词，而数据协定是描述服务之间传递的对象的名词。

在 SOAP 服务中，数据协定和服务协定由你定义的 XML Schema 定义（XSD）表示。服务公开一个 Web 服务定义语言（WSDL），客户端可以检查该语言以了解如何使用这些协定。

REST 服务与 SOAP 服务的不同之处在于，它们使用 HTTP 动词和 URI 来描述服务操作（服务能做什么）。因此，REST 服务不需要 WSDL 来描述服务操作。REST 服务使用 HTTP 动词来描述消息在创建、读取、更新和删除（CRUD）语义方面的操作。例如，如果你正在从 REST 服务读取数据，消息将使用 HTTP GET 动词以及调用的 URI 来标识要从服务读取哪些信息。或者，如果你正在更新 REST 服务中的数据，你将使用 HTTP POST 动词并将数据发布到请求消息中的服务。

当消息被服务的通道栈接收时，需要将消息传递给服务协定中定义的正确的服务操作。WCF 在一个名为`ChannelDispatcher`的类中执行此连接工作。在使用`WebHttpBinding`的 WCF 服务中，`ChannelDispatcher`通过检查服务协定中操作的`WebGet`（用于 HTTP GET）和`WebInvoke`（用于其他 HTTP 动词）属性，处理将 URI 和 HTTP 动词连接到服务协定中的服务操作。WCF 还提供了一个名为`UriTemplate`的类，可用于理解 URI 模式，定义通过 URI 传递给服务操作的参数格式。这与使用`BasicHttpBinding`的 SOAP 消息形成对比，在 SOAP 消息中，`ChannelDispatcher`检查消息的`Action`头以确定要执行哪个服务操作。

#### 终结点 = 地址 + 绑定 + 协定

通过使用地址、绑定和协定的构造，WCF 为构建需要使用消息进行通信的系统提供了一个概念模型。这三者共同描述了服务的终结点。一个服务可能公开多个终结点，要么是因为服务公开了多个协定，要么是因为服务使用不同的绑定公开了同一个协定。例如，一个服务可能希望使用一个配置为`BasicHttpBinding`的终结点来公开一个协定，供从 Internet 消费该服务的客户端使用；并使用另一个配置为`NetTcpBinding`的终结点来公开同一个协定，供内部客户端使用，因为内部客户端的安全要求不同，并且能够利用局域网上的二进制编码。

**注意** WCF 在 SDK 中附带了一个配置编辑器，可帮助你安全地编辑用于公开服务终结点的绑定。

#### 托管终结点



### 服务主机与客户端

为了使服务能够向客户端公开一个或多个终结点，服务需要一个主机来在运行时控制每个终结点的实例。WCF 定义了一个`Oanre_aDkop`类，该类读取终结点绑定的描述，构建通道堆栈，并在给定地址处为服务打开和关闭通信。在 WCF 中，主机可以是任何`AppDomain`，从控制台应用程序到在 IIS 中运行的网站。IIS 是托管基于 HTTP 的绑定的常见选择，因为它管理进程回收和故障。在 Windows Server 2008 中，Windows 激活服务（WAS）为非基于 HTTP 的终结点提供了类似的托管语义。

或者，您可以在 IIS 或 WAS 之外托管服务，但您需要负责保持该进程运行并在故障后重新启动该进程。

**注意**：在测试期间，通常使用控制台应用程序作为主机以便于调试，但在生产环境中，服务通常托管在 IIS 或 WAS 中。

除了需要服务主机之外，WCF 还定义了一个名为`Oanre_aDkopB]_pknu`的工厂类，WCF 在托管环境（如 IIS）中使用该类，从放置在服务主机文件（SVC 文件）中的声明性语句实例化`Oanre_aDkop`类。您可以对`Oanre_aDkop`和`Oanre_aDkopB]_pknu`类进行子类化，以添加特定于托管需求的代码。数据服务有一个预定义的服务主机，名为`@]p]Oanre_aDkop`，以及一个名为`@]p]Oanre_aDkopB]_pknu`的工厂，它们共同包含了所有额外的 ADO.NET Data Services 特定的主机连接代码。ADO.NET Data Services 假设您将在 IIS（或 Visual Studio Web 开发服务器）中托管您的服务，鉴于 ADO.NET Data Services 与 HTTP 传输紧密耦合，这是一个合理的假设。因此，通过寻址 SVC 主机文件来调用数据服务。

![Image 2](img/index-19_1.jpg)

![Image 3](img/index-19_2.jpg)

![Image 4](img/index-19_3.jpg)

![Image 5](img/index-19_4.jpg)

![Image 6](img/index-19_5.jpg)

**12**

第 1 章 ADO.NET DATA SERVICES 基础

**不要忘记客户端**

在设计服务时，从调用客户端的角度考虑服务的设计同样重要；如果您的服务协定难以使用，您将阻止开发人员使用您的服务。无论您如何设计服务，客户端都需要了解如何通过正确的传输方式、以正确的格式、向正确的地址发送和接收来自服务的消息。

大多数 WCF 客户端通过创建一组代理类来解决此需求，这些代理类可以手动编写，也可以使用`or_qpeh*ata`（SDK 附带的工具）生成。这些代理类序列化和反序列化为正确的消息格式，并处理创建正确的通道堆栈以与服务通信。

**整合所有内容**

对上述所有关于 WCF 的讨论进行总结，我们得到了一个通用的 WCF 架构，如图 1-2 所示。

```
System.ServiceModel.ServiceHost

WCF Channel Layer

Binding

Transport Channel

System.ServiceModel.Dispatcher.ChannelDispatcher

Encoding Channel

WCF Service Model Layer

IMySv Contract

MyService Implementation

Address

Request

Message
```

**图 1-2.** *通用 WCF 架构概述*

理解 WCF 如何定义地址、绑定和协定，有助于您理解 ADO.NET Data Services 如何在此基础之上构建，以及这如何融入您更广泛的企业 SOA。

第 1 章 ADO.NET DATA SERVICES 基础

**13**

**站在巨人的肩膀上**

那么，ADO.NET Data Services 到底是什么？它最好被描述为多种技术的结合，这些技术共同满足了通过网络访问数据的需求。ADO.NET Data Services 利用 WCF 创建 REST 风格服务的能力，结合 LINQ 对数据源（如实体框架）执行基于集合的逻辑的能力，实体框架在关系数据库和实体之间映射数据。

因此，ADO.NET Data Services 站在了 .NET 宇宙中巨人的肩膀上。

它为这个已经丰富的技术堆栈增加的是简单性。虽然可以在没有 ADO.NET Data Services 的情况下使用 WCF、LINQ 和实体框架来满足我们的需求，但 ADO.NET Data Services 为架构增加了一个额外的层，简化了这些技术的结合。ADO.NET Data Services 对如何使用基于 REST 的服务实现远程数据访问的需求做出了几个假设，这些服务：

- **仅**使用 HTTP/HTTPS 工作
- **仅**使用 Atom 或 JSON 格式的消息，并使用文本编码
- **仅**使用为您指定的基于 REST 的 URI 结构
- **仅**使用返回 LINQ 接口`EMqanu]^ha`的操作

从表面上看，这似乎非常有限，但实际上，这些限制大多是 REST 服务本身固有的。REST 服务假设您正在为 Web 设计服务（因此依赖于 HTTP 作为底层协议）。虽然这显然不适用于所有服务，但它适用于绝大多数服务，而对于所有其他服务，您仍然可以利用 WCF 并构建一个同时满足两种需求的架构。

数据服务由 REST 服务组成，这些服务使用 URI 进行寻址和调用服务操作，同时使用相应的 HTTP 动词（例如 GET）。

它们使用`Sa^Dppl>ejèjc`，它定义了通过 HTTP 或 HTTPS 传输的文本编码消息，没有任何形式的消息信封。这些服务具有预定义的格式，用于通过服务 URI 传递参数（类似于预编写的`QnePailh]pa`的概念）。

**通用服务协定**

在软件开发中众所周知，一旦软件版本投入生产，更改代码的成本会急剧增加。尽管我们必须接受变化，但我们也应该意识到在设计解决方案时可以采取的任何合理措施来限制这种成本。

开发和演进服务中最昂贵的方面无疑是更改生产环境中的协定的成本。更改协定成本高昂的原因之一是，在推出新版本服务时，您可能需要支持使用旧版本协定的客户端。

使用 SOAP 服务，您可以定义您**可以**对服务做什么；在 ADO.NET Data Services 中，您通过锁定您不希望客户端访问的资源来定义您**不能**对服务做什么，并使所有可访问的资源都可查询和可寻址。这种基于 REST 的架构对协定设计的影响是，您不需要指定大量定义服务功能的服务操作，并且锁定服务资源不会涉及任何协定更改。因此，这种架构减少了更改服务协定的可能性，因为您的协定只会受到资源本身更改的影响。

**14**

第 1 章 ADO.NET DATA SERVICES 基础

ADO.NET Data Services 定义了一个开箱即用的服务协定，名为`ENamqaopD]j`han`。该协定只定义了一个名为`Lnk_aooNamqaopBknIaoo]ca`的服务操作，并由一个名为`@]p]Oanre_a8P:`的类实现，其中`P`是一个实现`EMqanu]^ha8P:`的 LINQ 数据源。



服务操作 `Lnk_aooNamqaopBknIaoo]ca` 使您能够通过 URI 和 HTTP 动词访问底层数据源中的任何信息。因此，URI 变得可编程，使用基于集合的逻辑，非常类似于 SQL。您通过在 `Ejepe]hevaOanre_a` 方法中设置访问规则，来定义 `@]p]Oanre_a8P:` 中哪些内容不可访问。

**Atom 和 JSON**

ADO.NET 数据服务会根据请求消息中的 `Accept` HTTP 标头，将消息序列化为 Atom 或 JSON 格式。Atom 是 XML 的一个子集，由预定义的 XML 架构定义。JSON 并非基于 XML，而是由 RFC 4627 中包含的标准定义。这两种消息格式有一个共同点，即消息中的每个数据项都包含数据本身以及正在发送或接收的数据类型。这与 SOAP 服务形成对比，在 SOAP 服务中，类型由单独的 XML 架构定义，而不是消息本身的一部分。

使用 Atom 或 JSON 进行序列化的影响在于，只要您的客户端理解序列化格式，它就能理解消息中的数据类型，而无需参考单独的契约。此外，ADO.NET 数据服务通过为响应中未返回的任何相关资源公开 URI，使得所有相关数据易于寻址。清单 1-2 显示了序列化为 Atom 格式的 ADO.NET 数据服务原始文本响应，而清单 1-3 显示了 JSON 格式的等效数据。

**清单 1-2.** *使用 Atom 格式的 ADO.NET 数据服务响应示例* `8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:`

`8baà`

`tih6^]oa9dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+`

`?qopkian@]p]Oanre_a*or_+tihjo6`9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`

`]p]oanre_otihjo6i9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`

`]p]oanre_ao+iap]`]p]tihjo9dppl6++sss*s/*knc+.,,1+=pki:`

`8pephapula9patp:?qopkiano8+pepha:`

`8è:dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+`

`?qopkian@]p]Oanre_a*or_+?qopkiano8+è:`

`8ql`]pà:.,,4),5),3P.,6,,60-V8+ql`]pà:`

`8hejgnah9oahbpepha9?qopkianodnab9?qopkiano+:`

`8ajpnu:`

`8è:dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+`

`?qopkian@]p]Oanre_a*or_+?qopkiano$/%8+è:`

`8pephapula9patp:8+pepha:`

`8ql`]pà:.,,4),5),3P.,6,,60-V8+ql`]pà:`

`8]qpdkn:`

`8j]ia+:`

`8+]qpdkn:`

`8hejgnah9aèppepha9?qopkiandnab9?qopkiano$/%+:`

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**15**

`8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+Cajàn pula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9Cajàndnab9?qopkiano$/%+Cajàn+: 8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+`

`O]hqp]pekjpula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9O]hqp]pekj dnab9?qopkiano$/%+O]hqp]pekj+:`

`8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+`

`nah]pà+=``naoopula9]llhe_]pekj+]pki'tih7pula9baàpepha9=``naoo dnab9?qopkiano$/%+=``naoo+:`

`8hejg`

`nah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+PahaldkjaJqi^an pula9]llhe_]pekj+]pki'tih7pula9baàpepha9PahaldkjaJqi^an`

`dnab9?qopkiano$/%+PahaldkjaJqi^an+:`

`8_]packnupani9?qopkianIkàh*?qopkian`

`o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+o_daia+: 8_kjpajppula9]llhe_]pekj+tih:`

`8i6lnklanpeao:`

`8`6?qopkianEì6pula9Aì*Ejp/.:/8+`6?qopkianÈ:`

`8`6BenopJ]ia:F]ja8+`6BenopJ]ia:`

`8`6H]opJ]ia:Oiepd8+`6H]opJ]ia:`

`8`6@]paKb>enpdi6pula9ÏAì*@]paPeiaÏ:-54.),/),-P,,6,,6,,8+`6@]paKb>enpd: 8+i6lnklanpeao:`

`8+_kjpajp:`

`8+ajpnu:`

`8ajpnu:`

`8è:dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+`

`?qopkian@]p]Oanre_a*or_+?qopkiano$1%8+è:`

`8pephapula9patp:8+pepha:`

`8ql`]pà:.,,4),5),3P.,6,,60-V8+ql`]pà:`

`8]qpdkn:`

`8j]ia+:`

`8+]qpdkn:`

`8hejgnah9aèppepha9?qopkiandnab9?qopkiano$1%+:`

`8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+Cajàn pula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9Cajàndnab9?qopkiano$1%+Cajàn+: 8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+`

`O]hqp]pekjpula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9O]hqp]pekj dnab9?qopkiano$1%+O]hqp]pekj+:`



