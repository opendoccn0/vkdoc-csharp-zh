# MVC 项目概述

在深入探讨特定 MVC 框架功能的细节之前，我们将提供一些额外的背景信息。本章概述了 ASP.NET MVC 应用程序的结构和性质，包括你必须遵循的默认项目结构和命名约定。

### 使用 Visual Studio MVC 项目

当你创建一个新的 MVC 项目时，Visual Studio 会提供不同的起始点供你选择：空、基本、Internet 应用程序、Intranet 应用程序、移动应用程序和 Web API，如图 12-1 所示。

![图片](img/9781430242369_Fig12-01.jpg)

*图 12-1. 选择 MVC 项目的初始配置*

在前面的章节中，我们已经向你展示了前两个模板。`空`项目模板是我们之前在第 2 章中用于 RSVP 应用程序的模板，它只包含 MVC 框架所需的最少文件。

我们在第 7 章创建 `SportsStore` 应用程序时使用了`基本`项目模板，它在为`空`项目创建的结构基础上，补充了一些布局、JavaScript 库文件以及用于 HTML 表单元素和验证的 CSS 样式。我们自己在项目中使用的是`基本`模板，因为脚本文件和其他附加内容很有用，但我们仍然可以自由地自行实现项目的重要部分，就像我们为 SportsStore 应用程序所做的那样。

`Internet 应用程序`和`Intranet 应用程序`模板则填充了项目，以提供一个更完整的起点，它们使用了适用于 Internet 和 Intranet 应用程序的不同身份验证机制。`移动应用程序`模板是`Internet 应用程序`模板的一个变体，针对移动设备进行了优化（我们将在第 24 章中解释针对移动设备的新 MVC 4 特性）。最后一个模板`Web API`创建了一个项目，让你开始使用新的 MVC 4 Web API 特性，我们将在第 25 章中对此进行解释。

你可以在图 12-2 中看到三个差异最大的模板之间的区别，其中我们展示了`基本`、`Internet 应用程序`和`Intranet 应用程序`模板的解决方案资源管理器内容。

![图片](img/9781430242369_Fig12-02.jpg)

*图 12-2. 空、Internet 应用程序和 Intranet 应用程序模板创建的初始内容*

你可以看到`Internet 应用程序`项目最为复杂，这是因为它实现了一个完整的用户管理和身份验证系统，这需要大量不同的视图。`Intranet 应用程序`项目能够依赖 Windows 身份验证来处理用户管理和密码更改等任务，而`基本`模板则完全没有提供默认的身份验证机制。

我们主要使用`空`和`基本`模板，并建议你也这样做。其他项目模板中的默认功能有点过于通用，实用性不强，并且需要大量工作才能变得有用。从头开始构建项目会得到更好的结果。

无论你选择哪个模板，你都会注意到生成的项目具有非常相似的结构。MVC 项目中的某些项目具有特殊作用，这些作用被硬编码到 ASP.NET 或 MVC 框架中。其他项目则遵循命名约定。我们在表 12-1 中描述了这些文件和文件夹中的每一个。

![图片](img/tab_12_1.jpg)

![图片](img/tab_12_1a.jpg)

表 12-2 描述了在 MVC 项目中如果存在则具有特殊含义的文件夹和文件。

![图片](img/tab_12_2.jpg)

![图片](img/tab_12_2a.jpg)

> **注意** 除了 `/Areas` 之外，表 12-2 中的项目是核心 ASP.NET 平台的一部分，与 MVC 应用程序关系不大。Adam 在他的著作 *Applied ASP.NET 4.5 in Context* 和 *Pro ASP.NET 4.5*（均由 Apress 出版）中详细介绍了底层的 ASP.NET 特性。

#### 理解 MVC 约定

MVC 项目中有两种约定。第一种实际上只是关于你可能希望如何构建项目的建议。例如，通常将 JavaScript 文件放在 `Scripts` 文件夹中。其他 MVC 开发者期望在那里找到它们，并且 Visual Studio 也会将新 MVC 项目的初始 JavaScript 文件放在那里。但你可以自由地重命名 `Scripts` 文件夹，或者完全删除它，并将脚本放在任何你喜欢的地方。这不会阻止 MVC 框架运行你的应用程序。

