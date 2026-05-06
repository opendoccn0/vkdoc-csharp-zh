# SportsStore：移动端

智能手机和平板电脑等设备的普及是无法回避的，如果你希望将应用程序交付给最广泛的受众，你将不得不拥抱移动网络浏览器的世界。如果我听起来不那么热情，那是因为“移动网络浏览器”这个短语涵盖了从快速、功能强大、现代的浏览器（可以与出色的桌面浏览器相媲美）到缓慢、不一致和过时的浏览器。

底线是，为移动用户提供良好的体验是*困难的*——比仅仅为桌面用户提供内容要困难得多。这需要仔细的规划、设计和大量的测试——即便如此，也很容易被新的智能手机或平板电脑打个措手不及。

## 将移动 Web 开发置于上下文中

MVC Framework 确实有一些功能可以帮助进行移动开发。但是，MVC Framework 是一个服务器端框架，它接收 HTTP 请求并生成 HTML 响应，它在处理针对移动客户端时会遇到的巨大能力差异方面能做的事情有限。MVC Framework 能够提供帮助的程度取决于你采用的移动策略。你可以遵循三种基本的移动 Web 策略，我将在以下部分中描述它们。

![image](img/sq.jpg) **注意** 还有第四种选择，即创建原生应用程序，但我在这里不讨论，因为它不直接涉及 MVC Framework，或者就此而言，不涉及 Web 应用程序。

### 什么都不做（或者尽可能少做）

什么都不做可能看起来是一个奇怪的想法，但一些移动设备能够处理为桌面客户端开发的内容。许多——诚然是最新的——拥有高分辨率、高密度显示屏、充足的内存以及能够快速渲染 HTML 和运行 JavaScript 的浏览器。如果你的应用程序要求不是太高，你可能会发现许多移动设备在显示你的应用程序内容时根本不会遇到任何问题。例如，图 10-1 显示了 iPad 如何未经任何修改就显示 SportsStore 应用程序。

![9781430265290_Fig10-01.jpg](img/9781430265290_Fig10-01.jpg)

图 10-1。在平板电脑上显示 SportsStore 应用程序



它的表现相当不错。唯一的问题是分页链接超出了页面底部，这可以通过调整页面布局或更改每页显示的产品数量来轻松解决。

