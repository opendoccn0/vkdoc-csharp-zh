# 第 7 章

![image](img/frontdot.jpg)

## SportsStore：一个真实的应用程序

在前面的章节中，我构建了快速而简单的 MVC 应用程序。我描述了 MVC 模式、基本的 `C#` 特性以及优秀的 MVC 开发人员所需的工具类型。现在是将所有内容整合在一起，构建一个简单但真实的电子商务应用程序的时候了。

我的应用程序名为 `SportsStore`，它将遵循各地在线商店的经典方法。我将创建一个在线产品目录，客户可以按类别和页面进行浏览；一个购物车，用户可以在其中添加和删除产品；以及一个结账页面，客户可以在其中输入他们的送货详细信息。我还将创建一个管理区域，其中包含用于管理目录的创建、读取、更新和删除（CRUD）功能；并且我会保护它，以便只有登录的管理员才能进行更改。

在本章及后续章节中，我的目标是通过创建一个尽可能真实的示例，让你了解真正的 MVC 框架开发是什么样的。当然，我想专注于 MVC 框架，因此我简化了与外部系统（如数据库）的集成，并完全省略了其他系统（如支付处理）。

你可能会觉得随着我构建所需的基础设施层，进度有点慢。当然，使用 `Web Forms`，只需拖放直接绑定到数据库的控件，你*可以*更快地构建初始功能。但是，在 MVC 应用程序中的初始投资会带来回报，从而产生可维护、可扩展、结构良好的代码，并具有出色的单元测试支持。

### 关于 MVC 单元测试的重要性

我在 MVC 中强调了单元测试的易用性，并坚信单元测试是开发过程中的重要组成部分。在本书的这一部分，你将看到这一点贯穿始终，因为我包含了与关键 MVC 功能相关的单元测试细节和技术。

我知道这并非普遍认同的观点。如果你不想进行单元测试，我完全理解。为此，当我需要纯粹讨论测试相关内容时，我会将其放在像这样的侧边栏中。如果你对单元测试不感兴趣，可以直接跳过这些部分，`SportsStore` 应用程序仍然可以正常运行。你不需要进行任何类型的单元测试就能获得 `ASP.NET MVC` 的技术优势，尽管测试支持是采用 `MVC` 框架的关键原因之一。

我在 `SportsStore` 应用程序中使用的大多数 `MVC` 功能在本书后面都有专门的章节介绍。为了避免重复，我在这里只提供足够理解示例应用程序的信息，并引导你查阅其他章节以获取深入内容。

我将逐步说明构建应用程序所需的每个步骤，以便你了解 `MVC` 功能如何组合在一起。在创建视图时，你应特别注意。如果不仔细遵循示例，可能会得到一些奇怪的结果。

## 开始