另一种约定源于*约定优于配置*原则，这也是 Ruby on Rails 如此受欢迎的主要卖点之一。例如，约定优于配置意味着你不需要显式配置控制器及其视图之间的关联。你只需为文件遵循特定的命名约定，一切就能正常工作。在处理这种约定时，更改项目结构的灵活性较小。以下各节解释了用于替代配置的约定。

> **提示** 如果你使用自定义视图引擎（我们将在第 18 章中介绍），所有约定都可以更改，但这并非轻率之举，并且在大多数情况下，这些就是你将在 MVC 项目中处理的约定。

##### 遵循控制器类的约定

控制器类的名称必须以 `Controller` 结尾，例如 `ProductController`、`AdminController` 和 `HomeController`。

在项目其他地方引用控制器时（例如使用 HTML 辅助方法时），你指定名称的第一部分（例如 `Product`），MVC 框架会自动将 `Controller` 附加到该名称，并开始查找控制器类。

> **提示** 你可以通过创建自己的 `IControllerFactory` 接口实现来更改此行为，我们将在第 17 章中介绍。

##### 遵循视图的约定

视图和分部视图应放在 `/Views/`*`控制器名称`* 文件夹中。例如，与 `ProductController` 类关联的视图应放在 `/Views/Product` 文件夹中。

> **提示** 请注意，我们从 `Views` 文件夹中省略了类名中的 `Controller` 部分；我们使用 `/Views/Product` 文件夹，*而不是* `/Views/ProductController`。起初这似乎违反直觉，但很快就会成为习惯。

MVC 框架期望操作方法的默认视图以该方法命名。例如，与名为 `List` 的操作方法关联的默认视图应命名为 `List.cshtml`。因此，对于 `ProductController` 类中的 `List` 操作方法，默认视图应位于 `/Views/Product/List.cshtml`。

当你在操作方法中返回调用 `View` 方法的结果时，会使用默认视图，如下所示：

```
return View();
```

你可以通过名称指定不同的视图，如下所示：

```
return View("MyOtherView");
```

请注意，我们不包含文件扩展名或视图的路径。在查找视图时，MVC 框架首先在以控制器命名的文件夹中查找，然后在 `/Views/Shared` 文件夹中查找。这意味着我们可以将多个控制器共用的视图放在 `/Views/Shared` 文件夹中，框架会找到它们。



##### 遵循布局约定

布局的命名约定是在文件名前加上下划线（`_`）字符，并且布局文件放置在 `/Views/Shared` 文件夹中。当使用除“空”项目模板以外的所有模板时，Visual Studio 会创建一个名为 `_Layout.cshtml` 的布局。该布局通过 `/Views/_ViewStart.cshtml` 文件默认应用于所有视图。

如果你不希望默认布局应用于视图，可以在 `_ViewStart.cshtml` 中更改设置（或完全删除该文件），以便在视图中指定其他布局，如下所示：

```
@{
    Layout = "~/Views/Shared/MyLayout.cshtml";
}
```

或者，你可以禁用某个特定视图的任何布局，如下所示：

```
@{
    Layout = null;
}
```

### 调试 MVC 应用程序

调试 ASP.NET MVC 应用程序的方式与调试 ASP.NET Web Forms 应用程序完全相同。Visual Studio 调试器是一个功能强大且灵活的工具，具有许多特性和用途。本书只能浅尝辄止，但在接下来的章节中，我们将向你展示如何设置调试器，并在 MVC 项目上执行不同的调试活动。

#### 创建项目

为了演示调试器的使用，我们使用 `Basic` 模板创建了一个新的 MVC 项目。我们将项目命名为 `DebuggingDemo`，并勾选了创建单元测试项目的选项，如图 12-3 所示。

![图片](img/9781430242369_Fig12-03.jpg)

*图 12-3. 创建 DebuggingDemo 项目*

创建一个名为 `Home` 的新控制器，并将其内容设置为与清单 12-1 一致。操作方法中的语句并没有做什么有趣的事情，但我们将用它们来演示不同的调试功能。

*清单 12-1. Home 控制器的初始内容*

```
using System.Web.Mvc;

namespace DebuggingDemo.Controllers {

    public class HomeController : Controller {

        public ActionResult Index() {

            int firstVal = 10;
            int secondVal = 5;
            int result = firstVal / secondVal;

            ViewBag.Message = "Welcome to ASP.NET MVC!";

            return View(result);
        }
    }
}
```

