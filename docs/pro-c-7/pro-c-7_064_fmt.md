# 客户端配置文件简化

此客户端配置文件与 Visual Studio 代理生成器生成的配置相比，已大幅简化。请注意，您已完全删除了原有的`<bindings>`元素。最初，`*.config`文件包含一个带有`<basicHttpBinding>`子元素的`<bindings>`元素，该子元素提供了客户端绑定设置（例如超时）的许多详细信息。

事实上，对于此示例，您从未需要这些详细信息，因为您会自动获取底层`BasicHttpBinding`对象的默认值。如果需要，您当然可以更新现有的`<bindings>`元素来定义`<netTcpBinding>`子元素的详细信息；但是，如果您对`NetTcpBinding`对象的默认值感到满意，则无需这样做。

无论如何，您现在应该能够运行客户端应用程序。假设主机仍在后台运行，您将能够使用 TCP 在程序集之间移动数据。

## 源代码

您可以在`Chapter` `23`子目录中找到`MagicEightBallTCP`配置文件。

## 简化配置设置

在完成本章第一个示例时，您可能已经注意到主机配置逻辑相当冗长。例如，您的主机`*.config`文件（用于原始的基本 HTTP 绑定）需要为服务定义一个`<endpoint>`元素，为 MEX 定义第二个`<endpoint>`元素，一个`<baseAddresses>`元素（技术上可选）以减少冗余的 URI，然后还需要一个`<behaviors>`部分来定义元数据交换的运行时特性。

可以肯定地说，学习如何编写主机`*.config`文件是构建 WCF 服务时的一个主要障碍。更令人沮丧的是，许多 WCF 服务往往在主机配置文件中需要相同的基本设置。例如，如果您要创建一个新的 WCF 服务和新的主机，并且希望使用带有 MEX 支持的`<basicHttpBinding>`来公开此服务，那么所需的`*.config`文件将与您之前编写的文件几乎完全相同。

值得庆幸的是，自 .NET 4.0 发布以来，Windows Communication Foundation API 附带了许多简化功能，包括默认设置（和其他快捷方式），这使得构建主机配置文件的过程变得更加容易。

## 利用默认终结点

在支持默认终结点之前，如果您在`ServiceHost`对象上调用`Open()`，但尚未在配置文件中指定至少一个`<endpoint>`元素，则运行时会抛出异常。如果您在代码中调用`AddServiceEndpoint()`来指定终结点，也会得到类似的结果。然而，自 .NET 4.5 发布以来，每个 WCF 服务都会自动获得默认终结点，这些终结点捕获了每个受支持协议的常见配置详细信息。

如果您打开 .NET 4.5 的`machine.config`文件，您会发现一个名为`<protocolMapping>`的新元素。此元素记录了在您未指定任何绑定时默认使用的 WCF 绑定。

```
...
...
```

要使用这些默认绑定，您只需在主机配置文件中指定基地址即可。要查看实际效果，请在 Visual Studio 中打开基于 HTTP 的`MagicEightBallServiceHost`项目。现在，通过完全删除 WCF 服务的`<endpoint>`元素和所有 MEX 特定数据来更新您的主机`*.config`文件。您的配置文件现在应如下所示：

由于您指定了有效的 HTTP `<baseAddress>`，您的主机将自动使用`basicHttpBinding`。如果您再次运行主机，您将看到相同的 ABC 数据列表。

```
***** Console Based WCF Host *****
***** Host Info *****
Address: http://localhost:8080/MagicEightBallService
Binding: BasicHttpBinding
Contract: IEightBall
**********************
The service is ready.
Press the Enter key to terminate service.
```

您尚未启用 MEX，但稍后将使用另一种称为默认行为配置的简化功能来启用它。不过，首先您将学习如何使用多个绑定公开单个 WCF 服务。

## 使用多个绑定公开单个 WCF 服务

自首次发布以来，WCF 就允许单个主机使用多个终结点公开 WCF 服务。例如，您可以通过向配置文件添加新的终结点，使用 HTTP、TCP 和命名管道绑定来公开`MagicEightBallService`。一旦您重新启动主机，所有必要的管道都会自动创建。

由于多种原因，这是一个巨大的优势。在 WCF 之前，很难使用多个绑定公开单个服务，因为每种绑定类型（例如 HTTP 和 TCP）都有自己的编程模型。

尽管如此，允许调用者选择最合适的绑定的能力非常有用。内部调用者可能喜欢使用 TCP 绑定，面向外部的客户端（在公司防火墙之外）需要使用 HTTP 进行访问，而同一台机器上的客户端可能会选择使用命名管道。

在 .NET 4.5 之前，要执行此操作，您的主机配置文件需要手动定义多个`<endpoint>`元素。它还必须为每个协议定义多个`<baseAddress>`元素。但是，现在您可以简单地编写以下配置文件：

如果您编译项目（以刷新已部署的`*.config`文件）并重新启动主机，您现在将看到以下终结点数据：

```
***** Console Based WCF Host *****
***** Host Info *****
Address: http://localhost:8080/MagicEightBallService
Binding: BasicHttpBinding
Contract: IEightBall
Address: net.tcp://localhost:8099/MagicEightBallService
Binding: NetTcpBinding
Contract: IEightBall
**********************
The service is ready.
Press the Enter key to terminate service.
```

既然您的 WCF 服务可以通过两个唯一的终结点访问，您可能想知道调用者如何在这两者之间进行选择。当您生成客户端代理时，“添加服务引用”工具将为客户端`*.config`文件中的每个公开终结点提供一个字符串名称。在代码中，您可以将正确的字符串名称传递给代理的构造函数，这样就会使用正确的绑定。但是，在执行此操作之前，您需要为此修改后的主机配置文件重新建立 MEX，并学习如何调整默认绑定的设置。

## 更改 WCF 绑定的设置

如果您在 C# 代码中指定服务的 ABC（您将在本章后面执行此操作），那么如何更改 WCF 绑定的默认设置就变得显而易见了；您只需更改对象的属性值即可！例如，如果您想使用`BasicHttpBinding`但还想更改超时设置，您可以按如下方式操作：

```
void ConfigureBindingInCode()
{
    BasicHttpBinding binding = new BasicHttpBinding();
    binding.OpenTimeout = TimeSpan.FromSeconds(30);
    ...
}
```

以声明方式配置绑定的设置一直是可能的。例如，.NET 3.5 允许您构建一个更改`BasicHttpBinding`的`OpenTimeout`属性的主机配置文件，如下所示：

在这里，您有一个名为`WcfMathService.MyCalc`的服务的配置文件，该服务支持一个名为`IBasicMath`的接口。请注意，`<bindings>`部分允许您定义一个命名的`<binding>`元素，该元素会调整给定绑定的设置。在服务的`<endpoint>`中，您可以使用`bindingConfiguration`属性连接您的特定设置。