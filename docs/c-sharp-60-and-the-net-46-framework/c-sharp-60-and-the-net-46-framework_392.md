# 全局最后机会异常事件处理程序

首先，我们来谈谈 `Application_Error()` 事件处理程序的作用。回想一下，特定页面可以处理 `Error` 事件，以处理页面自身范围内发生的任何未处理异常。类似地，`Application_Error()` 事件处理程序是处理未被给定页面捕获的异常的最后场所。与页面级别的 `Error` 事件一样，你可以使用继承的 `Server` 属性访问特定的 `System.Exception`，如下所示：

```
void Application_Error(object sender, EventArgs e) {
  // 获取未处理的错误。
  Exception ex = Server.GetLastError();

  // 在此处处理错误...

  // 处理完毕后清除错误。
  Server.ClearError();
}
```

鉴于 `Application_Error()` 事件处理程序是 Web 应用程序的最后机会异常处理程序，通常的实现方式是将用户重定向到服务器上预定义的错误页面。其他常见职责可能包括向 Web 管理员发送电子邮件或写入外部错误日志。

## HttpApplication 基类

如前所述，`Global.asax` 脚本是动态生成的，它派生自 `System.Web.HttpApplication` 基类，该类提供了与 `System.Web.UI.Page` 类型类似的一些功能（但没有可见的用户界面）。表 33-2 记录了关键成员。

**表 33-2.** `System.Web.HttpApplication` 类型定义的关键成员

| 属性 | 含义 |
| --- | --- |
| `Application` | 此属性允许你使用公开的 `HttpApplicationState` 类型与应用程序级数据进行交互。 |
| `Request` | 此属性允许你使用底层的 `HttpRequest` 对象与传入的 HTTP 请求进行交互。 |
| `Response` | 此属性允许你使用底层的 `HttpResponse` 对象与传入的 HTTP 响应进行交互。 |
| `Server` | 此属性使用底层的 `HttpServerUtility` 对象获取当前请求的固有服务器对象。 |
| `Session` | 此属性允许你使用底层的 `HttpSessionState` 对象与会话级数据进行交互。 |

再次强调，由于 `Global.asax` 文件并未明确说明 `HttpApplication` 是其底层基类，因此务必记住“is-a”关系的所有规则确实适用。

## 理解应用程序/会话的区别

在 ASP.NET 中，应用程序状态由 `HttpApplicationState` 类型的实例维护。此类使你能够在使用 ASP.NET 应用程序的所有用户（以及所有页面）之间共享全局信息。应用程序数据不仅可以被站点上的所有用户共享，而且如果应用程序级数据点的值发生变化，所有用户在下一次回发时都会看到新值。

另一方面，会话状态用于记住特定用户的信息（例如，购物车中的商品）。从物理上讲，用户的会话状态由 `HttpSessionState` 类类型表示。当新用户访问 ASP.NET Web 应用程序时，运行时会自动为该用户分配一个新的会话 ID，默认情况下，该 ID 在 20 分钟不活动后过期。因此，如果 20,000 个用户登录到你的站点，你就有 20,000 个不同的 `HttpSessionState` 对象，每个对象都会自动分配一个唯一的会话 ID。Web 应用程序与 Web 会话之间的关系如图 33-3 所示。

![9781484213339_Fig33-03.jpg](img/image02056.jpeg)

**图 33-3.** 应用程序/会话状态的区别

## 维护应用程序级状态数据

`HttpApplicationState` 类型使开发人员能够在 ASP.NET 应用程序中的多个用户之间共享全局信息。

表 33-3 描述了此类型的一些核心成员。

**表 33-3.** `HttpApplicationState` 类型的成员

| 成员 | 含义 |
| --- | --- |
| `Add()` | 此方法允许你向 `HttpApplicationState` 对象添加新的名称/值对。请注意，通常*不*使用此方法，而是使用 `HttpApplicationState` 类的索引器。 |
| `AllKeys` | 此属性返回一个 `string` 对象数组，表示 `HttpApplicationState` 类型中的所有名称。 |
| `Clear()` | 此方法删除 `HttpApplicationState` 对象中的所有项。这在功能上等同于 `RemoveAll()` 方法。 |
| `Count` | 此属性获取 `HttpApplicationState` 类型中的项对象数。 |
| `Lock()`, `UnLock()` | 当你希望以线程安全的方式更改一组应用程序变量时，使用这两个方法。 |
| `RemoveAll()`, `Remove()`, `RemoveAt()` | 这些方法删除 `HttpApplicationState` 对象中的特定项（按字符串名称）。`RemoveAt()` 通过数字索引器删除项。 |

为了说明如何使用应用程序状态，创建一个名为 `AppState` 的新空 Web 站点项目（并插入一个新的 Web 窗体）。接下来，插入一个新的 `Global.asax` 文件。当创建可在所有用户之间共享的数据成员时，需要建立一组名称/值对。在大多数情况下，最自然的位置是在 `Global.asax.cs` 的 `Application_Start()` 事件处理程序中，如下所示：

```
void Application_Start(Object sender, EventArgs e) {
  // 设置一些应用程序变量。
  Application["SalesPersonOfTheMonth"] = "Chucky";
  Application["CurrentCarOnSale"] = "Colt";
  Application["MostPopularColorOnLot"] = "Black";
}
```

在 Web 应用程序的生命周期内（也就是说，直到 Web 应用程序被手动关闭或最后一个用户超时），任何页面上的任何用户都可以根据需要访问这些值。假设你有一个页面，该页面将通过按钮 `Click` 事件处理程序在 `Label` 中显示当前的折扣汽车，如下所示：

```
protected void btnShowCarOnSale_Click(object sender, EventArgs arg) {
  lblCurrCarOnSale.Text = string.Format("Sale on {0}’s today!",
    (string)Application["CurrentCarOnSale"]);
}
```

与 `ViewState` 属性一样，请注意，你应该将从 `HttpApplicationState` 对象返回的值转换为正确的底层类型，因为 `Application` 属性操作的是通用的 `System.Object` 类型。

现在，鉴于 `Application` 属性可以保存任何类型，因此可以合理地认为你可以将自定义类型（或任何 .NET 对象）放入站点的应用程序状态中。假设你更愿意将三个当前的应用程序变量维护在一个名为 `CarLotInfo` 的强类型类中，如下所示：

