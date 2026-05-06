# ASP.NET MVC

ASP.NET MVC 包括以下内容：

- **移除**：
  - 视图的代码后置文件
  - 服务器端控件支持
  - ViewState
- **新增**：
  - 模型绑定
  - 路由
  - Razor 视图引擎（从 MVC 3 开始）

结果是一个轻量级框架，构建于渲染速度之上，专为可测试性和关注点分离而设计，但也需要对 HTML、JavaScript 以及 HTTP 实际工作方式有更深入的了解。由于直到 MVC5（含）的版本仍然构建在与 Web Forms 和 Web API 相同的核心 .NET 库之上，因此组合使用 Web Forms、MVC 和/或 Web API 成为一种可行的部署模式。每种技术都有其优缺点，你应该为合适的任务选择合适的工具。

## 约定优于配置

ASP.NET MVC 的原则之一是约定优于配置。这意味着 MVC 项目有特定的约定（例如命名约定和目录结构），使得 Visual Studio 和 .NET 能够为你完成许多“魔法”操作。这减少了手动或模板化配置的工作量，但也意味着你需要了解这些约定。在本章的学习过程中，你将看到几个实际应用的约定。

## 构建你的第一个 ASP.NET MVC 应用程序

理论已经足够。现在是时候编写代码了。Visual Studio 附带了一个相当完整的项目模板，用于构建 ASP.NET MVC 应用程序，在构建 `CarLotMVC` 时你将充分利用它。

### 新建项目向导

首先启动 Visual Studio，选择 `File` ![image](img/image01665.jpeg) `New` ![image](img/image01665.jpeg) `Project`。在左侧边栏中，选择 `Visual C#` 下的 `Web`，选择 `ASP.NET Web Application`，并将 `Name` 更改为 `CarLotMVC`，如图 34-1 所示。

![9781484213339_Fig34-01.jpg](img/image02064.jpeg)

**图 34-1.** 创建新的 ASP.NET Web 应用程序

如果你一直在学习之前关于 ASP.NET 的章节，你会注意到这与开始构建 ASP.NET Web Forms 应用程序的方式相同。所有 ASP.NET 应用程序类型（Web Forms、MVC、Web API）都从新建项目向导中的单一选择开始，而不是必须选择特定的框架。这被称为“One ASP.NET”，此更改是在 .NET 4.5 中引入的。

在下一个屏幕上，选择 `ASP.NET 4.6 Templates` 下的 `MVC`。请注意，在“Add folders and core references for:”下，`MVC` 复选框已被选中，而其他复选框未选中。如果你想创建一个同时支持 MVC *和* Web Forms 的混合应用程序，你也可以选中 `Web Forms` 复选框。对于此示例，只需选择 `MVC` 应用程序，如图 34-2 所示。同时注意“Add unit tests”复选框。如果你选择此选项，将为你创建另一个项目，该项目为单元测试你的 ASP.NET 应用程序提供基本框架。先不要点击 `OK`，因为你将检查项目的身份验证机制。

![9781484213339_Fig34-02.jpg](img/image02065.jpeg)

**图 34-2.** 选择 MVC

点击 `Change Authentication` 按钮，你将看到如图 34-3 所示的对话框。保持默认设置为 `Individual User Accounts`（默认值），点击 `OK`，然后在“Select a Template”对话框中点击 `OK`。

![9781484213339_Fig34-03.jpg](img/image02066.jpeg)

**图 34-3.** 项目的身份验证选项

表 34-1 讨论了 MVC 应用程序可用的四种身份验证选项。

**表 34-1.** 身份验证选项

| 选项 | 含义 |
| --- | --- |
| 无身份验证 | 没有登录机制、成员资格实体类或成员资格数据库。 |
| 个人用户帐户 | 使用 ASP.NET Identity（以前称为 ASP.NET Membership）进行用户身份验证。 |
| 工作或学校帐户 | 用于与 Active Directory、Azure Active Directory 或 Office 365 进行身份验证的应用程序。 |
| Windows 身份验证 | 使用 Windows 身份验证。适用于 Intranet 网站。 |

![Image](img/image01664.jpeg) **注意** 由于篇幅限制，本书不涉及身份验证。有关 MVC 身份验证的更多信息，请参阅 Adam Freeman 的著作 *Pro ASP.NET MVC5*。

完成后，你将看到*大量*生成的文件和文件夹，如图 34-4 所示。你将在下一节中检查这些内容。

![9781484213339_Fig34-04.jpg](img/image02067.jpeg)

**图 34-4.** MVC 应用程序生成的文件和文件夹

## 基础 MVC 项目的组件

其中一些文件夹和文件应该看起来很熟悉，因为它们与 ASP.NET Web Forms 项目中可用的文件和文件夹名称相同。

### 项目根文件

MVC 项目中的大多数文件都有特定的放置位置。但是，有一些文件位于项目的根目录中，并且并非所有文件都会随网站一起部署。表 34-2 列出了 MVC 站点根目录中的文件以及它们是否被部署。

