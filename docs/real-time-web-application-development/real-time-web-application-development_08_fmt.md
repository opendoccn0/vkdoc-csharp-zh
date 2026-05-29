# 9. 使用视图组件创建区域和导航

Web 应用程序的开发通常起步缓慢，功能有限且交付物固定。但随着时间推移，越来越多的功能需求出现，模块之间需要集成，技术组件的复杂性也随之增加。随着代码及其复杂性的不断增长，项目可能会遇到代码可维护性和版本控制方面的问题。一个推荐的做法是在整个代码库中拥有合理的代码结构，并对功能和技术组件进行分离。

ASP.NET MVC 区域用于将基于相关功能的代码组织到不同的物理文件夹和命名空间中。在一个区域中，所有逻辑组件（例如模型、控制器和视图）都保存在不同的文件夹中，并且所有相关组件使用相同的命名空间。对于我们的汽车服务中心应用程序，我们将为用户账户管理、服务请求和配置相关页面创建独立的区域。

在应用程序代码被分离到不同区域后，任何应用程序的下一个最大挑战是提供整个站点内简单且无缝的导航。提供良好导航流程的复杂性与系统支持的用户角色以及整体功能（模块和子模块）直接相关。在本章中，我们将通过使用 ASP.NET Core 的视图组件，为汽车服务中心的安全页面开发一个可重用的导航组件。

ASP.NET Core 对捆绑和压缩提供了良好的支持，这些技术用于提高 Web 应用程序的页面加载性能。捆绑将多个文件合并为一个文件，而压缩则对 JS 和 CSS 脚本执行优化。在本章中，我们将为汽车服务中心启用捆绑和压缩优化。

**注意**

本章我的主要意图是向您展示如何在开发过程中处理项目结构变更。通常，区域应在架构设计阶段实现。我特意推迟了区域的实现，以演示在开发时进行设计变更。

## 为汽车服务中心应用程序实现区域

在本节中，我们将使用 ASP.NET Core 的区域功能来分离汽车服务中心应用程序的代码。我们将把整个应用程序代码归类到以下模块中：

*   **用户账户管理**：此模块将包含与汽车服务中心用户（例如服务工程师）相关的所有代码工件。

*   **服务请求**：此模块将包含与管理服务请求以及客户与服务工程师之间沟通相关的所有代码。

*   **配置**：所有与配置相关的屏幕（例如 `MasterData`）将放在此模块中。

区域主要用于代码分离，但同时我们应注意避免为了达到分离目的而重复代码。例如，错误控制器是所有模块共有的，因此该控制器及其关联视图的理想位置仍然是公共的 `Controllers and Views` 文件夹。以下是为汽车服务中心应用程序创建区域时需要记住的关键点：

*   匿名页面和公共用户身份验证页面（例如登录和重置密码）不包含在区域中。

*   公共类型（例如，与用户账户管理相关的视图模型）不包含在区域中。

*   基类控制器和匿名控制器不包含在区域中。

*   跨模块共享的视图不包含在区域中。

*   服务请求模块将在第 10 章和第 11 章中开发。

创建一个名为 `Areas` 的新文件夹，然后在 `Areas` 内部创建三个以模块命名的子文件夹：`Accounts`、`ServiceRequests` 和 `Configuration`。在所有模块中创建 `Controllers`、`Models` 和 `Views` 文件夹，如图 9-1 所示。

![A448765_1_En_9_Fig1_HTML.jpg](img/A448765_1_En_9_Fig1_HTML.jpg)

图 9-1.

汽车服务中心应用程序的区域文件夹结构

**注意**

在汽车服务中心应用程序中，我们没有使用 `Manage` 控制器及其相关的视图和模型。请删除该控制器及其相关工件。

从 `_ViewImports.cshtml` 文件中移除 `ManageViewModels` 引用。

首先，我们将专注于配置模块。将 `MasterData` 控制器剪切并粘贴到 `Configuration` 区域下的 `Controllers` 子文件夹中。更改命名空间，如清单 9-1 所示。

```
namespace ASC.Web.Areas.Configuration.Controllers
```

清单 9-1.

配置命名空间

使用 `Area` 特性装饰 `MasterDataController`，如清单 9-2 所示。

```
[Area("Configuration")]
[Authorize(Roles = "Admin")]
public class MasterDataController : BaseController
```

清单 9-2.

配置模块的区域特性

确保将 `MasterData` 视图模型（包括 `MappingProfile`）复制到 `Configuration` 区域的 `Models` 文件夹中，并更改所有主数据模型的命名空间，如清单 9-3 所示。

```
namespace ASC.Web.Areas.Configuration.Models
```

清单 9-3.

配置模型命名空间

**注意**

在移动代码时，我们将需要通过包含 `using` 语句来解决某些依赖关系，或者在某些情况下，移除旧的 `using` 语句。本书不详细说明如何解决这些依赖关系。大多数依赖关系可以通过按 `Ctrl+句点 (.)` 快捷键，然后选择适当的解决方案来解决。

