# 过滤器

过滤器是 .NET 特性，用于向请求处理管道添加额外步骤。我们在清单 13-2 中使用了 `Authorize` 过滤器，其效果与清单 13-1 中所有重复检查的效果相同。

### .NET 特性：快速回顾

*特性*是派生自 `System.Attribute` 的特殊 .NET 类。你可以将它们附加到其他代码元素上，包括类、方法、属性和字段。其目的是将附加信息嵌入到编译后的代码中，以便在运行时可以重新读取这些信息。

在 C# 中，特性通过方括号语法进行附加，并且你可以使用命名参数语法填充其公共属性（例如，`[MyAttribute(SomeProperty=value)]`）。根据 C# 编译器的命名约定，如果特性类名以 `Attribute` 结尾，你可以省略该部分（例如，你可以通过仅编写 `[Authorize]` 来应用 `AuthorizeAttribute`）。

### 四种基本过滤器类型介绍

MVC 框架支持四种不同类型的过滤器。每种过滤器都允许你在请求处理管道的不同点引入逻辑。这四种过滤器类型在表 13-1 中进行了描述。

| 过滤器类型 | 接口 | 默认实现 | 描述 |
|-------------|-----------|------------------------|-------------|
| 授权 | `IAuthorizationFilter` | `AuthorizeAttribute` | 最先运行，在任何其他过滤器或操作方法之前 |
| 操作 | `IActionFilter` | `ActionFilterAttribute` | 在操作方法之前和之后运行 |
| 结果 | `IResultFilter` | `ActionFilterAttribute` | 在操作结果执行之前和之后运行 |
| 异常 | `IExceptionFilter` | `HandleErrorAttribute` | 仅当其他过滤器、操作方法或操作结果引发异常时运行 |

在 MVC 框架调用操作之前，它会检查方法定义，看其是否具有实现表 13-1 中列出的接口的特性。如果是，则在请求管道的适当点调用这些接口定义的方法。该框架包含实现过滤器接口的默认特性类。我们将在本章后面向你展示如何使用这些类。

> **注意：** `ActionFilterAttribute` 类同时实现了 `IActionFilter` 和 `IResultFilter` 接口。这个类是抽象的，这迫使你必须提供实现。其他类 `AuthorizeAttribute` 和 `HandleErrorAttribute` 包含有用的功能，并且可以在不创建派生类的情况下使用。

### 将过滤器应用于控制器和操作方法

过滤器可以应用于单个操作方法，也可以应用于整个控制器。在清单 13-2 中，我们将 `Authorize` 过滤器应用于 `AdminController` 类，其效果与将其应用于控制器中的每个操作方法相同，如清单 13-3 所示。

*清单 13-3. 将过滤器单独应用于操作方法*

```csharp
namespace SportsStore.WebUI.Controllers {

    public class AdminController : Controller {

        // ... 实例变量和构造函数

        [Authorize]
        public ViewResult Index() {
            if (!Request.IsAuthenticated) {
                FormsAuthentication.RedirectToLoginPage();
            }
            // ...操作方法其余部分
        }

        [Authorize]
        public ViewResult Create() {
            if (!Request.IsAuthenticated) {
                FormsAuthentication.RedirectToLoginPage();
            }
            // ...操作方法其余部分
        }

        // ... 其他操作方法
    }
}
```

你可以应用多个过滤器，并混合搭配它们的应用级别——即，它们是应用于控制器还是单个操作方法。清单 13-4 展示了三个正在使用的不同过滤器。

*清单 13-4. 在控制器类中应用多个过滤器*

```csharp
[Authorize(Roles="trader")] // 应用于所有操作
public class ExampleController : Controller {

    [ShowMessage] // 仅应用于此操作
    [OutputCache(Duration=60)] // 仅应用于此操作
    public ActionResult Index() {
        // ... 操作方法主体
    }
}
```

此清单中的一些过滤器带有参数。我们将在探索不同类型的过滤器时向你展示它们的工作原理。

> **注意：** 如果你为控制器定义了自定义基类，则应用于基类的任何过滤器都将影响派生类。

### 使用授权过滤器

授权过滤器是最先运行的过滤器——在其他类型的过滤器之前，并且在调用操作方法之前。顾名思义，这些过滤器强制执行你的授权策略，确保只有经过批准的用户才能调用操作方法。授权过滤器实现 `IAuthorizationFilter` 接口，如清单 13-5 所示。

*清单 13-5. IAuthorizationFilter 接口*

```csharp
namespace System.Web.Mvc {
    public interface IAuthorizationFilter {
        void OnAuthorization(AuthorizationContext filterContext);
    }
}
```

让我们设定场景。MVC 框架已收到来自浏览器的请求。路由系统已处理请求的 URL，并提取了目标控制器和操作的名称。创建了控制器类的新实例，但在调用操作方法之前，MVC 框架会检查操作方法上是否应用了任何授权过滤器。如果有，则调用 `IAuthorizationFilter` 接口定义的唯一方法 `OnAuthorization`。如果身份验证过滤器批准了请求，则执行处理管道中的下一阶段。如果没有，则拒绝请求。

### 创建身份验证过滤器

理解身份验证过滤器工作原理的最佳方法是创建一个。清单 13-6 显示了一个简单的示例。它仅检查访问者是否已登录（`Request.IsAuthenticated` 为 `true`），并且用户名是否出现在固定的允许用户列表中。

*清单 13-6. 自定义身份验证过滤器*

```csharp
using System;
using System.Linq;
using System.Web.Mvc;
using System.Web;

namespace MvcFilters.Infrastructure.Filters {

    public class CustomAuthAttribute : AuthorizeAttribute {
        private string[] allowedUsers;

        public CustomAuthAttribute(params string[] users) {
            allowedUsers = users;
        }

        protected override bool AuthorizeCore(HttpContextBase httpContext) {
            return httpContext.Request.IsAuthenticated &&
                allowedUsers.Contains(httpContext.User.Identity.Name,
                    StringComparer.InvariantCultureIgnoreCase);
        }
    }
}
```

创建授权过滤器的最简单方法是继承 `AuthorizeAttribute` 类并重写 `AuthorizeCore` 方法。这确保了我们能够受益于 `AuthorizeAttribute` 内置的功能。

### 警告：编写安全代码是危险的

我们包含了一个自定义授权过滤器的示例，因为我们认为它很好地展示了过滤器系统的工作原理，但我们始终对编写自己的安全代码持谨慎态度。编程史上充斥着程序员自认为知道如何编写良好安全代码的应用程序残骸。这实际上是一项很少有人掌握的技能。通常会有一些被遗忘的细节或未经测试的边缘情况，在应用程序的安全性中留下一个大漏洞。

只要可能，我们倾向于使用经过广泛测试和验证的安全代码。在这种情况下，MVC 框架提供了一个功能齐全的授权过滤器，可以派生它来实现自定义授权策略。我们尽可能使用它，并建议你也这样做。至少，当你的机密应用程序数据在互联网上广泛传播时，你可以将部分责任推给微软。

我们过滤器的构造函数接受一个名称数组。这些是被授权的用户。我们的过滤器包含一个名为 `PerformAuthenticationCheck` 的方法，该方法确保请求已通过身份验证，并且用户属于授权用户集。