```
public class CarLotInfo {
  public CarLotInfo(string salesPerson, string currentCar, string mostPopular)
  {
    SalesPersonOfTheMonth = salesPerson;
    CurrentCarOnSale = currentCar;
    MostPopularColorOnLot = mostPopular;
  }
  public string SalesPersonOfTheMonth { get; set; }
  public string CurrentCarOnSale { get; set; }
  public string MostPopularColorOnLot { get; set; }
}
```

有了这个辅助类，你可以按如下方式修改 `Application_Start()` 事件处理程序：

```
void Application_Start(Object sender, EventArgs e) {
  // 将自定义对象放入应用程序数据区域。
  Application["CarSiteInfo"] =
    new CarLotInfo("Chucky", "Colt", "Black");
}
```

然后，你可以在名为 `btnShowAppVariables` 的 `Button` 控件的服务器端 `Click` 事件处理程序中使用公共字段数据来访问信息，如下所示：

```
protected void btnShowAppVariables_Click(object sender, EventArgs e) {
  CarLotInfo appVars =
    ((CarLotInfo)Application["CarSiteInfo"]);
  string appState = $"<li>Car on sale: { appVars.
```



```csharp
CurrentCarOnSale }</li>"  
appState += $"<li>最受欢迎的颜色：{ appVars.MostPopularColorOnLot }</li>";  
appState += $"<li>王牌销售员：{ appVars.SalesPersonOfTheMonth }</li>"  
lblAppVariables.Text = appState; 
```

鉴于当前在售汽车的数据现已通过自定义类类型公开，你的 `btnShowCarOnSale Click` 事件处理程序也需要相应更新，如下所示：

```csharp
protected void btnShowCarOnSale_Click(object sender, EventArgs e) 
{  
    lblCurrCarOnSale.Text =  
        $"今日特惠：{((CarLotInfo)Application["CarSiteInfo"]).CurrentCarOnSale }！"; 
}
```

## 修改应用程序数据

在 Web 应用程序执行期间，你可以使用 `HttpApplicationState` 类型的成员以编程方式更新或删除任何或所有应用程序范围内的数据项。例如，要删除特定项，只需调用 `Remove()` 方法。如果要销毁所有应用程序级数据，请调用 `RemoveAll()`。

```csharp
private void CleanAppData() 
{  
    // 通过字符串名称删除单个项。  
    Application.Remove("SomeItemIDontNeed");  

    // 销毁所有应用程序数据！  
    Application.RemoveAll(); 
}
```

如果要更改现有应用程序级数据项的值，只需对该数据项进行新的赋值即可。假设你的页面现在有一个 `Button`，允许用户通过读取名为 `txtNewSP` 的 `TextBox` 中的值来更改当前的王牌销售员。`Click` 事件处理程序如下所示：

```csharp
protected void btnSetNewSP_Click(object sender, EventArgs e) 
{  
    // 设置新的销售员。  
    ((CarLotInfo)Application["CarSiteInfo"]).SalesPersonOfTheMonth  
        = txtNewSP.Text; 
}
```

如果运行该 Web 应用程序，你会发现应用程序级数据项已更新。此外，由于应用程序变量可被 Web 应用程序中任何页面上的任何用户访问，如果你启动三四个 Web 浏览器实例，你会发现，如果一个实例更改了当前销售员，其他每个浏览器在回发时都会显示新值。图 33-4 显示了一些可能的输出。

![9781484213339_Fig33-04.jpg](img/image02057.jpeg)

图 33-4. 显示应用程序数据

请注意，如果你遇到需要将一组应用程序级变量作为一个单元进行更新的情况，则存在数据损坏的风险，因为从技术上讲，当另一个用户试图访问某个应用程序级数据点时，该数据点可能会被更改！你可以走一条漫长的路，使用 `System.Threading` 命名空间的线程原语手动锁定逻辑，但 `HttpApplicationState` 类型有两个方法 `Lock()` 和 `Unlock()`，它们会自动确保线程安全：

```csharp
// 安全地访问相关的应用程序数据。
Application.Lock();
Application["SalesPersonOfTheMonth"] = "Maxine";
Application["CurrentBonusedEmployee"] = Application["SalesPersonOfTheMonth"];
Application.UnLock();
```

## 处理 Web 应用程序关闭

`HttpApplicationState` 类型旨在维护其包含的项的值，直到发生以下两种情况之一：站点上的最后一个用户超时（或手动注销），或者有人通过 IIS 手动关闭网站。无论哪种情况，都会自动调用从 `HttpApplication` 派生的类型的 `Application_End()` 方法。在此事件处理程序中，你可以执行所需的任何清理工作。

```csharp
void Application_End(Object sender, EventArgs e) 
{  
    // 将当前应用程序变量写入数据库或执行其他必要操作。 
}
```

![Image](img/image01664.jpeg) **源代码**  AppState 网站包含在第 33 章子目录中。

## 使用应用程序缓存

ASP.NET 提供了第二种更灵活的方式来处理应用程序范围内的数据。

回想一下，只要你的 Web 应用程序处于活动状态，`HttpApplicationState` 对象中的值就会保留在内存中。然而，有时你可能只想在特定时间段内维护一段应用程序数据。例如，你可能希望获取一个仅在五分钟内有效的 ADO.NET `DataSet`。超过该时间后，你可能希望获取一个新的 `DataSet` 以应对可能的数据库更新。虽然从技术上讲，可以使用 `HttpApplicationState` 和某种手工制作的监视器来构建此基础结构，但 ASP.NET 应用程序缓存大大简化了你的任务。

顾名思义，ASP.NET `System.Web.Caching.Cache` 对象（可通过 `Context.Cache` 属性访问）允许你定义在固定时间内可由所有页面上的所有用户访问的对象。在最简单的形式中，与缓存的交互看起来与与 `HttpApplicationState` 类型的交互完全相同。

```csharp
// 向缓存添加一个项。
// 此项*不会*过期。
Context.Cache["SomeStringItem"] = "This is the string item";
// 从缓存获取项。
string s = (string)Context.Cache["SomeStringItem"];
```

![Image](img/image01664.jpeg) **注意**  如果要从 `Global.asax` 内部访问 `cache`，则需要使用 `Context` 属性。但是，如果你在 `System.Web.UI.Page` 派生类型的范围内，则可以直接通过页面的 `Cache` 属性访问 `Cache` 对象。