将 `MasterData` 控制器视图从 `Views/MasterData` 文件夹移动到 `Configuration/Views` 文件夹。确保在每个视图中更改模型的完全限定名称（`ASC.Web.Areas.Configuration.Models`），以反映模型的新命名空间变更。将 `_ViewImports.cshtml` 复制到 `Configuration/Views` 文件夹的根目录。

**注意**

在 `MasterValues` 视图中需要做一处更改，我们在此通过 Microsoft Excel 文件批量上传数据。不要像 `/MasterData/UploadExcel` 这样硬编码 URL，而是将其改为 `@Url.Action("UploadExcel", "MasterData")`。

在进行路由更改之前，请先生成整个 `ASC.Web` 项目，确保没有编译错误。

我们需要在 `Startup` 类的 `Configure` 方法中的路由模板里包含区域，如代码清单 9-4 所示。这里创建了一个新路由，如果存在区域名称，则将其保留在路由中。

```
app.UseMvc(routes =>
{
routes.MapRoute(name: "areaRoute",
template: "{area:exists}/{controller=Home}/{action=Index}");
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
```

代码清单 9-4.

路由配置

文件夹结构应如图 9-2 所示。

![A448765_1_En_9_Fig2_HTML.jpg](img/A448765_1_En_9_Fig2_HTML.jpg)

图 9-2.

Configuration 区域的文件夹结构

运行应用程序。你应该会像往常一样看到主页，没有任何错误。

现在，我们将与服务工程师和客户相关的代码工件移动到 Accounts 模块。将 `ProfileViewModel`、`CustomerRegistrationViewModel`、`CustomersViewModel`、`ServiceEngineerRegistrationViewModel` 和 `ServiceEngineerViewModel` 模型从 `Models/AccountViewModels` 文件夹移动到 `Areas/Accounts/Models` 文件夹。更改模型的命名空间，如代码清单 9-5 所示。

```
namespace ASC.Web.Areas.Accounts.Models
```

代码清单 9-5.

Accounts 命名空间

在 `Accounts/Controllers` 文件夹中创建一个名为 `AccountController` 的新控制器。使用 `Area` 特性装饰该控制器，并传递相关的区域名称（在本例中为 `Account`）。注入依赖项（例如 `UserManager`），如代码清单 9-6 所示。

从旧的 account 控制器中提取所有与个人资料、客户和服务工程师相关的操作，并将它们放置在新创建的控制器中。

**注意**

应用程序启动时就存在的 account 控制器将用于通用功能，例如登录、注销和重置密码。新创建的 account 控制器将用于对客户、服务工程师和个人资料执行操作。

```
using ASC.Models.BaseTypes;
using ASC.Utilities;
using ASC.Web.Areas.Accounts.Models;
using ASC.Web.Controllers;
using ASC.Web.Models;
using ASC.Web.Services;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Options;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace ASC.Web.Areas.Accounts.Controllers
{
    [Authorize]
    [Area("Account")]
    public class AccountController: BaseController
    {
        private readonly UserManager _userManager;
        private readonly SignInManager _signInManager;
        private readonly IEmailSender _emailSender;

        public AccountController(
            UserManager userManager,
            SignInManager signInManager,
            IOptions identityCookieOptions,
            IEmailSender emailSender)
        {
            _userManager = userManager;
            _signInManager = signInManager;
            _emailSender = emailSender;
        }

        [HttpGet]
        [Authorize(Roles = "Admin")]
        public async Task ServiceEngineers()
        {
            // 为简洁起见，代码已删除。此代码从另一个 AccountController 移来。
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        [Authorize(Roles = "Admin")]
        public async Task ServiceEngineers(ServiceEngineerViewModel serviceEngineer)
        {
            // 为简洁起见，代码已删除。此代码从另一个 AccountController 移来。
        }

        [HttpGet]
        [Authorize(Roles = "Admin")]
        public async Task Customers()
        {
            // 为简洁起见，代码已删除。此代码从另一个 AccountController 移来。
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        [Authorize(Roles = "Admin")]
        public async Task Customers(CustomersViewModel customer)
        {
            // 为简洁起见，代码已删除。此代码从另一个 AccountController 移来。
        }

        [HttpGet]
        public async Task Profile()
        {
            // 为简洁起见，代码已删除。此代码从另一个 AccountController 移来。
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public async Task Profile(ProfileViewModel profile)
        {
            // 为简洁起见，代码已删除。此代码从另一个 AccountController 移来。
        }

        private void AddErrors(IdentityResult result)
        {
            // 为简洁起见，代码已删除。此代码从另一个 AccountController 移来。
        }
    }
}
```

代码清单 9-6. Account 模块控制器

在 `Accounts/Views` 文件夹下创建一个 `Accounts` 文件夹。将 `Profile`、`Customers` 和 `Service Engineers` 视图从普通的 `Views` 文件夹复制到 `Accounts/Views/Account` 文件夹。将模型的命名空间更改为 `ASC.Web.Areas.Accounts.Models`。将 `_ViewImports.cshtml` 复制到 `Accounts/Views` 文件夹的根目录。`Accounts` 区域应如图 9-3 所示。

![A448765_1_En_9_Fig3_HTML.jpg](img/A448765_1_En_9_Fig3_HTML.jpg)

