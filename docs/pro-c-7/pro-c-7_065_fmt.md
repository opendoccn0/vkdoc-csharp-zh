# 这种托管配置方式仍然可以正常工作；然而，如果你利用默认终结点，就无法将 `<binding>` 连接到 `<endpoint>`！幸运的是，你只需省略 `<binding>` 元素的 `name` 属性，即可控制默认终结点的设置。例如，以下代码片段更改了后台使用的默认 `BasicHttpBinding` 和 `NetTcpBinding` 对象的某些属性：

## 利用默认 MEX 行为配置

代理生成工具必须在运行时发现服务的构成，然后才能执行其工作。在 WCF 中，你可以通过启用 MEX 来允许这种运行时发现。同样，大多数主机配置文件都需要启用 MEX（至少在开发期间）；幸运的是，配置 MEX 的方式很少改变，因此 .NET 4.5 及更高版本提供了一些便捷的快捷方式。

最有用的快捷方式是开箱即用的 MEX 支持。你无需添加 MEX 终结点、定义命名的 MEX 服务行为，然后将命名的绑定连接到服务（就像你在 `MagicEightBallServiceHost` 的 HTTP 版本中所做的那样）；相反，你现在只需添加以下内容：

```
element -->
```

关键在于 `<serviceMetadata>` 元素不再具有 `name` 属性（同时请注意，`<service>` 元素也不再需要 `behaviorConfiguration` 属性）。通过此调整，你可以在运行时免费获得 MEX 支持。要测试这一点，你可以运行主机（在编译以刷新配置文件之后），然后在浏览器中输入以下 URL：

```
http://localhost:8080/MagicEightBallService
```

完成此操作后，你可以单击网页顶部的 `wsdl` 链接，查看服务的 WSDL 描述（有关详细信息，请参阅图 23-5）。请注意，你不会看到主机的控制台窗口打印 MEX 终结点的数据，因为你没有在配置文件中为 `IMetadataExchange` 显式定义终结点。尽管如此，MEX 已启用，你可以开始构建客户端代理。

## 刷新客户端代理并选择绑定

假设你更新的主机已编译并在后台运行，你现在需要打开客户端应用程序并刷新当前的服务引用。首先，在解决方案资源管理器中打开 `Service References` 文件夹。接下来，右键单击当前的 `ServiceReference1`，然后选择“更新服务引用”菜单选项（见图 23-8）。

![A340876_8_En_23_Fig8_HTML.jpg](img/A340876_8_En_23_Fig8_HTML.jpg)

图 23-8. 刷新代理和客户端 `*.config` 文件

完成此操作后，你将看到客户端 `*.config` 文件有两个绑定可供选择：一个用于 HTTP，一个用于 TCP。如你所见，你为每个绑定指定了一个合适的名称。以下是刷新后的配置文件的部分列表：

```
...
```

客户端可以在创建代理对象时使用这些名称来选择要使用的绑定。因此，如果你的客户端想要使用 TCP，你可以按如下方式更新客户端 C# 代码：

```
static void Main(string[] args)
{
Console.WriteLine("***** 向魔法 8 球提问 *****\n");
using (EightBallClient ball = new EightBallClient("NetTcpBinding_IEightBall"))
{
...
}
Console.ReadLine();
}
```

如果客户端更愿意使用 HTTP 绑定，你可以编写以下代码：

```
using (EightBallClient ball = new
EightBallClient("BasicHttpBinding_IEightBall"))
{
...
}
```

至此，当前示例结束，该示例展示了许多有用的快捷方式。这些功能简化了编写托管配置文件的方式。接下来，你将了解如何使用 WCF 服务库项目模板。

### 源代码

你可以在第 `23` 章的子目录中找到 `MagicEightBallServiceClient` 项目。

## 使用 WCF 服务库项目模板

在构建一个与你在第 22 章中创建的 `AutoLot` 数据访问层通信的更复杂的 WCF 服务之前，下一个示例将说明许多重要主题，包括 WCF 服务库项目模板的优势、WCF 测试客户端、WCF 配置编辑器、在 Windows 服务中托管 WCF 服务以及异步客户端调用。为了专注于这些新概念，此 WCF 服务将有意保持简单。