右键单击 `Index` 操作方法，从弹出菜单中选择 `添加视图`，然后创建一个新视图。将 `模型` 类设置为 `int`，并取消勾选使用布局的选项，如图 12-4 所示。

![图片](img/9781430242369_Fig12-04.jpg)

*图 12-4. 创建视图*

单击 `添加` 按钮，并将视图的内容编辑为与清单 12-2 一致。这是一个非常简单的视图，仅显示我们在 `Index` 操作方法中定义的视图模型值和视图包属性。

*清单 12-2. Index.cshtml 视图的初始内容*

```
@model int

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="~/Content/Site.css" rel="stylesheet" type="text/css" />
    <title>Index</title>
</head>
<body>
    <h2 class="message">@ViewData["Message"]</h2>
    <p>
        The calculation result value is: @Model
    </p>
</body>
</html>
```

我们需要做的最后一个准备步骤是向 `/Content/Site.css` 文件添加一个样式，如清单 12-3 所示。

*清单 12-3. 向 /Content/Site.css 文件添加样式*

```
...
.message {
    font-size: 20pt;
    text-decoration: underline;
}
...
```

#### 启动 Visual Studio 调试器

在 MVC 框架应用程序中进行调试的方式与其他类型的 Visual Studio 应用程序不同。Visual Studio 默认配置了调试功能，但了解如何更改配置是很有用的。

重要的设置位于项目根文件夹的 `Web.config` 文件中，可以在 `system.web` 元素中找到，如清单 12-4 所示。

*清单 12-4. Web.config 文件中的 debug 属性*

```
...
<system.web>
  <httpRuntime targetFramework="4.5" />
<compilation debug="true" targetFramework="4.5" />
  <pages>
    <namespaces>
      <add namespace="System.Web.Helpers" />
      <add namespace="System.Web.Mvc" />
      <add namespace="System.Web.Mvc.Ajax" />
      <add namespace="System.Web.Routing" />
      <add namespace="System.Web.WebPages" />
    </namespaces>
  </pages>
</system.web>
...
```

MVC 框架项目中的大量编译是在应用程序于 IIS 中运行时完成的，因此你需要确保在开发过程中，`compilation` 元素上的 `debug` 属性设置为 `true`。这可以确保调试器能够对通过按需编译生成的类文件进行操作。

![图片](img/square.jpg) **警告** 在未禁用调试设置的情况下，请勿将应用程序部署到生产服务器。我们将在第 26 章中解释原因。

除了 `Web.config` 文件之外，我们还需要确保 Visual Studio 在其创建的类文件中包含调试信息——这并非至关重要，但如果不同的调试设置不同步，可能会导致问题。确保在 Visual Studio 工具栏中选择了 `Debug` 配置，如图 12-5 所示。

![图片](img/9781430242369_Fig12-05.jpg)

*图 12-5. 选择 Debug 配置*

要调试 MVC 框架应用程序，请从 Visual Studio 的 `调试` 菜单中选择 `开始调试`，或单击 Visual Studio 工具栏中的绿色箭头（你可以在图 12-4 中看到它，位于将用于显示应用程序的浏览器名称旁边——此处为 Internet Explorer）。

如果在启动调试器时 `Web.config` 文件中的 `debug` 属性设置为 `false`，则 Visual Studio 将显示如图 12-6 所示的对话框。选择允许 Visual Studio 编辑 `Web.config` 文件的选项，然后单击 `确定` 按钮，调试器将启动。

![图片](img/9781430242369_Fig12-06.jpg)

*图 12-6. 当 Web.config 文件禁用调试时 Visual Studio 显示的对话框*

此时，你的应用程序将启动并显示在一个新的浏览器窗口中，如图 12-7 所示。

![图片](img/9781430242369_Fig12-07.jpg)

*图 12-7. 运行调试器*

调试器将附加到你的应用程序，但在调试器中断之前你不会注意到任何差异（我们将在下一节解释这意味着什么）。要停止调试器，请从 Visual Studio 的 `调试` 菜单中选择 `停止调试`，或关闭浏览器窗口。

