# 12. SportsStore：安全与部署

在上一章中，我添加了对 SportsStore 应用程序进行管理的支持，你可能已经注意到，如果我按原样部署应用程序，任何人都可以修改产品目录。他们只需要知道管理功能可通过 `/Admin/Index` 和 `/Order/List` URL 访问即可。在本章中，我将向你展示如何通过密码保护来防止随机人员使用管理功能。一旦安全措施到位，我将向你展示如何准备并将 SportsStore 应用程序部署到生产环境。

## 保护管理功能

身份验证和授权由 ASP.NET Core Identity 系统提供，该系统可以很好地集成到 ASP.NET Core 平台和 MVC 应用程序中。在接下来的章节中，我将创建一个基本的安全设置，允许一个名为 `Admin` 的用户进行身份验证并访问应用程序中的管理功能。ASP.NET Core Identity 提供了更多用于验证用户身份和授权访问应用程序功能及数据的功能，你可以在第 28 章至第 30 章中找到更详细的信息，我将向你展示如何创建和管理用户帐户、如何使用角色和策略，以及如何支持来自第三方（如 Microsoft、Google、Facebook 和 Twitter）的身份验证。然而，在本章中，我的目标只是提供足够的功能，以防止客户能够访问 SportsStore 应用程序的敏感部分，并借此让你了解身份验证和授权如何融入 MVC 应用程序。

### 向项目添加 Identity 包

第一步是将 ASP.NET Identity 添加到 SportsStore 项目中，这需要一些新的 NuGet 包。清单 12-1 显示了 SportsStore 项目中 `project.json` 文件的添加内容。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    },
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.EntityFrameworkCore.SqlServer": "1.0.0",
    "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "Microsoft.AspNetCore.Session": "1.0.0",
    "Microsoft.Extensions.Caching.Memory": "1.0.0",
    "Microsoft.AspNetCore.Http.Extensions": "1.0.0",
    "Microsoft.AspNetCore.Identity.EntityFrameworkCore": "1.0.0"
  },
  ...
}
```

清单 12-1. 在 SportsStore 项目的 `project.json` 文件中添加 ASP.NET Core Identity

当对 `project.json` 文件的更改保存后，Visual Studio 将使用 NuGet 下载并安装 Identity 包。

## 创建 Identity 数据库

ASP.NET Identity 系统具有无限的可配置性和可扩展性，并支持多种用户数据存储选项。我将使用最常见的方式，即通过 Entity Framework Core 访问 Microsoft SQL Server 来存储数据。

### 创建上下文类

我需要创建一个数据库上下文文件，它将充当数据库与 Identity 模型对象之间的桥梁，这些对象提供了对数据库的访问。我在 `Models` 文件夹中添加了一个名为 `AppIdentityDbContext.cs` 的类文件，并用它来定义清单 12-2 中所示的类。

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

namespace SportsStore.Models {
    public class AppIdentityDbContext : IdentityDbContext {
        public AppIdentityDbContext(DbContextOptions options)
            : base(options) { }
    }
}
```

清单 12-2. `Models` 文件夹中 `AppIdentityDbContext.cs` 文件的内容

此类派生自 `IdentityDbContext`，它为 Entity Framework Core 提供了 Identity 特定的功能。对于类型参数，我使用了 `IdentityUser` 类，这是用于表示用户的内置类。在第 28 章中，我将演示如何使用自定义类，你可以扩展该类以添加有关应用程序用户的额外信息。

### 定义连接字符串

下一步是定义用于数据库的连接字符串。在清单 12-3 中，你可以看到我对 SportsStore 项目的 `appsettings.json` 文件所做的添加，其格式与我在第 8 章中为产品数据库定义的连接字符串相同。

```json
{
  "Data": {
    "SportStoreProducts": {
      "ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=SportsStore;Trusted_Connection=True;MultipleActiveResultSets=true"
    },
    "SportStoreIdentity": {
      "ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=Identity;Trusted_Connection=True;MultipleActiveResultSets=true"
    }
  }
}
```

清单 12-3. 在 `appsettings.json` 文件中定义连接字符串