### 构建一个简单的数学服务

首先，创建一个名为 `MathServiceLibrary` 的新 WCF 服务库项目。现在将初始的 `IService1.cs` 文件重命名为 `IBasicMath.cs`。完成此操作后，删除 `MathServiceLibrary` 命名空间中的所有示例代码，并将其替换为以下代码：

```
[ServiceContract(Namespace="http://MyCompany.com")]
public interface IBasicMath
{
[OperationContract]
int Add(int x, int y);
}
```

接下来，将 `Service1.cs` 文件重命名为 `MathService.cs`，再次删除 `MathServiceLibrary` 命名空间中的所有示例代码，并按如下方式实现你的服务协定：

```
public class MathService : IBasicMath
{
public int Add(int x, int y)
{
// 模拟一个耗时的请求。
System.Threading.Thread.Sleep(5000);
return x + y;
}
}
```

另外，请注意此 `*.config` 文件已启用 MEX 支持；默认情况下，你的服务终结点使用 `basicHttpBinding` 协议。

### 使用 WcfTestClient.exe 测试 WCF 服务

使用 WCF 服务库项目的一个好处是，当你调试或运行库时，它会读取 `*.config` 文件中的设置，并使用它们加载 WCF 测试客户端应用程序（`WcfTestClient.exe`）。这个基于 GUI 的应用程序允许你在构建 WCF 服务时测试服务接口的每个成员；这意味着你不必像之前那样为了测试目的而手动构建主机/客户端。

图 23-9 显示了 `MathService` 的测试环境。请注意，当你双击一个接口方法时，你可以指定输入参数并调用该成员。

![A340876_8_En_23_Fig9_HTML.jpg](img/A340876_8_En_23_Fig9_HTML.jpg)

图 23-9. 使用 `WcfTestClient.exe` 测试 WCF 服务

当你创建了 WCF 服务库项目时，此实用程序即可开箱即用；但是，请注意，你也可以在命令行中通过指定 MEX 终结点来启动此工具，以测试任何 WCF 服务。例如，如果你启动 `MagicEightBallServiceHost.exe` 应用程序，你可以在开发人员命令提示符下指定以下命令：

```
wcftestclient http://localhost:8080/MagicEightBallService
```

完成此操作后，你可以以类似的方式调用 `ObtainAnswerToQuestion()`。

### 使用 SvcConfigEditor.exe 更改配置文件

使用 WCF 服务库项目的另一个好处是，你可以在解决方案资源管理器中右键单击 `App.config` 文件，以激活基于 GUI 的服务配置编辑器 `SvcConfigEditor.exe`（见图 23-10）。同样的技术也可以用于已引用 WCF 服务的客户端应用程序。

![A340876_8_En_23_Fig10_HTML.jpg](img/A340876_8_En_23_Fig10_HTML.jpg)

图 23-10. 基于 GUI 的 `*.config` 文件编辑从这里开始

激活此工具后，你可以使用友好的用户界面更改基于 XML 的数据。使用此类工具来维护你的 `*.config` 文件有很多好处。首先（也是最重要的），你可以放心，生成的标记符合预期的格式并且没有拼写错误。其次，这是查看可以分配给给定属性的有效值的好方法。最后，你不再需要手动编写繁琐的 XML 数据。

图 23-11 展示了服务配置编辑器的整体外观。说实话，可以用整整一章来描述 `SvcConfigEditor.exe` 支持的所有有趣选项。请务必花时间研究此工具；另请注意，按 `F1` 键可以访问相当详细的帮助系统。

> **注意**
>
> `SvcConfigEditor.exe` 实用程序可以编辑（或创建）配置文件，即使您没有选择初始的 WCF 服务库项目。请使用开发者命令窗口启动该工具，然后使用“文件”->“打开”菜单选项加载现有的 `*.config` 文件进行编辑。

![A340876_8_En_23_Fig11_HTML.jpg](img/A340876_8_En_23_Fig11_HTML.jpg)

图 23-11. 使用 WCF 服务配置编辑器

您无需进一步配置 WCF `MathService`；此时，您可以继续构建自定义宿主。