#### 使 Visual Studio 调试器中断

附加了调试器运行的应用程序将正常运行，直到发生*中断*，此时应用程序的执行会暂停，控制权移交给调试器。此时，你可以检查和控制应用程序的状态。中断的发生主要有两个原因：到达断点时以及出现未处理的异常时。你将在以下章节中看到这两种情况的示例。

![图片](img/square.jpg) **提示** 你可以在调试器运行期间随时通过从 Visual Studio 的 `调试` 菜单中选择 `全部中断` 来手动中断调试器。



#### 使用断点

*断点*是一条指令，它告诉调试器暂停应用程序的执行，并将控制权交给程序员。此时，你可以检查应用程序的状态，了解正在发生的情况，并且可以选择恢复执行。

要创建断点，请右键单击一条代码语句，然后从弹出菜单中选择`断点` ![Image](img/U001.jpg) `插入断点`。作为演示，在`Home`控制器的`Index`操作方法中的第一条语句上应用一个断点，你会看到文本编辑器的左侧边缘出现一个红点，如图 12-8 所示。

![Image](img/9781430242369_Fig12-08.jpg)

*图 12-8\. 在 Index 操作方法的第一条语句上应用断点*

要查看断点的效果，请从 Visual Studio 的`调试`菜单中选择`开始调试`来启动调试器。应用程序将一直运行，直到到达应用了断点的语句，此时调试器会中断，暂停应用程序的执行并将控制权交还给我们。

Visual Studio 会用黄色高亮显示执行被暂停的位置，如图 12-9 所示。

![Image](img/9781430242369_Fig12-09.jpg)

*图 12-9\. 命中断点*

![Image](img/square.jpg) **注意** 只有当断点关联的语句被执行时，断点才会被触发。我们的示例断点在启动应用程序时立即被触发，因为它位于默认 URL 请求到来时被调用的操作方法内部。如果你将断点放置在另一个操作方法内部，则必须使用浏览器请求与该方法关联的 URL。这可能意味着你需要像用户一样操作应用程序，或者直接在浏览器窗口中导航到该 URL。

一旦你控制了应用程序的执行，就可以移动到下一条语句，跟踪执行进入其他方法，并全面探索应用程序的状态——你可以使用工具栏按钮或 Visual Studio `调试`菜单中的项目来完成这些操作。

除了让你控制应用程序的执行外，Visual Studio 还提供了大量关于应用程序状态的有用信息——事实上，信息量非常大，本书中我们只能展示一些基础知识。

#### 在代码编辑器中查看数据值

断点最常见的用途是尝试追踪代码中的错误。在修复错误之前，你必须弄清楚发生了什么，而 Visual Studio 提供的最有用的功能之一就是能够在代码编辑器中直接查看和监视变量的值。

例如，使用调试器启动应用程序，并等待我们在上一节中添加的断点被触发。当调试器中断时，将鼠标指针悬停在定义`result`变量的语句上。你会看到一个小弹出窗口显示当前值，如图 12-10 所示。弹出窗口可能难以辨认，因此我们在图中显示了一个放大版本。

![Image](img/9781430242369_Fig12-10.jpg)

*图 12-10\. 在 Visual Studio 代码编辑器中显示变量的值*

`Index`操作方法中的语句执行尚未到达为`result`变量赋值的位置，因此 Visual Studio 向我们显示默认值，对于`int`类型来说，默认值是`0`。选择 Visual Studio `调试`菜单中的`逐过程`菜单项（或按`F10`），将执行点前进到定义`ViewBar.Message`属性的语句，然后再次将鼠标悬停在`result`变量上。我们执行了为`result`变量赋值的语句，你可以在图 12-11 中看到效果。

![Image](img/9781430242369_Fig12-11.jpg)

*图 12-11\. 为变量赋值的效果*

我们在开始追踪错误的过程中经常使用这个功能，因为它能让你立即洞察应用程序内部正在发生的事情，对于发现`null`值尤其有用，`null`值表示变量尚未被赋值（根据我们的经验，这是许多错误的根源）。

你会注意到弹出窗口中值的右侧有一个图钉图标。如果你点击它，弹出窗口将变为永久显示，并在变量值发生变化时进行指示——这使你能够监视一个或多个变量，并查看它们何时发生变化以及它们的新值是什么。

