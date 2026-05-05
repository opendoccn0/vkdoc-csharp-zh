# 8. WCF 服务

摘要

在第 7 章中，我们学习了如何使用 ASP.NET Web API 构建服务基础设施，以使用 Entity Framework Code First 连接到 SQL Server。在本章中，我们将继续学习如何使用 Windows Communication Framework (WCF) 构建服务基础设施。

在第 7 章中，我们学习了如何使用 ASP.NET Web API 构建服务基础设施，以使用 Entity Framework Code First 连接到 SQL Server。在本章中，我们将继续学习如何使用 Windows Communication Framework (WCF) 构建服务基础设施。

本章首先简要介绍如何为 WinRT 构建业务应用，然后介绍适用于 Windows Runtime 的 Prism，它用于通过一种称为 PubSub 事件的松散耦合通信机制和应用程序生命周期管理来实现 Model-View-ViewModel (MVVM) 模式并支持导航。我们将通过使用 XAML/C#、Prism 和 Entity Framework Code First（以 WCF 作为服务层）开发一个物料清单 (BOM) Windows 8 应用来学习这些概念。

## 适用于 WinRT 的业务应用

适用于 WinRT 的业务应用可以大致分为两种不同类型的应用程序：企业对消费者 (B2C) 应用程序和业务线 (LOB) 应用程序。B2C 应用程序是一种允许公司外部人员（主要是消费者）访问公司产品和服务的应用程序，例如预订系统、实用程序应用等，这些应用让我们能够管理和支付账单。LOB 应用程序通常促进精确的客户交易或业务需求，它们可以是消费者服务应用、企业 CRM、发票系统或库存系统。

## Prism 概述

适用于 Windows Runtime 的 Prism 是一组指导原则，用于使用 XAML 和 C# 在 WinRT 上构建业务应用程序。Prism 基于各种架构目标，如松散耦合、关注点分离、可维护性、可测试性以及利用 MVVM 利用 WinRT 平台特性。适用于 WinRT 的 Prism 提供了几个可下载的、可重用的基础设施类库。

