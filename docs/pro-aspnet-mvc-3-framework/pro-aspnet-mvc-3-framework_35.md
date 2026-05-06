# 控制器扩展性

在本章中，我们将向你展示一些用于处理控制器的高级 MVC 功能。我们将首先探索请求处理管道中导致操作方法执行的部分，并演示你可以控制此过程的不同方式。

本章的第二部分演示了两种特殊类型的控制器，即*无状态控制器*和*异步控制器*。这些可用于提高服务器的容量。我们将演示如何创建和使用这些控制器类型，并解释在 MVC 应用程序中何时应考虑使用它们。

### 请求处理管道组件




图 14-1 展示了组件之间的基本控制流。此时，图中的一些元素对你来说应该已经熟悉。我们在第 11 章介绍了路由系统，并在第 12 章描述了`Controller`类与操作方法之间的关系。

*图 14-1. 调用操作方法*

本章前半部分的重点是*控制器工厂*和*操作调用器*。这些组件的名称暗示了它们的用途。控制器工厂负责创建控制器实例以服务请求，而操作调用器负责在控制器类中查找并调用操作方法。MVC 框架包含了这两个组件的默认实现，我们将向你展示如何配置它们以控制其行为。我们还将展示如何完全替换这些组件并使用自定义逻辑。

### 创建控制器工厂

与 MVC 框架的许多部分一样，理解控制器工厂工作原理的最佳方式是创建一个自定义实现。我们不建议你在实际项目中这样做，因为通过扩展内置工厂来创建自定义行为要容易得多，但这是展示 MVC 框架如何创建控制器实例的一个好方法。

### 定义自定义控制器工厂

控制器工厂由`IControllerFactory`接口定义，如清单 14-1 所示。

*清单 14-1. `IControllerFactory`接口*

```
namespace System.Web.Mvc {
    using System.Web.Routing;
    using System.Web.SessionState;

    public interface IControllerFactory {
        IController CreateController(RequestContext requestContext, string controllerName);
        SessionStateBehavior GetControllerSessionBehavior(RequestContext requestContext, string controllerName);
        void ReleaseController(IController controller);
    }
}
```

该接口中最重要的方法是`CreateController`，当 MVC 框架需要控制器来服务请求时会调用它。该方法的参数是一个`RequestContext`对象（允许工厂检查请求的详细信息）和一个字符串（包含来自路由 URL 的`controller`值）。

我们不建议以这种方式创建自定义控制器的原因之一是，在 Web 应用程序中查找控制器类并实例化它们很复杂。为了简化演示，我们将只支持两个控制器，分别称为`FirstController`和`SecondController`。清单 14-2 展示了我们作为`CustomControllerFactory`类一部分的该方法实现。

*清单 14-2. `CustomControllerFactory`类*

```
using System;
using System.Web.Mvc;
using System.Web.Routing;
using System.Web.SessionState;
using ControllerExtensibility.Controllers;

namespace ControllerExtensibility.Infrastructure {
    public class CustomControllerFactory : IControllerFactory {
        public IController CreateController(RequestContext requestContext, string controllerName) {
            Type targetType = null;
            switch (controllerName) {
                case "Home":
                    requestContext.RouteData.Values["controller"] = "First";
                    targetType = typeof(FirstController);
                    break;
                case "First":
                    targetType = typeof(FirstController);
                    break;
                case "Second":
                    targetType = typeof(SecondController);
                    break;
            }
            return targetType == null ? null : (IController)Activator.CreateInstance(targetType);
        }

        public SessionStateBehavior GetControllerSessionBehavior(RequestContext requestContext, string controllerName) {
            return SessionStateBehavior.Default;
        }

        public void ReleaseController(IController controller) {
            IDisposable disposable = controller as IDisposable;
            if (disposable != null) {
                disposable.Dispose();
            }
        }
    }
}
```