#### 在调试器窗口中查看应用程序状态

Visual Studio 提供了许多不同的窗口，你可以在断点后执行暂停时使用它们来获取应用程序的信息。`调试` ![Image](img/U001.jpg) `窗口`菜单中显示了所有可用窗口的完整列表，但其中最有用的两个是`局部变量`和`调用堆栈`窗口。`局部变量`窗口会自动显示当前作用域中所有变量的值，如图 12-12 所示。这为你提供了一个关于可能感兴趣的变量的综合视图。

![Image](img/9781430242369_Fig12-12.jpg)

*图 12-12\. 局部变量窗口*

其值被上一条执行的语句更改的变量以红色显示——在图中，`result`变量是红色的，因为我们刚刚执行了为其赋值的语句。

`局部变量`窗口中显示的变量集会在你浏览应用程序时发生变化，但如果你想全局监视某个变量，可以右键单击`局部变量`窗口中显示的某个项目，然后选择`添加监视`选项。`监视`窗口中的项目不会随着你在应用程序中执行语句而改变，为你提供了一个固定的参考点。

`调用堆栈`窗口显示导致当前语句被执行的调用序列。如果你试图找出奇怪的行为，这会非常有帮助，因为你可以展开调用堆栈并探索导致断点被触发的情况。（我们没有在图中展示`调用堆栈`窗口，因为我们简单的示例应用程序没有足够的调用深度来提供有用的见解——但我们建议你探索这个窗口以及其他 Visual Studio 窗口，以便更好地了解调试器能够提供哪些信息。）

![Image](img/square.jpg) **提示** 你可以向视图添加断点。例如，这对于检查视图模型属性的值非常有用。向视图添加断点的方法与在代码文件中相同：右键单击你感兴趣的 Razor 语句，然后选择`断点` ![Image](img/U001.jpg) `插入断点`。



#### 关于异常中断

未处理的异常是开发中不可避免的现实。我们在项目中大量进行单元测试和集成测试的原因之一，就是为了最大程度降低此类异常在生产环境中发生的可能性。当 Visual Studio 调试器检测到未处理的异常时，它会自动中断。

![Image](img/square.jpg) **注意** 只有*未处理*的异常才会导致调试器中断。如果你在 `try...catch` 块中捕获并处理了异常，则该异常变为*已处理*。已处理的异常是一种有用的编程工具，用于表示方法无法完成其任务并需要通知其调用者的场景。未处理的异常则是不好的，因为它们代表了我们未尝试补偿的意外情况（并且因为它们会将用户带入错误页面）。

为了演示异常中断，我们对 `Index` 操作方法做了一个小改动，如清单 12-5 所示。

*清单 12-5. 添加一条会导致异常的语句*

```
using System.Web.Mvc;

namespace DebuggingDemo.Controllers {

    public class HomeController : Controller {

        public ActionResult Index() {

            int firstVal = 10;
            int secondVal = 0;
            int result = firstVal / secondVal;

            ViewBag.Message = "Welcome to ASP.NET MVC!";

            return View(result);
        }
    }
}
```

我们将 `secondVal` 变量的值改为 `0`，这会导致 `firstVal` 除以 `secondVal` 的语句引发异常。

![Image](img/square.jpg) **注意** 我们还通过右键单击边距中的断点图标并从弹出菜单中选择 `Delete Breakpoint`，移除了 `Index` 操作方法中的断点。

当你启动调试器时，应用程序将一直运行直到抛出异常——此时异常帮助器弹出窗口会出现，如图 Figure 12-13 所示。

![Image](img/9781430242369_Fig12-13.jpg)

*图 12-13. 异常帮助器*

异常帮助器会提供异常的详细信息。当调试器因异常中断时，你可以检查应用程序状态并控制执行，就像命中断点一样。

#### 使用编辑并继续

Visual Studio 一个有趣的调试功能叫做*编辑并继续*。当调试器中断时，你可以编辑代码，然后继续调试。Visual Studio 会重新编译你的应用程序，并重新创建调试器中断时的应用程序状态。

##### 启用编辑并继续

我们需要在两个地方启用编辑并继续：