![image](img/sq.jpg) **注意** 我在本章中展示的截图均通过 [browserstack.com](http://browserstack.com) 获取，这是我个人项目中使用的跨平台浏览器测试服务。它并非完美无缺：在高峰时段使用时常会变慢，从美国境外访问时可能不稳定，而且移动设备是模拟的。我主要用它来支持桌面浏览器，这部分功能更稳定，但我也能获得不错的效果，而且无需维护自己的模拟器集。你可以免费试用，以便跟随本章示例操作。如果你想选择其他服务，市场上也有大量竞争对手。请注意，我与 Browser Stack 仅存在普通客户关系，我支付全价费用，并未获得任何特殊待遇。

## 使用响应式设计

下一个策略是创建能够根据设备能力自适应显示的内容，这被称为*响应式设计*。CSS 标准提供了根据设备能力改变元素样式的功能，这种技术最常用于根据屏幕宽度调整内容布局。

响应式设计由客户端通过 CSS 处理，而非由 MVC 框架直接管理。我将在我的《Pro ASP.NET MVC 5 Client》一书中深入探讨响应式设计，但为了演示如何应用该技术（以及一些*确实*涉及 MVC 框架的注意事项），我将使用 Bootstrap 库中包含的一些响应式功能——我一直用该库来设计 SportsStore 应用的样式（它已成为微软在 Visual Studio 2013 的 MVC 5 项目模板中包含的库之一）。

我的目标是调整应用主体部分的布局，使其能在 iPhone 上正常显示。我的“无为而治”策略在这种设备上并不奏效，因为它的屏幕很窄，如图 10-2 所示。

![9781430265290_Fig10-02.jpg](img/9781430265290_Fig10-02.jpg)

图 10-2. 在智能手机上显示 SportsStore 应用

我将分部分解决这个问题，重点关注布局的不同方面。我的目标是保留应用的所有功能，但以不同的方式呈现。

![image](img/sq.jpg) **注意** MVC 框架并非响应式设计的积极参与者。它向所有浏览器发送相同的内容，让它们自行决定需要显示哪些部分。这意味着在 Visual Studio 项目中为响应式设计添加单元测试没有合理的方式。这是一种需要在客户端仔细测试的技术，且难以自动化。

## 创建响应式页眉

我将从页面头部开始，其中包含 SportsStore 名称、购物车摘要和结账按钮。虽然最简单的解决方案是移除 SportsStore 名称，为其余内容腾出足够空间，但我决定保留它（请参阅侧边栏《接受品牌化的现实》），并将所有内容重新排列成两行。

### 接受品牌化的现实

释放屏幕空间最简单的方法之一是从应用中移除品牌标识。我仅以文本形式显示 SportsStore 名称，但你可以看到它占据了屏幕的多少空间。在桌面上还算适度的品牌标识，在智能手机上就成了空间占用大户。

然而，移除品牌标识很困难。并非出于技术原因，而是因为大多数品牌团队痴迷于在所有东西上铺满品牌标识。这就是为什么会议室里有公司品牌的笔，休息室里有公司品牌的杯子，以及每 18 个月你就会收到带有新 Logo 的名片。公司如此频繁地更换品牌，是因为从事品牌工作的人内心深处知道，他们没有真正的工作，而对 Logo 和配色方案的持续强调制造了一种忙碌的狂热，让他们从每时每刻萦绕心头的存在主义恐惧中分心。

我的建议是接受这样一个事实：即使是在最小、性能最差的设备上，也总会有一部分屏幕空间被品牌标识占据。你或许想反抗这种想法，但品牌团队通常隶属于市场部，市场部向销售副总裁汇报，而销售副总裁与 CEO 有直接联系，因为董事会只关心收入。有些争论是注定赢不了的。

在清单 10-1 中，你可以看到我如何在 `SportsStore.WebUI` 项目的 `_Layout.cshtml` 文件中调整了页眉内容。

**清单 10-1.** 向 `_Layout.cshtml` 文件添加响应式内容

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <link href="∼/Content/ErrorStyles.css" rel="stylesheet" />
    <title>@ViewBag.Title</title>
    <style>
        .navbar-right {
            float: right !important;
            margin-right: 15px; margin-left: 15px;
        }
    </style>
</head>
<body>
    <div class="navbar navbar-inverse">
        <a class="navbar-brand" href="#">
            <span class="hidden-xs">SPORTS STORE</span>
            <div class="visible-xs">SPORTS</div>
            <div class="visible-xs">STORE</div>
        </a>
        @Html.Action("Summary", "Cart")
    </div>
    <div class="row panel">
        <div id="categories" class="col-xs-3">
            @Html.Action("Menu", "Nav")
        </div>
        <div class="col-xs-8">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

Bootstrap 定义了一组类，可根据设备屏幕宽度显示或隐藏元素。你可以通过 CSS *媒体查询*手动实现这一点，但 Bootstrap 类已与其他样式集成。

对于 SportsStore 品牌标识，我使用了 `visible-xs` 和 `hidden-xs` 类，在窗口宽度低于 768 像素时，将文本切换为垂直显示的两行。Bootstrap 提供了成对的类，用于在不同浏览器窗口大小下显示和隐藏元素，其名称以 `visible-` 或 `hidden-` 开头。我在示例中使用了 `–xs` 类（即 `visible-xs` 和 `hidden-xs`）。`*-sm` 类适用于宽度超过 768 像素的窗口，`*-md` 类适用于宽度超过 992 像素的窗口，`*-lg` 类适用于宽度超过 1200 像素的窗口。

![image](img/sq.jpg) **警告** 像 Bootstrap 提供的这类响应式 CSS 功能，是基于浏览器窗口大小而非设备屏幕大小。移动设备浏览器通常全屏显示，这意味着窗口大小与屏幕大小一致，但你不能总是依赖这一点。与往常一样，你需要针对目标设备进行测试，以确保没有做出可能让你措手不及的假设。



通过启动应用程序并在常规桌面浏览器中查看产品列表，您可以观察到这些更改的效果，这样做的好处是能够自由调整窗口大小。将窗口缩小（宽度小于 786 像素），您会看到 SportsStore 文本被分割成两行，如图 10-3 所示。

![9781430265290_Fig10-03.jpg](img/9781430265290_Fig10-03.jpg)

图 10-3. 使用 Bootstrap 响应式设计功能调整应用程序品牌标识

这看起来可能只是一个小改动，但在较小的屏幕上却能产生巨大影响，尤其是与我修改的 `Views/Cart/Summary.cshtml` 文件（该视图提供购物车及其内容的摘要）中的更改相结合时。您可以在清单 10-2 中看到我所做的更改。

**清单 10-2**. 向 `Summary.cshtml` 文件添加响应式内容

```
@model SportsStore.Domain.Entities.Cart

<div class="navbar-right hidden-xs">
    @Html.ActionLink("Checkout", "Index", "Cart",
    new { returnUrl = Request.Url.PathAndQuery },
    new { @class = "btn btn-default navbar-btn" })
</div>

<div class="navbar-right visible-xs">
    <a href=@Url.Action("Index", "Cart", new { returnUrl = Request.Url.PathAndQuery })
       class="btn btn-default navbar-btn">
        <span class="glyphicon glyphicon-shopping-cart"></span>
    </a>
</div>

<div class="navbar-text navbar-right">
    <b class="hidden-xs">Your cart:</b>
    @Model.Lines.Sum(x => x.Quantity) item(s),
    @Model.ComputeTotalValue().ToString("c")
</div>
```

这与我在 `_Layout.cshtml` 文件中使用的技术相同，即有选择地显示和隐藏内容。不过，在此例中，我在小屏幕上隐藏了标准的“立即结账”按钮，并使用 Bootstrap 包中包含的一个图标将其替换为图标按钮。

Bootstrap 图标通过 `span` 元素应用，这意味着我无法使用 `Html.ActionLink` 辅助方法，因为它无法让我设置所创建元素的内容。因此，我直接定义 `a` 元素，并使用 `Url.Action` 辅助方法（我将在第 23 章中详细介绍）为 `href` 属性生成 URL。结果是一个 `a` 元素，其属性与 `Html.ActionLink` 方法创建的相同，但包含一个 `span` 元素。您可以在图 10-4 中看到我对两个文件所做的更改效果，该图显示了在 iPhone 上显示的页眉内容。

![9781430265290_Fig10-04.jpg](img/9781430265290_Fig10-04.jpg)

图 10-4. 在 iPhone 模拟器上显示的修改后的 SportsStore 页眉

## 移动优先与桌面优先

大多数 Web 应用程序项目都从桌面客户端开始，然后添加对移动客户端的支持，正如我在本书中所做的那样。这被称为*桌面优先*设计/开发，一个常见的问题是，在移动客户端工作开始之前，服务器端开发通常已基本完成，导致移动端体验不佳，只能从为功能更强大的桌面客户端设计的功能中拼凑出来。

还有一种替代理念称为*移动优先*设计/开发，顾名思义，它以移动客户端作为应用程序的基础，并添加功能以利用功能更强大的桌面浏览器。

换句话说，桌面优先倾向于从完整的功能集开始，并为能力较弱的设备优雅降级；而移动优先则倾向于从较小的功能集开始，并为能力较强的设备优雅增强。

两种方法各有优点，我倾向于桌面优先开发，因为让桌面浏览器从本地开发工作站加载内容很容易，而在真实的移动硬件上操作时，这可能会出奇地困难。我习惯于编写-编译-检查的紧凑循环（这意味着频繁地在浏览器中重新加载 URL），而要在移动设备上实现同样的循环，需要经历重重障碍，这让我感到沮丧。

将任何用户群体放在首位，其风险在于会为另一群体创造低劣的体验，只是将痛苦转移了而已。移动优先设计的支持者经常辩称，当从基本功能开始并逐步扩展时，这种情况不会发生，但我的经验并非如此。

在开始为*任何*设备进行开发*之前*，制定一个可靠的计划，明确要向*所有*设备提供哪些功能和布局，这一点至关重要。有了这样的计划，从哪种设备开始就无关紧要了，关键是，应用程序的服务器端部分将从零开始构建，以支持全范围的客户端。

## 创建响应式产品列表

为了完成我的响应式适配，我需要一个能在窄屏设备上显示的产品列表。我遇到的最大问题是分类按钮占用的水平空间。我打算将这些按钮移开，让单个产品描述占据整个显示宽度。在清单 10-3 中，您可以看到我进一步修改了 `_Layout.cshtml` 文件。

**清单 10-3**. 在 `_Layout.cshtml` 文件中创建响应式产品列表

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <link href="∼/Content/ErrorStyles.css" rel="stylesheet" />
    <title>@ViewBag.Title</title>
    <style>
        .navbar-right {
            float: right !important;
            margin-right: 15px; margin-left: 15px;
        }
    </style>
</head>
<body>
    <div class="navbar navbar-inverse">
        <a class="navbar-brand" href="#">
            <span class="hidden-xs">SPORTS STORE</span>
            <div class="visible-xs">SPORTS</div>
            <div class="visible-xs">STORE</div>
        </a>
        @Html.Action("Summary", "Cart")
    </div>
    <div class="row panel">
        <div class="col-sm-3 hidden-xs">
            @Html.Action("Menu", "Nav")
        </div>
        <div class="col-xs-12 col-sm-8">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

在布局中只能调用一次 `RenderBody` 方法。我将在第 20 章中详细介绍布局的细节，但这种限制带来的影响是，我无法创建多组用于显示和隐藏的元素，每组都包含一个 `RenderBody` 调用。相反，我需要更改包含 `RenderBody` 方法调用的网格布局，使布局中的元素能够根据视图中的内容进行适配。

我在第 7 章中使用 Bootstrap 网格来构建 `_Layout.cshtml` 文件内容的原因之一，就是它包含一些响应式设计功能，让我能够绕过 `RenderBody` 的限制。Bootstrap 网格布局支持 12 列，您可以通过应用一个类来指定元素将占据多少列，就像这样，这也是我在第 7 章中应用 Bootstrap 类的方式：

```
...
<div class="col-xs-8" >
    @RenderBody()
</div>
...
```

与我之前描述的 `hidden-*` 和 `visible-*` 类非常相似，Bootstrap 提供了一组类，这些类根据窗口宽度设置元素在网格中占据的列数。



`col-xs-*`类是固定的，不会根据屏幕宽度改变。我使用`col-xs-8`类告诉 Bootstrap，`div`元素应跨越 12 列中的 8 列，并且元素的可见性不应根据窗口宽度改变。`col-sm-*`类在窗口宽度为 768 像素或更宽时设置列，`col-md-*`类在窗口宽度为 992 像素或更宽时生效，最后，`col-lg-*`类在窗口宽度为 1200 像素或更宽时生效。基于此，以下是我应用于围绕`RenderBody`方法调用的`div`元素的类（来自清单 10-3）：

```
...
<div class="col-xs-12 col-sm-8">
    @RenderBody()
</div>
...
```

同时应用这两个类的效果是，`div`元素默认占据网格中的所有 12 列，当屏幕宽度为 768 像素或更宽时占据 8 列。网格中的其他列包含类别按钮，如下所示：

```
...
<div class="col-sm-3 hidden-xs" >
    @Html.Action("Menu", "Nav")
</div>
...
```

当屏幕宽度大于 768 像素时，此元素将占据 3 列，否则隐藏。结合我应用的其他类，效果是产品描述填充小窗口，并在较大窗口中与类别按钮共享可用空间。您可以在图 10-5 中看到这两种布局。我使用桌面浏览器来生成此图，因为我可以轻松改变窗口宽度。

![9781430265290_Fig10-05.jpg](img/9781430265290_Fig10-05.jpg)

图 10-5 在产品布局中使用响应式网格

## 帮助控制器选择视图

我不想让移动用户失去筛选产品的能力，这意味着我需要以不同的方式呈现类别。为此，我在`Views/Nav`文件夹中创建了一个名为`MenuHorizontal.cshtml`的新视图，其内容如清单 10-4 所示。

**清单 10-4** `MenuHorizontal.cshtml`文件的内容

```
@model IEnumerable<string>

<div class="btn-group btn-group-sm btn-group-justified">
   @Html.ActionLink("Home", "List", "Product", new { @class = "btn btn-default btn-sm" })

@foreach (var link in Model) {
        @Html.RouteLink(link, new {
           controller = "Product",
           action = "List",
           category = link,
           page = 1
       }, new {
           @class = "btn btn-default btn-sm"
                + (link == ViewBag.SelectedCategory ? " btn-primary" : "")
       })
    }
</div>
```

这是原始`Menu.cshtml`布局的变体，但使用了一个容器`div`元素和一些 Bootstrap 类来创建按钮的水平布局。然而，基本功能是相同的。我生成一组链接，用于按类别筛选产品。

类别按钮集通过`Nav`控制器的`Menu`操作方法生成，我需要更新该方法，使其根据按钮所需的方向选择正确的视图文件，如清单 10-5 所示。

**清单 10-5** 更新`NavController.cs`文件中的`Menu`操作方法

```
using System.Collections.Generic;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using System.Linq;

namespace SportsStore.WebUI.Controllers {

public class NavController : Controller {
        private IProductRepository repository;

public NavController(IProductRepository repo) {
            repository = repo;
        }

public PartialViewResult Menu(string category = null,
            bool horizontalLayout = false) {

ViewBag.SelectedCategory = category;

IEnumerable<string> categories = repository.Products
                                    .Select(x => x.Category)
                                    .Distinct()
                                    .OrderBy(x => x);

string viewName = horizontalLayout ? "MenuHorizontal" : "Menu";
            return PartialView(viewName, categories);
        }
    }
}
```

我为操作方法定义了一个新参数，用于指定方向，我使用该参数来选择传递给`PartialView`方法的视图文件名。为了设置此参数的值，我需要返回到`_Layout.cshtml`文件，如清单 10-6 所示。

**清单 10-6** 更新`_Layout.cshtml`文件以包含水平按钮

```
...
<body>
    <div class="navbar navbar-inverse">
        <a class="navbar-brand" href="#">
            <span class="hidden-xs">SPORTS STORE</span>
            <div class="visible-xs">SPORTS</div>
            <div class="visible-xs">STORE</div>
        </a>
        @Html.Action("Summary", "Cart")
    </div>
    <div class="visible-xs">
        @Html.Action("Menu", "Nav", new { horizontalLayout = true })
    </div>
    <div class="row panel">
        <div class="col-sm-3 hidden-xs">
            @Html.Action("Menu", "Nav")
        </div>
        <div class="col-xs-12 col-sm-8">
            @RenderBody()
            </div>
    </div>
</body>
...
```

`Html.Action`方法的可选第三个参数是一个对象，允许我为路由系统设置值，我将在第 15 章和第 16 章中解释。我使用此功能来指示控制器应选择哪个视图。这些更改的整体效果如图 10-6 所示。

![9781430265290_Fig10-06.jpg](img/9781430265290_Fig10-06.jpg)

图 10-6 针对小屏幕修订的产品列表

您可以看到，将按钮移到产品列表顶部为每个产品提供了足够的显示空间。我可以继续改进视图的适配和完成度，但您已经理解了要点。除了简要演示如何使用响应式 CSS 类之外，我还想提及 MVC 框架施加的一些限制（例如`RenderBody`方法的限制）以及它提供的一些有助于以不同方式生成内容的工具（例如通过路由系统和`Html.Action`辅助方法将数据从视图传递到控制器）。

![image](img/sq.jpg) **注意** 我专注于 iPhone 的一种方向，但请不要忘记，大多数移动设备允许多种方向，您在实际项目中必须为所有方向提供支持。

## 消除视图重复

在前面的示例中，我想向您展示如何让控制器根据`Html.Action`辅助方法传递的路由信息选择视图。这是一个重要且有用的功能，但我不会在实际项目中使用它，因为它会留下两个视图（`Menu.cshtml`和`MenuHorizontal.cshtml`），它们包含大量相似的标记和 Razor 表达式。这是一个维护风险，因为我对类别筛选按钮所做的任何更改都必须在两个地方应用。为了解决这个问题，我将合并这些视图。我在`Views/Nav`文件夹中创建了一个名为`FlexMenu.cshtml`的新视图文件，其内容如清单 10-7 所示。

**清单 10-7** `FlexMenu.cshtml`文件的内容

```
@model IEnumerable<string>

@{
bool horizontal = ((bool)(ViewContext.RouteData.Values["horizontalLayout"] ?? false));
string wrapperClasses = horizontal ? "btn-group btn-group-sm btn-group-justified" : null;
}

<div class="@wrapperClasses">

@Html.ActionLink("Home", "List", "Product",
    new { @class =  horizontal ? "btn btn-default btn-sm" :
        "btn btn-block btn-default btn-lg"
     })
```