**表 34-2.** 项目根目录中的文件

| 文件 | 含义 | 是否部署？ |
| --- | --- | --- |
| `favicon.ico` | 浏览器在地址栏中页面名称旁边显示的图标。缺少此文件可能会导致性能问题，因为浏览器会持续查找它。 | 是 |
| `Global.asax`/`Global.asax.cs` | 应用程序的入口点（类似于 ASP.NET Web Forms）。 | 是 |
| `packages.config` | 项目中使用的 NuGet 包的配置信息。 | 是 |
| `Project_Readme.html` | Visual Studio 特定的文件，提供有关 ASP.NET MVC 的有用链接和其他信息。 | 否 |
| `Startup.cs` | OWIN（ASP.NET Identity）的启动类。 | 是（编译后） |
| `Web.config` | 项目配置文件。 | 是 |

### Global.asax.cs

`Global.asax.cs` 文件是你挂接到 ASP.NET 管道的地方。这些事件与 ASP.NET Web Forms 可用的事件相同。默认项目模板仅使用 `Application_Start` 事件处理程序，但如果需要，还可以挂接更多事件。表 34-3 列出了最常用的事件。

**表 34-3.** 常用的 Global.asax.cs 事件

| 事件 | 含义 |
| --- | --- |
| `Application_Start` | 在应用程序的第一个请求时引发 |
| `Application_End` | 在应用程序结束时引发 |
| `Application_Error` | 在发生未处理的错误时引发 |
| `Session_Start` | 在新会话的第一个请求时引发 |
| `Session_End` | 在会话结束（或超时）时引发 |
| `Application_BeginRequest` | 在向服务器发出请求时引发 |
| `Application_EndRequest` | 作为 ASP.NET 响应请求时 HTTP 管道执行链中的最后一个事件引发 |

### Models 文件夹

顾名思义，这是放置模型类的地方。在较大的应用程序中，你应该使用数据访问库来保存数据访问模型。`Models` 文件夹最常用于视图特定的模型，例如 Visual Studio 为 ASP.NET Identity 生成的模型类。

### Controllers 文件夹

同样，顾名思义，`Controllers` 文件夹是应用程序中控制器所在的位置。我将在本章后面详细介绍控制器。

### Views 文件夹

`Views` 文件夹是存储 MVC 视图的地方（顾名思义），但与 `Models` 和 `Controllers` 文件夹不同，`Views` 文件夹中包含的目录结构有一个约定。

在 `Views` 文件夹的根目录中，有一个 `Web.config` 文件和一个名为 `_ViewStart.cshtml` 的文件。`Web.



`config`文件特定于此文件夹层次结构内的视图，它定义了基本页面类型（例如`System.Web.Mvc.WebViewPage`），并且在基于 Razor 的项目中，添加了 Razor 的所有引用和`using`语句。`_ViewStart.cshtml`文件指定了默认布局视图，如果未为视图专门分配布局视图，则使用该视图。这将在布局部分中更详细地讨论。布局视图类似于 Web Forms 中的母版页，将在本章后面更详细地介绍。

![Image](img/image01664.jpeg)

**注意** 为什么`_ViewStart.html`（和`_Layout.cshtml`）要加下划线前缀？Razor 视图引擎最初是为 WebMatrix 创建的，它允许任何不以*下划线*开头的文件被渲染，因此核心文件（如布局和配置）的名称都以*下划线*开头。你还会在分部视图中看到这种命名约定。然而，这并不是 MVC 关心的约定，因为 MVC 没有 WebMatrix 那样的相同问题，但下划线的传统仍然存在。

每个控制器在`Views`文件夹下都有自己的文件夹。此文件夹结构是 MVC 约定的一部分；控制器在其名称与控制器同名的文件夹中查找其视图（减去单词*Controller*）。例如，`Views/Home`文件夹保存了`HomeController`控制器类的所有视图。

### Shared 文件夹

`Views`下的一个特殊文件夹名为`Shared`。此文件夹对所有视图都可访问。

### ASP.NET 文件夹

还有一些为 ASP.NET 保留的文件夹。例如，默认 MVC 模板中包含的`App_Data` ASP.NET 文件夹。此文件夹是一个特殊文件夹，旨在存储站点所需的任何基于文件的数据。还有用于存储代码、资源和主题的文件夹。可以通过右键单击项目，选择“添加”![image](img/image01665.jpeg) “添加新 ASP.NET Web 文件夹”，然后从图 34-5 所示的对话框中选择一个来添加 ASP.NET 文件夹。即使启用了文件夹导航，ASP.NET 文件夹也无法从网站查看。

![9781484213339_Fig34-05.jpg](img/image02068.jpeg)

图 34-5. 添加新的 ASP.NET 文件夹

表 34-4 列出了可用的 ASP.NET Web 文件夹。

表 34-4. ASP.NET Web 文件夹

| 文件夹 | 含义 |
| --- | --- |
| `App_Code` | 此文件夹中包含的代码文件会被动态编译。 |
| `App_GlobalResources` | 保存整个应用程序可用的资源文件。通常用于本地化。 |
| `App_LocalResources` | 包含特定页面可用的资源。通常用于本地化。 |
| `App_Data` | 包含应用程序使用的基于文件的数据。 |
| `App_Browsers` | 用于存放浏览器功能文件。 |
| `App_Themes` | 保存站点的主题。 |

### App_Start 文件夹

早期版本的 MVC 将所有站点配置代码（例如路由和安全）都放在`Global.asax.cs`类中。随着配置量的增长，MVC 团队的开发人员明智地将代码拆分为单独的类，以更好地遵循单一职责原则。通过这次重构，诞生了`App_Start`文件夹及其包含的类（详细信息见表 34-5）。`App_Start`文件夹中的任何代码都会自动编译到站点中。

表 34-5. App_Start 中的文件

| 文件 | 含义 |
| --- | --- |
| `BundleConfig.cs` | 创建 JavaScript 和 CSS 文件的文件包。应在此类中创建（并且应该创建）其他包。 |
| `FilterConfig.cs` | 在全局范围内注册操作过滤器（例如身份验证或授权）。 |
| `IdentityConfig.cs` | 包含 ASP.NET Identity 的支持类。 |
| `RouteConfig.cs` | 配置路由表的类。 |
| `Startup.Auth.cs` | ASP.NET Identity 配置的入口点。 |

### BundleConfig

此类设置 CSS 和 JavaScript 文件的包。默认情况下，使用`ScriptBundle`时，所有包含的文件在生产环境中会被打包和压缩（请参阅下一节关于打包和压缩的解释），而在调试模式下则不会打包或压缩。这可以通过`Web.config`或在类本身中进行控制。要关闭打包和压缩，请在顶级`Web.config`的`system.web`部分中输入以下内容（如果尚不存在）：

```
<system.web>
    <compilation debug="true" targetFramework="4.6" />