`CreateController`方法的目标是创建一个能够处理请求的控制器实例。工厂如何实现这一点是完全开放的。你在本书示例中看到的约定之所以存在，是因为默认控制器工厂就是这样工作的。我们将在完成自定义工厂后介绍默认工厂。对于清单 14-2 中的工厂，我们忽略了所有约定并实现了自己的逻辑。这是一个相当奇怪的做法，但它确实展示了 MVC 框架提供的完全灵活性。

如果我们收到一个`controller`值为`First`或`Second`的请求，我们会创建`FirstController`或`SecondController`类的新实例。我们使用`System.Activator`类创建实例，该类允许我们根据类型创建对象实例，如下所示：

```
(IController)Activator.CreateInstance(targetType);
```

如果我们收到一个`controller`值为`Home`的请求，我们会将该请求映射到`FirstController`类。同样，这是一个奇怪的做法，但它表明请求与控制器之间的映射完全由控制器工厂负责。然而，请求与视图之间的映射则并非如此。

MVC 框架根据路由数据中的`controller`值（而不是控制器类的名称）来选择视图。例如，如果我们想将对`Home`控制器的请求映射到`First`控制器的实例，我们还需要更改请求中的`controller`值，如下所示：

```
requestContext.RouteData.Values["controller"] = "First";
```

因此，控制器工厂不仅全权负责将请求匹配到控制器，还可以*更改*请求以改变请求处理管道中后续步骤的行为。这是非常强大的功能，也是 MVC 框架的关键组件。

`IControllerFactory`接口中还有另外两个方法：

- `GetControllerSessionBehavior`方法由 MVC 框架用于确定是否应为控制器维护会话数据。我们将在本章后面的“使用无会话控制器”部分中回到这一点。
- `ReleaseController`方法在`CreateController`方法创建的控制器对象不再需要时被调用。在我们的实现中，我们检查该类是否实现了`IDisposable`接口。如果实现了，我们调用`Dispose`方法来释放任何可以释放的资源。

### 注册自定义控制器工厂

我们通过`ControllerBuilder`类告诉 MVC 框架使用我们的自定义控制器工厂，如清单 14-3 所示。

*清单 14-3. 注册自定义控制器工厂*

```
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ControllerBuilder.Current.SetControllerFactory(new CustomControllerFactory());
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

### 使用内置控制器工厂

对于大多数应用程序来说，内置的控制器工厂类`DefaultControllerFactory`完全足够。当它从路由系统收到请求时，该工厂会查看路由数据以找到`controller`属性的值（我们在第 11 章中描述过），并尝试在 Web 应用程序中找到一个满足以下条件的类：

- 该类必须是`public`的。
- 该类必须是具体的（不是`abstract`的）。
- 该类*不能*接受泛型参数。
- 类的名称必须以`Controller`结尾。
- 该类必须实现`IController`接口。



### `DefaultControllerFactory` 类维护了应用程序中此类类的列表，这样它就不需要在每次请求到达时都执行搜索。如果找到了合适的类，则使用控制器激活器创建一个实例（我们将在接下来的“自定义`DefaultControllerFactory`控制器创建”部分中回到这一点），控制器的任务就完成了。如果没有匹配的控制器，则无法进一步处理该请求。

请注意`DefaultControllerFactory`类是如何遵循约定优于配置模式的。

你不需要在配置文件中注册控制器，因为工厂会为你找到它们。你只需要创建符合工厂搜索条件的类即可。

如果你想创建自定义的控制器工厂行为，你可以配置默认工厂的设置或覆盖某些方法。这样，你就能建立在有用的约定优于配置行为之上，而无需重新创建它。在接下来的章节中，我们将向你展示定制控制器创建的不同方法。

### 优先处理命名空间

在第 11 章中，我们展示了如何在创建路由时优先处理一个或多个命名空间。这是为了解决控制器类同名但位于不同命名空间时的歧义控制器问题。我们在第 11 章中提到，这些信息会被传递给控制器工厂，而正是`DefaultControllerFactory`处理并优先排序这些命名空间列表。

如果你的应用程序有很多路由，那么全局指定优先命名空间会更方便，这样它们就会应用于你的所有路由。清单 14-4 展示了如何做到这一点。

*清单 14-4. 全局命名空间优先处理*

```
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ControllerBuilder.Current.DefaultNamespaces.Add("MyControllerNamespace");
    ControllerBuilder.Current.DefaultNamespaces.Add("MyProject.*");
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

