# 测试迁移效果

要测试迁移的效果，启动应用程序并以其中一个 Identity 用户身份进行身份验证（例如，使用电子邮件 `alice@example.com` 和密码 `secret123`）。身份验证成功后，您将看到 `City` 和 `QualificationLevel` 属性的默认值。这些属性可以通过请求 `/Home/UserProps` URL 来更改，选择新值并点击 Submit 按钮，该按钮将更新数据库并将浏览器重定向回 `/Home` URL，从而显示新值，如图 30-3 所示。

![A338050_6_En_30_Fig3_HTML.jpg](img/A338050_6_En_30_Fig3_HTML.jpg)

**图 30-3.** 使用自定义用户属性

## 使用声明和策略

在较旧的用户管理系统中，例如 ASP.NET Membership（它是 ASP.NET Core Identity 的前身），应用程序被假定为用户所有信息的权威来源，本质上将应用程序视为一个封闭世界，并信任其中包含的数据。

这是一种根深蒂固的软件开发方法，以至于很难意识到这就是正在发生的事情，但您在第 29 章中看到了封闭世界技术的一个示例，当时我根据存储在数据库中的凭据对用户进行身份验证，并根据与这些凭据关联的角色授予访问权限。在本章中，当我向用户类添加属性时，我又做了同样的事情。我管理用户身份验证和授权所需的每一条信息都来自我的应用程序内部——对于许多 Web 应用程序来说，这是一种完全令人满意的方法，这就是我如此深入地演示这些技术的原因。

ASP.NET Core Identity 还支持另一种处理用户的方法，当 MVC 应用程序不是用户信息的唯一来源时，这种方法效果很好，并且可以用于以比传统角色更灵活、更流畅的方式授权用户。这种替代方法使用声明（claims），在本节中，我将描述 ASP.NET Core Identity 如何支持基于声明的授权。

> **提示**
> 您不必在应用程序中使用声明，正如第 29 章所示，ASP.NET Core Identity 完全可以为应用程序提供身份验证和授权服务，而无需理解声明。

### 理解声明

声明（claim）是关于用户的一条信息，以及关于该信息来源的一些信息。理解声明的最简单方法是通过一些实际演示，没有这些演示，任何讨论都会变得过于抽象而无法真正有用。首先，我在 `Controllers` 文件夹中添加了一个名为 `ClaimsController.cs` 的类文件，并用它来定义清单 30-4 中所示的控制器。

> **提示**
> 当我定义代码并描述此示例的类时，您可能会感到有些迷茫。暂时不要担心细节——请坚持看下去，直到您看到我定义的操作方法和视图的输出。最重要的是，这将有助于将声明置于正确的视角。

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace Users.Controllers {
    public class ClaimsController : Controller {
        [Authorize]
        public ViewResult Index() => View(User?.Claims);
    }
}
```

*清单 30-4. Controllers 文件夹中 ClaimsController.cs 文件的内容*

您可以通过不同方式获取与用户关联的声明。`User` 属性（也可作为 `HttpContext.User` 属性使用）返回一个 `ClaimsPrincipal` 对象，这是我在此示例中使用的方法。与用户关联的声明集通过 `ClaimsPrincipal` 的方法和属性进行访问，这些方法和属性在表 30-3 中进行了描述。

**表 30-3. ClaimsPrincipal 类的选定成员**

| 名称 | 描述 |
|------|------|
| `Identity` | 获取与当前用户关联的 `IIdentity`，如下节所述。 |
| `FindAll(type) FindAll(<predicate>)` | 这些方法返回特定类型的所有声明，或与谓词匹配的所有声明。 |
| `FindFirst(type) FindFirst(<predicate>)` | 这些方法返回特定类型的第一个声明，或与谓词匹配的第一个声明。 |
| `HasClaim(type, value) HasClaim(<predicate>)` | 如果用户具有指定类型和指定值的声明，或者存在与谓词匹配的声明，则这些方法返回 `true`。 |
| `IsInRole(name)` | 如果用户属于具有指定名称的角色，则返回 `true`。 |

正如我在第 28 章中解释的，`HttpContext.User.Identity` 属性返回 `IIdentity` 接口的一个实现，在使用 ASP.NET Core Identity 时，它是一个 `ClaimsIdentity` 对象。表 30-4 显示了它定义的与本章节相关的成员。

**表 30-4.** `ClaimsIdentity` 类定义的选定成员

| 名称 | 描述 |
|------|------|
| `Claims` | 返回一个 `Claim` 对象的枚举，表示用户的声明。 |
| `AddClaim(claim)` | 向用户标识添加一个声明。 |
| `AddClaims(claims)` | 向用户标识添加一个 `Claim` 对象的枚举。 |
| `HasClaim(predicate)` | 如果用户标识包含与指定谓词匹配的声明，则返回 true。有关谓词示例，请参阅“应用声明”部分。 |
| `RemoveClaim(claim)` | 从用户标识中移除一个声明。 |

还有其他方法和属性可用，但表中的这些是 Web 应用程序中最常用的，原因在我演示声明如何融入更广泛的 ASP.NET Core 平台时会变得显而易见。

在清单 30-4 中，我使用 `Controller.User` 属性获取一个 `ClaimsPrincipal` 对象，并将 `Claims` 属性的值作为默认视图的视图模型传递。一个 `Claim` 对象表示关于用户的一条数据，`Claim` 类定义了表 30-5 中所示的属性。

**表 30-5.** `Claim` 类定义的属性

| 名称 | 描述 |
|------|------|
| `Issuer` | 返回提供该声明的系统名称 |
| `Subject` | 返回该声明所指向用户的 `ClaimsIdentity` 对象 |
| `Type` | 返回该声明所表示的信息类型 |
| `Value` | 返回该声明所表示的信息片段 |

为了显示与用户关联的声明的详细信息，我创建了 `Views/Claims` 文件夹，在其中创建了一个名为 `Index.cshtml` 的文件，并添加了清单 30-5 中所示的标记。

```html
@model IEnumerable<Claim>