图 9-3. Accounts 区域的文件夹结构

最后，我们将与仪表板相关的代码移动到 `ServiceRequests` 模块。我们必须将仪表板控制器移动到 `ServiceRequests/Controllers` 文件夹。使用 `Area` 特性装饰该控制器，并传递相关的区域名称（在本例中为 `ServiceRequests`）。更改仪表板控制器上的命名空间，如代码清单 9-7 所示。

```
namespace ASC.Web.Areas.ServiceRequests.Controllers
```

代码清单 9-7. ServiceRequests 命名空间

将 `Dashboard` 视图从 `Views/Dashboard` 文件夹移动到 `ServiceRequests/Views/Dashboard` 文件夹。将 `_ViewImports.cshtml` 复制到 `ServiceRequests/Views` 文件夹的根目录。`ServiceRequests` 区域应如图 9-4 所示。

![A448765_1_En_9_Fig4_HTML.jpg](img/A448765_1_En_9_Fig4_HTML.jpg)

图 9-4. ServiceRequests 区域的文件夹结构

由于我们已经将 `Dashboard` 移到了 `ServiceRequests` 区域，我们需要通过将区域包含在路由中来处理来自不同控制器到此操作的重定向。打开两个 account 控制器，找到所有将请求重定向到 `Dashboard` 控制器的 `Dashboard` 操作的位置，并将其替换为代码清单 9-8 中所示的代码。

```
return RedirectToAction("Dashboard", "Dashboard", new { Area = "ServiceRequests" });
```

代码清单 9-8. 重定向到 Dashboard 操作

我们需要做的最后一个更改是通过在锚点标签中包含区域来修复左侧导航栏中的损坏链接，如代码清单 9-9 所示。

```
@currentUser.Name
@currentUser.Email

dashboardDashboard

User Administrationsupervisor_account

Customersaccount_box
Service Engineersperson_add

perm_data_settingService Requests
messageService Notifications
inboxPromotions

Master Dataperm_data_setting

Master Keysdata_usage
Master Valuessettings_system_daydream

Settingssettings

Profilesystem_update_alt
Reset Passwordlock_outline

exit_to_appLogout
```

代码清单 9-9. 通过包含区域更新后的左侧导航

`Logout` 和 `Reset Password` 表单标签已损坏，需要作为升级区域的一部分进行修复。打开 `_SecureLayout.cshtml` 并更新表单标签，如代码清单 9-10 所示。

```
```

代码清单 9-10. 注销和重置密码表单标签中的区域配置

运行应用程序并测试我们迄今为止开发的所有功能。一切应该无缝运行，没有错误。

## 创建动态 JSON 驱动的导航菜单

在本节中，我们将为汽车服务中心应用程序创建一个动态的左侧导航菜单。到目前为止，我们一直使用静态的左侧菜单，其菜单项预定义在 `_SecureLayout.cshtml` 中。虽然这种方法对于只有几个页面的小型应用程序来说效果不错，但对于大型应用程序则行不通，因为基于登录用户角色的导航需求会变得复杂。

对于我们的汽车服务中心应用程序，我们拥有诸如“主数据”和“用户管理”等模块，这些模块应仅对管理员用户开放。非管理员角色的用户不应在导航中看到这些模块。我们将使用 ASP.NET Core 的视图组件功能来构建一个支持用户访问级别的动态左侧导航菜单。我们将使用一个 JSON 文件来存储所有菜单项的配置及其用户访问映射。

首先，您将了解 ASP.NET Core 中的视图组件。这些组件主要用于通过利用关注点分离原则来实现可重用的视图代码。视图组件可以被视为传统的 ASP.NET MVC 分部视图，但它们在数据绑定和可测试性方面具有显著优势。以下是视图组件的关键特性：

*   视图组件可以拥有自己的业务逻辑和参数。

*   它们不依赖于模型绑定，而仅依赖于我们传递给它们的数据。

*   它们易于测试。

*   视图组件可以以块的形式呈现，而不是作为整个响应。

我们将创建一个 `Navigation.json` 文件（使用任何文本编辑器），如代码清单 9-11 所示。然后，我们将在 `ASC.Web` 项目中创建一个名为 `Navigation` 的文件夹，并将 `Navigation.json` 文件放入其中。

**注意**

我们将使用 `ASC.Web` 项目的导航文件夹来存放 JSON 导航菜单项的配置。但我们将使用 `ASC.Utilities` 项目来存放所有与导航相关的代码工件。这样，可以轻松地在多个项目之间共享和重用代码。此外，如果将来想要更新任何导航菜单项，我们只需编辑 `Navigation.json` 文件，更改将自动反映在 Web 界面上。