我们使用静态方法`ControllerBuilder.Current.DefaultNamespaces.Add`来添加应被优先处理的命名空间。添加命名空间的顺序并不表示任何搜索顺序。所有默认命名空间都会被搜索以寻找候选控制器类，重复的类仍然会导致异常，就像我们在路由定义中直接执行相同任务时一样。

**第 14 章 ■ 控制器扩展性**

> **提示** 全局优先处理会被路由特定的优先处理所覆盖。这意味着你可以定义一个全局策略，然后根据需要定制单个路由。有关为单个路由指定命名空间的详细信息，请参见第 11 章。

如果控制器工厂在已指定的命名空间中找不到合适的控制器类，则会检查应用程序的其余类。请注意，我们在清单 14-4 中以粗体显示的第二条语句中使用了星号字符（`*`）。这允许我们指定控制器工厂应在`MyProject`命名空间及其任何子命名空间中查找。（警告：虽然这看起来像正则表达式语法，但并非如此；你可以用`.*`结尾命名空间，但不能在此处使用任何其他正则表达式语法。）

### 自定义`DefaultControllerFactory`控制器创建

有多种方法可以自定义`DefaultControllerFactory`类创建控制器对象的方式。到目前为止，自定义控制器工厂最常见的原因是为了添加对依赖注入（DI）的支持。

有几种不同的方法可以做到这一点。最合适的技术取决于你在应用程序其他部分使用 DI 的方式。

### 使用依赖解析器



`DefaultControllerFactory`类将使用依赖解析器（如果可用）来创建控制器。我们在第 10 章中介绍了依赖解析器，并展示了`NinjectDependencyResolver`类，它实现了`IDependencyResolver`接口以提供 Ninject DI 支持。

`DefaultControllerFactory`会调用`IDependencyResolver.GetService`方法来请求控制器实例，这使你有机会解析并注入任何依赖项。

### 使用控制器激活器

你还可以通过创建*控制器激活器*将 DI 引入控制器。通过实现`IControllerActivator`接口来创建此激活器，如清单 14-5 所示。

*清单 14-5. `IControllerActivator`接口*

```
namespace System.Web.Mvc {
    using System.Web.Routing;

    public interface IControllerActivator {
        IController Create(RequestContext requestContext, Type controllerType);
    }
}
```

该接口包含一个名为`Create`的方法，该方法接收一个描述请求的`RequestContext`对象和一个指定应实例化哪个控制器类的`Type`。

清单 14-6 展示了此接口的一个简单实现。

*清单 14-6. 实现`IControllerActivator`接口*

```
using System;
using System.Web.Mvc;
using ControllerExtensibility.Controllers;

namespace ControllerExtensibility.Infrastructure {
    public class CustomControllerActivator : IControllerActivator {
        public IController Create(System.Web.Routing.RequestContext requestContext,
            Type controllerType) {
            if (controllerType == typeof(FirstController)) {
                controllerType = typeof(SecondController);
            }
            return DependencyResolver.Current.GetService(controllerType) as IController;
        }
    }
}
```

我们的实现将请求传递给依赖解析器，除非请求是针对`FirstController`类型的。在这种情况下，我们会请求一个`SecondController`类的实例。

`IControllerActivator`接口仅在你同时使用依赖解析器时才能使用。这是因为`DefaultControllerFactory`类通过调用`IDependencyResolver.GetService`方法（请求`IControllerActivator`类型）来查找控制器激活器。因此，我们需要直接将激活器注册到依赖解析器中。在本例中，这意味着使用`NinjectDependencyResolver`类的`AddBindings`方法，如清单 14-7 所示。