*   在 `Debugging` 选项的 `Edit and Continue` 部分（从 Visual Studio `Tools` 菜单中选择 `Options`），确保勾选了 `Enable Edit and Continue`，如图 Figure 12-14 所示。

![Image](img/9781430242369_Fig12-14.jpg)

*图 12-14. 在选项对话框中启用编辑并继续*

*   在项目属性中（从 Visual Studio `Project` 菜单中选择 `DebuggingDemo Properties`），点击 `Web` 部分，确保勾选了 `Enable Edit and Continue`，如图 Figure 12-15 所示。

![Image](img/9781430242369_Fig12-15.jpg)

*图 12-15. 在项目属性中启用编辑并继续*

##### 修改项目

编辑并继续功能有些挑剔。在某些条件下它无法工作。`HomeController` 类的 `Index` 操作方法中就存在这样一个条件：使用了动态对象。为了解决这个问题，我们注释掉了 `HomeController.cs` 类中使用视图包的那一行，如清单 12-6 所示。

*清单 12-6. 从 Index 方法中移除 ViewBag 调用*

```
using System.Web.Mvc;

namespace DebuggingDemo.Controllers {

    public class HomeController : Controller {

        public ActionResult Index() {

            int firstVal = 10;
            int secondVal = 0;
            int result = firstVal / secondVal;

            // This statement has been commented out
            //ViewBag.Message = "Welcome to ASP.NET MVC!";

            return View(result);
        }
    }
}
```

我们需要在 `Index.cshtml` 视图中进行相应的更改，如清单 12-7 所示。

*清单 12-7. 从视图中移除 ViewBag 调用*

```
@model int

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="~/Content/Site.css" rel="stylesheet" type="text/css" />
    <title>Index</title>
</head>
<body>
    <!-- This element has been commented out -->
    <!--<h2 class="message">@ViewData["Message"]</h2>-->
    <p>
        The calculation result value is: @Model
    </p>
</body>
</html>
```

##### 编辑并继续操作

我们准备演示编辑并继续功能。首先从 Visual Studio `Debug` 菜单中选择 `Start Debugging`。应用程序将在附加调试器的情况下启动，并一直运行到 `Index` 方法中执行简单计算的那一行。第二个参数的值是零，这会导致抛出异常。此时，调试器暂停执行，异常帮助器弹出（就像 Figure 12-13 中显示的那样）。

在异常帮助器窗口中点击 `Enable editing` 链接。在代码编辑器中，将鼠标移到 `secondVal` 变量上，点击弹出窗口中显示的值。输入 `5` 作为新值，如图 Figure 12-16 所示。

![Image](img/9781430242369_Fig12-16.jpg)

*图 12-16. 更改变量的值*

现在从 Visual Studio `Debug` 菜单中选择 `Continue` 以恢复应用程序的执行。你分配给变量的新值将用于生成 `result` 变量的值，产生如图 Figure 12-17 所示的输出。

![Image](img/9781430242369_Fig12-17.jpg)

*图 12-17. 使用编辑并继续功能修正错误的效果*

花点时间思考一下这里发生了什么。我们启动了一个有错误的应用程序——试图将一个值除以零。调试器检测到异常并停止了程序执行。我们编辑了代码来修复这个错误，将对变量的引用替换为字面值 `5`。然后我们告诉调试器继续执行。

此时，Visual Studio 重新编译了我们的应用程序，以便我们的更改包含在构建过程中，重新开始执行，重新创建了导致异常的状态，然后像往常一样继续。浏览器接收到了渲染后的结果，这反映了我们的修正。

如果没有编辑并继续，我们需要停止应用程序，进行更改，编译应用程序，然后重新启动调试器。然后我们需要使用浏览器重复执行直到调试器中断的步骤。避免这最后一步可能是最重要的。复杂的错误可能需要通过应用程序执行许多步骤才能重现，而无需一遍又一遍地重复这些步骤就能测试潜在修复的能力，可以节省程序员的时间并保持理智。

### 总结

在本章中，我们向你展示了 Visual Studio MVC 项目的结构以及各个部分如何组合在一起。我们还提到了 MVC 框架最重要的特性之一：约定。在接下来的章节中，随着我们更深入地探讨 MVC 框架的运作方式，我们将反复回到这些主题。

## 第 13 章

![Image](img/3squ.jpg)



