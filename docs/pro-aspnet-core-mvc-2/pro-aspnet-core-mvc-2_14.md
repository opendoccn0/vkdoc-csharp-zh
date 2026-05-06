# 排版后的内容

在第 7 章中，我使用了一个属性来存储通过接口实现的仓库类引用，这使我能够为单元测试创建模拟仓库。清单 18-10 展示了将此方法应用于本章示例应用程序中的控制器。

```
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
namespace DependencyInjection.Controllers {
public class HomeController : Controller {
public IRepository Repository { get; set; } = new MemoryRepository();
public ViewResult Index() => View(Repository.Products);
}
}
```
*清单 18-10. 在 Controllers 文件夹的 HomeController.cs 文件中使用仓库属性*

如果你想要进行单元测试，这种技术是完全可行的，因为它允许你通过在单元测试中调用操作方法之前设置`Repository`属性来隔离控制器类。

我在`DependencyInjection.Tests`项目中添加了一个名为`DITests.cs`的类文件，并用它来定义清单 18-11 中所示的单元测试，该测试在操作控制器之前使用`Repository`属性设置了一个假仓库。

```
using DependencyInjection.Controllers;
using DependencyInjection.Models;
using Microsoft.AspNetCore.Mvc;
using Moq;
using Xunit;
namespace Tests {
public class DITests {
[Fact]
public void ControllerTest() {
// Arrange
var data = new[] { new Product { Name = "Test", Price = 100 } };
var mock = new Mock<IRepository>();
mock.SetupGet(m => m.Products).Returns(data);
HomeController controller = new HomeController {
Repository = mock.Object
};
// Act
ViewResult result = controller.Index();
// Assert
Assert.Equal(data, result.ViewData.Model);
}
}
}
```
*清单 18-11. 在单元测试项目的 DITests.cs 文件中测试控制器*

`Repository`属性允许我隔离控制器并提供测试数据，我可以在操作方法创建的`ViewResult`中检查这些数据。这仅为紧密耦合的组件问题提供了部分解决方案，因为当应用程序运行时，你无法设置`Repository`属性。正如我在第 17 章中解释的，MVC 负责实例化控制器来处理请求，并且它不知道附加到`Repository`属性上的特殊重要性。这种技术产生的效果是，控制器和仓库在单元测试时是松散耦合的，但在应用程序运行时是紧密耦合的，如图 18-4 所示。

![A338050_7_En_18_Fig4_HTML.jpg](img/A338050_7_En_18_Fig4_HTML.jpg)

*图 18-4. 添加仓库属性的效果*

## 使用类型代理

下一个逻辑步骤是将关于使用哪个仓库接口实现的决定从控制器类中移出，并将其放在应用程序的其他地方。为了演示这是如何工作的，我在示例应用程序中添加了一个`Infrastructure`文件夹，并在其中添加了一个名为`TypeBroker.cs`的类文件，其内容如清单 18-12 所示。

```
using DependencyInjection.Models;
using System;
namespace DependencyInjection.Infrastructure {
public static class TypeBroker {
private static Type repoType = typeof(MemoryRepository);
private static IRepository testRepo;
public static IRepository Repository =>
testRepo ?? Activator.CreateInstance(repoType) as IRepository;
public static void SetRepositoryType<T>() where T : IRepository =>
repoType = typeof(T);
public static void SetTestObject(IRepository repo) {
testRepo = repo;
}
}
}
```
*清单 18-12. Infrastructure 文件夹中 TypeBroker.cs 文件的内容*

`TypeBroker`类定义了一个`Repository`属性，该属性返回实现`IRepository`接口的新对象。`Repository`属性使用的实现类由`repoType`字段的值决定，该字段默认为`MemoryRepository`，但可以通过调用`SetRepositoryType<T>()`方法来更改。

为了支持单元测试，`SetTestObject`方法允许使用特定的对象。在清单 18-13 中，我更新了`Home`控制器，使其从代理获取仓库对象。

```
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;
namespace DependencyInjection.Controllers {
public class HomeController : Controller {
public IRepository Repository { get; } = TypeBroker.Repository;
public ViewResult Index() => View(Repository.Products);
}
}
```
*清单 18-13. 在 Controllers 文件夹的 HomeController.cs 文件中使用类型代理*

现在，示例应用程序中有一组更复杂的关系，如图 18-5 所示。需要注意的关键点是，控制器类和仓库类之间没有直接关系——一切都通过接口和代理进行中介。这意味着可以在不更改控制器的情况下更改仓库类。

![A338050_7_En_18_Fig5_HTML.jpg](img/A338050_7_En_18_Fig5_HTML.jpg)

*图 18-5. 添加类型代理的效果*

