# 排版后的内容

如果你不希望视图使用默认布局，可以在 `_ViewStart.cshtml` 中修改设置（或直接删除该文件），以便在视图中指定其他布局，如下所示：

```
@{
    Layout = "~/Views/Shared/MyLayout.cshtml";
}
```

或者，你也可以为某个视图禁用所有布局，如下所示：

```
@{
    Layout = null;
}
```

### 调试 MVC 应用程序

调试 ASP.NET MVC 应用程序的方式与调试 ASP.NET Web Forms 应用程序完全相同。Visual Studio 调试器是一款功能强大且灵活的工具，拥有众多特性和用途。本书只能浅尝辄止地介绍其功能。我们将向你展示如何设置调试器、创建断点，以及在应用程序和单元测试中运行调试器。

### 创建项目

为了演示调试器的使用，我们使用 Internet 应用程序模板创建了一个新的 MVC 3 项目。这为我们提供了初始的控制器和视图。我们将项目命名为 `DebuggingDemo`，并勾选了创建单元测试项目的选项，如图 10-3 所示。

![Image 113](img/index-309_1.png)

![Image 114](img/index-309_2.jpg)

第 10 章 ■ MVC 项目概述

*图 10-3. 创建 DebuggingDemo 项目*

### 启动 Visual Studio 调试器

在调试 MVC 应用程序之前，我们应该检查 Visual Studio 中的配置。我们需要以调试模式编译 C# 类（例如控制器和领域模型实体）。设置此选项的菜单如图 10-4 所示；Debug 是默认选项。

*图 10-4. 选择 Debug 配置*

启动调试器最简单的方法是按下 `F5`。或者，你也可以从 Visual Studio 的“调试”菜单中选择“开始调试”。当你首次在应用程序上启动调试器时，可能会看到如图 10-5 所示的对话框。

![Image 115](img/index-310_1.png)

第 10 章 ■ MVC 项目概述

*图 10-5. 在 MVC 应用程序中启用调试*

如果你选择修改 `Web.config` 文件的选项，编译部分将会更新，使得 `debug` 属性的值为 `true`，如清单 10-1 所示。如果你愿意，也可以手动更改此值。

*清单 10-1. 在 Web.config 文件中启用 Debug 属性*

```
<configuration>
...
<system.web>
    <compilation
        debug="true" targetFramework="4.0">
        ...
    </compilation>
</system.web>
</configuration>
```

> **警告** 在未禁用调试设置的情况下，请勿将应用程序部署到生产服务器。我们将在第 23 章解释原因，以及如何在部署过程中自动完成此更改。

此时，你的应用程序将启动并在新的浏览器窗口中显示。调试器将附加到你的应用程序，但在调试器中断之前，你不会注意到任何差异（我们将在下一节解释这意味着什么）。要停止调试器，请从 Visual Studio 的“调试”菜单中选择“停止调试”。

### 使 Visual Studio 调试器中断

附加了调试器并正在运行的应用程序会表现正常，直到发生*中断*，此时应用程序的执行会暂停，控制权移交给调试器。此时，你可以检查并控制应用程序的状态。中断的发生主要有两个原因：到达断点时，以及出现未处理的异常时。你将在以下章节中看到这两种情况的示例。

> **提示** 你可以在调试器运行时，从 Visual Studio 的“调试”菜单中选择“全部中断”来手动中断调试器。

### 使用断点

*断点*是一条指令，它告诉调试器暂停应用程序的执行，并将控制权交给程序员。此时，你可以检查应用程序的状态并查看正在发生的事情。为了演示断点，我们在 `HomeController` 类的 `Index` 方法中添加了一些语句，如清单 10-2 所示。

*清单 10-2. HomeController 类中的附加语句*

```
using System.Web.Mvc;

namespace DebuggingDemo.Controllers {
```



```csharp
public class HomeController : Controller {

    public ActionResult Index() {

        int firstVal = 10;

        int secondVal = 5;

        int result = firstVal / secondVal;

        ViewBag.Message = "Welcome to ASP.NET MVC!";

        return View(result);

    }

    public ActionResult About() {

        return View();

    }

}
```

这些语句本身没什么特别之处。我们加入它们只是为了演示调试器的一些功能。在此演示中，我们打算为设置 `ViewBag.Message` 属性值的语句添加一个断点。