<h2>声明</h2>
<table>
    <thead>
        <tr><th>主题</th><th>颁发者</th><th>类型</th><th>值</th></tr>
    </thead>
    <tbody>
        @if (Model == null || Model.Count() == 0) {
            <tr><td colspan="4">无声明</td></tr>
        } else {
            @foreach (var claim in Model.OrderBy(x => x.Type)) {
                <tr>
                    <td>@claim.Subject.Name</td>
                    <td>@claim.Issuer</td>
                    <td identity-claim-type="@claim.Type">@claim.Type</td>
                    <td>@claim.Value</td>
                </tr>
            }
        }
    </tbody>
</table>
```

**清单 30-5.** `Views/Claims` 文件夹中 `Index.cshtml` 文件的内容

# ASP.NET Core 中的声明（Claims）

## 声明视图的展示

该视图使用一个表格来显示视图模型中提供的每个声明。`Claim.Type` 属性的值是一个指向 Microsoft 架构的 URI，这并不特别有用。常用的架构被用作 `System.Security.Claims.ClaimTypes` 类中字段的值，因此为了使 `Index.cshtml` 视图的输出更易读，我向显示 `Type` 属性的 `td` 元素添加了一个自定义属性，如下所示：

```html
<td identity-claim-type="@claim.Type">@claim.Type</td>
```

## 创建标签助手

我在 `Infrastructure` 文件夹中添加了一个名为 `ClaimTypeTagHelper.cs` 的类文件，并用它创建了一个标签助手，该助手将属性值转换为更易读的字符串，如清单 30-6 所示。

```csharp
using System.Linq;
using System.Reflection;
using System.Security.Claims;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Users.Infrastructure {
    [HtmlTargetElement("td", Attributes = "identity-claim-type")]
    public class ClaimTypeTagHelper : TagHelper {
        [HtmlAttributeName("identity-claim-type")]
        public string ClaimType { get; set; }

        public override void Process(TagHelperContext context,
                TagHelperOutput output) {
            bool foundType = false;
            FieldInfo[] fields = typeof(ClaimTypes).GetFields();
            foreach (FieldInfo field in fields) {
                if (field.GetValue(null).ToString() == ClaimType) {
                    output.Content.SetContent(field.Name);
                    foundType = true;
                }
            }
            if (!foundType) {
                output.Content.SetContent(ClaimType.Split('/', '.').Last());
            }
        }
    }
}
```

**清单 30-6.** `Infrastructure` 文件夹中 `ClaimTypeTagHelper.cs` 文件的内容

## 查看声明

为了理解为什么我创建了一个使用声明却没有真正解释它们是什么的控制器，请启动应用程序，以用户 Alice 的身份进行身份验证（使用电子邮件地址 `alice@example.com` 和密码 `secret123`）。一旦通过身份验证，请求 `/Claims` URL 以查看与该用户关联的声明，如图 30-4 所示。

![A338050_6_En_30_Fig4_HTML.jpg](img/A338050_6_En_30_Fig4_HTML.jpg)

**图 30-4.** Claims 控制器的 Index 操作的输出

图中细节可能难以辨认，因此我在表 30-6 中重现了其内容。

**表 30-6.** 图 30-4 中显示的数据

| 主题 | 颁发者 | 类型 | 值 |
| --- | --- | --- | --- |
| `Alice` | `LOCAL AUTHORITY` | `SecurityStamp` | 唯一 ID |
| `Alice` | `LOCAL AUTHORITY` | `Role` | `Employees` |
| `Alice` | `LOCAL AUTHORITY` | `Role` | `Users` |
| `Alice` | `LOCAL AUTHORITY` | `Name` | `Alice` |
| `Alice` | `LOCAL AUTHORITY` | `NameIdentifier` | Alice 的用户 ID |

该表展示了声明最重要的方面，即我在第 29 章实现传统身份验证和授权功能时已经在使用它们了。你可以看到，一些声明与用户身份相关（`Name` 声明是 `Alice`，`NameIdentifier` 声明是 Alice 在 ASP.NET Core Identity 数据库中的唯一用户 ID）。其他声明则显示角色成员身份——表中存在两个 `Role` 声明，反映了 Alice 同时被分配到 `Users` 和 `Employees` 角色的事实。

当这些信息以一组声明的形式表达时，其不同之处在于你可以确定数据的来源。表中显示的所有声明的 `Issuer` 属性都设置为 `LOCAL AUTHORITY`，这表明用户的身份已由应用程序建立。

所以，既然你已经看到了一些声明示例，我可以更容易地描述什么是声明：声明是关于用户的任何一条可供应用程序使用的信息，包括用户的身份和角色成员身份。而且，正如你所看到的，我在前面章节中定义的用户信息，已由 ASP.NET Core Identity 自动作为声明提供。虽然声明起初可能看起来令人困惑，但它们并没有什么神奇之处，并且与 MVC 应用程序的其他方面一样，一旦你窥探幕后并了解它们实际的工作原理，就会发现它们远没有那么令人生畏。

## 创建声明

声明（Claims）之所以有趣，是因为应用程序可以从多个来源获取声明，而不仅仅依赖本地数据库来获取用户信息。在“使用第三方认证”一节中，我将向你展示如何通过第三方系统对用户进行身份验证，届时你会看到一个真实的例子。不过现在，我要在示例项目中添加一个类，用于模拟提供声明信息的系统。清单 30-7 展示了添加到 `Infrastructure` 文件夹中的 `LocationClaimsProvider.cs` 文件的内容。

```csharp
using System.Security.Claims;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authentication;
namespace Users.Infrastructure {
public static class LocationClaimsProvider {
public static Task AddClaims(
ClaimsTransformationContext context) {
ClaimsPrincipal principal = context.Principal;
if (principal != null
&& !principal.HasClaim(c => c.Type == ClaimTypes.PostalCode)) {
ClaimsIdentity identity = principal.Identity as ClaimsIdentity;
if (identity != null && identity.IsAuthenticated
&& identity.Name != null) {
if (identity.Name.ToLower() == "alice") {
identity.AddClaims(new Claim[] {
CreateClaim(ClaimTypes.PostalCode, "DC 20500"),
CreateClaim(ClaimTypes.StateOrProvince, "DC")
});
} else {
identity.AddClaims(new Claim[] {
CreateClaim(ClaimTypes.PostalCode, "NY 10036"),
CreateClaim(ClaimTypes.StateOrProvince, "NY")
});
}
}
}
return Task.FromResult(principal);
}
private static Claim CreateClaim(string type, string value) =>
new Claim(type, value, ClaimValueTypes.String, "RemoteClaims");
}
}
```

**清单 30-7.** `Infrastructure` 文件夹中 `LocationClaimsProvider.cs` 文件的内容

`AddClaims`方法接收一个`ClaimsTransformationContext`对象，并获取与之关联的`ClaimsPrincipal`，以便将其`Identity`属性的值转换为`ClaimsIdentity`对象。然后，利用`Name`属性的值来创建关于用户邮政编码和州的声明。

这个类模拟了一个系统，例如中央人力资源数据库，它可能是员工位置信息的权威来源。

为了应用自定义声明，我需要启用一个中间件选项，该选项会在 ASP.NET 收到每个请求时调用`LocationClaimsProvider`类的`AddClaims`方法，这被称为声明转换。在清单 30-8 中，我在`Startup`类的`Configure`方法中启用了声明转换选项。

```
...
public void Configure(IApplicationBuilder app) {
    app.UseStatusCodePages();
    app.UseDeveloperExceptionPage();
    app.UseStaticFiles();
    app.UseIdentity();
    app.UseClaimsTransformation(LocationClaimsProvider.AddClaims);
    app.UseMvcWithDefaultRoute();
    AppIdentityDbContext.CreateAdminAccount(app.ApplicationServices,
        Configuration).Wait();
}
...
清单 30-8. 在 Startup.cs 文件中启用声明转换
```

`UseClaimsTransformation`方法用于指定一个方法，该方法将接收一个`ClaimsPrincipal`对象并对其进行转换。我指定了`LocationClaimsProvider`类中的静态`AddClaims`方法。

## 理解声明转换

使用声明转换功能时必须小心，因为指定的方法会被调用来检查（并可选择修改）与每个请求关联的`ClaimsPrincipal`，这意味着你应该避免执行耗时或缓慢的操作。

如果你需要执行多个转换（通常在需要整合来自不同来源的声明数据时），那么可以使用一个名为`ClaimsTransformer`的实用类，如下所示：

```
...
ClaimsTransformer transform = new ClaimsTransformer();
transform.OnTransform += LocationClaimsProvider.AddClaims;
app.UseClaimsTransformation(transform.TransformAsync);
...
```

`ClaimsTransformer`类提供了一个`OnTransform`事件，该事件会在收到请求时调用多个方法。

每次收到请求时，声明转换中间件都会调用`LocationClaimsProvider.AddClaims`方法，该方法模拟了我的人力资源数据源并创建自定义声明。你可以通过启动应用程序、以用户身份进行身份验证并请求`/Claim` URL 来查看自定义声明的效果。图 30-5 显示了 Alice 的声明。你可能需要注销并重新登录才能看到变化。

![A338050_6_En_30_Fig5_HTML.jpg](img/A338050_6_En_30_Fig5_HTML.jpg)

图 30-5. 为用户定义附加声明

从多个位置获取声明意味着应用程序不必重复存储其他地方已有的数据，并且允许整合来自外部方的数据。`Claim.Issuer`属性告诉你声明的来源，这有助于你判断数据的可能准确度以及在你的应用程序中应给予该数据多大的权重。例如，从中央人力资源数据库获取的位置数据可能比从外部邮件列表提供商获取的数据更准确、更可信。

## 创建自定义身份声明

如果你想向应用程序添加自定义本地声明，可以在创建新用户时进行。`UserManager<T>`类提供了`AddClaimAsync`和`AddClaimsAsync`方法，可用于定义本地声明，这些声明随后会存储在数据库中，并在用户通过身份验证时自动检索（这意味着你无需依赖声明转换功能）。但是，在使用这些方法之前，请考虑你存储的数据将如何保持最新，以及你的应用程序是否更适合从其来源动态检索数据。正如我在下一节中解释的那样，声明用于授权检查，而过时的声明数据可能允许用户访问他们本应被禁止访问的应用程序部分，或者阻止他们访问已被授予权限的区域。

## 使用策略

一旦你有了可以使用的声明，就可以比使用标准角色更灵活地管理用户对应用程序的访问。角色的问题在于它们是静态的，一旦用户被分配到一个角色，该用户就会一直保持成员身份，直到被明确移除。例如，这就是大公司的长期员工最终获得对内部系统难以置信的访问权限的原因：他们为每份新工作分配了所需的角色，但旧角色很少被移除。

声明用于构建授权策略，这些策略是应用程序配置的一部分，并通过`Authorize`属性应用于操作方法或控制器。清单 30-9 展示了一个简单的策略，该策略只允许具有特定声明类型和值的用户访问。

## 清单 30-9：在 Startup.cs 文件中创建声明策略

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Hosting;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Users.Models;
using Users.Infrastructure;
using Microsoft.AspNetCore.Identity;
using System.Security.Claims;
namespace Users {
public class Startup {
IConfigurationRoot Configuration;
public Startup(IHostingEnvironment env) {
Configuration = new ConfigurationBuilder()
.SetBasePath(env.ContentRootPath)
.AddJsonFile("appsettings.json").Build();
}
public void ConfigureServices(IServiceCollection services) {
services.AddTransient<IPasswordValidator<AppUser>, CustomPasswordValidator>();
services.AddTransient<IUserValidator<AppUser>, CustomUserValidator>();
services.AddAuthorization(opts => {
opts.AddPolicy("DCUsers", policy => {
policy.RequireRole("Users");
policy.RequireClaim(ClaimTypes.StateOrProvince, "DC");
});
});
services.AddDbContext<AppIdentityDbContext>(options =>
options.UseSqlServer(
Configuration["Data:SportStoreIdentity:ConnectionString"]));
services.AddIdentity<AppUser, IdentityRole>(opts => {
opts.User.RequireUniqueEmail = true;
opts.Password.RequiredLength = 6;
opts.Password.RequireNonAlphanumeric = false;
opts.Password.RequireLowercase = false;
opts.Password.RequireUppercase = false;
opts.Password.RequireDigit = false;
}).AddEntityFrameworkStores<AppIdentityDbContext>();
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseIdentity();
app.UseClaimsTransformation(LocationClaimsProvider.AddClaims);
app.UseMvcWithDefaultRoute();
AppIdentityDbContext.CreateAdminAccount(app.ApplicationServices,
Configuration).Wait();
}
}
}
```

