# 向解决方案添加一个名为 `MagicEightBallServiceHost` 的新控制台应用程序，并将其设置为启动项目

添加对 `System.ServiceModel.dll` 程序集和 `MagicEightBallServiceLib` 项目的引用，然后通过导入 `System.ServiceModel` 和 `MagicEightBallServiceLib` 命名空间来更新初始代码文件，如下所示：

```csharp
using System;
...
using System.ServiceModel;
using MagicEightBallServiceLib;

namespace MagicEightBallServiceHost
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** 基于控制台的 WCF 主机 *****");
            Console.ReadLine();
        }
    }
}
```

为 WCF 服务类型构建主机时，第一步必须决定是完全在代码中定义必要的托管逻辑，还是将若干底层细节委托给应用程序配置文件。如前所述，`*.config` 文件的好处在于，主机可以更改底层管道，而无需重新编译和重新部署可执行文件。但请始终记住，这完全是可选的，因为你可以使用 `System.ServiceModel.dll` 程序集中的类型对托管逻辑进行硬编码。

这个基于控制台的主机将使用应用程序配置文件，因此请通过 `项目 ➤ 添加新项` 菜单选项，然后选择 `应用程序配置文件`，将此新文件（如果你的项目当前没有该文件）插入到当前项目中。

## 在 App.config 文件中建立 ABC

当你为 WCF 服务类型构建主机时，需要遵循一组可预测的步骤——其中一些步骤依赖于配置，另一些则依赖于代码。这些步骤如下：

- 在主机配置文件中定义所托管 WCF 服务的终结点。
- 以编程方式使用 `ServiceHost` 类型来公开此终结点可用的服务类型。
- 确保主机保持运行状态，以处理传入的客户端请求。显然，如果你使用 Windows 服务或 IIS 托管服务类型，则不需要此步骤。

在 WCF 的世界中，术语“终结点”表示地址、绑定和契约被整合在一个整洁的包中。在 XML 中，终结点使用 `<endpoint>` 元素以及 `address`、`binding` 和 `contract` 元素来表示。更新你的 `*.config` 文件，以指定此主机公开的单个终结点（可通过端口 8080 访问），如下所示：

请注意，`<system.serviceModel>` 元素是所有主机 WCF 设置的根元素。主机公开的每个服务都由一个 `<service>` 元素表示，该元素被包裹在 `<services>` 基础元素中。在这里，你的单个 `<service>` 元素使用（可选的）`name` 属性来指定服务类型的友好名称。

嵌套的 `<endpoint>` 元素负责定义地址、绑定模型（本例中为 `basicHttpBinding`）以及定义 WCF 服务契约的接口类型的完全限定名称（`IEightBall`）。由于你使用的是基于 HTTP 的绑定，因此使用 `http://` 方案，并指定一个任意的端口 ID。

## 针对 ServiceHost 类型进行编码

有了当前的配置文件，完成主机所需的实际编程逻辑就很简单了。当你的可执行程序启动时，你将创建一个 `ServiceHost` 类的实例，并告知它负责托管哪个 WCF 服务。在运行时，此对象将自动读取主机 `*.config` 文件中 `<system.serviceModel>` 元素范围内的数据，以确定正确的地址、绑定和契约。然后，它将创建必要的管道。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 基于控制台的 WCF 主机 *****");
    using (ServiceHost serviceHost = new ServiceHost(typeof(MagicEightBallService)))
    {
        // 打开主机并开始监听传入消息。
        serviceHost.Open();
        // 保持服务运行，直到按下 Enter 键。
        Console.WriteLine("服务已就绪。");
        Console.WriteLine("按 Enter 键终止服务。");
        Console.ReadLine();
    }
}
```

如果你现在运行此应用程序，你会发现主机在内存中处于活动状态，随时准备接收来自远程客户端的请求。

> **注意**
> 请记住，你必须以管理员权限启动 Visual Studio 才能运行许多 WCF 项目类型！

## 指定基址

目前，你使用一个只需要服务类型信息的构造函数来创建 `ServiceHost`。但是，也可以将 `System.Uri` 类型的数组作为构造函数参数传入，以表示此服务可访问的地址集合。目前，你通过 `*.config` 文件查找地址。但是，假设你将 `using` 作用域更新为如下所示：

```csharp
using (ServiceHost serviceHost = new
    ServiceHost(typeof(MagicEightBallService),
    new Uri[]{new Uri("http://localhost:8080/MagicEightBallService")}))
{
    ...
}
```

如果这样做，你现在可以像这样定义你的终结点：

当然，在主机代码库中进行过多的硬编码会降低灵活性。因此，当前的主机示例假设你像之前一样，仅通过提供以下类型信息来创建服务主机：

```csharp
using (ServiceHost serviceHost = new ServiceHost(typeof(MagicEightBallService)))
{
    ...
}
```

编写主机 `*.config` 文件时，（稍微令人沮丧的）一个方面是，根据代码库中硬编码的数量（正如你在可选的 `Uri` 数组案例中看到的那样），你有多种方法可以构建 XML 描述符。下面是一个重新编写的示例，展示了编写 `*.config` 文件的另一种方法：

```xml
-->
```

在这种情况下，`<endpoint>` 元素的 `address` 属性仍然为空；尽管你在创建 `ServiceHost` 时没有在代码中指定 `Uri` 对象数组，但应用程序仍像以前一样运行，因为该值是从 `baseAddresses` 作用域中提取的。将基址存储在 `<host>` 的 `<baseAddresses>` 区域中的好处是，`*.config` 文件的其他部分也需要知道服务终结点的地址。因此，与其在单个 `*.config` 文件中复制和粘贴地址值，不如像前面的代码片段所示那样，将单个值隔离出来。

> **注意**
> 在后面的示例中，你将了解一个图形化配置工具，它允许你以更轻松的方式编写配置文件。

无论如何，在构建客户端应用程序与你的服务进行通信之前，你还有一些工作要做。具体来说，你将更深入地探讨 `ServiceHost` 类类型和 `<system.serviceModel>` 元素的作用，以及元数据交换（MEX）服务的作用。

## ServiceHost 类型的详细信息

你使用 `ServiceHost` 类类型从托管可执行文件中配置和公开 WCF 服务。但是，请注意，只有在构建自定义的 `*.exe` 来托管服务时，你才会直接使用此类型。如果你使用 IIS 公开服务，`ServiceHost` 对象会自动为你创建。

正如你所看到的，此类型需要一个完整的服务描述，该描述通过主机 `*.config` 文件的配置设置动态获取。虽然这在创建 `ServiceHost` 对象时会自动发生，但也可以使用许多成员手动配置 `ServiceHost` 对象的状态。除了 `Open()` 和 `Close()`（它们以同步方式与你的服务通信）之外，表 23-8 还说明了一些其他值得关注的成员。

**表 23-8.**