要创建断点，请右键单击代码语句，然后从弹出菜单中选择**断点** → **插入断点**。语句左侧会出现一个红点，如图 10-6 所示。

![Image 116](img/index-312_1.png)
![Image 117](img/index-312_2.png)

*图 10-6. 添加断点*

如果我们使用调试器启动应用程序（从**调试**菜单中选择**开始调试**），应用程序将一直运行，直到执行到包含断点的语句，此时调试器会将控制权交还给我们，如图 10-7 所示。

*图 10-7. 命中断点*

> **注意** 只有当断点关联的语句被执行时，断点才会被触发。我们的示例断点在启动应用程序时就被命中了，因为它位于默认 URL 请求到达时被调用的操作方法内部。如果你将断点放在另一个操作方法内部，则必须使用浏览器请求与该方法关联的 URL。这可能意味着你需要像用户一样操作应用程序，或者直接在浏览器窗口中导航到该 URL。

![Image 118](img/index-313_1.png)

你可以将断点放置在认为应用程序存在问题的位置。一旦命中断点，你就可以查看导致当前执行方法的调用堆栈、查看字段和变量的值，以及执行更多操作。图 10-8 展示了查看我们添加到 `Index` 方法中的变量值的两种方式：使用**局部变量**窗口，以及将鼠标悬停在代码窗口中的变量上。

*图 10-8. 在调试器中查看变量值*

你还可以控制应用程序的执行。如果拖动断点圆点中出现的黄色箭头，你可以指定接下来要执行的语句。此外，你还可以使用**调试**菜单中的**逐语句**、**逐过程**和**跳出**选项。

要移除断点，请右键单击代码语句，然后从弹出菜单中选择**断点** → **删除断点**。要移除所有断点，请从**调试**菜单中选择**删除所有断点**。

> **提示** 你可以向视图添加断点，以便调试 Razor 视图。例如，这对于检查视图模型属性的值非常有帮助。向视图添加断点的方法与在代码文件中相同：右键单击你感兴趣的 Razor 语句，然后选择**断点** → **插入断点**。

### 在异常处中断

未处理的异常是开发中不可避免的事实。我们在项目中大量进行单元测试和集成测试的原因之一，就是为了最大限度地减少此类异常在生产环境中发生的可能性。当 Visual Studio 调试器检测到未处理的异常时，它会自动中断。

> **注意** 只有*未处理*的异常才会导致调试器中断。如果你在 `try...catch` 块中捕获并处理了异常，则该异常变为*已处理*。已处理的异常是一种有用的编程工具。它们用于表示方法无法完成其任务并需要通知其调用者的场景。未处理的异常则是不好的，因为它们代表了我们未尝试补偿的意外情况（并且因为它们会将用户带入错误页面）。

为了演示在异常处中断，我们对 `Index` 操作方法做了一个小改动，如代码清单 10-3 所示。



### 清单 10-3：添加一条会导致异常的语句

```
using System.Web.Mvc;

namespace DebuggingDemo.Controllers {

public class HomeController : Controller {

public ActionResult Index() {

ViewBag.Message = "Welcome to ASP.NET MVC!";

int firstVal = 10;

int secondVal = 0;

int result = firstVal / secondVal;

return View(result);

}

public ActionResult About() {

return View();

}

}

}
```

我们将 `secondVal` 变量的值改为 0，这会导致 `firstVal` 除以 `secondVal` 的语句引发异常。如果启动调试器，应用程序将一直运行直到抛出异常，此时会弹出异常帮助器，如图 10-9 所示。

![图 119](img/index-315_1.jpg)

**图 10-9. 异常帮助器**

异常帮助器会提供异常的详细信息。当调试器因异常而中断时，你可以检查应用程序状态并控制执行，就像命中断点一样。

### 使用“编辑并继续”

Visual Studio 最有趣的调试功能之一叫做*编辑并继续*。当调试器中断时，你可以编辑代码，然后继续调试。Visual Studio 会重新编译你的应用程序，并重新创建调试器中断时的应用程序状态。

### 启用“编辑并继续”

我们需要在两个位置启用“编辑并继续”：

