# 排版后的内容

应用程序中只有一个`List`操作，对其应用约束意味着只有`User-Agent`标头包含`Edge`的请求才能使用该操作。例如，如果你使用 Chrome 浏览器发起请求，则会收到`404 – Not Found`响应。

这并不友好，因为用户无法理解为何收到错误，也没有任何说明文字提示他们改用其他浏览器。操作约束适用于引导选择某个操作方法处理请求，而非完全阻止某个特定操作被使用；如果你的目标是后者，那么使用过滤器可以将客户端重定向到描述性的错误页面，这会是更有帮助的响应方式。

为解决此问题，我更新了`UserAgentAttribute`类，使得当只有一个候选操作可用于处理请求时，约束不会拒绝该请求，如清单 31-23 所示。

```csharp
using System;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ActionConstraints;
namespace ConventionsAndConstraints.Infrastructure {
public class UserAgentAttribute : Attribute, IActionConstraint {
private string substring;
public UserAgentAttribute(string sub) {
substring = sub.ToLower();
}
public int Order { get; set; } = 0;
public bool Accept(ActionConstraintContext context) {
return context.RouteContext.HttpContext
.Request.Headers["User-Agent"]
.Any(h => h.ToLower().Contains(substring))
|| context.Candidates.Count() == 1;
}
}
}
```

清单 31-23. 在 `UserAgentAttribute.cs` 文件中检查其他候选操作

额外的 LINQ 查询会检查`CurrentCandidate`属性返回的候选操作是否是`Candidates`属性返回的集合中唯一的一个。如果是，则约束知道 MVC 没有其他可用的替代操作，从而允许该请求。你可以启动应用程序，并使用 Google Chrome 浏览器请求`/Home/List` URL 来观察效果。即使 Chrome 发送的`User-Agent`标头不包含`Edge`（即`List`方法上的属性指定的术语），约束类也会判定没有其他候选操作，从而允许请求继续执行。

## 在操作约束中解析依赖项

当需要通过服务提供程序为操作约束解析依赖项时，会使用`IActionConstraintFactory`接口，我在第 18 章中对此进行了描述。以下是该接口的定义：

```csharp
using System;
namespace Microsoft.AspNetCore.Mvc.ActionConstraints {
public interface IActionConstraintFactory : IActionConstraintMetadata {
IActionConstraint CreateInstance(IServiceProvider services);
bool IsReusable { get; }
}
}
```

调用`CreateInstance`方法来创建操作约束类的新实例，`IsReusable`属性用于指示`CreateInstance`方法返回的对象是否可以用于多个请求。

为了演示此接口的用法，我需要一个需要解析的依赖项。为此，我在`Infrastructure`文件夹中添加了一个名为`UserAgentComparer.cs`的类文件，并用它定义了清单 31-24 中所示的类。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Http;
namespace ConventionsAndConstraints.Infrastructure {
public class UserAgentComparer {
public bool ContainsString(HttpRequest request, string agent) {
string searchTerm = agent.ToLower();
return request.Headers["User-Agent"]
.Any(h => h.ToLower().Contains(searchTerm));
}
}
}
```

清单 31-24. `Infrastructure` 文件夹中 `UserAgentComparer.cs` 文件的内容

`UserAgentComparer`类定义了一个方法，用于在 HTTP 请求的`User-Agent`标头中查找字符串。这与之前使用的功能相同，但被封装到一个单独的类中，以便我可以使用服务提供程序来管理其生命周期，我在清单 31-25 中对此进行了配置。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton<UserAgentComparer>();
services.AddMvc().AddMvcOptions(options => {
//options.Conventions.Add(new ActionNamePrefixAttribute("Do"));
//options.Conventions.Add(new AdditionalActionsAttribute());
});
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 31-25. 在 `Startup.cs` 文件中向服务提供程序注册类型

我选择了单例生命周期，这意味着将使用`UserAgentComparer`的单个实例。在清单 31-26 中，我更新了`UserAgent`约束，使其将标头的检查委托给通过服务提供程序获取的`UserAgentComparer`对象。

# 依赖注入与约束

```csharp
using System;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ActionConstraints;
using Microsoft.Extensions.DependencyInjection;
namespace ConventionsAndConstraints.Infrastructure {
public class UserAgentAttribute : Attribute,  IActionConstraintFactory {
private string substring;
public UserAgentAttribute(string sub) {
substring = sub;
}
public IActionConstraint CreateInstance(IServiceProvider services) {
return new UserAgentConstraint(services.GetService(),
substring);
}
public bool IsReusable => false;
private class UserAgentConstraint : IActionConstraint {
private UserAgentComparer comparer;
private string substring;
public UserAgentConstraint(UserAgentComparer comp, string sub) {
comparer = comp;
substring = sub.ToLower();
}
public int Order { get; set; } = 0;
public bool Accept(ActionConstraintContext context) {
return comparer.ContainsString(context.RouteContext
.HttpContext.Request, substring)
|| context.Candidates.Count() == 1;
}
}
}
}
```

清单 31-26. 在 `UserAgentAttribute.cs` 文件中解析依赖项

在此模型中，应用于操作方法的属性负责在调用其 `CreateInstance` 方法时创建约束类的实例。`CreateInstance` 方法的参数是一个 `IServiceProvider` 对象，我在示例中使用它来获取 `UserAgentComparer`，以便创建 `private` 约束类的实例，该实例随后用于选择过程。

## 避免作用域陷阱

与其他基于属性的功能一样，将约束属性应用于控制器类等同于将该属性应用于每个单独的方法。然而，这通常会产生不理想的结果，因为约束的目的是帮助 MVC 选择操作方法，而将相同的约束应用于控制器中的所有操作通常无法达到此效果。

例如，如果我将 `UserAgent` 属性应用于 `HomeController` 类，那么任何浏览器都将无法访问 `Index` 操作。对于 `User-Agent` 字符串中包含 `Edge` 的浏览器，两个 `Index` 操作都同样适用，这将导致异常。对于所有其他浏览器，两个 `Index` 操作都不适用，这将导致 `404 – Not Found` 响应。

可以在约束中使用上下文对象来查找其他约束，并查看它们是否可能拒绝请求，但这会导致每个约束的 `Accept` 方法为每个请求被调用多次，这可能是一个开销很大的过程，最好避免。