`System.Web.Caching.Cache` 类除了类型索引器之外，只定义了少量成员。你可以使用 `Add()` 方法将当前未定义的新项插入缓存（如果指定项已存在，`Add()` 实际上不执行任何操作）。`Insert()` 方法也会将一个成员放入缓存。但是，如果当前已定义该项，`Insert()` 将用新对象替换当前项。由于这通常是你期望的行为，我将专门讨论 `Insert()` 方法。

## 数据缓存示例

让我们看一个例子。首先，创建一个名为 CacheState 的新空网站，并插入一个 Web 窗体和 `Global.asax` 文件。与 `HttpApplicationState` 类型维护的任何应用程序级数据项一样，`cache` 可以保存任何 `System.Object` 派生类型，并且通常在 `Application_Start()` 事件处理程序中填充。在此示例中，目标是每 15 秒自动更新一次 `DataSet` 的内容。所讨论的 `DataSet` 将包含我们在 ADO.NET 讨论期间创建的 `AutoLot` 数据库的 `Inventory` 表中的当前记录集。

根据这些设计说明，设置对 `AutoLotDAL.dll` 的引用（参见第 31 章；它也包含在本章的代码下载中），将 Entity Framework (EF) 添加到你的站点（使用项目名称上的“管理 NuGet 包”上下文菜单），并将正确的 `ConnectionString` 添加到你的 `web.config`，如下所示（你的连接字符串可能因 SQL Server Express 的安装而异）：

```xml
<connectionStrings>
<add name="AutoLotConnection" connectionString="data source=(local)\SQLEXPRESS2014;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
</connectionStrings>
```

为站点配置 EF 并添加对 `AutoLotDAL.dll` 的引用后，按如下方式更新你的 `Global.asax`（代码分析见下文）：

```csharp
<%@ Application Language="C#" %>
<%@ Import Namespace = "AutoLotDAL.Repos" %>

<script runat="server">
    // 定义一个静态级别的 Cache 成员变量。
    static Cache _theCache;

    void Application_Start(Object sender, EventArgs e)
    {
        // 首先为静态变量 "theCache" 赋值。
        _theCache = Context.Cache;

        // 当应用程序启动时，
        // 读取 AutoLot 数据库中 Inventory 表的当前记录。
```



```csharp
var theCars = new InventoryRepo().GetAll();
// 现在将 DataTable 存储在缓存中。
_theCache.Insert("CarList",
    theCars,
    null,
    DateTime.Now.AddSeconds(15),
    Cache.NoSlidingExpiration,
    CacheItemPriority.Default,
    UpdateCarInventory);
}

// CacheItemRemovedCallback 委托的目标方法。
static void UpdateCarInventory(string key, object item,
    CacheItemRemovedReason reason)
{
    var theCars = new InventoryRepo().GetAll();
    // 现在存储在缓存中。
    _theCache.Insert("CarList",
        theCars,
        null,
        DateTime.Now.AddSeconds(15),
        Cache.NoSlidingExpiration,
        CacheItemPriority.Default,
        UpdateCarInventory);
}
</script>
```

首先，请注意你定义了一个静态的 `Cache` 成员变量。原因是你定义了两个需要访问 `Cache` 对象的静态成员。回想一下，静态方法无法访问继承的成员，因此你不能使用 `Context` 属性！

在 `Application_Start()` 事件处理程序中，你获取了 `Inventory` 项的列表并将其插入到应用程序缓存中。正如你所料，`Context.Cache.Insert()` 方法已被多次重载。在这里，你为每个可能的参数都提供了一个值。请考虑以下对 `Insert()` 的带注释调用：

```csharp
_theCache.Insert("CarList",  // 用于标识缓存中项的名称。
    theCars,                 // 要放入缓存的对象。
    null,                    // 此对象有任何依赖项吗？
    DateTime.Now.AddSeconds(15), // 绝对超时值。
    Cache.NoSlidingExpiration,   // 不使用滑动过期（见下文）。
    CacheItemPriority.Default,   // 缓存项的优先级。
    // CacheItemRemove 事件的委托。
    UpdateCarInventory);
```

前两个参数只是构成了该项的名称/值对。第三个参数允许你定义一个 `CacheDependency` 对象（在本例中为 `null`，因为 `IList<Inventory>` 不依赖于任何东西）。

`DateTime.Now.AddSeconds(15)` 参数指定了一个绝对过期时间。这意味着缓存项将在 15 秒后肯定被从缓存中逐出。绝对过期对于需要不断刷新的数据项（例如股票行情）非常有用。

`Cache.NoSlidingExpiration` 参数指定缓存项不使用滑动过期。滑动过期是一种将项在缓存中至少保留一定时间的方法。例如，如果你为缓存项设置了 60 秒的滑动过期，它将在缓存中至少存活 60 秒。如果任何网页在该时间内访问了该缓存项，时钟将被重置，缓存项将获得一个新的 60 秒存活时间。如果 60 秒内没有网页访问该缓存项，该项将从缓存中移除。滑动过期对于生成成本可能很高（时间上）但网页可能不经常使用的数据非常有用。

请注意，你不能为给定的缓存项同时指定绝对过期和滑动过期。你要么设置绝对过期（并使用 `Cache.NoSlidingExpiration`），要么设置滑动过期（并使用 `Cache.NoAbsoluteExpiration`）。

最后，从 `UpdateCarInventory()` 方法的签名可以看出，`CacheItemRemovedCallback` 委托只能调用与以下签名匹配的方法：

```csharp
void UpdateCarInventory(string key, object item, CacheItemRemovedReason reason) { }
```

因此，当应用程序启动时，`DataTable` 被填充并缓存。每 15 秒，`DataTable` 被清除、更新并重新插入到缓存中。要查看这样做的效果，你需要创建一个允许一定程度用户交互的页面。

## 修改 *.aspx 文件

图 33-5 显示了一个 UI，允许用户输入必要的数据以将新记录插入到数据库中（通过三个不同的 `TextBox` 控件）。单个 `Button` 控件的 `Click` 事件将被编码（稍后）以处理数据库操作。最后，除了几个描述性的 `Label` 控件外，页面底部的 `GridView` 将用于显示 `Inventory` 表中的当前记录集。

![9781484213339_Fig33-05.jpg](img/image02058.jpeg)

图 33-5。缓存应用程序 GUI