- 在**调试**选项的**编辑并继续**部分（从 Visual Studio **工具**菜单中选择**选项**），确保勾选了**启用编辑并继续**，如图 10-10 所示。

![图 120](img/index-316_1.png)

![图 121](img/index-316_2.jpg)

**图 10-10. 在“选项”对话框中启用“编辑并继续”**

- 在项目属性中（从 Visual Studio **项目**菜单中选择`<项目名称>`**属性**），单击 **Web** 部分，并确保勾选了**启用编辑并继续**，如图 10-11 所示。

**图 10-11. 在项目属性中启用“编辑并继续”**

### 修改项目

“编辑并继续”功能有些挑剔。在某些条件下它无法工作。`HomeController` 类的 `Index` 操作方法中就存在这样一个条件：使用了动态对象。本例中，我们使用 `ViewBag` 功能来设置视图要显示的消息。我们已将其替换为对 `ViewData` 功能的调用，如清单 10-4 中的粗体所示。

**清单 10-4. 从 Index 方法中移除 ViewBag 调用**

```
public ActionResult Index() {

int firstVal = 10;

int secondVal = 0;

int result = firstVal / secondVal;

ViewData["Message"] = "Welcome to ASP.NET MVC!";

return View(result);

}
```

我们需要在 `Index.cshtml` 视图中进行相应的更改，如清单 10-5 所示。

**清单 10-5. 从视图中移除 ViewBag 调用**

```
@model int

@{

ViewBag.Title = "Home Page";

}

<h2>@ViewData["Message"]</h2>

<p>

The calculation result value is: @Model

</p>
```

我们还借此机会使视图成为强类型视图，并在输出中显示 `Index` 方法中执行的计算结果。

### 编辑并继续

我们已经准备好演示“编辑并继续”功能。首先，从 Visual Studio **调试**菜单中选择**开始调试**。应用程序将在附加调试器的情况下启动，并一直运行到 `Index` 方法中执行简单计算的那一行。第二个参数的值为零，这会导致抛出异常。此时，调试器暂停执行，并弹出异常帮助器（参见图 10-9）。

单击异常帮助器窗口中的**启用编辑**链接，然后更改执行计算的语句，如清单 10-6 所示。

![图 122](img/index-318_1.png)

**清单 10-6. 编辑实时代码**

```
public ActionResult Index() {

int firstVal = 10;

int secondVal = 0;

int result = firstVal / 5;

ViewData["Message"] = "Welcome to ASP.NET MVC!";

return View(result);

}
```



从 `Debug` 菜单中选择 `Continue`。应用程序将继续执行，浏览器将显示渲染后的页面，如图 10-12 所示。

*图 10-12. 编辑并继续的效果*

请花点时间思考一下这里发生了什么。我们启动应用程序时，其中存在一个 bug——试图将某个值除以零。调试器检测到异常并停止了程序执行。我们编辑了代码来修复这个 bug，将变量引用替换为字面值 `5`。

然后，我们指示调试器继续执行。

此时，Visual Studio 重新编译了我们的应用程序，使我们的更改包含在构建过程中，重新开始执行，重新创建了导致异常的状态，然后像往常一样继续运行。浏览器接收到了渲染结果，该结果反映了我们的修正。

如果没有“编辑并继续”功能，我们将需要停止应用程序、进行更改、编译应用程序并重新启动调试器。然后，我们需要使用浏览器重复执行直到调试器中断时的步骤。而避免这最后一步可能最为重要。复杂的 bug 可能需要通过应用程序执行许多步骤才能重现，而无需反复重复这些步骤即可测试潜在修复的能力，可以节省程序员的时间并保持理智。

### 调试单元测试

我们可以使用 Visual Studio 调试器来调试单元测试。方法是选择 `Test` > `Debug` 菜单中的某个选项。这类似于运行单元测试，但附加了调试器。这看起来可能有些奇怪，但在两种情况下，这是一个有用的功能：

- 当单元测试出现意外或不一致的行为时。此时，你可以使用断点中断单元测试的执行，并查看发生了什么。
- 当你想要在测试失败时了解更多关于测试状态的信息时。这是我们最常遇到的情况。我们用来检查单元测试结果的 `Assert` 方法，如果特定条件不成立，则会抛出异常。由于调试器在遇到未处理的异常时会中断，因此我们可以调试单元测试，等待其失败，然后查看断言失败那一刻之前发生了什么。

