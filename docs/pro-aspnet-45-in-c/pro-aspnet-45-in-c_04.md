# 缓存

ASP.NET 框架包含*应用程序缓存*。乍一看，应用程序缓存与我们之前在第 18 章中描述的应用程序状态数据功能类似——你放入缓存中的数据对所有请求都可用，无论它们关联的用户或会话如何。不同之处在于，应用程序状态数据在应用程序的整个生命周期内都存在，而应用程序缓存则让你能够控制数据的生命周期，允许你定义数据将从缓存中自动移除的条件。

缓存可以成为提高 Web 应用程序性能的重要工具，它允许你重用计算或获取成本相对较高的数据。在我们自己的项目中，我们最常将应用程序缓存用于存储从其他服务获取的数据——我们将在本章后面讨论一个示例。

在开始之前需要提醒一句——缓存是一种优化工具，应谨慎使用。在构建并测试了应用程序的核心功能，并对基准性能有了清晰的认识之前，不要应用缓存。这将防止缓存掩盖代码中的缺陷，并让你能够评估使用缓存所带来的影响。不要假设缓存会自动让你的应用程序更快。正如你将了解到的，缓存是一个复杂的领域，可能需要花费一些时间和精力才能找到正确的缓存方法。

### 准备示例应用程序

对于本章，我们使用 `ASP.NET 空 Web 应用程序` 项目模板创建了一个名为 `Caching` 的新应用程序。为了准备本章内容，我们将向项目添加一些控件和一个 Web 窗体。

首先，我们使用 `Web 用户控件` 项模板创建了一个名为 `CurrentTime.ascx` 的新用户控件。在处理缓存数据时，时间值是显示数据何时被重用或刷新的有用方式，你可以看到我们如何使用该控件来显示内容被呈现的时间。你可以在清单 19-1 中看到 `CurrentTime.ascx` 文件的内容。

***清单 19-1***。`CurrentTime.ascx` 用户控件文件的内容

```aspx-csharp
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="CurrentTime.ascx.cs" Inherits="Caching.CurrentTime" %>
The time from the CurrentTime control is: <%= DateTime.Now.ToLongTimeString() %>
```

我们没有对这个控件的代码隐藏类做任何更改——我们只想显示时间，这可以轻松地通过标记中的代码块来实现。我们添加了另一个名为 `CitiesControl.ascx` 的控件，其标记内容见清单 19-2。

***清单 19-2***。`CitiesControl.ascx` 文件的内容

```aspx-csharp
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="CitiesControl.ascx.cs" Inherits="Caching.CitiesControl" %>
Here are some cities: <%= GetCities() %> (Rendered at <%= GetTimeStamp() %>)
```

该控件还通过代码隐藏类中名为 `GetTimeStamp` 的方法显示时间，以及通过名为 `GetCities` 的方法获取的内容。你可以在清单 19-3 中看到 `CitiesControl.ascx.cs` 代码隐藏文件的内容。

***清单 19-3***。`CitiesControl.ascx.cs` 代码隐藏文件的内容

```csharp
using System;
using System.IO;

namespace Caching
{
    public partial class CitiesControl : System.Web.UI.UserControl
    {
        private static readonly string fileName = "/CitiesList.html";

        public string GetCities()
        {
            return File.ReadAllText(MapPath(fileName));
        }

        protected string GetTimeStamp()
        {
            return DateTime.Now.ToLongTimeString();
        }
    }
}
```

代码隐藏类中的 `GetCities` 方法返回一个名为 `CitiesList.html` 的文件的内容。我们使用 HTML 页面项模板将此文件添加到项目中。你可以在清单 19-4 中看到该文件的内容。

***清单 19-4***。`CitiesList.html` 文件的内容

```html
<ul>
    <li>London</li>
    <li>New York</li>
    <li>Paris</li>
    <li>Chicago</li>
</ul>
```

![image](img/sq.jpg) **提示** 我们在代码隐藏类中使用的 `MapPath` 方法会将相对于项目的文件名转换为绝对路径，以便我们可以与 `System.IO` 命名空间中的类一起使用。你可以在第 22 章中了解更多关于 ASP.NET 中路径管理的信息。

这是一个静态文件，包含一段列出一些主要城市名称的 HTML 片段。



我们将使用此文件演示如何在缓存数据时创建依赖项。为了整合所有内容，我们在示例项目中添加了一个名为 `Default.aspx` 的 Web 窗体。你可以在清单 19-5 中查看 `Default.aspx` 文件的内容。

**清单 19-5.** `Default.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs" Inherits="Caching.Default" %>
<%@ Register TagPrefix="CC" TagName="Time" Src="∼/CurrentTime.ascx" %>
<%@ Register TagPrefix="CC" TagName="Cities" src="∼/CitiesControl.ascx" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style type="text/css">
        div.panel { margin: 5px; padding: 5px; border: thin solid black;}
    </style>
</head>
<body>
    <div class="panel">
        The time from the page is  <%= DateTime.Now.ToLongTimeString() %>
    </div>
    <div class="panel">
        The time from the code-behind page is  <%= GetTime() %>
    </div>
    <div class="panel">
        <CC:Time runat="server" />
    </div>
    <div class="panel">
        <CC:Cities runat="server" />
    </div>
</body>
</html>
```

此 Web 窗体包含我们创建的两个用户控件的指令和标记，并显示直接从 `DateTime` 对象以及通过名为 `GetTime` 的代码隐藏方法获取的时间。你可以在清单 19-6 中查看包含 `GetTime` 方法的 `Default.aspx.cs` 文件的内容。

**清单 19-6.** `Default.aspx.cs` 代码隐藏文件的内容

```
using System;

namespace Caching {
    public partial class Default : System.Web.UI.Page {

        protected string GetTime() {
            return DateTime.Now.ToLongTimeString();
        }
    }
}
```

我们创建了一个 Web 窗体，它以四种不同的方式显示时间。启动应用程序后，你可以看到 Web 窗体生成的 HTML 响应，如图 19-1 所示。

![9781430242543_Fig19-01.jpg](img/9781430242543_Fig19-01.jpg)

**图 19-1.** 在 `Default.aspx` Web 窗体中显示时间戳

目前，每次重新加载页面时，所有四个时间戳都会重新生成，因此所有四个时间戳都显示相同的值。在接下来的章节中，我们将使用生成时间戳来替代我们希望避免执行的昂贵操作，并使用 ASP.NET 缓存功能来存储和重用时间戳值。

### 使用应用程序缓存

为了演示应用程序缓存的工作原理，我们将缓存 Web 窗体代码隐藏类 `Default.aspx.cs` 中生成的时间戳。你可以在清单 19-7 中查看我们对这个文件所做的更改。

#### 应用程序数据与缓存数据

应用程序状态数据和应用程序缓存似乎有很多共同点——但它们在 ASP.NET 框架中各有特定的作用。对于必须*始终*可用且不易重新创建的数据，请使用应用程序状态数据功能。对于具有自然生命周期或从缓存中移除后可以轻松舍弃的数据，请使用应用程序缓存。

我们倾向于将应用程序缓存用于从第三方服务获取的数据——例如天气数据源。给定邮政编码的天气预报具有有限的保质期，并且如果数据从缓存中移除，我们不得不向第三方重新请求数据，这也不是世界末日。相比之下，我们会使用应用程序状态管理功能来存储访问天气服务所需的安全令牌——我们不能没有这个令牌，并且需要确保它始终可用。

根据经验，我们发现大多数项目只将少量数据项存储为应用程序状态数据。如果你要存储大量数据，则应考虑更多地使用缓存。

**清单 19-7.** 在 `Default.aspx.cs` 文件中使用应用程序缓存

```
using System;
using System.Web.Caching;

namespace Caching {
    public partial class Default : System.Web.UI.Page {
        private static readonly string CACHE_KEY = "codebehind_ts";

        protected string GetTime() {
            string ts = (string)Cache[CACHE_KEY];
            if (ts == null) {
                Cache[CACHE_KEY] = ts = DateTime.Now.ToLongTimeString();
            } else {
                ts += " <b>(Cached)</b>";
            }
            return ts;
        }
    }
}
```

`Page` 类定义的 `Cache` 属性返回一个 `System.Web.Caching.Cache` 对象，我们可以使用它来缓存数据。最简单的方式是，我们通过其类似数组的索引器使用缓存，使用字符串键来获取和设置缓存的数据值。

![image](img/sq.jpg) **提示** 你可以通过 `HttpContext.Cache` 属性在其他组件（如模块和自定义处理程序）中访问应用程序缓存。该缓存在应用程序的整个生命周期内都可用，并且可以在处理任何应用程序、请求、页面或控件事件时使用。

类似数组的索引器返回与键关联的缓存对象，如果没有项或项已过期，则返回 `null`。使用类似数组的索引器为键赋值会将其添加到缓存中，如下所示：

```
...
Cache[CACHE_KEY] = ts = DateTime.Now.ToLongTimeString();
...
```

此语句生成一个新的时间戳，将其赋值给 `ts` 变量，并将其放入缓存中。你可以通过启动应用程序、导航到 `Default.aspx` 文件，然后重新加载浏览器窗口来查看使用缓存的效果。对 Web 窗体的第一次请求会将时间戳放入缓存，第二次请求则使用缓存的值生成结果，如图 19-2 所示。每次重新加载浏览器窗口时，其他时间戳都会更新，但由代码隐藏类生成的时间戳将来自应用程序缓存。

![9781430242543_Fig19-02.jpg](img/9781430242543_Fig19-02.jpg)

**图 19-2.** 在 `Default.aspx` Web 窗体中使用缓存的数据值生成响应

![image](img/sq.jpg) **提示** 应用程序缓存是线程安全的，这意味着你不需要像应用程序状态那样通过 `Lock` 和 `Unlock` 方法来同步访问。

### 管理项缓存

使用类似数组的索引器是将项放入缓存的最简单方法，但也是限制最多的方法。默认情况下，以这种方式缓存的数据将永远保留在缓存中，除非内存不足且缓存需要释放空间（我们稍后将解释这是如何发生的，以及如何更改默认缓存配置）。`Cache` 类提供了许多成员，可以精细控制数据如何插入和移除缓存。我们在表 19-1 中总结了这些成员，并在后续章节中进行描述。

**表 19-1.** 用于管理缓存数据的 `Cache` 成员

| 方法 | 描述 |
| --- | --- |
| `Insert(key, data)` | 使用默认缓存配置，通过指定的键将数据插入缓存。这相当于使用类似数组的索引器。 |
| `Insert(key, data, dependency)` | 使用指定的键并带有外部依赖项将数据插入缓存。（详见下文。） |



| | `Insert(key, data, dependency, time, duration)` | 与上一个方法相同，但对象将在 `time` 参数指定的 `DateTime` 或 `duration` 参数指定的 `TimeSpan` 之后从缓存中移除。 |
| | `Insert(key, data, dependency, time, duration, callback)` | 与上一个方法相同，但 `callback` 将在项目从缓存中移除时用于发送通知。（有关缓存通知的详细信息，请参见下文。） |
| | `Insert(key, data, dependency, time, duration, priority, callback)` | 使用 `dependency`、`time` 和 `duration` 限制缓存数据项，同时还指定一个 `priority`，用于缓存驱逐项目以释放内存时。`callback` 用于在项目从缓存中移除时发送通知。（有关缓存通知的详细信息，请参见下文。） |
| | `Add(key, data, dependency, time, duration, priority, callback)` | 与上一个方法相同，但如果缓存中已包含具有相同键的数据对象，则会抛出异常。 |
| | `Remove(key)` | 从缓存中移除与 `key` 关联的数据。 |
| | `Count` | 返回缓存中的项目数量。 |

我们倾向于不使用 `Add` 方法，因为通常我们不希望在缓存中已存在我们正在使用的键的数据时收到异常。相反，我们使用 `Insert` 方法，它会根据需要添加或替换缓存数据。

### 将数据缓存应用于 Web 应用程序的最佳实践

缓存可以是一个强大的工具，但您应该了解正确的应用方式。首先，确保您的应用程序功能在完全没有缓存的情况下也能正常工作——测试每个功能，并了解应用程序在不同负载水平（最小负载、您预期的正常负载以及您预期的峰值负载）下的性能基线。

只有在您拥有一个性能已知的正常运行的应用程序时，才应用数据缓存。逐步应用缓存，从您从第三方获取的数据开始，然后是您计算或本地存储的数据。在每个阶段，衡量缓存对性能的影响。

一旦在整个应用程序中应用了缓存，请禁用缓存（我们将在本章后面的“配置缓存”部分解释如何做到这一点）并再次测试应用程序。您需要确保您的代码不依赖于缓存是否启用——这将允许您调整缓存策略而不会引入明显的行为变化。

最后，依次为您正在处理的每种数据类型启用缓存，并再次衡量性能和测试行为。考虑只缓存那些您需要达到性能目标的数据。您启用的缓存越少，您的应用程序就越简单，也越容易找到问题的根本原因。这对于尚未暴露给用户的新应用程序尤其如此（正如我们之前提到的，用户有一种不可思议的能力去做无法预料的事情）。

### 使用依赖项的缓存

您可以将放入缓存的数据与一个*依赖项*关联起来。当依赖项发生变化时，数据对象会从缓存中移除。最简单的依赖项是外部文件，这就是为什么我们在示例项目中添加了一个静态 HTML 文件。在清单 19-8 中，您可以看到我们如何修改了 `CitiesControl.ascx.cs` 代码隐藏文件，使其缓存的数据依赖于 `CitiesList.html` 文件。

***清单 19-8***。在 `CitiesControl.ascx.cs` 代码隐藏文件中创建缓存依赖项

```
using System;
using System.IO;
using System.Web.Caching;

namespace Caching
{
    public class CityListInfo {
        public string Timestamp { get; set; }
        public string Html { get; set; }
    }

    public partial class CitiesControl : System.Web.UI.UserControl {
        private static readonly string fileName = "/CitiesList.html";
        private static readonly string CACHE_KEY = "cities_html";
        private CityListInfo cityInfo;
        private bool cached = false;

        protected void Page_Load(object src, EventArgs args) {
            cityInfo = Cache[CACHE_KEY] as CityListInfo;
            if (cityInfo == null) {
                cityInfo = new CityListInfo {
                    Timestamp = DateTime.Now.ToLongTimeString(),
                    Html = File.ReadAllText(MapPath(fileName))
                };
                Cache.Insert(CACHE_KEY, cityInfo,
                    new CacheDependency(MapPath(fileName)));

            } else {
                cached = true;
            }
        }

        public string GetCities() {
            return cityInfo.Html;
        }

        protected string GetTimeStamp() {
            return cityInfo.Timestamp
                + (cached ? " <b>Cached</b>" : "");
        }
    }
}
```

此示例中的代码看起来比实际复杂。我们定义了一个名为 `CityListInfo` 的新类，它有两个 `string` 属性，用于记录时间戳和 `CitiesList.html` 文件包含的 HTML 片段。

当控件接收到 `Load` 事件时，我们检查缓存中是否存在键为 `cities_html` 的 `CityListInfo` 对象。如果存在，我们使用一个实例变量存储该对象，该变量通过 `GetTimeStamp` 和 `GetCities` 方法为控件标记中的代码块提供值。

![image](img/sq.jpg) **提示** 我们在本章中使用静态字段来定义用于访问数据值的键。这有助于我们避免一个常见问题，即输入错误导致我们用一个键将数据放入缓存，却试图用另一个（拼写错误的）键将其取出。在实际项目中，我们要么使用静态字段，要么使用我们在第 7 章处理会话数据时创建的那种辅助类。

如果缓存中没有 `CityListInfo` 对象，我们就创建一个新的，并将 `Timestamp` 属性设置为当前时间，`Html` 属性设置为 `CitiesList.html` 文件的内容。然后我们像这样将对象添加到缓存中：

```
...
Cache.Insert(CACHE_KEY, cityInfo, new CacheDependency(MapPath(fileName)));
...
```

我们创建了一个新的 `System.Web.Caching.CacheDependency` 对象，并传入了文件的完整名称。（我们使用了 `MapPath` 方法，将特定于应用程序的文件名（如 `/CitiesList.html`）转换为完整名称（如 `C:\Apps\Caching\CitiesList.html`）——我们在第 22 章中对此进行了详细描述。）通过将 `CacheDependency` 对象作为第三个参数传递给 `Cache.Insert` 方法，我们告诉缓存：只要文件未被修改，就应该缓存该数据对象。

![image](img/sq.jpg) **提示** `CacheDependency` 类有一些构造函数选项，允许您创建在将来某个时间生效的文件依赖项。这允许您暂时忽略文件更改，从而为您的数据提供最短生存期。有关详细信息，请参见 `http://msdn.microsoft.com/en-us/library/system.web.caching.cachedependency.aspx`。

您可以通过启动应用程序来了解其工作原理，确保加载了 `Default.aspx` Web 窗体，然后重新加载浏览器窗口。您会看到 `CitiesControl` 指示它正在使用缓存数据。您可以随意多次重新加载页面，缓存数据都会被使用。

保持应用程序运行，编辑 `CitiesList.html` 文件，将 `Chicago` 替换为 `Berlin`。保存更改并重新加载浏览器窗口，您会看到更改已被检测到，并且控件不再指示它正在使用缓存数据，如图 19-3 所示。

![9781430242543_Fig19-03.jpg](img/9781430242543_Fig19-03.jpg)

图 19-3



### 缓存依赖 HTML 文件的对象

我们创建的效果是缓存文件内容。我们缓存 `CitiesList.html` 文件包含的 HTML 片段，该片段会一直保留在缓存中，直到文件被修改——此时缓存会移除数据对象，从而强制我们在下一次处理请求时重新加载并缓存内容。

![image](img/sq.jpg) **提示** 你可以通过 `SqlCacheDependency` 类创建对 SQL 数据库的外部依赖，该类也位于 `System.Web.Caching` 命名空间中。我们不推荐这个类，因为它依赖于轮询数据库或重新配置数据库以发出自己的通知。我们更倾向于创建与所使用的数据抽象（在我们的项目中通常指 Entity Framework）一致的自定义通知，从而避免对底层数据库产生如此紧密的依赖。如果你不介意直接依赖数据库，可以参阅 `http://msdn.microsoft.com/en-us/library/system.web.caching.sqlcachedependency.aspx` 了解 `SqlCacheDependency` 类的详细信息；关于如何为缓存数据创建自定义依赖，请参阅本章后面的“创建自定义依赖”部分。

### 使用内部依赖进行缓存

我们也可以使用 `CacheDependency` 类来创建对缓存中另一个项的依赖。在前面的示例中，我们使用 `CityListInfo` 类来保持两条数据的同步。在清单 19-9 中，你可以看到我们如何重写 `CitiesControl.ascx.cs` 代码隐藏文件，移除 `CityListInfo` 类，并仅使用缓存来处理同步。

**清单 19-9**。在 `CitiesControl.ascx.cs` 文件中创建缓存对象之间的依赖关系

```
using System;
using System.IO;
using System.Web.Caching;

namespace Caching {
    public partial class CitiesControl : System.Web.UI.UserControl {
        private static readonly string fileName = "/CitiesList.html";
        private static readonly string TIME_CACHE_KEY = "cities_time";
        private static readonly string HTML_CACHE_KEY = "cities_html";
        private bool cached = false;

        public string GetCities() {
            string html = (string)Cache[HTML_CACHE_KEY];
            if (html == null) {
                html = File.ReadAllText(MapPath(fileName));
                Cache.Insert(HTML_CACHE_KEY, html,
                    new CacheDependency(MapPath(fileName)));
            } else {
                cached = true;
            }
            return html;
        }

        protected string GetTimeStamp() {
            string timeStamp = (string)Cache[TIME_CACHE_KEY];
            if (timeStamp == null) {
                timeStamp = DateTime.Now.ToLongTimeString();
                Cache.Insert(TIME_CACHE_KEY, timeStamp,
                    new CacheDependency(null, new string[] { HTML_CACHE_KEY }));
            }
            return timeStamp + (cached ? " <b>Cached</b>" : "");
        }
    }
}
```

我们移除了 `Load` 事件的处理方法，并将 HTML 片段和时间戳的代码分别推入 `GetCities` 和 `GetTimeStamp` 方法中。当我们将时间戳放入缓存时，我们创建了对 HTML 片段的依赖，如下所示：

```
...
Cache.Insert(TIME_CACHE_KEY, timeStamp,
    new CacheDependency(null, new string[] { HTML_CACHE_KEY }));
...
```

我们可以通过将第一个参数设置为 `null`，并使用包含我们感兴趣的缓存键的字符串数组作为第二个参数，来创建对另一个缓存项的依赖。在这个例子中，我们创建了对用于存储 HTML 片段的键的依赖。

这样做的效果是形成了一个依赖链。HTML 片段依赖于静态 HTML 文件，而时间戳则依赖于 HTML 片段。

当文件发生更改时，缓存会移除 HTML 片段，这也会导致时间戳被移除。

![image](img/sq.jpg) **提示** 在项目开发过程中，很容易在缓存对象之间逐渐添加依赖关系，从而形成复杂的依赖链。冗长且复杂的依赖链往往会导致项意外地从缓存中弹出——这并非缓存设计的问题，而是因为在生命周期尚未完全理解的数据对象之间创建了依赖关系。我们尽量避免包含超过两到三个依赖的链，并将更长的链视为设计问题逐渐蔓延的迹象。

### 创建自定义依赖

我们可以通过创建自定义依赖来管理缓存数据的生命周期，具体做法是创建 `CacheDependency` 的子类。当你希望基于文件更改或缓存对象更改之外的事件将数据从缓存中弹出时，这种方法非常有用。为了演示自定义依赖，我们在示例项目中添加了一个名为 `RequestCountDependency.cs` 的新类文件。你可以在清单 19-10 中看到该文件的内容，我们用它创建了一个自定义依赖，该依赖会在应用程序收到指定数量的请求后，将数据项从缓存中移除。

**清单 19-10**。在 `RequestCountDependency.cs` 文件中定义自定义依赖类

```
using System;
using System.Web;
using System.Web.Caching;

namespace Caching {
    public class RequestEventMapModule : IHttpModule {
        public event EventHandler BeginRequest;
         
        public void Init(HttpApplication app) {
            app.BeginRequest += (src, args) => {
                if (BeginRequest != null) {
                    BeginRequest(this, EventArgs.Empty);
                }
            };
        }

        public void Dispose() {
            // do nothing
        }
    }

    public class RequestCountDependency : CacheDependency {
        private int requestLimit, requestCount;

        public RequestCountDependency(int limit) {
            requestLimit = limit;
            requestCount = 0;
            configureEventHandler(true);
            FinishInit();
        }

        private void configureEventHandler(bool attach) {
            if (HttpContext.Current != null) {
                RequestEventMapModule module =
                    HttpContext.Current.ApplicationInstance
                        .Modules["RequestEventMap"]
                      as RequestEventMapModule;
                if (module != null) {
                    if (attach) {
                        module.BeginRequest += HandleEvent;
                    } else {
                        module.BeginRequest -= HandleEvent;
                    }
                }
            }
        }

        private void HandleEvent(object src, EventArgs args) {
            if (++requestCount > requestLimit) {
                NotifyDependencyChanged(this, EventArgs.Empty);
            }
        }

        protected override void DependencyDispose() {
            configureEventHandler(false);
            base.DependencyDispose();
        }
    }
}
```

这个例子有点不太现实，因为你不太可能希望将缓存数据对象的生命周期与应用程序接收的请求数量这样通用的指标绑定在一起——但我们选择这个例子是为了展示如何利用 ASP.NET 基础设施的不同部分来创建非常具体的解决方案，在这个例子中，就是如何将全局应用程序类发出的请求处理事件与应用程序缓存关联起来。

在这个类文件中，我们首先定义了一个实现 `IHttpModule` 接口的类，我们在第 14 章中介绍过这个接口。



我们需要创建一个自定义模块，因为只能在模块创建期间为请求生命周期事件注册处理程序——我们的`RequestEventMapModule`充当`BeginRequest`事件的简单中继。我们的`RequestCountDependency`类派生自`CacheDependency`。创建自定义依赖项的功能是后来添加到内置功能中的，这意味着过程有点特殊。在自定义类中唯一可以`override`的方法是`DependencyDispose`，当不再需要依赖对象时，会调用该方法来释放资源。你必须在子类中调用此方法的基类实现，以确保依赖对象被正确释放。你还必须在构造函数中调用`FinishInit`方法，尽管你不调用任何基类构造函数实现，因为它们处理文件和键依赖项。

![image](img/sq.jpg) **注意** 作为快速参考提醒，你在构造函数中调用`FinishInit`方法，如果重写了`DependencyDispose`方法，则调用其基类实现。

除了这些限制之外，你可以自由地以任何方式实现依赖项。在我们的`RequestCountDependency`类中，我们定位自定义模块并为其中继`BeginRequest`事件设置处理程序。每次收到事件时，我们递增一个计数器，当计数器达到构造函数参数指定的限制时，我们通过调用`NotifyDependencyChanged`方法来指示依赖项已更改，如下所示：

```
...
private void HandleEvent(object src, EventArgs args) {
    if (++requestCount > requestLimit) {
        NotifyDependencyChanged(this, EventArgs.Empty);
    }
}
...
```

我们使用`EventArgs.Empty`属性，因为导致缓存弹出关联数据对象的是方法调用，而不是通知中提供的任何详细信息。

我们需要使用第 14 章中描述的属性在`Web.config`文件中注册我们的模块。你可以在清单 19-11 中看到我们所做的添加。

***清单 19-11***。在`Web.config`文件中注册事件中继模块

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
    </system.web>

  <system.webServer>
    <modules>
      <add name="RequestEventMap" type="Caching.RequestEventMapModule"/>
    </modules>
 </system.webServer>
</configuration>
```

我们已在`CitiesControl.ascx.cs`代码隐藏文件的`GetCities`方法中应用了自定义依赖项，如清单 19-12 所示。

***清单 19-12***。在`CitiesControl.ascx.cs`文件中应用自定义缓存依赖项

```
...
public string GetCities() {
    string html = (string)Cache[HTML_CACHE_KEY];
    if (html == null) {
        html = File.ReadAllText(MapPath(fileName));
        Cache.Insert(HTML_CACHE_KEY, html,
            //new CacheDependency(MapPath(fileName)));
            new RequestCountDependency(3));
    } else {
        cached = true;
    }
    return html;
}
...
```

我们注释掉了创建对底层文件依赖项的语句，并将其替换为`RequestCountDependency`对象，该对象配置为在应用程序从创建依赖项时起收到三个请求后，从缓存中弹出数据。

你可以通过启动应用程序并请求`Default.aspx`页面来查看效果。城市列表将被缓存，数据在三次请求内使用，然后被丢弃——此时过程重新开始。

正如我们所说，这是一个人为的例子，但它展示了创建自定义依赖项以将缓存数据与外部事件（包括应用程序的其他部分）关联起来的灵活性。

### 使用聚合依赖项进行缓存

*聚合依赖项*允许你定义多个条件，在这些条件下数据对象将从缓存中弹出。在上一节中创建自定义依赖项时，我们用它来替换对静态 HTML 文件的依赖项。使用聚合依赖项，我们可以在一段时间后或静态 HTML 文件被修改时弹出缓存数据——以先发生者为准。我们通过`AggregateCacheDependency`类创建聚合依赖项，在清单 19-13 中，你可以看到我们如何将此应用于`CitiesControl.ascx.cs`代码隐藏文件的`GetCities`方法。

***清单 19-13***。在`CitiesControl.ascx.cs`文件中创建聚合依赖项

```
...
public string GetCities() {
    string html = (string)Cache[HTML_CACHE_KEY];
    if (html == null) {
        html = File.ReadAllText(MapPath(fileName));

        AggregateCacheDependency aggDep = new AggregateCacheDependency();
        aggDep.Add(new CacheDependency(MapPath(fileName)));
        aggDep.Add(new RequestCountDependency(3));

        Cache.Insert(HTML_CACHE_KEY, html,aggDep);

    } else {
        cached = true;
    }
    return html;
}
...
```

我们创建一个新的`AggregateCacheDependency`对象，并调用`Add`方法来添加要组合的依赖项——在我们的例子中，是一个标准的基于文件的依赖项和我们的自定义请求计数器。

### 使用过期约束进行缓存

即使不依赖于其他资源，缓存的数据通常也有有限的生命周期。数据可能会变得陈旧，意味着它不再准确。例如，如果我们缓存天气预报，我们不想向用户显示超过几个小时的预报，之后我们希望从缓存中弹出数据，并在用户下次请求时刷新它。

我们还需要管理缓存数据的生命周期以保持应用程序性能。缓存数据存储在内存中，如果我们缓存大量数据，这可能会带来问题。当系统达到可用物理内存的限制并且操作系统尝试交换到磁盘或从磁盘交换时，性能将开始下降——而且，当这种情况发生时，我们将无法快速处理请求，这可能导致队列堆积。对于请求负载较重的应用程序，队列会变得很长，以至于请求开始超时。我们*真的*不想因为过度缓存而耗尽内存——这意味着我们需要关注从缓存中移除陈旧数据，以减少内存占用。

`Cache`对象定义的`Add`方法和一些`Insert`方法重载接受`DateTime`和`TimeSpan`参数。这些参数允许你指示缓存在特定时间或当数据项在给定持续时间内未被请求时弹出数据项。在清单 19-14 中，你可以看到我们如何在`Default.aspx.cs`代码隐藏文件中为缓存的数据添加了固定的过期时间。

***清单 19-14***。在`Default.aspx.cs`代码隐藏文件中使用时间限制缓存数据

```
using System;
using System.Web.Caching;

namespace Caching {
    public partial class Default : System.Web.UI.Page {
        private static readonly string CACHE_KEY = "codebehind_ts";

        protected string GetTime() {
            string ts = (string)Cache[CACHE_KEY];
            if (ts == null) {
                //Cache[CACHE_KEY] = ts = DateTime.Now.ToLongTimeString();
                ts = DateTime.Now.ToLongTimeString();
                Cache.Insert(CACHE_KEY, ts, null,
                    DateTime.Now.AddSeconds(20), Cache.
```



```csharp
NoSlidingExpiration);
            } else {
                ts += " <b>(Cached)</b>";
            }
            return ts;
        }
    }
}
```

在此代码清单中，我们使用了 `Insert` 方法的一个重载版本，它接受键、数据对象、依赖项、*绝对过期时间*和*滑动过期时间*作为参数。

键和数据对象的作用显而易见，而我们在依赖项参数中使用了 `null`，因为在此示例中我们不想使用依赖项。本例中我们关注的是最后两个参数。

绝对过期时间使用 `DateTime` 表示，它会使缓存在未来某个指定时间点移除数据项。在代码清单中，我们创建了一个指向未来 20 秒的 `DateTime`。之所以选择这么短的时间，是为了便于测试该技术，但你可以使用任意未来时间。

滑动过期时间会使缓存移除那些在特定时长内未被访问的数据项。使用 `Insert` 方法时，你可以指定绝对过期时间或滑动过期时间——但不能同时指定两者。你需要设置想要使用的值，并提供一个由 `Cache` 类定义的静态值，如表 19-2 所示。

表 19-2. 用于指示未使用时间约束的静态缓存属性

| 名称 | 描述 |
| --- | --- |
| `NoAbsoluteExpiration` | 用于 `DateTime` 参数，表示时间约束将为滑动过期。 |
| `NoSlidingExpiration` | 用于 `TimeSpan` 参数，表示时间约束将为绝对过期。 |

由于我们在代码清单中使用了绝对过期，因此我们在滑动过期参数中使用了 `NoSlidingExpiration` 属性。这样做的效果是数据项将被缓存 20 秒，然后从缓存中移除。在清单 19-15 中，我们更改了时间约束，改为指定滑动过期。

***清单 19-15***。对缓存数据项使用滑动过期

```csharp
...
ts = DateTime.Now.ToLongTimeString();
Cache.Insert(CACHE_KEY, ts, null, Cache.NoAbsoluteExpiration, TimeSpan.FromSeconds(10));
...
```

这样做的效果是数据将保留在缓存中，直到十秒内未被请求，之后它将被逐出。使用滑动过期日期有助于保持缓存中无未使用的数据项，确保我们只保留正在积极使用的数据。

### 使用清除优先级进行缓存

主动管理过期时间有助于减少缓存中的数据量，但有时缓存仍然会填满。当缓存填满时，它会从缓存中逐出数据——这一过程称为*清除*。我们最常见到这种情况发生在应用程序接收的请求类型突然发生变化时。（请参阅侧边栏中我们项目中的一个示例。）

#### 缓存需求变化的示例

不久前，我们参与了一个需要缓存 `Amazon.com` 所售图书详细信息的项目。图书的价格和库存经常变化，因此我们使用显式过期将数据缓存一小时。我们发现，我们收到的大约 90% 的请求都需要相同的 500 本书的数据（大致对应畅销书）。这是一个极佳的缓存回报模式，因为我们在刷新之前可以反复使用相同的数据长达一小时。

但在节假日，我们遇到了完全不同的请求模式——人们正在寻找礼物创意，这意味着查询范围更广，因为他们要为伴侣、家人和朋友寻找礼物——于是我们的缓存就崩溃了。

我们管理的缓存不再包含 500 个核心对象，而是包含 100,000 个项目，其中许多项目在被逐出缓存之前从未被再次访问——要么是因为它们过期了，要么是因为缓存正在为释放内存而进行清除。

从这次经历中得到的教训是：缓存的价值可能在你最需要它的时候急剧下降。随着越来越多的请求需要向 Amazon 发起请求，而不是使用缓存数据，我们每个请求的性能急剧下降。在规划缓存策略时，你需要考虑正常和峰值请求模式——我们之前没有这样做，因为我们没有预料到用户行为的变化。（这里还有第二个教训：用户总能找到让你惊讶的方式。）

当缓存策略被证明不充分时，不要惊慌。不要试图匆忙推出一个采用不同缓存策略的新版本应用程序，因为你没有足够的时间或信息来正确实施。今天仓促创建和部署的版本，就是明天的服务中断。

相反，要接受你存在性能问题，并且如果可以的话，增加额外的服务器资源——如果你使用的是云或托管服务，这很简单；但即使你托管自己的应用程序，也可能有一些用于应对故障的热备硬件可以投入使用。

一旦问题平息，你就可以在有空研究请求数据时制定新的缓存策略。查看在负载高峰期有多少请求可以重用缓存数据——如果重用的机会很少，那么缓存无法帮助你提高性能，你需要以其他方式处理负载（这通常归结为增加容量）。你还应该查看缓存数据项在高峰期的生命周期——如果你将数据项在缓存中保留更长时间，或许可以用准确性换取性能。这正是我们最终在图书数据项目中采取的做法——我们将过期时间延长到了四小时。这意味着我们提供的数据可能已经过时，但允许我们维持性能。

假期过后，我们制定了一个更智能的缓存策略——包括本章后面“综合运用”部分中描述的那种自跟踪缓存对象。

并非所有数据都同等重要，你可以向缓存提供指令，说明在开始清除时你希望首先逐出哪些数据。`Add` 方法和其中一个 `Insert` 方法重载接受 `CacheItemPriority` 枚举中的一个值。我们在表 19-3 中列出了此枚举定义的值。

表 19-3. `CacheItemPriority` 枚举定义的值

| 名称 | 描述 |
| --- | --- |
| `Low` | 赋予此优先级的项目将首先被移除。 |
| `BelowNormal` | 如果清除 `Low` 优先级的项目未能释放足够内存，则移除赋予此优先级的项目。 |
| `Normal` | 如果清除 `Low` 和 `BelowNormal` 优先级的项目未能释放足够内存，则移除赋予此优先级的项目。这是不接受 `CacheItemPriority` 值的 `Insert` 方法重载的默认优先级。 |
| `AboveNormal` | 如果清除 `Low`、`BelowNormal` 和 `Normal` 优先级的项目未能释放足够内存，则移除赋予此优先级的项目。 |
| `High` | 如果清除 `Low`、`BelowNormal`、`Normal` 和 `AboveNormal` 优先级的项目未能释放足够内存，则移除赋予此优先级的项目。 |
| `NotRemovable` | 具有此优先级的项目在清除期间不会被移除，但如果使用了绝对或滑动过期，它们仍会被移除。 |
| `Default` | 这等同于 `Normal` 值。 |

应尽可能少地使用 `NotRemovable` 值，特别是当你将其用于未设置绝对或滑动过期的缓存数据项时。



我们建议您尽可能简化缓存优先级的使用。在我们的项目中，我们通常只使用`Normal`和`Low`，偶尔会为那些在其生命周期内不能丢失的项目使用`NotRemovable`。（我们通常在使用第三方服务的数据时这样做，这些服务限制了我们每小时或每天可以发出的请求数量。我们无法承受过于频繁地刷新数据，以免达到限制并导致未来的请求被限制或拒绝。）

![image](img/sq.jpg)

**注意**：有时我们会参与一些项目，在这些项目中，缓存似乎在开发过程中正常工作，但在生产环境中却停止工作。问题几乎总是由生产服务器内存不足引起的，这迫使缓存一旦添加数据项就立即将其清除。解决方法是增加更多内存，由于现在内存相当便宜，我们建议您安装足够的内存。在撰写本文时，我们认为对于具有中等峰值请求负载的服务器，16GB 内存是一个良好的起点，即使对于最小的服务器，我们也绝不建议低于 8GB。

我们没有包含使用缓存优先级的演示，因为模拟耗尽系统内存很困难。ASP.NET 和 .NET 框架都采用了积极的内存管理技术来防止清除操作。

### 接收缓存通知

`Add`方法和两个`Insert`方法重载可用于在项目从缓存中逐出时接收通知。根据您使用的`Insert`方法版本，有两种不同类型的通知，我们将在以下部分中描述。

#### 接收缓存逐出通知

如果您使用`Add`方法或接受`CacheItemPriority`值的`Insert`方法版本，那么您可以选择通过提供`CacheItemRemovedCallback`对象，在缓存逐出数据项时接收通知。在清单 19-16 中，我们修改了`Default.aspx.cs`代码隐藏文件，以便接收这种通知，我们通过编写一条可以在 Visual Studio `Output`窗口中看到的消息来处理该通知。

***清单 19-16***。在`Default.aspx.cs`文件中接收数据从缓存中逐出时的通知

```csharp
using System;
using System.Web.Caching;