在页面的 `Load` 事件处理程序中，配置你的 `GridView`，以便在用户首次发布到页面时显示缓存数据的当前内容（确保在你的代码文件中导入 `AutoLotDAL.Models` 和 `AutoLotDAL.Repos` 命名空间）。

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        carsGridView.DataSource = (IList<Inventory>)Cache["AppDataTable"];
        carsGridView.DataBind();
    }
}
```

在“添加此车”按钮的 `Click` 事件处理程序中，使用 `InventoryRepo` 类型将新记录插入到 `AutoLot` 数据库中。插入记录后，调用一个名为 `RefreshGrid()` 的辅助函数，该函数将更新 UI。

```csharp
protected void btnAddCar_Click(object sender, EventArgs e)
{
    // 更新 Inventory 表
    // 并调用 RefreshGrid()。
    new InventoryRepo().Add(new Inventory()
    {
        Color = txtCarColor.Text,
        Make = txtCarMake.Text,
        PetName = txtCarPetName.Text
    });
    RefreshGrid();
}

private void RefreshGrid()
{
    carsGridView.DataSource = new InventoryRepo().GetAll();
    carsGridView.DataBind();
}
```

现在，要测试缓存的使用，首先运行当前程序（Ctrl+F5）并将浏览器中出现的 URL 复制到剪贴板。接下来，启动浏览器的第二个实例（使用“开始”按钮）并将 URL 粘贴到此实例中。此时，你应该有两个浏览器实例，都查看 `Default.aspx` 并显示相同的数据。

在一个浏览器实例中，添加一个新的汽车条目。显然，这会导致从发起回发的浏览器中看到更新的 `GridView`。

在第二个浏览器实例中，单击“刷新”按钮（F5）。你不应该看到新项目，因为 `Page_Load` 事件处理程序直接从缓存中读取。（如果你确实看到了该值，说明 15 秒已经过期。要么输入得更快，要么增加数据在缓存中保留的时间。）等待几秒钟，然后从第二个浏览器实例再次单击“刷新”按钮。现在你应该看到新项目，因为缓存中的数据已过期，并且 `CacheItemRemovedCallback` 委托目标方法已自动更新了缓存数据。

如你所见，`Cache` 类型的主要好处是你可以确保当某个项被移除时，你有机会做出响应。在这个例子中，你当然可以避免使用 `Cache`，而只是让 `Page_Load()` 事件处理程序始终直接从 `AutoLot` 数据库中读取（但这可能比缓存方法慢得多）。尽管如此，重点应该很明确：缓存允许你使用缓存机制自动刷新数据。

![Image](img/image01664.jpeg) **源代码** `CacheState` 网站包含在第 33 章的子目录中。

## 维护会话数据

我们对应用程序级数据和缓存数据的探讨就到此为止。接下来，让我们看看每个用户数据的作用。如前所述，*会话* 基本上就是给定用户与 Web 应用程序的持续交互，它通过一个唯一的 `HttpSessionState` 对象来表示。要为特定用户维护有状态信息，你可以在网页类或 `Global.asax` 中使用 `Session` 属性。需要维护每个用户数据的经典例子是在线购物车。



同样，如果 10 个人同时登录一个在线商店，每个人都会有一组她（可能）打算购买的独特商品，这些数据需要被维护。当新用户加入你的 Web 应用程序时，.NET 运行时会自动为该用户分配一个唯一的会话 ID，用于标识该用户。每个会话 ID 标识一个`HttpSessionState`类型的自定义实例，用于保存用户特定的数据。插入或检索会话数据在语法上与操作应用程序数据相同。例如，

```
// 为当前用户添加/检索会话数据。
Session["DesiredCarColor"] = "Green";
string color = (string) Session["DesiredCarColor"];
```

在`Global.asax`中，你可以通过`Session_Start()`和`Session_End()`事件处理程序来拦截会话的开始和结束。在`Session_Start()`中，你可以自由创建任何每个用户的数据项，而`Session_End()`则允许你在用户会话终止时执行任何可能需要完成的工作。

```
<%@ Application Language="C#" %>
...
void Session_Start(Object sender, EventArgs e) {
  // 新会话！如果需要，进行准备。
}

void Session_End(Object sender, EventArgs e) {
  // 用户已注销/超时。如果需要，进行清理。
}
```

与应用程序状态一样，会话状态可以保存任何派生自`System.Object`的类型，包括你的自定义类。例如，假设你有一个新的空网站项目（名为`SessionState`），其中定义了一个名为`UserShoppingCart`的类，如下所示：

```
public class UserShoppingCart {
  public string DesiredCar {get; set;}
  public string DesiredCarColor {get; set;}
  public float DownPayment {get; set;}
  public bool IsLeasing {get; set;}
  public DateTime DateOfPickUp {get; set;}