### 项目级依赖注入

在接下来的章节中，你将看到 MVC 框架提供了多少种不同的方式来扩展或自定义请求的处理方式，每种方式都由一个待实现的接口或一个待派生的基类定义。

在开发 SportsStore 应用程序时，你已经看到了一个自定义 MVC 框架的例子。我们从 `DefaultControllerFactory` 类派生，创建了 `NinjectControllerFactory`，以便能够使用 Ninject 创建控制器来管理 DI。如果我们对 MVC 框架中的每个自定义点都采用这种方法，最终将能够在整个应用程序中使用 DI，但会产生大量代码重复，并且 Ninject 内核的数量也会超出理想范围。

当 MVC 框架需要创建类的实例时，它会调用 `System.Web.Mvc.DependencyResolver` 类的静态方法。我们可以通过实现 `IDependencyResolver` 接口并将我们的实现注册到 `DependencyResolver`，从而在整个 MVC 应用程序中添加 DI。这样，每当框架需要创建类的实例时，它都会调用我们的类，然后我们可以调用 Ninject 来创建对象。

在开发 SportsStore 期间，我们没有整合 DI，因为我们只是想演示如何为控制器添加 DI。清单 10-7 展示了如何为该应用程序实现 `IDependencyResolver` 接口。

*清单 10-7. Ninject IDependencyResolver 实现*

```
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using Ninject;
using Ninject.Parameters;
using Ninject.Syntax;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Concrete;
using SportsStore.WebUI.Infrastructure.Abstract;
using SportsStore.WebUI.Infrastructure.Concrete;
using System.Configuration;

namespace SportsStore.WebUI.Infrastructure {
    public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

        public NinjectDependencyResolver() {
            kernel = new StandardKernel();
            AddBindings();
        }

        public object GetService(Type serviceType) {
            return kernel.TryGet(serviceType);
        }

        public IEnumerable<object> GetServices(Type serviceType) {
            return kernel.GetAll(serviceType);
        }

        public IBindingToSyntax<T> Bind<T>() {
            return kernel.Bind<T>();
        }

        public IKernel Kernel {
            get { return kernel; }
        }

        private void AddBindings() {
            // 在此处添加其他绑定
            Bind<IProductRepository>().To<EFProductRepository>();
            Bind<IAuthProvider>().To<FormsAuthProvider>();

            // 创建电子邮件设置对象
            EmailSettings emailSettings = new EmailSettings {
                WriteAsFile = bool.Parse(
                    ConfigurationManager.AppSettings["Email.WriteAsFile"] ?? "false")
            };

            Bind<IOrderProcessor>()
                .To<EmailOrderProcessor>()
                .WithConstructorArgument("settings", emailSettings);
        }
    }
}
```

这个类比看起来要简单。前两个方法由 MVC 框架在需要类的新实例时调用，我们只需调用 Ninject 内核来传递请求。我们添加了 `Bind` 方法，以便能够从该类外部添加绑定。这是严格可选的，因为我们也包含了 `AddBindings` 方法，该方法在构造函数中被调用，就像我们在第 7 章的 `NinjectControllerFactory` 类中所做的那样。

现在，我们可以删除 `NinjectControllerFactory` 类，并在 `Global.asax` 的 `Application_Start` 方法中注册更通用的 `NinjectDependencyResolver` 类，如清单 10-8 所示。

*清单 10-8. 注册 IDependencyResolver 实现*

```
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
    DependencyResolver.SetResolver(new NinjectDependencyResolver());
    ModelBinders.Binders.Add(typeof(Cart), new CartModelBinder());
}
```

通过这些更改，我们将 Ninject 置于 MVC 应用程序的核心。我们仍然可以利用 MVC 框架中的扩展点，但如果我们的目标只是在请求管道的某个部分引入 DI，则不再需要这样做。

### 总结

在本章中，我们向你展示了 Visual Studio MVC 3 项目的结构，以及各个部分如何组合在一起。我们还涉及了 MVC 框架的两个最重要的特性：约定和可扩展性。在接下来的章节中，随着我们更深入地探讨 MVC 框架的运作方式，我们将反复回到这些主题。