namespace Caching {
    public partial class Default : System.Web.UI.Page {
        private static readonly string CACHE_KEY = "codebehind_ts";

        protected string GetTime() {
            string ts = (string)Cache[CACHE_KEY];
            if (ts == null) {
                //Cache[CACHE_KEY] = ts = DateTime.Now.ToLongTimeString();
                ts = DateTime.Now.ToLongTimeString();
                Cache.Insert(CACHE_KEY, ts, null,
                    Cache.NoAbsoluteExpiration, TimeSpan.FromSeconds(10),
                    CacheItemPriority.Normal, HandleRemoveNotification);
            } else {
                ts += " <b>(Cached)</b>";
            }
            return ts;
        }

        private void HandleRemoveNotification(string key, object data,
                CacheItemRemovedReason reason) {

            System.Diagnostics.Debug.WriteLine("Cache item {0} ejected: {1}",
                key, reason);
        }
    }
}
```

我们通过创建一个接受三个参数的方法来创建通知处理程序：一个用于缓存键的`string`，一个用于数据项的`object`，以及一个来自`CacheItemRemovedReason`枚举的值，并将该方法的委托传递给`Insert`。

在示例中，我们将处理程序方法命名为`HandleRemoveNotification`。您可以通过启动应用程序并等待`Default.aspx` Web 窗体加载来查看处理程序的工作。这会将数据缓存起来，并设置 10 秒的滑动过期时间。

数据将在 10 秒后从缓存中过期（只要您不重新加载浏览器窗口），这将导致缓存调用我们的处理程序方法，并在 Visual Studio `Output`窗口中生成以下消息：

```
Cache item codebehind_ts ejected: Expired
```

此消息告诉我们，键为`codebehind_ts`的数据项因过期而从缓存中逐出。在表 19-4 中，您可以看到`CacheItemRemovedReason`值的完整集合以及每个值的使用条件。

表 19-4。`CacheItemRemovedReason`枚举定义的值

| 名称 | 描述 |
| --- | --- |
| `Removed` | 当项目已使用`Remove`方法从缓存中移除，或者当使用`Insert`方法缓存了具有相同键的项目时使用。 |
| `Expired` | 当项目已过期时使用。此值用于绝对过期和滑动过期。 |
| `Underused` | 当项目已被缓存清除过程移除时使用。 |
| `DependencyChanged` | 当项目所依赖的依赖项发生更改时使用。 |

我们使用此通知的主要目的是监控缓存行为，并跟踪我们的数据项被逐出缓存的原因。我们通常对`Underused`原因（表明我们的缓存填充过快）和`Removed`原因（表明我们在缓存项过期之前替换了它们）感兴趣。

### 执行主动缓存更新

有时，我们使用`Expired`原因来执行主动缓存更新。在本章前面的示例中，我们让缓存逐出项目，并且在下一个需要该数据的请求到来之前不执行更新，这被称为*惰性缓存更新*。这种方法的好处是您的缓存只包含最近被请求的项目，并且您不会更新永远不会被使用的数据。

缺点是，在数据过期后，第一个需要该数据的请求负责执行更新——这可能导致响应时间变慢，尤其是在您从第三方获取数据或执行复杂计算时。如果请求性能比减少缓存数据量更重要，您可以使用逐出通知来执行*主动更新*，这样一旦数据过期，您就立即更新它。这将提高请求性能，但您可能会为从未使用过的数据执行更新。在清单 19-17 中，您可以看到我们如何更新`Default.aspx.cs`代码隐藏文件，以对其时间戳数据执行主动更新。

***清单 19-17***。在`Default.aspx.cs`文件中使用逐出通知执行主动更新

```csharp
using System;
using System.Web.Caching;

namespace Caching {
    public partial class Default : System.Web.UI.Page {
        private static readonly string CACHE_KEY = "codebehind_ts";

        protected string GetTime() {
            string ts = (string)Cache[CACHE_KEY];
            if (ts == null) {
                //Cache[CACHE_KEY] = ts = DateTime.Now.ToLongTimeString();
                ts = UpdateCache();
            } else {
                ts += " <b>(Cached)</b>";
            }
            return ts;
        }

        private string UpdateCache() {
            string ts = DateTime.Now.ToLongTimeString();
            Cache.Insert(CACHE_KEY, ts, null,
                Cache.NoAbsoluteExpiration, TimeSpan.FromSeconds(10),
                CacheItemPriority.Normal, HandleRemoveNotification);
            return ts;
        }