## 在 Windows 服务中托管 WCF 服务

在控制台应用程序（或 GUI 桌面应用程序）中托管 WCF 服务对于生产级服务器来说并非理想选择，因为宿主必须保持在前台可见运行才能为客户端提供服务。即使将宿主应用程序最小化到 Windows 任务栏，仍然很容易意外关闭宿主，从而终止与任何客户端应用程序的连接。

> **注意**
> 虽然桌面 Windows 应用程序确实可以不显示主窗口，但典型的 `*.exe` 需要用户交互才能加载可执行文件。但是，您可以配置 Windows 服务（下文将介绍），使其即使没有用户登录到工作站也能运行。

如果您构建的是内部 WCF 应用程序，另一种选择是将 WCF 服务库托管在专用的 Windows 服务中。这样做的一个好处是，您可以配置 Windows 服务在目标机器启动时自动启动。另一个好处是 Windows 服务在后台静默运行（与您的控制台应用程序不同），并且不需要用户交互（并且宿主计算机上无需安装 IIS）。

接下来，您将学习如何构建这样的宿主。首先，在解决方案中添加一个名为 `MathWindowsServiceHost` 的新 Windows 服务项目（见图 23-12）。完成后，使用解决方案资源管理器将初始的 `Service1.cs` 文件重命名为 `MathWinService.cs`。

![A340876_8_En_23_Fig12_HTML.jpg](img/A340876_8_En_23_Fig12_HTML.jpg)

图 23-12. 创建用于托管 WCF 服务的 Windows 服务

## 在代码中指定 ABC

现在假设您已引用了 `MathServiceLibrary.dll` 和 `System.ServiceModel.dll` 程序集。您需要做的就是在 Windows 服务类型的 `OnStart()` 和 `OnStop()` 方法中使用 `ServiceHost` 类型。打开服务宿主类的代码文件（右键单击设计器并选择“查看代码”），并添加以下逻辑：

```csharp
// Be sure to import these namespaces:
using MathServiceLibrary;
using System.ServiceModel;
using System.ServiceProcesses;
namespace MathWindowsServiceHost
{
public partial class MathWinService: ServiceBase
{
// A member variable of type ServiceHost.
private ServiceHost myHost;
public MathWinService()
{
InitializeComponent();
}
protected override void OnStart(string[] args)
{
// Just to be really safe.
myHost?.Close();
// Create the host.
myHost = new ServiceHost(typeof(MathService));
// The ABCs in code!
Uri address = new Uri("http://localhost:8080/MathServiceLibrary");
WSHttpBinding binding = new WSHttpBinding();
Type contract = typeof(IBasicMath);
// Add this endpoint.
myHost.AddServiceEndpoint(contract, binding, address);
// Open the host.
myHost.Open();
}
protected override void OnStop()
{
// Shut down the host.
myHost?.Close();
}
}
}
```

虽然构建 WCF 服务的 Windows 服务宿主时，使用配置文件并无不可，但这里（为了换换口味）您将使用 `Uri`、`WSHttpBinding` 和 `Type` 类以编程方式建立终结点，而不是使用 `*.config` 文件。创建 ABC 的每个方面后，通过调用 `AddServiceEndpoint()` 以编程方式通知宿主。

如果您希望运行时访问存储在 .NET 4.5 `machine.config` 中的每个默认终结点绑定，则可以在调用 `ServiceHost` 构造函数时指定基址，从而简化编程逻辑。在这种情况下，您无需在代码中手动指定 ABC 或调用 `AddServiceEndpoint()`，而是调用 `AddDefaultEndpoints()`。请考虑以下更新：

```csharp
protected override void OnStart(string[] args)
{
myHost?.Close();
// Create the host and specify a URL for an HTTP binding.
myHost = new ServiceHost(typeof(MathService), new Uri("http://localhost:8080/MathServiceLibrary"));
// Opt in for the default endpoints!
myHost.AddDefaultEndpoints();
// Open the host.
myHost.Open();
}
```

## 启用 MEX

虽然您也可以以编程方式启用 MEX，但这里将选择使用配置文件。修改 Windows 服务项目中的 `App.config` 文件，使其包含以下默认 MEX 设置：