  public override string ToString() =>
    $"Car: {DesiredCar}<br>Color: {DesiredCarColor}<br>$ Down: {DownPayment}" +
    $"<br>Lease: {IsLeasing}<br>Pick-up Date: {DateOfPickUp.ToShortDateString()}";
}
```

现在，插入一个`Global.asax`文件。在`Session_Start()`事件处理程序中，你现在可以为每个用户分配一个新的`UserShoppingCart`类实例，如下所示：

```
void Session_Start(Object sender, EventArgs e) {
  Session["UserShoppingCartInfo"] = new UserShoppingCart();
}
```

当用户浏览你的网页时，你可以提取出`UserShoppingCart`实例，并用特定于用户的数据填充其字段。例如，假设你有一个简单的`*.aspx`页面，其中定义了一组与`UserShoppingCart`类型的每个字段相对应的输入控件、一个用于设置值的`Button`，以及两个用于显示用户会话 ID 和会话信息的`Label`（参见图 33-6）。

![9781484213339_Fig33-06.jpg](img/image02059.jpeg)

图 33-6. 会话应用程序 GUI

`Button`控件的服务器端`Click`事件处理程序很简单（从`TextBox`中提取值，并在`Label`控件上显示购物车数据）。

```
protected void btnSubmit_Click(object sender, EventArgs e) {
  // 设置当前用户偏好。
  var cart = (UserShoppingCart)Session["UserShoppingCartInfo"];
  cart.DateOfPickUp = myCalendar.SelectedDate;
  cart.DesiredCar = txtCarMake.Text;
  cart.DesiredCarColor = txtCarColor.Text;
  cart.DownPayment = float.Parse(txtDownPayment.Text);
  cart.IsLeasing = chkIsLeasing.Checked;
  lblUserInfo.Text = cart.ToString();
  Session["UserShoppingCartInfo"] = cart;
}
```

在`Session_End()`中，你可以选择将`UserShoppingCart`的字段持久化到数据库或其他地方（但是，正如你将在本章结尾看到的，ASP.NET Profile API 会自动执行此操作）。同样，你可能希望实现`Session_Error()`来捕获任何错误输入（或者也许在`Default.aspx`页面上使用各种验证控件来处理此类用户错误）。

无论如何，如果你启动两三个浏览器实例，全部发布到同一个 URL（像数据缓存示例那样通过复制/粘贴操作），你会发现每个用户都能够构建一个映射到其唯一`HttpSessionState`实例的自定义购物车。

## HttpSessionState 的其他成员

除了类型索引器之外，`HttpSessionState`类还定义了许多其他有用的成员。首先，`SessionID`属性将返回当前用户的唯一 ID。如果你想查看此示例中自动分配的会话 ID，请按如下方式处理页面的`Load`事件：

```
protected void Page_Load(object sender, EventArgs e) {
  lblUserID.Text = $"Here is your ID: { Session.SessionID }";
}
```

`Remove()`和`RemoveAll()`方法可用于清除用户`HttpSessionState`实例中的项目，如下所示：

```
Session.Remove("SomeItemWeDontNeedAnymore");
```

`HttpSessionState`类型还定义了一组控制当前会话过期策略的成员。同样，默认情况下，每个用户在`HttpSessionState`对象被销毁之前有 20 分钟的非活动时间。因此，如果用户进入你的 Web 应用程序（从而获得唯一的会话 ID），但在 20 分钟内没有返回站点，则运行时假定该用户不再感兴趣，并销毁该用户的所有会话数据。你可以使用`Timeout`属性逐个用户地自由更改这个默认的 20 分钟过期值。最常见的地方是在你的`Session_Start()`方法范围内，如下所示：

```
void Session_Start(Object sender, EventArgs e) {
  // 每个用户有 5 分钟的非活动时间。
  Session.Timeout = 5;
  Session["UserShoppingCartInfo"]
    = new UserShoppingCart();
}
```

![Image](img/image01664.jpeg) **注意** 如果你不需要调整每个用户的`Timeout`值，你可以通过`web.config`文件中`<sessionState>`元素的`timeout`属性（本章末尾将介绍）来更改所有用户的 20 分钟默认值。

`Timeout`属性的好处是，你可以分别为每个用户分配特定的超时值。例如，假设你创建了一个允许用户为特定会员级别支付现金的 Web 应用程序。你可以指定黄金会员应在 1 小时内超时，而木头会员只能获得 30 秒。这种可能性引出了一个问题：如果用户关闭浏览器并在稍后返回，你如何记住特定于用户的信息（例如当前会员级别）？一个可能的答案是使用`HttpCookie`类型。（说到 Cookie……）

![Image](img/image01664.jpeg) **源代码** `SessionState`网站包含在第 32 章子目录中。

## 理解 Cookie

你将学习的下一个状态管理技术是将数据持久化到*cookie*中，这通常以用户机器上的文本文件（或一组文件）的形式实现。当用户加入一个给定站点时，浏览器会检查用户的机器上是否有针对该 URL 的 cookie 文件，如果有，则将这些数据附加到 HTTP 请求中。

接收端的服务器端网页随后可以读取 cookie 数据，以根据当前用户偏好创建 GUI。我相信你已经注意到，当你访问某些最喜欢的网站时，它们不知何故“就是知道”你想看什么样的内容。其原因（部分）可能与存储在你计算机上的、包含与给定网站相关信息的 cookie 有关。

![Image](img/image01664.jpeg) **注意** cookie 文件的确切位置取决于你碰巧使用的浏览器和操作系统。

给定 cookie 文件的内容显然会因网站而异，但请记住，它们归根结底是文本文件。



因此，Cookie 是维护当前用户敏感信息（如信用卡号、密码等）的糟糕选择。即使你花时间加密数据，狡猾的黑客也可能解密该值并将其用于恶意目的。无论如何，Cookie 在 Web 应用程序开发中确实扮演着角色，所以让我们看看 ASP.NET 如何处理这种特定的状态管理技术。

## 创建 Cookie

首先，要理解 ASP.NET Cookie 可以配置为持久性或临时性。*持久性* Cookie 通常被视为 Cookie 数据的经典定义，即一组名称/值对会物理保存到用户的硬盘上。*临时性* Cookie（也称为*会话 Cookie*）包含与持久性 Cookie 相同的数据，但名称/值对永远不会保存到用户的硬盘上；相反，它们*仅*在浏览器打开时存在。当用户关闭浏览器时，会话 Cookie 中包含的所有数据都会被销毁。

`System.Web.HttpCookie` 类型是表示 Cookie 数据（持久性或临时性）服务器端的类。当你想在网页代码中创建新 Cookie 时，需要访问 `Response.Cookies` 属性。一旦新的 `HttpCookie` 被插入到内部集合中，名称/值对就会通过 HTTP 头流回浏览器。

要亲身体验 Cookie 的行为，请创建一个新的空网站（命名为 `CookieStateApp`），并创建第一个 Web 窗体的 UI（你需要插入该窗体），如图 33-7 所示。

![9781484213339_Fig33-07.jpg](img/image02060.jpeg)

图 33-7。`CookieStateApp` 的 UI

在第一个按钮的 `Click` 事件处理程序中，构建一个新的 `HttpCookie` 并将其插入到 `HttpRequest.Cookies` 属性公开的 `Cookie` 集合中。请注意，除非你使用 `HttpCookie.Expires` 属性显式设置过期日期，否则数据不会持久保存到用户的硬盘上。因此，以下实现将创建一个临时性 Cookie，当用户关闭浏览器时该 Cookie 会被销毁：

```
protected void btnCookie_Click(object sender, EventArgs e) {
  // 创建一个临时 Cookie。
  HttpCookie theCookie = new HttpCookie(txtCookieName.Text,txtCookieValue.Text);
  Response.Cookies.Add(theCookie);
}
```

然而，以下代码会生成一个持久性 Cookie，该 Cookie 将在三个月后过期：

```
protected void btnCookie_Click(object sender, EventArgs e) {
  HttpCookie theCookie = new HttpCookie(txtCookieName.Text,txtCookieValue.Text);
  theCookie.Expires = DateTime.Now.AddMonths(3);
  Response.Cookies.Add(theCookie);
}
```

## 读取传入的 Cookie 数据

回想一下，当导航到之前访问过的页面时，浏览器是负责访问持久化 Cookie 的实体。如果浏览器决定向服务器发送 Cookie，你可以通过 `HttpRequest.Cookies` 属性在 `*.aspx` 页面中访问传入的数据。为了说明这一点，请像这样实现第二个按钮的 `Click` 事件处理程序：

```
protected void btnShowCookie_Click(object sender, EventArgs e) {
  string cookieData = "";
  foreach (string s in Request.Cookies)
  {
    cookieData +=
     $"<li><b>名称</b>: {s}, <b>值</b>: { Request.Cookies[s]?.Value }</li>";
  }
  lblCookieData.Text = cookieData;
}
```

如果你现在运行应用程序并单击新按钮，你会发现 Cookie 数据确实已由浏览器发送，并在服务器端的 `*.aspx` 代码中成功访问，如图 33-8 所示。

![9781484213339_Fig33-08.jpg](img/image02061.jpeg)

图 33-8。运行 `CookieStateApp`

![Image](img/image01664.jpeg) **源代码**  `CookieStateApp` 网站包含在第 33 章子目录中。

## `<sessionState>` 元素的作用

至此，你已经研究了多种记住用户信息的方法。如你所见，视图状态、应用程序、缓存、会话和 Cookie 数据在编程上或多或少以相同的方式（通过类索引器）进行操作。同样如你所见，`Global.asax` 具有允许你拦截和响应 Web 应用程序生命周期中发生的事件的方法。

默认情况下，ASP.NET 会将会话状态存储在进程内。其优点是访问信息的速度尽可能快。然而，缺点是如果此 `AppDomain` 崩溃（无论何种原因），所有用户的状态数据都将被销毁。此外，当你将状态数据存储为进程内的 `*.dll` 时，你将无法与联网的 Web 场进行交互。如果你的 Web 应用程序由单个 Web 服务器托管，这种默认存储模式工作得很好。但正如你可能猜到的，这种模式对于 Web 服务器场来说并不理想，因为会话状态被“困”在给定的 `AppDomain` 中。

### 在 ASP.NET 会话状态服务器中存储会话数据

在 ASP.NET 中，你可以指示运行时将会话状态 `*.dll` 托管在一个名为 ASP.NET 会话状态服务器（`aspnet_state.exe`）的代理进程中。这样做时，你可以将 `*.dll` 从 `aspnet_wp.exe` 卸载到一个唯一的 `*.exe` 中，该 `*.exe` 可以位于 Web 场中的任何机器上。即使你打算在与 Web 服务器相同的机器上运行 `aspnet_state.exe` 进程，你也能获得将状态数据分区到唯一进程中的好处（因为它更持久）。

要使用会话状态服务器，第一步是在目标机器上启动 `aspnet_state.exe` Windows 服务，方法是在开发者命令提示符窗口中键入以下内容（请注意，你需要管理员权限才能执行此操作）：

```
net start aspnet_state
```

或者，你可以使用控制面板的管理工具文件夹中的服务小程序启动 `aspnet_state.exe`，如图 33-9 所示。

![9781484213339_Fig33-09.jpg](img/image02062.jpeg)

图 33-9。使用服务小程序启动 `aspnet_state.exe`

这种方法的关键好处是，你可以使用属性窗口将 `aspnet_state.exe` 配置为在机器启动时自动启动。无论如何，一旦会话状态服务器运行起来，请在 `web.config` 文件中添加以下 `<sessionState>` 元素：

```
<system.web>
  <sessionState
    mode="StateServer"
    stateConnectionString="tcpip=127.0.0.1:42626"
    sqlConnectionString="data source=127.0.0.1;Trusted_Connection=yes"
    cookieless="false"
    timeout="20"
  />