        private void HandleRemoveNotification(string key, object data,
                CacheItemRemovedReason reason) {

            if (reason == CacheItemRemovedReason.Expired) {
                UpdateCache();
                System.Diagnostics.Debug.
```



```csharp
WriteLine("Item {0} updated", key);
```

请注意，我们仅在收到 `Expired` 原因时才刷新缓存数据。你绝不应因 `Underused` 原因而更新缓存，因为这会破坏缓存清理过程，并阻止内存被释放。

### 使用通知防止缓存逐出

使用逐出通知来主动更新缓存项的一个问题是，旧数据被逐出与更新被推入缓存之间可能存在时间间隔，尤其是在处理大量请求或数据被频繁使用时。在这种情况下，另一种类型的通知会很有帮助，因为它允许我们控制缓存逐出。只有使用此版本的 `Insert` 方法，我们才能接收这些通知：

```csharp
... Insert(key, data, dependency, time, duration, callback) ...
```

这是一个需要过期值但不接受缓存优先级值的重载。在清单 19-18 中，你可以看到我们如何在 `Default.aspx.cs` 代码隐藏文件中应用此版本的 `Insert` 方法。

**清单 19-18.** 在 `Default.aspx.cs` 文件中接收缓存更新通知

```csharp
using System;
using System.Web.Caching;

namespace Caching {
    public partial class Default : System.Web.UI.Page {
        private static readonly string CACHE_KEY = "codebehind_ts";

        protected string GetTime() {
            string ts = (string)Cache[CACHE_KEY];
            if (ts == null) {
                //Cache[CACHE_KEY] = ts = DateTime.Now.ToLongTimeString();
                ts = UpdateCache();
            } else {
                ts += " <b>(Cached)</b>";
            }
            return ts;
        }

        private string UpdateCache() {
            string ts = DateTime.Now.ToLongTimeString();
            Cache.Insert(CACHE_KEY, ts, null,
                Cache.NoAbsoluteExpiration, TimeSpan.FromSeconds(10),
                HandleUpdateNotification);
            return ts;
        }

        private void HandleUpdateNotification(string key,
            CacheItemUpdateReason reason,
            out object data,
            out CacheDependency dependency,
            out DateTime absoluteExpiry,
            out TimeSpan slidingExpiry) {

            data = dependency = null;
            slidingExpiry = Cache.NoSlidingExpiration;
            absoluteExpiry = Cache.NoAbsoluteExpiration;

            if (reason == CacheItemUpdateReason.Expired) {
                data = DateTime.Now.ToLongTimeString();
                slidingExpiry = TimeSpan.FromSeconds(10);
                System.Diagnostics.Debug.WriteLine("Item {0} updated", key);
            }
        }
    }
}
```

此类通知在数据从缓存中*逐出之前*发送，并允许我们一步到位地防止逐出或更新数据。我们必须定义的处理通知的方法需要表 19-5 中列出的参数，顺序如表中所示。请注意，其中许多参数都带有 `out` 关键字注释，这意味着我们必须在方法返回之前为它们设置值。

**表 19-5.** 更新回调处理程序方法所需的参数

| 类型 | 描述 |
| --- | --- |
| `string` | 即将从缓存中逐出的数据项的键。 |
| `CacheItemUpdateReason` | 数据即将被逐出的原因。这是一个与逐出通知所用枚举不同的枚举。（详见下文。） |
| `object` | 将此 `out` 参数设置为将插入到缓存中的更新数据。设置为 `null` 以允许该项被逐出。 |
| `CacheDependency` | 设置此 `out` 参数以定义更新项的依赖项。如果没有依赖项，则设置为 `null`。 |
| `DateTime` | 设置此 `out` 参数以定义绝对过期时间。使用 `Cache.NoAbsoluteExpiration` 属性表示永不过期。 |
| `TimeSpan` | 设置此 `out` 参数以定义滑动过期时间。使用 `Cache.NoSlidingExpiration` 属性表示无滑动过期。 |

当我们的回调方法被调用时，我们会收到即将被逐出的项的键以及逐出的原因。原因以 `CacheItemUpdateReason` 枚举的值表示，该枚举定义了我们在表 19-6 中显示的两个值。

**表 19-6.** `CacheItemUpdateReason` 枚举定义的值

| 名称 | 描述 |
| --- | --- |
| `Expired` | 当项已过期时使用。此值用于绝对过期和滑动过期。 |
| `DependencyChanged` | 当项所依赖的依赖项发生更改时使用。 |

当缓存因内存回收而逐出项，或使用 `Cache.Remove` 方法时，不会发出此类通知。这是因为该通知是更新缓存项的机会，而当项被显式移除或缓存试图释放内存时，更新是没有意义的。

带有 `out` 关键字注释的处理程序方法参数提供了更新缓存项的机制，你必须在方法返回之前为每个参数赋值。如果你不想更新缓存项，请将对象参数设置为 `null`。否则，将其设置为更新后的值，并使用其他参数配置更新后的缓存项。

在此清单中，我们通过将所有 `out` 参数设置为 `null` 或 `Cache` 过期属性来处理它们。然后，如果通知是由 `Expired` 原因发出的，我们会更新 `object` 和 `TimeSpan` 参数。如果原因是 `DependencyChanged`，我们则让缓存逐出该项。这种技术使我们能够在缓存中保留最新的数据，并每 10 秒刷新一次。当缓存进行内存回收时，我们无法阻止其逐出数据，因此我们仍然需要检查缓存中的数据值，如果不存在则执行延迟更新。

### 配置缓存

我们可以使用 `Web.config` 文件配置缓存的行为，如清单 19-19 所示。

**清单 19-19.** 在 `Web.config` 文件中配置缓存

```xml
<?xml version="1.0"?>

<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <caching>
        <cache disableExpiration="false" disableMemoryCollection="false"
               privateBytesLimit="0" privateBytesPollTime="00:01:00"
               percentagePhysicalMemoryUsedLimit="90" />
      </caching>

    </system.web>

  <system.webServer>
    <modules>
      <add name="RequestEventMap" type="Caching.RequestEventMapModule"/>
    </modules>
  </system.webServer>
</configuration>
```

`caching/cache` 属性包含在 `Web.config` 文件的 `configuration/system.web` 部分中，并定义了表 19-7 中描述的属性。没有子元素。

**表 19-7.** `Web.config` 文件中 `Caching/Cache` 元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `disableMemoryCollection` | 当设置为 `true` 时，禁用内存回收过程。默认值为 `false`。 |
| `disableExpiration` | 当设置为 `true` 时，不使用绝对过期和滑动过期来从缓存中逐出项。默认值为 `false`。 |
| `privateBytesLimit` | 设置应用程序和缓存组合在回收过程开始之前可以占用的最大内存量。此值以字节为单位表示，默认值 `0` 允许 ASP。 |



NET Framework 来设置此限制。

| `privateBytesPollTime` | 设置检查应用程序和缓存的总内存使用量是否超过 `privateBytesLimit` 所设限制的间隔时间，格式为 `HH:MM:SS`。默认每 30 秒轮询一次。 |
| `percentagePhysicalMemoryUsedLimit` | 设置在缓存开始清理内存之前，应用程序和缓存可占用的系统总内存百分比。默认值为 `99`。将此值设置为 `0` 将导致项目在进入时立即被逐出，从而有效禁用缓存。 |

![image](img/sq.jpg) **提示** 缓存元素可以包含用于配置*输出缓存*的其他元素，我们在第 20 章中对此进行了描述。

通过该表，您可以看到我们对 `Web.config` 文件的修改保留了过期和内存清理功能，允许 ASP.NET Framework 确定字节限制，将百分比限制设置为 90%，并设置每分钟轮询一次。

默认缓存设置对于大多数应用程序来说是一个良好的起点，只有在您确信了解影响的情况下，才应更改配置。切勿在生产系统上对缓存配置进行未经测试的更改——微小的更改可能会对性能产生严重影响，在部署之前，您应仔细测试和模拟更改。在为缓存清理过程设置内存阈值时，请记住该限制适用于应用程序*和*缓存的总大小，并且务必不要将限制设置得太低。否则，您将不断触发清理过程。

### 综合运用

为了结束本章，我们将展示在书籍数据项目中用于解决缓存问题的简单技术——一个自跟踪缓存对象，它作为数据值的包装器，并充当其自身的更新通知处理程序。这种方法使我们能够主动更新缓存中最常用的数据项，并惰性更新其他数据项——同时动态适应请求模式的变化。为了演示此技术，我们在示例项目中添加了一个名为 `STCacheObject.cs` 的新类文件。您可以在清单 19-20 中查看此文件的内容。

**清单 19-20.** `STCacheObject.cs` 文件的内容

```
using System;
using System.Web;
using System.Web.Caching;

namespace Caching {
    public class STCacheObject<T> {
        private int accessedCounter = 0;
        private int renewTheshold;
        private int renewDurationMins;
        private T dataObject;
        private Func<T> updateCallback;

        public STCacheObject(string key, Func<T> callback,  int threshold = 100, 
            int duration = 60) {

            updateCallback = callback;
            dataObject = updateCallback();
            renewTheshold = threshold;
            renewDurationMins = duration;

            HttpContext.Current.Cache.Insert(key, this, null, 
                Expiry, Cache.NoSlidingExpiration, HandleUpdateCallback);
        }

        public T Data {
            get {
                accessedCounter++;
                return dataObject;
            }
        }

        public DateTime Expiry {
            get {
                return DateTime.Now.AddSeconds(10);
            }
        }

        public void AddToCache(Cache cache, string key) {
        }

        public void HandleUpdateCallback(string key, CacheItemUpdateReason reason, 
                out object data, out CacheDependency dependency, 
                out DateTime absExpiry, out TimeSpan slidingExpiry) {

            bool renew = accessedCounter >= renewTheshold;
            if (renew) {
                dataObject = updateCallback();
                accessedCounter = 0;
            }

            data = renew ? this : null;
            dependency = null;
            slidingExpiry = Cache.NoSlidingExpiration;
            absExpiry = renew ? Expiry : Cache.NoAbsoluteExpiration;
        }
    }
}
```

`STCacheObject<T>` 类是强类型的，理解它的关键在于构造函数。创建新实例时，构造函数会接收一个键（用于将数据添加到缓存）、一个 `Func<T>` 回调（可用于生成最新的数据项）以及两个 `int` 值——阈值和持续时间。

`STCacheObject<T>` 将自身添加到缓存中，并通过 `Data` 属性使其包含的数据对象可用，该属性会在每次访问数据时更新计数器。当绝对过期时间到达时，将使用更新回调来决定数据是否被足够频繁地使用，从而值得进行主动更新。我们在构造函数中设置了默认值，以便如果数据每小时至少被访问 100 次，则执行主动更新——这是我们发现对书籍数据应用程序效果最佳的级别，但对于不同的项目，需要进行调整。如果数据没有被足够频繁地访问——或者缓存因内存不足而清理——数据将从缓存中逐出，并在下次收到对该数据对象的请求时进行惰性更新。在清单 19-21 中，您可以看到我们如何在 `Default.aspx.cs` 代码隐藏文件中使用 `STCacheObject<T>` 类。

**清单 19-21.** 在 `Default.aspx.cs` 代码隐藏文件中使用自跟踪缓存对象

```
using System;

namespace Caching {
    public partial class Default : System.Web.UI.Page {
        private static readonly string CACHE_KEY = "codebehind_ts";

        protected string GetTime() {
            string ts;
            STCacheObject<string> stObject = Cache[CACHE_KEY] as STCacheObject<string>;
            if (stObject == null) {
                ts = new STCacheObject<string>(CACHE_KEY, GenerateTimeStamp).Data;
            } else {
                ts = stObject.Data + " <b>(Cached)</b>";
            }
            return ts;
        }

        private string GenerateTimeStamp() {
            return DateTime.Now.ToLongTimeString();
        }
    }
}
```

通过根据使用频率调整更新缓存项的方式，我们能够动态调整缓存内容以反映不同的请求模式。这种特定方法可能不适用于您的应用程序，但它确实演示了如何为数据使用缓存感知的包装器对象，并为您根据自身需求调整此技术提供了基础。

### 总结

在本章中，我们向您展示了应用程序缓存，这是一个功能丰富的工具，用于管理在整个应用程序中使用的数据。谨慎使用应用程序缓存可以通过避免重复计算或检索数据的操作来提高应用程序的性能。我们强调*谨慎*使用，因为很容易陷入缓存容量耗尽、性能反而下降的情况。我们讨论并演示了避免此问题的不同技术，其中最重要的是在将缓存策略部署到生产系统之前，对应用程序进行分析并彻底测试。

ASP.NET Framework 在应用程序缓存功能的基础上构建，为缓存 Web 窗体和控件的输出提供支持——这是下一章的主题。

## 第 20 章

![image](img/frontdot.jpg)

## 缓存输出

在上一章中，我们向您展示了如何使用应用程序数据缓存来存储创建 Web 窗体和控件输出所需的数据。在本章中，我们将向您展示如何缓存和重用*整个*响应，从而避免实例化请求处理程序和生成响应的需要。

ASP.



### .NET 输出缓存：优点与缺点

.NET 既有趣又令人头疼——你可以做很多事情来提升应用程序的性能，但一些根深蒂固的限制使得改变默认行为变得困难且有些令人沮丧。我们将为你展示其优点和缺点，并指导你何时以及如何在应用程序中应用输出缓存。

### 准备示例应用程序

我们将继续使用在第 19 章中创建的 `Caching` 项目。提醒一下，该项目包含一个单一的 Web 窗体，该窗体通过其代码隐藏类及其包含的控件，依赖于应用程序缓存中的数据。

在本章中，我们添加了一个名为 `CachedForm.aspx` 的新 Web 窗体文件，其内容见清单 20-1。

***清单 20-1***。`CachedForm.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CachedForm.aspx.cs" Inherits="Caching.CachedForm" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div.panel { margin: 10px 0;}
        div.panel label { display: inline-block; text-align: right;
                width: 60px; margin-right: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <div class="panel"><label>数量：</label>
            <input id="quantity" name="quantity" runat="server"/></div>
        <div class="panel"><label>价格：</label>
            <input id="price" name="price" runat="server"/></div>

        <div class="panel"><button type="submit">提交</button></div>
        <div class="panel">总价：<%: GetTotal() %></div>
        <div class="panel">生成时间：<%: GetTimeStamp() %></div>
    </div>
    </form>
</body>
</html>
```

该窗体包含一个我们用来创建基本计算器的简单表单。其中有 `input` 元素，用户可输入价格和数量，以及一个 `button`，用于将表单数据提交到服务器。我们定义了代码块，用于显示 `input` 元素值相乘的结果，以及一个时间戳，用于演示结果何时被缓存。你可以在清单 20-2 中看到我们为实现计算器编写的代码，该清单展示了 `CachedForm.aspx.cs` 代码隐藏文件的内容。

***清单 20-2***。`CachedForm.aspx.cs` 代码隐藏文件的内容

```
using System;

namespace Caching {
    public partial class CachedForm : System.Web.UI.Page {
        private double total = 0;

        protected void Page_Load(object src, EventArgs args) {
            if (IsPostBack) {
                total = double.Parse(quantity.Value)
                    * double.Parse(price.Value);
            }
        }
        
        protected string GetTotal() {
            return total == 0 ? "" : total.ToString("C");
        }

        protected string GetTimeStamp() {
            return DateTime.Now.ToLongTimeString();
        }
    }
}
```

这是一个简单的计算器，你可以启动应用程序并请求 `/CachedForm.aspx` URL 来查看，如图 20-1 所示。在 `input` 元素中输入值，点击 `Submit` 按钮，服务器将生成一个包含数值结果和时间戳的响应。

![9781430242543_Fig20-01.jpg](img/9781430242543_Fig20-01.jpg)

图 20-1。`Caching` 项目中 `CachedForm.aspx` 页面的输出

### 缓存 Web 窗体输出

使用输出缓存最简单的方法是存储 Web 窗体生成的完整结果，而最简单的方式是使用 `OutputCache` 指令。你可以在清单 20-3 中看到我们如何将该指令应用于 `CachedForm.aspx` Web 窗体文件。

***清单 20-3***。将 `OutputCache` 指令应用于 `CachedForm.aspx` 文件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CachedForm.aspx.cs" Inherits="Caching.CachedForm" %>

<%@ OutputCache Duration="60" VaryByParam="none" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
    <!-- 为简洁起见，省略了内容元素 -->
</html>
```

这是 `OutputCache` 指令的基本用法，我们用它来告诉 ASP.NET 框架将 Web 窗体的输出缓存 60 秒，如 `Duration` 属性所指定。`VaryByParam` 属性允许我们创建缓存内容的不同版本。将其值设置为 `none` 会禁用此功能，但我们将在本章后面展示其工作原理。

你可以通过启动应用程序并重复请求 `/CachedForm.aspx` URL 来测试缓存的效果。在应用 `OutputCache` 指令之前，每次请求或提交 Web 窗体时，重新加载该窗体都会显示不同的时间戳，但现在你会看到，原始请求的输出会在 60 秒内被所有后续请求重复使用。

这是 `OutputCache` 指令的基本用法，但我们还可以通过该指令定义的属性来控制缓存过程，这些属性已在表 20-1 中描述。`OutputCache` 指令必须与 `VaryByHeader` 或 `VaryByControl` 属性一起定义。

表 20-1。`OutputCache` 指令定义的属性

| 名称 | 描述 |
| --- | --- |
| `CacheProfile` | 指定预定义的缓存配置。（详情请参阅“创建缓存配置文件”部分。） |
| `Duration` | 指定 Web 窗体输出将被缓存的秒数。 |
| `Location` | 使用 `OutputCacheLocation` 枚举中的值指定输出可以缓存的位置。（详情请参阅“控制端到端缓存”部分。） |
| `NoStore` | 当设置为 `true` 时，发送给客户端的响应会将 `Pragma` 头设置为 `no-store`。（详情请参阅“控制端到端缓存”部分。） |
| `SqlDependency` | 创建对 SQL 表的依赖。正如我们在第 19 章中解释的，我们不推荐 SQL 依赖功能，也不使用它。在“创建缓存依赖项”部分，我们将展示如何创建其他类型的依赖。 |
| `VaryByCustom` `VaryByHeader` `VaryByParam` `VaryByContentEncodings` | 这些属性允许针对不同类型的请求缓存输出的不同版本。（详情请参阅“缓存内容的多个副本”部分。） |

我们将在后续章节中解释并演示不同的指令属性。

### 应用输出缓存的最佳实践

输出缓存与数据缓存有许多共同特征，应以类似的方式应用。（关于我们的最佳实践建议，请参阅第 19 章。）

在构建完应用程序的其余部分并了解其性能之前，不要应用输出缓存。如果无需缓存就能实现目标，那就不要使用——任何类型的缓存都会使调试问题变得更加困难。对于缓存输出尤其如此，因为你通常无法确定哪些内容是刚刚生成的，哪些来自缓存。（当我们在本章后面讨论更高级的示例时，你会看到这可能会变得多么复杂。）

始终确保用户获得正确的内容。我们将在本章后面展示如何缓存 Web 窗体输出的不同变体。



一个常见的错误是忘记为应用程序可能接收的每种不同请求创建变体，这会导致用户提交的表单数据被忽略，并返回无意义或不准确的响应。在输出缓存方面，你需要测试所有内容——每个 Web 表单的每个可能请求，以及每种表单数据值的排列组合。如果你无法进行此类测试，则应避免使用输出缓存，因为它很容易配置错误或使用不当。

**控制端到端缓存**

`OutputCache`指令不仅控制服务器端的响应缓存，还可用于设置响应头，通过`Location`和`NoStore`属性向浏览器和代理服务器提供关于如何缓存响应的指令。

`Location`属性从`System.Web.UI.OutputCacheLocation`枚举中取值，该枚举定义了我们在表 20-2 中展示的值。

表 20-2. `OutputCacheLocation`枚举定义的值

| 名称 | 描述 |
| --- | --- |
| `Any` | `Cache-Control`头设置为`public`，表示内容可被客户端和代理服务器缓存。该内容也将在服务器端使用 ASP.NET 输出缓存进行缓存。 |
| `Client` | `Cache-Control`头设置为`private`，表示内容可被客户端缓存，但代理服务器不可缓存。该内容也将在服务器端使用 ASP.NET 输出缓存进行缓存。 |
| `Downstream` | `Cache-Control`头设置为`public`，表示内容可被客户端和代理服务器缓存。该内容不会使用 ASP.NET 输出缓存进行缓存。 |
| `None` | `Cache-Control`头设置为`no-cache`，表示内容不可被客户端和代理服务器缓存。不会使用 ASP.NET 输出缓存。 |
| `Server` | `Cache-Control`头设置为`no-cache`，但内容将使用 ASP.NET 输出缓存进行缓存。 |
| `ServerAndClient` | `Cache-Control`头设置为`private`，表示内容可被客户端缓存，但代理服务器不可缓存。该内容也将在服务器端使用 ASP.NET 输出缓存进行缓存。 |

默认值是`Any`，这意味着内容将在服务器、代理服务器和客户端被缓存——这通常是所需的行为。如果你因任何原因禁用缓存，还应将`NoStore`属性设置为`true`，这将在`Location`属性设置的值之外，额外将`Cache-Control`头设置为`no-store`。

主流浏览器中缓存的实现通常相当一致，但有些浏览器只有在存在`no-store`头值时才会停止缓存内容。这是基于某些浏览器对标准的更严格解释。

**缓存内容的多个副本**

通过`OutputCache`指令应用的缓存存在一个严重问题。要查看该问题，请启动应用程序，导航到`CachedForm.aspx`，在`input`元素中输入值，然后点击`Submit`按钮。

浏览器将提交数据，服务器将响应一个 HTML 页面，该页面会被缓存 60 秒。一旦浏览器显示结果，在`input`元素中输入两个新值并再次提交表单。你将看到初始结果，并且你输入的值将被初始请求中使用的值替换。

发生这种情况是因为输出缓存以相同方式响应所有请求。这对于内容完全不变化的情况很好，但在我们根据用户输入生成结果时就不太有用了。幸运的是，我们可以使用`OutputCache`指令定义的属性来改变这种行为。

要解决当前问题，我们希望为每个唯一的`input`元素值组合生成并缓存一个响应。这将使我们能够利用已经执行过的计算，同时仍然为用户提供有意义的响应。

我们可以通过使用`VaryByParam`属性来实现所需效果，该属性允许我们将表单字段名称和查询字符串参数指定为分号分隔的列表，用于创建缓存数据的不同副本，如清单 20-4 所示。

***清单 20-4***. 在`CachedForm.aspx`文件中基于表单数据变化缓存内容

```
...
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CachedForm.aspx.cs" Inherits="Caching.CachedForm" %>

<%@ OutputCache Duration="60" VaryByParam="quantity;price"%>

<!DOCTYPE html>
...
```

通过此更改，为每个唯一的值组合生成的输出是`quantity`和`price`的`input`元素。我们可以排除任何不影响 Web 表单生成内容的表单元素或查询字符串参数。

如果我们希望考虑所有查询字符串和表单值，可以使用星号，如下所示：

```
...
<%@ OutputCache Duration="60" VaryByParam="*"%>
...
```

使用星号值时请小心。我们在第 18 章中描述的状态视图功能，会为每个响应添加一个值，该值会在下一次请求中返回给服务器。为避免数据篡改，视图状态数据使用消息认证码生成，这会产生一个唯一的视图状态数据值。这意味着永远不会发生缓存，因为视图状态数据作为隐藏的表单值提供，而星号设置会告诉输出缓存将其考虑在内。

当在`OutputCache`指令上为`VaryByParam`属性使用星号值时，你还应将`Page`指令上的`EnableViewStateMac`属性设置为`false`，如清单 20-5 所示。

***清单 20-5***. 在`CachedForm.aspx` Web 表单中禁用视图状态消息认证码

```
...
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CachedForm.aspx.cs" Inherits="Caching.CachedForm"
    EnableViewStateMac="false"%>

<%@ OutputCache Duration="60" VaryByParam="*"%>
...
```

视图状态数据仍会添加到每个请求和响应中，但它将不再是唯一的，因此不会对`VaryByParam`属性造成问题。有关视图状态的更多详细信息，以及为什么你可能希望保持其启用状态而仅按名称指定表单和查询字符串值，请参阅第 3 部分。

![image](img/sq.jpg) **提示** 进行此更改时，你可能会看到关于视图状态信息损坏的警告。这是因为缓存中已存在的数据。请使用 IIS Express 退出应用程序。重新启动应用程序，一切应该正常。

为方便将来快速参考，我们在表 20-3 中列出了可用于`VaryByParam`属性的不同值。

表 20-3. 可在`OutputCache`指令中与`VaryByParam`属性一起使用的值

| 名称 | 描述 |
| --- | --- |
| `none` | Web 表单生成的输出的单个版本将被缓存，并用于服务所有请求，无论表单数据或查询字符串值如何。 |
| `name1;name2;name3` | 将为每个唯一的表单和查询字符串值组合缓存 Web 表单的输出。后续具有相同值的请求将接收缓存的数据，即使其他表单或查询字符串值不同。 |
| `*` | 将为*每个*唯一的表单和查询字符串值组合缓存 Web 表单的输出。除非`Page`指令上的`EnableViewStateMac`属性设置为`false`，否则不要使用此值。 |



### 基于标头缓存多个副本

缓存 Web 窗体输出多个版本的最常见原因是为了适应表单和查询字符串输入的差异，但我们也可以利用请求的其他特性来实现类似效果。

我们可以使用 `VaryByHeader` 属性来指定一个或多个用分号分隔的标头。每个唯一的标头值组合都将用于缓存 Web 窗体输出的不同版本。

我们可以使用 `VaryByContentEncodings` 属性，根据 `accept-encoding` 标头的值来缓存不同版本的内容。这些属性可以与 `VaryByParam` 属性结合使用，以扩大缓存唯一内容的请求范围，如清单 20-6 所示。

**清单 20-6**。在 `CachedForm.aspx` Web 窗体中使用 `VaryByHeader` 属性

```
... <%@ OutputCache Duration="60" VaryByParam="*"VaryByHeader="user-agent"%> ...
```

我们选择了 `user-agent` 标头，这意味着我们将根据发出请求的浏览器类型来缓存输出的不同版本。我们将在第 4 部分中回到 ASP.NET 如何处理不同浏览器的问题，这比使用 `VaryByHeader` 属性更优雅。

### 基于其他原因缓存多个副本

我们可以通过使用 `VaryByCustom` 属性来自定义请求被视为等同的依据。此属性与全局应用程序类结合使用，允许我们查看请求的任何方面，并以适合我们应用程序的方式对其进行分类。

为了演示这一点，我们将回到表单数据和视图状态数据的问题。在本章前面，我们解释过，必须先在 `Page` 指令上设置 `EnableViewStateMac` 属性，然后才能在 `OutputCache` 指令上为 `VaryByParam` 属性使用星号值。这带来了一个难题。我们有充分的理由希望保持视图状态消息身份验证功能开启，但我们不想逐一列出表单中的每个字段，因为我们知道它们最终会因未来更新而不同步，从而导致缓存问题。

一个解决方案是使用 `VaryByCustom` 属性。在清单 20-7 中，我们更新了 `CachedForm.aspx` 文件中的 `OutputCache` 指令以使用此属性。

**清单 20-7**。在 `CachedForm.aspx` 文件中应用 `VaryByCustom` 属性

```
... <%@ Page Language="C#" AutoEventWireup="true"EnableViewStateMac="true" 
    CodeBehind="CachedForm.aspx.cs" Inherits="Caching.CachedForm" %>
<%@ OutputCache Duration="60"VaryByParam="none" VaryByCustom="formdata"%>
...
```

我们添加了 `VaryByCustom` 属性，并将 `VaryByParam` 属性设置为 `none`，以便禁用基于表单数据区分请求的内置支持。我们不能移除这个属性，因为 `OutputCache` 指令必须包含 `VaryByParam` 或 `VaryByControl` 属性（我们将在本章后面解释）。

我们为 `VaryByCustom` 属性设置的值将传递给处理请求的自定义代码，因此我们可以使用应用程序中任何有意义的取值。我们选择了 `formdata` 值，用它来表示我们希望根据所有表单值（ASP.NET 基础结构添加的值除外，例如视图状态数据）来区别对待请求。

为了实现自定义的区分逻辑，我们需要向示例应用程序添加一个全局应用程序类，并重写 `GetVaryByCustomString` 方法，如清单 20-8 所示。（你可以在第 13 章中了解更多关于全局应用程序类的信息。）

**清单 20-8**。在 `Global.asax.cs` 文件中重写 `GetVaryByCustomString` 方法

```
using System.Linq;
using System.Text;
using System.Web;

namespace Caching {
    public class Global : System.Web.HttpApplication {

        public override string GetVaryByCustomString(HttpContext context, 
                string custom) {

            if (custom == "formdata") {
                var keys = context.Request.Form.AllKeys 
                    .Where(k => !k.StartsWith("__")) 
                    .OrderBy(k => k);
                StringBuilder sb = new StringBuilder(Request.FilePath);
                foreach (string key in keys) {
                    sb.AppendFormat("&{0}={1}", key, context.Request.Form[key]);
                }
                return sb.ToString();

            } else {
                return base.GetVaryByCustomString(context, custom);
            }
        }
    }
}
```

`GetVaryByCustomString` 方法接收一个 `HttpContext` 对象和一个 `string`。该字符串的值对应于我们在 Web 窗体中为 `VaryByCustom` 属性设置的值：在我们的示例中是 `formdata`。

![image](img/sq.jpg) **提示** `HttpApplication` 类内置了根据发出请求的浏览器缓存不同版本响应的支持。要使用此功能，只需将 `VaryByCustom` 属性设置为 `browser`。

我们使用 `string` 值来确定如何被要求区分请求。在此示例中，我们只实现了一种技术，但不同的 Web 窗体可以为 `VaryByCustom` 属性定义不同的值，因此在全局应用程序类中确保清楚自己被要求做什么非常重要。

`GetVaryByCustomString` 方法的结果是一个字符串。该字符串的值无关紧要，但生成相同字符串的请求将被视为等同，并获得相同的缓存输出副本。

我们希望将所有具有相同表单数据值的请求视为等同，因此我们使用 LINQ 和 `StringBuilder` 类来创建一个包含我们感兴趣的表单值的键和值的字符串。我们排除了任何名称以两个下划线开头的元素，因为这是 ASP.NET 标记其添加到表单中的方式。我们生成如下字符串：

```
/CachedForm.aspx&price=5.50&quantity=10
```

任何具有相同表单数据值的请求都将从 `GetVaryByCustomString` 方法生成相同的结果，并在有可用缓存版本时获得缓存的响应副本。

使用 `GetVaryByCustomString` 方法时需要注意几点。首先，始终确保被请求的 Web 窗体包含在结果中。如果不这样做，最终可能会返回为另一个 Web 窗体生成的内容。

其次，始终对你处理的值进行排序。我们在清单中使用了 LINQ 的 `OrderBy` 扩展方法，这使我们能够处理表单数据顺序不同的请求。

最后一点是，你可以基于 ASP.NET 框架通过 `HttpContext` 对象提供的内置功能进行构建。这意味着你可以根据用户或会话状态数据中的值等条件将请求分组。不要害怕尝试，但请记住要彻底测试。

### 创建缓存配置文件

当项目中有大量 Web 窗体时，你会发现自己反复重复相同的 `OutputCache` 指令属性，这使得应用更改变得繁琐、耗时且容易出错，因为你需要查找并更新所有对特定标头或表单元素的引用。

一种更简洁的方法是在 `Web.config` 文件中定义*缓存配置文件*。缓存配置文件是一种预配置的缓存配置，你可以通过名称在 Web 窗体中引用它。



当您想要进行更改时，可以修改配置文件定义，这将影响所有使用该配置文件的 Web Forms。在清单 20-9 中，您可以看到我们在`Web.config`文件中定义了一对配置文件。

**清单 20-9**. 在`Web.config`文件中定义输出缓存配置文件

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <caching>
        <cache disableExpiration="false" disableMemoryCollection="false"
               privateBytesLimit="0" privateBytesPollTime="00:01:00"
               percentagePhysicalMemoryUsedLimit="90" />
        <outputCacheSettings>
          <outputCacheProfiles>
            <add name="standard" varyByParam="none" varyByCustom="formdata"/>
          </outputCacheProfiles>
        </outputCacheSettings>
      </caching>
    </system.web>

  <system.webServer>
    <modules>
      <add name="RequestEventMap" type="Caching.RequestEventMapModule"/>
    </modules>
  </system.webServer>
</configuration>
```

我们通过`caching/outputCacheSettings/outputCacheProfiles`元素定义输出缓存配置文件，该元素位于`Web.config`文件的`configuration/system.web`节中。`outputCacheProfiles`元素维护一个配置文件的集合，这意味着我们使用`add`、`remove`和`clear`元素来管理该集合。如清单所示，我们使用`add`元素创建新的配置文件。`name`属性定义了一个标签，我们可以通过它来引用该配置文件，并且还有一些属性对应于`OutputCache`指令定义的每个属性。您可以看到我们创建了一个配置文件，它重现了上一节中直接在`CachedForm.aspx`文件中定义的设置，禁用了基于参数和表单数据的变体，并启用了我们自定义的请求区分代码。在清单 20-10 中，您可以看到我们如何将此配置文件应用于`CachedForm.aspx`文件。

**清单 20-10**. 在`CachedForm.aspx`文件中使用输出缓存配置文件

```aspx
...
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CachedForm.aspx.cs" Inherits="Caching.CachedForm" %>

<%@ OutputCache Duration="60" CacheProfile="standard" %>

<!DOCTYPE html>
...
```

我们可以在整个应用程序中使用此缓存配置文件。当我们想要更改输出缓存的方式时，我们可以修改`Web.config`文件中的配置文件（这将影响所有使用`standard`配置文件的 Web Forms），或者创建并应用一个新的配置文件（这将仅影响`Cached.aspx` Web Form）。

### 选择性更新内容

缓存 Web Form 的完整输出并不总是合理的。相反，您通常希望将缓存的内容与每个请求独有的内容混合在一起。作为一个简单的演示，我们对`CachedForm.aspx` Web Form 进行了添加，如清单 20-11 所示。

**清单 20-11**. 向`CachedForm.aspx`文件中添加每个请求独有的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CachedForm.aspx.cs" Inherits="Caching.CachedForm" %>

<%@ OutputCache Duration="60" CacheProfile="standard" %>

<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div.panel { margin: 10px 0;}
        div.panel label { display: inline-block; text-align: right;
                width: 60px; margin-right: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <div class="panel"><label>Quantity:</label>
            <input id="quantity" name="quantity" value="10" runat="server"/></div>
        <div class="panel"><label>Price:</label>
            <input id="price" name="price" value="5.50" runat="server"/></div>

        <div class="panel"><button type="submit">Submit</button></div>
        <div class="panel">Total price: <%: GetTotal() %></div>
        <div class="panel">Generated at: <%: GetTimeStamp() %></div>
        <div class="panel">Requested at: <%: GetTimeStamp() %></div>
    </div>
    </form>
</body>
</html>
```

我们添加了包含 Web Form 请求时间的元素。缓存此内容将是荒谬的，因为它会发送导致生成响应的初始请求的详细信息，而不是当前请求的时间。同样，我们也不想仅仅为了一个数据值而完全停止缓存。

答案是`Substitution`控件，我们可以将其添加到 Web Form 中，以标记一个应动态生成的内容区域，即使响应的其余部分是从输出缓存中生成的。您可以在清单 20-12 中看到我们如何将`Substitution`控件应用于`CachedForm.aspx`文件。

**清单 20-12**. 在`CachedForm.aspx`文件中应用`Substitution`控件

```aspx
...
<div class="panel">Generated at: <%: GetTimeStamp() %></div>
<div class="panel">
    Requested at:<asp:Substitution MethodName="GetDynamicTimeStamp" runat="server"/>
</div>
...
```

`Substitution`控件定义了`MethodName`属性，该属性用于指定代码隐藏类中的一个方法，该方法将被调用来获取动态内容。我们指定了名称`GetDynamicTimeStamp`，清单 20-13 展示了我们如何在`CachedForm.aspx.cs`代码隐藏文件中实现此方法。

**清单 20-13**. 在`CachedForm.aspx.cs`代码隐藏文件中定义替换方法

```csharp
using System;
using System.Web;

namespace Caching {
    public partial class CachedForm : System.Web.UI.Page {
        private double total = 0;

        protected void Page_Load(object src, EventArgs args) {
            if (IsPostBack) {
                total = double.Parse(quantity.Value)
                    * double.Parse(price.Value);
            }
        }
        
        protected string GetTotal() {
            return total == 0 ? "" : total.ToString("C");
        }

        protected string GetTimeStamp() {
            return GetDynamicTimeStamp(null);
        }

        protected static string GetDynamicTimeStamp(HttpContext context) {
            return DateTime.Now.ToLongTimeString();
        }
    }
}
```

![image](img/sq.jpg) **提示** 这被称为 *donut caching*，其中 Web Form 的输出被缓存，除了某些 *holes*（洞），这些洞是动态生成的——就像一个甜甜圈。

`Substitution`控件使用的方法必须是静态的，接受一个`HttpContext`参数，并返回一个`string`结果。这意味着您不能重用普通的代码隐藏方法（为了避免本例中的重复，我们更改了`GetTimeStamp`方法，使其调用`GetDynamicTimeStamp`）。

![image](img/sq.jpg) **提示** `Substitution`控件会自动对您的方法返回的字符串进行 HTML 编码，这意味着您可以包含用户提供的数据或 HTML 片段，而无需担心自己处理编码。（我们在第 12 章中描述 Web Forms 可以使用的不同类型的代码块时，讨论过 HTML 编码。）



当您使用`Substitution`控件时，每次请求 Web 窗体都会调用您指定的方法，即使响应的其余部分是从输出缓存中检索的。您可以通过启动应用程序、请求`CachedForm.aspx`Web 窗体并刷新浏览器窗口来了解其工作原理。显示内容生成时间和请求时间的时间戳是不同的，如图 20-2 所示。

![9781430242543_Fig20-02.jpg](img/9781430242543_Fig20-02.jpg)

**图 20-2** 在缓存响应中包含动态内容

#### 缓存用户控件输出

我们可以缓存控件以及 Web 窗体的输出。这对于那些依赖数据来显示导航控件但在整个应用程序中使用的控件非常有用。（您可以在第 7 章中看到此类控件的示例，我们在其中为`SportsStore`应用程序创建了一个类别控件。类别不会频繁更改，这使得该控件成为输出缓存的理想候选。）

为了演示此技术，我们在示例项目中添加了一个名为`UnCachedForm.aspx`的新 Web 窗体，您可以在清单 20-14 中看到此文件的内容。顾名思义，此 Web 窗体的输出未被缓存。

***清单 20-14*** `UnCachedForm.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="UnCachedForm.aspx.cs" Inherits="Caching.UnCachedForm" %>
<%@ Register TagPrefix="CC" TagName="Time" Src="∼/CurrentTime.ascx" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style type="text/css">
        div.panel { margin: 5px; padding: 5px; border: thin solid black;}
    </style>
</head>
<body>
    <div class="panel"><CC:Time id="timeControl" runat="server" /></div>
    <div class="panel">Requested at: <%: DateTime.Now.ToLongTimeString()%></div>
</body>
</html>
```

此 Web 窗体包含我们在第 19 章中创建的`CurrentTime`用户控件，以及一个显示 Web 窗体输出生成时间的代码块。`CurrentTime`控件是用户控件的一个示例，我们使用`Web User Control`项模板创建它。我们将在本章后面向您展示如何对服务器控件执行输出缓存。

该 Web 窗体显示两个简单的时间戳——一个来自代码块，一个来自用户控件——目前两者均未实现输出缓存。您可以在图 20-3 中看到 Web 窗体的响应，这是通过启动应用程序并请求`/UnCachedForm/aspx`URL 获得的。

![9781430242543_Fig20-03.jpg](img/9781430242543_Fig20-03.jpg)

**图 20-3** `UnCachedForm.aspx`Web 窗体的输出

我们使用与 Web 窗体相同的`OutputCache`指令来缓存用户控件的输出，如清单 20-15 所示，该清单展示了我们如何将指令应用于`CurrentTime.ascx`文件。

***清单 20-15*** 将`OutputCache`指令应用于`CurrentTime.ascx`文件

```
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="CurrentTime.ascx.cs" Inherits="Caching.CurrentTime" %>
<%@ OutputCache Duration="60" VaryByParam="none" Shared="true" %>
The time from the CurrentTime control is: <%= DateTime.Now.ToLongTimeString() %>
```

当应用于控件时，`OutputCache`指令支持一组不同的属性，如表 20-4 所述。

**表 20-4** 应用于用户控件时`OutputCache`指令定义的属性

| 名称 | 描述 |
| --- | --- |
| `Duration` | 指定 Web 窗体输出将被缓存的秒数。 |
| `ProviderName` | 指定将用于缓存输出的实现。（有关详细信息，请参阅“创建自定义输出缓存”部分。） |
| `Shared` | 当设置为`true`时，缓存的输出将用于包含此控件的任何 Web 窗体。（请参见下面的示例。） |
| `VaryByCustom` `VaryByParam` `VaryByContentEncodings` | 这些属性允许为不同类型的请求缓存不同版本的输出。这些属性对控件的影响与对 Web 窗体的影响相同。（请参见本章前面的示例。） |
| `VaryByControl` | 此属性允许您根据控件包含的其他控件来覆盖控件的输出缓存。（有关详细信息，请参见下文。） |

清单中的`OutputCache`指定控件的输出应缓存 60 秒，没有参数变化，并且我们希望在使用该控件的所有 Web 窗体之间共享控件的缓存输出。

您可以通过启动应用程序、请求`UnCachedForm.aspx`Web 窗体并重新加载页面来查看缓存控件输出的效果。控件显示的时间戳将保持静态，而来自代码块的时间戳则会在每次请求时更新。

![image](img/sq.jpg) **提示** 这被称为*片段缓存*，其中 Web 窗体输出未被缓存，但控件生成的片段被缓存。

为了演示`Shared`属性的效果，我们在示例项目中添加了一个名为`SharedControl.aspx`的 Web 窗体。该 Web 窗体的内容如清单 20-16 所示。

***清单 20-16*** `SharedControl.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="SharedControl.aspx.cs" Inherits="Caching.SharedControl" %>
<%@ Register TagPrefix="CC" TagName="Time" Src="∼/CurrentTime.ascx" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <div><CC:Time id="timeControl" runat="server" /></div>
</body>
</html>
```

此 Web 窗体仅包含`CurrentTime`用户控件。您需要两个浏览器窗口来测试共享控件缓存的工作方式。在第一个窗口中，请求`UnCachedForm.aspx`Web 窗体，在第二个窗口中请求新的`SharedControl.aspx`Web 窗体。重新加载每个页面，您将看到控件显示相同的时间戳。这是因为输出缓存存储了控件响应的单个副本，并使用它来满足两个 Web 窗体的请求。

![image](img/sq.jpg) **提示** 除非您的控件根据包含它们的页面调整其输出（这是一种可能的技术，但我们不建议这样做），否则您应该启用共享控件缓存。只要您的控件生成一致的结果，共享缓存输出就可以提高性能。

#### 基于嵌套控件缓存多个副本

将`OutputCache`指令应用于用户控件意味着控件的完整输出被缓存。如果您的控件是构建在其他嵌套控件之上的，这可能会成为一个问题。在选择返回给客户端的缓存响应时，不会考虑嵌套控件中的更改。

![image](img/sq.jpg) **注意** 这是一个高级主题，依赖于我们直到第 3 部分才讨论的控件功能。我们在此处包含此信息是因为它与缓存有关，但您可以跳过本节，在阅读完控件章节后再返回。

为了演示此问题及其解决方案，我们创建了一个名为`OuterControl`的新用户控件。



`ascx`，你可以在列表 20-17 中看到。这是一个标准的用户控件，但它使用`DropDownList`控件向用户提供颜色选择。（`DropDownList`控件是微软提供的一个控件，用于生成 HTML 的`select`元素。我们在第 3 部分中描述了这种类型的控件。）

***列表 20-17***. `OuterControl.ascx`文件的内容

```
<%@ Control Language="C#" AutoEventWireup="true" CodeBehind="OuterControl.ascx.cs" 
    Inherits="Caching.OuterControl" %>

<%@ OutputCache Duration="60" VaryByParam="none" %>

<div class="panel">
    Response generated at: <%: DateTime.Now.ToLongTimeString() %>
</div>

<div class="panel">
    <asp:DropDownList ID="ddl" runat="server">
        <asp:ListItem>Red</asp:ListItem>
        <asp:ListItem>Green</asp:ListItem>
        <asp:ListItem>Blue</asp:ListItem>
    </asp:DropDownList>
</div>
```

我们已经应用了`OutputCache`指令来缓存控件的输出。在列表 20-18 中，你可以看到`ControlOverride.aspx`Web 窗体的定义，我们将其添加到示例项目中，以便演示`OuterControl`用户控件。

***列表 20-18***. `ControlOverride.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="ControlOverride.aspx.cs" Inherits="Caching.ControlOverride" %>

<%@ Register TagPrefix="CC" TagName="Outer" Src="∼/OuterControl.ascx" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style type="text/css">
        div.panel { margin: 5px; padding: 5px; border: thin solid black;}
    </style>
</head>
<body>
    <form runat="server">
        <CC:Outer runat="server" />
        <div class="panel"><button type="submit">Submit</button></div>
    </form>
</body>
</html>
```

要查看我们创建的问题，请启动应用程序并请求`ControlOverride.aspx`Web 窗体。这将为控件生成一个响应，该响应将被缓存 60 秒。更改`select`元素中的选定值，然后单击`Submit`按钮。你的选择被忽略，因为我们缓存了来自`OuterControl`的简单响应，并且这种方法不考虑其包含的控件的任何更改。

为了解决这个问题，我们在`OutputCache`指令上使用`VaryByControl`属性，指定一个或多个控件的`ID`属性值，当它们的状态发生变化时，应生成新的响应。在列表 20-19 中，你可以看到我们如何将属性应用于`OuterControl.ascx`文件中的`OutputCache`指令。

***列表 20-19***. 将`VaryByControl`属性应用于`OuterControl.ascx`文件中的指令

```
...
<%@ OutputCache Duration="60" VaryByParam="none"VaryByControl="ddl"%>
...
```

此属性确保我们根据`DropDownList`控件的状态缓存控件的多个输出版本。要查看效果，请重新启动应用程序，返回`ControlOverride.aspx`Web 窗体，并从列表中进行新的选择。提交表单时，响应将正确反映你的选择。如果你使用相同的选择提交表单，你将看到使用了缓存的响应（如时间戳所示）。这是我们在其他技术基础上展示的一种变体，用于缓存响应的多个版本，但专门用于包含其他控件的控件。

#### 缓存服务器控件输出

服务器控件是使用 C# 类创建的，并且没有用户控件和 Web 窗体中的声明性组件。这意味着我们不能使用指令来控制输出缓存。

相反，我们必须将属性应用于控件类。

![image](img/sq.jpg) **注意** 这是一个高级主题，依赖于服务器控件，我们直到第 3 部分才会讨论。我们在此处包含此信息是因为它涉及缓存，但你可以跳过本节，并在阅读完控件章节后再返回。

我们使用 Visual Studio 的`ASP.NET Server Control`项模板向示例项目添加了一个名为`TimeServerControl.cs`的新服务器控件类，并使用它定义了一个简单的控件，如列表 20-20 所示。

***列表 20-20***. `TimeServerControl.cs`类文件的内容

```
using System;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Caching {
    
    [PartialCaching(60, VaryByParams="none", Shared=true)]
    public class TimeServerControl : WebControl {
        
        protected override void RenderContents(HtmlTextWriter output) {
            output.WriteFullBeginTag("div");
            output.Write("The server control time is {0}",
                DateTime.Now.ToLongTimeString());
            output.WriteEndTag("div");
        }
    }
}
```

`PartialCaching`属性有一个必需参数，即输出应被缓存的持续时间。其他支持的参数通过名称指定，属性如下：`ProviderName`、`Shared`、`VaryByControls`、`VaryByCustom`和`VaryByParams`。这些属性与用户控件的含义相同，如本章前面的表 20-1 所述。为了演示服务器控件缓存，我们对`UnCachedForm.aspx`文件进行了列表 20-21 所示的添加。

***列表 20-21***. 在`UnCachedForm.aspx`文件中使用服务器控件

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="UnCachedForm.aspx.cs" Inherits="Caching.UnCachedForm" %>

<%@ Register TagPrefix="CC" TagName="Time" Src="∼/CurrentTime.ascx" %>
<%@ Register TagPrefix="CX" Namespace="Caching" Assembly="Caching"  %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style type="text/css">
        div.panel { margin: 5px; padding: 5px; border: thin solid black;}
    </style>
</head>
<body>
    <div class="panel"><CC:Time id="timeControl" runat="server" /></div>
    <div class="panel"><CX:TimeServerControl runat="server" /></div>
    <div class="panel">Requested at: <%: DateTime.Now.ToLongTimeString()%></div>
</body>
</html>
```

结果是服务器控件的输出被缓存 60 秒，就像我们使用用户控件并应用了`OutputCache`指令一样。

#### 创建缓存依赖项

在第 19 章中，我们向你展示了如何为应用程序数据缓存中的项创建依赖项。输出缓存使用相同的核心功能，这意味着我们也可以对 Web 窗体和控件输出执行类似的操作。

为了演示此功能，我们向示例项目添加了一个名为`CitiesForm.aspx`的 Web 窗体。此 Web 窗体读取并显示静态`CitiesList.html`文件的内容。这类似于我们在第 19 章中开发的`CitiesControl`的功能，但我们没有缓存文件中的 HTML 片段——我们将缓存 Web 窗体的完整输出。你可以在列表 20-22 中看到`CitiesForm.aspx`文件的内容。

***列表 20-22***. `CitiesForm.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="CitiesForm.aspx.cs" Inherits="Caching.



```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="CitiesForm.aspx.cs" Inherits="Caching.CitiesForm" %>
<%@ OutputCache Duration="60" VaryByParam="none" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    Here are some cities:
    <%= GetCities() %>
    (Rendered at <%: DateTime.Now.ToLongTimeString() %>)
</body>
</html>
```

我们使用 `OutputCache` 指令将此 Web 窗体的输出缓存 60 秒。Web 窗体显示的城市列表通过 `GetCities` 代码隐藏方法获得，你可以在清单 20-23 中看到该方法的定义，以及为缓存响应创建依赖项的语句。

**清单 20-23.** `CitiesForm.aspx.cs` 代码隐藏文件的内容

```csharp
using System;
using System.IO;

namespace Caching {
    public partial class CitiesForm : System.Web.UI.Page {
        private static readonly string filename = "/CitiesList.html";

        protected void Page_Load(object sender, EventArgs e) {
            Response.AddFileDependency(MapPath(filename));
        }

        protected string GetCities() {
            return File.ReadAllText(MapPath(filename));
        }
    }
}
```

`GetCities` 方法读取并返回 `CitiesList.html` 文件的内容，但对于此示例而言，重要的是 `Load` 事件处理程序方法中的语句：

```csharp
...
Response.AddFileDependency(MapPath(filename));
...
```

我们通过 `Response` 属性获取的 `HttpResponse` 对象，将依赖项与缓存输出关联起来。我们使用了 `AddFileDependency` 方法，该方法接受文件的完全限定名称。（我们将名称传递给 `MapPath` 方法以获取完整的文件路径——我们将在第 22 章中解释其工作原理。）

该依赖项与 `OutputCache` 指令中的指令相结合，这意味着除非 `CitiesList.html` 文件的内容发生更改，否则 `CitiesForm.aspx` Web 窗体的输出将被缓存 60 秒。如果发生这种情况，则 Web 窗体的输出将从缓存中弹出并刷新。`HttpResponse` 方法定义了四种可用于定义依赖项的方法，如表 20-5 所述。

表 20-5. 用于输出缓存依赖项的 `HttpResponse` 方法

| 名称 | 描述 |
| --- | --- |
| `AddCacheDependency(dep1, dep2, ...)` | 创建一个或多个依赖项，使用 `CachedDependency` 对象表示。此方法的参数使用 `params` 关键字进行注释，这意味着你可以指定多个以逗号分隔的对象。 |
| `AddCacheItemDependency(key)` | 对应用程序数据缓存中的单个项创建依赖项，由其键指定。 |
| `AddCacheItemDependencies(keys)` | 对应用程序数据缓存中的多个项创建依赖项，指定为缓存键数组。 |
| `AddFileDependency(name)` | 对文件创建依赖项。 |
| `AddFileDependencies(names)` | 对多个文件创建依赖项，表示为文件名字符串数组。 |

有关 `CacheDependency` 对象以及如何使用它创建复杂缓存方法的详细信息，请参阅第 19 章。

### 使用自定义输出缓存

我们可以用自己的实现替换内置的输出缓存。在本节中，我们将向你展示如何创建并应用自定义缓存。然而，在开始之前，你应该考虑你想要实现的目标。内置缓存将输出存储在内存中。这很有意义，因为从内存中检索输出总是比直接从 Web 窗体或控件生成响应要快。

当你创建自定义缓存实现时，是因为你想要更改缓存内容的存储方式。

对于输出缓存，很少有替代方法能提供比本地内存更好的性能，因此在开始使用基于数据库或文件的输出缓存之前要仔细考虑，因为除非你拥有非常快速的数据库或磁盘系统，否则它无法解决很多问题。（当然，这些东西是存在的，但它们很昂贵——通常比仅仅增加额外的服务器容量更昂贵。）

替换默认输出缓存的一个好理由是当你在云平台上运行 ASP.NET 应用程序时。在这些情况下，云提供商可能会提供一个替代的缓存实现，该实现利用特殊的平台特性或可扩展性，以提供某种附加价值。一个例子来自微软的 Azure App Fabric 缓存，你可以在 `http://msdn.microsoft.com/en-us/library/windowsazure/gg185665.aspx` 了解相关信息。

![image](img/sq.jpg) **警告** 除非你完全确定自己在做什么，否则不要尝试编写自己的缓存实现。良好的缓存代码需要对并行编程概念有扎实的理解、仔细的资源管理以及异常彻底的测试。坚持使用内置实现或现成的替代方案。我们在本章中创建的缓存实现不能替代内置缓存提供程序。

#### 创建自定义缓存实现

我们通过从 `System.Web.Caching.OutputCacheProvider` 类派生并实现 `Add`、`Get`、`Remove` 和 `Set` 方法来创建自定义输出缓存。我们将创建自己的内存中缓存实现来演示此技术。在清单 20-24 中，你可以看到我们添加到示例项目中的 `CustomOutputCache.cs` 类文件的内容。

![image](img/sq.jpg) **警告** 再次强调——以防你错过了之前的警告——不要在实际项目中使用此自定义缓存。它仅用于说明目的，未经测试，并且无法与内置缓存的性能或可靠性相媲美。

**清单 20-24.** `CustomOutputCache.cs` 文件的内容

```csharp
using System;
using System.Collections.Concurrent;
using System.Diagnostics;
using System.Web.Caching;

namespace Caching {

    class CacheItem {
        public object Data { get; set; }
        public DateTime Expiry { get; set; }
        public bool Expired {
            get {
                return DateTime.UtcNow > Expiry;
            }
        }
    }

    public class CustomOutputCache : OutputCacheProvider {
        private ConcurrentDictionary<string, CacheItem> cache;

        public CustomOutputCache() : base() {
            cache = new ConcurrentDictionary<string, CacheItem>();
        }

        public override object Add(string key, object entry, DateTime utcExpiry) {
            if (cache.ContainsKey(key) && !cache[key].Expired) {
                Debug.WriteLine(string.Format("Add: Cache already contains item: {0}",
                    key));
                return Get(key);
            } else {
                Debug.WriteLine(string.Format("Add: Adding new item: {0}", key));
                Set(key, entry, utcExpiry);
                return entry;
            }
        }

        public override void Remove(string key) {
            Debug.WriteLine(string.Format("Remove: {0}", key));
            if (cache.ContainsKey(key)) {
                cache[key] = null;
            }
        }

        public override object Get(string key) {
            if (cache.ContainsKey(key)) {
                CacheItem item = cache[key];
                if (!item.Expired) {
                    Debug.WriteLine(string.Format("Get: Cache contains item: {0}", key));
                    return item.Data;
                } else {
                    Debug.WriteLine(string.Format("Get: Cache item expired: {0}", key));
                    return null;
                }
            } else {
                Debug.WriteLine(string.Format("Get: Cache does not contain item: {0}", key));
                return null;
            }
        }

        public override void Set(string key, object entry, DateTime utcExpiry) {
            Debug.WriteLine(string.Format("Set: Setting item: {0}", key));
            cache[key] = new CacheItem { Data = entry, Expiry = utcExpiry };
        }
    }
}
```



`Format("Get: Expired item: {0}", key)`;  
}  
} else {  
`Debug.WriteLine(string.Format("Get: No item: {0}", key));`  
}  
return null;  
}  

public override void `Set(string key, object entry, DateTime utcExpiry)` {  
`Debug.WriteLine(string.Format("Set: {0}", key));`  
`cache[key] = new CacheItem { Data = entry, Expiry = utcExpiry };`  
}  
}  
}  

实现缓存相当直接。我们将缓存输出存储在 `ConcurrentDictionary` 类中，该类提供线程安全的访问，然后将此集合用作我们必须实现的四个方法的底层存储。

`Remove`、`Get` 和 `Set` 方法正如你所预期的那样，我们将它们的功能映射到我们的底层集合上。唯一的小麻烦是我们需要负责跟踪缓存项的过期日期，这就是为什么我们定义了 `CacheItem` 类，并使用其 `Expired` 属性来决定是否应返回缓存中已有的项。

`Add` 方法比较特殊，因为只有当键尚未关联任何数据时，我们才允许向缓存中添加数据。如果已有缓存数据，则将其作为方法的结果返回。

正如我们已经明确指出的，我们无法与内置提供程序的性能和弹性相抗衡，因此我们通过包含演示缓存使用方式的调试语句来增加一些价值。一旦我们应用了缓存提供程序，您将能够看到我们生成的消息。

### 注册自定义输出缓存实现

我们在 `Web.config` 文件中注册自定义缓存实现，如清单 20-25 所示。

**清单 20-25**。在 `Web.config` 文件中注册自定义输出缓存实现

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <caching>
        <cache disableExpiration="false" disableMemoryCollection="false"
               privateBytesLimit="0" privateBytesPollTime="00:01:00"
               percentagePhysicalMemoryUsedLimit="90" />
        <outputCacheSettings>
          <outputCacheProfiles>
            <add name="standard" varyByParam="none" varyByCustom="formdata"/>
          </outputCacheProfiles>
        </outputCacheSettings>
        <outputCache defaultProvider="custom">
          <providers>
            <add name="custom" type="Caching.CustomOutputCache"/>
          </providers>
        </outputCache>
      </caching>
    </system.web>

  <system.webServer>
    <modules>
      <add name="RequestEventMap" type="Caching.RequestEventMapModule"/>
    </modules>
  </system.webServer>
</configuration>
```

`outputCache` 元素位于文件的 `configuration/system.web/caching` 部分，用于定义新的提供程序。（它也用于配置输出缓存，我们稍后将介绍。）

提供程序使用 `providers/add` 元素定义，该元素定义了一个 `name` 属性（提供程序的唯一名称）和一个 `type` 属性（实现类的名称）。我们使用名称 `custom` 注册了 `Caching.CustomOutputCache` 实现。

我们还指定了默认使用我们的实现，这是通过将 `outputCache` 元素上的 `defaultProvider` 属性值设置为与我们注册类时使用的名称相匹配来实现的——在本例中为 `custom`。

结果是，我们的输出缓存实现将用于处理应用程序中的所有输出缓存。您可以通过启动应用程序、请求 `CachedForm.aspx` Web 窗体，并使用 `Submit` 按钮向服务器提交不同的数据值来查看此效果。

Visual Studio 的 `Output` 窗口将显示由我们的自定义实现类执行的缓存操作的详细信息，如下所示（您可能会得到略有不同的结果）：

```
Get: No item: a2/cachedform.aspx
Add: Adding new item: a2/cachedform.aspx
Set: a2/cachedform.aspx
Set: a2/cachedform.aspxHQFCNformdataV/CachedForm.aspxDE
Get: No item: a1/cachedform.aspx
Add: Adding new item: a1/cachedform.aspx
Set: a1/cachedform.aspx
Set: a1/cachedform.aspxHQFCNformdataV/CachedForm.aspx&price=5.50&quantity=100DE
Get: Cache contains item: a1/cachedform.aspx
Get: No item:      a1/cachedform.aspxHQFCNformdataV/CachedForm.aspx&price=5.50&quantity=200DE
Add: Cache already contains item: a1/cachedform.aspx
Get: Cache contains item: a1/cachedform.aspx
Set: a1/cachedform.aspxHQFCNformdataV/CachedForm.aspx&price=5.50&quantity=200DE
Get: Cache contains item: a1/cachedform.aspx
Get: Cache contains item:      a1/cachedform.aspxHQFCNformdataV/CachedForm.aspx&price=5.50&quantity=200DE
```

您可以从用于缓存输出的键中大致了解应用程序正在处理的请求。

### 动态选择输出缓存实现

我们可以通过重写全局应用程序类中的 `GetOutputCacheProviderName` 方法，为每个请求选择不同的输出缓存实现。ASP.NET 接收到的每个请求都会调用此方法，并向其传递一个 `HttpContext` 对象。该方法的结果是应使用的输出缓存提供程序的名称。在清单 20-26 中，您可以看到我们如何在示例应用程序中实现此方法。

**清单 20-26**。在 `Global.asax.cs` 文件中动态选择输出缓存实现

```
using System.Linq;
using System.Text;
using System.Web;

namespace Caching {
    public class Global : System.Web.HttpApplication {

        public override string GetOutputCacheProviderName(HttpContext context) {
            return Request.RequestType == "POST" ?
                "AspNetInternalProvider" : "custom";
        }

        public override string GetVaryByCustomString(HttpContext context,
                string custom) {

            if (custom == "formdata") {

                var keys = context.Request.Form.AllKeys
                    .Where(k => !k.StartsWith("__"))
                    .OrderBy(k => k);

                StringBuilder sb = new StringBuilder(Request.FilePath);
                foreach (string key in keys) {
                    sb.AppendFormat("&{0}={1}", key, context.Request.Form[key]);
                }
                return sb.ToString();

            } else {
                return base.GetVaryByCustomString(context, custom);
            }
        }
    }
}
```

我们决定按请求类型进行分配。POST 请求由默认的 ASP.NET 输出缓存实现缓存，该实现称为 `AspNetInternalProvider`。

![image](img/sq.jpg) **提示** 默认的 ASP.NET 缓存实现称为 `AspNetInternalProvider`，但它并非派生自 `OutputCacheProvider` 类。该实现早于对自定义缓存实现的支持，并且可以访问我们无法从自定义代码中访问的功能。这是自定义实现即使专门为性能而编写，也难以与内置代码竞争的另一个原因。

对于其他请求类型，我们使用自定义实现。在实际项目中，没有理由按类型分配请求。使用此功能的主要原因在于，如果您正在使用分布式缓存，并且希望区分本地缓存的输出和将要分发的输出。

![image](img/sq.jpg) **提示** 我们并非分布式缓存的狂热粉丝。我们发现它常常带来的问题比解决的问题还多。



如果您正在考虑分布式缓存，那么不要自己编写——这是一项兼具编写良好本地缓存的所有挑战以及大量令人头疼的网络问题的任务。我们使用得相当顺利的两个产品是`memcached`（`http://memcached.org`）和`NCache`（这是商业软件，但已具备各种 ASP.NET 缓存所需的钩子——请参阅`http://www.alachisoft.com/ncache`）。