## 创建 Windows 服务安装程序

要向操作系统注册 Windows 服务，您需要向项目添加一个安装程序，其中包含允许注册服务的必要代码。为此，请右键单击 Windows 服务设计器图面，然后选择“添加安装程序”（见图 23-13）。

![A340876_8_En_23_Fig13_HTML.jpg](img/A340876_8_En_23_Fig13_HTML.jpg)

图 23-13. 为 Windows 服务添加安装程序

完成此操作后，您会看到两个组件已添加到表示安装程序的新设计器图面。第一个组件（默认名为 `serviceProcessInstaller1`）表示可以在目标机器上安装新 Windows 服务的项。在设计器上选择此项，并使用“属性”窗口将 `Account` 属性设置为 `LocalSystem`（见图 23-14）。

![A340876_8_En_23_Fig14_HTML.jpg](img/A340876_8_En_23_Fig14_HTML.jpg)

图 23-14. 确保以本地系统帐户运行 Windows 服务

第二个组件（默认名为 `serviceInstaller1`）表示将安装您的特定 Windows 服务的类型。再次使用“属性”窗口将 `ServiceName` 属性更改为 `MathService`，将 `StartType` 属性设置为 `Automatic`，并使用 `Description` 属性为您的 Windows 服务添加友好的描述（见图 23-15）。

![A340876_8_En_23_Fig15_HTML.jpg](img/A340876_8_En_23_Fig15_HTML.jpg)

图 23-15. 配置安装程序详细信息

打开 `MathWindowsServiceHost` 项目中的 `Program.cs` 文件，并将 `Main()` 方法更新为以下内容：

```csharp
static void Main()
{
ServiceBase[] ServicesToRun;
ServicesToRun = new ServiceBase[]
{
new MathWinService()
};
ServiceBase.Run(ServicesToRun);
}
```

此时，您可以编译应用程序。

## 安装 Windows 服务

可以使用传统的安装程序（例如 `*.msi` 安装程序）或通过 `installutil.exe` 命令行工具在宿主机器上安装 Windows 服务。

> **注意**
> 要使用 `installutil.exe` 安装 Windows 服务，您必须在管理权限下启动开发者命令提示符。为此，请右键单击“开发者命令提示符”图标，然后选择“以管理员身份运行”。

使用开发者命令提示符（以管理员身份运行），切换到 `MathWindowsServiceHost` 项目的 `\bin\Debug` 文件夹。现在，输入以下命令（请确保以管理员身份运行！）：

```
installutil MathWindowsServiceHost.exe
```

假设安装成功，现在可以打开位于`控制面板`的`管理工具`文件夹下的`服务`小程序。你应该能看到你的 Windows 服务按字母顺序列出的友好名称。找到它后，请确保使用`启动`链接在本地计算机上启动该服务（见图 23-16）。

![A340876_8_En_23_Fig16_HTML.jpg](img/A340876_8_En_23_Fig16_HTML.jpg)

图 23-16. 查看承载 WCF 服务的 Windows 服务

现在服务已正常运行，最后一步是构建一个客户端应用程序来使用其服务。

## 从客户端异步调用服务

向解决方案中添加一个新的`控制台应用程序`项目（命名为`MathClient`），并将其设置为启动项目。接下来，使用 Visual Studio 的`添加服务引用`选项，为正在运行的 WCF 服务（当前由后台运行的 Windows 服务承载）设置服务引用（你需要在`地址`框中输入 URL，应为`http://localhost:8080/MathServiceLibrary`）。不过，先不要点击`确定`按钮！请注意，`添加服务引用`对话框左下角有一个`高级`按钮（见图 23-17）。

![A340876_8_En_23_Fig17_HTML.jpg](img/A340876_8_En_23_Fig17_HTML.jpg)

图 23-17. 引用`MathService`并准备配置高级设置

现在点击此按钮以查看额外的代理配置设置（见图 23-18）。你可以使用此对话框生成代码，从而以异步方式调用远程方法，前提是选中“生成异步运算符”单选选项。现在请先选中此选项。

![A340876_8_En_23_Fig18_HTML.jpg](img/A340876_8_En_23_Fig18_HTML.jpg)