`AddAuthorization`方法设置授权策略，并提供一个`AuthorizationOptions`对象，该对象定义了表 30-7 中描述的成员。

**表 30-7. `AuthorizationOptions`类定义的成员**

| 名称 | 描述 |
| --- | --- |
| `DefaultPolicy` | 此属性返回默认授权策略，当`Authorize`属性不带任何参数应用时使用。默认情况下，此策略检查用户是否已通过身份验证。 |
| `AddPolicy(name, expression)` | 此方法用于定义新策略，如下文所述。 |

策略使用`AddPolicy`方法定义，该方法使用一个 lambda 表达式，该表达式对`AuthorizationPolicyBuilder`对象进行操作，以逐步构建策略，使用表 30-8 中描述的方法。

**表 30-8. `AuthorizationPolicyBuilder`类定义的选择方法**

| 名称 | 描述 |
| --- | --- |
| `RequireAuthenticatedUser()` | 此方法要求请求与已通过身份验证的用户关联。 |
| `RequireUserName(name)` | 此方法要求请求与指定用户关联。 |
| `RequireClaim(type)` | 此方法要求用户具有指定类型的声明。仅检查声明是否存在，任何值都将被接受。 |
| `RequireClaim(type, values)` | 此方法要求用户具有指定类型且值在指定范围内的声明。值可以表示为逗号分隔的参数或`IEnumerable<string>`。 |
| `RequireRole(roles)` | 此方法要求用户具有角色成员身份。多个角色可以指定为逗号分隔的参数或`IEnumerable<string>`，满足任一角色成员身份即可。 |
| `AddRequirements(requirement)` | 此方法向策略添加自定义要求，如“创建自定义策略要求”部分所述。 |