### 配置输出缓存

我们可以使用`outputCache`元素定义的属性，在`Web.config`文件中配置输出缓存的行为。我们建议使用默认配置，该配置会遵循 Web Forms 和控件定义的缓存指令和属性。我们在表 20-6 中列出了支持的属性。

表 20-6. `Web.config`文件中`outputCache`元素支持的属性

| 名称 | 描述 |
| --- | --- |
| `defaultProvider` | 设置默认的输出缓存实现类。 |
| `enableFragmentCache` | 当设置为`false`时，控件的缓存被禁用。默认值为`true`。 |
| `enableOutputCache` | 当设置为`false`时，Web Forms 的缓存被禁用。默认值为`true`。 |
| `omitVaryStar` | 当为`true`时，响应中会省略`Vary`标头。此标头告诉浏览器何时忽略缓存的响应并发出新请求，类似于我们应用于`OutputCache`指令的`VaryBy`属性。默认值为`false`。 |
| `sendCacheControlHeader` | 当为`true`时，对于所有未使用`Location`指令属性显式设置值的请求，`cache-control`标头都会设置为`private`。默认值为`false`。 |

我们唯一更改配置的时候，是当我们怀疑出现与缓存问题相关的奇怪行为时——在这种情况下，我们会禁用输出缓存，如清单 20-27 所示。

**清单 20-27**. 在`Web.config`文件中禁用所有输出缓存

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <caching>
        <cache disableExpiration="false" disableMemoryCollection="false"
               privateBytesLimit="0" privateBytesPollTime="00:01:00"
               percentagePhysicalMemoryUsedLimit="90" />
        <outputCacheSettings>
          <outputCacheProfiles>
            <add name="standard" varyByParam="none" varyByCustom="formdata"/>
          </outputCacheProfiles>
        </outputCacheSettings>
        <outputCache defaultProvider="custom" enableFragmentCache="false"
               enableOutputCache="false">
          <providers>
            <add name="custom" type="Caching.CustomOutputCache"/>
          </providers>
        </outputCache>
      </caching>
    </system.web>

  <system.webServer>
    <modules>
      <add name="RequestEventMap" type="Caching.RequestEventMapModule"/>
    </modules>
  </system.webServer>
</configuration>
```

![image](img/sq.jpg) **提示** 禁用页面或片段缓存，并使用我们之前创建的自定义输出缓存实现生成的消息来查看对缓存发出了哪些请求，这可能会很有用。

### 综合运用

为了结束本章，我们将向您展示如何更广泛地使用输出缓存。默认情况下，输出缓存仅适用于 Web Forms 和控件，但稍加努力，我们也可以缓存其他类型请求的输出。

我们将创建一个处理程序工厂，用于缓存通用处理程序的输出，我们将通过查找对扩展名为`ASHX`的文件的请求来识别这些处理程序。首先，我们在示例项目中添加了一个名为`CurrentTimeHandler.ashx`的新通用处理程序，并使用代码隐藏类写入时间戳，如清单 20-28 所示。

**清单 20-28**. `CurrentTimeHandler.ashx`文件的内容

```csharp
using System;
using System.Web;

namespace Caching {
     
    public class CurrentTimeHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/plain";
            context.Response.Write(string.Format("Response generated at: {0}",
                DateTime.Now.ToLongTimeString()));
        }

        public bool IsReusable {
            get {
                return false;
            }
        }
    }
}
```

我们继续沿用时间戳的主题，因为它能让我们很容易地看到缓存的效果。下一步是创建一个实现缓存的处理程序。

![image](img/sq.jpg) **注意** 您可能会认为实现缓存的明显位置是模块，因为请求生命周期包含用于定位和更新缓存条目的事件。问题在于，很难拦截处理程序的输出——内置的输出缓存使用 ASP.NET 程序集外部不可用的方法来实现这一点。有很多核心功能是不公开的。微软在每个版本中都会解决更多此类问题，但仍然存在许多非常糟糕的捷径，这些捷径依赖于隐藏的方法，并且对它们正在处理的请求类型做出了一些可怕的假设。这些问题在 ASP.NET 堆栈中足够深入，以至于它们会影响所有 ASP.NET 框架，包括 Web Forms 和 MVC。

#### 创建处理程序工厂类

我们在示例项目中添加了一个名为`CachingHandlerFactory.cs`的新类文件，并使用它来定义清单 20-29 中所示的`IHttpHandlerFactory`实现。

**清单 20-29**. 在`CachingHandlerFactory.cs`文件中创建一个模块

```csharp
using System;
using System.IO;
using System.Web;
using System.Web.Caching;
using System.Web.Compilation;

namespace Caching {

    public class CachingHandlerFactory : IHttpHandlerFactory {
         
        public IHttpHandler GetHandler(HttpContext context, string requestType,
                string url, string pathTranslated) {

            string response = GetFromCache(context, pathTranslated);
            if (response == null) {
                IHttpHandler handler = BuildManager.CreateInstanceFromVirtualPath(
                    context.Request.Path, typeof(IHttpHandler)) as IHttpHandler;

                StringWriter sr = new StringWriter();
                context.Server.Execute(new PageWrapper(handler), sr, true);
                response = sr.ToString();
                AddToCache(context, pathTranslated, response);
            }
            return new CachedResponseHandler(response);
        }

        private void AddToCache(HttpContext context, string path, string output) {
            OutputCacheProvider oc =
                OutputCache.Providers[OutputCache.DefaultProviderName];
            if (oc != null) {
                oc.Add(path, output, DateTime.Now.AddSeconds(60));
            } else {
                context.Cache.Add(path, output, null, DateTime.Now.AddSeconds(60),
                    Cache.NoSlidingExpiration, CacheItemPriority.Low, null);
            }
        }

        private string GetFromCache(HttpContext context, string path) {
            OutputCacheProvider oc =
                OutputCache.Providers[OutputCache.DefaultProviderName];
            if (oc != null) {
                return oc.Get(path) as string;
            } else {
                return context.Cache.
```



`Get(path) as string;`  
`}`  
`}`  
`public void ReleaseHandler(IHttpHandler handler) {`  
`// 未使用`  
`}`  
`}`  
`}`  

要理解这段代码，需要牢记我们正在应对 ASP.NET 框架中一系列的限制和古怪之处。实现自定义输出缓存本应很容易——所有构建块都已就绪——但实际过程却比预想的复杂得多。我们将在后续章节中分解其功能，并解释各部分如何协同工作。

### 缓存响应

`AddToCache` 方法将请求的响应添加到缓存中。我们可以通过 `OutputCacheProvider` 类定义的静态属性来访问输出缓存，这些属性已在表 20-7 中描述。（我们在本章主体部分未提及这些属性，因为它们仅在试图按自己的意愿改造缓存系统时才有用。）

表 20-7. `OutputCacheProvider` 类定义的静态属性

| 名称 | 描述 |
| --- | --- |
| `DefaultProviderName` | 返回默认输出缓存提供程序的名称，该名称由 `Web.config` 文件中 `outputCache` 元素的 `defaultProvider` 属性指定。 |
| `Providers` | 返回一个 `OutputCacheProviders` 集合，可通过数组样式索引器按名称访问。 |

这两个属性使我们能够访问输出缓存实现类——或者说，如果默认输出缓存是使用 `OutputCacheProvider` 基类实现的，它们就能做到。正如我们之前提到的，内置缓存并非公开可用，因此我们唯一能访问的缓存提供程序是我们自己定义的。这引出了我们的第一个变通方案——如果没有可用的 `OutputCacheProvider` 实现，我们就退而使用应用程序数据缓存（如第 19 章所述），如下所示：

```
...
private void AddToCache(HttpContext context, string path, string output) {
    OutputCacheProvider oc = OutputCache.Providers[OutputCache.DefaultProviderName];
    if (oc != null) {
        oc.Add(path, output, DateTime.Now.AddSeconds(60));
    } else {
        context.Cache.Add(path, output, null, DateTime.Now.AddSeconds(60),
            Cache.NoSlidingExpiration, CacheItemPriority.Low, null);
    }
}
...
```

`AddToCache` 方法展示了我们缓存方法的一些局限性——我们缓存固定时长 60 秒，缓存遇到的每一个响应，并且不提供对缓存多个响应的支持以应对表单值或其他请求差异。随着时间的推移，实现所有这些功能是可能的，但我们将保持简单。

### 处理请求

我们使用 `GetHandler` 方法要么返回缓存的响应，要么在无缓存响应时生成新响应并缓存以供将来使用。以下是 `GetHandler` 方法的代码：

```
...
public IHttpHandler GetHandler(HttpContext context, string requestType,
        string url, string pathTranslated) {

    string response = GetFromCache(context, pathTranslated);
    if (response == null) {
        IHttpHandler handler = BuildManager.CreateInstanceFromVirtualPath(
            context.Request.Path, typeof(IHttpHandler)) as IHttpHandler;

        StringWriter sr = new StringWriter();
        context.Server.Execute(new PageWrapper(handler), sr, true);
        response = sr.ToString();
        AddToCache(context, pathTranslated, response);
    }
    return new CachedResponseHandler(response);
}
...
```

我们将最重要的语句标记为粗体。当收到请求时，我们检查是否已有缓存的响应。如果有，则返回一个新的 `CachedResponseHandler` 对象。

![image](img/sq.jpg)

**提示**  我们通过 `BuildManager` 实例化泛型处理程序类，这在第 16 章中简要介绍过。该类负责通过组合标记和代码隐藏文件来生成类，并用于泛型处理程序和 Web 窗体。我们通过下载 .NET 框架参考源文件并在处理程序代码中探索得出了这一点。我们无法重复使用处理程序工厂的技巧，因为该类在 ASP.NET 程序集外部不可用。

`CachedResponseHandler` 类实现了 `IHttpHandler` 接口，允许我们为新请求重新输出之前缓存的响应。我们在添加到示例项目的 `CachedResponseHandler.cs` 类文件中定义了 `CachedResponseHandler` 类。该文件的内容如清单 20-30 所示。

***清单 20-30***.  `CachedResponseHandler.cs` 的内容

```
using System.Web;

namespace Caching {
    public class CachedResponseHandler : IHttpHandler {
        private string cachedResponse;

        public CachedResponseHandler(string response) {
            cachedResponse = response;
        }

        public void ProcessRequest(HttpContext context) {
            context.Response.Write(cachedResponse);
        }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

`ProcessRequest` 方法由 ASP.NET 框架调用以生成响应，它只是写出作为构造函数参数传入的字符串，使此类充当缓存响应与请求映射到 `IHttpHandler` 实现这一期望之间的适配器。

为了生成响应，我们使用了 `HttpServerUtility.Execute` 方法，该方法在第 17 章中描述过。这个方法几乎完美满足我们的需求，因为我们可以提供一个 `StringWriter` 对象来捕获执行处理程序的输出。然而，正如我们在第 17 章中提到的，`Execute` 方法仅对 `Page` 对象有效，这带来了问题，因为我们的泛型处理程序类直接实现了 `IHttpHandler` 接口。我们使用 `PageWrapper` 类来解决这个问题，如下所示：

```
...
StringWriter sr = new StringWriter();
context.Server.Execute(new PageWrapper(handler), sr, true);
...
```

`PageWrapper` 是一个简单的适配器，它接受任何 `IHttpHandler` 实现并将其包装为 `Page` 对象。你可以在清单 20-31 中看到 `PageWrapper` 类的定义，该清单展示了我们添加到示例项目的 `PageWrapper.cs` 类文件的内容。

***清单 20-31***.  `PageWrapper.cs` 类文件的内容

```
using System.Web;
using System.Web.UI;

namespace Caching {

    class PageWrapper : Page {
        private IHttpHandler wrappedHandler;

        public PageWrapper(IHttpHandler handler) {
            wrappedHandler = handler;
        }

        public override void ProcessRequest(HttpContext context) {
            wrappedHandler.ProcessRequest(context);
        }
    }
}
```

使用这些适配器类的结果是，我们能够执行泛型处理程序，捕获结果，然后向 ASP.NET 框架返回一个对象，该对象将直接输出结果而无需重新生成。而且，如果我们已有缓存值，可以直接跳转到返回 `CachedResponseHandler` 对象，而无需实例化泛型处理程序。

### 注册处理程序工厂

最后一步是在 `Web.config` 文件中注册处理程序工厂，使其接收泛型处理程序的请求，如清单 20-32 所示。



（我们还重新启用了输出缓存。）  
***清单 20-32***。在 `Web.config` 文件中注册处理程序工厂  

```xml
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
    <caching>
      <cache disableExpiration="false" disableMemoryCollection="false"
             privateBytesLimit="0" privateBytesPollTime="00:01:00"
             percentagePhysicalMemoryUsedLimit="90" />
      <outputCacheSettings>
        <outputCacheProfiles>
          <add name="standard" varyByParam="none" varyByCustom="formdata"/>
        </outputCacheProfiles>
      </outputCacheSettings>
      <outputCache defaultProvider="custom" enableFragmentCache="true"
             enableOutputCache="true">
        <providers>
          <add name="custom" type="Caching.CustomOutputCache"/>
        </providers>
      </outputCache>
    </caching>
  </system.web>
  <system.webServer>
    <handlers>
      <add name="CachingFactory" path="*.ashx" verb="GET"
           type="Caching.CachingHandlerFactory" />
    </handlers>
    <modules>
      <add name="RequestEventMap" type="Caching.RequestEventMapModule"/>
    </modules>
  </system.webServer>
</configuration>
```

至此，我们为通用处理程序创建了一个非常简单的输出缓存。我们说的“非常简单”是指：没有环形或片段缓存，没有针对表单值的变体，也不支持处理标头。但这个示例再次展示了，即使需要克服一些平台限制，你也能基于核心功能构建出新颖有趣的东西。

### 总结

在本章中，我们展示了 ASP.NET 框架如何处理输出缓存。我们演示了如何使用 `OutputCache` 指令缓存 Web 窗体与用户控件的输出，以及如何对服务器控件使用 `PartialCaching` 属性。我们还介绍了环形缓存和片段缓存，以及缓存输出的多个版本以适配表单数据、标头或在全局应用程序类中表达的任意逻辑的不同方式。

我们展示了如何使缓存输出依赖于应用程序数据缓存中的文件和项，甚至还展示了如何创建自己的输出缓存实现（尽管我们多次警告这样做是个相当糟糕的主意）。在本章结尾，我们演示了如何将简单的输出缓存扩展到通用处理程序的请求。在下一章中，我们将展示当处理请求导致错误时如何响应。

# 第 21 章

![image](img/frontdot.jpg)

# 处理错误

即使是最精心编写和测试的 Web 应用程序也会遇到错误，而处理错误是使用 ASP.NET 工作的重要部分。在本章中，我们将向你展示向用户呈现错误信息的不同方式，包括自定义默认错误页面以及完全掌控错误管理过程。

### 准备示例项目

在本章中，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `ErrorHandling` 的新项目。我们首先使用 Visual Studio 的 `Web 用户控件` 项模板创建了一个名为 `SumControl.acsx` 的新控件。你可以在清单 21-1 中看到该文件的内容。

***清单 21-1***。`SumControl.acsx` 文件的内容  

```asp
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="SumControl.ascx.cs" Inherits="ErrorHandling.SumControl" %>
<div class="panel">
    <label>第一个数字：</label>
    <input name="first" value="10"/>
</div>
<div class="panel">
    <label>第二个数字：</label>
    <input name="second" value="31"/>
</div>
<asp:PlaceHolder ID="resultPlaceholder" runat="server" Visible="false">
    <div class="panel">
        总和为：<span id="result" runat="server"></span>
    </div>
</asp:PlaceHolder>
```

该控件的目的是通过提交表单数据来生成错误。为此，我们定义了一对 `input` 元素，用于收集用户输入的数值，以及一个 `span` 元素，用于显示这些数值的总和。我们使用了一个 `PlaceHolder` 控件（我们将在第 3 部分中深入介绍）来隐藏结果，直到执行计算为止。你可以在清单 21-2 所示的代码隐藏文件中看到我们如何响应请求。

***清单 21-2***。`SumControl.ascx.cs` 文件的内容  

```csharp
using System;

namespace ErrorHandling {
    public partial class SumControl : System.Web.UI.UserControl {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                int first = int.Parse(Request.Form["first"]);
                int second = int.Parse(Request.Form["second"]);
                result.InnerText = (first + second).ToString();
                resultPlaceholder.Visible = true;
            }
        }
    }
}
```

如果处理的是 POST 请求，我们会从表单中提取值，将其转换为数字，然后相加。我们在 `span` 元素上设置了 `runat` 属性，这样可以通过 `result` 变量（即元素 `id` 属性的值）引用该元素，并使用 `InnerText` 属性设置元素内容。我们将 `PlaceHolder` 控件的 `Visible` 属性设置为 `true`，以便用户能看到计算结果。

我们还添加了一个名为 `Default.aspx` 的 Web 窗体，你可以在清单 21-3 中看到它。

***清单 21-3***。`Default.aspx` Web 窗体的内容  

```asp
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="ErrorHandling.Default" %>

<%@ Register TagPrefix="CC" TagName="Sum" Src="~/SumControl.ascx" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div.panel {margin-bottom: 5px; clear: both;}
        div.panel label, div.panel input:not([type=checkbox])  {
            display:inline-block;width: 110px;}
        div.wrapper {border: thin solid black; margin-right: 5px; margin-bottom:
            5px; padding: 5px; float: left; height: 150px; min-width: 100px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div class="wrapper"><h3>页面</h3>
            <div class="panel">
                <input type="checkbox" name="pageAction" value="error" />
                生成错误
            </div>
        </div>
        <div class="wrapper">
            <h3>控件</h3>
            <CC:Sum ID="sumControl" runat="server" />
        </div>
        <div class="panel"><button type="submit">提交</button></div>
    </form>
</body>
</html>
```

该 Web 窗体包含一个复选框，我们将用它来模拟错误，并且它包含了 `SumControl`。你可以在清单 21-4 中看到该 Web 窗体的代码隐藏类。

***清单 21-4***。`Default.aspx.cs` 代码隐藏文件的内容  

```csharp
using System;

namespace ErrorHandling {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack && Request.
```



```  
if (Form["pageAction"] == "error") {  
    throw new ArgumentNullException();  
}  
```  

![image](img/sq.jpg) **注意** 创建 Web 表单后，在 Visual Studio 解决方案资源管理器中右键单击 `Default.aspx`，然后从弹出菜单中选择 `Set As Start Page`。本章我们将创建多个 Web 表单，但其他所有表单都将用于显示错误消息。通过将 `Default.aspx` 设为默认页面，我们确保不会在正常情况下向用户显示一个不应出现的页面。  

如果复选框被选中，我们会抛出一个 `ArgumentNullException`。您可以在图 21-1 中看到该 Web 表单的输出。它生成的 HTML 并不美观，但足以帮助我们深入探讨如何处理出错时的细节。  

![9781430242543_Fig21-01.jpg](img/9781430242543_Fig21-01.jpg)  

图 21-1. `Default.aspx` Web 表单的输出  

![image](img/sq.jpg) **注意** 在本章中，您应通过从 Visual Studio `Debug` 菜单中选择 `Start Without Debugging` 项来启动应用程序。如果您*使用*调试器启动 Web 应用程序，Visual Studio 会贴心地显示应用程序中发生故障的位置。这通常很有用，但本章并非关于调试，我们希望专注于生产环境中发生的情况。因此，我们需要在不使用调试器的情况下启动应用程序。如果您忘记在不使用调试器的情况下启动，而 Visual Studio 显示了 C# 异常的详细信息，只需按 `F5` 键继续即可。  

## 理解错误  

错误有两种类型。一种是我们预期并能处理的错误，也是我们在处理请求时已考虑在内的错误——在第 3 部分中介绍如何处理表单时，我们会看到这类错误的示例。我们知道用户经常会在表单字段中输入令人意外的内容，因此我们可以为此做好规划。  

本章讨论的是另一种错误，我们称之为*故障*。当发生我们未预料到的情况，且无法继续处理请求时，就会发生故障。事实上，故障非常严重，我们最多只能记录问题并向用户显示错误消息。  

ASP.NET 中的所有错误都以 C# 异常的形式表示，而故障则是一种未处理的异常。这些异常通常会向上冒泡到 ASP.NET，后者有处理它们的默认策略。  

### 避免故障  

最常见的故障通常与外部资源和代码缺陷有关。外部资源（如文件或数据库连接）对大多数 Web 表单应用程序至关重要，当这些资源不可用时，通常无法继续提供服务。由代码缺陷引起的故障通常由意外的用户输入导致，但也可能由应用程序进入未预见状态时出现的 bug 引起。  

处理故障就是在糟糕的情况下尽力而为——你所能期望的只是显示一条格式良好的错误消息，并让用户有机会稍后重试。没有人希望自己的应用程序失败，因此从一开始就避免故障要好得多。  

对于外部资源，目标是实现弹性。如果你的数据存储在数据库中，那么当主服务器崩溃时，你应该有一个正在运行的实时副本可供使用。如果你的文件存储在网络设备上，请确保你的网络具有多样化的路由，并且文件可从多个位置获取。（不要将规模误认为是弹性。例如，创建数据库分片可以让你扩展数据库，但如果每个分片只运行在一台服务器上，则对弹性毫无帮助。）  

大多数未预见的状态错误源于应用程序代码中的隐式假设——这时就需要你保持警惕。不要假设数据库总是有你想要的数据，不要假设你得到的 `object` 是你期望的类的实例，也不要假设你正在处理的数据已经规范化且不含 HTML 字符串。编写代码时，要像无法信任数据或基础设施一样，并且当你确实做出假设时，要明确说明。例如，明确说明你的代码假设数据库始终可用。这可能会让指定 DBMS 的人员感到意外，因为他们原本假设你的代码能够容错。（我们见过无数次程序员和 DBA 都假设对方会处理服务故障的情况。）  

假设也是将可管理的错误转化为故障的方式。例如，如果你需要一个整数值，请花时间检查用户是否提供了整数——不要假设他们提供了。如果你进行检查，可以将非整数值视为错误，但当你做出假设时，你会对非数字执行数值操作，这是一种典型且常见的故障。如果你预料到故障，就可以为此做好规划，但当你假设一切顺利时，每个小问题都会将你的应用程序抛入未预见的状态。  

最好的起点是了解 ASP.NET 默认如何处理故障。为此，请从 Visual Studio 调试菜单中选择 `Start Without Debugging` 来启动应用程序（这是我们最后一次特别提醒在不使用调试器的情况下启动应用程序）。将第一个输入元素中的值更改为 `apple`。点击 `Submit` 按钮，你将看到默认的故障处理方式，如图 21-2 所示。  

![9781430242543_Fig21-02.jpg](img/9781430242543_Fig21-02.jpg)  

图 21-2. 黄色死亡屏幕  

如果你一直在使用 ASP.NET，几乎肯定见过这种输出。它通常被称为*黄色死亡屏幕*（YSOD）——这是对旧版 Windows 蓝色死亡屏幕的戏仿。黄色死亡屏幕非常有用——如果你是应用程序的开发人员的话。它包含未处理异常的详细信息、方便的堆栈跟踪以及引发异常的文件名——在本例中，就是未处理的异常。  

在本例中，异常是 `System.FormatException`，因为我们试图将值 `apple` 转换为 `int`。以下是 YSOD 中突出显示的语句：  

```  
int first = int.Parse(Request.Form["first"]);  
```  

这是我们见过的最常见的故障原因——假设用户会提供有效数据。用户总会让你感到意外——在对用户数据进行操作之前仔细检查是值得的。我们特意选择了这个示例，因为代码中实际上有三个假设。第一个假设是我们正在处理一个数字。其他假设同样有害——而且遗憾的是，同样常见：假设用户输入了一个我们可以解析为 `int` 的值，以及假设表单中确实包含 `first` 值。  

在第 3 部分中，我们将向你展示如何以能够向用户提供有用反馈的方式处理来自表单的用户输入。在本章中，我们的代码没有使用这种技术，因此一个小的输入问题就会导致异常向上冒泡到 ASP.NET 框架，在那里它被视为故障，并导致显示 YSOD。  

## 自定义默认行为  

默认的错误处理支持很容易自定义。这是一件好事，因为向用户显示开发人员友好的错误页面总是一个坏主意。



在接下来的章节中，我们将向你展示一系列不同的技术，你可以用它们来自定义错误处理，以改善用户体验。  
![image](img/sq.jpg) **提示** 请记住，我们正在处理无法恢复的问题。我们的目标是停止处理请求，并向用户显示有意义的消息。最好从一开始就避免失败，但即使是在编写得最好的应用程序中，失败*也*会发生，因此做好准备非常重要。

#### 提供通用错误页面

第一种技术是我们创建的每个项目都会使用的——我们设置一个静态 HTML 文件，用于显示通用错误消息。作为演示，我们使用`HTML Page`项模板向示例项目添加了一个名为`Failure.html`的新文件。你可以在清单 21-5 中看到此文件的内容。

***清单 21-5***。`Failure.html`文件的内容

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title></title>
    <style>
        body { font-family: sans-serif;}
    </style>
</head>
<body>
    <h1>Sorry</h1>
    <p>Something has gone terribly wrong and we couldn't do what you asked.</p>
    <p>Please try again.</p>
</body>
</html>
```

与本书中的其他示例一样，我们关注技术而非设计（这很大程度上是因为我们的设计能力非常基础）。我们的`Failure.html`页面极其简单，只是告诉用户出了问题。我们通过`Web.config`文件配置 ASP.NET Framework 来使用这个 HTML 文件，如清单 21-6 所示。

***清单 21-6***。在`Web.config`文件中配置自定义错误页面

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
        <compilation debug="true" targetFramework="4.5" />
        <httpRuntime targetFramework="4.5" />
        <customErrors mode="On" defaultRedirect="/Failure.html">
        </customErrors>
    </system.web>
</configuration>
```

`customErrors`元素属于`Web.config`文件的`configuration/system.web`部分，它定义了我们在表 21-1 中展示的属性。

表 21-1。`customErrors`元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `defaultRedirect` | 指定用于显示失败错误消息的 URL。 |
| `mode` | 设置自定义错误的模式。当值为`Off`时，所有导致错误的请求都会显示“死机黄屏”（YSOD）。当值为`On`时，所有导致错误的请求都会使用自定义错误页面。`RemoteOnly`值对本地机器发出的请求使用“死机黄屏”，对远程请求使用自定义错误页面。默认值为`RemoteOnly`。 |
| `redirectMode` | 指定如何处理导致错误的请求。`ResponseRedirect`值会向浏览器发送一个 HTTP 重定向，指向`defaultRedirect`属性指定的 URL。`ResponseRewrite`值会将指定 URL 的内容作为当前请求的结果写出。默认值为`ResponseRedirect`。 |

使用该表，你可以看到我们对`Web.config`文件的添加指定了`Failure.html`文件作为自定义错误页面，该页面将应用于所有请求，包括来自本地机器的请求。我们没有设置`redirectMode`属性，这意味着浏览器将收到针对`Failure.html`文件的 HTTP 重定向。

![image](img/sq.jpg) **提示** `mode`属性的`RemoteOnly`值旨在允许在生产平台上重现错误，以便可以看到 YSOD 中包含的堆栈跟踪。我们不建议使用此值。

IIS Express 只接受本地连接，这意味着该值在开发期间没有用处。并且，在生产环境中，我们建议你依赖记录导致错误的请求的详细信息，而不是试图在服务于用户的系统上重现问题（如果你部署到像 Azure 这样的云平台，此选项也没有影响）。

你可以通过启动应用程序，在某个`input`元素中输入`apple`，然后点击`Submit`按钮，来查看配置自定义错误页面的效果，如图 21-3 所示。

![9781430242543_Fig21-03.jpg](img/9781430242543_Fig21-03.jpg)

图 21-3。一个简单的 HTML 文件，用于在发生故障时显示

#### 让 IIS Express 处理远程请求

IIS Express 默认只接受本地请求。这在大多数情况下没问题，但在测试对本地和远程请求做出不同响应的错误页面策略时，这没有帮助。我们不喜欢使用这种策略，但在这个边栏中，我们向你展示允许远程连接的步骤，以防你没有盲目遵循我们给出的每一条建议。有一点需要注意：不要使用此技术向用户交付你的应用程序——IIS Express 不是生产应用程序服务器。

首先，我们需要更新 IIS Express 为我们的示例项目提供的配置。右键单击任务栏中的 IIS Express 通知图标，选择`Show All Applications`。在列表中选择`ErrorHandling`项目，然后点击标记为`Config`的链接，这将打开`applicationhost.config`文件。搜索`ErrorHandling`，你会找到类似这样的元素：

```xml
...
<site name="ErrorHandling" id="93">
    <application path="/" applicationPool="Clr4IntegratedAppPool">
        <virtualDirectory path="/" physicalPath="C:\ErrorHandling" />
    </application>
    <bindings>
        <binding protocol="http" bindingInformation="*:20172:localhost" />
     </bindings>
</site>
...
```

你的配置会略有不同，但看起来会非常相似。将`binding`元素的`bindingInformation`属性中的`localhost`替换为`*`（我们已将其加粗），使其看起来像这样：

```xml
...
<binding protocol="http" bindingInformation="*:20172:*" />
...
```

记下端口号——对我们来说是`20172`，但你可能有一个不同的数字，因为它们是 Visual Studio 创建项目时分配的。

接下来，在你的系统防火墙中创建一个开放规则，以便 IIS Express 可以在应用程序将使用的端口（在我们的例子中是`20172`）上接收请求。我们不会为此提供详细说明，因为它们因不同版本的 Windows 而异。（尽管这是不好的做法，但我们只是在定义和测试错误页面策略的一个小时内禁用防火墙。我们完全知道这样做相当愚蠢，但我们在 Apress 测试网络上很安全，该网络本身相当安全。）

最后，我们需要启动 IIS Express。我们需要从管理员命令行而不是 Visual Studio 中执行此操作。在提示符下输入以下命令：

```
"c:\Program Files (x86)\IIS Express\iisexpress.exe" /site:ErrorHandling
```

我们运行的是 64 位版本的 Windows，这就是为什么我们的 IIS Express 安装在`Program Files (x86)`目录中。如果你使用的是 32 位安装，命令将是：

```
"c:\Program Files\IIS Express\iisexpress.exe" /site:ErrorHandling
```

IIS Express 有一个命令行模式，它会响应请求，直到你按下`Q`键。你现在可以看到如何为本地和远程请求生成错误页面。（完成后不要忘记重新打开防火墙。）

在创建任何新的 Visual Studio 项目之前，你必须撤消对配置文件的编辑。



### 创建动态错误页面

仔细观察上图，你会发现浏览器被重定向到的 URL 中包含一个查询字符串，如下所示：

```
http://localhost:58486/Failure.html?aspxerrorpath=/default.aspx
```

`aspxerrorpath` 参数提供了发生错误时我们请求的 URL，我们可以利用此信息，通过 Web 窗体动态生成内容，从而创建更有帮助的错误页面。在清单 21-7 中，你可以看到我们添加到示例项目中的 `DynamicFailure.aspx` Web 窗体的内容。

**清单 21-7**. `DynamicFailure.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="DynamicFailure.aspx.cs" Inherits="ErrorHandling.DynamicFailure" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        body { font-family: sans-serif;}
    </style>
</head>
<body>
<h1>抱歉</h1>
    <p>出现了严重错误，我们无法完成您的请求。</p>
    <p><a href="<%: Request["aspxerrorpath"] %>">请重试。</a></p>
</body>
</html>
```

此 Web 窗体生成与 `Failure.html` 文件相同的基本响应，但我们使用了查询字符串参数，将部分文本转换为一个链接，可用于返回错误发生的位置：

```
...
<p><a href="<%: Request["aspxerrorpath"] %>">请重试。</a></p>
...
```

要查看动态输出，我们必须更改 `Web.config` 文件，如清单 21-8 所示。

**清单 21-8**. 更改自定义错误页面

```
...
<customErrors mode="On" defaultRedirect="/DynamicFailure.aspx">
...
```

使用 Web 窗体作为自定义错误页面时必须小心。如果在错误 Web 窗体生成响应时引发任何异常，用户将看到如图 21-4 所示的消息。

![9781430242543_Fig21-04.jpg](img/9781430242543_Fig21-04.jpg)

图 21-4. 从 Web 窗体呈现错误页面时抛出异常的结果

避免异常的最佳方法是尽可能保持 Web 窗体简单。这意味着要尽量减少代码块和控件，并避免使用母版页。母版页之所以有问题，是因为它们通常用于确保错误页面与应用程序的其余部分保持一致。这意味着要包含导致失败的代码和控件。

### 处理特定的 HTTP 错误

除了一个通用的错误页面外，我们还可以配置用于特定 HTTP 状态码的错误页面，例如 `404`（当找不到 URL 的目标时使用）。

![image](img/sq.jpg) **提示** 本书不打算深入介绍状态码的范围。你可以在 `http://en.wikipedia.org/wiki/List_of_HTTP_status_codes` 查看 HTTP 状态码的完整列表。

生成错误页面的责任由 ASP.NET 和 IIS 分担，具体取决于所请求的 URL 类型。例如，如果用户请求一个 ASPX Web 窗体文件（如 `/DoesNotExist.aspx`），那么 ASP.NET 将负责生成错误，因为 IIS 会将所有对 Web 窗体的请求传递给 ASP.NET 框架。

如果用户请求的 URL 不由 ASP.NET 管理（例如 `/DoesNotExit.html`），则 IIS 将生成错误页面。我们通常希望以一致的方式处理错误，因此这种责任划分意味着我们必须在 `Web.config` 文件中的两个位置应用我们想要的策略——我们想突出显示不同的责任，因此我们将创建不同的错误页面，以明确错误是来自 IIS 还是 ASP.NET。

#### 处理 ASP.NET HTTP 状态码

首先，我们来看一下 ASP.NET HTTP 错误状态码的支持。为此，我们创建了一个名为 `NotFoundASP.html` 的新文件，其内容见清单 21-9。

**清单 21-9**. `NotFoundASP.html` 文件的内容

```
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head>
    <title></title>
    <style>body { font-family: sans-serif;}</style>
</head>
<body>
    <h1>抱歉</h1>
    <p>ASP.NET 找不到您请求的文件。</p>
    <p><a href="/">请重试。</a></p>
</body>
</html>
```

此文件向用户显示一条消息，并包含一个指向应用程序根 URL 的链接。我们将在第 22-24 章中回到 URL 及其管理方式，但本示例的重点是我们重定向到一个与应用程序关联的静态 URL。我们在 `Web.config` 文件中将此 HTML 文件注册为 404 错误的处理程序，如清单 21-10 所示。

**清单 21-10**. 将 `NotFoundASP.html` 文件注册为 ASP.NET 框架 404 错误的处理程序

```
<?xml version="1.0"?>

<configuration>
  
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
      <customErrors mode="On" defaultRedirect="/DynamicFailure.aspx">
        <error statusCode="404" redirect="/NotFoundASP.html"/>
      </customErrors>
    </system.web>

</configuration>
```

`error` 元素与我们之前添加的 `customErrors` 元素一起定义，并定义了我们在表 21-2 中描述的属性。

表 21-2. `customErrors`/`error` 元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `statusCode` | 声明所关联的 HTTP 状态码。 |
| `redirect` | 遇到 `statusCode` 属性所表示的错误时将使用的 URL。 |

你可以定义多个 `error` 元素，每个元素对应一个你想要管理的状态码。如清单所示，我们指定了当本应返回 404 状态码给客户端时，使用我们的 `NotFoundASP.html` 文件。

![image](img/sq.jpg) **注意** 请注意，我们说的是*本应*返回给客户端。当我们定义自定义错误处理程序时，我们会阻止 HTTP 状态码被发送回浏览器。相反，浏览器会被重定向到我们的错误页面，该页面会以 200 状态码返回，表示请求成功。这样做是因为许多浏览器在服务器返回 404 等错误码时会显示自己的错误消息，这会阻止我们的自定义消息显示。这种技术的唯一缺点是客户端永远不会知道某个请求导致了错误——它只看到成功的请求——当客户端不是请求常规 HTML 内容的浏览器时，这可能是一个问题。

如果你请求一个扩展名由 ASP.NET 管理的文件（例如 ASPX 或 ASHX 文件）的 URL，你可以看到自定义错误页面。图 21-5 展示了错误消息，我们通过请求 URL `/DoesNotExist.aspx` 获得。

![9781430242543_Fig21-05.jpg](img/9781430242543_Fig21-05.jpg)

图 21-5. 为不存在的 ASP.NET 文件的 URL 生成的自定义错误页面

从图中可能难以辨认，但浏览器被重定向到的 URL 包含我们之前描述的 `aspxerrorpath` 查询字符串参数：

```
http://localhost:58486/NotFoundASP.html?aspxerrorpath=/DoesNotExist.aspx
```

#### 处理 IIS HTTP 状态码

ASP.NET 为与其管理的文件类型相关的请求生成错误页面，而 IIS 则负责处理所有其他请求。



为了演示这一点，我们使用`HTML Page`项模板向示例项目添加了一个名为`NotFoundIIS.html`的新文件。你可以在清单 21-11 中看到此文件的内容。

**清单 21-11.** `NotFoundIIS.html`文件的内容

```
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head>
    <title></title>
    <style>body { font-family: sans-serif;}</style>
</head>
<body>
    <h1>Sorry</h1>
    <p>IIS can't find the file you asked for.</p>
    <p><a href="/">Please try again.</a></p>
</body>
</html>
```

这基本上与我们用于 ASP.NET 示例的内容相同，只是对文本进行了调整，以明确是 IIS 生成了错误页面。我们在`Web.config`文件中注册自定义 IIS 错误页面，但位于不同的节中，如清单 21-12 所示。

**清单 21-12.** 在`Web.config`文件中注册自定义 IIS 错误页面

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
      <customErrors mode="On" defaultRedirect="/DynamicFailure.aspx">
        <error statusCode="404" redirect="/NotFoundASP.html"/>
      </customErrors>
    </system.web>

  <system.webServer>
    <httpErrors errorMode="Custom">
      <remove statusCode="404"/>
      <error statusCode="404" responseMode="Redirect" path="/NotFoundIIS.html"/>
    </httpErrors>
  </system.webServer>
</configuration>
```

我们使用`httpErrors`元素设置自定义错误处理，该元素定义在`Web.config`文件的`system.webServer`节中。`httpErrors`元素定义了表 21-3 中描述的属性。

**表 21-3.** `system.webServer/httpErrors`元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `defaultPath` | 设置一个通用错误页面的路径，但除非你使用 IIS 管理器显式解锁配置节，否则无法设置此属性。因此，你不应依赖此属性。 |
| `defaultResponseMode` | 指定错误页面内容如何返回给浏览器。`Redirect`值向错误页面发送 HTTP 重定向值，`ExecuteURL`值生成动态响应（例如来自 Web 窗体），`File`值指定从文件加载错误页面。（如果你希望使用不属于项目的文件，`File`选项很有用。） |
| `errorMode` | 指定如何生成错误页面。`Custom`值使用`defaultPath`值（如果你能解锁它）或使用`error`元素指定的单个页面（我们将在下面描述）生成错误页面。`Detailed`值生成包含开发者友好细节的错误消息，`DetailedLocalOnly`值为远程请求生成自定义错误消息，为本地请求生成详细消息。 |
| `existingResponse` | 指定 IIS 如何处理由 ASP.NET Framework 生成的错误，但仅在自定义 ASP.NET 错误被禁用时有效。`PassThrough`值传递 ASP.NET 错误，`Replace`值生成 IIS 错误响应以替换 ASP.NET 的响应，`Auto`属性根据 ASP.NET 响应动态决定。 |

在清单中，我们为`errorMode`属性定义了一个值以启用自定义 IIS 错误。我们不能像为 ASP.NET 错误那样设置一个通用页面，因为`defaultPath`属性被锁定了。（我们将在第 27 章中解释配置条目如何被锁定。）

我们使用`error`元素为单个状态码定义错误页面，该元素定义了我们在表 21-4 中显示的属性。

**表 21-4.** `system.webServer/httpErrors/error`元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `path` | 指定将用于生成错误页面的 URL 或文件。 |
| `responseMode` | 指定错误生成的方式。此属性使用与`httpErrors`元素上的`defaultResponseMode`属性相同的值（并覆盖它）。 |
| `statusCode` | 指定元素关联的 HTTP 状态码。 |
| `subsStatusCode` | 通过使用子状态码，你可以非常具体地指定错误原因。这些不是 HTTP 标准的一部分，我们在项目中也不使用它们，但你可以在`http://support.microsoft.com/?scid=kb%3Ben-us%3B318380&x=17&y=8`查看子码列表。 |

在清单中，你可以看到我们为 404 状态码定义了一个`error`元素，该元素将浏览器重定向到`/NotFoundIIS.html`。请注意，在`error`元素之前，我们定义了一个`remove`元素：

```
...
<remove statusCode="404"/>
<error statusCode="404" responseMode="Redirect" path="/NotFoundIIS.html"/>
...
```

`error`元素的集合是作为一个集合维护的，IIS 在其配置中定义了一个默认集合。如果你在未先使用`remove`元素删除默认定义的情况下定义`error`元素，将会遇到错误。`remove`元素定义了`statusCode`属性，用于指定应删除哪个默认的`error`元素。

如果你请求一个扩展名*不*由 ASP.NET 管理的文件（例如 HTML 文件）的 URL，你可以看到自定义 IIS 错误页面。图 21-6 展示了错误消息，我们通过请求 URL`/DoesNotExist.html`获得了该消息。

![9781430242543_Fig21-06.jpg](img/9781430242543_Fig21-06.jpg)

**图 21-6.** 从 IIS 生成自定义错误页面

浏览器重定向到的 URL 不包含关于原始请求的任何信息，这意味着我们需要采用不同的方法来定制动态响应的内容。你可以在下一节中看到我们如何做到这一点。

### 创建共享的动态错误页面

我们向你展示了两个不同的静态 HTML 错误页面，以便我们能够区分来自 ASP.NET 的错误页面和来自 IIS 的错误页面。在实际项目中，你很少需要做出这种区分，并且你可以在`Web.config`文件的两个部分中使用相同的 URL。

如果你想创建一个共享的动态响应，则需要付出更多努力。我们向项目添加了一个名为`NotFoundShared.aspx`的新 Web 窗体，我们将用它来演示所需的技术。你可以在清单 21-13 中看到此文件的内容。

**清单 21-13.** `NotFoundShared.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="NotFoundShared.aspx.cs" Inherits="ErrorHandling.NotFoundShared" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head id="Head1" runat="server">
    <title></title>
    <style>
        body { font-family: sans-serif;}
    </style>
</head>
<body>
<h1>Sorry</h1>
    <p>Something has gone terribly wrong and we couldn't do what you asked.</p>
    <p>(You asked <span id="errorSrc" runat="server"></span>
        for: <span id="requestedURL" runat="server"></span>)</p>
    <p><a href="Default.aspx">Please try again.</a></p>
</body>
</html>
```

此 Web 窗体包含`span`元素，我们将使用它们来报告 404 错误的来源和请求的 URL。在清单 21-14 中，你可以看到我们如何在`NotFoundShared.aspx.cs`代码隐藏文件中设置这些`span`元素的内容。

**清单 21-14.**



`NotFoundShared.aspx.cs`代码隐藏文件的内容：

```csharp
using System;
namespace ErrorHandling {
    public partial class NotFoundShared : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            requestedURL.InnerText = Request["aspxerrorpath"] ?? Request.RawUrl;
            errorSrc.InnerText = Request["aspxerrorpath"] == null ? "IIS" : "ASP.NET";
        }
    }
}
```

此技术依赖于 ASP.NET 生成的错误带有`aspxerrorpath`查询字符串参数这一特性。如果该参数存在，则假定我们正在处理 ASP.NET 错误，并使用其值获取用户请求的 URL。如果该参数不存在，则假定我们正在处理来自 IIS 的错误，并通过`Request`属性访问`HttpRequest.RawURL`属性来获取请求的 URL。

![image](img/sq.jpg) **提示** 我们在错误消息中非常具体地指出了问题的来源——这是用户不需要（或不想要）的详细程度。在实际项目中，应专注于用户如何解决该问题——例如，提供有效密码、重新开始或稍后再试。

为了能够使用`RawURL`属性，我们必须更改 IIS 生成错误页面的方式，如清单 21-15 所示，该清单展示了我们对`Web.config`文件所做的更改，以设置共享错误 Web Form。

***清单 21-15***。在`Web.config`文件中为 ASP.NET 和 IIS 错误注册一个 Web Form

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
        <compilation debug="true" targetFramework="4.5" />
        <httpRuntime targetFramework="4.5" />
        <customErrors mode="On" defaultRedirect="/DynamicFailure.aspx">
            <error statusCode="404" redirect="/NotFoundShared.aspx"/>
        </customErrors>
    </system.web>

    <system.webServer>
        <httpErrors errorMode="Custom" existingResponse="Replace">
            <remove statusCode="404"/>
            <error statusCode="404" responseMode="ExecuteURL" path="/NotFoundShared.aspx"/>
        </httpErrors>
    </system.webServer>
</configuration>
```

我们已更新了两个部分中的 URL，以便使用新的 Web Form。同时，我们还更改了 IIS 配置的`responseMode`，以便使用`ExecuteURL`模式。这样做的效果是在不重定向客户端的情况下呈现 Web Form，这意味着导致错误的请求的详细信息（包括`RawURL`属性）可以通过`HttpRequest`对象获取。您可以在图 21-7 中看到请求`/DoesNotExist.aspx`和`/DoesNotExist.html`的效果。

![9781430242543_Fig21-07.jpg](img/9781430242543_Fig21-07.jpg)

图 21-7。从共享 Web Form 生成错误页面

在此示例中，我们暴露了错误来源的细节，但这并不是您应该提供给用户的内容。此技术的重要部分是*您*知道错误来自何处，并且可以利用此信息创建一个可用于为 ASP.NET 和 IIS 错误生成错误页面的 Web Form。

### 为特定 Web Form 指定错误页面

自定义默认行为的最后一种方法是为单个 Web Form 指定错误页面，我们通过`Page`指令中的`ErrorPage`属性来实现。这不是我们在自己的项目中经常使用的技术，但当有少量需要特殊考虑的 Web Form（例如身份验证 Web Form）时，它会很有用。即便如此，我们通常还是依赖 HTTP 状态码来创建错误页面。在清单 21-16 中，您可以看到我们如何将`ErrorPage`属性应用于`Default.aspx` Web Form。

***清单 21-16***。在`Default.aspx` Web Form 中指定错误页面

```aspx
...
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="ErrorHandling.Default"
    ErrorPage="∼/DefaultASPXError.html"%>
...
```

在此示例中，我们指定如果`Default.aspx` Web Form 出现任何未处理的异常，则应向用户显示`DefaultASPXError.html`文件。我们使用`HTML Page`项模板向项目添加了一个名为`DefaultASPXError.html`的新文件，您可以在清单 21-17 中看到该文件的内容。

***清单 21-17***。`DefaultASPXError.html`文件的内容

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title></title>
    <style>body { font-family: sans-serif;}</style>
</head>
<body>
    <h1>抱歉</h1>
    <p>Default.aspx Web Form 出现了问题。</p>
    <p><a href="/">请重试。</a></p>
</body>
</html>
```

![image](img/sq.jpg) **警告** 要使此技术生效，您必须将`customErrors`元素的`mode`属性设置为`On`。如果不这样做，将使用 HTTP 500 状态码的标准错误页面。

此错误页面将`Default.aspx` Web Form 标识为错误的来源。在实际项目中，您可以使用此功能向用户提供具体的说明或支持信息。要查看错误页面，请启动应用程序，在表单字段中输入`apple`，然后单击`Submit`按钮。或者，选中`Generate Error`复选框并单击`Submit`——`ErrorPage`属性用于处理控件或 Web Form 本身中发生的未处理异常。

### 控制错误处理过程

本章到目前为止的所有示例都依赖于 ASP.NET（和 IIS）处理错误的默认行为。对于大多数项目来说，这种默认行为已经足够了。当然，鉴于 ASP.NET Framework 的可扩展性，我们可以完全改变错误处理的方式，这正是本章这一部分要探讨的内容。在接下来的章节中，我们将解释 ASP.NET Framework 中您可以接管控制权并应用自己流程的不同点。

#### 在 Web Form 中处理错误

在第 16 章中，我们解释了构成`Page`类（Web Form 的基类）生命周期的事件序列。其中一个事件是`Error`，当 Web Form（例如，在代码片段中）、代码隐藏类或 Web Form 包含的某个控件中出现未处理异常时，会触发该事件。

![image](img/sq.jpg) **提示** 即使在`Web.config`文件中禁用了自定义错误，`Error`事件也会被触发。您可以通过读取`HttpContext`对象定义的`IsCustomErrorEnabled`属性来判断当前请求是否启用了自定义错误。

通过处理`Error`事件，您可以非常精确地控制错误的处理方式。为了演示这一点，我们定义了一个名为`ComponentError.aspx`的新 Web Form，它将用于呈现关于错误来源的更具体信息。再次强调，在实际项目中您不会这样做，因为这对用户没有帮助，但它有助于我们演示该技术。在清单 21-18 中，您可以看到`ComponentError.aspx`文件的内容。

***清单 21-18***。`ComponentError.aspx`文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="ComponentError.aspx.cs" Inherits="ErrorHandling.ComponentError" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
```



```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <h1>抱歉</h1>
    <p>系统在处理
        <span><%: Request["errorSource"] %></span>
        时发生了严重错误，无法完成您的请求。</p>
    <p>错误类型为：<span><%: Request["errorType"] %></span></p>
    <p><a href="Default.aspx">请重试。</a></p>
</body>
</html>
```

我们使用代码块来显示名为 `errorSource` 和 `errorType` 的请求参数的值。您可以在清单 21-19 中看到我们在 `Default.aspx.cs` 代码隐藏文件中处理 `Error` 事件时如何设置这些值。

***清单 21-19***. 在 `Default.aspx.cs` 代码隐藏文件中处理 `Error` 事件

```csharp
using System;

namespace ErrorHandling {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack && Request.Form["pageAction"] == "error") {
                throw new ArgumentNullException();
            }
        }

        protected void Page_Error(object sender, EventArgs e) {
            if (Context.Error is FormatException) {
                Response.Redirect(string.Format
                    ("/ComponentError.aspx?errorSource={0}&errorType={1}",
                    Request.Path,
                    Context.Error.GetType()));
            }
        }
    }
}
```

我们为 `Error` 事件定义了一个声明式处理程序方法，如果当前处理的异常是 `FormatException`（即在表单中提交 `apple` 时产生的异常类型），则使用该方法将客户端重定向到 `ComponentError.aspx` Web 窗体。

![image](img/sq.jpg) **注意** 控件不会定义 `Error` 事件，控件产生的任何异常都会导致包含该控件的 `Page` 上触发 `Error` 事件——这就是为什么我们在 `Default.aspx` Web 窗体的代码隐藏文件中查找由 `SumControl` 抛出的 `FormatException` 的原因。

我们通过 `HttpContext.Error` 属性（通过 `Page.Context` 便捷属性访问）获取导致触发 `Error` 事件的异常。如果当前处理的不是 `FormatException`，则不做任何操作，这意味着将使用默认的错误处理流程。

在离异常起源点如此近的位置处理 `Error` 事件的主要好处之一是，我们可以访问描述错误的异常，并通过查询字符串将信息传递给将生成错误页面的 Web 窗体。我们利用这一点，在显示的错误页面中包含了异常的类型，如图 Figure 21-8 所示。

![9781430242543_Fig21-08.jpg](img/9781430242543_Fig21-08.jpg)

图 21-8. 在错误页面中使用异常的详细信息

### 在应用程序级别处理错误

未处理的异常会触发由 `HttpApplication` 类定义的 `Error` 事件，我们可以使用全局应用程序类来处理此错误，从而定义自定义错误处理。

拥有一个可以处理所有抛出异常的单一位置是一个有用的特性——我们利用它来找出*真正*出了什么问题。例如，失去对数据库的访问可能会导致各种异常。可能包括请求超时异常、数组长度异常和空引用异常，并且不同的请求会根据数据库消失时它们在处理流程中的位置生成不同的异常。如果我们检查应用程序的底层状态，通常可以为用户提供更有帮助的信息。

#### 清除优先级路径

在演示此技术之前，我们需要做一些清理工作。

全局应用程序类中的 `Error` 事件处理程序仅在异常未被其他地方处理时才会触发。这意味着 `Page` 类定义的 `Error` 事件和 `Page` 指令定义的 `ErrorPage` 属性都具有更高的优先级（首先是事件，如果异常仍未处理，则是指令属性）。

我们仅在 `Default.aspx.cs` 代码隐藏文件中定义的 `Error` 处理程序方法中处理 `FormatException`，这意味着启用复选框生成的 `ArgumentNullException` 将向上冒泡到下一级别——即 `ErrorPage` 属性。我们希望异常能上升到全局应用程序类，因此在清单 21-20 中，您可以看到我们从 `Page` 指令中移除了 `ErrorPage` 属性。

***清单 21-20***. 从 `Default.aspx` 的 `Page` 指令中移除 `ErrorPage` 属性

```aspx-csharp
...
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="ErrorHandling.Default"%>
...
```

#### 实现应用程序级错误处理程序

为了演示这种处理错误的方法，我们向项目添加了一个全局应用程序类，并用它来为 `Error` 事件定义一个声明式处理程序，如清单 21-21 所示。

***清单 21-21***. `Global.asax.cs` 文件的内容

```csharp
using System;
using System.Diagnostics;