为了演示类型代理的使用，我在`Models`文件夹中添加了一个名为`AlternateRepository.cs`的类文件，并用它来定义`IRepository`接口的另一个实现，如清单 18-14 所示。

```
using System.Collections.Generic;
namespace DependencyInjection.Models {
public class AlternateRepository : IRepository {
private Dictionary<string, Product> products;
public AlternateRepository() {
products = new Dictionary<string, Product>();
new List<Product> {
new Product { Name = "Corner Flags", Price = 34.95M },
new Product { Name = "Stadium", Price = 79500M }
}.ForEach(p => AddProduct(p));
}
public IEnumerable<Product> Products => products.Values;
public Product this[string name] => products[name];
public void AddProduct(Product product) =>
products[product.Name] = product;
public void DeleteProduct(Product product) =>
products.Remove(product.Name);
}
}
```
*清单 18-14. Models 文件夹中 AlternateRepository.cs 文件的内容*

在真实的应用程序中，替代仓库可能以不同的格式存储数据，或使用不同类型的持久化。在此示例中，`AlternateRepository`类和`MemoryRepository`类之间的区别在于它们实例化时创建的模型数据。为了使用`AlternateRepository`类，我在`Startup`类的`ConfigureServices`方法中配置了类型代理，如清单 18-15 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
namespace DependencyInjection {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
TypeBroker.SetRepositoryType<AlternateRepository>();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```
*清单 18-15. 在 DependencyInjection 文件夹的 Startup.cs 文件中配置代理*

你可以通过启动应用程序来查看更改的效果，应用程序将显示新仓库类提供的数据，如图 18-6 所示。



![A338050_7_En_18_Fig6_HTML.jpg](img/A338050_7_En_18_Fig6_HTML.jpg)

**图 18-6.** 更改仓库类

类型中介允许将特定对象用作仓库，从而可以编写如清单 18-16 所示的单元测试。

```
using DependencyInjection.Controllers;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
using Microsoft.AspNetCore.Mvc;
using Moq;
using Xunit;
namespace Tests {
public class DITests {
[Fact]
public void ControllerTest() {
// Arrange
var data = new[] { new Product { Name = "Test", Price = 100 } };
var mock = new Mock();
mock.SetupGet(m => m.Products).Returns(data);
TypeBroker.SetTestObject(mock.Object);
HomeController controller = new HomeController();
// Act
ViewResult result = controller.Index();
// Assert
Assert.Equal(data, result.ViewData.Model);
}
}
}
```

**清单 18-16.** 在测试项目的 `DITests.cs` 文件中通过中介进行测试

## 介绍 ASP.NET 依赖注入

在上一节中，我逐步演示了如何将控制器类与其提供模型数据的仓库分离。现在，`HomeController` 类可以获取 `IRepository` 接口的实现，而无需了解具体使用了哪个类或如何实例化它。关于使用哪个 `IRepository` 类的信息包含在 `TypeBroker` 类中，任何其他需要访问仓库的控制器都可以使用该类，并且可以用于应用测试对象。

总体效果是应用程序更加灵活，但仍存在一些粗糙之处。最大的缺点是我必须为想要通过中介管理的每个新类型添加新的方法和属性。我可以重写 `TypeBroker` 类使其更通用，但这没有必要，因为 ASP.NET Core 提供了相同功能的更简洁版本，其封装方式更易于使用，且不需要任何特殊类。

## 准备依赖注入

术语**依赖注入**（DI）描述了一种创建松散耦合组件的替代方法，该方法已集成到 ASP.NET Core 平台中，并由 MVC 自动使用，这意味着控制器和其他组件无需了解它们所需类型的创建方式。清单 18-17 展示了如何为 DI 准备 `Home` 控制器。

```
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;
namespace DependencyInjection.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) => repository = repo;
public ViewResult Index() => View(repository.Products);
}
}
```

**清单 18-17.** 在 Controllers 文件夹的 `HomeController.cs` 文件中准备 DI

控制器将其依赖项声明为构造函数参数。这解释了该术语的第一部分：依赖注入中的依赖项是创建类的新实例所需的对象。在本例中，控制器类声明了对 `IRepository` 接口的依赖。

在 ASP.NET Core 中，一个名为**服务提供者**的组件负责将接口映射到用于满足依赖关系的实现类型。

当需要新控制器时，MVC 会请求服务提供者创建 `HomeController` 类的新实例。服务提供者检查 `HomeController` 构造函数以确定其依赖项，创建所需的服务对象，并将它们**注入**到 `HomeController` 构造函数中，以创建可用于处理请求的新控制器。这是依赖注入的核心过程，因此我将清晰地说明它。

1.  MVC 收到对 `Home` 控制器上某个操作方法的新请求。
2.  MVC 向 ASP.NET 服务提供者组件请求 `HomeController` 类的新实例。
3.  服务提供者检查 `HomeController` 构造函数，发现它依赖于 `IRepository` 接口。
4.  服务提供者查询其映射，找到被告知用于处理 `IRepository` 接口依赖关系的实现类。
5.  服务提供者创建实现类的新实例。
6.  服务提供者使用实现对象作为构造函数参数，创建一个新的 `HomeController` 对象。
7.  服务提供者将新创建的 `HomeController` 对象返回给 MVC，MVC 使用它来处理传入的 HTTP 请求。

总体效果与自定义类型中介类相同，但一个重要优势是依赖注入过程已集成到 MVC 中，这意味着每当创建控制器类时都会使用服务提供者组件。这使得控制器类可以声明依赖项，而无需了解它们将如何被解析。你只需编写将依赖项声明为构造函数参数的控制器类，然后让 MVC 和服务提供者组件处理其余部分。

> **注意：** 本章中的所有示例均使用 ASP.NET Core 自带的內建依赖注入系统。有一些第三方包可以作为內建功能的即插即用替代品，并提供增强功能和附加特性。流行的包包括 Autofac 和 StructureMap，不过在撰写本文时，需要额外的包才能将它们集成到 ASP.NET Core 中。你可以在 [`http://github.com/aspnet/DependencyInjection/blob/dev/README.md`](http://github.com/aspnet/DependencyInjection/blob/dev/README.md) 找到详细信息。