```json
{
"MenuItems": [
{
"DisplayName": "仪表盘",
"MaterialIcon": "dashboard",
"Link": "/ServiceRequests/Dashboard/Dashboard",
"IsNested": false,
"Sequence": 1,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": []
},
{
"DisplayName": "用户管理",
"MaterialIcon": "supervisor_account",
"Link": "",
"IsNested": true,
"Sequence": 2,
"UserRoles": [ "Admin" ],
"NestedItems": [
{
"DisplayName": "客户",
"MaterialIcon": "account_box",
"Link": "/Accounts/Account/Customers",
"IsNested": false,
"Sequence": 1,
"UserRoles": [ "Admin" ],
"NestedItems": []
},
{
"DisplayName": "服务工程师",
"MaterialIcon": "person_add",
"Link": "/Accounts/Account/ServiceEngineers",
"IsNested": false,
"Sequence": 2,
"UserRoles": [ "Admin" ],
"NestedItems": []
}
]
},
{
"DisplayName": "服务请求",
"MaterialIcon": "perm_data_setting",
"Link": "/ServiceRequests/Dashboard/Dashboard",
"IsNested": false,
"Sequence": 3,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": []
},
{
"DisplayName": "服务通知",
"MaterialIcon": "message",
"Link": "/ServiceRequests/Dashboard/Dashboard",
"IsNested": false,
"Sequence": 4,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": []
},
{
"DisplayName": "促销活动",
"MaterialIcon": "inbox",
"Link": "/ServiceRequests/Dashboard/Dashboard",
"IsNested": false,
"Sequence": 5,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": []
},
{
"DisplayName": "主数据",
"MaterialIcon": "perm_data_setting",
"Link": "",
"IsNested": true,
"Sequence": 6,
"UserRoles": [ "Admin" ],
"NestedItems": [
{
"DisplayName": "主键",
"MaterialIcon": "data_usage",
"Link": "/Configuration/MasterData/MasterKeys",
"IsNested": false,
"Sequence": 1,
"UserRoles": [ "Admin" ],
"NestedItems": []
},
{
"DisplayName": "主值",
"MaterialIcon": "settings_system_daydream",
"Link": "/Configuration/MasterData/MasterValues",
"IsNested": false,
"Sequence": 2,
"UserRoles": [ "Admin" ],
"NestedItems": []
}
]
},
{
"DisplayName": "设置",
"MaterialIcon": "settings",
"Link": "",
"IsNested": true,
"Sequence": 7,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": [
{
"DisplayName": "个人资料",
"MaterialIcon": "system_update_alt",
"Link": "/Accounts/Account/Profile",
"IsNested": false,
"Sequence": 1,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": []
},
{
"DisplayName": "重置密码",
"MaterialIcon": "lock_outline",
"Link": "#!",
"IsNested": false,
"Sequence": 2,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": []
}
]
},
{
"DisplayName": "退出登录",
"MaterialIcon": "exit_to_app",
"Link": "#!",
"IsNested": false,
"Sequence": 8,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": []
}
]
}
```

代码清单 9-11. `Navigation.json` 文件

`Navigation.json` 的内容将包含所有菜单项及其关联信息。每个导航菜单项具有以下属性：

*   `DisplayName`：需要在用户界面上显示的文本。

*   `MaterialIcon`：需要与显示名称一起显示的 Material Design 图标。

*   `Link`：菜单项应重定向到的 URL。

*   `IsNested`：此属性指示当前菜单项是否包含子菜单项。在我们即将设计的处理逻辑中，如果某个菜单项包含子菜单项，则父项的 URL 链接将被忽略。

*   `Sequence`：菜单项在整个菜单中的显示顺序。

*   `UserRoles`：允许查看当前菜单项的用户角色。

*   `NestedItems`：如果 `IsNested` 为 `True`，则子导航菜单项将存储在此数组中。每个子导航项将共享与任何顶级菜单项相同的结构。

确保将 `Navigation.json` 文件属性的“输出目录内容”设置为“始终复制”（在 Visual Studio 中右键单击该文件并选择“属性”），如图 9-5 所示。

![A448765_1_En_9_Fig5_HTML.jpg](img/A448765_1_En_9_Fig5_HTML.jpg)

图 9-5. 将 `Navigation.json` 文件的“内容”选项设置为“始终复制”

在 `ASC.Utilities` 项目中创建一个名为 `Navigation` 的新文件夹。在此 `Navigation` 文件夹中创建一个名为 `NavigationModels` 的新类。我们将创建一个与 JSON 结构相似的 `NavigationMenuItem` 类，如代码清单 9-12 所示。`NavigationMenu` 类将包含一个 `NavigationMenuItem` 实例的列表。

```csharp
using System.Collections.Generic;
namespace ASC.Utilities.Navigation
{
    public class NavigationMenu
    {
        public List<NavigationMenuItem> MenuItems { get; set; }
    }
    public class NavigationMenuItem
    {
        public string DisplayName { get; set; }
        public string MaterialIcon { get; set; }
        public string Link { get; set; }
        public bool IsNested { get; set; }
        public int Sequence { get; set; }
        public List<string> UserRoles { get; set; }
        public List<NavigationMenuItem> NestedItems { get; set; }
    }
}
```

代码清单 9-12. 导航模型

现在，在 `ASC.Web` 项目中，我们将创建 `INavigationCacheOperations` 接口及其相关实现，如代码清单 9-13 所示。在应用程序首次启动时，我们将调用 `CreateNavigationCacheAsync` 方法来获取 `Navigation.json` 字符串并将其存储在 Redis 缓存中。然后，在页面间导航时，我们将不再反复从 JSON 文件读取导航配置，而是从 Redis 缓存中获取 JSON 字符串，进行反序列化，并在菜单视图组件（我们即将创建）中使用它。