注意 适用于 Windows 8 的 Prism 应用可以从 [`http://prismwindowsruntime.codeplex.com/`](http://prismwindowsruntime.codeplex.com/) 下载。

我们简要介绍的第一个库是 `Microsoft.Practices.Prism.StoreApps`。此库提供以下功能：

*   通过包含 View 和 ViewModel 的基类来支持 MVVM。
*   导航。
*   应用程序状态管理。
*   作为 MVVM 模式一部分的命令支持。
*   验证。
*   支持 WinRT 平台特性，如搜索/设置超级按钮和弹出窗口。

接下来我们将看到 `Microsoft.Practices.Prism.PubSubEvents`，一个封装了 PubSub 功能的库。Prism 中的 `Pubsub` 事件基于 `EventAggregator` 模式，该模式有助于在 ViewModel 和客户端服务之间实现松散耦合的通信。此模式的一般思想是，当系统中的组件想要相互通信时，它们不会按类型或生命周期耦合，而是松散耦合。这是通过在发布者和订阅者之间放置一个中间人（即 `EventAggregator`）来实现的；它们不直接相互依赖，而是依赖于中间人。`EventAggregator` 是事件对象的容器，这些事件对象承担了大部分工作。事件对象由订阅者订阅，并由发布者发布。

### Prism 入门

我们使用来自 Microsoft Patterns & Practices 的适用于 Windows Runtime 的 Prism 指导。Microsoft Patterns & Practices 是一个提供 Microsoft 开发技术最佳实践和设计模式指导的团队。他们一些流行的产品包括 Enterprise Library 和 Prism 4。这些指导帮助我们编写易于维护、扩展和测试的业务应用程序。

Microsoft Patterns & Practices 项目网站包含大量项目和示例应用程序，展示了最佳实践。您可以在 [`http://pnp.azurewebsites.net/en-us/projects.htm`](http://pnp.azurewebsites.net/en-us/projects.htm) 找到它。

## 构建物料清单 Windows 8 应用

物料清单 (BOM) 用于列出构建组件所需的零件或项目，可以是工业设备、软件或物理建筑材料，通过将每个单独的项目与组件关联起来。BOM 应用有助于为制造、生产和准时制环境维护集中且准确的项目记录。使用此类应用有助于改进物料管理、控制库存并降低制造成本。

我们将使用 XAML 和 C# 创建 BOM 应用（参见图 8-1），以 SQL Server 作为数据库，并显示组件及其对应的零件。使用此应用，用户可以添加新组件和零件，还可以将一个或多个零件与组件关联。

![A978-1-4302-4993-1_8_Fig1_HTML.jpg](img/A978-1-4302-4993-1_8_Fig1_HTML.jpg)

图 8-1. 显示组件和零件的物料清单应用

我们还使用 WCF 为 BOM 应用和 SQL Server 之间的数据交互创建一个服务层。就像第 6 章中的派对策划者应用一样，这里我们也使用 Entity Framework Code First 作为数据访问层。

### 开始

首先，让我们创建一个新的 Windows 应用商店空白应用 (XAML) 项目，并将其命名为 `BOM.App`。我们添加 `Microsoft.Practices.Prism.StoreApps` 和 `Microsoft.Practices.Prism.PubSubEvents` 项目（它们是适用于 Windows Runtime 的 Prism 下载的一部分），并将它们作为项目引用添加到 `BOM.App` 中。

接下来，我们向解决方案添加一个新的 WCF 服务应用程序，如图 8-2 所示，并将其命名为 `BOM.Services`。

![A978-1-4302-4993-1_8_Fig2_HTML.jpg](img/A978-1-4302-4993-1_8_Fig2_HTML.jpg)

图 8-2. 用于添加新 WCF 服务应用程序的 Visual Studio 模板

要启用 Entity Framework，请使用 NuGet 包在 `BOM.Services` 项目中引用该库，如图 8-3 所示。

![A978-1-4302-4993-1_8_Fig3_HTML.jpg](img/A978-1-4302-4993-1_8_Fig3_HTML.jpg)

图 8-3. 使用 NuGet 包添加对 Entity Framework 的引用

下一步是在 `BOM.Services` 项目中创建一个名为 `Models` 的文件夹，并向其中添加一个名为 `BillOfMaterial.cs` 的文件。BOM 解决方案项目结构将如图 8-4 所示。

![A978-1-4302-4993-1_8_Fig4_HTML.jpg](img/A978-1-4302-4993-1_8_Fig4_HTML.jpg)

图 8-4. BOM 项目结构

`BillOfMaterial.cs` 包含三个 POCO 类，分别代表三个数据库表：Component、Part 和 BillOfMaterial。

*   Component：存储组件详情。
*   Part：存储零件详情。
*   BillOfMaterial：存储 BOM 信息，如 ComponentID 和 PartID。

这些类是非常简单的实体类，不依赖于 Entity Framework。这些类的属性代表数据库表的列。我们使用 `DataContract` 属性装饰类，并使用 `DataMember` 属性装饰类中的属性（参见清单 8-1），以便序列化数据并将其传输到 WCF 客户端。

清单 8-1. BOM 实体类

`using System;`
`using System.Collections.Generic;`
`using System.ComponentModel.DataAnnotations;`
`using System.ComponentModel.DataAnnotations.Schema;`
`using System.Linq;`
`using System.Runtime.Serialization;`
`using System.Web;`
`namespace BOM.Service.Models`
`{`
    `[DataContract(IsReference = true)]`
    `public class Part`
    `{`
        `[Key]`
        `[DataMember]`
        `public int PartID { get; set; }`
        `[DataMember]`
        `public string PartName { get; set; }`
        `[DataMember]`
        `public int StockCount { get; set; }`
        `[DataMember]`
        `public virtual ICollection<BillOfMaterial> BOMParts { get; set; }`
    `}`
    `[DataContract(IsReference = true)]`
    `public class Component`
    `{`
        `[Key]`
        `[DataMember]`
        `public int ComponentID { get; set; }`
        `[DataMember]`
        `public string ComponentName { get; set; }`
        `[DataMember]`
        `public virtual ICollection<BillOfMaterial> BOMComponents { get; set; }`
    `}`
    `[DataContract(IsReference = true)]`
    `public class BillOfMaterial`
    `{`
        `[Key]`
        `[DataMember]`
        `public int BOMID { get; set; }`
        `[DataMember]`
        `public int ComponentID { get; set; }`
        `[DataMember]`
        `public int PartID { get; set; }`
        `[DataMember]`
        `public int Quantity { get; set; }`
        `[ForeignKey("PartID"), Column(Order = 0)]`
        `[DataMember]`
        `public virtual Part BOMPart { get; set; }`
        `[ForeignKey("ComponentID"), Column(Order = 1)]`
        `[DataMember]`
        `public virtual Component BOMComponent { get; set; }`
    `}`
`}`

### 添加 DataContext

我们在 `Models` 文件夹中创建定制的数据库上下文类 `BOMDataContext`，如清单 8-2 所示。此类派生自 Entity Framework 基类型 `DbContext`。`DbContext` 使用实体类模式自动生成数据库，并且还表示与数据库的会话，允许查询数据库。上下文包含属性 `DbSet`，它表示我们模型中的 POCO 类型类。我们还重写了 `OnModelCreating` 方法，以设置必填字段和模型之间的关系。

清单 8-2. `BOMDataContext` 类具有表示模型的属性

`using System;`
`using System.Collections.Generic;`
`using System.Configuration;`
`using System.Data.Entity;`
`using System.Linq;`
`using System.Web;`
`namespace BOM.Service.Models`
`{`
    `public class BOMDataContext : DbContext`
    `{`
        `public BOMDataContext()`
        `{`
                    `Configuration.AutoDetectChangesEnabled = true;`
                    `Configuration.LazyLoadingEnabled = true;`
                    `Configuration.ProxyCreationEnabled = true;`
                    `Configuration.ValidateOnSaveEnabled = true;`
            `}`
        `protected override void Dispose(bool disposing)`
        `{`
            `Configuration.LazyLoadingEnabled = false;`
            `base.Dispose(disposing);`
        `}`
        `public DbSet<Part> Parts { get; set; }`
        `public DbSet<Component> Components { get; set; }`
        `public DbSet<BillOfMaterial> BillOfMaterials { get; set; }`
        `protected override void OnModelCreating(DbModelBuilder modelBuilder)`
        `{`
            `modelBuilder.Entity<Part>()`
                `.Property(s => s.PartName)`
                `.IsRequired();`
            `modelBuilder.Entity<Component>()`
                        `.Property(s => s.ComponentName)`
                        `.IsRequired();`
            `modelBuilder.Entity<Part>()`
                `.HasMany<BillOfMaterial>(e => e.BOMParts);`
            `modelBuilder.Entity<Component>()`
                `.HasMany<BillOfMaterial>(e => e.BOMComponents);`
            `modelBuilder.Entity<BillOfMaterial>()`
                       `.Property(s => s.ComponentID)`
                       `.IsRequired();`
            `modelBuilder.Entity<BillOfMaterial>()`
                       `.Property(s => s.PartID)`
                       `.IsRequired();`
        `}`
    `}`
`}`

### 添加 Web 服务

模型和 DataContext 就位后，我们现在添加一个 WCF Web 服务 `BOMServices.svc`，用于处理来自应用的 HTTP 请求。此 WCF 服务具有提供基本 CRUD 操作的必要方法，如清单 8-3 所示。

清单 8-3. 为 BOM WCF 服务定义服务合同的 WCF 合同接口

`using System;`
`using System.Collections.Generic;`
`using System.Linq;`
`using System.Runtime.Serialization;`
`using System.ServiceModel;`
`using System.ServiceModel.Web;`
`using System.Text;`
`using BOM.Service.Models;`
`namespace BOM.Service`
`{`
    `[ServiceContract]`
    `public interface IBOMServices`
    `{`
        `[OperationContract]`
        `IList<Part> GetAllParts();`
        `[OperationContract]`
        `IList<Component> GetAllComponents();`
        `[OperationContract]`
        `void AddComponent(Component component);`
        `[OperationContract]`
        `void DeleteComponent(Component component);`
        `[OperationContract]`
        `void AddPart(Part part);`
        `[OperationContract]`
        `void DeletePart(Part part);`
        `[OperationContract]`
        `void AddBOM(BillOfMaterial bom);`
        `[OperationContract]`
        `void RemoveBOM(BillOfMaterial bom);`
    `}`
`}`

首先，我们使用标记了 `ServiceContractAttribute` 和 `OperationContractAttribute` 属性的接口定义一个服务合同。让我们通过实现服务合同来详细查看 Web 方法，如清单 8-4 所示。

*   GetAllComponents：此方法通过使用 Entity Framework 的 `Include` 方法，从 Component 表中检索所有组件以及相应的导航属性，如 Parts 和 BOM。
*   GetAllParts：检索所有零件以及相应的 BOM。
*   AddComponent：向 Component 表添加一行。
*   DeleteComponent：从表中删除一个组件，以及该组件在 BOM 表中的所有对应行。
*   AddPart：向 Part 表添加一行。
*   DeletePart：从 Part 表中删除一行，以及该零件在 BOM 表中的所有对应行。
*   AddBOM：此方法首先检查是否存在具有相似 ComponentID 和 PartID 的匹配 BOM。如果存在，则更新该 BOM 的 Quantity；否则，它将向 BOM 表添加一个新行。
*   RemoveBOM：从 BOM 表中删除一行。

清单 8-4. 实现 BOMService 方法

`using System;`
`using System.Collections.Generic;`
`using System.Linq;`
`using System.Runtime.Serialization;`
`using System.ServiceModel;`
`using System.ServiceModel.Web;`
`using System.Text;`
`using BOM.Service.Models;`
`namespace BOM.Service`
`{`
    `public class BOMServices : IBOMServices`
    `{`
        `public IList<Part> GetAllParts()`
        `{`
            `using (var ctx = new BOMDataContext())`
            `{`
                `ctx.Configuration.ProxyCreationEnabled = false;`
                `var parts = ctx.Parts`
                    `.Include("BOMParts")`
                    `.ToList();`
                `ctx.Configuration.ProxyCreationEnabled = true;`
                `return parts;`
            `}`
        `}`
        `public IList<Component> GetAllComponents()`
        `{`
            `using (var ctx = new BOMDataContext())`
            `{`
                `ctx.Configuration.ProxyCreationEnabled = false;`
                `var components = ctx.Components`
                    `.Include("BOMComponents")`
                    `.Include("BOMComponents.BOMPart")`
                    `.ToList();`
                `ctx.Configuration.ProxyCreationEnabled = true;`
                `return components;`
            `}`
        `}`
        `public void AddComponent(Component component)`
        `{`
            `using (var ctx = new BOMDataContext())`
            `{`
                `ctx.Components.Add(component);`
                `ctx.SaveChanges();`
            `}`
        `}`
        `public void DeleteComponent(Component component)`
        `{`
            `using (var ctx = new BOMDataContext())`
            `{`
                `foreach (var bom in component.BOMComponents)`
                `{`
                    `ctx.BillOfMaterials.Remove(bom);`
                `}`
                `ctx.Components.Remove(component);`
                `ctx.SaveChanges();`
            `}`
        `}`
        `public void AddPart(Part part)`
        `{`
            `using (var ctx = new BOMDataContext())`
            `{`
                `ctx.Parts.Add(part);`
                `ctx.SaveChanges();`
            `}`
        `}`
        `public void DeletePart(Part part)`
        `{`
            `using (var ctx = new BOMDataContext())`
            `{`
                `foreach (var bom in part.BOMParts)`
                `{`
                    `ctx.BillOfMaterials.Remove(bom);`
                `}`
                `ctx.Parts.Remove(part);`
                `ctx.SaveChanges();`
            `}`
        `}`
        `public void AddBOM(BillOfMaterial bom)`
        `{`
            `using (var ctx = new BOMDataContext())`
            `{`
                `var bomv = ctx.BillOfMaterials.Where(b => b.ComponentID == bom.ComponentID && b.PartID == bom.PartID);`
                `if (bomv.Any())`
                `{`
                    `var oldBOM = bomv.First();`
                    `oldBOM.Quantity = oldBOM.Quantity + bom.Quantity;`
                `}`
                `else`
                `{`
                    `ctx.BillOfMaterials.Add(bom);`
                `}`
                `ctx.SaveChanges();`
            `}`
        `}`
        `public void RemoveBOM(BillOfMaterial bom)`
        `{`
            `using (var ctx = new BOMDataContext())`
            `{`
                `ctx.BillOfMaterials.Remove(bom);`
                `ctx.SaveChanges();`
            `}`
        `}`
    `}`
`}`

当第一次调用清单 8-4 中的任何方法时，Entity Framework Code First 使用一组约定来确定模式，并创建数据库以及必要的表和表之间的参照完整性。它使用来自 `web.config` 文件的数据库连接信息。创建完成后，我们可以在 VS.NET SQL Server 对象资源管理器（Ctrl + \、Ctrl + S）中看到该数据库。

## 消费 WCF 服务

从 BOM.App 消费 BOM.Services WCF 服务非常简单，就像向项目添加 DLL 引用一样。要消费该服务，我们首先必须添加一个服务引用，这可以通过在解决方案资源管理器的 BOM.App 项目部分右键单击“引用”，然后选择“添加服务引用”来完成。这将显示“添加服务引用”页面，如图 8-5 所示。为 WCF 服务提供一个逻辑命名空间 `BOMWcfServices`，然后选择“确定”。此操作会生成一个客户端代理类的托管源代码文件，我们将在客户端服务类 `BOMClientServices` 中使用它（参见清单 8-5）。

![A978-1-4302-4993-1_8_Fig5_HTML.jpg](img/A978-1-4302-4993-1_8_Fig5_HTML.jpg)

图 8-5. 使用 Visual Studio 的“添加服务引用”页面创建代理类

清单 8-5. BOMClientService 封装了 WCF 服务方法

`using System;`
`using System.Collections.ObjectModel;`
`using System.Threading.Tasks;`
`using BOM.BOMWcfServices;`
`using Microsoft.Practices.Prism.PubSubEvents;`
`using BOM.Models;`
`namespace BOM.Services`
`{`
    `public interface IBOMClientService`
    `{`
        `Task<ObservableCollection<Component>> GetComponentsAsync();`
        `Task<ObservableCollection<Part>> GetAllPartsAsync();`
        `void AddComponentAsync(Component component);`
        `void AddPartAsync(Part part);`
        `void AddBOMAsync(BillOfMaterial bom);`
    `}`
    `public class BOMClientService : IBOMClientService`
    `{`
         `private IEventAggregator _eventAggregator;`
         `public BOMClientService(IEventAggregator eventAggregator)`
         `{`
             `_eventAggregator = eventAggregator;`
         `}`
        `public Task<ObservableCollection<Component>> GetComponentsAsync()`
        `{`
            `var client= new BOMServicesClient();`
            `return client.GetAllComponentsAsync();`
        `}`
        `public Task<ObservableCollection<Part>> GetAllPartsAsync()`
        `{`
            `var client = new BOMServicesClient();`
            `return client.GetAllPartsAsync();`
        `}`
        `public async void AddComponentAsync(Component component)`
        `{`
            `var client = new BOMServicesClient();`
            `await client.AddComponentAsync(component);`
            `_eventAggregator.GetEvent<ComponentSaveEvent>().Publish(null);`
        `}`
        `public async void AddPartAsync(Part part)`
        `{`
            `var client = new BOMServicesClient();`
            `await client.AddPartAsync(part);`
            `_eventAggregator.GetEvent<PartSaveEvent>().Publish(null);`
        `}`
        `public async void AddBOMAsync(BillOfMaterial bom)`
        `{`
            `var client = new BOMServicesClient();`
            `await client.AddBOMAsync(bom);`
            `_eventAggregator.GetEvent<ComponentSaveEvent>().Publish(null);`
        `}`
    `}`
`}`

`BOMClientServices` 是一个客户端服务类，通过依赖注入注入到 ViewModel 中。此类封装了 BOM.Services 的 WCF 服务的创建和操作，并使用 `EventAggregator` 服务发布事件，这些事件在 ViewModel 中处理。

## 在 Windows 8 应用中集成 Prism

将 Prism 集成到 BOM.App 项目中的第一步是添加对库 `Microsoft.Practices.Prism.StoreApps` 和 `Microsoft.Practices.Prism.PubSubEvent` 的引用。接下来，我们需要更新 `App.Xaml` 的 `App` 类。`App` 类被更新为派生自 `Microsoft.Practices.Prism.StoreApps` 库中的 `MvvmAppBase` 类，以获得对 MVVM 和 Windows 应用商店应用所需的核心服务的支持。

然后，我们在 `App` 类中重写 MVVMAppBase 的 `OnLaunchApplication` 抽象方法，并添加起始页导航代码。由于 BOM 应用只有一个页面 `BillOfMaterialPage.xaml`，我们添加代码导航到该页面，如清单 8-6 所示。

清单 8-6. 集成了 Prism 的 App 类

`using System;`
`using System.Globalization;`
`using BOM.Services;`
`using Microsoft.Practices.Prism.PubSubEvents;`
`using Microsoft.Practices.Prism.StoreApps;`
`using Microsoft.Practices.Prism.StoreApps.Interfaces;`
`using Microsoft.Practices.Unity;`
`using Windows.ApplicationModel;`
`using Windows.ApplicationModel.Activation;`
`using Windows.ApplicationModel.Resources;`
`using Windows.UI.Notifications;`
`using Windows.UI.Xaml;`
`using Windows.UI.Xaml.Controls;`
`namespace BOM`
`{`
    `sealed partial class App : MvvmAppBase`
    `{`
        `// 创建将在应用中用于类型解析的单例容器`
        `private readonly IUnityContainer _container = new UnityContainer();`
        `//Bootstrap：应用单例服务声明`
        `private IEventAggregator _eventAggregator;`
        `public App()`
        `{`
            `InitializeComponent();`
            `Suspending += OnSuspending;`
        `}`
        `protected override void OnLaunchApplication(LaunchActivatedEventArgs args)`
        `{`
            `NavigationService.Navigate("BillOfMaterial", null);`
        `}`
        `protected override void OnInitialize(IActivatedEventArgs args)`
        `{`
            `_eventAggregator = new EventAggregator();`
            `_container.RegisterInstance(NavigationService);`
            `_container.RegisterInstance(_eventAggregator);`
            `_container.RegisterType<IBOMClientService, BOMClientService>(new ContainerControlledLifetimeManager());`
            `ViewModelLocator.SetDefaultViewTypeToViewModelTypeResolver((viewType) =>`
            `{`
                `var viewModelTypeName = string.Format(CultureInfo.InvariantCulture`
                                `, "BOM.ViewModels.{0}ViewModel"`
                                `, viewType.Name);`
                `var viewModelType = Type.GetType(viewModelTypeName);`
                `return viewModelType;`
            `});`
        `}`
        `private void OnSuspending(object sender, SuspendingEventArgs e)`
        `{`
            `SuspendingDeferral deferral = e.SuspendingOperation.GetDeferral();`
            `deferral.Complete();`
        `}`
        `protected override object Resolve(Type type)`
        `{`
            `return _container.Resolve(type);`
        `}`
    `}`
`}`

接下来，我们使用 NuGet 包向项目添加对 `Unity` 库的引用，如图 8-6 所示。Unity 应用程序块 (Unity) 是一个轻量级、可扩展的依赖注入容器，支持构造函数、属性和方法调用注入。使用 Unity 有助于使代码更易于维护、扩展和测试。

![A978-1-4302-4993-1_8_Fig6_HTML.jpg](img/A978-1-4302-4993-1_8_Fig6_HTML.jpg)

图 8-6. 使用 NuGet 包添加对 Unity 的引用

现在，Unity 库就位后，我们在 `App` 类中创建一个 `UnityContainer` 类的实例（参见清单 8-5），并使用 Unity 依赖注入容器来注册和解析类型和实例。

最后，我们在 `App` 类中重写 `OnInitialize` 方法，并为 Unity 容器注册类型。在这里，我们注册以下类型。

*   NavigationService：通过用应用程序内的另一个视图替换一个视图来帮助在视图之间导航。
*   IEventAggregator：`EventAggregator` 类作为容器中的服务提供，可以通过 `IEventAggregator` 接口检索。事件聚合器负责定位或构建事件，并维护系统中事件的集合。
*   BOMClientService：如前所述，`BOMClientService` 类（参见清单 8-5）是容器内的一个客户端服务，可以通过 `IBOMService` 检索。此服务通过使用我们通过向 WCF 服务添加服务引用（如图 8-5 所示）生成的代理类与 BOM WCF 服务通信，向应用公开一些 BOM.Services WCF 方法。

## 设计 BOM 应用用户界面

BOM 应用是一个单页面 (`BillOfMaterialPage.xaml`) UI，分为两个部分。应用的左侧将列出所有组件及其对应的零件，如图 8-1 所示。此部分包含一个 ListView 控件，该控件绑定到 `ComponentViewModel` 集合。右侧部分列出所有零件以供查找。除了这两个部分之外，我们还在底部有一个应用栏，其中包含两个用于添加新组件和零件的按钮。`BillOfMaterialPage.xaml` 还有三个弹出控件，用于保存添加 Component、Part 和 BOM 的界面（参见清单 8-7）。

清单 8-7. 带有 ListViews、弹出控件和应用栏按钮的 BillOfMaterialPage.xaml

`<Infrastructure:VisualStateAwarePage`
`x:Name="pageRoot"`
`x:Class="BOM.Views.BillOfMaterialPage"`
`DataContext="{Binding DefaultViewModel, RelativeSource={RelativeSource Self}}"`
`xmlns="` [`http: //schemas.microsoft.com/winfx/2006/xaml/presentation`](http://schemas.microsoft.com/winfx/2006/xaml/presentation) `"`
`xmlns:x="` [`http: //schemas.microsoft.com/winfx/2006/xaml`](http://schemas.microsoft.com/winfx/2006/xaml) `"`
``````````````` `````````````` `xmlns:d="` [`http: //schemas.microsoft.com/expression/blend/2008`](http://schemas.microsoft.com/expression/blend/2008) `"`
`xmlns:mc="` [`http://schemas.openxmlformats.org/markup-compatibility/2006`](http://schemas.openxmlformats.org/markup-compatibility/2006) `"`
`Infrastructure:ViewModelLocator.AutoWireViewModel="true"`
`mc:Ignorable="d">`
`<Page.Resources>`
        `<x:String x:Key="AppName">物料清单</x:String>`
`<!--物料清单数据模板-->`
`<DataTemplate x:Key="BOMDataTemplate">`
        `<StackPanel>`
                `<TextBlock`
                        `Text="{Binding BOMPart.PartName}"/>`
                `<StackPanel`
                `Orientation="Horizontal">`
                        `<TextBlock`
                                `Text="可用库存："/>`
                        `<Border>`
                                `<TextBlock`
                                        `Text="{Binding BOMPart.StockCount}"/>`
                        `</Border>`
                        `<TextBlock`
                                `Text="所需零件："/>`
                        `<Border>`
                                `<TextBlock`
                                        `Text="{Binding Quantity}"/>`
                        `</Border>`
                `</StackPanel>`
        `</StackPanel>`
`</DataTemplate>`
`<!--组件数据模板-->`
`<DataTemplate x:Key="ComponentDataTemplate">`
        `<StackPanel>`
        `<Grid>`
                `<Grid.ColumnDefinitions>`
                        `<ColumnDefinition/>`
                        `<ColumnDefinition/>`
                `</Grid.ColumnDefinitions>`
                `<StackPanel`
                        `Orientation="Horizontal">`
                         `<TextBlock`
                                `Text="{Binding ComponentName}"/>`
                `</StackPanel>`
                `<StackPanel`
                        `Grid.Column="1"`
                        `Orientation="Horizontal">`
                   `<Button`
                   `Content="添加零件"`
                   `Command="{Binding AddPartsCommand, Mode=OneWay}"/>`
                `</StackPanel>`
        `</Grid>`
        `<!--用于显示组件零件的 ListBox-->`
        `<ListBox`
        `ItemsSource="{Binding BOMComponents}"`
        `ItemTemplate="{StaticResource BOMDataTemplate}"/>`
        `</StackPanel>`
`</DataTemplate>`
`<!--零件数据模板-->`
`<DataTemplate x:Key="PartDataTemplate">`
        `<StackPanel>`
                `<TextBlock`
                        `Text="{Binding PartName}"/>`
                `<StackPanel`
                        `Orientation="Horizontal">`
                        `<TextBlock`
                                `Text="可用库存："/>`
                        `<Border>`
                                `<TextBlock`
                                        `Text="{Binding StockCount}"/>`
                        `</Border>`
                `</StackPanel>`
        `</StackPanel>`
`</DataTemplate>`
`</Page.Resources>`
`<Infrastructure:VisualStateAwarePage.BottomAppBar>`
        `<AppBar>`
                `<Grid>`
                `<Grid.ColumnDefinitions>`
                        `<ColumnDefinition/>`
                        `<ColumnDefinition/>`
                `</Grid.ColumnDefinitions>`
                `<StackPanel Orientation="Horizontal">`
                         `<!-- 添加组件的按钮-->`
                  `<Button x:Name="AddComponent"`
                           `Command="{Binding OpenComponentCommand, Mode=OneWay}"`
                           `Style="{StaticResource AddComponentAppBarButtonStyle}"/>`
                `</StackPanel>`
                `<StackPanel Grid.Column="1">`
                        `<!-- 添加零件的按钮-->`
                `<Button x:Name="AddPart"`
                        `Command="{Binding OpenPartCommand, Mode=OneWay}"`
                        `Style="{StaticResource AddPartAppBarButtonStyle}"/>`
                `</StackPanel>`
                `</Grid>`
        `</AppBar>`
`</Infrastructure:VisualStateAwarePage.BottomAppBar>`
`<Grid`
        `Style="{StaticResource LayoutRootStyle}">`
        `<Grid.ColumnDefinitions>`
                `<ColumnDefinition Width="769*"/>`
                `<ColumnDefinition Width="597*"/>`
        `</Grid.ColumnDefinitions>`
        `<Grid.RowDefinitions>`
                `<RowDefinition Height="140"/>`
                `<RowDefinition Height="12*"/>`
                `<RowDefinition Height="145*"/>`
        `</Grid.RowDefinitions>`
`<!-- 用于获取要添加的组件信息的弹出控件 -->`
`<Popup x:Name="AddComponentPopup"`
   `x:Uid="AddComponentPopup"`
   `AutomationProperties.AutomationId="AddComponentPopup"`
   `IsLightDismissEnabled="True"`
   `IsOpen="{Binding IsAddComponentPopupOpened, Mode=TwoWay}"`
   `Grid.RowSpan="3"`
   `Grid.ColumnSpan="2">`
   `<Border>`
                `<Grid>`
                        `<Grid.RowDefinitions>`
                                `<RowDefinition Height="Auto" />`
                                `<RowDefinition Height="Auto" />`
                                `<RowDefinition Height="38"/>`
                        `</Grid.RowDefinitions>`
                        `<Grid.ColumnDefinitions>`
                                `<ColumnDefinition Width="Auto" />`
                                `<ColumnDefinition Width="*" />`
                        `</Grid.ColumnDefinitions>`
                        `<TextBlock Grid.Column="0"`
                                `Grid.Row="0"`
                                `Text="组件"`
                                `Grid.ColumnSpan="2"`
                                `Style="{StaticResource HeaderTextStyle}"/>`
                        `<TextBlock`
                                `Grid.Column="0"`
                                `Grid.Row="1"`
                                `Text="组件名称"`
                                `Style="{StaticResource ResourceKey=SubheaderTextStyle}" />`
                        `<TextBox`
                                `Grid.Column="1"`
                                `Grid.Row="1" x:Name="txtComponentName"`
                                `Text="{Binding ComponentName, Mode=TwoWay}"/>`
                        `<Button`
                                `Command="{Binding AddComponentCommand, Mode=OneWay}"`
                                `Content="保存"`
                                `Grid.Row="2"`
                                `Grid.Column="1"/>`
                `</Grid>`
        `</Border>`
`</Popup>`
`<!-- 用于获取要添加的零件信息的弹出控件 -->`
`<Popup x:Name="AddPartPopup"`
`x:Uid="AddPartPopup"`
`AutomationProperties.AutomationId="AddPartPopup"`
`IsLightDismissEnabled="True"`
`IsOpen="{Binding IsAddPartPopupOpened, Mode=TwoWay}" Grid.RowSpan="3" Grid.ColumnSpan="2">`
`<Border>`
        `<Grid x:Name="addPart">`
                `<Grid.RowDefinitions>`
                        `<RowDefinition Height="Auto" />`
                        `<RowDefinition Height="Auto" />`
                        `<RowDefinition Height="Auto" />`
                        `<RowDefinition Height="38"/>`
                `</Grid.RowDefinitions>`
                `<Grid.ColumnDefinitions>`
                        `<ColumnDefinition Width="Auto" />`
                        `<ColumnDefinition Width="*" />`
                `</Grid.ColumnDefinitions>`
                `<TextBlock`
                        `Grid.Column="0"`
                        `Grid.Row="0"`
                        `Text="零件"`
                        `Grid.ColumnSpan="2"`
                        `Style="{StaticResource HeaderTextStyle}" />`
                `<TextBlock`
                        `Grid.Column="0"`
                        `Grid.Row="1"`
                        `Text="零件名称"`
                        `Style="{StaticResource ResourceKey=SubheaderTextStyle}" />`
                `<TextBox`
                        `Grid.Column="1"`
                        `Grid.Row="1"`
                        `Text="{Binding PartName, Mode=TwoWay}"/>`
                `<TextBlock`
                        `Grid.Column="0"`
                        `Grid.Row="2"`
                        `Text="数量"`
                        `Style="{StaticResource ResourceKey=SubheaderTextStyle}"/>`
                `<TextBox`
                        `Grid.Column="1"`
                        `Grid.Row="2"`
                        `Text="{Binding StockCount, Mode=TwoWay}"/>`
                `<Button`
                        `Command="{Binding AddPartCommand, Mode=OneWay}"`
                        `Content="保存"`
                        `Grid.Row="3"`
                        `Grid.Column="1"/>`
        `</Grid>`
`</Border>`
`</Popup>`
`<!-- 用于选择要作为 BOM 添加到组件的零件的弹出控件 -->`
`<Popup x:Name="AddBOMPopup"`
           `x:Uid="AddBOMPopup"`
           `AutomationProperties.AutomationId="AddBOMPopup"`
           `IsLightDismissEnabled="True"`
           `IsOpen="{Binding IsShowBOMPopupOpened, Mode=TwoWay}"`
           `Grid.RowSpan="3"`
           `Grid.ColumnSpan="2">`
`<Border>`
        `<Grid>`
                `<Grid.RowDefinitions>`
                        `<RowDefinition Height="Auto" />`
                        `<RowDefinition Height="Auto" />`
                        `<RowDefinition Height="Auto" />`
                        `<RowDefinition Height="38"/>`
                `</Grid.RowDefinitions>`
                `<Grid.ColumnDefinitions>`
                        `<ColumnDefinition Width="Auto" />`
                        `<ColumnDefinition Width="*" />`
                `</Grid.ColumnDefinitions>`
                `<TextBlock`
                        `Grid.Column="0"`
                        `Grid.Row="0"`
                        `Text="添加到 BOM"`
                        `Grid.ColumnSpan="2"`
                        `Style="{StaticResource HeaderTextStyle}" />`
                `<ListView`
                        `Grid.Row="1"`
                        `ItemsSource="{Binding Parts}"`
                        `SelectedItem="{Binding SelectedPart, Mode=TwoWay}"`
                        `ItemTemplate="{StaticResource PartDataTemplate}"`
                        `Grid.Column="0"`
                        `Grid.ColumnSpan="2">`
                `<TextBlock`
                        `Grid.Column="0"`
                        `Grid.Row="2"`
                        `Text="数量"`
                        `Style="{StaticResource ResourceKey=SubheaderTextStyle}"/>`
                `<TextBox`
                        `Grid.Column="1"`
                        `Grid.Row="2"`
                        `Text="{Binding BOMQuantity, Mode=TwoWay}"/>`
                `<Button`
                        `Command="{Binding AddBOMCommand, Mode=OneWay}"`
                        `Content="保存"`
                        `Grid.Row="3"`
                        `Grid.Column="1"/>`
        `</Grid>`
`</Border>`
`</Popup>`
`<Grid Grid.ColumnSpan="2">`
        `<Grid.ColumnDefinitions>`
                `<ColumnDefinition Width="Auto"/>`
                `<ColumnDefinition Width="*"/>`
        `</Grid.ColumnDefinitions>`
        `<TextBlock`
                `Grid.Column="1"`
                `Text="{Binding HeaderLabel}"`
                `Style="{StaticResource PageHeaderTextStyle}"/>`
`</Grid>`
`<!--用于显示组件的 ListView 控件-->`
`<ListView`
        `Grid.Row="2"`
        `ItemsSource="{Binding Components}"`
        `ItemTemplate="{StaticResource ComponentDataTemplate}"/>`
`<TextBlock`
        `Grid.Row="1"`
        `Text="组件" />`
`<TextBlock`
        `Grid.Row="1"`
        `Text="零件"`
        `Grid.Column="1"/>`
`<!--用于显示零件的 ListView 控件-->`
`<ListView`
        `Grid.Row="2"`
        `ItemsSource="{Binding Parts}"`
        `ItemTemplate="{StaticResource PartDataTemplate}"`
        `Grid.Column="1"/>`
`</Grid>`
`</Infrastructure:VisualStateAwarePage>`

注意 我们有意省略了本章中与控件样式和定位相关的大部分 XAML 代码，以简化说明并提高可读性。您可以从 APress 网站下载的源代码包含完整的实现。

## ViewModel

BOM.App 有两个 ViewModel：`BillOfMaterialPageViewModel` 和 `ComponentViewModel`，它们位于 `ViewModel` 文件夹中。`BillOfMaterialPageViewModel` 使用 `AutoWireViewModel` 附加属性绑定到 `BillOfMaterialPage.xaml`，如清单 8-7 所示。`AutoWireViewModel` 附加属性告诉 Prism 的 `ViewModelLocator` 对象创建与此视图对应的 ViewModel 实例，并将其设置到视图的 `DataContext` 属性中。`ViewModelLocator` 对象使用一个默认约定，即在 `ViewModels` 命名空间中查找名称以视图名称开头并以“ViewModel”结尾的类型。

### BillOfMaterialPageViewModel

`BillOfMaterialPageViewModel`（参见清单 8-8）派生自 `Microsoft.Practices.Prism.StoreApps` 库中的 `ViewModel` 类，以获得对 MVVM 的支持。在此 ViewModel 中，`NavigationService`、`EventAggregator` 和 `BOMService` 通过构造函数注入。此外，在构造函数中，我们添加代码来订阅 `EventAggregator` 事件。除此之外，ViewModel 公开了方法和命令来实现各种功能，例如显示组件和零件、向数据库添加新组件和零件，以及将零件与组件关联。

清单 8-8. BillOfMaterialPageViewModel 类

`using System;`
`using System.Collections.Generic;`
`using System.Collections.ObjectModel;`
`using System.Linq;`
`using System.Text;`
`using System.Threading.Tasks;`
`using System.Windows.Input;`
`using BOM.BOMWcfServices;`
`using BOM.Services;`
`using Microsoft.Practices.Prism.StoreApps;`
`using Microsoft.Practices.Prism.StoreApps.Interfaces;`
`using Microsoft.Practices.Prism.PubSubEvents;`
`using BOM.Models;`
`namespace BOM.ViewModels`
`{`
    `public class BillOfMaterialPageViewModel : ViewModel`
    `{`
        `private readonly INavigationService _navigationService;`
        `private readonly IBOMService _bomservice;`
                `private IEventAggregator _eventAggregator;`
        `private string _headerLabel;`
        `private bool _isAddComponentPopupOpened;`
        `private bool _isAddPartPopupOpened;`
        `private bool _isShowBOMPopupOpened;`
        `private int _selectedComponentID;`
        `private Part _selectedPart;`
        `private string _componentName;`
        `private string _partName;`
        `private int _stockCount = 0;`
        `private int _bomQuantity = 0;`
        `private ObservableCollection<ComponentViewModel> _components;`
        `private ReadOnlyCollection<Part> _parts;`
        `public ICommand OpenComponentCommand { get; private set; }`
        `public ICommand OpenPartCommand { get; private set; }`
        `public ICommand AddComponentCommand { get; private set; }`
        `public ICommand AddPartCommand { get; private set; }`
        `public ICommand AddBOMCommand { get; private set; }`
        `public BillOfMaterialPageViewModel(INavigationService navigationService`
                `,IEventAggregator eventAggregator`
                `, IBOMService bomservice)`
        `{`
            `_navigationService = navigationService;`
            `_eventAggregator = eventAggregator;`
            `_bomservice = bomservice;`
            `OpenComponentCommand = new DelegateCommand(OpenComponentFlyout);`
            `OpenPartCommand = new DelegateCommand(OpenPartFlyout);`
            `AddComponentCommand = new DelegateCommand(AddComponentAsync);`
            `AddPartCommand = new DelegateCommand(AddPartAsync);`
            `AddBOMCommand = new DelegateCommand(AddBOMAsync);`
            `if (eventAggregator != null)`
            `{`
                `eventAggregator.GetEvent<ComponentSaveEvent>().Subscribe(RefreshComponentListAsync);`
                `eventAggregator.GetEvent<PartSaveEvent>().Subscribe(RefreshPartListAsync);`
                `eventAggregator.GetEvent<AddBOMEvent>().Subscribe(OpenBOMFlyout);`
            `}`
        `}`
        `//显示弹出窗口的方法`
        `private void OpenComponentFlyout()`
        `{`
            `ComponentName = string.Empty;`
            `IsAddComponentPopupOpened = true;`
        `}`
        `private void OpenPartFlyout()`
        `{`
            `PartName = string.Empty;`
            `StockCount = 0;`
            `IsAddPartPopupOpened = true;`
        `}`
        `public async void OpenBOMFlyout(object componentID)`
        `{`
            `_selectedComponentID=(int) componentID;`
            `IsShowBOMPopupOpened = true;`
        `}`
                `//绑定到弹出窗口 IsOpen 属性的属性`
        `public bool IsAddComponentPopupOpened`
        `{`
            `get { return _isAddComponentPopupOpened; }`
            `set { SetProperty(ref _isAddComponentPopupOpened, value); }`
        `}`
        `public bool IsAddPartPopupOpened`
        `{`
            `get { return _isAddPartPopupOpened; }`
            `set { SetProperty(ref _isAddPartPopupOpened, value); }`
        `}`
        `public bool IsShowBOMPopupOpened`
        `{`
            `get { return _isShowBOMPopupOpened; }`
            `set { SetProperty(ref _isShowBOMPopupOpened, value); }`
        `}`
                `//应用标题`
        `public string HeaderLabel`
        `{`
            `get { return _headerLabel; }`
            `private set { SetProperty(ref _headerLabel, value); }`
        `}`
                `//绑定到弹出窗口控件以捕获用户输入的属性`
        `public string ComponentName`
        `{`
            `get { return _componentName; }`
            `set { SetProperty(ref _componentName, value); }`
        `}`
        `public string PartName`
        `{`
            `get { return _partName; }`
            `set { SetProperty(ref _partName, value); }`
        `}`
        `public int StockCount`
        `{`
            `get { return _stockCount; }`
            `set { SetProperty(ref _stockCount, value); }`
        `}`
        `public int BOMQuantity`
        `{`
            `get { return _bomQuantity; }`
            `set { SetProperty(ref _bomQuantity, value); }`
        `}`
        `public int SelectedComponentID`
        `{`
            `get { return _selectedComponentID; }`
            `set { SetProperty(ref _selectedComponentID, value); }`
        `}`
        `public Part SelectedPart`
        `{`
            `get { return _selectedPart; }`
            `set { SetProperty(ref _selectedPart, value); }`
        `}`
                `//绑定到 ListViews 的属性`
        `public ObservableCollection<ComponentViewModel> Components`
        `{`
            `get { return _components; }`
            `private set { SetProperty(ref _components, value); }`
        `}`
        `public ReadOnlyCollection<Part> Parts`
        `{`
            `get { return _parts; }`
            `private set { SetProperty(ref _parts, value); }`
        `}`
                `//在 View 加载时触发`
        `public override async void OnNavigatedTo(object navigationParameter,`
                              `Windows.UI.Xaml.Navigation.NavigationMode navigationMode,`
                              `System.Collections.Generic.Dictionary<string, object> viewModelState)`
        `{`
            `HeaderLabel = "我的 BOM";`
            `GetComponentsAsync();`
            `GetPartsAsync();`
        `}`
        `private async void GetComponentsAsync()`
        `{`
            `var components = await _bomservice.GetComponentsAsync();`
            `var vmComponents = new ObservableCollection<ComponentViewModel>();`
            `foreach (Component item in new ObservableCollection<Component>(components.ToList()))`
            `{`
                `ComponentViewModel cvm = new ComponentViewModel(_eventAggregator);`
                `cvm.ComponentID = item.ComponentID;`
                `cvm.ComponentName = item.ComponentName;`
                `cvm.BOMComponents = item.BOMComponents;`
                `vmComponents.Add(cvm);`
            `}`
            `Components = vmComponents;`
        `}`
        `private async void GetPartsAsync()`
        `{`
            `var items = await _bomservice.GetAllPartsAsync();`
            `Parts = new ReadOnlyCollection<Part>(items.ToList());`
        `}`
        `private async void AddComponentAsync()`
        `{`
            `_bomservice.AddComponentAsync(new Component { ComponentName = _componentName });`
            `IsAddComponentPopupOpened = false;`
        `}`
        `private async void AddPartAsync()`
        `{`
            `_bomservice.AddPartAsync(new Part { PartName = _partName, StockCount = _stockCount });`
            `IsAddPartPopupOpened = false;`
        `}`
        `private async void AddBOMAsync()`
        `{`
            `_bomservice.AddBOMAsync(new BillOfMaterial { ComponentID = _selectedComponentID`
                        `, PartID = _selectedPart.PartID`
                        `, Quantity = _bomQuantity });`
            `IsShowBOMPopupOpened = false;`
        `}`
        `public async void RefreshComponentListAsync(object notUsed)`
        `{`
            `GetComponentsAsync();`
        `}`
        `public async void RefreshPartListAsync(object notUsed)`
        `{`
            `GetPartsAsync();`
        `}`
    `}`
`}`

### BillOfMaterialPageViewModel 命令

在 `BillOfMaterialPageViewModel` 中，我们添加了将绑定到 `BillOfMaterialPage.xaml` 中 UI 元素的命令。这些命令将与调用时执行的方法相关联。

### BillOfMaterialPageViewModel 属性

我们向 `BillOfMaterialPageViewModel` 添加了各种属性，这些属性负责保存组件、零件、要添加到 BOM 的选定组件和零件，以及设置 UI 中弹出窗口的打开状态的属性。清单 8-7 列出了 `BillOfMaterialPageViewModel` 中的所有属性，每个属性上方都有注释，详细说明了该属性的用途。

### BillOfMaterialPageViewModel 事件

如前所述，此 ViewModel 订阅了三个事件（参见清单 8-9）。

*   ComponentSaveEvent：触发时，此事件调用 `RefreshComponentListAsync` 方法，该方法又调用 `GetComponentsAsync` 来刷新组件列表。
*   PartSaveEvent：添加新零件时调用此事件。此事件调用 `RefreshPartListAsync` 方法，该方法又调用 `GetPartsAsync` 方法来刷新零件列表。
*   AddBOMEvent：此事件从 ComponentViewModel 触发，收到后由 `OpenBOMFlyout` 方法处理，该方法将 `IsShowBOMPopupOpened` 属性设置为 true，以显示用于为组件选择零件的弹出窗口。

清单 8-9. BillOfMaterialPageViewModel 事件

`using Microsoft.Practices.Prism.PubSubEvents;`
`using System;`
`using System.Collections.Generic;`
`using System.Linq;`
`using System.Text;`
`using System.Threading.Tasks;`
`namespace BOM.Models`
`{`
    `public class ComponentSaveEvent : PubSubEvent<object>`
    `{`
    `}`
    `public class PartSaveEvent : PubSubEvent<object>`
    `{`
    `}`
    `public class AddBOMEvent : PubSubEvent<object>`
    `{`
    `}`
`}`

### BillOfMaterialPageViewModel 方法

我们已经讨论了 `BillOfMaterialPageViewModel` 的属性、事件和命令，剩下的就是方法了。让我们看看 ViewModel 中的一些重要方法。

*   GetComponentsAsync：此方法调用 BOMService 中的 `GetComponentsAsync` 方法，以从数据库中检索所有组件。使用此方法，它基于 ComponentViewModel（参见清单 8-8）构建一个 `ObservableCollection`，并将该集合分配给 `Components` 属性。
*   GetPartsAsync：此方法调用 BOMService 中的 `GetAllPartsAsync` 方法，以从数据库中检索所有零件，并将其分配给 `Parts` 属性。
*   AddComponentAsync：此方法构建一个组件对象，并将其作为参数传递给 BOMService 的 `AddComponentAsync` 方法，以向数据库表添加一个组件。此方法还将 `IsAddComponentPopupOpened` 属性设置为 false，以隐藏用于添加组件的弹出窗口。
*   AddPartAsync：此方法创建一个 `Part` 对象，并将其作为参数传递给 BOMService 的 `AddPartAsync` 方法，以向 Part 表添加一行。此方法还将 `IsAddPartPopupOpenedproperty` 设置为 false，以隐藏用于添加零件的弹出控件。
*   AddBOMAsync：与 `AddComponentAsync` 和 `AddBOMAsync` 类似，此方法创建一个 BOM 对象，并将其作为参数传递给 BOMService 的 `AddBOMAsync` 方法，以向 BOM 表添加一行。为了隐藏弹出窗口，此方法将 `IsShowBOMPopupOpened` 属性设置为 false。

除了这些方法之外，我们还重写了 ViewModel 的 `OnNavigatedTo` 方法。此方法将在 View 加载时触发，在此方法中，我们设置应用的标题，然后调用 `GetComponentsAsync` 和 `GetPartsAsync` 方法。如前所述，这些方法在被调用时会设置 `Components`、`Parts` 属性，这些属性又会绑定到 View 中的 ListView 控件，以显示组件和零件信息，如图 8-1 所示。

### ComponentViewModel

此 ViewModel 也派生自 `ViewModel` 类。它具有三个属性：`ComponentID`、`ComponentName` 和 `BOMComponents`。它还有一个 `DelegateCommand AddPartsCommand`，如清单 8-10 所示。

清单 8-10. ComponentViewModel 类

`using System;`
`using System.Collections.Generic;`
`using System.Collections.ObjectModel;`
`using System.Linq;`
`using System.Text;`
`using System.Threading.Tasks;`
`using System.Windows.Input;`
`namespace BOM.ViewModels`
`{`
    `public class ComponentViewModel : ViewModel`
    `{`
        `private int _componentID;`
        `private string _ComponentName;`
        `private ObservableCollection<BillOfMaterial> _bOMComponents;`
        `public ICommand AddPartsCommand { get; private set; }`
        `private IEventAggregator _eventAggregator;`
        `public ComponentViewModel(IEventAggregator eventAggregator)`
        `{`
            `_eventAggregator = eventAggregator;`
            `AddPartsCommand = new DelegateCommand(RaiseAddBOM);`
        `}`
        `public int ComponentID`
        `{`
            `get { return _componentID; }`
            `set { SetProperty(ref _componentID, value); }`
        `}`
         `public string ComponentName`
        `{`
            `get { return _ComponentName; }`
            `set { SetProperty(ref _ComponentName, value); }`
        `}`
         `public ObservableCollection<BillOfMaterial> BOMComponents`
        `{`
            `get { return _bOMComponents; }`
            `set { SetProperty(ref _bOMComponents, value); }`
        `}`
        `private void RaiseAddBOM()`
        `{`
            `_eventAggregator.GetEvent<AddBOMEvent>().Publish(ComponentID);`
        `}`
    `}`
`}`

当绑定到 `BillOfMaterialPage.xaml` 中的 ListBox 时，此命令发布一个 AddBOM 事件，该事件在 `BillOfMaterialPageViewModel` 中被订阅，后者将 `IsShowBOMPopupOpened` 标志设置为 true，该标志绑定到弹出控件的 `IsOpen` 属性。设置此属性会打开弹出控件，以显示要作为 BOM 添加到组件的零件列表，如图 8-7 所示。

![A978-1-4302-4993-1_8_Fig7_HTML.jpg](img/A978-1-4302-4993-1_8_Fig7_HTML.jpg)

图 8-7. 要选择添加到 BOM 的零件列表

## 结论

在本章中，我们学习了如何使用 WCF 服务构建服务层，从而使用 SQL Server 作为数据库，从 Windows 8 应用存储和检索数据。WCF 服务被广泛使用，并且使得公开和消费 WCF 服务更加容易。此外，在本章中，我们还学习了使用 Prism，因为它有助于轻松设计和构建丰富、灵活且易于维护的 Windows 8 应用。

在下一章中，我们将学习使用 SQL Azure 作为数据存储选项，以 Windows Azure 移动服务作为服务层，通过构建一个受 Instagram 启发的 Windows 8 应用。

# 9. Windows Azure 移动服务

摘要

在最后两章中，我们看到了两种不同的从 SQL Server 消费数据的方法，一种使用 ASP.NET Web API，另一种使用 WCF。在本章中，我们将学习使用 Windows Azure 移动服务来在 Windows 8 应用中利用数据。Windows Azure 移动服务允许我们快速将任何移动客户端（如 Windows 8、Windows Phone、iOS、Android 或 HTML5 应用）连接到托管在 Windows Azure 上的基于云的后端。

在最后两章中，我们看到了两种不同的从 SQL Server 消费数据的方法，一种使用 ASP.NET Web API，另一种使用 WCF。在本章中，我们将学习使用 Windows Azure 移动服务来在 Windows 8 应用中利用数据。Windows Azure 移动服务允许我们快速将任何移动客户端（如 Windows 8、Windows Phone、iOS、Android 或 HTML5 应用）连接到托管在 Windows Azure 上的基于云的后端。

本章首先帮助我们使用 Windows Azure 移动服务设置开始使用 Windows Azure 移动服务。我们将学习集成 Live SDK 进行用户身份验证，并将数据存储在 Windows Azure 存储中。我们将通过开发一个名为 Instashots 的受 Instagram 启发的应用来学习这些步骤，该应用允许用户使用 Aviary SDK 以类似于 Instagram 的方式编辑照片并添加滤镜，并将数据存储在 Windows Azure 存储中。

## Windows Azure 移动服务简介

Windows Azure 移动服务是 Windows Azure 的新增功能。其背后的想法是允许开发人员为多个移动平台构建可扩展的服务。Windows Azure 移动服务目前通过适用于 Windows 8、Windows Phone、iOS、Android 和 HTML5 应用的客户端库提供支持。此服务通过启用一些常见场景（如存储数据、身份验证、应用通知、监控和日志记录）来提供快速创建后端服务所需的基础设施。

![A978-1-4302-4993-1_9_Fig1_HTML.jpg](img/A978-1-4302-4993-1_9_Fig1_HTML.jpg)

图 9-1. Windows Azure 移动服务仪表板显示 API 调用计数、CPU 使用率和数据输出

*   数据：使用 Windows Azure，我们能够将数据作为表存储在 Windows Azure SQL 数据库中。Windows Azure 移动服务的最佳功能之一是能够使用动态模式自动为以前从未接收过的字段插入新列。
*   身份验证：Windows Azure 移动服务内置支持各种第三方身份提供程序，如 Microsoft 帐户、Facebook 登录、Twitter 登录和 Google 登录。
*   通知：Windows Azure 移动服务支持推送通知，并且可以与 iOS、Android、Windows 8 和 Windows Phone 的通知服务集成，以传递推送通知。
*   监控和日志记录：Windows Azure 移动服务提供了一个仪表板，显示使用时间线、使用概况和日志记录信息（参见图 9-1）。

注意 与 Windows Azure 移动服务类似，Amazon 也提供了一种名为 Amazon Web Services (AWS) 的基于云的解决方案，用于在云中存储结构化信息。AWS 有一个 .NET SDK，支持 Windows 8 和 Windows Phone 8 应用开发。您可以在 [`http://aws.amazon.com/sdkfornet/`](http://aws.amazon.com/sdkfornet/) 下载该 SDK。

## 创建 Instashots 应用

Instashots 应用是一个受 Instagram 启发的在线照片共享服务，允许其用户为照片添加滤镜并在线发布。通过构建此服务，我们将学习如何执行以下操作。

*   创建和管理 Windows Azure 移动服务。
*   在 Windows Azure SQL 数据库中存储数据。
*   在 Windows Azure 存储中存储图像。
*   集成 Live SDK 并使用它来验证用户身份。
*   集成 Aviary SDK 进行照片编辑。

### 在管理门户中创建 Windows Azure 移动服务

要允许在我们的应用中使用 Windows Azure 移动服务，我们需要注册 Windows Azure 服务。Microsoft 为希望事先试用的人提供了试用版。注册后，登录到 Windows Azure 管理门户（[`http://manage.windowsazure.com`](http://manage.windowsazure.com/)），然后单击页面左下角的 +新建按钮，创建一个名为 Instashots 的新移动服务，如图 9-2 所示。

![A978-1-4302-4993-1_9_Fig2_HTML.jpg](img/A978-1-4302-4993-1_9_Fig2_HTML.jpg)

图 9-2. 为 Instashots 应用创建后端服务

在“创建移动服务”页面（如图 9-3 所示）上，键入 Instashots 作为子域名。我们的 Windows Azure 移动服务的 URL 将是 [`http://instashots.azure-mobile.net/`](http://instashots.azure-mobile.net/)。

![A978-1-4302-4993-1_9_Fig3_HTML.jpg](img/A978-1-4302-4993-1_9_Fig3_HTML.jpg)

图 9-3. 为 Instashots 应用创建移动服务

创建移动服务后，向导将带我们进入“指定数据库设置”页面，如图 9-4 所示。在这里，我们创建一个新数据库并将其命名为 `instashot_db`。图 9-5 显示了可供应用使用的 Instashots 移动服务。

![A978-1-4302-4993-1_9_Fig5_HTML.jpg](img/A978-1-4302-4993-1_9_Fig5_HTML.jpg)

图 9-5. Instashots 移动服务已准备好供 Windows 8 应用使用

![A978-1-4302-4993-1_9_Fig4_HTML.jpg](img/A978-1-4302-4993-1_9_Fig4_HTML.jpg)

图 9-4. 为 Instashots 移动服务设置数据库

### 创建移动服务表

移动服务就位后，我们在与移动服务一起创建的 SQL 数据库实例 `instashot_db` 中添加新表。Instashots 应用的主要功能是允许用户使用 Microsoft 帐户登录应用、上传照片、为照片添加评论以及关注用户。为此，我们创建四个移动服务表。

*   User：存储用户信息。
*   Pictures：存储上传到 Windows Azure 存储的图片的 URI。
*   Comments：存储图片的评论。
*   Follow：存储被关注者和关注者的信息。

要创建表，请转到移动服务 Instashots 的起始页，方法是单击图 9-5 中所示的向右箭头。导航到 DATA 选项卡以创建新表。为此，请单击“创建 +”按钮（参见图 9-6）。

![A978-1-4302-4993-1_9_Fig6_HTML.jpg](img/A978-1-4302-4993-1_9_Fig6_HTML.jpg)

图 9-6. 在 Windows Azure 管理门户中创建新表界面

Pictures 表至关重要，因为它将照片数据存储到移动服务。当 Instashots 应用尝试执行任何 CURD 操作（如插入、更新、删除或读取）时，我们可以指定用户需要什么权限来执行此操作。在我们的例子中，我们将只允许经过身份验证的用户执行插入、更新和删除操作，但每个人都可以读取数据（参见图 9-7）。现在该表已被锁定，未经适当授权，任何人都无法插入、更新或删除。与 Pictures 表类似，我们还创建了用于存储用户数据、评论和关注者信息的表。创建完成后，DATA 选项卡将如图 9-6 所示。

![A978-1-4302-4993-1_9_Fig7_HTML.jpg](img/A978-1-4302-4993-1_9_Fig7_HTML.jpg)

图 9-7. 创建用于存储照片数据的新存储表 Pictures

### 创建 Windows Azure 存储

尽管照片的信息（如标题和上传日期）存储在 Picture 表中，但图像文件将存储在 Windows Azure 存储中。为此，我们需要创建一个 Windows Azure 存储（参见图 9-8），并在该存储中创建一个容器，用于存储我们从 Instashots 应用上传的图片。

![A978-1-4302-4993-1_9_Fig8_HTML.jpg](img/A978-1-4302-4993-1_9_Fig8_HTML.jpg)

图 9-8. 创建了名为 Instashots 的新 Windows Azure 存储帐户

接下来，我们在存储帐户中创建一个容器。此容器为存储在 Windows Azure 存储服务中的 blob 提供逻辑分组。当我们向 Instshots 应用上传照片时，我们应该指定容器的名称，如图 9-9 所示。

![A978-1-4302-4993-1_9_Fig9_HTML.jpg](img/A978-1-4302-4993-1_9_Fig9_HTML.jpg)

图 9-9. 在存储帐户中创建容器以存储图像

### 设置开发环境

移动服务起始屏幕会生成一个可以下载的 Windows 8 应用。此应用已预先配置为访问 Instashots 后端，并且可以立即运行。可以选择下载 WinJS (HTML5/JavaScript) 或 C# (.NET/XAML)。我们将在此处选择 C#，并从 NuGet 包中包含以下引用。

*   MVVM Light
*   Windows Azure 移动服务
*   Windows Azure 存储

我们还添加了对 Live SDK 和 Aviary 照片编辑 SDK 的引用，如图 9-10 所示。Aviary 照片编辑 SDK 为我们提供了一个直观的照片编辑工具，从快速修复和单触式自动增强到风格化效果、裁剪、红眼消除以及为照片添加滤镜、相框和贴纸。

注意 适用于 Windows 8 的 Aviary SDK 可以从 [`http://www.aviary.com/w8`](http://www.aviary.com/w8) 下载。目前，此 SDK 仅与 C++/XAML 和 C#/XAML 兼容。

![A978-1-4302-4993-1_9_Fig10_HTML.jpg](img/A978-1-4302-4993-1_9_Fig10_HTML.jpg)

图 9-10. Instashots Windows 8 应用项目结构

深入查看解决方案资源管理器，我们会注意到两个文件 `App.xaml` 和 `MainPage.xaml`，以及一些已经添加到 `App.xaml` 中的存根代码，如清单 9-1 所示。这有助于应用的 `Client` 组件与移动服务通信。

清单 9-1. 一个更简单的密钥 URL，将映射到 Instashots 移动服务，帮助应用与移动服务通信

`// 此 MobileServiceClient 已配置为与移动服务的 URL 和应用程序密钥通信`
        `// 您已准备好开始使用您的移动服务！`
        `public static MobileServiceClient MobileService = new MobileServiceClient(`
            `"` [`https://instashots.azure-mobile.net/`](https://instashots.azure-mobile.net/) `",`
            `"TVqTZaDDCuvOKGPMmKwrJhdAFCTECy75"`
        `);`

我们创建四个类：`User`、`Comment`、`Picture` 和 `Follow`（参见清单 9-2），它们模拟我们使用管理控制台在 Windows Azure 表存储中创建的实体。我们向所有这些类添加 `DataTable` 属性，以指定此类代表移动服务表。

清单 9-2. 模拟 Windows Azure 表存储实体的表类

`using Microsoft.WindowsAzure.MobileServices;`
`using System;`
`using System.Runtime.Serialization;`
`[DataTable(Name = "User")]`
`public class User`
`{`
    `public int Id { get; set; }`
    `[DataMember(Name = "username")]`
    `public string UserName { get; set; }`
    `[DataMember(Name = "userid")]`
    `public string UserID { get; set; }`
    `[DataMember(Name = "lastaccessed")]`
    `public DateTime? LastAccessed { get; set; }`
`}`
  `[DataTable(Name = "Pictures")]`
    `public class Picture`
    `{`
        `public int Id { get; set; }`
        `[DataMember(Name = "name")]`
        `public string Name { get; set; }`
        `[DataMember(Name = "title")]`
        `public string Title { get; set; }`
        `[DataMember(Name = "userid")]`
        `public string UserId { get; set; }`
        `[DataMember(Name = "imageurl")]`
        `public string Imageurl { get; set; }`
        `[DataMember(Name = "sasQueryString")]`
        `public string sasQueryString { get; set; }`
        `[DataMember(Name = "likes")]`
        `public int Likes { get; set; }`
         `[IgnoreDataMember]`
         `public List<Comment> Comments { get; set; }`
    `}`
 `[DataTable(Name = "Comments")]`
    `public class Comment`
    `{`
        `public int Id { get; set; }`
        `[DataMember(Name = "text")]`
        `public string CommentText { get; set; }`
        `[DataMember(Name = "userid")]`
        `public int UserId { get; set; }`
        `[DataMember(Name = "pictureid")]`
        `public int PictureId { get; set; }`
        `[DataMember(Name = "createdDate")]`
        `public DateTime? CreatedDate { get; set; }`
        `[IgnoreDataMember]`
        `public User CommentedBy { get; set; }`
    `}`
  `[DataTable(Name = "Follow")]`
    `public class Follow`
    `{`
        `public int Id { get; set; }`
        `[DataMember(Name = "followeruserid")]`
        `public int FollowerUserId { get; set; }`
        `[DataMember(Name = "followinguserid")]`
        `public int FollowingUserId { get; set; }`
        `[DataMember(Name = "lastUpdated")]`
        `public DateTime? LastUpdatedDate { get; set; }`
    `}`

## 设计 Instashots 用户界面

Instashots 应用是一个单页面 UI (`MainPage.xaml`)，如清单 9-3 所示，它分为四个部分：标题部分，包含应用名称和一个注销按钮。动态消息部分位于左侧，将显示登录用户以及登录用户正在关注的所有用户发布的照片。下一部分位于动态消息部分上方，显示从动态消息列表中选择的照片。从此部分，用户可以链接图片、查看评论以及为图片添加评论。在右侧，我们可以显示 Instashots 用户中正在关注和关注该用户的用户，但考虑到本章的篇幅，我们不讨论此实现。鼓励读者将其作为进一步的练习进行探索。

清单 9-3. 在 XAML 中定义的 MainPage.xaml 视图

`<Grid Background="White">`
`<Grid Margin="50,50,10,10">`
`<Grid.ColumnDefinitions>`
`<ColumnDefinition Width="653*" />`
`<ColumnDefinition Width="427*" />`
`<ColumnDefinition Width="226*"/>`
`</Grid.ColumnDefinitions>`
`<Grid.RowDefinitions>`
`<RowDefinition Height="Auto" />`
`<RowDefinition Height="*" />`
`</Grid.RowDefinitions>`
`<!--标题部分-->`
`<Grid Grid.Row="0"`
`Grid.ColumnSpan="2"`
`Margin="0,0,0,20">`
`<StackPanel>`
`<TextBlock>`
                `<Run Text="Instashots"/>`
        `</TextBlock>`
`</StackPanel>`
`</Grid>`
`<StackPanel Grid.Row="1">`
`<StackPanel>`
`<local:QuickStartTask`
        `Number="1"`
        `Title="照片动态"`
        `Description="您和您的关注者发布的照片" />`
        `<!--所选照片部分-->`
        `<StackPanel`
                `Margin="10,20,0,20"`
                `Visibility="{Binding ShowSelectedPhoto}">`
        `<StackPanel`
                `Margin="2,0,0,0"`
                `Orientation="Horizontal">`
                `<TextBlock`
                        `Text="{Binding SelectedTitle}"/>`
                `<TextBlock`
                        `Text="{Binding SelectedLikeCount}"`
                        `VerticalAlignment="Center"`
                        `Foreground="{StaticResource`
                                `SliderTrackDecreasePressedBackgroundThemeBrush}"`
                        `/>`
                `<Button`
                        `Command="{Binding LikeCommand, Mode=OneWay}"`
                        `Content="喜欢"`
                        `/>`
        `</StackPanel>`
        `<Border>`
                `<Image`
                        `Source="{Binding SelectedPicture,`
                                `Converter={StaticResource UrlToBitmapImageConverter}}"`
                        `Stretch="UniformToFill"/>`
        `</Border>`
        `<StackPanel`
                `Margin="22,10,0,0"`
                `Orientation="Vertical">`
                `<StackPanel Orientation="Horizontal">`
                        `<TextBlock/>`
                        `<Button`
                                `Command="{Binding ShowCommentCommand, Mode=OneWay}"`
                                `Content="添加评论"/>`
                `</StackPanel>`
                `<!--加载所选图片评论的 ListView-->`
                `<ListView`
                        `ItemsSource="{Binding PictureComments}"`
                        `SelectionMode="None"`
                        `IsSwipeEnabled="false"`
                        `IsItemClickEnabled="True"`
                        `ItemTemplate="{StaticResource CommentTemplate}" />`
        `</StackPanel>`
`</StackPanel>`
`<!--动态列表-->`
`<StackPanel`
        `Orientation="Horizontal"`
        `Margin="10,0,0,0">`
        `<ListView`
                `ItemsSource="{Binding MyPictures}"`
                `SelectedItem="{Binding SelectedItem, Mode=TwoWay}"`
                `IsSwipeEnabled="false"`
                `IsItemClickEnabled="True"`
                `ItemTemplate="{StaticResource 80PxTemplate}"`
                `SelectionMode="Single">`
                `<ListView.ItemsPanel>`
                        `<ItemsPanelTemplate>`
                                `<WrapGrid Orientation="Horizontal" />`
                        `</ItemsPanelTemplate>`
                `</ListView.ItemsPanel>`
        `</ListView>`
`</StackPanel>`
`</StackPanel>`
`</StackPanel>`
`<Grid Grid.Row="1" Grid.Column="1" Grid.ColumnSpan="2">`
`<Grid.RowDefinitions>`
`<RowDefinition Height="Auto" />`
`<RowDefinition />`
`</Grid.RowDefinitions>`
`<!-- 要关注的用户列表-->`
`<StackPanel>`
`<local:QuickStartTask`
        `Number="2"`
        `Title="Instashots 用户"`
        `Description="从列表中关注或取消关注用户" />`
`</StackPanel>`
`<ListView`
`x:Name="ListItems"`
`Margin="62,10,0,0" Grid.Row="1">`
`<ListView.ItemTemplate>`
        `<DataTemplate>`
                `<StackPanel Orientation="Horizontal">`
                        `<CheckBox`
                                `x:Name="CheckBoxComplete"`
                                `IsChecked="{Binding Complete, Mode=TwoWay}"`
                                `Content="{Binding Text}" Margin="10,5"`
                                `VerticalAlignment="Center"/>`
                `</StackPanel>`
        `</DataTemplate>`
`</ListView.ItemTemplate>`
`</ListView>`
`</Grid>`
`<StackPanel Margin="0,0,0,20" Grid.Column="2">`
`<TextBlock`
`x:Name="txtWelcome"/>`
`<Button Margin="72,0,0,0"`
`x:Name="btnSignOut"`
`Command="{Binding SignoutCommand}"`
`Content="注销"/>`
`</StackPanel>`
`</Grid>`

### MainViewModel

我们添加一个 ViewModel 类 `MainViewModel`。MVVM Light 的 `ViewModelBase` 类用作此 ViewModel 的基类，此 ViewModel 公开了方法和命令来实现各种功能，例如针对 Microsoft 帐户验证用户身份、将照片上传到 Windows Azure 存储服务，以及从 Windows Azure 移动服务获取照片和用户详细信息。

### MainViewModel 命令

在 `MainViewModel`（参见清单 9-4）中，我们添加了将绑定到 `MainPage.xaml` 中用户界面元素的命令。这些命令将与调用时执行的方法相关联。

清单 9-4. 将用户界面与逻辑绑定的命令

`public RelayCommand SignoutCommand { get; private set; }`
`public RelayCommand EditPhotoCommand { get; private set; }`
`public RelayCommand UploadPhotoCommand { get; private set; }`
`public RelayCommand AddCommentCommand { get; private set; }`
`public RelayCommand ShowCommentCommand { get; private set; }`
`public RelayCommand LikeCommand { get; private set; }`
 `public MainViewModel()`
        `{`
            `if (!IsInDesignMode)`
            `{`
               `this.SignoutCommand = new RelayCommand(this.SignOutAction, CanSignOut);`
               `this.UploadPhotoCommand = new RelayCommand(this.UploadAction, CanUpload);`
               `this.EditPhotoCommand = new RelayCommand(this.EditPhotoAction , CanEditPhoto);`
               `this.AddCommentCommand = new RelayCommand(this.AddCommentAction);`
               `this.ShowCommentCommand = new RelayCommand(this.ShowCommentAction);`
               `this.LikeCommand = new RelayCommand(this.LikeAction);`
               `Authenticate();`
            `}`
        `}`

### MainViewModel 属性

我们将向 `MainViewModel` 添加各种属性，这些属性负责保存照片动态、更改控件的可见状态以及编辑照片详细信息。清单 9-5 显示了 `MainViewModel` 中的所有属性，每个属性上方都有注释，详细说明了该属性的用途。

清单 9-5. 保存信息的 MainViewModel 属性

`//用户欢迎文本`
`public string WelcomeTitle`
`{`
    `get`
    `{`
        `return welcomeTitle;`
    `}`
    `set`
    `{`
        `welcomeTitle = value;`
        `RaisePropertyChanged("WelcomeTitle");`
    `}`
`}string welcomeTitle;`
`//上传照片标题`
`public string PhotoTitle`
`{`
    `get`
    `{`
        `return photoTitle;`
    `}`
    `set`
    `{`
        `photoTitle = value;`
        `RaisePropertyChanged("PhotoTitle");`
    `}`
`}string photoTitle;`
`//照片喜欢计数`
`public string SelectedLikeCount`
`{`
    `get`
    `{`
        `return selectedLikeCount;`
    `}`
    `set`
    `{`
        `selectedLikeCount = value;`
        `RaisePropertyChanged("SelectedLikeCount");`
    `}`
`}string selectedLikeCount;`
`//显示弹出 UI 以输入标题并上传`
`public bool ShowUploadPopup`
`{`
    `get`
    `{`
        `return showUploadPopup;`
    `}`
    `set`
    `{`
        `showUploadPopup = value;`
        `RaisePropertyChanged("ShowUploadPopup");`
    `}`
`}bool showUploadPopup;`
`//显示弹出 UI 以添加评论`
`public bool ShowCommentPopup`
`{`
    `get`
    `{`
        `return showCommentPopup;`
    `}`
    `set`
    `{`
        `showCommentPopup = value;`
        `RaisePropertyChanged("ShowCommentPopup");`
    `}`
`}bool showCommentPopup;`
`//从动态消息中选择的照片`
`public Picture SelectedItem`
`{`
    `get`
    `{`
        `return selectedItem;`
    `}`
    `set`
    `{`
        `selectedItem = value;`
        `SelectedTitle = selectedItem.Title;`
        `SelectedPhoto = SelectedItem.Imageurl ;`
        `ShowSelectedPhoto = Visibility.Visible;`
        `SelectedLikeCount = string.Format("{0} {1}"`
            `, SelectedItem.Likes, SelectedItem.Likes > 1 ? "Likes" : "Like");`
        `RaisePropertyChanged("SelectedItem");`
        `LoadComment();`
    `}`
`}Picture selectedItem;`
`//设置所选照片部分的可见性`
`public Visibility ShowSelectedPhoto`
`{`
    `get`
    `{`
        `return showSelectedPhoto;`
    `}`
    `set`
    `{`
        `showSelectedPhoto = value;`
        `RaisePropertyChanged("ShowSelectedPhoto");`
    `}`
`}Visibility showSelectedPhoto = Visibility.Collapsed;`
`//从动态消息中选择的照片标题`
`public string SelectedTitle`
`{`
    `get`
    `{`
        `return selectedTitle;`
    `}`
    `set`
    `{`
        `selectedTitle = value;`
        `RaisePropertyChanged("SelectedTitle");`
    `}`
`}string selectedTitle;`
`//要添加到所选照片的评论`
`public string CommentText`
`{`
    `get`
    `{`
        `return commentText;`
    `}`
    `set`
    `{`
        `commentText = value;`
        `RaisePropertyChanged("CommentText");`
    `}`
`}string commentText;`
`//从动态消息中选择的照片的 Azure 存储 URL`
`public string SelectedPhoto`
`{`
    `get`
    `{`
        `return selectedPhoto;`
    `}`
    `set`
    `{`
        `selectedPhoto = value;`
        `RaisePropertyChanged("SelectedPhoto");`
    `}`
`}string selectedPhoto;`
`//从 Aviary UI 编辑的照片的 WritableBitmap`
`public WriteableBitmap EditedImage`
`{`
    `get`
    `{`
        `return editedImage;`
    `}`
    `set`
    `{`
        `editedImage = value;`
        `RaisePropertyChanged("EditedImage");`
    `}`
`}WriteableBitmap editedImage;`

### 使用 Live SDK 进行身份验证

Windows Azure 移动服务具有内置功能，可以使用各种身份提供程序（如 Microsoft 帐户、Facebook、Twitter 和 Google）对用户进行身份验证和授权。

要将 Instashots 配置为使用 Microsoft 帐户进行身份验证，我们必须更新 Windows Azure 管理门户中移动服务的 IDENTITY 选项卡上的设置。在此选项卡上，我们可以配置 Microsoft 帐户、Facebook、Twitter 和 Google；不过，对于 Instashots 应用，我们只配置 Microsoft 帐户。导航到 Live 门户（[`http://manage.dev.live.com`](http://manage.dev.live.com/)）并注册应用程序，如图 9-11 所示。获取客户端 ID 和客户端密钥，并在 Microsoft 帐户设置中更新它们，如图 9-12 所示。最后，在 Live Connect 中设置重定向域，这本质上是我们的 Windows Azure 移动服务 URL：[`https://instashots.azure-mobile.net/`](https://instashots.azure-mobile.net/)。

![A978-1-4302-4993-1_9_Fig12_HTML.jpg](img/A978-1-4302-4993-1_9_Fig12_HTML.jpg)

图 9-12. 设置 Microsoft 帐户进行身份验证

![A978-1-4302-4993-1_9_Fig11_HTML.jpg](img/A978-1-4302-4993-1_9_Fig11_HTML.jpg)

图 9-11. Live 开发人员门户，用于注册应用程序以支持 Microsoft 帐户

目前，移动服务 API 仅提供关于登录用户的基本信息，如用户名，但我们希望获取更多信息，如登录用户的名字，以便在用户登录应用时提供个性化的问候。为了实现这一点，我们不使用移动服务 API 来验证用户身份，而是使用 Live SDK API 进行身份验证，然后将令牌分配给移动服务用户对象，如清单 9-6 所示。我们将所有这些逻辑放在一个异步方法 `Authenticate` 中。此方法位于 `MainViewModel` 内部，将在用户启动应用时被调用。此方法验证用户身份，一旦通过身份验证，它将检查该用户是否为现有用户。如果是，则获取该用户的 User 对象；否则，创建一个新的 User 对象并将信息保存到移动服务存储表中。

清单 9-6. 使用 Live SDK 验证用户身份

`LiveAuthClient liveIdClient = new LiveAuthClient("` [`https://instashots.azure-mobile.net/`](https://instashots.azure-mobile.net/) `");`
`private LiveConnectSession session;`
`private async System.Threading.Tasks.Task Authenticate()`
`{`
    `while (session == null)`
    `{`
        `// 强制注销，以便更容易地使用多个 Microsoft 帐户进行测试`
        `if (liveIdClient.CanLogout)`
            `liveIdClient.Logout();`
        `LiveLoginResult result = await liveIdClient.LoginAsync(new[] { "wl.basic" });`
        `if (result.Status == LiveConnectSessionStatus.Connected)`
        `{`
            `session = result.Session;`
            `LiveConnectClient client = new LiveConnectClient(result.Session);`
            `LiveOperationResult meResult = await client.GetAsync("me");`
            `//将由 LiveConnectClient 生成的令牌分配给 MobileServiceUser`
            `MobileServiceUser loginResult = await App.MobileService.LoginAsync(result.Session.AuthenticationToken);`
            `var results = await userTable.ToListAsync();`
            `if (results.Count == 0)`
            `{`
                `var user = new User { LastAccessed = DateTime.Now, UserName = meResult.Result["first_name"].ToString() };`
            `}`
            `else`
            `{`
                `CurrentUser = results.First();`
            `}`
            `WelcomeTitle = string.Format("欢迎您，{0}！", meResult.Result["first_name"]);`
            `//获取登录用户上传的照片。`
            `var getPictures = await GetMyPhotos();`
            `foreach (var p in getPictures)`
            `{`
                `myPictures.Add(p);`
            `}`
            `RaisePropertyChanged("MyPictures");`
        `}`
        `else`
        `{`
            `session = null;`
            `var dialog = new MessageDialog("您必须登录。", "需要登录");`
            `dialog.Commands.Add(new UICommand("确定"));`
            `await dialog.ShowAsync();`
        `}`
    `}`
`}`

Windows Azure 移动服务使我们能够定义在服务器上运行的自定义业务逻辑。此逻辑作为 JavaScript 函数提供，该函数注册到给定表上的插入、读取、更新或删除操作。在我们的例子中，在向 User 表插入一行之前，我们从插入脚本的 `User` 参数中获取经过身份验证的用户 ID，并将其设置为 User 表的 `userid` 列，如图 9-13 所示。

![A978-1-4302-4993-1_9_Fig13_HTML.jpg](img/A978-1-4302-4993-1_9_Fig13_HTML.jpg)

图 9-13. 获取 UserID 并更新表的插入脚本

### 检索照片动态

用户通过身份验证后，`Authenticate` 方法将调用 `GetMyPhotos`（参见清单 9-7）方法来获取图片，并将它们填充到 `MyPictures` 集合中。此集合绑定到 ListView，如前文清单 9-3 所示。

清单 9-7. 从 Pictures 表检索照片动态

`private async Task<List<Picture>> GetMyPhotos()`
`{`
    `return await pictureTable.ToListAsync();`
`}`

### 将照片上传到 Windows Azure 存储

如前所述，Instashots 应用允许登录用户为照片添加滤镜，并将其上传到 Windows Azure 存储，并使用照片标题和 Windows Azure 存储 URI 更新 Photo 表。要上传照片，用户将单击应用栏上的“上传”按钮，这会调用 `EditPhotoAction` 命令，该命令调用 `EditPhotoAction` 方法。此方法调用 `FileOpenPicker` 类，让用户选择要编辑的照片。选择后，照片将通过调用 `LaunchAviarySDK` 方法发送到 Aviary 照片编辑器，如清单 9-8 所示，以便为照片添加滤镜，如图 9-14 所示。用户编辑完照片后，`PhotoEditCompleted` 方法由 AviaryEditor 调用。在 `PhotoEditCompleted` 方法中，我们将编辑后的照片分配给 `EditedImage` 属性，并显示一个弹出窗口（参见图 9-15），以便为照片添加标题，并提供一个通过单击弹出窗口中的“上传”按钮进行上传的选项。

清单 9-8. 使用 Aviary SDK 编辑照片

`public async void EditPhotoAction()`
`{`
    `editedImage = null;`
    `PhotoTitle = null;`
    `FileOpenPicker openPicker = new FileOpenPicker();`
    `openPicker.ViewMode = PickerViewMode.Thumbnail;`
    `openPicker.SuggestedStartLocation = PickerLocationId.PicturesLibrary;`
    `openPicker.FileTypeFilter.Add(".jpg");`
    `openPicker.FileTypeFilter.Add(".jpeg");`
    `openPicker.FileTypeFilter.Add(".png");`
    `StorageFile file = await openPicker.PickSingleFileAsync();`
    `if (file != null)`
    `{`
        `selectedFileName = file.Name;`
        `m_aviaryPhotoStream = await file.OpenReadAsync();`
        `await LaunchAviarySDK();`
    `}`
`}`
`private async System.Threading.Tasks.Task LaunchAviarySDK()`
`{`
    `if (m_aviaryPhotoStream == null)`
    `{`
        `return;`
    `}`
    `//使用图片文件中的 IRandomAccessStream 加载编辑器`
    `AviaryEditorTask.SetAviaryEditorAccentColor(Windows.UI.Colors.LightGray, true);`
    `AviaryEditorTask task = await AviaryEditorTask.FromRandomAccessStream(m_aviaryPhotoStream, true);`
    `task.Completed += PhotoEditCompleted;`
    `task.Show();`
`}`
`private void PhotoEditCompleted(object sender, AviaryTaskCompletedEventArgs e)`
`{`
    `//检查 Result，以确定编辑是否成功完成，然后再访问编辑后的照片`
    `if (e.Result == AviaryTaskResult.Completed)`
    `{`
        `EditedImage = e.EditedPhoto.Image;`
        `ShowUploadPopup = true;`
    `}`
`}`

![A978-1-4302-4993-1_9_Fig15_HTML.jpg](img/A978-1-4302-4993-1_9_Fig15_HTML.jpg)

图 9-15. 上传前为照片添加标题

![A978-1-4302-4993-1_9_Fig14_HTML.jpg](img/A978-1-4302-4993-1_9_Fig14_HTML.jpg)

图 9-14. 使用 Aviary 编辑器编辑的照片

当用户单击“上传”按钮时，会调用 `UploadCommand`（参见清单 9-9）。这会调用 `UploadAction` 方法。我们做的第一件事是将照片临时保存到本地存储位置。接下来，我们将照片信息插入到 Pictures 表中，并将照片上传到 Windows Azure 存储。为此，我们创建 `Picture` 对象并将其插入到表中。

清单 9-9. 将照片上传到 Windows Azure 存储

`public async void UploadAction()`
`{`
    `string fileName = string.Format("{0}_{1}"`
            `, Guid.NewGuid()`
            `, selectedFileName);`
    `var picture = new Picture { Name = fileName`
        `, Title= PhotoTitle };`
    `await App.MobileService.GetTable<Picture>().InsertAsync(picture);`
    `string container = "instashots";`
    `string imageUrl = string.Format("` `http://{0}.blob.core.windows.net/{1}/{2}` `"`
        `, "splcricket"`
        `, container`
        `, fileName);`
    `StorageCredentials cred = new StorageCredentials(picture.sasQueryString);`
    `var imageUri = new Uri(picture.Imageurl);`
    `// 根据返回项目中的信息实例化一个 Blob 存储容器。`
    `CloudBlobContainer cloudcontainer = new CloudBlobContainer(`
    `new Uri(string.Format("` `https://{0}/{1}` `"`
        `, imageUri.Host`
        `, container))`
        `, cred);`
    `CloudBlockBlob blobFromSASCredential =`
    `cloudcontainer.GetBlockBlobReference(fileName);`
        `//将文件保存到本地文件夹。`
    `await EditedImage.SaveToFile(`
                    `ApplicationData.Current.LocalFolder,`
                    `fileName,`
                    `CreationCollisionOption.GenerateUniqueName);`
    `var localFolder = Windows.Storage.ApplicationData.Current.LocalFolder;`
    `var savedFile = await localFolder.GetFileAsync(fileName);`
    `using (var fileStream = await savedFile.OpenStreamForReadAsync())`
    `{`
        `await blobFromSASCredential.UploadFromStreamAsync(fileStream.AsInputStream());`
    `}`
    `MyPictures.Add(picture);`
`}`

要将照片上传到 Windows Azure 存储，我们需要生成带有共享访问签名 (SAS) 的上传 URI。SAS 是一个安全的 URI，我们可以使用它在不提供存储凭据的情况下将文件上传到 Windows Azure 存储