...
</system.web>
```

就是这样！此时，CLR 会将以会话为中心的数据托管在 `aspnet_state.exe` 中。这样，如果托管 Web 应用程序的 `AppDomain` 崩溃，会话数据也会被保留。此外，请注意 `<sessionState>` 元素也支持 `stateConnectionString` 属性。默认的 TCP/IP 地址值（`127.0.0.1`）指向本地机器。如果你希望 .NET 运行时使用位于另一台联网机器上的 `aspnet_state.exe` 服务（再次强调，考虑 Web 场），你可以自由更新此值。

### 在专用数据库中存储会话数据

最后，如果你需要为 Web 应用程序提供最高程度的隔离性和持久性，你可以选择让运行时将所有会话状态数据存储在 Microsoft SQL Server 中。对 `web.config` 文件进行如下适当的更新很简单：

```
<sessionState
  mode="SQLServer"
  stateConnectionString="tcpip=127.0.0.1:42626"
  sqlConnectionString="data source=127.0.0.1;Trusted_Connection=yes"
  cookieless="false"
  timeout="20"
/>
```



1. `Trusted_Connection=yes"   cookieless="false"   timeout="20" />`

然而，在尝试运行关联的 Web 应用程序之前，您需要确保目标机器（由`sqlConnectionString`属性指定）已正确配置。当您安装 .NET Framework 4.6 SDK（或 Visual Studio 本身）时，您将获得两个文件：`InstallSqlState.sql`和`UninstallSqlState.sql`，它们默认位于`C:\Windows\Microsoft.NET\Framework\`*<version>*下。在目标机器上，您必须使用诸如 Microsoft SQL Server Management Studio（随 Microsoft SQL Server 提供）之类的工具运行`InstallSqlState.sql`文件。

运行`InstallSqlState.sql`后，您会发现已创建一个新的 SQL Server 数据库（`ASPState`），其中包含许多由 ASP.NET 运行时调用的存储过程，以及一组用于存储会话数据本身的表。（此外，`tempdb`数据库也已更新，包含一组用于交换目的的表。）正如您所料，将 Web 应用程序配置为在 SQL Server 中存储会话数据是所有可能选项中最慢的。其好处是用户数据尽可能持久（即使 Web 服务器重启）。

![Image](img/image01664.jpeg) **注意**：如果您使用 ASP.NET 会话状态服务器或 SQL Server 来存储会话数据，您必须确保放置在`HttpSessionState`对象中的任何自定义类型都已使用`[Serializable]`属性进行标记。

## 介绍 ASP.NET Profile API

到目前为止，您已经学习了多种允许您记住用户级别和应用程序级别数据片段的技术。然而，许多网站需要能够在会话之间持久化用户信息。例如，您可能需要让用户能够在您的网站上建立帐户。您可能需要跨会话持久化`ShoppingCart`类的实例（用于在线购物网站）。或者，您可能需要持久化基本的用户偏好（主题等）。

虽然您可以构建一个自定义数据库（包含多个存储过程）来保存此类信息，但您还需要构建一个自定义代码库来与这些数据库对象交互。这不一定是一项复杂的任务，但关键是*您*是负责构建此类基础设施的人。

为了简化问题，ASP.NET 为此目的附带了一个开箱即用的用户配置文件管理 API 和数据库系统。除了提供必要的基础设施外，Profile API 还允许您直接在`web.config`文件中定义要持久化的数据（为了简化）；但是，您也可以持久化任何`[Serializable]`类型。在我们过于深入之前，让我们先看看 Profile API 将把指定的数据存储在哪里。

### ASPNETDB.mdf 数据库

每个使用 Visual Studio 构建的 ASP.NET 网站都可以支持一个`App_Data`子目录。默认情况下，Profile API（以及其他服务，例如本文未讨论的 ASP.NET 角色成员资格 API）被配置为使用位于`App_Data`文件夹中的名为`ASPNETDB.mdf`的本地 SQL Server 数据库。此默认行为是由于您机器上当前 .NET 安装的`machine.config`文件中的设置所致。实际上，当您的代码库使用任何需要`App_Data`文件夹的 ASP.NET 服务时，如果`ASPNETDB.mdf`数据文件尚不存在，则会自动创建它。

如果您希望 ASP.NET 运行时与位于另一台网络机器上的`ASPNETDB.mdf`文件通信，或者您更愿意将此数据库安装在 SQL Server 7.0（或更高版本）的实例上，您将需要使用`aspnet_regsql.exe`命令行工具手动构建`ASPNETDB.mdf`。像任何优秀的命令行工具一样，`aspnet_regsql.exe`提供了许多选项；但是，如果您（从开发者命令提示符窗口）不带任何参数运行该工具，如下所示：

```
aspnet_regsql
```

您将启动一个基于 GUI 的向导，该向导将引导您完成在您选择的机器（和 SQL Server 版本）上创建和安装`ASPNETDB.mdf`的过程。

现在，假设您的站点没有使用`App_Data`文件夹下的数据库本地副本，最后一步是更新您的`web.config`文件，以指向您`ASPNETDB.mdf`的唯一位置。假设您已将`ASPNETDB.mdf`安装在一台名为`ProductionServer`的机器上。以下（部分）`machine.config`文件将指示 Profile API 在其默认位置找到必要的数据库项（您可以添加自定义的`web.config`来更改这些默认值）：

```
<configuration>
  <connectionStrings>
    <add name="LocalSqlServer"
         connectionString ="Data Source=ProductionServer;Integrated
         Security=SSPI;Initial Catalog=aspnetdb;"
         providerName="System.Data.SqlClient"/>
  </connectionStrings>
  <system.web>
    <profile>
      <providers>
        <clear/>
        <add name="AspNetSqlProfileProvider"
             connectionStringName="LocalSqlServer"
             applicationName="/"
             type="System.Web.Profile.SqlProfileProvider, System.Web,
             Version=4.0.0.0,
             Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" />
      </providers>
    </profile>
  </system.web>