*清单 14-7. 注册控制器激活器*

```
private void AddBindings() {
    // put bindings here
    Bind<IControllerActivator>().To<CustomControllerActivator>();
}
```

通常，依赖依赖解析器来创建控制器要简单得多。然而，如果你想拦截和操作请求（如我们在清单 14-6 中所做的那样），使用控制器激活器是一个有用的特定场景功能。

### 重写`DefaultControllerFactory`方法

你可以重写`DefaultControllerFactory`类中的方法来自定义控制器的创建。表 14-1 描述了你可以重写的三个方法，每个方法的作用略有不同。

*表 14-1. 可重写的`DefaultControllerFactory`方法*

| 方法 | 结果 | 描述 |
|------|------|------|
| `CreateController` | `IController` | `CreateController`方法来自`IControllerFactory`接口的实现。默认情况下，此方法调用`GetControllerType`来确定应实例化的类型，然后通过将结果传递给`GetControllerInstance`方法来获取控制器对象。 |
| `GetControllerType` | `Type` | 将请求映射到控制器类型。本章前面列出的大多数条件都在此强制执行。 |
| `GetControllerInstance` | `IController` | 创建指定类型的实例。 |

`GetControllerInstance`方法是项目中通常被重写最多的方法。我们在第 7 章的 SportsStore 应用程序中使用了它来引入 DI。



### 创建自定义操作调用器

控制器工厂创建类的实例后，框架需要一种在该实例上调用操作的方法。如果控制器派生自 `Controller` 类，则此职责由操作调用器承担。如果通过直接实现 `IController` 接口创建控制器，则需要自行负责直接调用操作。关于这两种创建控制器方法的示例，请参阅第 12 章。

操作调用器实现了 `IActionInvoker` 接口，如清单 14-8 所示。

*清单 14-8. `IActionInvoker` 接口*

```
namespace System.Web.Mvc {
    public interface IActionInvoker {
        bool InvokeAction(ControllerContext controllerContext, string actionName);
    }
}
```

该接口只有一个成员：`InvokeAction`。其参数是一个 `ControllerContext` 对象（在第 12 章中已介绍）和一个包含要调用操作名称的字符串。

返回值是一个 `bool` 类型。返回 `true` 表示已找到并调用了该操作。返回 `false` 表示控制器没有匹配的操作。

请注意，在此描述中我们并未使用*方法*一词。操作与方法之间的关联并非强制性的。虽然这是内置操作调用器采用的方法，但你可以自由选择任何方式处理操作。清单 14-9 展示了一种采用不同方法的 `IActionInvoker` 接口实现。

*清单 14-9. 自定义操作调用器*

```
using System.Web.Mvc;

namespace ControllerExtensibility.Infrastructure {
    public class CustomActionInvoker : IActionInvoker {
        public bool InvokeAction(ControllerContext context, string actionName) {
            if (actionName == "Index") {
                context.HttpContext.Response.Write("这是来自 Index 操作的输出");
                return true;
            } else {
                return false;
            }
        }
    }
}
```

此操作调用器不关心控制器类中的方法。实际上，它自行处理操作。如果请求的是 `Index` 操作，调用器会直接将消息写入 `Response`。如果请求的是其他任何操作，则返回 `false`，这将导致向用户显示 `404 – 未找到` 错误。

与控制器关联的操作调用器通过 `Controller.ActionInvoker` 属性获取。这意味着同一应用程序中的不同控制器可以使用不同的操作调用器。

清单 14-10 展示了一个使用清单 14-9 中操作调用器的控制器。

*清单 14-10. 在控制器中使用自定义操作调用器*

```
using System.Web.Mvc;
using ControllerExtensibility.Infrastructure;

namespace ControllerExtensibility.Controllers {
    public class CustomActionInvokerController : Controller {
        public CustomActionInvokerController() {
            this.ActionInvoker = new CustomActionInvoker();
        }
    }
}
```

此控制器中没有操作方法。它依赖操作调用器来处理请求。