</system.web>
```

或者在`BundleConfig.cs`的`RegisterBundles`方法中添加`BundleTable.EnableOptimizations = false`，如下所示：

```
public static void RegisterBundles(BundleCollection bundles)
{
  bundles.Add(new ScriptBundle("~/bundles/jquery").Include("~/Scripts/jquery-{version}.js"));
  // 为清晰起见，代码已删除。
  BundleTable.EnableOptimizations = false;
}
```

### 打包

打包是将多个文件合并为一个文件的过程。这样做有几个原因；主要原因是加快网站速度。浏览器对从单个服务器并发下载的文件数量有限制。如果你的站点包含大量小文件（这通常是一个好主意，有助于关注点分离和单一职责），这可能会降低用户的体验。打包和使用内容分发网络（CDN）有助于解决这个问题。当然，你需要明智地权衡你的操作，因为拥有一个巨大的文件可能不会比一百万个小的文件更好。

### 压缩

与打包一样，压缩旨在加快网页的加载时间。为了使 CSS 和 JavaScript 文件可读，它们通常使用有意义的变量和函数名、注释以及其他格式编写（至少应该如此）。问题是，通过网络发送的每一个比特都很重要，尤其是在处理移动客户端时。

压缩是一个用短名称（有时只有一个字符）替换长名称、删除多余空格以及其他格式的过程。大多数现代框架都附带其 CSS 和 JavaScript 文件的两个版本。Bootstrap 也不例外，它附带了用于开发应用程序的`bootstrap.css`和用于生产环境的`bootstrap.min.css`。

### FilterConfig

过滤器是提供一种机制来拦截操作和请求的自定义类。它们可以应用于操作、控制器或全局级别。MVC 中有四种类型的过滤器，如表 34-6 所列。

表 34-6. ASP.NET MVC 中的过滤器

| 过滤器类型 | 含义 |
| --- | --- |
| `Authorization` | 这些过滤器实现`IAuthorizationFilter`，并在任何其他过滤器之前运行。两个例子是`Authorize`和`AllowAnonymous`。例如，`AccountController`类使用`[Authorize]`属性进行注释，以要求通过 Identity 进行身份验证的用户，而`Login`操作则使用`[AllowAnonymous]`属性标记，以允许任何用户。 |
| `Action` | 实现`IActionFilter`，并允许通过`OnActionExecuting`和`OnActionExecuted`拦截操作执行。 |
| `Result` | 实现`IResultFilter`，并通过`OnResultExecuting`和`OnResultExecuted`拦截操作的结果。 |
| `Exception` | 实现`IExceptionFilter`，如果在 ASP.NET 管道执行期间抛出未处理的异常，则执行该过滤器。默认情况下，`HandleError`过滤器在全局级别配置。此过滤器显示位于`Shared\Error`文件夹中的错误视图页面`Error.cshtml`。 |

### Identity

`Identity.config.cs`和`Startup.Auth.cs`都用于支持 ASP.NET Identity。Identity 是一个太大的主题，无法作为本章的一部分进行介绍。