如果你打算在阅读本书这一部分时在自己的计算机上编写 `SportsStore` 应用程序代码，则需要安装 `Visual Studio`。你也可以从本书附带的代码存档中下载 `SportsStore` 项目（可从 [Apress.com](http://Apress.com) 获取）。当然，你不必跟着操作。我已经尽量使截图和代码清单易于理解，以防你在火车上、咖啡馆等地方阅读本书。

### 创建 Visual Studio 解决方案和项目

我将创建一个包含三个项目的 `Visual Studio` 解决方案。一个项目将包含领域模型，一个是 `MVC` 应用程序，第三个将包含单元测试。首先，我使用空白解决方案模板创建了一个名为 `SportsStore` 的新 `Visual Studio` 解决方案，你可以在新建项目对话框的“其他项目类型/Visual Studio 解决方案”部分找到该模板，如图 7-1 所示。单击“确定”按钮创建解决方案。

![9781430265290_Fig07-01.jpg](img/9781430265290_Fig07-01.jpg)

图 7-1 创建新的 Visual Studio 解决方案

一个 `Visual Studio` 解决方案是一个或多个项目的容器。我的示例应用程序需要三个项目，如表 7-1 所述。你可以通过右键单击解决方案资源管理器中的解决方案条目，然后从弹出菜单中选择“添加”![image](img/arrow.jpg)“新建项目”来添加项目。

表 7-1 三个 SportsStore 项目

| 项目名称 | Visual Studio 项目模板 | 用途 |
| --- | --- | --- |
| `SportsStore.Domain` | 类库 | 保存领域实体和逻辑；通过使用 `Entity Framework` 创建的存储库进行持久化设置。 |
| `SportsStore.WebUI` | `ASP.NET MVC` Web 应用程序（在提示选择项目模板时选择“空”并勾选 `MVC` 选项） | 保存控制器和视图；作为 `SportsStore` 应用程序的 UI。 |
| `SportsStore.UnitTests` | 单元测试项目 | 保存其他两个项目的单元测试 |

对于 `ASP.NET MVC` Web 应用程序模板，我总是使用“空”选项。其他选项会向项目添加初始设置，包括 `JavaScript` 库、`CSS` 样式表和配置安全性和路由等应用程序功能的 `C#` 类。这些本身并没有什么问题——而且微软最近“认可”包含在新项目中的一些开源库非常出色——但你可以手动设置所有内容和配置，并在此过程中了解更多关于 `MVC` 框架的工作原理。

创建完三个项目后，解决方案资源管理器应如图 7-2 所示。我已删除了 `Visual Studio` 添加到 `SportsStore.Domain` 项目中的 `Class1.cs` 文件。我不会使用它。

![9781430265290_Fig07-02.jpg](img/9781430265290_Fig07-02.jpg)

图 7-2 解决方案资源管理器窗口中显示的项目

为了更方便调试，右键单击 `SportsStore.WebUI` 项目，然后从弹出菜单中选择“设为启动项目”（你会看到名称变为粗体）。这意味着当你从“调试”菜单中选择“开始调试”或“不调试直接启动”时，将启动此项目。

如果在启动调试器时正在编辑单个视图文件，`Visual Studio` 会尝试导航到这些文件。因此，右键单击解决方案资源管理器中的 `SportsStore.WebUI` 项目，然后从弹出菜单中选择“属性”。单击“Web”打开与 Web 相关的属性，然后选择“特定页面”选项。无需在“特定页面”文本字段中输入任何值。仅选择此选项就足以阻止 `Visual Studio` 尝试猜测你想要查看的 `URL`，并确保在启动调试器时浏览器请求应用程序的根 `URL`。

### 安装工具包

在本章中，我将使用 `Ninject` 和 `Moq`。在 `Visual Studio` 中选择“工具”![image](img/arrow.jpg)“库包管理器”![image](img/arrow.jpg)“包管理器控制台”打开 `NuGet` 命令行，然后输入以下命令：

```
Install-Package Ninject -version 3.0.1.10 -projectname SportsStore.WebUI
Install-Package Ninject.Web.Common -version 3.0.0.7 -projectname SportsStore.WebUI
Install-Package Ninject.MVC3 -Version 3.0.0.6 -projectname SportsStore.WebUI
Install-Package Ninject -version 3.0.1.10 -projectname SportsStore.UnitTests
Install-Package Ninject.Web.Common -version 3.0.0.7 -projectname SportsStore.UnitTests
Install-Package Ninject.MVC3 -Version 3.0.0.6 -projectname SportsStore.UnitTests
Install-Package Moq -version 4.1.1309.1617 -projectname SportsStore.WebUI
Install-Package Moq -version 4.1.1309.1617 -projectname SportsStore.UnitTests
Install-Package Microsoft.Aspnet.Mvc -version 5.0.0 -projectname SportsStore.Domain
Install-Package Microsoft.Aspnet.Mvc -version 5.0.0 -projectname SportsStore.UnitTests
```

需要输入许多 `NuGet` 命令，因为我正在有选择地指定 `NuGet` 将哪些包安装到哪些项目中，并且与前面的章节一样，我指定了要下载和安装的特定版本包。

### 添加项目之间的引用

我需要设置项目之间以及项目与某些`Microsoft`程序集之间的依赖关系。右键单击解决方案资源管理器窗口中的每个项目，选择“添加引用”，然后从“程序集”![image](img/arrow.jpg)“框架”、“程序集”![image](img/arrow.jpg)“扩展”或“解决方案”部分添加表 7-2 中所示的引用。

表 7-2 必需的项目依赖关系

| 项目名称 | 解决方案依赖关系 | 程序集引用 |
| --- | --- | --- |
| `SportsStore.Domain` | 无 | `System.ComponentModel.DataAnnotations` |
| `SportsStore.WebUI` | `SportsStore.Domain` | 无 |
| `SportsStore.UnitTests` | `SportsStore.Domain` `SportsStore.WebUI` | `System.Web` `Microsoft.CSharp` |

![image](img/sq.jpg) **注意** 请花时间正确设置这些关系。如果没有正确的库和项目引用，在尝试构建项目时就会遇到麻烦。

## 设置 DI 容器

在第 6 章中，我向你展示了如何使用 Ninject 创建一个自定义依赖解析器，MVC 框架将使用它在整个应用程序中实例化对象。我将重复这一过程，首先在`SportsStore.WebUI`项目中添加一个`Infrastructure`文件夹，并在其中添加一个名为`NinjectDependencyResolver.cs`的类文件。你可以在清单 7-1 中看到这个新文件的内容。

***清单 7-1***. `NinjectDependencyResolver.cs` 文件的内容

```
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using Ninject;

namespace SportsStore.WebUI.Infrastructure {

    public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

        public NinjectDependencyResolver(IKernel kernelParam) {
            kernel = kernelParam;
            AddBindings();
        }

        public object GetService(Type serviceType) {
            return kernel.TryGet(serviceType);
        }

        public IEnumerable<object> GetServices(Type serviceType) {
            return kernel.GetAll(serviceType);
        }

        private void AddBindings() {
            // put bindings here
        }
    }
}
```

你可能还记得第 6 章的内容，下一步是在`App_Start/NinjectWebCommon.cs`文件中创建一个`NinjectDependencyResolver`类与 MVC 依赖注入支持之间的桥梁，该文件由其中一个 Ninject NuGet 包添加到项目中，如清单 7-2 所示。

***清单 7-2***. 在 `NinjectWebCommon.cs` 文件中集成 Ninject

```
...
private static void RegisterServices(IKernel kernel) {
    System.Web.Mvc.DependencyResolver.SetResolver(new
        SportsStore.WebUI.Infrastructure.NinjectDependencyResolver(kernel));
}
...
```

## 运行应用程序

如果从“调试”菜单中选择“开始调试”，你将看到一个错误页面，如图 7-3 所示。这是因为你请求了一个与不存在的控制器关联的 URL。

![9781430265290_Fig07-03.jpg](img/9781430265290_Fig07-03.jpg)

图 7-3. 错误页面

## 启动领域模型

所有 MVC 框架项目都从领域模型开始，因为 MVC 框架应用程序中的一切都围绕它展开。由于这是一个电子商务应用程序，我最需要的领域实体是产品。在`SportsStore.Domain`项目中创建一个名为`Entities`的新文件夹，然后在该文件夹中创建一个新的 C# 类文件`Product.cs`。你可以在图 7-4 中看到其结构。

![9781430265290_Fig07-04.jpg](img/9781430265290_Fig07-04.jpg)

图 7-4. 创建 `Product` 类

你已经熟悉了`Product`类的定义，因为我将使用你在前几章中看到的那个。编辑`Product.cs`类文件，使其与清单 7-3 匹配。

***清单 7-3***. `Product.cs` 文件的内容

```
namespace SportsStore.Domain.Entities {

    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

我遵循在单独的 Visual Studio 项目中定义领域模型的技术，这意味着该类必须标记为`public`。你不需要遵循这个约定，但我发现这有助于将模型与控制器分离，这在大型复杂项目中非常有用。

### 创建抽象仓库

我需要某种从数据库中获取`Product`实体的方法。正如我在第 3 章中解释的，模型包含了用于从持久化数据存储中存储和检索数据的持久化逻辑，但即使在模型内部，我也想保持数据模型实体与存储和检索逻辑之间的一定程度的分离，我通过使用*仓库模式*来实现这一点。我现在不担心如何实现数据持久化，但*会*开始为其定义接口的过程。

在`SportsStore.Domain`项目中创建一个名为`Abstract`的新顶级文件夹，并在该文件夹中创建一个名为`IProductsRepository.cs`的新接口文件，其内容如清单 7-4 所示。你可以通过右键单击`Abstract`文件夹，选择“添加”![image](img/arrow.jpg)“新建项”，然后选择“接口”模板来添加新接口。

***清单 7-4***. `IProductRepository.cs` 文件的内容

```
using System.Collections.Generic;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {

        IEnumerable<Product> Products { get; }
    }
}
```

此接口使用`IEnumerable<T>`允许调用者获取`Product`对象的序列，而不说明数据如何或在哪里存储或检索。依赖于`IProductRepository`接口的类可以获取`Product`对象，而无需知道它们来自何处或实现类将如何传递它们。这就是仓库模式的本质。我将在整个开发过程中重新审视`IProductRepository`接口以添加功能。

### 创建模拟仓库

既然我已经定义了一个抽象接口，我可以实现持久化机制并将其连接到数据库，但我想先添加应用程序的其他部分。为此，我将创建一个`IProductRepository`接口的模拟实现，它将暂时替代，直到我回到数据存储的主题。

我在`SportsStore.WebUI`项目的`NinjectDependencyResolver`类的`AddBindings`方法中定义模拟实现并将其绑定到`IProductRepository`接口，如清单 7-5 所示。

***清单 7-5***. 在 `NinjectDependencyResolver.cs` 文件中添加模拟 `IProductRepository` 实现

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using Moq;
using Ninject;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Infrastructure
{
    public class NinjectDependencyResolver : IDependencyResolver
    {
        private IKernel kernel;

        public NinjectDependencyResolver(IKernel kernelParam)
        {
            kernel = kernelParam;
            AddBindings();
        }

        public object GetService(Type serviceType)
        {
            return kernel.TryGet(serviceType);
        }

        public IEnumerable<object> GetServices(Type serviceType)
        {
            return kernel.GetAll(serviceType);
        }

        private void AddBindings()
        {
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new List<Product>
            {
                new Product { Name = "Football", Price = 25 },
                new Product { Name = "Surf board", Price = 179 },
                new Product { Name = "Running shoes", Price = 95 }
            });

            kernel.Bind<IProductRepository>().ToConstant(mock.Object);
        }
    }
}
```