图 23-18. 高级客户端代理配置选项

此时，代理代码包含额外的方法，允许你使用第 19 章描述的`Begin`/`End`异步调用模式来调用服务协定的每个成员。以下是一个简单的实现，它使用 lambda 表达式而非强类型的`AsyncCallback`委托：

```
using System;
using System.Threading;
using MathClient.ServiceReference1;
...
namespace MathClient
{
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** 异步数学客户端 *****\n");
using (BasicMathClient proxy = new BasicMathClient())
{
proxy.Open();
// 以异步方式添加数字，使用 lambda 表达式。
IAsyncResult result = proxy.BeginAdd(2, 3,
ar =>
{
Console.WriteLine("2 + 3 = {0}", proxy.EndAdd(ar));
},
null);
while (!result.IsCompleted)
{
Thread.Sleep(200);
Console.WriteLine("客户端工作中...");
}
}
Console.ReadLine();
}
}
}
```

### 源代码

你可以在第`23`章的`Chapter`子目录中找到`MathServiceLibrary`解决方案。

## 设计 WCF 数据协定

本章的最后一个示例展示了如何构建 WCF 数据协定。之前的 WCF 服务定义了操作 CLR 基本数据类型的简单方法。当你使用任何 HTTP 绑定类型（例如`basicHttpBinding`和`wsHttpBinding`）时，传入和传出的简单数据类型会自动格式化为 XML 元素。与此相关，如果你使用基于 TCP 的绑定（例如`netTcpBinding`），简单数据类型的参数和返回值将使用紧凑的二进制格式进行传输。

> **注意**
>
> WCF 运行时也会自动编码任何标记了`[Serializable]`特性的类型；然而，这不是定义 WCF 协定的首选方式，仅出于向后兼容性而包含。

但是，当你定义使用自定义类作为参数或返回值的服务协定时，最佳实践是使用 WCF 数据协定对此类数据进行建模。简而言之，数据协定是使用`[DataContract]`特性修饰的类型。同样，你必须使用`[DataMember]`特性标记你希望作为提议协定一部分的每个字段。

> **注意**
>
> 在.NET 平台的早期版本中，必须使用`[DataContract]`和`[DataMember]`来确保自定义数据类型被正确表示。微软后来放宽了这一要求；严格来说，你不需要在自定义数据类型上使用这些特性；然而，这被认为是.NET 的最佳实践。

## 使用以 Web 为中心的 WCF 服务项目模板

下一个 WCF 服务将允许外部调用者与你在第 22 章创建的`AutoLot`数据访问层进行交互。此外，这个最终的 WCF 服务将使用基于 Web 的 WCF 服务模板创建，并托管在 IIS 下。

首先，启动 Visual Studio（使用管理员权限），然后访问`文件 ➤ 新建 ➤ 网站`菜单选项。选择`WCF 服务`项目类型，并确保`Web 位置`下拉菜单设置为`HTTP`（这会将服务安装在 IIS 下）。从以下 URI 公开服务：

```
http://localhost/AutoLotWCFService
```

图 23-19 显示了配置好的项目。

![A340876_8_En_23_Fig19_HTML.jpg](img/A340876_8_En_23_Fig19_HTML.jpg)

图 23-19. 创建以 Web 为中心的 WCF 服务

完成此操作后，右键单击解决方案（在解决方案资源管理器中），选择`添加 ➤ 现有项目`，从第 22 章选择`AutoLotDAL`项目，并对`AutoLotDAL.Models`重复此操作。你也可以只添加对`AutoLotDAL.dll`和`AutoLotDAL.Models.dll`的引用，但添加项目可以在以后调试数据访问。

在`App_Code`文件夹中，将`IService.cs`文件重命名为`IAutoLotService.cs`，然后在新命名的文件中定义初始服务协定，如下所示：

```
[ServiceContract]
public interface IAutoLotService
{
[OperationContract]
void InsertCar(string make, string color, string petname);
[OperationContract]
void InsertCar(InventoryRecord car);
[OperationContract]
List GetInventory();
}
```