我们并非建议你实现自己的操作调用器。即使你决定这样做，也不建议采用此方法。原因如下：首先，内置支持具有一些非常有用的功能，稍后你将看到。其次，我们的示例存在一些问题：缺乏可扩展性、职责分离不佳，以及缺乏对任何视图的支持。但该示例展示了 MVC 框架的整合方式，并再次证明了请求处理管道的几乎每个方面都可以被自定义或完全替换。

### 使用内置操作调用器

内置操作调用器是 `ControllerActionInvoker` 类，它拥有一些非常精妙的技术来将请求匹配到操作。并且，与上一节中的实现不同，默认操作调用器是基于方法进行操作的。



### 动作方法的要求

要符合动作方法的条件，一个方法必须满足以下标准：

- 方法必须是`public`。
- 方法必须*不*是`static`。
- 方法必须*不*存在于`System.Web.Mvc.Controller`或其任何基类中。
- 方法必须*不*具有特殊名称。

前两个标准很简单。接下来，排除`Controller`类或其基类中存在的任何方法，意味着`ToString`和`GetHashCode`等方法被排除，实现`IController`接口的方法也是如此。这是合理的，因为我们不希望向外界暴露控制器的内部工作方式。最后一个标准意味着构造函数、属性和事件访问器被排除。实际上，任何具有`System.Reflection.MethodBase`中`IsSpecialName`标志的类成员都不会用于处理动作。

> **注意** 具有泛型参数的方法（例如`MyMethod<T>()`）满足所有标准，但如果您尝试调用此类方法来处理请求，MVC 框架将抛出异常。

默认情况下，`ControllerActionInvoker`会查找与请求的动作同名的方法。例如，如果路由系统产生的`action`值是`Index`，那么`ControllerActionInvoker`将查找一个名为`Index`且符合动作条件的方法。如果找到这样的方法，它将被调用来处理请求。这种行为在绝大多数情况下正是您所需要的，但正如您所料，MVC 框架提供了一些微调该过程的机会。

### 使用自定义动作名称

通常，动作方法的名称决定了它所代表的动作。`Index`动作方法服务于`Index`动作的请求。您可以使用`ActionName`属性覆盖此行为，如清单 14-11 所示。

![Image 149](img/index-466_1.jpg)

**清单 14-11. 使用自定义动作名称**

```
using System.Web.Mvc;

namespace ActionInvokers.Controllers {
    public class HomeController : Controller {
        [ActionName("Index")]
        public ActionResult MyAction() {
            return View();
        }
    }
}
```

在此清单中，我们将属性应用于`MyAction`方法，传入参数值`Index`。当动作调用器收到`Index`动作的请求时，它将使用`MyAction`方法。应用该属性会覆盖动作的名称。这意味着`MyAction`方法不再可用于服务`MyAction`动作的请求。

您可能希望以这种方式覆盖方法名称的主要原因有两个：

- 您可以接受一个在 C#中不合法的方法名称作为动作名称（例如，`[ActionName("User-Registration")]`）。
- 如果您希望有两个不同的 C#方法接受相同的参数集并处理相同的动作名称，但响应不同的 HTTP 请求类型（例如，一个带有`[HttpGet]`，另一个带有`[HttpPost]`），您可以给这些方法不同的 C#名称以满足编译器要求，然后使用`[ActionName]`将它们都映射到同一个动作名称。

使用此属性时出现的一个奇怪问题是，Visual Studio 会在“添加视图”对话框中使用原始方法名称。因此，如果您右键单击`MyAction`方法并选择“添加视图”，您将看到如图 14-2 所示的对话框。

*图 14-2. Visual Studio 未检测到 ActionName 属性*

这是一个问题，因为 MVC 框架将根据动作名称查找默认视图，在我们的示例中，动作名称是`Index`，由属性定义。在为使用`ActionName`属性的动作方法创建默认视图时，您必须确保名称与属性值匹配，而不是与 C#方法名称匹配。

### 使用动作方法选择