清单 30-9 中的策略要求用户具有`Users`角色成员身份，并且具有值为`DC`的`StateOrProvince`声明。当有多个要求时，必须满足所有要求才能授予授权。

`AddPolicy`方法的第一个参数是策略的名称，在应用策略时可以通过该名称引用。清单 30-9 中的策略名称为`DCUsers`，这是在`Authorize`属性中用于将策略应用于清单 30-10 中`Home`控制器的名称。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
using Users.Models;
using Microsoft.AspNetCore.Identity;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
namespace Users.Controllers {
public class HomeController : Controller {
private UserManager<AppUser> userManager;
public HomeController(UserManager<AppUser> userMgr) {
userManager = userMgr;
}
[Authorize]
public IActionResult Index() => View(GetData(nameof(Index)));
//[Authorize(Roles = "Users")]
[Authorize(Policy = "DCUsers")]
public IActionResult OtherAction() => View("Index",
GetData(nameof(OtherAction)));
// ...为简洁起见，省略了其他方法...
private Task<AppUser> CurrentUser =>
userManager.FindByNameAsync(HttpContext.User.Identity.Name);
}
}
```

清单 30-10：在 HomeController.cs 文件中应用授权策略

`Policy`属性用于指定将用于保护操作方法的策略名称。结果是，当请求针对`OtherAction`方法时，会对用户拥有的角色和声明执行组合检查。只有`Alice`账户具有正确的角色成员身份和声明组合，您可以通过运行应用程序、以不同用户身份进行身份验证并请求`/Home/OtherAction` URL 来验证。

## 创建自定义策略要求

## 内置要求检查特定值，这是一个很好的起点，但无法处理所有授权场景。例如，如果应禁止某个特定声明值的访问，那么使用内置要求就会变得棘手，因为它们并非为此类检查而设计。

幸运的是，策略系统可以通过自定义要求（实现`IAuthorizationRequirement`接口的类）和自定义授权处理程序（`AuthorizationHandler<T>`类的子类，用于评估给定请求的要求）进行扩展。为了演示，我在`Infrastructure`文件夹中添加了一个名为`BlockUsersRequirement.cs`的文件，并使用它来定义清单 30-11 中所示的自定义要求和处理程序。

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
namespace Users.Infrastructure {
public class BlockUsersRequirement : IAuthorizationRequirement {
public BlockUsersRequirement(params string[] users) {
BlockedUsers = users;
}
public string[] BlockedUsers { get; set; }
}
public class BlockUsersHandler : AuthorizationHandler<BlockUsersRequirement> {
protected override Task HandleRequirementAsync(AuthorizationHandlerContext context,
BlockUsersRequirement requirement) {
if (context.User.Identity != null && context.User.Identity.Name != null
&& !requirement.BlockedUsers
.Any(user => user.Equals(context.User.Identity.Name,
StringComparison.OrdinalIgnoreCase))) {
context.Succeed(requirement);
} else {
context.Fail();
}
return Task.CompletedTask;
}
}
}
```