</configuration>
```

像大多数`*.config`文件一样，这看起来比实际情况复杂得多。基本上，您正在定义一个包含必要数据的`<connectionString>`元素，然后是一个名为`SqlProfileProvider`的实例（这是默认提供程序，无论`ASPNETDB.mdf`的物理位置如何，都会使用它）。

![Image](img/image01664.jpeg) **注意**：为简单起见，我将假设您将使用位于 Web 应用程序`App_Data`子目录中的自动生成的`ASPNETDB.mdf`数据库。

### 在 web.config 中定义用户配置文件

如前所述，用户配置文件是在`web.config`文件中定义的。这种方法真正巧妙之处在于，您可以使用代码文件中继承的`Profile`属性以强类型方式与此配置文件交互。为了说明这一点，创建一个名为`FunWithProfiles`的新空 Web 站点，添加一个新的`*.aspx`文件，然后打开您的`web.config`文件进行编辑。

目标是创建一个配置文件，用于模拟会话中用户的家庭地址，以及他们在此站点上发帖的总次数。毫不奇怪，配置文件数据是在`<profile>`元素中使用一组名称/数据类型对定义的。考虑以下在`<system.web>`元素范围内创建的配置文件：

```
<profile>
  <properties>
   <add name="StreetAddress" type="System.String" />
   <add name="City" type="System.String" />
   <add name="State" type="System.String" />
   <add name="TotalPost" type="System.Int32" />
  </properties>
</profile>
```

在这里，您为配置文件中的每个项目指定了一个名称和 CLR 数据类型（当然，您可以添加其他项目，如邮政编码、姓名等，但我相信您明白我的意思）。严格来说，`type`属性是可选的；但是，默认值是`System.String`。在配置文件条目中还可以指定许多其他属性，以进一步限定此信息应如何在`ASPNETDB.mdf`中持久化。表 33-4 说明了一些核心属性。

表 33-4. 配置文件数据的选择属性

| 属性 | 示例值 | 含义 |
| --- | --- | --- |
| `allowAnonymous` | True &#124; False | 限制或允许匿名访问此值。如果设置为`false`，匿名用户将无法访问此配置文件值。 |
| `defaultValue` | String | 如果属性尚未显式设置，则返回的值。 |



| | `Name` | `String` | 此属性的唯一标识符。 |
| | `Provider` | `String` | 用于管理此值的提供程序。它会覆盖 `web.config` 或 `machine.config` 中的 `defaultProvider` 设置。 |
| | `readOnly` | `True` &#124; `False` | 限制或允许写入访问。默认值为 `false`（即非只读）。 |
| | `serializeAs` | `String` &#124; `XML` &#124; `Binary` | 在数据存储中持久化时的值格式。 |
| | `type` | `Primitive` &#124; `User-defined type` | .NET 基元类型或类。类名必须完全限定（例如 `MyApp.UserData.ColorPrefs`）。 |

在修改当前配置文件时，您将看到其中一些属性的实际应用。现在，让我们看看如何从页面中以编程方式访问这些数据。

## 以编程方式访问配置文件数据

回顾一下，ASP.NET 配置文件 API 的整个目的是自动化向专用数据库写入数据（以及从专用数据库读取数据）的过程。要亲自测试这一点，请使用一组 `TextBox`（以及描述性的 `Label`）更新 `Default.aspx` 文件的 UI，以收集用户的街道地址、城市和州。此外，添加一个 `Button`（命名为 `btnSubmit`）和一个最终的 `Label`（命名为 `lblUserData`）来显示持久化的数据，如图 33-10 所示。

![9781484213339_Fig33-10.jpg](img/image02063.jpeg)

图 33-10. FunWithProfiles 的 `Default.aspx` 页面 UI

现在，在按钮的 `Click` 事件处理程序中，使用继承的 `Profile` 属性，根据用户在相关 `TextBox` 中输入的内容来持久化每个配置文件数据点。将每条数据持久化到 `ASPNETDB.mdf` 后，再从数据库中读取每条数据，并将其格式化为一个 `string`，显示在 `lblUserData Label` 类型上。最后，处理页面的 `Load` 事件，并在 `Label` 类型上显示相同的信息。这样，当用户访问页面时，他们就能看到当前的设置。以下是完整的代码文件：

```csharp
public partial class _Default : System.Web.UI.Page 
{
    protected void Page_Load(object sender, EventArgs e) 
    {
        GetUserAddress();
    }