此接口定义了三个方法，其中一个方法返回（尚未创建的）`InventoryRecord`类型的列表。你可能还记得，`InventoryRepo`的`GetAll()`方法返回一个`Inventory`记录的`List<T>`，这可能会让你疑惑为什么你的服务的`GetInventory()`方法返回的是不同类`InventoryRecord`的`List<T>`。

WCF 的构建是为了遵循 SOA 原则的使用，其中一条原则是针对协定而非实现进行编程。因此，你不会向外部调用者返回.NET 特定的`Inventory`类型；相反，你将返回一个自定义数据协定（`InventoryRecord`），该协定将以与具体实现无关的方式在包含的 WSDL 文档中正确表达。

要创建自定义数据协定，请在`App_Code`文件夹下添加一个名为`InventoryRecord.cs`的新类。按如下方式定义`InventoryRecord`数据协定：

```
using System.Runtime.Serialization;
[DataContract]
public class InventoryRecord
{
[DataMember]
public int ID;
[DataMember]
public string Make;
[DataMember]
public string Color;
[DataMember]
public string PetName;
}
```

如果你按现状实现`IAutoLotService`接口，然后构建一个宿主并尝试从客户端调用这些方法，你可能会惊讶地发现会收到运行时异常。原因：WSDL 描述的要求之一是，从给定端点公开的每个方法必须具有唯一名称。因此，虽然就 C#而言方法重载完全可行，但当前的 Web 服务规范不允许两个同名的`InsertCar()`方法。

幸运的是，`[OperationContract]`属性支持一个命名属性（`Name`），它允许你指定 C#方法在 WSDL 描述中的表示方式。基于此，你可以将`InsertCar()`的第二个版本更新如下：

# 第七部分：Windows Presentation Foundation

## 24. 介绍 Windows Presentation Foundation 和 XAML

```csharp
public interface IAutoLotService
{
...
[OperationContract(Name = "InsertCarWithDetails")]
void InsertCar(InventoryRecord car);
}
```

## 更新 NuGet 包并安装 `AutoMapper` 和 EF

在实现服务契约之前，你需要添加`AutoMapper` NuGet 包。该包专门用于根据属性名称和值将一个对象转换为另一个对象。