## 配置服务提供者

通过 `HomeController` 构造函数声明依赖项破坏了应用程序，运行项目即可看到。当 MVC 尝试创建 `HomeController` 类的实例来处理请求时，会遇到如图 18-7 所示的错误。

![A338050_7_En_18_Fig7_HTML.jpg](img/A338050_7_En_18_Fig7_HTML.jpg)

**图 18-7.** 运行示例项目

要解析依赖项，必须配置服务提供者，使其知道如何解析服务依赖项。目前，服务提供者没有该信息，因此在被要求创建 `HomeController` 对象时抛出了异常，因为它不知道如何解析对 `IRepository` 接口的依赖。

服务提供者的配置在 `Startup` 类中定义，以便在应用程序开始接收请求之前服务就已就位。在清单 18-18 中，我配置了服务提供者，使其知道如何处理对 `IRepository` 接口的依赖。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
namespace DependencyInjection {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddTransient();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

**清单 18-18.** 在 DependencyInjection 文件夹的 `Startup.cs` 文件中配置服务提供者



依赖注入是通过在`IServiceCollection`对象上调用的扩展方法来配置的，该对象由`ConfigureServices`方法接收。我在清单中使用的`AddTransient`扩展方法告诉服务提供者如何处理依赖关系（我将在本章后面更详细地描述）。映射使用类型参数表示，第一个类型是接口，第二个类型是实现类。

```
...
services.AddTransient<IRepository, MemoryRepository>();
...
```

此语句告诉服务提供者通过创建`MemoryRepository`对象来解析对`IRepository`接口的依赖关系。如果运行应用程序，您将看到`HomeController`构造函数声明的依赖关系被解析，并且控制器可以访问模型数据，如图 18-8 所示。

![A338050_7_En_18_Fig8_HTML.jpg](img/A338050_7_En_18_Fig8_HTML.jpg)

图 18-8. 配置依赖注入

## 对具有依赖关系的控制器进行单元测试

使用构造函数接收依赖关系使得对控制器进行单元测试变得容易。清单 18-19 显示了对清单 18-18 中控制器的单元测试。

```
using DependencyInjection.Controllers;
using DependencyInjection.Models;
using Microsoft.AspNetCore.Mvc;
using Moq;
using Xunit;
namespace Tests {
    public class DITests {
        [Fact]
        public void ControllerTest() {
            // Arrange
            var data = new[] { new Product { Name = "Test", Price = 100 } };
            var mock = new Mock<IRepository>();
            mock.SetupGet(m => m.Products).Returns(data);
            HomeController controller = new HomeController(mock.Object);
            // Act
            ViewResult result = controller.Index();
            // Assert
            Assert.Equal(data, result.ViewData.Model);
        }
    }
}
```

清单 18-19. 在单元测试项目的`DITests.cs`文件中测试控制器

控制器不知道也不关心传递给构造函数的对象是什么类型，只要它实现了正确的接口。这允许我使用假存储库，而无需依赖任何可能影响测试结果的外部类（例如类型代理）。

## 使用依赖链

当服务提供者需要解析依赖关系时，它会检查已配置要使用的类型，以查看该类型是否也有需要解析的依赖关系。结果是您可以创建一个依赖链，所有这些依赖关系都在运行时解析，并且都可以通过`Startup`类中的配置进行管理。为了演示依赖链，我向`Models`文件夹添加了一个名为`IModelStorage.cs`的类文件，并使用它来定义清单 18-20 中所示的接口。

```
using System.Collections.Generic;
namespace DependencyInjection.Models {
    public interface IModelStorage {
        IEnumerable<Product> Items { get; }
        Product this[string key] { get; set; }
        bool ContainsKey(string key);
        void RemoveItem(string key);
    }
}
```

清单 18-20. `Models`文件夹中`IModelStorage.cs`文件的内容

此接口定义了`Product`对象的简单存储机制的行为。为了实现此接口，我向`Models`文件夹添加了一个名为`DictionaryStorage.cs`的类文件，并使用它来定义清单 18-21 中所示的类。

```
using System.Collections.Generic;
namespace DependencyInjection.Models {
    public class DictionaryStorage : IModelStorage {
        private Dictionary<string, Product> items
            = new Dictionary<string, Product>();
        public Product this[string key] {
            get { return items[key]; }
            set { items[key] = value; }
        }
        public IEnumerable<Product> Items => items.Values;
        public bool ContainsKey(string key) => items.ContainsKey(key);
        public void RemoveItem(string key) => items.Remove(key);
    }
}
```

清单 18-21. `Models`文件夹中`DictionaryStorage.cs`文件的内容

`DictionaryStorage`类通过使用强类型字典来存储模型对象，从而实现了`IModelStorage`接口。此功能当前包含在`MemoryRepository`类中，在真实项目中使用接口分离它价值不大，但它提供了一个有用的示例，说明如何使用依赖注入而不会给示例应用程序增加太多额外的复杂性。

在清单 18-22 中，我更新了`MemoryRepository`类，使其声明对`IModelStorage`接口的依赖关系，但不知道将在运行时使用的实现类。

```
using System.Collections.Generic;
namespace DependencyInjection.Models {
    public class MemoryRepository : IRepository {
        private IModelStorage storage;
        public MemoryRepository(IModelStorage modelStore) {
            storage = modelStore;
            new List<Product> {
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M },
                new Product { Name = "Soccer ball", Price = 19.50M }
            }.ForEach(p => AddProduct(p));
        }
        public IEnumerable<Product> Products => storage.Items;
        public Product this[string name] => storage[name];
        public void AddProduct(Product product) =>
            storage[product.Name] = product;
        public void DeleteProduct(Product product) =>
            storage.RemoveItem(product.Name);
    }
}
```

清单 18-22. 在`Models`文件夹的`MemoryRepository.cs`文件中声明依赖关系

如果运行应用程序，您将看到服务提供者抛出异常，并显示以下消息：

```
InvalidOperationException: Unable to resolve service for type 'DependencyInjection.Models.IModelStorage' while attempting to activate 'DependencyInjection.Models.MemoryRepository'.
```

这表明服务提供者正在沿着依赖链工作。当被要求创建一个新的控制器时，它检查了`HomeController`构造函数，并发现对`IRepository`接口的依赖关系，它知道应该使用`MemoryRepository`对象来解析。然后，服务提供者检查了`MemoryRepository`构造函数，该构造函数对`IModelStorage`接口有依赖关系。配置没有指定如何解析`IModelStorage`依赖关系，这意味着无法创建`MemoryRepository`对象，而这反过来又意味着也无法创建`HomeController`对象。服务提供者无法向 MVC 提供处理请求所需的对象，因此抛出异常。

我需要的是一个类型映射，告诉服务提供者如何解析对`IModelStorage`的依赖关系，我已将其添加到清单 18-23 的应用程序配置中。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
namespace DependencyInjection {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IRepository, MemoryRepository>();
            services.AddTransient<IModelStorage, DictionaryStorage>();
            services.AddMvc();
        }
        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 18-23. 在`DependencyInjection`文件夹的`Startup.cs`文件中添加额外的类型映射



通过这一新增功能，服务提供者能够满足链中的两个依赖关系，并创建处理请求所需的对象集：一个 `DictionaryStorage` 对象被注入到 `MemoryRepository` 构造函数中，而该构造函数又被注入到 `HomeController` 构造函数中。依赖链并非仅仅是一种巧妙的技巧；它们允许通过组合那些易于隔离测试且能随项目成熟而轻松适应不断变化需求的组件，来实现复杂功能。

## 对具体类型使用依赖注入

依赖注入也可用于具体类型，这些类型不通过接口访问。虽然这无法提供使用接口所带来的松耦合优势，但它本身是一项有用的技术，因为它允许在应用程序中的任何位置访问对象，并将具体类型置于生命周期管理之下，我将在本章后面部分对此进行描述。

为了演示，我在 `Models` 文件夹中添加了一个名为 `ProductTotalizer.cs` 的类文件，并用它来定义清单 18-24 中所示的类。

```
using System.Linq;
namespace DependencyInjection.Models {
public class ProductTotalizer {
public ProductTotalizer(IRepository repo) => Repository = repo;
public IRepository Repository { get; set; }
public decimal Total => Repository.Products.Sum(p => p.Price);
}
}
清单 18-24.
Models 文件夹中 ProductTotalizer.cs 文件的内容
```

这个类并没有特别有用的功能，但它确实依赖于 `IRepository` 接口，这意味着使用依赖注入将根据适用于应用程序其余部分的配置来解决此依赖关系。在清单 18-25 中，我将 `ProductTotalizer` 类声明为 `HomeController` 类的一个依赖项。

```
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;
namespace DependencyInjection.Controllers {
public class HomeController : Controller {
private IRepository repository;
private ProductTotalizer totalizer;
public HomeController(IRepository repo, ProductTotalizer total) {
repository = repo;
totalizer = total;
}
public ViewResult Index() {
ViewBag.Total = totalizer.Total;
return View(repository.Products);
}
}
}
清单 18-25.
在 Controllers 文件夹中的 HomeController.cs 文件中添加依赖项
```

`Index` 操作添加了一个视图包属性，其中包含 `ProductTotalizer` 类生成的总计值，该值将显示在我在本章开头添加到 `Index.cshtml` 视图的视图包值表格中。最后一步是告诉服务提供者如何处理 `ProductTotalizer` 请求，如清单 18-26 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
namespace DependencyInjection {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddTransient();
services.AddTransient();
services.AddTransient();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
清单 18-26.
在 DependencyInjection 文件夹中的 Startup.cs 文件中配置服务提供者
```

在这种情况下，服务类型和实现类型之间没有映射关系，因此存在一个 `AddTransient` 扩展方法的重载，它接受一个类型参数，告诉服务提供者它应该实例化 `ProductTotalizer` 类来解决对此类型的依赖。

这种方法（与直接在控制器中实例化具体类相反）的优势在于，服务提供者将解析具体类声明的任何依赖项，并且您可以更改配置，以便使用更专门的子类来解决具体类的依赖项。具体类由服务提供者管理，并且也受我在下一章中描述的生命周期功能约束。如果运行应用程序，您将看到模型中 `Product` 对象的总价值被显示出来，如图 18-9 所示。

![A338050_7_En_18_Fig9_HTML.jpg](img/A338050_7_En_18_Fig9_HTML.jpg)

图 18-9.

对类使用依赖注入

## 理解服务生命周期

在上一节中，我使用了 `AddTransient` 扩展方法来告诉服务提供者它应如何处理对 `IRepository` 和 `IModelStorage` 接口的依赖。`AddTransient` 方法是定义类型映射的四种不同方式之一。表 18-3 描述了告诉服务提供者如何解析依赖项的扩展方法。表 18-3 中显示的方法都使用类型参数，但也有可用的扩展方法接受 `Type` 对象作为参数，这在您需要在运行时生成映射时可能很有用。

表 18-3.

服务提供者依赖注入扩展方法

| 名称 | 描述 |
| --- | --- |
| `AddTransient<service, implType>()` | 此方法告诉服务提供者为服务类型的每个依赖项创建一个新的实现类型实例。请参阅“使用瞬态生命周期”一节。 |
| `AddTransient<service>()` | 此方法用于注册单个类型，该类型将为每个依赖项实例化，如“对具体类型使用依赖注入”一节所述。 |
| `AddTransient<service>(factoryFunc)` | 此方法用于注册一个工厂函数，该函数将被调用来为服务类型的每个依赖项创建一个实现对象，如“使用工厂函数”一节所述。 |
| `AddScoped<service, implType>()` `AddScoped<service>()` `AddScoped<service>(factoryFunc)` | 这些方法告诉服务提供者重用实现类型的实例，以便与公共作用域（通常是一个 HTTP 请求）关联的组件发出的所有服务请求共享同一个对象。这些方法遵循与相应 `AddTransient` 方法相同的模式。请参阅“使用作用域生命周期”一节。 |
| `AddSingleton<service, implType>()` `AddSingleton<service>()` `AddSingleton<service>(factoryFunc)` | 这些方法告诉服务提供者为第一个服务请求创建一个新的实现类型实例，然后为每个后续服务请求重用该实例。请参阅“使用单例生命周期”一节。 |
| `AddSingleton<service>(instance)` | 此方法为服务提供者提供一个对象，该对象应用于处理所有服务请求。服务提供者不会创建任何新对象。 |

### 使用瞬态生命周期

开始使用依赖注入的最简单方法是使用 `AddTransient` 方法，该方法告诉服务提供者在需要解析依赖项时创建一个新的实现类型实例。这是 `Startup` 类中已经存在的配置，如下所示：



```csharp
...
public void ConfigureServices(IServiceCollection services) {
services.AddTransient();
services.AddTransient();
services.AddTransient();
services.AddMvc();
}
...
```

表 18-3 中描述的所有生命周期都存在权衡。瞬态生命周期每次解析依赖项时都会创建实现类的新实例，这会带来成本，但其优势在于无需担心管理并发访问或确保对象可以安全地重复用于多个请求。

为了演示瞬态生命周期，我在 `MemoryRepository` 类中重写了 `ToString` 方法，使其生成一个全局唯一标识符（GUID），如清单 18-27 所示。

```csharp
using System.Collections.Generic;
namespace DependencyInjection.Models {
public class MemoryRepository : IRepository {
private IModelStorage storage;
private string guid = System.Guid.NewGuid().ToString();
public MemoryRepository(IModelStorage modelStore) {
storage = modelStore;
new List {
new Product { Name = "Kayak", Price = 275M },
new Product { Name = "Lifejacket", Price = 48.95M },
new Product { Name = "Soccer ball", Price = 19.50M }
}.ForEach(p => AddProduct(p));
}
public IEnumerable Products => storage.Items;
public Product this[string name] => storage[name];
public void AddProduct(Product product) =>
storage[product.Name] = product;
public void DeleteProduct(Product product) =>
storage.RemoveItem(product.Name);
public override string ToString() {
return guid;
}
}
}
清单 18-27. 在 Models 文件夹的 MemoryRepository.cs 文件中重写 ToString 方法
```

GUID 将有助于识别 `MemoryRepository` 类的特定实例，并观察不同生命周期方法如何改变服务提供者的行为。在清单 18-28 中，我更新了 `Home` 控制器上的 `Index` 操作方法，使其向视图包中添加一个 `Controller` 属性，该属性设置为来自存储库的 GUID。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;
namespace DependencyInjection.Controllers {
public class HomeController : Controller {
private IRepository repository;
private ProductTotalizer totalizer;
public HomeController(IRepository repo, ProductTotalizer total) {
repository = repo;
totalizer = total;
}
public ViewResult Index() {
ViewBag.HomeController = repository.ToString();
ViewBag.Totalizer = totalizer.Repository.ToString();
return View(repository.Products);
}
}
}
清单 18-28. 在 Controllers 文件夹的 HomeController.cs 文件中使用视图包
```

`Index` 操作方法向视图包中添加了值，这些值包含通过构造函数直接接收的存储库对象以及通过 `ProductTotalizer` 类的构造函数接收的存储库对象的 GUID。运行应用程序即可看到这两个 GUID 是不同的。这是因为服务提供者已使用 `AddTransient` 方法进行了配置，这意味着它会创建一个新的 `MemoryRepository` 对象来解析 `HomeController` 的依赖项，并为 `ProductTotalizer` 创建另一个对象，如图 18-10 所示。

![A338050_7_En_18_Fig10_HTML.jpg](img/A338050_7_En_18_Fig10_HTML.jpg)

图 18-10. 瞬态生命周期的效果

每次重新加载网页时，新的 HTTP 请求都会导致 MVC 创建一个新的 `HomeController`，进而创建两个新的 `MemoryRepository` 对象，每个对象都有自己的 GUID。

**提示：** GUID 是唯一的——或者说几乎唯一，实际差异可以忽略不计——因此在您的机器上运行应用程序时，您会看到不同的值。

### 使用工厂函数

`AddTransient` 方法的一个版本接受一个工厂函数，该函数在每次存在对服务类型的依赖时被调用。这允许创建的对象有所变化，从而使不同的依赖项接收不同类型的实例或配置不同的实例。在清单 18-29 中，我使用工厂函数根据应用程序运行的主机环境来选择 `IRepository` 接口的不同实现。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
namespace DependencyInjection {
public class Startup {
private IHostingEnvironment env;
public Startup(IHostingEnvironment hostEnv) => env = hostEnv;
public void ConfigureServices(IServiceCollection services) {
services.AddTransient(provider => {
if (env.IsDevelopment()) {
var x = provider.GetService();
return x;
} else {
return new AlternateRepository();
}
});
services.AddTransient();
services.AddTransient();
services.AddTransient();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
清单 18-29. 在 DependencyInjection 文件夹的 Startup.cs 文件中使用工厂
```

在第 14 章中，我描述了 ASP.NET Core 如何向 `Startup` 类提供服务以帮助设置应用程序，其中包括用于确定主机环境的 `IHostingEnvironment` 接口的实现。您可以将这些服务作为参数传递给 `Configure` 方法，但不能传递给 `ConfigureServices` 方法，因此我为 `Startup` 类添加了一个构造函数，该构造函数确实提供了对 `IHostingEnvironment` 对象的访问，并将其分配给一个名为 `env` 的字段。

在 `ConfigureServices` 方法中，我使用 `AddTransient` 方法通过 lambda 表达式定义了一个工厂函数。该表达式接收一个 `System.IServiceProvider` 对象，该对象可用于创建已使用表 18-4 中所示方法向服务提供者注册的其他类型的实例。

**表 18-4.** IServiceProvider 方法及扩展方法

| 名称 | 描述 |
| --- | --- |
| `GetService<service>()` | 此方法使用服务提供者创建服务类型的新实例。如果请求的类型没有映射，则返回 `null`。 |
| `GetRequiredService<service>()` | 此方法使用服务提供者创建服务类型的新实例。如果请求的类型没有映射，则抛出异常。 |

在工厂函数内部，我使用 `IHostingEnvironment` 来确定应用程序是否在开发环境中运行，如果是，则使用 `GetService` 方法创建 `MemoryRepository` 类的实例，并将其从工厂函数返回，作为用于 `IRepository` 依赖项的对象。我使用 `GetService` 来创建对象，因为 `MemoryRepository` 自身依赖于 `IModelStorage` 接口，而使用服务提供者创建对象意味着检测和解析依赖项将自动管理——但这确实意味着我必须指定 `MemoryRepository` 对象应使用的生命周期，如下所示：

```csharp
...
services.AddTransient();
...
```

如果没有这条语句，服务提供者将无法获得创建和管理 `MemoryRepository` 对象所需的信息。



如果应用程序未在开发环境中运行，则工厂函数返回`AlternateRepository`类的新实例。此类可以直接使用`new`关键字创建，因为其构造函数中未声明任何依赖项。

### 使用作用域生命周期

此生命周期从实现类创建单个对象，用于解析与单个作用域关联的所有依赖项，这通常意味着单个 HTTP 请求。（您可以创建自己的作用域，但这在大多数应用程序中并不实用。）

由于默认作用域是 HTTP 请求，此生命周期允许单个对象由处理请求的所有组件共享，并且在编写自定义类（如路由）时最常用于共享通用上下文数据。作用域生命周期通过使用`AddScoped`扩展方法来配置服务提供程序创建，如清单 18-30 所示。

> **提示**
> 
> 如表 18-4 所述，`AddScoped`方法还有接受工厂函数并可用于注册具体类型的版本。这些方法的工作方式与上一节演示的`AddTransient`方法相同，但明显的区别在于它们创建的对象的生命周期不同。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
namespace DependencyInjection {
public class Startup {
private IHostingEnvironment env;
public Startup(IHostingEnvironment hostEnv) => env = hostEnv;
public void ConfigureServices(IServiceCollection services) {
services.AddScoped();
services.AddTransient();
services.AddTransient();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```
*清单 18-30. 在 DependencyInjection 文件夹的 Startup.cs 文件中使用作用域生命周期*

在示例应用程序中，`HomeController`和`ProductTotalizer`被一起实例化以处理一个请求，并且两者都需要服务存储库来解析对`IRepository`接口的依赖。使用`AddScoped`方法可确保两个对象的依赖项都通过单个`MemoryRepository`对象来解析。您可以通过运行示例来查看效果；浏览器显示的两个 GUID 是相同的，如图 18-11 所示。重新加载页面会创建一个新的 HTTP 请求，这意味着会创建一个新的`MemoryRepository`对象。

![A338050_7_En_18_Fig11_HTML.jpg](img/A338050_7_En_18_Fig11_HTML.jpg)

*图 18-11. 作用域生命周期的效果*

### 使用单例生命周期

单例生命周期确保使用单个对象来解析给定服务类型的所有依赖项。使用此生命周期时，必须确保用于解析依赖项的实现类是线程安全的。在清单 18-31 中，我更改了`IRepository`配置的作用域。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
namespace DependencyInjection {
public class Startup {
private IHostingEnvironment env;
public Startup(IHostingEnvironment hostEnv) => env = hostEnv;
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddTransient();
services.AddTransient();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```
*清单 18-31. 在 DependencyInjection 文件夹的 Startup.cs 文件中使用单例生命周期*

`AddSingleton`方法在首次需要解析对`IRepository`接口的依赖时创建`MemoryRepository`类的新实例，然后为任何后续依赖项重用该实例，即使它们与不同的 HTTP 请求相关联，如图 18-12 所示。

![A338050_7_En_18_Fig12_HTML.jpg](img/A338050_7_En_18_Fig12_HTML.jpg)

*图 18-12. 单例生命周期的效果*

## 使用操作注入

声明依赖项的标准方式是通过构造函数，这是一种可以在任何类中使用的技术，并且依赖于作为 ASP.NET 核心平台一部分的依赖注入功能。

MVC 通过一种称为操作注入的替代方法补充了标准功能，该方法允许通过操作方法的参数来声明依赖项。严格来说，操作注入由我在第 26 章中描述模型绑定系统提供，但我将其放在本章中描述，因为它允许以不同的方式使用服务。操作注入通过使用`FromServices`特性来执行，该特性应用于操作方法参数，如清单 18-32 所示。

```
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;
namespace DependencyInjection.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public ViewResult Index([FromServices]ProductTotalizer totalizer) {
ViewBag.HomeController = repository.ToString();
ViewBag.Totalizer = totalizer.Repository.ToString();
return View(repository.Products);
}
}
}
```
*清单 18-32. 在 Controllers 文件夹的 HomeController.cs 文件中使用操作注入*

MVC 使用服务提供程序获取`ProductTotalizer`类的实例，并在调用`Index`操作方法时将其作为参数提供。使用操作注入不如标准构造函数注入常见，但当您依赖一个创建成本高昂且仅由控制器定义的某个操作方法需要的对象时，它会很有用。使用构造函数注入会为所有操作方法解析依赖项，即使处理请求的那个方法不使用该实现对象。使用`FromServices`特性装饰操作方法可以缩小依赖项的范围，并确保仅在需要时才实例化实现类型。

## 使用属性注入特性

在第 17 章中，我解释了如何通过声明属性并使用`ControllerContext`特性装饰它来在 POCO 控制器中接收上下文数据。现在您已经阅读了本章，您将理解这是依赖注入的一种特殊形式。它被称为属性注入。



### MVC 属性注入

MVC 提供了一组专用属性，可用于在控制器和视图组件（我将在第 22 章中描述）中通过属性注入接收特定类型。如果你从 `Controller` 基类派生控制器，则无需使用这些属性，因为上下文信息通过便捷属性公开，但表 18-5 列出了用于 POCO 控制器的属性。

**表 18-5. 专用属性注入属性**

| 名称 | 描述 |
| --- | --- |
| `ControllerContext` | 此属性设置一个 `ControllerContext` 属性，它提供了 `ActionContext` 类功能的超集，如第 31 章所述。 |
| `ActionContext` | 此属性设置一个 `ActionContext` 属性，为动作方法提供上下文信息。`Controller` 类通过 `ActionContext` 属性以及第 31 章描述的一组便捷属性公开上下文信息。 |
| `ViewContext` | 此属性设置一个 `ViewContext` 属性，为视图操作（包括标签助手，如第 23 章所述）提供上下文数据。 |
| `ViewComponentContext` | 此属性为视图组件设置一个 `ViewComponentContext` 属性，我将在第 22 章中描述。 |
| `ViewDataDictionary` | 此属性设置一个 `ViewDataDictionary` 属性，以提供对模型绑定数据的访问，如第 26 章所述。 |

### 手动请求实现对象

主要的 ASP.NET 依赖注入功能和 MVC 为属性和动作注入提供的附加属性，为大多数应用程序创建松散耦合组件提供了所需的所有支持。然而，在某些情况下，不依赖注入而直接获取接口的实现可能很有用。在这些情况下，你可以直接与服务提供者一起工作，如清单 18-33 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;
using Microsoft.Extensions.DependencyInjection;

namespace DependencyInjection.Controllers {
    public class HomeController : Controller {
        public ViewResult Index([FromServices]ProductTotalizer totalizer) {
            IRepository repository =
                HttpContext.RequestServices.GetService<IRepository>();
            ViewBag.HomeController = repository.ToString();
            ViewBag.Totalizer = totalizer.Repository.ToString();
            return View(repository.Products);
        }
    }
}
```

**清单 18-33. 在 Controllers 文件夹的 HomeController.cs 文件中直接使用服务提供者**

由同名属性返回的 `HttpContext` 对象定义了一个 `RequestServices` 方法，该方法返回一个 `IServiceProvider` 对象，可以调用表 18-4 中描述的方法。在清单中，我移除了通过属性注入设置的 `Repository` 属性，并使用 `HttpContext.RequestServices` 属性来获取 `IRepository` 接口的实现。

这被称为服务定位器模式，一些开发者认为应该避免使用。Mark Seemann 在 [`http://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern`](http://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern) 上对其可能引起的问题进行了很好的描述。我的观点更为宽松，即当由于某种原因无法使用通过构造函数接收依赖关系的常规技术时，以这种方式获取服务是完全合理的。

## 总结

在本章中，我解释了依赖注入在 MVC 应用程序中的作用，它有助于创建松散耦合的组件，这些组件可以轻松替换并隔离以进行测试。我演示了 ASP.NET Core 依赖注入功能以及 MVC 提供的用于将依赖注入到属性和动作方法中的属性。我描述了配置服务提供者时可用的不同生命周期选项，并解释了它们如何影响对象的创建方式。在下一章中，我将介绍过滤器，它为请求处理过程添加了额外的逻辑。