    protected void btnSubmit_Click(object sender, EventArgs e) 
    {
        // 数据库写入操作在此进行！
        Profile.StreetAddress = txtStreetAddress.Text;
        Profile.City = txtCity.Text;
        Profile.State = txtState.Text;

        // 从数据库获取设置。
        GetUserAddress();
    }

    private void GetUserAddress() 
    {
        // 数据库读取操作在此进行！
        lblUserData.Text = $"您居住在此处：{Profile.StreetAddress}, {Profile.City}, {Profile.State}";
    }
}
```

现在，如果您运行此页面，您会注意到首次请求 `Default.aspx` 时有较长的延迟。原因是 `ASPNETDB.mdf` 文件正在动态创建并放置在您的 `App_Data` 文件夹中（您可以通过刷新解决方案资源管理器窗口并查看 `App_Data` 文件夹来自行验证）。

您还会发现，首次访问此页面时，`lblUserData Label` 不会显示任何配置文件数据，因为您尚未将数据输入到 `ASPNETDB.mdf` 的正确表中。在您向 `TextBox` 控件输入值并回发到服务器后，此 `Label` 将显示持久化后的数据。

现在来看这项技术真正有趣的一面：如果您关闭浏览器并重新运行您的网站，您会发现之前输入的配置文件数据确实已被持久化，因为 `Label` 显示了正确的信息。这自然引出一个问题：系统是如何记住您的？

在此示例中，配置文件 API 使用了您的 Windows 网络标识，该标识是通过您当前的计算机凭据获取的。但是，当您构建公共网站（用户不属于某个特定域）时，请放心，配置文件 API 与 ASP.NET 的基于表单的身份验证模型集成，并且还支持“匿名配置文件”的概念，这允许您为当前在您的网站上没有活动标识的用户持久化配置文件数据。

![Image](img/image01664.jpeg) **注意** 本书此版本不涉及 ASP.NET 安全主题（例如基于表单的身份验证或匿名配置文件）。详情请参阅 .NET Framework 4.6 SDK 文档。

## 对配置文件数据进行分组并持久化自定义对象

最后，让我们看看如何在 `web.config` 文件中定义配置文件数据。当前的配置文件简单地定义了四个数据点，它们直接从配置文件类型中公开。当您构建更复杂的配置文件时，将相关数据分组到一个唯一名称下会很有帮助。请考虑以下更新：

```xml
<profile>
  <properties>
    <group name="Address">
      <add name="StreetAddress" type="String" />
      <add name="City" type="String" />
      <add name="State" type="String" />
    </group>
    <add name="TotalPost" type="Integer" />
  </properties>
</profile>
```

这次，您定义了一个名为 `Address` 的自定义组，用于公开用户的街道地址、城市和州。要在页面中访问这些数据，您现在需要更新代码库，通过指定 `Profile.Address` 来获取每个子项。例如，以下是更新后的 `GetUserAddress()` 方法（`Button` 的 `Click` 事件处理程序也需要以类似方式更新）：

```csharp
private void GetUserAddress() 
{
    // 数据库读取操作在此进行！
    lblUserData.Text = $"您居住在此处：{Profile.Address.StreetAddress}, {Profile.Address.City}, " +
                       $"{Profile.Address.State}";
}
```

在运行此示例之前，您需要从 `App_Data` 文件夹中删除 `ASPNETDB.mdf`，以确保数据库架构被刷新。完成此操作后，您应该能够无错误地运行您的网站示例。

![Image](img/image01664.jpeg) **注意** 一个配置文件可以根据需要包含任意多个组。只需在 `<properties>` 范围内定义多个 `<group>` 元素即可。

最后，值得指出的是，配置文件还可以将自定义对象持久化到 `ASPNETDB.mdf` 或从中获取。为了说明这一点，假设您想构建一个自定义类（或结构）来表示用户的地址数据。配置文件 API 唯一的要求是该类型必须使用 `[Serializable]` 属性进行标记，如下所示：

```csharp
[Serializable]
public class UserAddress 
{
    public string Street = string.Empty;
    public string City = string.Empty;
    public string State = string.Empty;
}
```

有了这个类，您的配置文件定义现在可以更新如下（注意我移除了自定义组，尽管这不是强制性的）：

```xml
<profile>
  <properties>
    <add name="AddressInfo" type="UserAddress" serializeAs="Binary"/>
    <add name="TotalPost" type="Integer" />
  </properties>
</profile>
```

请注意，当您向配置文件添加 `[Serializable]` 类型时，`type` 属性是被持久化类型的完全限定名称。正如您将从 Visual Studio IntelliSense 中看到的，您的核心选择是二进制、XML 或字符串数据。现在您将街道地址信息作为自定义类类型捕获，您需要（再次）按如下方式更新您的代码库：

```csharp
private void GetUserAddress() 
{
    // 数据库读取操作在此进行！
    lblUserData.Text = $"您居住在此处：{Profile.AddressInfo.Street}, {Profile.AddressInfo.City}, " +
                       $"{Profile.AddressInfo.State}";
}
```

可以肯定的是，配置文件 API 的内容远比我在此处所能涵盖的要多。例如，`Profile` 属性实际上封装了一个名为 `ProfileCommon` 的类型。使用此类型，您可以以编程方式获取给定用户的所有信息，删除（或添加）`ASPNETDB.mdf` 中的配置文件，更新配置文件的各个方面，等等。