namespace ErrorHandling {

    public enum Failure {
        None,
        Database,
        FileSystem,
        Network
    }

    public class Global : System.Web.HttpApplication {

        protected void Application_Error(object sender, EventArgs e) {
            Failure failReason = CheckForRootCause();
            if (failReason != Failure.None) {
                Response.Redirect(string.Format
                    ("/ComponentError.aspx?errorSource={0}&errorType={1}",
                    "the " + failReason.ToString().ToLower(),
                    Context.Error.GetType()));
            }
            Debug.WriteLine(string.Format("Failure: {0}, Exception Type: {1}",
                failReason, Context.Error.GetType()));
        }

        private Failure CheckForRootCause() {
            // 获取最新健康检查的结果
            Array values = Enum.GetValues(typeof(Failure));
            return (Failure)values.GetValue(new Random().Next(values.Length));
        }
    }
}
```

我们定义了一个名为 `CheckForRootCause` 的方法，用于检查是否存在任何重大的基础设施问题。我们的示例应用程序中没有基础设施，因此我们改为从 `Failure` 枚举中随机选择一个值，并用它来模拟我们想要的行为。

![image](img/sq.jpg) **注意** 我们并不是建议您真的向用户指出数据库宕机或文件系统崩溃。相反，我们建议您生成一条错误消息，说明用户并非问题的直接原因，并且在问题解决之前他/她无能为力。我们显示详细信息是为了使示例更清晰。

当我们收到 `Error` 事件时，会调用 `CheckForRootCause` 方法。如果检测到严重问题（由非 `None` 的 `Failure` 值表示），我们会向用户写入一条比正常情况下更有意义的消息。这使我们能够避免一种非常常见的情况：用户反复被告知问题出在自己身上（例如输入了错误的密码、请求了已知的 URL 等），而实际上问题是由基础设施引起的。

![image](img/sq.jpg) **注意** 在我们自己的项目中使用此技术时，我们依赖于定期收集的健康检查数据。



该数据是通过对应用程序基础设施的数据库、文件系统及其他核心组件执行简单测试生成的。我们不建议您在每次收到`Error`事件时主动检查基础设施状态，因为这些检查可能非常耗时，且不宜过于频繁。使用健康检查数据的一个缺点是：在健康检查数据报告根本问题之前，初始错误与实际问题的关联性不强，但我们认为这是一种合理的权衡，大多数用户将获得更有用的数据。

要测试此示例，您需要启动应用程序、选中复选框并将表单提交至服务器——只有复选框会生成一个到达全局应用程序类的异常。由于模拟故障是随机选取的，您可能需要生成多个错误才能看到失败消息。如果选择了`None`值，则会应用错误的默认处理方式。您可以在图 21-9 中查看根本原因错误消息的示例。

![9781430242543_Fig21-09.jpg](img/9781430242543_Fig21-09.jpg)

图 21-9. 向用户提供问题根本原因的相关信息

### 无重定向的错误处理

实现自定义错误处理方法的最简单方式是将浏览器重定向到另一个 URL，这也是我们在大多数示例中采用的做法。如果我们不想使用重定向，则需要采用略有不同的方法。在清单 21-22 中，您可以看到我们在`Global.asax.cs`文件中为无重定向错误处理所做的修改。

**清单 21-22**. 在应用程序级别无重定向处理错误

```
...
protected void Application_Error(object sender, EventArgs e) {
    Failure failReason = CheckForRootCause();
    if (failReason != Failure.None) {
        Response.ClearHeaders();
        Response.ClearContent();
        Response.StatusCode = 200;
        Server.Execute(string.Format
            ("/ComponentError.aspx?errorSource={0}&errorType={1}",
            "the " + failReason.ToString().ToLower(),
            Context.Error.GetType()));
        Context.ClearError();
    }
}
...
```

我们使用了`HttpServerUtility.Execute`方法从`ComponentError.aspx` Web 窗体生成响应。正如我们在第 17 章中所述，`Execute`方法在不重定向请求的情况下生成响应（我们还提到此方法仅适用于 Web 窗体）。

无重定向生成错误页面会带来两个需要解决的问题。第一个问题是：当抛出异常时，我们不知道响应处于何种状态，这意味着我们可能只是将错误消息附加到部分完成的响应上。当我们执行重定向时，这不成问题，因为`HttpResponse.Redirect`方法会在发出 HTTP 重定向之前清理所有内容——而我们需要显式执行此步骤：

```
...
Response.ClearHeaders();
Response.ClearContent();
Response.StatusCode = 200;
...
```

我们利用`HttpResponse`对象的工具来移除已设置的任何内容和标头，并将响应状态码设置为`200`，表示请求成功。（如前所述，自定义错误是与用户而非客户端通信，因此失败的请求仍会生成`200`状态码。）

第二个问题是：我们需要向 ASP.NET Framework 告知我们已经处理了该错误，这通过调用`HttpContext.ClearError`方法实现：

```
...
Context.ClearError();
...
```

如果不调用此方法，错误仍将与请求关联，并且 ASP.NET Framework 的错误处理支持将被启用。对于我们的示例项目，这意味着`Web.config`文件中的自定义错误页面策略将被应用，从而覆盖由我们的`Error`事件处理程序方法准备的响应。

### 处理多个错误

在 C#中，使用异常来表示错误是处理问题的自然方式。如果您预见到问题，可以捕获异常并处理它，请求处理可以继续。如果您不处理异常（或者您抛出异常），则请求处理会被中断，错误处理过程将继续。

ASP.NET Framework 还支持另一种模型，其中请求可能遇到多个错误，所有这些错误都可以在不停止请求处理的情况下报告，从而向用户呈现更细致、更有用的信息。

![image](img/sq.jpg) **提示** 这是一项高级技术，您会发现单错误方法几乎适用于所有 ASP.NET Framework 应用程序。在此示例中，我们根据用户提供的数据报告多个错误，但通过模型绑定功能可以更优雅地解决此问题，我们将在第 3 部分中介绍。

此技术所依赖的功能由`HttpContext`类定义，如表 21-5 所述。

表 21-5. `HttpContext`类定义的错误处理成员

| 名称 | 描述 |
| --- | --- |
| `AddError(error)` | 为当前请求记录一个错误，以`Exception`表示。 |
| `AllErrors` | 返回一个`Exception`对象数组，每个对象代表一个错误。如果没有错误则返回`null`。 |
| `ClearError()` | 清除为当前请求记录的所有错误。 |
| `Error` | 返回一个`Exception`，表示记录的第一个错误，如果没有错误则返回`null`。 |

我们已在之前的示例中使用了`Error`属性和`ClearError`方法。我们最感兴趣的是`AddError`方法和`AllErrors`属性，它们为我们提供了多错误支持。

#### 报告错误

在清单 21-23 中，您可以看到我们如何修改`SumControl.ascx.cs`代码隐藏文件，以便在处理用户提交的表单数据时遇到问题时记录多个错误。

**清单 21-23**. 记录多个错误

```
using System;

namespace ErrorHandling {
    public partial class SumControl : System.Web.UI.UserControl {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {

                 int? first = GetIntValue("first");
                 int? second = GetIntValue("second");

                 if (first.HasValue && second.HasValue) {
                     result.InnerText = (first.Value + second.Value).ToString();
                     resultPlaceholder.Visible = true;
                 } else {
                     Context.AddError(new Exception("无法执行计算"));
                 }
            }
        }

        private int? GetIntValue(string name) {
            int value;
            if (Request[name] == null) {
                Context.AddError(new ArgumentNullException(name));
                return null;
            } else if (!int.TryParse(Request[name], out value)) {
                Context.AddError(new ArgumentOutOfRangeException(name));
                return null;
            }
            return value;
        }
    }
}
```

我们更加仔细地处理用户提供的值，并为遇到的每个问题调用`HttpContext.AddError`方法。如果用户提供了两个无法解析的值，我们最多会记录三个错误——每个值各一个错误，再加上一个因为无法执行计算而产生的错误。



**注意**  
我们在这个示例中更加关注用户提交的数据，但对于一个真实项目来说仍然不够。例如，用户完全可能向我们提供一个实数值（即带有小数位的数字）。

#### 显示错误

我们需要某种方式来显示各个错误，因此我们在项目中添加了一个名为 `MultipleErrors.aspx` 的新 Web 窗体。你可以在清单 21-24 中查看该文件的内容。

***清单 21-24***。`MultipleErrors.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="MultipleErrors.aspx.cs" Inherits="ErrorHandling.MultipleErrors" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <h1>抱歉</h1>
    <p>出现了问题。我们发现以下问题：</p>
    <p><ul>
        <asp:Repeater ItemType="System.String" SelectMethod="GetErrorMessages"
            runat="server">
            <ItemTemplate>
                <li><%# Item %></li>
            </ItemTemplate>
        </asp:Repeater>
    </ul></p>
    <p><a href="Default.aspx">请重试。</a></p>
</body>
</html>
```

这个 Web 窗体包含一个 `Repeater` 控件，我们用它来显示每个已报告错误的详细信息。这些详细信息来自一个名为 `GetErrorMessages` 的代码隐藏方法，你可以在清单 21-25 中看到其定义，该清单展示了 `MultipleErrors.aspx.cs` 代码隐藏文件的内容。

***清单 21-25***。`MultipleErrors.aspx.cs` 代码隐藏文件的内容

```
using System.Collections.Generic;
using System.Linq;

namespace ErrorHandling {
    public partial class MultipleErrors : System.Web.UI.Page {

        public IEnumerable<string> GetErrorMessages() {
            return Context.AllErrors.Select(e => e.Message);
        }
    }
}
```

我们使用 LINQ 从 `HttpContext.AllErrors` 属性返回的每个 `Exception` 对象中返回 `Message` 属性值的枚举。

#### 拦截错误

调用 `HttpContext.AddError` 方法来记录错误并不会触发 `Page` 或 `HttpApplication` 类中的 `Error` 事件。这意味着我们必须在全局应用程序类中处理 `EndRequest` 事件，并检查 `HttpContext.AllErrors` 属性的结果，以查看是否有要显示的错误。你可以在清单 21-26 中看到我们是如何实现这一点的。

***清单 21-26***。在 `Global.asax.cs` 文件中检查多个错误

```
using System;
using System.Diagnostics;

namespace ErrorHandling {

    enum Failure {
        None,
        Database,
        FileSystem,
        Network
    }

    public class Global : System.Web.HttpApplication {

        protected void Application_EndRequest(object sender, EventArgs e) {
            if (Context.AllErrors != null && Context.AllErrors.Length > 1) {
                Response.ClearHeaders();
                Response.ClearContent();
                Response.StatusCode = 200;
                Server.Execute("/MultipleErrors.aspx");
                Context.ClearError();
            }
        }

        protected void Application_Error(object sender, EventArgs e) {
            Failure failReason = CheckForRootCause();
            if (failReason != Failure.None) {

                Response.ClearHeaders();
                Response.ClearContent();
                Response.StatusCode = 200;

                Server.Execute(string.Format
                    ("/ComponentError.aspx?errorSource={0}&errorType={1}",
                    "the " + failReason.ToString().ToLower(),
                    Context.Error.GetType()));

                Context.ClearError();
            }
        }

        private Failure CheckForRootCause() {
            // 获取最新健康检查的结果
            Array values = Enum.GetValues(typeof(Failure));
            return (Failure)values.GetValue(new Random().Next(values.Length));
        }
    }
}
```

我们根据 `HttpContext.AllErrors` 属性返回的值，使用 `MultipleErrors.aspx` Web 窗体生成响应。我们检查是否有多于一个错误，因为未处理的异常也会被 `AllErrors` 属性返回。如果只有一个异常，我们不想中断异常处理的正常流程，尽管在真实项目中，你很可能希望对错误处理采取更统一的方法。

你可以通过启动应用程序，在表单元素的一个或两个中输入 `apple`，然后点击 `Submit` 按钮，来查看我们处理多个错误的方式，如图 Figure 21-10 所示。

![9781430242543_Fig21-10.jpg](img/9781430242543_Fig21-10.jpg)

图 21-10。显示多条错误消息

请注意，我们在生成错误页面后调用了 `HttpContext.ClearError` 方法。调用 `AddError` 方法不会触发 `Error` 事件，但会触发我们在本章前面 `Web.config` 文件中配置的内置 ASP.NET 错误处理支持。如果我们不调用 `ClearError`，那么多错误页面将被 `Web.config` 文件指定的任何内容所取代。

### 整合所有内容

为了结束本章，我们将整合一些错误管理功能，并创建一个处理单个和多个错误的统一自定义错误处理模块。这并没有增加任何新功能，但你可以轻松地将其添加到自己的项目中。

##### 移除现有的错误处理代码

在定义模块之前，我们需要从全局应用程序类中移除错误处理代码，以免在两个地方重复功能。在清单 21-27 中，你可以看到我们已经从声明性事件处理方法中移除了代码。

***清单 21-27***。从 `Global.asax.cs` 文件中移除事件处理代码

```
using System;
using System.Diagnostics;

namespace ErrorHandling {

    public class Global : System.Web.HttpApplication {

        protected void Application_EndRequest(object sender, EventArgs e) {
        }

        protected void Application_Error(object sender, EventArgs e) {
        }
    }
}
```

##### 定义模块

我们在示例项目中添加了一个名为 `ErrorModule.cs` 的新类文件，并用它来定义一个新模块，如清单 21-28 所示。

***清单 21-28***。`ErrorModule.cs` 文件的内容

```
using System.Web;

namespace ErrorHandling {
    public class ErrorModule : IHttpModule {

        public void Init(HttpApplication app) {
            app.Error += (src, args) => HandleRequest(app);
            app.EndRequest += (src, args) => HandleRequest(app);
        }

        private void HandleRequest(HttpApplication app) {
            if (app.Context.AllErrors != null) {
                app.Response.ClearHeaders();
                app.Response.ClearContent();
                app.Response.StatusCode = 200;
                app.Server.Execute("/MultipleErrors.aspx");
                app.Context.ClearError();
            }
        }

        public void Dispose() {
            // 无需释放任何资源
        }
    }
}
```

这个模块中没有新功能。我们处理 `Error` 和 `EndRequest` 事件，以确保能够处理请求的单个和多个错误，并使用 `HttpServerUtility`。



使用 `MultipleErrors.aspx` Web 表单的 `Execute` 方法来渲染错误信息。最后一步是将该模块添加到 `Web.config` 文件中，如清单 21-29 所示。

**清单 21-29**. 在 Web.config 文件中注册模块

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
        <compilation debug="true" targetFramework="4.5" />
        <httpRuntime targetFramework="4.5" />
        <customErrors mode="On" defaultRedirect="/DynamicFailure.aspx">
            <error statusCode="404" redirect="/NotFoundShared.aspx"/>
        </customErrors>
    </system.web>

    <system.webServer>
        <httpErrors errorMode="Custom" existingResponse="Replace">
            <remove statusCode="404"/>
            <error statusCode="404" responseMode="ExecuteURL" path="/NotFoundShared.aspx"/>
        </httpErrors>
        <modules>
            <add name="ErrorLog" type="ErrorHandling.ErrorModule"/>
        </modules>
    </system.webServer>
</configuration>
```

### 总结

在本章中，我们向您展示了在 ASP.NET Framework 应用程序中处理错误的不同方式。我们演示了如何启用自定义错误、如何处理特定的 HTTP 状态码，以及如何完全控制该过程。我们还展示了如何记录单个请求的多个错误，并在本章末尾展示了一个简单的模块，该模块整合了最重要的技术，并且可以轻松应用于项目中。在下一章中，我们将解释路径在 ASP.NET 中的作用，并向您展示如何管理和操作它们。

# 第 22 章

![image](img/frontdot.jpg)

## 管理路径

在本章中，我们将解释 ASP.NET Framework 如何使用*路径*来映射请求所针对的 URL 与用于生成响应的文件。有两种路径——虚拟路径和物理路径——我们将解释每种路径的作用以及它们之间的关联。我们还将向您展示一些管理路径的基本技术，以便您可以控制应用程序所支持的 URL。

### 准备示例项目

对于此项目，我们使用 ASP.NET `空 Web 应用程序` 模板创建了一个名为 `PathsAndURLs` 的新项目。我们添加了一个名为 `Default.aspx` 的新 Web 表单，其标记内容见清单 22-1。