```csharp
using ASC.Utilities.Navigation;
using Microsoft.Extensions.Caching.Distributed;
using Newtonsoft.Json;
using System.IO;
using System.Threading.Tasks;
namespace ASC.Web.Data
{
    public interface INavigationCacheOperations
    {
        Task GetNavigationCacheAsync();
        Task CreateNavigationCacheAsync();
    }
    public class NavigationCacheOperations : INavigationCacheOperations
    {
        private readonly IDistributedCache _cache;
        private readonly string NavigationCacheName = "NavigationCache";
        public NavigationCacheOperations(IDistributedCache cache)
        {
            _cache = cache;
        }
        public async Task CreateNavigationCacheAsync()
        {
            await _cache.SetStringAsync(NavigationCacheName, File.ReadAllText("Navigation/Navigation.json"));
        }
        public async Task GetNavigationCacheAsync()
        {
            return JsonConvert.DeserializeObject(await _cache.GetStringAsync(NavigationCacheName));
        }
    }
}
```

代码清单 9-13. 导航缓存

在 `Startup` 类的 `ConfigureServices` 方法中解析 `INavigationCacheOperations` 依赖项，如代码清单 9-14 所示。

```csharp
services.AddSingleton<INavigationCacheOperations, NavigationCacheOperations>();
```

代码清单 9-14. 解析 `INavigationCacheOperations` 的依赖项

我们将从 `Startup` 类的 `Configure` 方法中调用 `CreateNavigationCacheAsync` 方法，如代码清单 9-15 所示。

```csharp
public async void Configure(IApplicationBuilder app,
    IHostingEnvironment env,
    ILoggerFactory loggerFactory,
    IIdentitySeed storageSeed,
    IMasterDataCacheOperations masterDataCacheOperations,
    ILogDataOperations logDataOperations,
    INavigationCacheOperations navigationCacheOperations,
    IUnitOfWork unitOfWork)
{
    loggerFactory.AddConsole();
    // 配置 Azure Logger 以记录除 ASP.NET Core 默认生成事件之外的所有事件。
    loggerFactory.AddAzureTableStorageLog(logDataOperations,
        (categoryName, logLevel) => !categoryName.Contains("Microsoft") && logLevel >= LogLevel.Information);
    if (env.IsDevelopment())
    {
        // app.UseDeveloperExceptionPage();
        // app.UseDatabaseErrorPage();
        app.UseBrowserLink();
    }
    else
    {
        // app.UseExceptionHandler("/Home/Error");
    }
    app.UseStatusCodePagesWithRedirects("/Home/Error/{0}");
    app.UseSession();
    app.UseStaticFiles();
    app.UseIdentity();
    app.UseGoogleAuthentication(new GoogleOptions()
    {
        ClientId = Configuration["Google:Identity:ClientId"],
        ClientSecret = Configuration["Google:Identity:ClientSecret"]
    });
    app.UseMvc(routes =>
    {
        routes.MapRoute(
            name: "areaRoute",
            template: "{area:exists}/{controller=Home}/{action=Index}");
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });
    await storageSeed.Seed(app.ApplicationServices.GetService<IUserRepository>(),
        app.ApplicationServices.GetService<IRoleRepository>(),
        app.ApplicationServices.GetService<IUnitOfWork>());
    var models = Assembly.Load(new AssemblyName("ASC.Models")).GetTypes().Where(type => type.Namespace == "ASC.Models.Models");
    foreach (var model in models)
    {
        var repositoryInstance = Activator.CreateInstance(typeof(Repository<>).MakeGenericType(model), unitOfWork);
        MethodInfo method = typeof(Repository<>).MakeGenericType(model).GetMethod("CreateTableAsync");
        method.Invoke(repositoryInstance, new object[0]);
    }
    await masterDataCacheOperations.CreateMasterDataCacheAsync();
    await navigationCacheOperations.CreateNavigationCacheAsync();
}
```

代码清单 9-15. 在 `Startup` 类中创建导航缓存

现在我们将开始构建导航视图组件。首先，我们需要将`Microsoft.AspNetCore.Mvc` NuGet 包安装到`ASC.Utilities`项目中，如图 9-6 所示。

![A448765_1_En_9_Fig6_HTML.jpg](img/A448765_1_En_9_Fig6_HTML.jpg)

图 9-6.

将`Microsoft.AspNetCore.Mvc` NuGet 包安装到`ASC.Utilities`项目

在`ASC.Utilities`项目的`Navigation`文件夹下创建一个名为`LeftNavigationViewComponent`的类，如代码清单 9-16 所示。此类将继承 ASP.NET Core 的`ViewComponent`类，该类用于创建视图组件。`ViewComponent`使用`Invoke`方法处理业务逻辑；在我们的案例中，此方法接受一个`NavigationMenu`实例，并通过按升序对菜单项进行排序，返回一个对应于左侧导航的视图。`ASC.Utilities.Navigation.LeftNavigation`用作左侧导航视图组件的唯一名称。