## 清单 30-11：Infrastructure 文件夹中 BlockUsersRequirement.cs 文件的内容

`BlockUserRequirement`类是需求类，用于指定创建策略所需的数据，在本例中是一个未经授权的用户列表。`BlockUsersHandler`类负责使用需求数据评估授权请求，它派生自`AuthorizationHandler<T>`类，其中`T`是需求类的类型。

当授权系统需要检查对资源的访问权限时，会调用处理程序类上的`Handle`方法。该方法的参数是一个`AuthorizationHandlerContext`对象（其成员定义见表 30-9）以及提供执行检查所需数据的需求对象。

## 表 30-9. 选定的`AuthorizationHandlerContext`成员

| 名称 | 描述 |
| --- | --- |
| `User` | 此属性返回与请求关联的`ClaimsPrincipal`。 |
| `Succeed(requirement)` | 如果请求满足需求，则调用此方法。参数是`Handle`方法接收的`IAuthorizationRequirement`对象。 |
| `Fail()` | 如果请求不满足需求，则调用此方法。 |
| `Resource` | 此属性返回一个对象，用于授权对单个应用程序资源的访问，如“使用策略授权访问资源”部分所述。 |

清单 30-11 中的需求处理程序检查用户名是否在`BlockUsersRequirement`对象提供的禁止列表中，并相应地调用`Succeed`或`Fail`方法。应用自定义需求需要两个配置更改，如清单 30-12 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Hosting;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Users.Models;
using Users.Infrastructure;
using Microsoft.AspNetCore.Identity;
using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;
namespace Users {
public class Startup {
IConfigurationRoot Configuration;
public Startup(IHostingEnvironment env) {
Configuration = new ConfigurationBuilder()
.SetBasePath(env.ContentRootPath)
.AddJsonFile("appsettings.json").Build();
}
public void ConfigureServices(IServiceCollection services) {
services.AddTransient<IPasswordValidator<AppUser>,
CustomPasswordValidator>();
services.AddTransient<IUserValidator<AppUser>, CustomUserValidator>();
services.AddTransient<IAuthorizationHandler, BlockUsersHandler>();
services.AddAuthorization(opts => {
opts.AddPolicy("DCUsers", policy => {
policy.RequireRole("Users");
policy.RequireClaim(ClaimTypes.StateOrProvince, "DC");
});
opts.AddPolicy("NotBob", policy => {
policy.RequireAuthenticatedUser();
policy.AddRequirements(new BlockUsersRequirement("Bob"));
});
});
services.AddDbContext<AppIdentityDbContext>(options =>
options.UseSqlServer(
Configuration["Data:SportStoreIdentity:ConnectionString"]));
services.AddIdentity<AppUser, IdentityRole>(opts => {
opts.User.RequireUniqueEmail = true;
opts.Password.RequiredLength = 6;
opts.Password.RequireNonAlphanumeric = false;
opts.Password.RequireLowercase = false;
opts.Password.RequireUppercase = false;
opts.Password.RequireDigit = false;
}).AddEntityFrameworkStores<AppIdentityDbContext>();
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseIdentity();
app.UseClaimsTransformation(LocationClaimsProvider.AddClaims);
app.UseMvcWithDefaultRoute();
AppIdentityDbContext.CreateAdminAccount(app.ApplicationServices,
Configuration).Wait();
}
}
}
```

## 清单 30-12. 在`Startup.cs`文件中应用自定义授权需求

第一步是将处理程序类作为`IAuthorizationHandler`接口的实现注册到服务提供者。第二步是使用`AddRequirements`方法将自定义需求添加到策略中，如下所示：

```
...
opts.AddPolicy("NotBob", policy => {
policy.RequireAuthenticatedUser();
policy.AddRequirements(new BlockUsersRequirement("Bob"));
});
...
```

结果是一个策略，它要求经过身份验证的用户不是 Bob，并且可以通过指定策略名称，通过`Authorize`属性来应用，如清单 30-13 所示。

```
...
//[Authorize(Roles = "Users")]
[Authorize(Policy = "DCUsers")]
public IActionResult OtherAction() => View("Index", GetData(nameof(OtherAction)));
[Authorize(Policy = "NotBob")]
public IActionResult NotBob() => View("Index", GetData(nameof(NotBob)));
...
```

`清单 30-13. 在`HomeController.cs`文件中应用自定义策略`

如果您以 Bob 身份进行身份验证，将无法访问`/Home/NotBob` URL，但所有其他用户帐户都将被授予访问权限。

## 使用策略授权访问资源

策略也可用于控制对单个资源的访问，这是一个通用术语，指代应用程序使用的任何数据项，并且需要比操作方法级别更精细的管理。作为演示，我在`Models`文件夹中添加了一个名为`ProtectedDocument.cs`的文件，并用它定义了一个表示具有某些所有权属性的文档的类，如清单 30-14 所示。

```
namespace Users.Models {
public class ProtectedDocument {
public string Title { get; set; }
public string Author { get; set; }
public string Editor { get; set; }
}
}
```

`清单 30-14. `Models`文件夹中`ProtectedDocument.cs`文件的内容`

这只是一个真实文档的占位符，关键点是每个文档只能由两个人编辑：作者和编辑者。一个真实的文档需要内容、变更跟踪和许多其他功能，但这对于示例来说已经足够了。我在`Controllers`文件夹中添加了一个名为`DocumentController.cs`的类文件，并用它创建了清单 30-15 中所示的控制器。

```
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Linq;
using Users.Models;
namespace Users.Controllers {
[Authorize]
public class DocumentController : Controller {
private ProtectedDocument[] docs = new ProtectedDocument[] {
new ProtectedDocument { Title = "Q3 Budget", Author = "Alice",
Editor = "Joe"},
new ProtectedDocument { Title = "Project Plan", Author = "Bob",
Editor = "Alice"}
};
public ViewResult Index() => View(docs);
public ViewResult Edit(string title) {
return View("Index", docs.FirstOrDefault(d => d.Title == title));
}
}
}
```

`清单 30-15. `Controllers`文件夹中`DocumentController.cs`文件的内容`

控制器维护一组固定的`ProtectedDocument`对象。`ProtectedDocument`对象在`Index`操作中使用，该操作将所有文档传递给`View`方法；以及`Edit`操作，该操作根据`title`参数选择一个文档。两个操作方法都使用名为`Index.chstml`的视图，我将其添加到一个名为`Views/Document`的新文件夹中，如清单 30-16 所示。

```
@if (Model is IEnumerable<ProtectedDocument>) {
    <h2>Documents (@User?.Identity?.Name)</h2>
    <table>
        <tr><th>Title</th><th>Author</th><th>Editor</th><th></th></tr>
        @foreach (var doc in Model) {
            <tr>
                <td>@doc.Title</td>
                <td>@doc.Author</td>
                <td>@doc.Editor</td>
                <td><a asp-action="Edit" asp-route-title="@doc.Title">Edit</a></td>
            </tr>
        }
    </table>
} else {
    <h2>Editing @Model.Title (@User?.Identity?.Name)</h2>
    <p>Document editing feature would go here...</p>
    <a asp-action="Index">Done</a>
}
<a asp-controller="Home" asp-action="Logout">Logout</a>
```

`清单 30-16. `Views/Document`文件夹中`Index.cshtml`文件的内容`

如果视图模型是 `ProtectedDocument` 对象的序列，则视图会显示一个表格，每个文档占一行，展示作者和编辑者的姓名，以及指向 `Edit` 操作的链接。如果视图模型是单个 `ProtectedDocument`，则视图会显示一些占位内容，用于指示实际应用程序应在此处提供编辑功能。

目前，唯一的授权限制是应用于 `DocumentController` 类的 `Authorize` 特性，这意味着任何用户都可以编辑任何文档，而不仅仅是作者和编辑者。你可以通过运行应用程序、请求 `/Document` URL、以任意应用程序用户身份进行身份验证，并点击文档的“编辑”按钮来验证这一点。例如，图 30-6 显示了用户 `Joe` 正在编辑 `Project Plan` 文档。

![A338050_6_En_30_Fig6_HTML.jpg](img/A338050_6_En_30_Fig6_HTML.jpg)

图 30-6. 编辑文档

## 创建资源授权策略和处理程序

在操作方法级别限制对单个文档的访问比较困难，因为 `Authorize` 特性在调用操作方法之前就会被评估。这意味着授权决策是在检索并检查 `ProtectedDocument` 对象之前做出的，而此时哪些用户应被允许访问文档的详细信息尚未显现。

解决此问题的方法是创建一个知道如何处理 `ProtectedDocument` 对象的授权策略和处理程序，并在操作方法中（一旦用户详细信息显现后）使用它们。为了演示，我在 `Infrastructure` 文件夹中添加了一个名为 `DocumentAuthorization.cs` 的文件，并定义了清单 30-17 中所示的类。

# ASP.NET Core 授权机制示例

## 清单 30-17. `Infrastructure` 文件夹中 `DocumentAuthorization.cs` 文件的内容

```csharp
using System;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Users.Models;