**清单 22-1**. `Default.aspx` 文件的内容

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="PathsAndURLs.Default" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <p>这是 Default.aspx Web 表单</p>
</body>
</html>
```

这是一个基本的 Web 表单，显示一条指示其名称的消息。这样做将有助于您在本章中跟随示例，因为我们将会研究 URL 与其目标文件之间的关系。我们不需要对代码隐藏文件进行任何更改。

![image](img/sq.jpg) **注意** 在解决方案资源管理器中右键单击 `Default.aspx`，然后从弹出菜单中选择 `设为起始页`。如果您忘记执行此操作，您将看到与本章描述不同的结果。

### 创建模块

我们添加了一个名为 `SimpleModule.cs` 的 C# 类文件，并用它来创建 `IHttpModule` 接口的实现，如清单 22-2 所示。该模块通过调用 `ProcessRequest` 方法来处理 `BeginRequest` 事件，该方法接收一个 `HttpApplication` 对象。

**清单 22-2**. `SimpleModule.cs` 文件的内容

```csharp
using System.Diagnostics;
using System.Web;

namespace PathsAndURLs {
    public class SimpleModule : IHttpModule {

        public void Init(HttpApplication app) {
            app.BeginRequest += (src, args) => ProcessRequest(app);
        }

        private void ProcessRequest(HttpApplication app) {
            WriteMsg("请求的 URL: {0}", app.Request.RawUrl);
        }

        private void WriteMsg(string formatString, params object[] vals) {
            Debug.WriteLine(formatString, vals);
        }

        public void Dispose() {
            // 无需释放
        }
    }
}
```

我们模块的初始实现通过写入一条可在 Visual Studio `输出` 窗口中看到的消息来响应 `BeginRequest` 事件。此消息显示当前请求的 URL，我们从 `HttpRequest.RawUrl` 属性获取该 URL。我们必须先注册模块，然后它才会被使用，您可以在清单 22-3 中看到我们对 `Web.config` 文件所做的添加。

**清单 22-3**. 在 `Web.config` 文件中注册模块

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
        <compilation debug="true" targetFramework="4.5" />
        <httpRuntime targetFramework="4.5" />
    </system.web>

    <system.webServer>
        <modules>
            <add name="Simple" type="PathsAndURLs.SimpleModule"/>
        </modules>
    </system.webServer>
</configuration>
```

您只需启动应用程序即可进行测试。浏览器将请求 `/Default.aspx` URL，这将从 `Default.aspx` Web 表单生成响应，并在 Visual Studio 输出窗口中产生以下消息：

```
请求的 URL: /Default.aspx
```

如果您看到对根 URL (`/`) 的三个请求，则说明您忘记将 `Default.aspx` 设置为默认起始页。您看到的多个请求反映了 IIS 尝试查找要提供的*默认文档*，并结合了一个鲜为人知的 ASP.NET 功能，称为*无扩展名 URL 处理*，我们将在本章后面解释这两者。

### 创建附加内容

为了完成本章的准备工作，我们在解决方案资源管理器中右键单击 `PathsAndURLs`，然后从弹出菜单中选择 `添加` ![arrow](img/arrow.jpg) `新建文件夹`，向项目添加了一个名为 `Content` 的新文件夹。

我们添加了一个名为 `Colors.html` 的新 HTML 文件（使用 `HTML 页面` 项模板），并用它来定义一个简单的 HTML 片段，如清单 22-4 所示。

**清单 22-4**. `Colors.html` 文件的内容

```html
以下是一些颜色：
<ul>
    <li>绿色</li>
    <li>蓝色</li>
    <li>黄色</li>
</ul>
```

### 使用路径

*路径*是一个用于唯一指定资源的字符串。在 ASP.NET 中，我们需要处理两种路径——*物理路径*和*虚拟路径*。物理路径唯一标识文件系统中的文件。例如，在我们的开发系统上，我们在示例应用程序中创建的静态 HTML 文件的物理路径如下：

```
C:\PathsAndURLs\Content\Colors.html
```

虚拟路径唯一标识通过 Web 应用程序公开的文件，并且是 URL 中紧随服务器和端口之后的部分。如果通过如下 URL 请求 `Colors.html`：

```
http://localhost:52374/Content/Colors.html
```

虚拟路径将是：

```
/Content/Colors.html
```

在 Web Forms 应用程序中，物理路径和虚拟路径之间的映射非常重要，因为单个文件（例如具有 `ASPX`、`ASHX` 和 `ASCX` 扩展名的文件）被用来生成响应。当我们创建简单的 Web 表单或控件时，我们通常不关心请求的是哪个文件，因为内置的 Web Forms 处理程序会为我们处理从虚拟路径到物理路径的映射。

一旦我们开始添加功能以增强 ASP.NET 处理请求的方式，理解虚拟路径和物理路径之间的关系就变得至关重要。



### 处理器、模块、自定义错误页面、缓存依赖项与重定向

处理器、模块、自定义错误页面、缓存依赖项和重定向都需要深入了解给定 URL 所请求的文件——这意味着要在两种不同的路径类型之间进行映射。在接下来的章节中，我们将展示如何获取与给定请求相关的路径信息，以及有助于在它们之间进行映射的工具。

### 使用波形符 (~) 字符

你经常会看到使用波形符（`~`）表示的 ASP.NET 虚拟路径。这些路径创建的是相对于应用程序根目录的 URL，称为应用程序相对 URL。你可以创建 ASP.NET 应用程序，使其通过相同的根 URL 进行访问，因此像 `http://apress.com`、`http://apress.com/hr` 和 `http://apress.com/sales` 这样的 URL 都是不同的 Web 应用程序。`hr` 应用程序中的 Web 窗体可以使用像 `~/Default.aspx` 这样的 URL 来引用虚拟路径 `/hr/Default.aspx`，从而避免请求 `/Default.aspx`，后者将是完全不同应用程序的一部分。应用程序以这种方式部署，以便它们可以共享相同的主机名和端口，而 `~` 字符意味着应用程序不必硬编码关于其部署方式的信息。

实现这种部署需要高度的自律性，因为你必须记住在每次定义指向另一个 Web 窗体或重定向请求的虚拟路径时都使用 `~` 字符。因此，我们发现以这种方式部署应用程序通常会导致问题，因为总会有至少一个 URL 没有被正确指定，从而导致请求被发送到完全不同的应用程序。

我们的建议是隔离部署你的应用程序，这样你是否记得使用 `~` 字符就无关紧要了。对于基于云或托管的平台来说，这很容易做到，但如果你自己托管 IIS 服务器，则可能需要使用多个 HTTP 端口或多个服务器。

### 获取路径信息

`HttpRequest` 类定义了许多有用的方法和属性，我们可以用它们来获取与请求相关的路径信息，如表 22-1 所述。

| 名称 | 描述 |
| --- | --- |
| `ApplicationPath` | 获取应用程序的根虚拟路径，除非多个应用程序已部署到同一目录结构，否则该路径将为 `/`。（请参阅“使用波形符字符”边栏。） |
| `AppRelativeCurrentExecutionFilePath` | 使用波形符（`~`）表示法返回虚拟路径，我们在本章前面的“使用波形符字符”边栏中对此进行了描述。 |
| `CurrentExecutionFilePath` | 获取当前请求的虚拟路径。当使用 `HttpServerUtility` 类定义的 `Transfer` 或 `Execute` 方法时，此值会更新。（详情请参见第 13 章。） |
| `CurrentExecutionFilePathExtension` | 返回 `CurrentExecutionFilePath` 属性所返回文件的扩展名，包括前导句点。此属性最常用于支持多种处理器类型并需要确定创建哪种处理器的处理器工厂。（有关处理器工作原理的详细信息，请参见第 15 章。） |
| `FilePath` | 获取当前请求的虚拟路径，不包括路径信息。（见下文。）当调用 `Transfer` 或 `Execute` 方法时，此值不会更新。 |
| `MapPath(virtualPath)` | 返回指定虚拟路径的物理路径。 |
| `Path` | 获取当前请求的虚拟路径，包括路径信息。（见下文。）当调用 `Transfer` 或 `Execute` 方法时，此值不会更新。 |
| `PathInfo` | 返回当前请求的附加路径信息。 |
| `PhysicalApplicationPath` | 获取应用程序所在的根物理路径——在我们系统上的示例项目中，这将是 `C:\PathsAndURLs`。 |
| `PhysicalPath` | 获取当前请求所针对的文件的物理路径。此属性返回原始请求中文件的路径，并且在调用 `Transfer` 或 `Execute` 时不会更新。 |

`HttpRequest` 对象定义的路径相关属性可以根据两个特征进行分组——它们是否总是返回与请求关联的原始路径，以及如何处理附加路径信息。

#### 获取固定和动态路径信息

路径相关属性返回的大多数值都与最初接收到的请求相关，并且在调用 `HttpServerUtility` 类定义的 `Execute` 或 `Transfer` 方法时不会更新。（我们在第 13 章中解释了这些方法的工作原理。）

例外情况是 `CurrentExecutionFilePath`，当正常请求被覆盖时，该值会更新。这种静态和动态路径信息的组合在你定义需要了解原始请求内容的处理器时非常有用。作为一个简单的示例，我们在 `Content` 文件夹中添加了一个名为 `RequestReporter.aspx` 的 Web 窗体，如清单 22-5 所示。

***清单 22-5***。`/Content/RequestReporter.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="RequestReporter.aspx.cs"
    Inherits="PathsAndURLs.Content.RequestReporter" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
</head>
<body>
    <p>原始虚拟路径: <%: Request.FilePath %></p>
    <p>原始物理路径: <%: Request.PhysicalPath %></p>
    <p>当前虚拟路径: <%: Request.CurrentExecutionFilePath %></p>
    <p>当前虚拟路径: <%: Request.MapPath(Request.CurrentExecutionFilePath) %></p>
</body>
</html>
```

我们使用表中描述的属性来显示请求的原始虚拟路径和物理路径的详细信息，以及当前虚拟路径。没有属性可以获取当前物理路径，因此我们调用了 `MapPath` 方法，该方法将虚拟路径转换为物理路径。

![image](img/sq.jpg) **提示** `CurrentExecutionFilePath` 的名称不太恰当，因为它返回的是虚拟路径，而不是其名称所暗示的物理路径。

为了演示原始路径和当前路径可能不同的方式，我们更新了 `SimpleModule.cs` 类文件中的 `ProcessRequest` 方法，以便在请求的虚拟路径为 `/Test.aspx` 时调用 `HttpServerUtility.Transfer` 方法，如清单 22-6 所示。

***清单 22-6***。转移请求的控制权以演示路径变化

```
...
private void ProcessRequest(HttpApplication app) {
    if (app.Request.FilePath == "/Test.aspx") {
        app.Server.Transfer("/Content/RequestReporter.aspx");
    }
    WriteMsg("请求的 URL: {0}", app.Request.RawUrl);
}
...
```

你可以通过启动应用程序并请求 `/Test.aspx` URL 来查看路径之间的差异。`Test.aspx` Web 窗体并不存在，但该请求将被模块拦截并转移，从而产生如图 22-1 所示的输出。（根据你创建 Visual Studio 项目的位置，你可能会看到不同的物理路径。）

![9781430242543_Fig22-01.jpg](img/9781430242543_Fig22-01.jpg)

图 22-1。`HttpServerUtility` 的效果。



### 虚拟路径与物理路径上的转移方法

此示例说明了两个重要要点。第一，物理路径不必指向实际存在的文件——它们是通过查看请求的 URL 以及 ASP.NET 所了解的应用程序文件在磁盘上的存储位置来生成的。第二，获取路径信息时必须非常谨慎。你需要明确自己究竟想要的是被请求的路径，还是 ASP.NET 用于生成响应的路径。

![image](img/sq.jpg) **注意** 在构建应用程序时，很容易忽略这种差异——直到你做出某项更改，需要使用 `HttpServerUtility` 类定义的方法，却发现自己正面临意想不到的问题。警示信号包括：链接的 URL 指向错误的 Web 窗体，以及报错信息提示出现无限循环（因为你正在无休止地将控制权转移到同一个路径）。

### 处理附加路径信息

当 ASP.NET 解析 URL 时，它会依次检查每个段（每对 `/` 字符之间的文本），直到找到包含句点的段。它假定这就是被请求的文件。ASP.NET 从左到右进行处理。

对于像 `/Content/RequestReporter.aspx` 这样的 URL，其段分别是 `Content` 和 `RequestReporter.aspx`。文件名左侧的所有段组合起来称为*虚拟目录*，而包含句点的段则称为*文件名*。

URL 可以包含位于文件名*之后*的段，如下所示：

```
http://localhost:52374/Content/RequestReporter.aspx/One/Two/Three
```

这些附加段的连接称为*附加路径信息*，或*路径信息*。在此 URL 中，路径信息是 `/One/Two/Three`。你可以使用路径信息为 Web 窗体和其他处理程序提供数据值，也可以选择忽略它。你的选择将影响用于获取路径详细信息的 `HttpRequest` 属性。在表 22-2 中，我们列出了 `HttpRequest` 属性以及它们为上述 URL 返回的值。

表 22-2. HttpRequest 类的属性及其为示例 URL 返回的结果

| 属性 | 结果 |
| --- | --- |
| `ApplicationPath` | `/` |
| `AppRelativeCurrentExecutionFilePath` | `∼/Content/RequestReporter.aspx` |
| `CurrentExecutionFilePath` | `/Content/RequestReporter.aspx`（但使用 `Transfer` 或 `Execute` 时会改变） |
| `CurrentExecutionFilePathExtension` | `.aspx`（但使用 `Transfer` 或 `Execute` 时可能改变） |
| `FilePath` | `/Content/RequestReporter.aspx` |
| `Path` | `/Content/RequestReporter.aspx/One/Two/Three` |
| `PathInfo` | `/One/Two/Three` |
| `PhysicalApplicationPath` | `C:\PathsAndURLs\PathsAndURLs\` |
| `PhysicalPath` | `C:\PathsAndURLs\PathsAndURLs\Content\RequestReporter.aspx` |

![image](img/sq.jpg) **提示** 路径信息仅针对由 ASP.NET 处理的 URL 生成，这意味着请求的文件类型是 ASP.NET 所管理的，例如 `ASPX` 文件。如果你请求一个像 `http://localhost:52374/Content/Colors.html/One/Two/Three` 这样的 URL，那么虚拟路径是 `/Content/Colors.html/One/Two/Three`，并且没有路径信息。

从表格和前面的示例可以看出，根据你对 `HttpServerUtility` 类的使用情况以及 URL 是否包含附加路径信息，选择正确的属性来获取所需的路径信息非常重要。

### 操作路径

`System.Web.VirtualPathUtility` 类定义了一组可用于操作路径的静态方法，如表 22-3 所述。使用这些方法优于自行处理路径字符串，因为 URL 结构可能很复杂。

`VirtualPathUtility` 方法的设计已考虑到处理各种边界情况。

表 22-3. VirtualPathUtility 类定义的方法

| 名称 | 描述 |
| --- | --- |
| `AppendTrailingSlash(path)` | 返回指定的路径，如果末尾没有 `/` 字符，则添加一个。 |
| `Combine(base, path)` | 组合基础路径和相对路径，确保使用正确数量的 `/` 字符。 |
| `GetDirectory(virtualPath)` | 返回虚拟路径的目录部分。 |
| `GetExtension(virtualPath)` | 从指定路径返回文件扩展名，包括前导句点。 |
| `GetFileName(path)` | 从指定路径返回文件名。 |
| `IsAbsolute(virtualPath)` | 如果指定路径以 `/` 开头，则返回 `true`。 |
| `IsAppRelative(virtualPath)` | 如果指定路径以 `∼` 开头，则返回 `true`。 |
| `MakeRelative(from, to)` | 返回相对于第二个路径的第一个路径。 |
| `RemoveTrailingSlash(virtualPath)` | 返回指定的路径，如果末尾有斜杠则移除。 |
| `ToAbsolute(virtualPath)` | 将指定的相对路径转换为绝对路径。 |
| `ToAppRelative(virtualPath)` | 将指定的绝对路径转换为相对路径。 |

其中一些方法允许你更轻松地处理应用程序相对路径（以 `∼` 开头的路径）。我们倾向于不使用这些方法，但我们发现用于提取特定元素和组合路径的方法很有用。这些方法并不复杂，你可以轻松地在自己的代码中重现它们的功能。然而，这样做意义不大，因为它们执行的工作相当繁琐，并且需要大量仔细的解析。

### 管理虚拟路径

虚拟路径和物理路径之间存在默认映射。像 `/Content/RequestReporter.aspx` 这样的虚拟路径对应于 `/Content/RequestReporter.aspx` Web 窗体文件。这种映射的主要好处是简单——你可以查看一个 URL，并立即理解将如何使用该虚拟路径来生成响应。

但是，虚拟路径和物理路径之间的直接映射并不总是理想的。例如，你可能以需要移动或重命名文件的方式更新应用程序，这将导致任何被收藏的 URL 失效。你可能需要让你的 Web 窗体应用程序适应一个更广泛的 URL 方案，而该方案与默认的 Web 窗体方法不匹配。这在企业应用程序中很常见，在这些应用程序中，URL 的一致性被视为帮助用户直接导航到特定内容或功能的一种方式。

简而言之，有很多原因可能导致你需要更改应用程序响应的 URL，这意味着要打破虚拟路径和物理路径之间的直接链接。在接下来的章节中，我们将向你展示可用于管理虚拟路径的不同技术，这些技术允许你自定义应用程序向外界呈现的 URL 方案。

你将了解到，有很多方法可以实现相同的基本结果。这是因为我们描述的功能是随着时间的推移而添加的。最新的补充——对 *URL 路由*的支持——应该是你首先使用的。然而，我们包含了一些最有用的旧功能，因为你通常需要将其中一种与 URL 路由结合使用，以在应用程序中创建特定效果。（我们将在第 23 章和第 24 章深入描述路由。）

#### 选择虚拟路径功能

新项目的起点应该是 URL 路由，我们将在第 23 章和第 24 章中描述。URL 路由允许你为 Web 窗体应用程序定义一个 URL 方案，该方案与项目中 Web 窗体和处理程序文件的结构完全分离。但路由并不是解决所有问题的最佳工具，我们在本章中向你展示的其他技术仍然有用。



### 排版后的文本

`default document`（默认文档）功能是我们为所有自有项目配置的一项特性。这是一种简洁明了的方式，用于配置根路径（`/`）URL 的响应。自定义此功能可以让你为根 URL 设置自己的响应，同时减少 IIS 搜索的位置数量。

`extensionless URL`（无扩展名 URL）功能是我们使用最少的一项。我们将其纳入本章，是因为它提供了关于 ASP.NET 如何处理请求的有用信息。只有当我们需要实现非常复杂的 URL 管理规则，且这些规则超出了其他功能的能力范围时，我们才会实现一个处理程序来自定义此功能。最近的一个例子是，一个已使用 ASP.NET 重新实现的 Web 应用程序，需要保留对以完全非标准方式编码请求信息的 URL 的支持。（可以想象一下，类似于我们在第 18 章中描述的视图数据功能的自定义实现。）

我们发现，当需要支持一个简单且相对独立的旧 URL 方案时，`path rewriting`（路径重写）最为有用。这种情况通常发生在重构并重命名了一两个页面时，我们需要重写对旧文件的请求路径，使其指向新文件。

`Friendly URLs`（友好 URL）是一种处理省略了 `.aspx` 和 `.ashx` 文件扩展名（许多开发者不喜欢这些扩展名）的请求的好方法。我们将展示两种支持它们的方法——通过自定义代码和使用 Microsoft 库。

因此，虽然 URL 路由是管理路径最灵活、最新的功能，但也有一些可靠的替代方案，它们非常适合管理简单的 URL 方案，或者那些需要自定义编码（因为过于复杂而无法使用路由实现）的方案。

### 设置默认文档

在 Web Forms 应用程序中，约定是将初始 Web Form 命名为 `Default.aspx`。这并不是强制要求，但由于 IIS 的配置方式——当 URL 中未指定默认文件时，它会查找默认文件——这一约定仍然被遵循。

为了向你展示其工作原理，我们对 `SimpleModule.cs` 文件中定义的 `ProcessRequest` 方法做了一个小改动，使得 `FilePath` 属性的值会与 URL 一起写入 Visual Studio 输出窗口。你可以在清单 22-7 中看到这一改动。

**清单 22-7**。将 `FilePath` 添加到 `SimpleModule` 显示的消息中

```
...
private void ProcessRequest(HttpApplication app) {
    if (app.Request.FilePath == "/Test.aspx") {
        app.Server.Transfer("/Content/RequestReporter.aspx");
    }
    WriteMsg("URL requested: {0} {1}", app.Request.RawUrl, app.Request.FilePath);
}
...
```

要测试内置行为，请启动应用程序并请求根 URL（对我们来说是 `http://localhost:52374/`，但端口可能不同）。浏览器将显示 `Default.aspx` 文件的内容，但 `Output` 窗口将显示以下消息：

```
URL requested: / /
URL requested: / /
URL requested: / /default.aspx
```

最后一条消息反映了 IIS 尝试定位一个文件来处理请求。（我们将在下一节解释前两条消息。）IIS 能够找到 `Default.aspx` 文件来处理根 URL，因为我们遵循了命名约定。如果我们没有这样做，IIS Express 将会放弃并返回一个 `404` 错误给浏览器，指示找不到文件。

IIS 会查找以下默认文档：`Default.html`、`Default.asp`、`index.htm`、`index.html`、`iisstart.htm`，最后是 `default.aspx`。（我们不知道为什么 `default.aspx` 是小写，但这并不重要，因为 Web Forms 名称不区分大小写。）

![image](img/sq.jpg) **提示** 我们只看到对 `ASPX` 文件的请求，因为其他文件类型由 IIS 管理。

我们看到的另外两个请求将在本章下一节中解释。

我们可以在 `Web.config` 文件中覆盖这些默认文档。如果你希望使用不同的默认 Web Form，或者希望减少 IIS 在向 ASP.NET 请求 Web Form 之前查找的位置数量，那么这样做是值得的。在清单 22-8 中，你可以看到我们对 `Web.config` 文件所做的添加。

**清单 22-8**。在 `Web.config` 文件中覆盖 IIS 使用的默认文档

```
<?xml version="1.0"?>
<configuration>
  
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <modules>
      <add name="Simple" type="PathsAndURLs.SimpleModule"/>
    </modules>
    <defaultDocument enabled="true">
      <files>
        <clear/>
        <add value="Content/RequestReporter.aspx"/>
      </files>
    </defaultDocument>
  </system.webServer>
</configuration>
```

`defaultDocument` 元素被添加到配置文件的 `system.webServer` 部分。它定义了 `enabled` 属性，默认设置为 `true`（将其设置为 `false` 将阻止 IIS 尝试查找默认文档）。

`defaultDocument` 元素包含 `file` 元素，该元素表示 IIS 将搜索的默认文档集合。我们使用了 `clear` 元素来移除所有默认值，并使用 `add` 元素来定义我们的自定义策略。`defaultDocument/files/add` 元素定义了一个名为 `value` 的属性，用于指定 IIS 应查找的文件。我们使用 `add` 元素将 `Content` 文件夹中的 `RequestReporter.aspx` Web Form 设为唯一的默认文档。

![image](img/sq.jpg) **警告** 请注意，在指定默认文档时，`value` 属性中没有前导的 `/` 字符。添加前导 `/` 会导致显示错误消息。

要查看效果，请启动应用程序并请求 `http://localhost:<port>/`，其中 `<port>` 是 IIS Express 正在监听应用程序请求的端口。我们的新默认文档策略将被应用，你将看到由 `RequestReporter.aspx` Web Form 生成的结果。

### 处理无扩展名 URL 的请求

当你在上一节中请求根 URL 时，你在 Visual Studio `Output` 窗口中看到了三条消息：

```
URL requested: / /
URL requested: / /
URL requested: / /Content/RequestReporter.aspx
```

我们已经解释了最后一条消息是如何应用 IIS 默认文档策略的。这最初是对 `Default.aspx` 的请求，但我们通过自定义 IIS 默认文档策略更改了这一点。在 IIS 应用其默认文档策略之前，它会先给 ASP.NET 处理请求的机会——这就是我们看到第一个请求的原因。

ASP.NET *确实*有一个处理程序来处理这个请求，但默认情况下它不会做任何有用的事情。该处理程序是内部的 `TransferRequestHandler` 类，它负责处理*无扩展名 URL*，这允许 ASP.NET 处理不包含文件扩展名（如 `.aspx`）的虚拟路径的请求。

`TransferRequestHandler` 类对无扩展名 URL 的请求处理不多。它只是要求 IIS 创建并处理第二个请求，而不使用 `TransferRequestHandler` 作为处理程序——这就是我们看到第二个请求的原因。

要对无扩展名 URL 的请求做一些有用的事情，我们需要创建一个处理程序并用它替换 `TransferRequestHandler`。我们在示例项目中添加了一个名为 `ExtensionlessHandler.cs` 的新类文件，如清单 22-9 所示。

**清单 22-9**。`ExtensionlessHandler.cs` 文件的内容

```
using System.IO;
using System.
```


### Web

### 命名空间 `PathsAndURLs`

```csharp
public class ExtensionlessHandler : IHttpHandler {
    public void ProcessRequest(HttpContext context) {
        context.Response.Write("<p>Expressionless Handler</p>");
        string vpath = context.Request.Path;
        if (vpath == "/") {
            context.Server.Transfer("/Default.aspx");
        } else if (File.Exists(context.Request.MapPath(vpath + ".aspx"))) {
            context.Server.Transfer(vpath + ".aspx");
        } else {
            context.Response.StatusCode = 404;
            context.ApplicationInstance.CompleteRequest();
        }
    }

    public bool IsReusable {
        get { return false; }
    }
}
```

此处理程序将接收没有文件扩展名的 URL 请求，并使用 `HttpServerUtility.Transfer` 方法将请求传递给 Web Form。我们确定目标 Web Form 的方式很简单：如果请求的 URL 是 `/`，则目标为 `Default.aspx`；对于所有其他请求，我们只需在请求的 URL 后附加 `.aspx`，并检查应用程序中是否存在该名称的文件。如果存在，则将请求转移给它，否则返回 404 响应。

我们需要注册处理程序，以便它能接收请求。在 Listing 22-10 中，可以看到我们对 `Web.config` 文件所做的添加。

***Listing 22-10***. 在 `Web.config` 文件中注册处理程序

```xml
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <handlers>
      <add name="ExtensionLess" path="*." verb="*"
          type="PathsAndURLs.ExtensionlessHandler"/>
    </handlers>
    <modules>
      <add name="Simple" type="PathsAndURLs.SimpleModule"/>
    </modules>
    <defaultDocument enabled="true">
      <files>
        <clear/>
        <add value="Content/RequestReporter.aspx"/>
      </files>
    </defaultDocument>
  </system.webServer>
</configuration>
```

为了处理无扩展名的 URL，我们将 `path` 属性设置为 `*.`（星号后跟一个句点）。无扩展名 URL 处理在 ISS 默认文档应用之前执行，因此我们覆盖了之前的配置，并将 `/` URL 重新映射到 `Default.aspx`。作为额外的好处，我们可以请求任何 Web Form 而无需扩展名。例如，对虚拟路径 `/Content/RequestReporter` 的请求将生成来自 `/Content/RequestReporter.aspx` Web Form 的请求。

### 重写路径

在前面的示例中，我们使用了 `HttpServerUtility.Transfer` 方法，该方法适用于 Web Form，但与其他类型的文件（如泛型处理程序（`ASHX` 文件））配合不佳。我们可以使用在 Chapter 17 中演示的 `Page` 包装技术，但这是一个丑陋的 hack，我们并不喜欢它。

考虑到这一点，我们将向您展示的下一种技术可以更广泛地应用，但必须在模块中执行。它被称为*路径重写*，简单来说就是更改与请求关联的路径的过程。为了演示此技术，我们创建了一个名为 `PathModule.cs` 的类文件，其内容见 Listing 22-11。

***Listing 22-11***. `PathModule.cs` 文件的内容

```csharp
using System;
using System.IO;
using System.Web;

namespace PathsAndURLs {
    public class PathModule : IHttpModule {
        private static readonly string[] extensions = { ".aspx", ".ashx" };

        public void Init(HttpApplication app) {
            app.BeginRequest += (src, args) => HandleRequest(app);
        }

        private void HandleRequest(HttpApplication app) {
            if (app.Request.CurrentExecutionFilePathExtension == String.Empty) {
                string target = null;
                string vpath = app.Request.CurrentExecutionFilePath;

                if (vpath == "/") {
                    target = "/Default.aspx";
                } else {
                    foreach (string ext in extensions) {
                        if (File.Exists(app.Request.MapPath(vpath + ext))) {
                            target = vpath + ext;
                            break;
                        }
                    }
                }

                if (target != null) {
                    app.Context.RewritePath(target);
                }
            }
        }

        public void Dispose() {
            // do nothing
        }
    }
}
```

由于这是一个模块，我们需要在 `Web.config` 文件中注册它，如 Listing 22-12 所示。

***Listing 22-12***. 注册 `PathModule`

```xml
...
<modules>
    <add name="Simple" type="PathsAndURLs.SimpleModule"/>
    <add name="Rewriter" type="PathsAndURLs.PathModule"/>
</modules>
...
```

此模块处理 `BeginRequest` 事件，并查找没有文件扩展名的请求。我们的示例切换了根 URL 的处理方式，以便使用 `Default.aspx` Web Form 来处理请求——您可以通过启动应用程序并请求 `/` 来查看。

与之前的示例相比，主要改进是：如果请求的 URL 不是 `/`，我们会检查是否能找到具有 `ASPX` 或 `ASHX` 扩展名的文件。这使我们的应用程序能够支持*友好 URL*——即对没有文件扩展名的 Web Form 和处理程序的请求。（我们不知道这个名称的由来，但它似乎已经固定下来了。）这是无扩展名 URL 处理的一种变体，它仍然需要虚拟路径与应用程序中的文件匹配，但省略了 `.aspx` 或 `.ashx` 扩展名，许多开发人员认为这些扩展名不美观。

此模块的关键是 `RewritePath` 方法，它由 `HttpContext` 类定义。此方法允许我们更改路径，只要我们在 `MapRequestHandler` 生命周期事件之前进行更改即可——有关此事件的详细信息，请参阅 Chapter 13。

`RewritePath` 方法没有我们在使用 `HttpServerUtility` 类的方法时面临的限制，这意味着我们能够支持对泛型处理程序以及 Web Form 文件的请求。`HttpContext` 类定义了 `RewritePath` 方法的几个版本，我们在 Table 22-4 中进行了描述。

Table 22-4. `HttpContext.RewritePath` 方法的重载版本

| 方法 | 描述 |
| --- | --- |
| `RewritePath(path)` | 更改当前请求的路径。 |
| `RewritePath(path, rebase)` | 更改当前请求的路径，可选择执行客户端重定基。 |
| `RewritePath(path, info, query)` | 更改当前请求的路径，包括指定的路径信息和查询字符串。 |
| `RewritePath(path, info, query, rebase)` | 更改当前请求的路径，包括指定的路径信息和查询字符串，可选择执行客户端重定基。 |

![image](img/sq.jpg) **注意**：`Rewrite` 方法的两个版本接受一个名为 `rebase` 的 `bool` 参数，该参数会更改控件用于创建 URL 的路径——这一过程称为*客户端重定基*。我们在本书的 Part 3 中进一步解释这一点。

![image](img/sq.jpg) **提示**：Microsoft 提供了一个名为 URL 重写引擎的可下载包，它允许您在 `Web.config` 文件中表达重写规则，而不是在代码中。详情请参见 `http://support.microsoft.com/kb/976111`。



### 使用友好 URL 包

微软开发了一个 NuGet 包，利用 URL 路由功能来支持友好 URL。我们将在第 23 章和第 24 章中详细讨论 URL 路由，但你无需了解其依赖的机制即可使用友好 URL 包。微软的库增加了一些我们上一节中的模块所不具备的有用功能。

### 禁用之前的示例

在开始使用微软库之前，我们需要禁用本章前面添加到示例项目中的模块和处理程序。在清单 22-13 中，你可以看到我们如何注释掉了 `Web.config` 文件中的部分内容，以便之前的演示不会拦截请求。

**清单 22-13**。在 `Web.config` 文件中禁用处理程序和模块

```
<?xml version="1.0"?>
<configuration>
  
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <!--<handlers>
      <add name="ExtensionLess" path="*." verb="*"
        type="PathsAndURLs.ExtensionlessHandler"/>
    </handlers>
    <modules>
      <add name="Simple" type="PathsAndURLs.SimpleModule"/>
      <add name="Rewriter" type="PathsAndURLs.PathModule"/>
    </modules>-->
    <defaultDocument enabled="true">
      <files>
        <clear/>
        <add value="Content/RequestReporter.aspx"/>
      </files>
    </defaultDocument>
  </system.webServer>
</configuration>
```

我们保留了默认文档配置的启用状态，因为它不会干扰 ASP.NET 能够处理的请求。

### 安装和配置 NuGet 包

从 Visual Studio 的 `Project` 菜单中选择 `Manage NuGet Packages`。单击左侧面板中的 `Online` 类别，在窗口右上角的搜索框中输入 `friendly`，然后找到 `Microsoft.AspNet.FriendlyUrls` 包，如图 22-2 所示。单击 `Install` 按钮下载并安装该库包及其依赖项。

![9781430242543_Fig22-02.jpg](img/9781430242543_Fig22-02.jpg)

图 22-2。安装 NuGet 包

要设置 `FriendlyUrls` 库，我们需要向项目添加一个全局应用程序类，并使用 `Application_Start` 方法初始化路由配置，如清单 22-14 所示。这与我们在第 7 章中为 `SportsStore` 应用程序使用的技术类似，我们将在第 23 章中深入探讨。

**清单 22-14**。在 `Global.asax.cs` 文件中设置友好 URL

```
using System;
using System.Web.Routing;
using Microsoft.AspNet.FriendlyUrls;
 
namespace PathsAndURLs {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            RouteTable.Routes.EnableFriendlyUrls();
        }
    }
}
```

`System.Web.Routing` 命名空间包含支持 URL 路由功能的类，`FriendlyUrls` 库正是基于此构建的。我们导入 `Microsoft.AspNet.FriendlyUrls` 命名空间，以便在静态的 `RouteTable.Routes` 属性上调用 `EnableFriendlyUrls` 扩展方法。这将启用友好路由功能。

### 使用 FriendlyUrls 库的功能

`FriendlyUrls` 库的基本功能是支持省略文件扩展名的请求。与我们自定义的实现一样，这意味着对 `/Default` 的请求将被映射到 `/Default.aspx`，对 `/Content/RequestReporter` 的请求将被映射到 `/Content/RequestReporter.ashx`。此外，还有一些其他有用的功能，我们将在以下章节中介绍。

![image](img/sq.jpg) **提示** 你还可以使用 `FriendlyUrls` 库为移动设备定制内容，我们将在第 4 部分中对此进行说明。

#### 使用扩展方法

`FriendlyUrls` 库包含许多应用于 `HttpRequest` 对象的扩展方法，这些方法使得处理友好 URL 更加容易。我们在表 22-5 中描述了这些方法。