> **注意**：`AutoMapper` 非常强大，本章仅触及皮毛。你将在后续章节中多次使用 `AutoMapper`。有关 `AutoMapper` 的更多信息，请参阅 [`http://automapper.org/`](http://automapper.org/) 上的文档。

右键单击`AutoLotWCFService`项目，选择“管理 NuGet 包”。加载屏幕后，你可能会看到一条消息，提示“此解决方案中缺少某些 NuGet 包……”。如果看到此消息，请单击消息末尾的“还原”按钮。

接下来，单击顶部的“浏览”，如果`AutoMapper`尚未显示，请在搜索框中输入`AutoMapper`。选择它并单击“安装”，如图 23-20 所示。

![A340876_8_En_23_Fig20_HTML.jpg](img/A340876_8_En_23_Fig20_HTML.jpg)

图 23-20 安装 AutoMapper

最后，使用 NuGet 包管理器安装`EntityFramework 6.1.3` NuGet 包。

## 实现服务契约

现在将`Service.cs`重命名为`AutoLotService.cs`。`AutoLotService`类型按如下方式实现`IAutoLotService`接口（请确保将`AutoLotDAL.Models`、`AutoLotDAL.Repos`和`AutoMapper`命名空间导入到此代码文件中）：

```csharp
using AutoLotDAL.Models;
using AutoLotDAL.Repos;
using AutoMapper;
public class AutoLotService : IAutoLotService
{
public AutoLotService()
{
Mapper.Initialize(cfg => cfg.CreateMap());
}
public void InsertCar(string make, string color, string petname)
{
var repo = new InventoryRepo();
repo.Add(new Inventory {Color = color, Make = make, PetName = petname});
repo.Dispose();
}
public void InsertCar(InventoryRecord car)
{
var repo = new InventoryRepo();
repo.Add(new Inventory { Color = car.Color, Make = car.Make, PetName = car.PetName});
repo.Dispose();
}
public List GetInventory()
{
var repo = new InventoryRepo();
var records = repo.GetAll();
var results = Mapper.Map>(records);
repo.Dispose();
return results;
}
}
```

在构造函数中，你通过使用泛型`CreateMap()`函数并传入 From 和 To 类型，告知`AutoMapper`将要转换的类型，如下所示：

```csharp
Mapper.Initialize(cfg => cfg.CreateMap());
```

当将`Inventory`类型的`List<T>`转换为`InventoryRecord`类型的`List<T>`时，你随后调用`Map()`函数，如下所示：

```csharp
var results = Mapper.Map>(records);
```

其余代码非常直接，调用`InventoryRepo`上的方法。

## `*.svc` 文件的作用

当你创建面向 Web 的 WCF 服务时，你会发现项目中包含一个具有`*.svc`文件扩展名的特定文件。此特定文件是 IIS 托管的任何 WCF 服务所必需的；它描述了安装点内服务实现的名称和位置。由于你已更改了起始文件和 WCF 类型的名称，现在必须按如下方式更新`Service.svc`文件的内容：

```

```

## 检查 `Web.config` 文件

在 HTTP 下创建的 WCF 服务的`Web.config`文件将使用本章前面介绍的许多 WCF 简化功能。正如在本书后面检查 ASP.NET 时将更详细描述的那样，`Web.config`文件的作用类似于可执行文件的`*.config`文件；然而，它还控制许多特定于 Web 的设置。对于此示例，请注意 MEX 已启用，并且你无需手动指定自定义`<endpoint>`。

## 将连接字符串添加到 `Web.config` 文件

对`Web.config`的最后更改是添加 SQL Server Express 中`AutoLot`数据库的连接字符串。此版本需要添加`User Id`和`Password`，并删除`Integrated Security`条目，或更改 IIS 和 SQL Server 中的一系列设置。你的条目应类似于以下内容：

> **注意**：要使此示例正常工作，SQL Server 必须启用“SQL Server 和 Windows 身份验证模式”。如果你使用下载文件中的代码，则需要更新`User Id`和`Password`设置以匹配你的配置。最后一点，LocalDb 和 IIS 不能很好地协同工作。虽然你可以使它们协同工作，但最好将 SQL Server Express 或更高版本与 WPF 一起使用。

## 测试服务

现在，你可以构建任何类型的客户端来测试你的服务，包括将`*.svc`文件的终结点传递给`WcfTestClient.exe`应用程序。

```
WcfTestClient http://localhost/AutoLotWCFService/Service.svc
```

如果你想构建自定义客户端应用程序，可以使用“添加服务引用”对话框，就像本章前面为`MagicEightBallServiceClient`和`MathClient`项目示例所做的那样。

## 源代码

你可以在第 23 章子目录中找到`AutoLotWCFService`项目。

至此，我们对 Windows Communication Foundation API 的探讨告一段落。当然，WCF 的内容远不止本章所能涵盖；然而，如果你理解了这里介绍的材料，你就具备了进一步探索更多细节的良好基础。如果你想了解更多关于 WCF 的信息，请务必查阅.NET Framework 4.7 SDK 文档。

# 总结

本章向你介绍了 Windows Communication Foundation（WCF），它代表了.NET 平台下的核心分布式编程 API。正如本章所述，WCF 的主要动机是提供一个统一的对象模型，将许多（以前不相关的）分布式计算 API 整合到一个统一的框架下。此外，WCF 服务由指定的地址、绑定和契约表示（你可以通过友好的缩写 ABC 轻松记住）。

你还了解到，一个典型的 WCF 应用程序涉及三个相互关联的程序集。第一个程序集定义了表示服务功能的服务契约和服务类型。然后，该程序集由自定义可执行文件、IIS 虚拟目录或 Windows 服务托管。最后，客户端程序集使用生成的代码文件（定义了代理类型）和应用程序配置文件中的设置来与远程类型通信。

本章还介绍了如何使用许多 WCF 编程工具，例如`SvcConfigEditor.exe`（允许你修改`*.config`文件）、`WcfTestClient.exe`应用程序（用于快速测试 WCF 服务）以及各种 Visual Studio WCF 项目模板。你还了解了许多配置简化，包括默认终结点和行为。