namespace Users.Infrastructure {
    public class DocumentAuthorizationRequirement : IAuthorizationRequirement {
        public bool AllowAuthors { get; set; }
        public bool AllowEditors { get; set; }
    }

    public class DocumentAuthorizationHandler
        : AuthorizationHandler<DocumentAuthorizationRequirement> {
        protected override Task HandleRequirementAsync(AuthorizationHandlerContext context,
            DocumentAuthorizationRequirement requirement) {
            ProtectedDocument doc = context.Resource as ProtectedDocument;
            string user = context.User.Identity.Name;
            StringComparison compare = StringComparison.OrdinalIgnoreCase;

            if (doc != null && user != null &&
                ((requirement.AllowAuthors && doc.Author.Equals(user, compare))
                || (requirement.AllowEditors && doc.Editor.Equals(user, compare)))) {
                context.Succeed(requirement);
            } else {
                context.Fail();
            }
            return Task.CompletedTask;
        }
    }
}
```

`AuthorizationHandlerContext` 对象提供了一个 `Resource` 属性，该属性允许访问一个可被检查以进行授权的对象。`DocumentAuthorizationHandler` 类会检查 `Resource` 属性是否为 `ProtectedDocument` 对象，如果是，则检查当前用户是否为作者或编辑者，以及 `DocumentAuthorizationRequirement` 对象是否允许编辑者或作者访问该文档。

## 清单 30-18. 在 `Startup.cs` 文件中注册处理程序并定义策略

在清单 30-18 中，我将 `DocumentAuthorizationHandler` 类注册为 `DocumentAuthorizationRequirement` 需求的处理程序，并定义了一个包含此需求的策略。

```csharp
...
public void ConfigureServices(IServiceCollection services) {
    services.AddTransient<IPasswordValidator<AppUser>,
        CustomPasswordValidator>();
    services.AddTransient<IUserValidator<AppUser>, CustomUserValidator>();
    services.AddTransient<IAuthorizationHandler,
        BlockUsersHandler>();
    services.AddTransient<IAuthorizationHandler,
        DocumentAuthorizationHandler>();

    services.AddAuthorization(opts => {
        opts.AddPolicy("DCUsers", policy => {
            policy.RequireRole("Users");
            policy.RequireClaim(ClaimTypes.StateOrProvince, "DC");
        });
        opts.AddPolicy("NotBob", policy => {
            policy.RequireAuthenticatedUser();
            policy.AddRequirements(new BlockUsersRequirement("Bob"));
        });
        opts.AddPolicy("AuthorsAndEditors", policy => {
            policy.AddRequirements(new DocumentAuthorizationRequirement {
                AllowAuthors = true,
                AllowEditors = true
            });
        });
    });

    services.AddDbContext<AppIdentityDbContext>(options =>
        options.UseSqlServer(
            Configuration["Data:SportStoreIdentity:ConnectionString"]));

    services.AddIdentity<AppUser, IdentityRole>(opts => {
        opts.User.RequireUniqueEmail = true;
        opts.Password.RequiredLength = 6;
        opts.Password.RequireNonAlphanumeric = false;
        opts.Password.RequireLowercase = false;
        opts.Password.RequireUppercase = false;
        opts.Password.RequireDigit = false;
    }).AddEntityFrameworkStores<AppIdentityDbContext>();

    services.AddMvc();
}
...
```

## 清单 30-19. 在 `DocumentController.cs` 文件中应用授权策略

最后一步是在操作方法中应用授权策略，如清单 30-19 所示。

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Linq;
using Users.Models;
using System.Threading.Tasks;

namespace Users.Controllers {
    [Authorize]
    public class DocumentController : Controller {
        private ProtectedDocument[] docs = new ProtectedDocument[] {
            new ProtectedDocument { Title = "Q3 Budget", Author = "Alice",
                Editor = "Joe"},
            new ProtectedDocument { Title = "Project Plan", Author = "Bob",
                Editor = "Alice"}
        };

        private IAuthorizationService authService;

        public DocumentController(IAuthorizationService auth) {
            authService = auth;
        }

        public ViewResult Index() => View(docs);

        public async Task<ViewResult> Edit(string title) {
            ProtectedDocument doc = docs.FirstOrDefault(d => d.Title == title);
            bool authorized = await authService.AuthorizeAsync(User,
                doc, "AuthorsAndEditors");
            if (authorized) {
                return View("Index", doc);
            } else {
                return new ChallengeResult();
            }
        }
    }
}
```

控制器构造函数定义了一个 `IAuthorizationService` 参数，该参数提供了可用于评估授权策略的方法，并通过依赖注入进行解析。在 `Edit` 方法中，我调用了 `AuthorizeAsync` 方法，传入了当前用户、`ProtectedDocument` 对象以及我想要应用的策略名称。如果 `AuthorizeAsync` 方法返回 `true`，则授权通过，并调用 `View` 方法。如果返回 `false`，则存在授权问题，我会返回一个 `ChallengeResult` 对象（如第 17 章所述），该对象会告知 MVC 发生了授权失败。

你可以通过运行应用程序并以不同用户身份进行身份验证，请求 `/Document` URL 来查看效果。例如，如果你以 `Joe` 身份进行身份验证，那么你将能够编辑预算文档，但不能编辑项目计划。