表 22-5. `HttpContext.RewritePath` 方法的重载版本

| 方法 | 描述 |
| --- | --- |
| `GetFriendlyUrlFileExtension()` | 返回请求所映射到的文件的扩展名，例如，对 `/Default` 的请求将产生 `.aspx` 的结果。 |
| `GetFriendlyUrlFileVirtualPath()` | 返回请求所映射到的虚拟路径，相对于应用程序根目录表示，例如，对 `/Default` 的请求将产生 `∼/Default.aspx` 的结果。 |
| `GetFriendlyUrlSegments()` | 返回一个包含请求路径信息段的 `IList<string>`。（详见下文。） |

友好 URL 的一个用途是通过附加路径信息在请求中包含额外信息，例如，对虚拟路径 `/Colors/Red/Blue` 的请求可以指向 `/Colors.aspx` Web 窗体。路径信息 `/Red/Blue` 可用于定制生成的响应。

`GetFriendlyUrlSegments` 扩展方法提供了对路径信息中包含的各个段的便捷访问。为了演示此功能，我们创建了一个名为 `Colors.aspx` 的新 Web 窗体，其内容见清单 22-15。

**清单 22-15**。`Colors.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Colors.aspx.cs" Inherits="PathsAndURLs.Colors" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    The colors are:
    <ol>
        <asp:Repeater ItemType="System.String" SelectMethod="GetColors" runat="server">
            <ItemTemplate>
                <li><%# Item %></li>
            </ItemTemplate>
        </asp:Repeater>
    </ol>
</body>
</html>
```

此 Web 窗体使用 `Repeater` 控件生成一系列 `li` 元素来填充 `ol` 元素。列表项的值来自 `GetColors` 方法，该方法定义在 `Colors.aspx.cs` 代码隐藏文件中，如清单 22-16 所示。

**清单 22-16**。`Colors.aspx.cs` 代码隐藏文件的内容

```
using System.Collections.Generic;
using Microsoft.AspNet.FriendlyUrls;

namespace PathsAndURLs {
    public partial class Colors : System.Web.UI.Page {

        public IEnumerable<string> GetColors() {
            return Request.GetFriendlyUrlSegments();
        }
    }
}
```

我们定义了 `GetColors` 方法，使其返回 `GetFriendlyUrlSegments` 扩展方法的结果。这将为虚拟路径中的每个路径信息段生成一个列表项。

![image](img/sq.jpg) **注意** 要使用扩展方法，你必须导入包含定义这些方法的类的命名空间，在本例中为 `Microsoft.AspNet.FriendlyUrls` 命名空间。有关扩展方法及其工作原理的详细信息，请参阅第 3 章。

要测试效果，请启动应用程序并请求 URL `/Colors/Red/Green/Blue`。该请求将指向 `Colors.aspx` Web 窗体，并创建 `Red`、`Green` 和 `Blue` 列表项，如图 22-3 所示。

![9781430242543_Fig22-03.jpg](img/9781430242543_Fig22-03.jpg)

图 22-3。



### 显示路径信息段

![image](img/sq.jpg) **注意** 将路径信息与无扩展名/友好 URL 结合使用时，如果路径信息与文件结构相似，可能会导致一些异常行为。例如，请求 `/Colors/Red/Green/Blue` 会被解释为对示例应用程序中 `/Colors/Colors.aspx` Web 表单的请求，路径信息为 `/Red/Green/Blue`。但是，如果我们向项目添加一个名为 `Colors` 的文件夹，并添加一个名为 `Red.aspx` 的 Web 表单，那么相同的请求可能会被以两种方式解释。这种情况在实际项目中很少出现，但一旦出现就很难排查，因为它只会在特定的 URL 段组合下引发问题。

### 模型绑定到路径信息段

ASP.NET 4.5 中最好的新特性之一是模型绑定，我们在本书的第 3 部分中对此进行了深入介绍。我们不打算深入探讨细节，但 `FriendlyUrls` 库包含对模型绑定功能的支持，我们想在此演示它，因为它与路径相关。

如果请求包含单个路径信息段，那么 `FriendlyUrls` 库将允许我们使用模型绑定来为代码隐藏方法设置参数值，该方法为控件提供数据。为了演示其工作原理，我们创建了一个名为 `Count.aspx` 的 Web 表单文件，其内容如清单 22-17 所示。

***清单 22-17***。Count.aspx Web 表单文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Count.aspx.cs" Inherits="PathsAndURLs.Count" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    The numbers are:
    <ul>
        <asp:Repeater ItemType="System.Int32" SelectMethod="GetNumbers" runat="server">
            <ItemTemplate>
                <li><%# Item %></li>
            </ItemTemplate>
        </asp:Repeater>
    </ul>
</body>
</html>
```

这与上一个 Web 表单类似，不同之处在于我们将显示从名为 `GetNumbers` 的代码隐藏方法获取的 `int` 值序列。您可以在清单 22-18 中看到我们如何定义此方法，该清单显示了 `Count.aspx.cs` 代码隐藏文件的内容。

***清单 22-18***。Count.aspx.cs 代码隐藏文件的内容

```
using System.Collections.Generic;
using Microsoft.AspNet.FriendlyUrls;
using Microsoft.AspNet.FriendlyUrls.ModelBinding;

namespace PathsAndURLs {
    public partial class Count : System.Web.UI.Page {

        public IEnumerable<int> GetNumbers([FriendlyUrlSegments(0)] int? max) {
            for (int i = 0; i < (max ?? 5); i++) {
                yield return i;
            }
        }
    }
}
```

您可以看到我们如何将 `FriendlyUrlSegments` 属性（定义在 `Microsoft.AspNet.FriendlyUrls.ModelBinding` 命名空间中）应用于 `GetNumbers` 方法的 `max` 参数。当 Web 表单中的 `Repeater` 控件调用 `GetNumbers` 方法时，`FriendlyUrls` 库将获取路径信息值，将其转换为参数类型，并将此值提供给 `max` 参数。您可以通过启动应用程序并导航到 URL `/Count/3` 来了解其工作原理。`Repeater` 将调用 `GetNumbers` 方法，这将导致 `FriendlyUrls` 库将路径信息 (`/3`) 转换为可为空的 `int`，该值会自动设置为 `max` 值。结果是我们生成了三个整数值，如图 22-4 所示。

![9781430242543_Fig22-04.jpg](img/9781430242543_Fig22-04.jpg)

图 22-4。数据绑定到路径信息值

这是一个不错的功能，但在应用之前，您需要注意几点。

首先，我们必须指定应从中创建值的段的索引，这就是为什么我们向该属性传递了参数 `zero`。

其次，应用该属性的参数必须是可为空的，这样如果没有路径信息，或者路径信息无法解析或转换为正确的类型，该值可以设置为 `null`。我们在示例中使用了可为空的 `int`（表示为 `int?`），并且 C# 为所有基本类型提供了可为空的版本。（正如我们在本书的第 3 部分中所解释的，当数据无法解析时，对可为空类型和 `null` 值的需求在所有数据绑定中都很常见。）

模型绑定到路径信息段并不是一个完美的解决方案，但对于简单的 URL 方案来说可能很有用。对于更全面和灵活的方法，请直接使用 URL 路由功能，如第 23 章和第 24 章所述。

### 综合应用

为了结束这个示例，我们将重新审视一些基本技术，并以与我们之前的示例不同的方式重新应用它们。我们想强调路径在 ASP.NET 框架中的使用程度，以及我们在本章中描述的属性和方法如何以各种不同的方式使用。

#### 写入文件

使用物理路径的最简单方法之一是从项目中读取文件并使用它们来创建内容。关键在于 `HttpRequest.MapPath` 方法，它允许我们将相对路径转换为完全限定的物理路径，我们可以将其与 `System.IO` 命名空间中的类一起使用。我们创建了一个名为 `FileInfo.aspx` 的新 Web 表单，您可以在清单 22-19 中看到它。

***清单 22-19***。FileInfo.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="FileInfo.aspx.cs" Inherits="PathsAndURLs.FileInfo" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <p>Content from file:</p>
    <%= GetFileContent() %>
</body>
</html>
```

我们将使用此 Web 表单来显示 `/Content/Colors.html` 文件的内容，该内容通过 `GetFileContent` 代码隐藏方法获取。我们知道 `Colors.html` 文件包含一个 HTML 片段，因此我们使用了非编码代码块。这将允许 HTML 片段不经修改地显示。清单 22-20 显示了 `FileInfo.aspx.cs` 代码隐藏文件的内容。

***清单 22-20***。FileInfo.aspx.cs 文件的内容

```
using System.IO;

namespace PathsAndURLs {
    public partial class FileInfo : System.Web.UI.Page {

        protected string GetFileContent() {
            string path = "/Content/Colors.html";
            string file = Request.MapPath(path);
            return File.ReadAllText(file);
        }
    }
}
```

我们从路径 `/Content/Colors.html` 开始，使用 `MapPath` 方法获取完整的物理路径，然后使用 `System.IO.File.ReadAllText` 方法获取文件内容并将其返回给代码块。这是一个简单的示例，我们可以通过使用 `HttpResponse.WriteFile` 方法获得相同的效果，但能够将虚拟路径转换为物理路径在 ASP.NET 中非常重要。这是一种您会经常使用的技术，尤其是在开始编写自定义模块和处理程序时，如第 14 章和第 15 章所述。

您可以通过启动应用程序并请求 `/FileInfo` URL（我们仍然安装了 `FriendlyUrls` 库，因此不需要使用文件扩展名）来查看结果。您可以在图 22-5 中看到结果。

![9781430242543_Fig22-05.jpg](img/9781430242543_Fig22-05.jpg)

图 22-5。FileInfo 的输出。



### aspx Web Form 重写路径

在介绍 `HttpContext.RewritePath` 方法时，我们用它来追加文件扩展名，以便支持无扩展名/友好 URL。实际上，我们可以通过路径重写实现一些非常复杂的操作，这也是为什么我们有时会用它来处理那些需要支持奇特或古怪 URL 方案的项目，或者那些根据请求特征（而非路径）而变化的项目。

为了说明这一点，我们将基于我们其中一位成员最近参与的一个真实项目来举例。该应用程序已使用 ASP.NET 重新实现，但旧 URL 被硬编码在其他应用程序中，需要保留下来。我们面临的一个问题是，对 URL `/accounts` 的请求需要根据名为 `function` 的表单数据值，发送到两个不同的 Web Form。当 `function` 值小于 100 时，我们需要将请求发送到 `Default.aspx`；对于其他值，则需要发送到 `/Content/RequestReporter.aspx`（当然，这些并非真实的 Web Form，但我们希望复用示例应用程序中已有的文件）。

为了演示这个问题，我们创建了一个名为 `Split.aspx` 的新 Web Form，如清单 22-21 所示。这个 Web Form 将模拟那些具有硬编码 URL 的旧客户端。

***清单 22-21***。`Split.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Split.aspx.cs" Inherits="PathsAndURLs.Split" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form action="/accounts" method="post">
        <div>
            Function: <input name="function" value="100" />
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

这个 Web Form 包含一个简单的表单，用于收集 `function` 值，并在点击 `Submit` 按钮时将其发布到服务器。我们已将表单配置为将数据发送到 `/accounts` 路径，该路径与项目中的任何文件都不对应。

你可以在清单 22-22 中看到我们如何处理这个请求，该清单展示了我们如何修改之前在本项目中创建的 `SimpleModule.cs` 类文件。

***清单 22-22***。在 `SimpleModule.cs` 文件中基于表单数据重写请求路径

```
using System.Diagnostics;
using System.Web;

namespace PathsAndURLs {
    public class SimpleModule : IHttpModule {

        public void Init(HttpApplication app) {
            app.BeginRequest += (src, args) => ProcessRequest(app);
        }

        private void ProcessRequest(HttpApplication app) {

            if (app.Request.Path == "/accounts") {
                int functionValue;
                if (int.TryParse(app.Request.Form["function"], out functionValue)) {
                    if (functionValue < 100) {
                        app.Context.RewritePath("/Default.aspx");
                    } else {
                        app.Context.RewritePath("/Content/RequestReporter.aspx");
                    }
                }
            }

            WriteMsg("URL requested: {0} {1}", app.Request.RawUrl, app.Request.FilePath);
        }

        private void WriteMsg(string formatString, params object[] vals) {
            Debug.WriteLine(formatString, vals);
        }

        public void Dispose() {
            // nothing to dispose
        }
    }
}
```

我们并非简单地向路径追加文件扩展名，而是使用 `RewritePath` 方法，根据随请求到达的表单数据，将请求定向到不同的 Web Form。你可以通过在 `Web.config` 文件中启用 `SimpleModule` 来查看其实际工作方式，如清单 22-23 所示。

```
清单 22-23.

在 Web.config 文件中启用 SimpleModule
<?xml version="1.0"?>

<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <!--<handlers>
      <add name="ExtensionLess" path="*."  verb="*"
          type="PathsAndURLs.ExtensionlessHandler"/>
    </handlers>-->
    <modules>
      <add name="Simple" type="PathsAndURLs.SimpleModule"/>
      <!--<add name="Rewriter" type="PathsAndURLs.PathModule"/>-->
    </modules>
    <defaultDocument enabled="true">
      <files>
        <clear/>
        <add value="Content/RequestReporter.aspx"/>
      </files>
    </defaultDocument>

  </system.webServer>
</configuration>
```

启动应用程序并请求 `/Split` URL。当你提交数据时，请求将指向 `/accounts` URL，并根据表单数据的值被定向到一个 Web Form。

### 本章小结

在本章中，我们解释了虚拟路径和物理路径的作用以及它们之间的关系。我们演示了 ASP.NET 提供的用于处理路径以及在不同路径类型之间进行转换的功能。我们还向你展示了一系列不同的技术，你可以使用这些技术来自定义应用程序响应的虚拟路径以及用于生成响应的物理路径。在第 23 章和第 24 章中，我们将向你介绍 URL 路由功能，它允许你以更灵活（但也更复杂）的方式自定义路径。

# 第 23 章

![image](img/frontdot.jpg)

# URL 路由

在本章中，我们将向你介绍 *URL 路由*功能，它允许应用程序支持与项目中的文件没有直接关系的虚拟路径。在第 22 章中，我们向你展示了一系列控制应用程序所支持的虚拟路径的技术。然而，只要你愿意接受路由系统带来的复杂性和测试需求，它就能提供更大的灵活性。

本章涵盖了大多数项目所需的所有技术。我们将向你展示如何定义、应用、扩展和约束路由，并在本章末尾构建一个简单的诊断工具，当你没有得到预期结果时，它可以为你提供帮助。在下一章中，我们将向你展示如何自定义路由系统，以控制其操作的各个方面。

### 准备示例项目

在本章中，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 项目模板创建了一个名为 `Routing` 的新项目。对于示例，我们需要几个可以通过 URL 访问的 Web Form。我们首先创建了一个名为 `Default.aspx` 的 Web Form，如清单 23-1 所示。

***清单 23-1***。`Default.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Routing.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <p>This is Default.aspx</p>
</body>
</html>
```

我们需要能够判断是哪个 Web Form 用于生成响应，因此标记中包含了文件名。下一步是创建一个名为 `Store` 的文件夹，并向其中添加一个名为 `Cart.aspx` 的 Web Form。该文件的内容如清单 23-2 所示。同样，标记中包含了文件名。

***清单 23-2***。`Store/Cart.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Cart.aspx.cs" Inherits="Routing.Store.Cart" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <p>This is /Store/Cart.
```



```html
<p>我们尚未对应用程序处理路径的方式进行任何更改，因此要访问这些 Web Forms，我们必须请求`/Default.aspx`和`/Store/Cart.aspx` URL。</p>

### 准备应用程序进行路由

正如我们在第 7 章中解释的，使用路由的惯例是创建一个`App_Start`文件夹，并在其中创建一个名为`RouteConfig.cs`的类文件，该类文件包含一个配置路由系统的方法。然后我们从全局应用程序类中调用此方法。

这只是一个惯例，但它有助于将设置路由配置的代码与应用程序的其余部分分开。这通常是一个好主意，因为路由配置代码可能会变得复杂。正如我们在前几章中提到的，我们希望尽可能保持全局应用程序类的简单性，以便我们可以将其用于调试，而无需冒触及实际应用程序代码的风险。

![image](img/sq.jpg) **提示** 此惯例源自最初开发 URL 路由功能的 MVC 框架。我们发现它很有用，但您可以在应用程序中的任何位置定义路由配置。

我们向项目添加了一个`App_Start`文件夹，并在其中创建了一个名为`RouteConfig.cs`的类文件。该类文件的内容如清单 23-3 所示。

***清单 23-3***。`App_Start/RouteConfig.cs`类文件的内容

```csharp
using System.Web.Routing;

//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
        }
    }
}
```

`RegisterRoutes`方法将包含为我们的应用程序配置路由的语句。该方法的参数是一个`RouteCollection`对象，该对象定义在`System.Web.Routing`命名空间中（所有路由类的所在地）。

我们通过向`RouteCollection`对象添加*路由*来定义我们希望应用程序支持的虚拟路径。当 ASP.NET 收到请求时，路由会由一个模块处理，该模块根据我们创建的配置重写路径（我们在第 22 章中解释了路径重写）。我们稍后将向`RegisterRoutes`方法添加一些创建路由的语句。

![image](img/sq.jpg) **注意** Visual Studio 创建的类文件会带有一个反映包含它们的文件夹层次结构的命名空间（本例中为`Routing.App_Start`）。我们更改此命名空间，以便类文件出现在应用程序的根目录中。这是我们在使用 MVC 框架时养成的习惯，它没有任何显著影响，但我们仍然这样做。

我们希望在应用程序接收任何请求之前配置路由，这意味着要依赖全局应用程序类的`Application_Start`方法。（我们在第 13 章中解释了此方法在应用程序生命周期中的作用。）我们向项目添加了一个全局应用程序类，并更新了`Global.asax.cs`类文件以调用`RegisterRoutes`方法，如清单 23-4 所示。

***清单 23-4***。`Global.asax.cs`代码隐藏文件的内容

```csharp
using System;
using System.Web.Routing;

namespace Routing {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            RouteConfig.RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

我们的`Application_Start`方法调用`RouteConfig.RegisterRoutes`，并传入`RouteTable.Routes`属性返回的值。`RouteTable`类通过静态的`Routes`属性提供对为应用程序创建的路由集的访问。

![image](img/sq.jpg) **提示** 我们不在`RouteConfig`类中直接操作`RouteTable.Routes`属性的原因是，我们可以通过创建一个`RouteCollection`对象并将其传递给`RegisterRoutes`方法，从而独立于应用程序的其余部分对路由配置进行单元测试。

### 路由的常见用途

在我们自己的项目中，使用路由有一些常见原因。使用路由的第一个原因是，将应用程序支持的 URL 与生成结果的 Web Forms 分离，可以使项目更易于维护。我们可以移动、重命名和更改 Web Forms，而不会破坏应用程序支持的 URL。

与此相关的是需要支持遗留的 URL 方案。对于使用 ASP.NET 重新实现的现有应用程序尤其如此。路由允许同一个应用程序支持多个 URL 方案，这使得重新实现 Web 应用程序变得更加容易，而无需修改那些通过硬编码 URL 使用其服务的应用程序。

最近，我们看到了对*可破解 URL* 的需求，这些 URL 的结构对用户来说是显而易见的，并且可以轻松修改以导航到应用程序内的不同数据或功能区域。（一旦我们介绍了一些高级路由功能，我们将在本章后面向您展示一些可破解 URL 的示例。）

使用路由的最后一个原因是隐藏应用程序是使用 Web Forms 构建的事实。我们参与过几个大型项目，在这些项目中，客户希望获得 Web Forms 的可靠性和功能性，并且拥有深厚的内部技能，但希望通过避免在 URL 中使用`.aspx`文件扩展名来向应用程序的使用者隐藏这一点。

### 使用固定路由

创建路由的最简单方法是定义一个将指向 Web Form 的新固定虚拟路径。我们使用`RouteCollection.MapPageRoute`方法来做到这一点，如清单 23-5 所示。

***清单 23-5***。在`App_Start/RouteConfig.cs`文件中创建基本路由

```csharp
using System.Web.Routing;

//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("cart1", "cart", "∼/Store/Cart.aspx");
            routes.MapPageRoute("cart2", "apps/shopping/finish", "∼/Store/Cart.aspx");
        }
    }
}
```

每次调用`MapPageRoute`都会定义一个新路由——每个路由都将一个新的虚拟路径映射到一个 Web Form。`MapPageRoute`有多个版本，我们在表 23-1 中进行了描述。此表中的一些术语与我们在本章后面描述的功能有关。

表 23-1。`MapPageRoute`方法的重载版本

| 方法 | 描述 |
| --- | --- |
| `MapPageRoute(name, path, target)` | 使用指定的名称、路径和目标创建一个路由。 |
| `MapPageRoute(name, path, target, checkAccess)` | 使用指定的名称、路径和目标创建一个路由。最后一个参数指定路由系统是否应检查用户是否有权访问作为请求目标的 Web Form。（更多细节请参见第 25 章。） |
| `MapPageRoute(name, path, target, checkAccess, defaults)` | 使用指定的名称、路径、目标和访问检查创建一个路由。最后一个参数指定未包含在 URL 中的可变段的默认值。（有关详细信息，请参阅“添加可变段”部分。） |
| `MapPageRoute(name, path, target, checkAccess, defaults, constraints)` | 使用指定的名称、路径、目标、访问检查和默认值创建一个路由。 |
```



### 排版后的文本

最后一个参数指定了限制 URL 变量段匹配的约束条件。（详情请参阅“应用路由约束”部分。） | | `MapPageRoute(name, path, target, checkAccess, defaults, constraints, tokens)` | 创建一个具有指定名称、路径、目标、访问检查、默认值和约束的路由。最后一个参数指定了路由处理程序使用的数据令牌。（详情请参阅第 24 章。） |

我们在清单中使用了 `MapPageRoute` 方法的最简版本，它接受三个参数。第一个参数是路由的名称。该名称的主要用途是选择一个路由来生成 URL，用于嵌入 Web Form 响应的链接中，我们将在本章后面的“生成传出 URL”部分对此进行描述。你分配给路由的名称在应用程序中必须是唯一的，并且当你稍后使用时，它应该是有意义且显而易见的。

第二个参数是你希望在应用程序中支持的新虚拟路径。指定此路径时，前面不能带有 `/` 字符，这意味着像这样的值：

```
apps/shopping/finish
```

将支持虚拟路径 `/apps/shopping/finish`，但像这样的值：

```
/apps/shopping/finish
```

在应用程序启动时会导致错误。除了这个限制之外，你可以指定任何能创建合法 URL 的虚拟路径。无需包含目标 Web Form 的名称、文件扩展名，甚至无需将 URL 结构设计为其段与项目的文件结构相匹配。例如，虚拟路径 `apps/shopping/finish` 的目标是 `/Store/Cart.aspx` Web Form，但它不包含 `store` 或 `cart` 作为段（当然，也没有迹象表明该请求将由 `ASPX` 文件处理）。这种灵活性是路由功能所提供的核心价值——它允许我们创建完全自定义的 URL 方案，这些方案与它们所针对的 Web Form 相分离。

`MapPageRoute` 方法基本版本的最后一个参数是你希望新虚拟路径指向的 Web Form。必须相对于应用程序根目录指定此参数，这意味着要使用 `∼` 符号。例如，你必须指定 `∼/Default.aspx`，而不是 `/Default.aspx`。（如果你忘记添加 `∼` 字符，应用程序启动时会看到错误消息。）

![image](img/sq.jpg) **警告** 内置的路由功能只能针对 Web Form，不能用于其他类型的处理程序，例如通用处理程序。在第 24 章中，我们将向你展示如何自定义路由系统以拓宽可路由的请求类型。

清单中的语句增加了对三个新虚拟路径的支持，这些路径被路由到我们的两个 Web Form，如表 23-2 所示。你可以通过启动应用程序并请求表中所示的路径来测试路由配置。

表 23-2。清单 23-5 中定义的路由所创建的虚拟路径

| 路径 | 目标 Web Form |
| --- | --- |
| `/`（根 URL） | `/Default.aspx` |
| `/cart` | `/Store/Cart.aspx` |
| `/apps/shopping/finish` | `/Store/Cart.aspx` |

这些路由只会匹配与我们精确定义的路径相匹配的 URL 请求，因此，它们被称为*固定路由*。例如，我们定义的一个路由的路径为 `apps/shopping/finish`，要使此路由匹配一个请求，URL 必须包含三个段，其中第一个段是 `apps`，第二个段是 `shopping`，第三个段是 `finish`。

我们想强调这一点，因为它对于理解某些高级功能的工作原理非常重要，因此我们在表 23-3 中列出了一些示例 URL，以及它们如何针对我们在清单 23-5 中创建的 `cart2` 路由进行评估的详细信息。

表 23-3。示例 URL 及其是否匹配清单 23-5 中的 `cart2` 路由

| URL | 是否匹配 |
| --- | --- |
| `/apps/shopping/finish` | 是——三个段，每个都匹配 |
| `/apps/shopping` | 否——段太少 |
| `/apps/shopping/finish/cart` | 否——段太多 |
| `/app/shopping/checkout` | 否——段数正确，但有一个不匹配 |

表中的内容可能看起来很明显，但正如你将了解到的，我们可以创建在匹配 URL 方面更加灵活的路由。我们将对我们定义的路由进行补充，并重新审视表中的内容，以明确每次更改带来的影响。

![image](img/sq.jpg) **提示** 我们定义的新虚拟路径与针对 Web Form 的常规路径一起得到支持。这意味着，例如，你可以通过请求 `/Store/Cart.aspx` 或 `/cart` 来访问 `Cart.aspx` Web Form。在第 24 章中，我们将向你展示如何禁用标准虚拟路径。

### 获取路由信息

获取有关路由系统如何处理请求并将其与 Web Form 匹配的信息通常很有用。当我们引入更复杂的路由功能时，这一点尤其重要，但即使对于基本的固定路由，我们也经常想知道哪个路由用于匹配请求。

我们通过 `Page` 类（它是 Web Form 代码隐藏类的基类）定义的 `RouteData` 属性来访问路由信息。`RouteData` 属性返回一个 `System.Web.Routing.RouteData` 对象，该对象提供有关路由系统如何处理请求的信息。我们在表 23-4 中描述了 `RouteData` 类定义的属性，并且随着我们向技能库中添加更高级的路由功能，我们将演示它们的工作原理。

表 23-4。`RouteData` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `DataTokens` | 返回与应用于当前请求的路由相关联的键/值对集合。（我们在第 24 章中解释它们的工作原理。） |
| `Route` | 返回一个 `RouteBase` 对象，可用于获取有关应用于当前请求的路由的信息。 |
| `RouteHandler` | 返回将请求与 `IHttpHandler` 匹配的 `IRouteHandler` 实现。（我们在第 24 章中向你展示如何创建和使用自定义的 `IRouteHandler` 实现。） |
| `Values` | 返回路由的一组参数值。（我们在本章后面的“创建可破解 URL”部分解释它们的工作原理。） |

对于我们的固定路由，我们感兴趣的是 `RouteData.Route` 属性，它返回一个 `RouteBase` 对象。`RouteBase` 类用于创建路由实现，这些实现通常由 `Route` 类（派生自 `RouteBase`）处理。

我们将更新其中一个 Web Form，使其报告与客户端请求匹配的路由。在清单 23-6 中，你可以看到我们在 `/Store/Cart.aspx` 文件中添加了一个代码块，该代码块调用一个名为 `GetURLFromRoute` 的代码隐藏方法。

**清单 23-6**。向 `/Store/Cart.aspx` 文件添加代码块

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Cart.aspx.cs" Inherits="Routing.Store.Cart" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.
```



```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <p>这是 /Store/Cart.aspx</p>
    <p>路由路径: <%: GetURLFromRoute() %></p>
</body>
</html>
```

你可以看到我们是如何在清单 23-7 中实现代码隐藏方法的，该清单展示了 `/Store/Cart.aspx.cs` 文件。

**清单 23-7**。在 `/Store/Cart.aspx.cs` 文件中实现代码隐藏方法

```csharp
using System.Web.Routing;

namespace Routing.Store {
    public partial class Cart : System.Web.UI.Page {

        protected string GetURLFromRoute() {
            Route myRoute = RouteData.Route as Route;
            if (myRoute != null) {
                return myRoute.Url;
            } else {
                return "未知的 RouteBase";
            }
        }
    }
}
```

你会注意到，我们使用 `as` 关键字将 `RouteData.Route` 属性返回的 `RouteBase` 对象转换为 `Route` 对象。我们必须小心避免像这样的显式强制转换：

```csharp
Route myRoute = (Route)RouteData.Route;
```

因为我们无法预先判断是否在处理 `RouteBase` 类的自定义子类。如果是，显式强制转换将导致异常。如果 `RouteData.Route` 属性没有返回 `Route` 对象，`as` 关键字会将 `null` 赋值给我们的变量，这使我们能够优雅地处理自定义实现对象。`Route` 类定义了我们在表 23-5 中描述的属性。这些属性中的大多数与 `RouteData` 类中的属性功能相似，尽管我们可以使用它们动态地重新配置路由（我们很少这样做，更倾向于使用 `RouteConfig` 类作为应用程序中配置路由的唯一位置）。

表 23-5。`Route` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Constraints` | 获取或设置用于限制路由将匹配的 URL 范围的约束。（详情请参阅应用路由约束部分。） |
| `DataTokens` | 获取或设置与路由关联的数据令牌。（请参阅第 24 章。） |
| `Defaults` | 获取或设置可变段的默认值。（详情请参阅定义默认值部分。） |
| `RouteExistingFiles` | 获取或设置路由系统是否应处理与现有文件匹配的请求。（详情请参阅第 24 章。） |
| `RouteHandler` | 获取或设置与路由关联的 `IRouteHandler` 实现。 |
| `Url` | 获取或设置路由使用的路径。 |

![image](img/sq.jpg) **提示** 我们知道本节中的类和属性名称令人困惑，但如果你在 Visual Studio 中跟随示例操作，看到代码编辑器提供的关于类型和属性的反馈，就会更容易理解。

从表中可以看出，如果我们处理的是 `Route` 对象，我们的 `GetURLFromRoute` 代码隐藏方法会返回 `Url` 属性的值。你可以通过启动应用程序并请求 `/cart` 和 `/apps/shopping/finish` URL 来查看此方法的结果，如图 23-1 所示。

![9781430242543_Fig23-01.jpg](img/9781430242543_Fig23-01.jpg)

图 23-1。显示用于匹配当前请求的路由路径

![image](img/sq.jpg) **提示** `Url` 属性返回用于定义路由的路径，而不是当前请求的 URL。你可以使用我们在第 22 章中描述的与路径相关的属性来获取已请求内容的详细信息。

### 添加可变段

固定路由很有用，但如果要支持大量针对同一 Web 窗体的相似 URL，我们就必须创建大量这样的路由。

你可以在清单 23-8 中看到我们的意思，我们在其中更新了 `/App_Start/RouteConfig.cs` 文件，定义了许多针对 `/Default.aspx` Web 窗体的固定路由。

**清单 23-8**。在 `/App_Start/RouteConfig.cs` 文件中为 `Default.aspx` Web 窗体创建相似路由

```csharp
using System.Web.Routing;

//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("cart1", "cart", "∼/Store/Cart.aspx");
            routes.MapPageRoute("cart2", "apps/shopping/finish", "∼/Store/Cart.aspx");

            routes.MapPageRoute("d1", "billing/default", "∼/Default.aspx");
            routes.MapPageRoute("d2", "accounts/default", "∼/Default.aspx");
            routes.MapPageRoute("d3", "payments/default", "∼/Default.aspx");
            routes.MapPageRoute("d4", "store/default", "∼/Store/Cart.aspx");
        }
    }
}
```

我们创建了四个新路由。前三个路由相似，都针对同一个 Web 窗体。在实际项目中，你最终可能会有几十个相似的路由，尤其是在你为一个已大幅整合到少量 Web 窗体中的遗留应用程序实现 URL 方案时。

维护几十个非常相似的路由是在自找麻烦，出现拼写错误导致应用程序部分功能失效只是时间问题。幸运的是，我们可以通过添加一个*可变段*来将所有相似的路由合并在一起，这使得单个路由能够匹配多个 URL。你可以在清单 23-9 中看到我们是如何应用可变段的。

**清单 23-9**。在 `/App_Start/RouteConfig.cs` 文件中应用可变段

```csharp
using System.Web.Routing;

//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("cart1", "cart", "∼/Store/Cart.aspx");
            routes.MapPageRoute("cart2", "apps/shopping/finish", "∼/Store/Cart.aspx");

            routes.MapPageRoute("dall", "{app}/default", "∼/Default.aspx");
            routes.MapPageRoute("d4", "store/default", "∼/Store/Cart.aspx");
        }
    }
}
```

可变段由大括号（`{` 和 `}` 字符）表示，其中包含一个变量名。此修改使我们能够将所有三个相似路由合并为一个。当路由系统遇到由 `{` 和 `}` 表示的段时，它将匹配该段的任何值，这意味着对 `/billing/default`、`/accounts/default` 和 `/payments/default` 的请求都将映射到 `Default.aspx` Web 窗体。

### 处理过度匹配的路由

我们的可变段使我们能够合并针对 `Default.aspx` Web 窗体的三个路由，但我们也创造了另一个问题。我们的可变段意味着该路由将匹配任何具有两个段且第二个段为 `default` 的 URL，如表 23-6 所总结。

表 23-6。示例 URL 及其是否匹配清单 23-9 中的 `Dall` 路由