```
using Microsoft.AspNetCore.Mvc;
using System.Linq;
namespace ASC.Utilities.Navigation
{
[ViewComponent(Name = "ASC.Utilities.Navigation.LeftNavigation")]
public class LeftNavigationViewComponent : ViewComponent
{
public IViewComponentResult Invoke(NavigationMenu menu)
{
menu.MenuItems = menu.MenuItems.OrderBy(p => p.Sequence).ToList();
return View(menu);
}
}
}
```

代码清单 9-16.

左侧导航视图组件

我们必须在`ASC.Utilities`项目的`Views/Shared/Components/LeftNavigation`下创建一个名为`Default.cshtml`的视图，如图 9-7 所示。由于项目类型是类库，我们无法选择将`cshtml`添加到项目中；我们必须创建一个扩展名为`cshtml`的物理文件，并将其包含在项目中。

![A448765_1_En_9_Fig7_HTML.jpg](img/A448765_1_En_9_Fig7_HTML.jpg)

图 9-7.

`ASC.Utilities`项目中的`Default.cshtml`文件

`Default.cshtml`将被`LeftNavigation`用于渲染左侧导航菜单项。

注意

由于`ASC.Utilities`是一个类库项目，默认情况下我们无法获得 Razor 视图的 IntelliSense。根据微软的说法，此功能仅从 Visual Studio 2017 Update 3 Preview 2 开始支持（[`https://github.com/aspnet/Razor/issues/1136`](https://github.com/aspnet/Razor/issues/1136)）。我们必须仔细构建视图，确保没有任何错误。

将`Default.cshtml`作为嵌入资源包含在`ASC.Utilities`项目中，如图 9-8 所示，以便`ASC.Web`项目能够使用左侧导航视图组件及其关联的视图。

![A448765_1_En_9_Fig8_HTML.jpg](img/A448765_1_En_9_Fig8_HTML.jpg)

图 9-8.

将`Default.cshtml`作为嵌入资源包含

`Default.cshtml`的 HTML 结构很简单，如代码清单 9-17 所示。我们将遍历每个菜单项，并检查当前登录用户的角色是否有权查看该菜单项。如果没有权限，则继续处理下一个菜单项。对于每个菜单项，如果它包含嵌套的子菜单项，我们将显示一个父菜单项的无序列表，并将子菜单项作为锚点插入到相应的列表项中（仅在检查用户访问权限之后）。如果菜单项没有嵌套，我们将渲染一个包含锚点标签的列表项。为了区分每个菜单项，我们将根据显示名称为锚点标签分配不同的 ID。

```
@using Microsoft.AspNetCore.Http
@using ASC.Utilities
@model ASC.Utilities.Navigation.NavigationMenu
@inject IHttpContextAccessor UserHttpContext
@{
var currentUser = UserHttpContext.HttpContext.User.GetCurrentUserDetails();
}
@foreach (var menuItem in Model.MenuItems)
{
if (currentUser.Roles.Intersect(menuItem.UserRoles).Any())
{
if (menuItem.IsNested)
{

@menuItem.DisplayName@menuItem.MaterialIcon

@foreach (var subMenuItem in menuItem.NestedItems.OrderBy(p => p.Sequence).ToList())
{
if (currentUser.Roles.Intersect(subMenuItem.UserRoles).Any())
{
@subMenuItem.DisplayName@subMenuItem.MaterialIcon
}
}

}
else
{

@menuItem.MaterialIcon@menuItem.DisplayName

}
}
}
```

代码清单 9-17.

左侧导航菜单 HTML

要使用左侧导航视图组件，我们需要在`ASC.Web`项目中安装`Microsoft.Extensions.FileProviders.Embedded` NuGet 包，如图 9-9 所示。

![A448765_1_En_9_Fig9_HTML.jpg](img/A448765_1_En_9_Fig9_HTML.jpg)

图 9-9.

在`ASC.Web`项目中安装`Microsoft.Extensions.FileProviders.Embedded` NuGet 包

现在，我们需要配置 Razor 视图引擎，使其支持外部类库中的嵌入资源视图。我们需要在`Startup`类的`ConfigureServices`方法中创建一个新的`EmbeddedFileProvider`实例。该`EmbeddedFileProvider`实例将与`ASC.Utilities`命名空间关联，并应作为`FileProviders`之一添加到 Razor 视图引擎中，如代码清单 9-18 所示。

```
public void ConfigureServices(IServiceCollection services)
{
// 为简洁起见，省略了部分代码
services.AddSession();
services
.AddMvc(o => { o.Filters.Add(typeof(CustomExceptionFilter)); })
.AddJsonOptions(options => options.SerializerSettings.ContractResolver = new DefaultContractResolver());
services.AddAutoMapper();
// 添加对 ASC.Utilities 项目中嵌入视图的支持。
var assembly = typeof(ASC.Utilities.Navigation.LeftNavigationViewComponent).GetTypeInfo().Assembly;
var embeddedFileProvider = new EmbeddedFileProvider(assembly, "ASC.Utilities");
services.Configure(options =>
{
options.FileProviders.Add(embeddedFileProvider);
});
// 添加应用程序服务。
services.AddTransient();
// 为简洁起见，省略了部分代码。
}
```

代码清单 9-18.

添加对嵌入视图的支持

最后，我们将在`_SecureLayout.cshtml`中渲染视图组件，如代码清单 9-19 所示。

```
@currentUser.Name
@currentUser.Email

@await Component.InvokeAsync("ASC.Utilities.Navigation.LeftNavigation", await navigationCache.GetNavigationCacheAsync())
```

代码清单 9-19. 渲染左侧导航视图组件

运行应用程序，并以管理员身份登录进入仪表板。您应该会看到左侧导航菜单，如图 9-10 所示。

![A448765_1_En_9_Fig10_HTML.jpg](img/A448765_1_En_9_Fig10_HTML.jpg)

图 9-10. 管理员登录后的左侧菜单导航

现在，以服务工程师身份登录。您应该会看到如图 9-11 所示的左侧导航菜单。

![A448765_1_En_9_Fig11_HTML.jpg](img/A448765_1_En_9_Fig11_HTML.jpg)

图 9-11. 服务工程师登录后的左侧导航菜单

## 使用捆绑与压缩技术

捆绑与压缩技术主要用于提升 Web 应用程序的页面加载性能。捆绑将多个文件合并为单个文件，而压缩则对 JS 和 CSS 脚本执行优化（例如，删除不必要的空白和注释，以及重命名变量）。借助捆绑与压缩，我们实现了以下关键改进：

*   减少了对服务器请求 JavaScript 和样式表的次数
*   减小了 JavaScript 和样式表的大小

> **注意**
> 捆绑与压缩不会影响 Visual Studio 解决方案中的实际代码文件。在捆绑与压缩过程中会创建一组新的输出文件，布局通常会引用这些输出文件。

在本节中，我们将配置汽车服务中心应用程序，使其在生产模式下使用捆绑与压缩优化。我们不会在开发模式下优化 JS 和 CSS 文件，因为开发人员会大量使用客户端开发工具来调试和排查 JS 与 CSS 问题，而优化代码会妨碍开发人员的调试能力。

> **注意**
> 在开始捆绑与压缩之前，请下载 DataTable CSS（[`https://cdn.datatables.net/1.10.15/css/jquery.dataTables.min.css`](https://cdn.datatables.net/1.10.15/css/jquery.dataTables.min.css)）和 DataTable JS（[`https://cdn.datatables.net/1.10.15/js/jquery.dataTables.min.js`](https://cdn.datatables.net/1.10.15/js/jquery.dataTables.min.js)），并在 `wwwroot` 目录的 CSS 和 JS 文件夹中创建 `jquery.dataTable.css` 和 `jquery.dataTables.js` 文件。

我们进行此更改是为了确保所有 CSS 和 JS 文件通过捆绑合并为逻辑文件。

请确保通过将 `_MasterLayout.cshtml` 中的 `jquery.validate.js` 更改为 `jquery.validate.min.js`，并将 `jquery.validate.unobtrusive.js` 更改为 `jquery.validate.unobtrusive.min.js`，来引用已经压缩过的 JQuery 验证库。

打开 `_MasterLayout.cshtml` 并按照清单 9-20 所示进行更改。我们主要使用 ASP.NET Core 的 `environment` 标签助手，它可以根据当前应用程序的环境设置，在视图中包含某些部分。在开发模式下，我们配置了到目前为止在整个应用程序中使用的常规 CSS 和 JS 文件。现在，将暂存和生产部分留空；稍后我们将用捆绑和压缩后的文件引用来填充此部分。Material Icons 引用被配置为对所有模式通用。

```
@using Microsoft.Extensions.Options;
@using ASC.Web.Configuration;
@inject IOptions _configurationSettings

@_configurationSettings.Value.ApplicationTitle

@RenderBody()

@RenderSection("Scripts", required: false)
```

清单 9-20. 环境标签助手的使用

运行应用程序。由于我们已经将 `ASC.Web` 项目配置为在开发模式下运行，一切应该按预期工作。

要开始使用捆绑与压缩，我们需要将 `BundlerMinifier.Core` 包作为 `DotNetCliToolReference` 添加到 `ASC.Web.csproj` 文件中。此包主要用于完成 CSS、JS 和 HTML 文件的捆绑与压缩繁重工作。在 Visual Studio 中右键单击 `ASC.Web` 项目，然后选择“编辑 ASC.Web.csproj”选项，如图 9-12 所示。

![A448765_1_En_9_Fig12_HTML.jpg](img/A448765_1_En_9_Fig12_HTML.jpg)

图 9-12. csproj 文件的编辑选项

添加 `BundlerMinifier.Core` 包，如清单 9-21 所示。

清单 9-21. 添加 `BundlerMinifier.Core` 引用

在 ASP.NET Core 中，捆绑与压缩是在 `bundleconfig.json` 文件中配置的。打开此文件并添加清单 9-22 中所示的配置。我们将为所有 CSS 文件创建一个捆绑包，捆绑包名称为 `site.min.css`。生成后，它将放置在与其它 CSS 文件相同的位置（`wwwroot/css`）。

我们将为 JS 文件创建三个捆绑包：一个用于 JQuery 库，一个用于第三方库（如 `DataTables`），一个用于自定义应用程序脚本（如 `init.js`）。我们为每个捆绑包指定 `outputFileName`（包含位置和捆绑包名称，例如 `wwwroot/js/jqueryBundle.min.js`），然后指定 `inputFiles`，其中包含需要包含在捆绑包中的文件。我们通过使用 `minify` 部分来指定可选的配置，以打开/关闭每个捆绑包的压缩功能。

```json
// 为项目配置捆绑与压缩。
// 更多信息请访问 https://go.microsoft.com/fwlink/?LinkId=808241
[
{
"outputFileName": "wwwroot/css/site.min.css",
// 相对输入文件路径的数组。支持通配符模式
"inputFiles": [
"wwwroot/css/jquery.dataTables.css",
"wwwroot/css/materialize.css",
"wwwroot/css/style.css"
]
},
{
"outputFileName": "wwwroot/js/jqueryBundle.min.js",
"inputFiles": [
"wwwroot/lib/jquery/dist/jquery.js",
"wwwroot/lib/jquery-validation/dist/jquery.validate.js",
"wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js"
],
// 可选地指定压缩选项
"minify": {
"enabled": true
}
},
{
"outputFileName": "wwwroot/js/libraryBundle.min.js",
"inputFiles": [
"wwwroot/js/materialize.min.js",
"wwwroot/js/jquery.dataTables.js"
],
// 可选地指定压缩选项
"minify": {
"enabled": true
}
},
{
"outputFileName": "wwwroot/js/appBundle.min.js",
"inputFiles": [
"wwwroot/js/init.js"
],
// 可选地指定压缩选项
"minify": {
"enabled": true
}
}
]
```

清单 9-22. `bundleconfig.json` 文件配置

现在，我们将使用 `bundleconfig.json` 的 `outputFileName` 更新 `_MasterLayout.cshtml`，如清单 9-23 所示。我们将更新文件，使其仅针对布局的生产和暂存部分。

```
清单 9-23.
使用 JQuery 和 CSS 捆绑包文件更新主布局

```csharp
@using Microsoft.Extensions.Options;
@using ASC.Web.Configuration;
@inject IOptions _configurationSettings

@_configurationSettings.Value.ApplicationTitle

@RenderBody()

@RenderSection("Scripts", required: false)
```

作为捆绑过程的最后一步，我们需要自动化构建过程，以确保每次构建时都创建捆绑包文件。

编辑 `ASC.Web.csproj` 文件并添加 `PreBuildScript` 部分，如清单 9-24 所示。目标节点中提到的命令在代码构建之前执行。`dotnet bundle clean` 命令删除现有的捆绑包工件，`dotnet bundle` 命令创建新的捆绑包。

清单 9-24.
PreBuildScript

> **注意**
>
> 在开发期间，开发人员可以随时从其 `csproj` 文件中删除这些命令，这样常规的开发构建就不会花费更多时间来完成。

运行这些命令的另一种方法是使用命令提示符。从命令提示符导航到 `ASC.Web` 项目目录并运行这两个命令。手动运行命令也会产生相同的结果。

现在在 Visual Studio 中构建解决方案。您应该会看到创建的所有捆绑包，如图 9-13 所示。

![A448765_1_En_9_Fig13_HTML.jpg](img/A448765_1_En_9_Fig13_HTML.jpg)

图 9-13.
在 Visual Studio 解决方案中创建的捆绑包

在开发模式或生产模式下运行应用程序。应用程序应该能够无错误地运行。

## 总结

本章伊始，你了解了使用 ASP.NET Core 的区域功能将代码分离到模块中的重要性。针对我们的汽车服务中心应用程序，你在 Visual Studio 解决方案中创建了用户账户管理、服务请求和配置区域。首先，你在 `Areas` 文件夹下为每个模块创建了物理文件夹。然后，在每个模块中，你将代码组织到控制器、模型和视图中。最后，你将现有源代码移动到具有适当命名空间的相应文件夹中。

在本章后续部分，你为我们的汽车服务中心应用程序设计了一个易于使用且无缝衔接的左侧导航菜单系统。你创建了一个基于 JSON 的导航配置，并在应用程序初始化时将其加载到 Redis 缓存中。然后，你创建了一个 ASP.NET Core 视图组件，该组件使用 JSON 配置来渲染左侧导航菜单。左侧导航菜单还支持根据登录用户的角色限制菜单项的可见性。最后一步，你将视图组件的视图配置为嵌入式资源，并在 `ASC.Web` 项目的安全布局中使用它。

在本章的最后一节，你为我们的汽车服务中心应用程序实现了捆绑和压缩。捆绑将多个文件合并为一个文件，而压缩则执行优化操作。你为应用程序配置了一个 CSS 捆绑包和三个 JQuery 捆绑包，并根据环境变量在主布局中加载它们（在开发模式下，我们加载普通的 CSS 和 JQuery 文件，对于其他模式，我们加载捆绑包）。你通过为 `ASC.Web` 项目包含预构建命令来自动化捆绑和压缩任务，这些命令将在每次构建时清理并重新生成捆绑包。
```