请记住，连接字符串必须在 `appsettings.json` 文件中以连续的一行定义，清单中之所以跨多行显示，仅仅是因为书籍页面的固定宽度。清单中的添加定义了一个名为 `SportsStoreIdentity` 的连接字符串，它指定了一个名为 `Identity` 的 LocalDB 数据库。

## 配置应用程序

与其他 ASP.NET Core 功能一样，Identity 在 `Startup` 类中进行配置。清单 12-4 展示了我在 SportsStore 项目中为设置 Identity 所做的添加，使用了之前定义的上下文类和连接字符串。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using SportsStore.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;

namespace SportsStore {
    public class Startup {
        IConfigurationRoot Configuration;

        public Startup(IHostingEnvironment env) {
            Configuration = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json").Build();
        }
```

# 清单 12-4. 在 `Startup.cs` 文件中配置 Identity

```csharp
public void ConfigureServices(IServiceCollection services) {
    services.AddDbContext<SportStoreProductsContext>(options =>
        options.UseSqlServer(
            Configuration["Data:SportStoreProducts:ConnectionString"]));
    services.AddDbContext<SportStoreIdentityContext>(options =>
        options.UseSqlServer(
            Configuration["Data:SportStoreIdentity:ConnectionString"]));
    services.AddIdentity<IdentityUser, IdentityRole>()
        .AddEntityFrameworkStores<SportStoreIdentityContext>();
    services.AddTransient<IProductRepository, EFProductRepository>();
    services.AddScoped(sp => SessionCart.GetCart(sp));
    services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
    services.AddTransient<IOrderRepository, EFOrderRepository>();
    services.AddMvc();
    services.AddMemoryCache();
    services.AddSession();
}

public void Configure(IApplicationBuilder app,
    IHostingEnvironment env, ILoggerFactory loggerFactory) {
    app.UseDeveloperExceptionPage();
    app.UseStatusCodePages();
    app.UseStaticFiles();
    app.UseSession();
    app.UseIdentity();
    app.UseMvc(routes => {
        // ...为简洁起见，路由部分已省略...
    });
    SeedData.EnsurePopulated(app);
    IdentitySeedData.EnsurePopulated(app);
}
}
}
```

在 `ConfigureServices` 方法中，我扩展了 Entity Framework Core 配置以注册上下文类，并使用 `AddIdentity` 方法设置 Identity 服务，使用内置类来表示用户和角色。在 `Configure` 方法中，我调用了 `UseIdentity` 方法来设置将拦截请求和响应以实现安全策略的组件。我还添加了对 `IdentitySeedData.EnsurePopulated` 方法的调用，我将在下一节中创建该方法，以将用户数据添加到数据库中。

### 定义种子数据

我打算在应用程序启动时通过播种数据库来显式创建 `Admin` 用户。我在 `Models` 文件夹中添加了一个名为 `IdentitySeedData.cs` 的类文件，并定义了清单 12-5 中所示的静态类。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

namespace SportsStore.Models {
    public static class IdentitySeedData {
        private const string adminUser = "Admin";
        private const string adminPassword = "Secret123$";

        public static async void EnsurePopulated(IApplicationBuilder app) {
            UserManager<IdentityUser> userManager = app.ApplicationServices
                .GetRequiredService<UserManager<IdentityUser>>();
            IdentityUser user = await userManager.FindByIdAsync(adminUser);
            if (user == null) {
                user = new IdentityUser("Admin");
                await userManager.CreateAsync(user, adminPassword);
            }
        }
    }
}
```

#### 清单 12-5. `Models` 文件夹中 `IdentitySeedData.cs` 文件的内容

此代码使用 `UserManager<T>` 类，该类由 ASP.NET Core Identity 作为服务提供，用于管理用户，如第 28 章所述。数据库会搜索 `Admin` 用户帐户，如果不存在，则创建该帐户（密码为 `Secret123$`）。请勿更改此示例中的硬编码密码，因为 Identity 有一个验证策略，要求密码包含数字和一定范围的字符。有关如何更改验证设置的详细信息，请参阅第 28 章。

#### 警告