| URL | 是否匹配 |
| --- | --- |
| `/billing/default` `/accounts/default` `/payments/default` | 是——URL 有两个段，且第二个段是 `default`。这些是我们想要匹配的 URL。 |
| `/apps/shopping` | 否——段数正确，但第二个段不是 `default`。 |
| `/apps/shopping/finish/cart` | 否——段数过多。 |
| `/store/default` | 是——这是一个两段 URL，且第二个段是 `default`。 |
```


这不是我们本意要匹配的 URL，它是一个过度匹配路由的示例。如表所示，我们创建了一个*过度匹配路由*，它匹配的 URL 范围比我们预期的更广。路由按照定义的顺序进行评估。这意味着，在检查固定路由之前，会先检查带有变量段的路由是否匹配 `/store/default`。路由系统不会寻找最佳匹配路由——它只寻找第一个匹配项。

有两种方法可以解决过度匹配路由的问题。第一种也是最简单的方法，就是按照路由的特定性进行排序，将最具体的路由定义在前面，如清单 23-10 所示。

**清单 23-10**。在 `/App_Start/RouteConfig.cs` 文件中根据特定性重新排序路由

```
using System.Web.Routing;
//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("cart1", "cart", "∼/Store/Cart.aspx");
            routes.MapPageRoute("cart2", "apps/shopping/finish", "∼/Store/Cart.aspx");
            routes.MapPageRoute("d4", "store/default", "∼/Store/Cart.aspx");
            routes.MapPageRoute("dall", "{app}/default", "∼/Default.aspx");
        }
    }
}
```

即使不是为了解决问题，这也是一种良好的实践。优先定义最具体的路由，是避免将请求路由到错误 Web 表单的最有效方法。

### 应用路由约束

我们可以使用的另一种方法是通过应用*约束*来限制路由匹配的 URL 范围。我们通过使用 `MapPageRoute` 类的另一个版本来实现这一点，该版本允许我们提供一个 `RouteValueDictionary` 对象，用于指定正则表达式来限制变量段匹配的值。在清单 23-11 中，你可以看到我们如何在 `/App_Start/RouteConfig.cs` 文件中应用约束。

**清单 23-11**。在 `/App_Start/RouteConfig.cs` 文件中应用约束

```
using System.Web.Routing;
//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("cart1", "cart", "∼/Store/Cart.aspx");
            routes.MapPageRoute("cart2", "apps/shopping/finish", "∼/Store/Cart.aspx");
            routes.MapPageRoute("d4", "store/default", "∼/Store/Cart.aspx");
            routes.MapPageRoute("dall", "{app}/default", "∼/Default.aspx",
                false, null,
                new RouteValueDictionary { { "app", "accounts|billing|payments" } });
        }
    }
}
```

配置约束的方式有些笨拙。我们使用初始化器创建一个新的 `RouteValueDictionary` 对象，定义一系列键值对，每个键值对就是一个约束。键是你在变量段的 `{` 和 `}` 字符之间定义的值，并确保值是一个能够匹配 URL 段的正则表达式。我们的示例包含一个约束（因为我们只有一个变量段），键是 `app`，我们的正则表达式将匹配 `accounts`、`billing` 或 `payments`——但不匹配其他任何内容。这是一个简单的正则表达式，匹配三个明确的值，但你可以使用任何标准表达式来限制匹配。

![image](img/sq.jpg) **提示** 暂时忽略 `MapPageRoute` 方法的其他参数。`bool` 值配置了一个访问检查，我们将在第 25 章中描述，稍后我们将展示如何使用那个值为 `null` 的参数。

### 创建可破解 URL

通过使用变量段，我们可以创建*可破解 URL*，其中 URL 的结构表明了其用途，用户可以通过编辑 URL 轻松地在应用程序中导航。为了演示其工作原理，我们创建了一个名为 `Calc.aspx` 的 Web 表单，如清单 23-12 所示，它将提供一个简单的计算器。

**清单 23-12**。`Calc.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Calc.aspx.cs" Inherits="Routing.Calc" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        span {margin-right: 5px;}
        button[type=submit] { margin-top: 5px;}
        input { width: 40px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <input id="first" name="first" runat="server"/>
        <select id="operation" name="operation" runat="server">
            <option>plus</option><option>minus</option>
        </select>
        <input id="second" name="second" runat="server"/>
        <asp:PlaceHolder ID="resultPh" runat="server" Visible="false">
            = <span id="result" runat="server"></span>
        </asp:PlaceHolder>
        <div>
            <button type="submit">Submit</button>
        </div>
    </form>
</body>
</html>
```

这个 Web 表单包含 `input` 和 `select` 元素，允许用户输入两个数字并选择要对它们执行的操作——要么将两个数字相加，要么从一个数字中减去另一个数字。还有一个包含结果的 `span` 元素，该元素最初通过 `PlaceHolder` 控件隐藏。（我们在本书的第 3 部分中描述了此控件，但只有当 `Visible` 属性为 `true` 时，它包含的元素才会包含在结果中。将 `Visible` 属性设置为 `false` 允许我们在有结果显示之前隐藏元素。）你可以在图 23-2 中看到 Web 表单生成的 HTML。

![9781430242543_Fig23-02.jpg](img/9781430242543_Fig23-02.jpg)

图 23-2。`Calc.aspx` Web 表单生成的 HTML

我们在代码隐藏文件中实现了计算功能，如清单 23-13 所示。

**清单 23-13**。`Calc.aspx.cs` 代码隐藏文件的内容

```
using System;

namespace Routing {
    public partial class Calc : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            int firstNumber = 0, secondNumber = 0;
            string firstString, secondString, operationString;

            firstString = Request["first"];
            secondString = Request["second"];
            operationString = Request["operation"];

            if (firstString != null && secondString != null && operationString != null) {
                first.Value = firstString;
                second.Value = secondString;
                operation.Value = operationString;
                firstNumber = int.Parse(firstString);
                secondNumber = int.Parse(secondString);
                result.InnerText = (operationString == "plus" ?
                    firstNumber + secondNumber :
                    firstNumber - secondNumber).ToString();
                resultPh.Visible = true;
            }
        }
    }
}
```

这段代码的工作方式与我们之前展示的示例略有不同，因为我们希望让用户以不同的方式访问计算器。（代码有点笨拙，因为我们知道接下来会发生什么，并且已经编写了这部分示例来适应它。）



访问计算器功能的第一种方式是你可能期望的——通过在`input`元素中输入数字，选择`select`值，然后点击`Submit`将表单数据提交到服务器。我们的 Web 表单支持这种工作方式，这也是我们在图中展示的内容。但我们还希望用户能够通过编辑浏览器显示的 URL 来执行计算。这意味着我们需要处理 GET 请求，并在查询字符串以及表单中查找数据值，这是我们在第 13 章中介绍的技术。

结果是，你可以直接在浏览器地址栏中编辑 URL 来请求计算。例如，以下是一个从 15 中减去 3 的 URL：

```
http://localhost:15390/Calc.aspx?first=15&operation=minus&second=3
```

允许用户发出这样的 GET 请求意味着他们可以编写脚本来自动化与应用程序交互的方式。（我们将在第 4 部分中进一步介绍如何使用 Web API 功能创建返回更易于解析的数据的服务。）

这就是可破解 URL 的本质。通过查看 URL，很容易弄清楚需要更改什么才能从 15 中减去 10。并且，从那里开始，只需稍加思考就能明白如何将数字相加。

![image](img/sq.jpg) **注意** 你可能不喜欢用户随意修改你的 URL 的想法，但他们无论如何都会这样做。最好的做法是尽可能简化这一过程，并编写应用程序以预期各种奇怪的输入，因为他们会摸索出工作原理。

但 URL 格式很糟糕。用户不喜欢查询字符串，他们必须了解 URL 的结构才能知道如何处理值。这就是路由再次发挥作用的地方。在清单 23-14 中，你可以看到我们在`/App_Start/RouteConfig.cs`文件中定义了一个新路由。

***清单 23-14***。在`/App_Start/RouteConfig.cs`文件中定义新路由

```
using System.Web.Routing;

//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("cart1", "cart", "∼/Store/Cart.aspx");
            routes.MapPageRoute("cart2", "apps/shopping/finish", "∼/Store/Cart.aspx");
            routes.MapPageRoute("d4", "store/default", "∼/Store/Cart.aspx");
            routes.MapPageRoute("dall", "{app}/default", "∼/Default.aspx",
                false, null,
                new RouteValueDictionary { { "app", "accounts|billing|payments" } });
            RouteValueDictionary constraints = new RouteValueDictionary {
                {"first", "[0-9]*"},{ "second", "[0-9]*"}, { "operation", "plus|minus"}
            };
            routes.MapPageRoute("calc", "calc/{first}/{operation}/{second}",
                "∼/Calc.aspx", false, null, constraints);
        }
    }
} }
```

我们的路由定义了一个包含三个可变段的路径——`first`、`operation`和`second`。我们为每个段定义了约束，使得`first`和`second`段仅匹配整数值，而`operation`段仅匹配`plus`或`minus`。我们在表 23-7 中总结了路径和约束对路由将匹配的 URL 的影响。

![image](img/sq.jpg) **提示** 路由约束不能替代验证用户输入。我们在本书的第 3 部分中介绍了 ASP.NET 对输入验证的支持。

表 23-7。示例 URL 及其是否匹配清单 23-14 中的`calc`路由

| URL | 匹配结果 |
| --- | --- |
| `/calc/10/plus/20` `/calc/20/minus/10` | 是——有四个段，且最后三个满足约束。 |
| `/calc/10/plus` | 否——段数太少。 |
| `/calc/10/plus/10/10` | 否——段数太多。 |
| `/calc/plus/10/10` | 否——段数正确，但可变段的顺序很重要，且不满足约束。 |

最后一步是获取用于匹配可变段的值，并在计算中使用它们，就像我们之前对查询字符串值所做的那样。你可以在清单 23-15 中看到这一点，该清单展示了我们对`Calc.aspx.cs`文件所做的更改。

***清单 23-15***。在`Calc.aspx.cs`代码隐藏文件中获取可变段的值

```
using System;

namespace Routing {
    public partial class Calc : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            int firstNumber = 0, secondNumber = 0;
            string firstString, secondString, operationString;

            if (RouteData.Values.Count > 0) {
                firstString = RouteData.Values["first"].ToString();
                secondString = RouteData.Values["second"].ToString();
                operationString = RouteData.Values["operation"].ToString();
            } else {
                firstString = Request["first"];
                secondString = Request["second"];
                operationString = Request["operation"];
            }

            if (firstString != null && secondString != null && operationString != null) {
                first.Value = firstString;
                second.Value = secondString;
                operation.Value = operationString;
                firstNumber = int.Parse(firstString);
                secondNumber = int.Parse(secondString);
                result.InnerText = (operationString == "plus" ?
                    firstNumber + secondNumber :
                    firstNumber - secondNumber).ToString();
                resultPh.Visible = true;
            }
        }
    }
}
```

我们通过`RouteData.Values`属性返回的集合获取匹配可变段的值。这些值通过我们在段中`{`和`}`字符之间指定的名称进行索引——这与我们在定义约束时使用的名称相同。

我们检查是否有可用的路由值，如果有，则使用它们获取用户在 URL 中指定的值——然后像之前一样执行计算。

![image](img/sq.jpg) **提示** 值从`RouteData.Values`集合中以`object`类型返回，这意味着我们必须调用`ToString`方法将它们视为字符串值。

结果是一种既“可破解”又易于使用的 URL 形式。你可以通过启动应用程序并请求如下 URL 来理解我们的意思：

```
http://localhost:15390/calc/10/plus/20
```

这是一种更清晰的结构，并且消除了查询字符串方法的困难。我们建议你花点时间尝试这些 URL——这确实是一种很好的工作方式，并且使脚本请求变得极其简单。

#### 定义默认值

我们可以为可变段提供默认值，当它们未作为 URL 的一部分提供时使用。这可以使可破解 URL 更短且更易于使用，因为用户无需提供段的值，除非他们想偏离默认行为。我们在清单 23-16 中向`/App_Start/RouteConfig.cs`文件添加了一个新路由，以说明我们的意思。

***清单 23-16***。向`/App_Start/RouteConfig.cs`文件添加带有可选段和默认值的路由

```
using System.Web.Routing;

//namespace Routing.
```



### App_Start

### RouteConfig

```csharp
namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("cart1", "cart", "∼/Store/Cart.aspx");
            routes.MapPageRoute("cart2", "apps/shopping/finish", "∼/Store/Cart.aspx");
            routes.MapPageRoute("d4", "store/default", "∼/Store/Cart.aspx");
            routes.MapPageRoute("dall", "{app}/default", "∼/Default.aspx",
                false, null,
                new RouteValueDictionary { { "app", "accounts|billing|payments" } });
            RouteValueDictionary constraints = new RouteValueDictionary {
                {"first", "[0-9]*"},{ "second", "[0-9]*"}, { "operation", "plus|minus"}
            };
            routes.MapPageRoute("calc", "calc/{first}/{operation}/{second}",
                "∼/Calc.aspx", false, null, constraints);
            routes.MapPageRoute("calc2", "calc/{first}/{second}/{operation}",
                "∼/Calc.aspx", false,
                new RouteValueDictionary {{ "operation", "plus"}},
                constraints);
        }
    }
}
```

对于我们的新路由，我们改变了 URL 的结构，使得要操作的两个数字在操作类型之前指定，并且我们使用了 `MapPageRoute` 方法的第四个参数来提供一个包含 `operation` 段默认值的 `RouteValueDictionary` 对象。这意味着用户可以请求如下路径：

```
/calc/20/10
```

即使最后一个段被省略，新路由也会匹配该请求——将使用默认值。我们在表 23-8 中总结了路由匹配的方式。

表 23-8. 示例 URL 及其是否匹配清单 23-16 中的 `calc2` 路由

| URL | 是否匹配 |
| --- | --- |
| `/calc/20/10` | 是——第一个段是 `calc`，两个变量段符合其约束。最后一个段的值将从默认值中获取。这相当于请求 `/calc/20/10/plus`。 |
| `/calc/20/10/minus` | 是——所有四个段都已提供并符合其约束。 |
| `/calc/10/plus` | 否——第三个段不符合其约束（这相当于请求 `/calc/10/plus/plus`）。 |
| `/calc/10/plus/10/10` | 否——段数过多。 |
| `/calc/10` | 否——段数过少。 |

这种方法允许我们设置默认行为，即当未指定 `operation` 段时，数字将被相加。用户可以通过提供 URL 的第三个段来覆盖默认值。总体效果是使我们的应用程序支持的 URL 更加简洁且易于使用。

你可以为路由中的部分或全部变量段提供默认值，但这些默认值会从右向左应用于缺失的段。为了演示其工作原理，我们为 `second` 变量定义了一个默认值，如清单 23-17 所示。

**清单 23-17**. 在 `/App_Start/RouteConfig.cs` 文件中定义额外的默认值

```csharp
...
routes.MapPageRoute("calc2", "calc/{first}/{second}/{operation}",
    "∼/Calc.aspx", false,
    new RouteValueDictionary {
        { "operation", "plus" },{ "second", "30"}}, constraints);
...
```

这一添加意味着请求 `/calc/10` 等同于 `/calc/10/30/plus`。我们不能做的是请求 `/calc/10/plus`。该路由不会匹配，因为 `second` 变量段的值不符合我们提供的约束。这意味着在定义路由时，你需要仔细考虑默认值和约束之间的交互方式。

### 创建可变长度段

到目前为止，我们所有的示例路由都匹配具有特定段数的 URL。

通过使用*可变长度段*，我们可以创建更大的灵活性，这允许我们匹配任意长度的 URL。在清单 23-18 中，你可以看到我们如何在 `/App_Start/RouteConfig.cs` 文件中定义这样一个路由。

**清单 23-18**. 定义具有可变长度段的路由

```csharp
using System.Web.Routing;

//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {
           // ...为简洁起见，省略了其他路由...
            routes.MapPageRoute("calc3", "calc/{operation}/{*numbers}", "∼/Calc.aspx");
        }
    }
}
```

我们通过在段名称前加上星号（`*` 字符）来表示可变长度段。这允许我们的新路由匹配任何具有两个或更多段且第一个段为 `calc` 的 URL。任何额外的段都将作为一个整体块分配给 `numbers` 变量。在清单 23-19 中，你可以看到我们如何修改 `Calc.aspx.cs` 代码隐藏文件中的代码来解析可变长度段的值。

**清单 23-19**. 在 `Calc.aspx.cs` 文件中处理可变长度段

```csharp
using System;

namespace Routing {
    public partial class Calc : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            int firstNumber = 0, secondNumber = 0;
            string firstString, secondString, operationString;

            if (RouteData.Values.Count > 0) {
                if (RouteData.Values.ContainsKey("numbers")) {
                    string[] elems = RouteData.Values["numbers"].ToString().Split('/');
                    firstString = elems[0];
                    secondString = elems[1];
                } else {
                    firstString = RouteData.Values["first"].ToString();
                    secondString = RouteData.Values["second"].ToString();
                }
                operationString = RouteData.Values["operation"].ToString();
            } else {
                firstString = Request["first"];
                secondString = Request["second"];
                operationString = Request["operation"];
            }

            if (firstString != null && secondString != null && operationString != null) {
                first.Value = firstString;
                second.Value = secondString;
                operation.Value = operationString;
                firstNumber = int.Parse(firstString);
                secondNumber = int.Parse(secondString);
                result.InnerText = (operationString == "plus" ?
                    firstNumber + secondNumber :
                    firstNumber - secondNumber).ToString();
                resultPh.Visible = true;
            }
        }
    }
}
```

如果我们请求如下 URL：

```
http://localhost:15390/calc/plus/10/30
```

那么 `numbers` 变量段的值将为 `10/30`。我们将此值转换为字符串，并使用 `Split` 方法分解出已匹配的各个 URL 段，并将它们用作计算的输入。

![image](img/sq.jpg)

**提示** 在此示例中，我们省略了任何形式的输入验证。可变长度段将匹配任意数量的 URL 段——这包括零个段。在实际项目中，你需要注意可能的 `null` 值（未匹配到任何段）和意外值（因为你无法对可变长度段应用约束）。

### 模型绑定到路由段值

路由系统已集成到模型绑定系统中，这使我们能够轻松地将数据值集成到代码中。我们在本书的第 3 部分中描述了模型绑定系统，但既然我们在讨论路由，我们想在此提供一个简单的演示。

在清单 23-20 中...



在`xhtml#list20`中，你可以看到我们添加到示例项目中的一个名为`Loop.aspx`的新 Web 表单文件的内容。这个 Web 表单使用`Repeater`控件生成一组`li`元素。

***列表 23-20***. `Loop.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Loop.aspx.cs" Inherits="Routing.Loop" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <p>This is the Loop.aspx Web Form</p>
    <ul>
        <asp:Repeater ID="Repeater1" ItemType="System.Int32"
                SelectMethod="GetValues" runat="server">
            <ItemTemplate>
                <li><%# Item %></li>
            </ItemTemplate>
        </asp:Repeater>
    </ul>
</body>
</html>
```

我们从名为`GetValues`的代码隐藏方法中获取一个`int`值序列。你可以在列表 23-21 中看到我们如何定义这个方法，该列表显示了`Loop.aspx.cs`代码隐藏文件的内容。

***列表 23-21***. `Loop.aspx.cs`代码隐藏文件的内容

```
using System.Collections.Generic;
using System.Web.ModelBinding;

namespace Routing {
    public partial class Loop : System.Web.UI.Page {

        public IEnumerable<int> GetValues([RouteData("count")]int? count) {
            for (int i = 0; i < (count ?? 3); i++) {
                yield return i;
            }
        }
    }
}
```

`GetValues`方法接受一个参数，该参数指定了在`for`循环中用于生成可枚举集合值的限制。我们想让你注意的部分是我们应用于方法参数的`RouteData`属性。该属性定义在`System.Web.ModelBinding`命名空间中，当`Repeater`控件调用`GetValues`方法时，该属性将提供从路由的变量段中获取的参数值。在示例中，我们指定该值应从`count`段中获取。

为了完成这个示例，我们需要定义一个路由，该路由以`Loop.aspx` Web 表单为目标，并包含一个`count`段。在列表 23-22 中，你可以看到我们添加到`/App_Start/RouteConfig.cs`文件中的路由。

***列表 23-22***. 向`/App_Start/RouteConfig.cs`文件添加路由

```
using System.Web.Routing;

//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("cart1", "cart", "∼/Store/Cart.aspx");
            routes.MapPageRoute("cart2", "apps/shopping/finish", "∼/Store/Cart.aspx");

            // ...other routes omitted for brevity...

            routes.MapPageRoute("loop", "{count}", "∼/Loop.aspx", false,
                new RouteValueDictionary { { "count", "3" } },
                new RouteValueDictionary { { "count", "[0-9]*" } });
        }
    }
}
```

我们创建了一个新的路由，它只有一个变量段，并且我们提供了一个默认值，并将匹配约束为数值。这意味着我们可以请求像这样的 URL：

```
http://localhost:15390/4
```

我们的新路由匹配这个 URL，并将其定向到`Loop.aspx` Web 表单。当从 Web 表单生成 HTML 结果时，`Repeater`控件调用`GetValues`方法，并调用`RouteData`属性为方法参数提供一个值。对于这个 URL，将提供值`4`并在`for`循环中使用，生成的结果如图图 23-3 所示。

![9781430242543_Fig23-03.jpg](img/9781430242543_Fig23-03.jpg)

图 23-3.

使用模型绑定从匹配请求的路由中获取值

我们将在第 3 部分中深入探讨模型绑定过程，但这个简短的示例向你展示了在生成请求响应时，将路由中的数据集成到代码中是多么容易。

![image](img/sq.jpg) **注意** 我们在列表 23-22 中定义的路由中为`count`段提供了一个默认值。因为`count`段是路径中唯一的段，所以该路由将匹配`URL` `http://localhost:15390`，一旦应用了默认值，该 URL 将等同于`http://localhost:15390/3`。但是，如果你请求`http://localhost:15390`，你将看到由`Default.aspx`文件生成的响应，而不是`Loop.aspx`。这是因为路由是按照它们定义的顺序进行评估的。我们定义的第一个路由也匹配没有段的 URL，因此这是用于该请求的路由。我们这样配置路由是因为它演示了一个常见问题，我们将在第 24 章中描述并修复该问题。

### 生成出站 URL

到目前为止，我们展示的示例都是关于处理入站 URL——我们从客户端接收的请求以及用于将它们映射到 Web 表单的过程。我们还需要能够生成可以嵌入到 HTML 响应中的 URL，以便保持一切一致。我们不希望用户请求像`/calc/10/plus/20`这样的 URL，然后得到一个充满像`/Calc.aspx?first=10&operation=plus&second=20`这样的链接的 HTML 页面。这意味着我们需要使用路由系统来创建*出站 URL*。ASP.NET 为我们处理了其中的一部分。为了演示这一点，我们创建了一个名为`Out.aspx`的新 Web 表单，其内容可以在列表 23-23 中看到。

***列表 23-23***. `Out.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Out.aspx.cs" Inherits="Routing.Out" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head id="Head1" runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <div><p>This is the Out.aspx Web Form</p></div>
        <a href="Calc.aspx?first=10&operation=plus&second=20">Link to Other Web Form</a>
    </form>
</body>
</html>
```

在列表 23-24 中，你可以看到我们如何向`/App_Start/RouteConfig.cs`文件添加了一个以`Out.aspx` Web 表单为目标的路由。

***列表 23-24***. 向`/App_Start/RouteConfig.cs`文件添加路由

```
using System.Web.Routing;

//namespace Routing.App_Start { namespace Routing {
    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {

            // ...other routes omitted for brevity...

            routes.MapPageRoute("calc", "calc/{first}/{operation}/{second}",
                "∼/Calc.aspx", false, null, constraints);
            routes.MapPageRoute("calc2", "calc/{first}/{second}/{operation}",
                "∼/Calc.aspx", false, new RouteValueDictionary { { "operation", "plus" },
                    { "second", "30"}}, constraints);
            routes.MapPageRoute("calc3", "calc/{operation}/{*numbers}", "∼/Calc.aspx");
            routes.MapPageRoute("loop", "{count}", "∼/Loop.aspx", false,
                new RouteValueDictionary { { "count", "3" } },
                new RouteValueDictionary { { "count", "[0-9]*" } });
            routes.MapPageRoute("out", "out", "∼/Out.aspx");
        }
    }
}
```

当`form`元素将`runat`属性设置为`server`时，ASP.NET 会在响应中生成`action`属性，并考虑 Web 表单是如何被请求的。




您可以通过启动应用程序并请求`/Out.aspx` URL 来理解我们的意思。ASP.NET 表单元素被配置为回发到它们来源的同一个 URL，并且 ASP.NET 在生成`action`属性的值时，会查看用于请求 Web 表单的 URL。如果您查看浏览器显示的 HTML 源代码，您将看到以下内容：

```html
<form method="post" action="Out.aspx" id="form1">
```

如果您请求`/out` URL，该请求将匹配我们在清单 23-24 中定义的路由。这会在输出中产生以下表单元素：

```html
<form method="post" action="out" id="form1">
```

如您所见，ASP.NET 会自动更改目标 URL 以使用我们的路由，并保持应用程序的 URL 一致性。

**手动生成传出 URL**

我们也可以手动生成传出 URL，这可以确保我们在`Out.aspx` Web 表单中定义的`a`元素的`href`属性包含我们定义的路由 URL 之一。我们在代码隐藏类中生成这些 URL，并使用代码块将它们添加到 Web 表单中。在清单 23-25 中，您可以看到我们如何向`Out.aspx.cs`代码隐藏文件添加了一个`CreateURL`方法来实现此目的。

***清单 23-25***. 向`Out.aspx.cs`代码隐藏文件添加方法

```csharp
using System.Web.Routing;

namespace Routing {
    public partial class Out : System.Web.UI.Page {

        protected string GenerateURL() {
            return GetRouteUrl("calc", new RouteValueDictionary {
                    {"first", "10"}, {"operation", "plus"},{"second", "20"}});
        }
    }
}
```

`GetRouteUrl`方法接受两个参数：您想要用来生成传出 URL 的路由名称，以及一个`RouteValueDictionary`，它为路由的变量段提供值（当使用没有变量段的路由时，您可以将其设置为`null`）。

![image](img/sq.jpg) **提示** `GetRouteUrl`方法由`Control`类定义，该类是`Page`（用于 Web 表单代码隐藏类）的最终基类。这意味着您也可以在控件中使用`GetRouteUrl`方法。`GetRouteUrl`方法是`RouteCollection.GetVirtualPath`方法所提供功能的包装器，我们在第 7 章中使用它为`SportsStore`应用程序生成链接。我们在本书的第 3 部分中详细描述了控件。

当我们在清单中调用`GetRouteURL`方法时，我们指定了名为`calc`的路由，并为`first`、`second`和`operation`变量段提供了值。在清单 23-26 中，您可以看到我们如何向`Out.aspx` Web 表单添加了一个代码块，以在`a`元素的`href`属性中使用我们生成的 URL。

***清单 23-26***. 在`Out.aspx`文件中从代码隐藏类获取路由 URL

```aspx
...
<form id="form1" runat="server">
    <div><p>This is the Out.aspx Web Form</p></div>
    <a href="<%: GenerateURL() %>">Link to Loop.aspx Web Form</a>
</form>
...
```

结果是一个 URL，如果用户点击该链接，它将匹配`loop`路由：

```html
<a href="/calc/10/plus/20">Link to Other Web Form</a>
```

以这种方式生成传出链接不会根据 Web 表单的请求方式进行适配——它总是会生成一个使用路由系统的 URL。对于大多数应用程序来说，这正是所需要的，并且在第 24 章中，我们将向您展示如何禁用针对 ASPX 文件的请求，这确保了只能使用路由 URL。

![image](img/sq.jpg) **提示** 不要试图在您的 Web 表单中硬编码传出 URL。动态生成传出 URL 可以确保它们与您指定的路由匹配，即使您更改了路由定义的路径。

**综合运用**

学习使用路由时最大的困难是弄清楚哪个路由会匹配给定的请求。为了帮助您解决这个问题，我们将在本章末尾构建一个模块，该模块将拦截对应用程序的请求，并遍历所有已定义的路由，向您显示哪些会匹配，哪些不会。首先，我们向示例项目添加了一个名为`RouteTestModule.cs`的类文件，并用它来定义一个模块，如清单 23-27 所示。

***清单 23-27***. `RouteTestModule.cs`文件的内容

```csharp
using System.Web;

namespace Routing {
    public class RouteTestModule : IHttpModule {

        public void Init(HttpApplication app) {
            app.BeginRequest += (src, args) => {
                app.Context.Items["routePath"] = app.Request.CurrentExecutionFilePath;
                app.Server.Execute("/RouteTest.aspx");
            };
        }

        public void Dispose() {
            // do nothing
        }
    }
}
```

此模块使用一个 lambda 表达式处理`BeginRequest`事件，该表达式将`HttpRequest.CurrentExecutionFilePath`属性的值存储在`HttpContext.Items`集合中。我们在第 22 章中描述了`CurrentExecutionFilePath`属性，在第 15 章中描述了`Items`集合，但我们存储此值的原因是它用于匹配路由。我们通过使用`HttpServer.Execute`方法从 Web 表单生成响应来生成路由诊断信息。这样做的一个效果是更改`CurrentExecutionFilePath`属性的值。由于我们想使用原始路径而不是诊断 Web 表单的路径来测试路由，因此我们存储原始属性值以便稍后使用。在清单 23-28 中，您可以看到我们如何在`Web.config`文件中注册该模块。

***清单 23-28***. 在`Web.config`文件中注册模块

```xml
<?xml version="1.0"?>

<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
    </system.web>

  <system.webServer>
    <modules>
      <add name="RouteTest" type="Routing.RouteTestModule"/>
    </modules>
 </system.webServer>
  
</configuration>
```

**生成诊断 HTML**

我们选择使用 Web 表单，因为它使生成 HTML 变得容易。我们本可以完全从模块生成输出，但这意味着要使用 C# 来生成 HTML，这对于除了最简单的片段之外的任何内容都很麻烦，而且我们通常会尽量避免这样做。我们向示例项目添加了一个名为`RouteTest.aspx`的 Web 表单。您可以在清单 23-29 中看到此文件的内容。

***清单 23-29***. `RouteTest.aspx` Web 表单的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="RouteTest.aspx.cs" Inherits="Routing.RouteTest" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div.routeTest th { text-align: left;}
        div.routeTest td { padding: 2px;}
        div.routeTest { border: solid thin black; margin-bottom: 10px; padding: 10px}
    </style>
</head>
<body>
    <div class="routeTest">
    <h3>Route Test</h3>
    <table>
        <thead>
            <tr><th>Match</th><th>Route</th><th>Values</th></tr>
        </thead>
        <tbody>
            <asp:Repeater ItemType="Routing.
```



```html
<asp:Repeater ID="RouteMatchInfo" SelectMethod="GetRouteMatches" runat="server">
    <ItemTemplate>
        <tr>
            <td><%# Item.matches %></td>
            <td><%# Item.path %></td>
            <td><%# Item.values %></td>
        </tr>
    </ItemTemplate>
</asp:Repeater>
```

我们将使用一个 HTML `table` 元素来显示应用程序定义的路由信息。该表格将通过一个 `Repeater` 控件填充，该控件从 `GetRouteMatches` 代码后置方法中获取一系列 `RouteMatchInfo` 对象。你可以在清单 23-30 中看到我们如何定义 `RouteMatchInfo` 类和 `GetRouteMatches` 方法，该清单展示了 `RouteTest.aspx.cs` 代码后置文件的内容。

**清单 23-30.** `RouteTest.aspx.cs` 文件的内容

```csharp
using System.Collections.Generic;
using System.Text;
using System.Web;
using System.Web.Routing;

namespace Routing
{
    public class RouteMatchInfo {
        public bool matches { get; set; }
        public string path { get; set; }
        public string values { get; set; }
    }

    public partial class RouteTest : System.Web.UI.Page {

        public IEnumerable<RouteMatchInfo> GetRouteMatches() {
            HttpContextBase contextBase
                = new ContextMapper((string)Context.Items["routePath"], Request);

            foreach (RouteBase route in RouteTable.Routes) {
                if (route != null) {
                    RouteData rData = route.GetRouteData(contextBase);
                    if (rData != null) {
                        StringBuilder sb = new StringBuilder();
                        foreach (string key in rData.Values.Keys) {
                            sb.AppendFormat("{0} = {1},", key, rData.Values[key]);
                        }
                        yield return new RouteMatchInfo {
                            matches = true,
                            path = route is Route ? ((Route)route).Url
                                : route.GetType().ToString(),
                            values = sb.ToString()
                        };
                    } else {
                        yield return new RouteMatchInfo {
                            matches = false,
                            path = route is Route ? ((Route)route).Url
                                : route.GetType().ToString(),
                            values = "-"
                        };
                    }
                }
            }
        }
    }
}
```

`RouteMatchInfo` 类定义了三个属性，使我们能够描述所测试的每条路由——该路由是否匹配请求的 URL、路由定义的路径以及变量段的值（如果有的话）。

![image](img/sq.jpg) **注意** 请注意，我们在清单 23-30 中使用了名为 `HttpContextBase` 和 `HttpContextWrapper` 的类，并且在清单 23-31 中使用了名为 `HttpRequestBase` 的类。这些类是在你处理 ASP.NET 平台底层新增功能时会遇到的。在本例中，我们使用它们来创建上下文和请求对象的自定义实现，并且在下一章中会大量使用它们。有关这些类存在的原因以及如何使用它们的更多详细信息，请参阅第 24 章中的“理解基类和包装类”边栏。

为了执行测试，我们遍历应用程序定义的所有路由，这些路由可通过静态属性 `RouteTable.Routes` 获取。这与我们在本章开头用于初始化路由配置的属性相同。

我们要求每条路由生成一个 `RouteData` 对象，但我们必须创建一些自定义对象，以便能够使用最初请求的路径（我们在模块中将其存储在 `HttpContext.Items` 集合中）。你可以在清单 23-31 中看到这些自定义对象，该清单展示了我们创建的名为 `RouteTestTypes.cs` 的类文件的内容。

**清单 23-31.** `RouteTestTypes.cs` 文件的内容

```csharp
using System.Web;
using System.Collections.Specialized;

namespace Routing
{
    public class ContextMapper : HttpContextBase {
        private RequestMapper requestMapper;

        public ContextMapper(string path, HttpRequest request) {
            requestMapper = new RequestMapper(path, request);
        }

        public override HttpRequestBase Request {
            get { return requestMapper; }
        }
    }

    public class RequestMapper : HttpRequestBase {
        private string requestPath;
        private string appRequestPath;
        private HttpRequest request;

        public RequestMapper(string path, HttpRequest req) {
            requestPath = path;
            appRequestPath = VirtualPathUtility.ToAppRelative(path);
            request = req;
        }

        public override string AppRelativeCurrentExecutionFilePath {
            get { return appRequestPath; }
        }

        public override string PathInfo {
            get { return ""; }
        }

        public override string HttpMethod {
            get { return request.HttpMethod;}
        }

        public override NameValueCollection Form {
            get { return request.Form;}
        }

        public override NameValueCollection Headers {
            get { return request.Headers;}
        }

        public override string CurrentExecutionFilePath {
            get { return requestPath; }
        }
    }
}
```

使用这些类，我们能够测试每条路由，并查看它是否匹配请求的 URL。我们利用结果生成一系列 `RouteMatchInfo` 对象，这些对象由 `Repeater` 控件用于填充 Web 窗体中的 `table` 元素。

### 测试 URL 匹配

我们的模块和 Web 窗体的组合方式是：向每个响应中注入信息，描述应用程序定义的路由如何响应请求的 URL。在图 23-4 中，你可以看到为 `/calc/10/plus/20` URL 生成的输出。

![9781430242543_Fig23-04.jpg](img/9781430242543_Fig23-04.jpg)

图 23-4. 测试路由匹配

输出虽然不美观，但很有用。你可以看到，我们按照路由定义的顺序检查了每条路由，这正是 ASP.NET 评估路由的方式。对于这个 URL，有两条路由匹配成功，并且我们显示了变量段的值。

请记住，只有第一条路由用于引导请求，因此如果你没有得到预期的行为，请使用输出来查看是否在预期匹配请求的路由之前定义了一条过于急切的路由。

### 总结

在本章中，我们向你介绍了 ASP.NET 为支持与项目中文件不直接相关的 URL 所提供的基本功能。我们展示了定义路由的约定，解释了路由如何匹配，并展示了增加和减少路由将使用的 URL 范围的不同方法。我们还展示了如何生成出站 URL 以嵌入到响应中，并通过将路由技术与模块（以及一些单元测试知识）相结合来创建一个用于诊断路由的简单工具，从而结束了本章。在下一章中，我们将向你展示一些允许你自定义路由系统的高级技术。

## 第 24 章

![image](img/frontdot.jpg)



