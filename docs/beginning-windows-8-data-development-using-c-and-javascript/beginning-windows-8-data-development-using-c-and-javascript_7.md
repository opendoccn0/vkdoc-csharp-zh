# 7. ASP.NET Web API

摘要

在最后三章中，我们了解了一些可用于本地存储数据的本地存储选项，并构建了最适合本地存储数据的应用。在许多情况下，尤其是在构建业务线 (LOB) 应用程序时，本地存储数据并非最佳选择。有时，我们的应用需要与存储在数据库服务器（如 SQL Server、Oracle 等）中的大量数据进行交互。目前，我们还没有类似于 WinRT 中 ADO.NET 的必要 API 来直接与数据库通信，因此我们需要构建一个服务器端异步/服务基础设施，通过连接到数据库来公开数据，然后 Windows 8 应用可以消费这些数据。

在最后三章中，我们了解了一些可用于本地存储数据的本地存储选项，并构建了最适合本地存储数据的应用。在许多情况下，尤其是在构建业务线 (LOB) 应用程序时，本地存储数据并非最佳选择。有时，我们的应用需要与存储在数据库服务器（如 SQL Server、Oracle 等）中的大量数据进行交互。目前，我们还没有类似于 WinRT 中 ADO.NET 的必要 API 来直接与数据库通信，因此我们需要构建一个服务器端异步/服务基础设施，通过连接到数据库来公开数据，然后 Windows 8 应用可以消费这些数据。

在接下来的三章中，我们将学习一些可用于在 Windows 8 应用中存储或检索数据的服务基础设施。首先，在本章中，我们将学习如何设置一个 CRUD ASP.NET Web API Rest 服务，并通过构建一个派对策划者应用，从 Windows 应用商店 JavaScript 应用消费此服务。

## ASP.NET Web API 简介

ASP.NET Web API 随 ASP.NET MVC 4.0 和 .NET 4.5 引入，是 ASP.NET 堆栈的新增功能，允许您创建 RESTful 和 AJAX API，从而构建基于 Web 或 HTTP 的客户端或服务器端点。

### 为什么应该使用 Web API？

ASP.NET Web API 是微软对现代编程环境的回应，用于构建可以被大多数客户端轻松消费的服务层。Web API 是构建纯基于 HTTP 的服务的理想平台，在构建多平台应用程序（如桌面应用程序、HTML5、iOS、Android、Windows 8 和 Windows Phone 的应用）时非常有用，因为所有这些客户端都可以发出 GET、PUT、POST 和 DELETE 请求并获取 Web API 响应。

## 构建派对策划者 Windows 8 应用

组织派对是一项繁琐的工作，涉及大量规划，例如创建宾客名单、制定购物清单等。有了我们的派对策划者 Windows 8 应用，我们不再需要将这些清单写在纸上。此应用将通过维护宾客名单和派对用品记录来帮助管理和跟踪各种派对。我们使用 HTML5 和 JavaScript 创建此应用，并以 SQL Server 作为数据库。我们还使用 ASP.NET Web API 为 HTML 客户端和 SQL Server 之间的数据交互构建一个服务层。EntityFramework Code First 将用作数据访问层。

### 开始

首先，让我们创建一个新的 Windows 应用商店空白应用 (JavaScript) 项目，并将项目命名为 `PartyPlanner.App`，解决方案命名为 `PartyPlanner`。我们向项目添加两个新页面：`home.html` 和 `manageparty.html`。接下来，我们向解决方案添加一个新的 Visual C# ASP.NET MVC 4 Web 应用程序（参见图 7-1），并将其命名为 `PartyPlanner.Web`。

![A978-1-4302-4993-1_7_Fig1_HTML.jpg](img/A978-1-4302-4993-1_7_Fig1_HTML.jpg)

图 7-1. 用于添加新 ASP.NET MVC 4 应用程序的 Visual Studio 模板

在“新建 ASP.NET MVC 4 项目”对话框（参见图 7-2）中，选择“Web API”，然后单击“确定”将 PartyPlanner.Web 项目添加到解决方案中。

![A978-1-4302-4993-1_7_Fig2_HTML.jpg](img/A978-1-4302-4993-1_7_Fig2_HTML.jpg)

图 7-2. 选择 WebAPI 模板作为项目模板

这会将必要的文件和 DLL 引用添加到 PartyPlanner.Web 项目。添加完成后，PartyPlanner 解决方案将如图 7-3 所示。

![A978-1-4302-4993-1_7_Fig3_HTML.jpg](img/A978-1-4302-4993-1_7_Fig3_HTML.jpg)

图 7-3. 派对策划者项目结构

### 创建数据库表

派对策划者应用的主要功能是帮助跟踪派对的购物清单和宾客名单。为此，我们使用 EntityFramework Code First 方法创建三个 SQL Server 数据库表。

*   Party：存储派对详情。
*   Guest：存储派对的宾客名单。
*   ShoppingItem：存储需要为派对购买的物品清单。

EntityFramework Code First

EntityFramework Code First 随 EntityFramework 引入。这启用了一种以代码为中心的方法来构建模型，而不是使用设计器或 XML 映射文件。以下是使用 Code First 的一些优点。

*   它使用 POCO（普通旧 CLR 对象）类定义对象模型，没有基类或属性，因此无需处理自动生成的代码。
*   它支持无需复杂配置的数据持久化。
*   它很简单，因为没有需要更新或维护的 edmx 模型。
*   Code-First 处理数据库模式的创建和修改，使得数据库只是没有逻辑的存储。

要启用 EntityFramework，我们使用 NuGet 包在项目中引用该库，如图 7-4 所示，同时引用 JSON.NET。

![A978-1-4302-4993-1_7_Fig4_HTML.jpg](img/A978-1-4302-4993-1_7_Fig4_HTML.jpg)

图 7-4. 使用 NuGet 包添加对 EntityFramework 的引用

接下来，我们将文件 `PartyPlanner.cs` 添加到 `PartyPlanner.Web` 项目的 `Models` 文件夹中。此文件包含三个 POCO 类，分别代表三个数据库表：Party、Guest 和 ShoppingItem，如清单 7-1 所示。

清单 7-1. PartyPlanner EntityFrame 类

`namespace PartyPlanner.Models`
`{`
    `public class Party`
    `{`
        `public int PartyID { get; set; }`
        `public string PartyName { get; set; }`
        `public string DateTime { get; set; }`
        `public bool Completed { get; set; }`
        `public virtual ICollection<Guest> Guests { get; set; }`
        `public virtual ICollection<ShoppingItem> ShoppingList { get; set; }`
    `}`
    `public class Guest`
    `{`
        `public int GuestID { get; set; }`
        `public string FamilyName { get; set; }`
        `public int NumberOfPeople { get; set; }`
        `[JsonIgnore]`
        `public Party Party { get; set; }`
    `}`
    `public class ShoppingItem`
    `{`
        `public int ShoppingItemID { get; set; }`
        `public string ItemName { get; set; }`
        `public int Quantity { get; set; }`
        `[JsonIgnore]`
        `public Party Party { get; set; }`
    `}`
`}`

这些是充当表示数据的模型对象的实体类；它们非常简单，不依赖于 EntityFramework。这些类的属性代表数据库表的列，分为两种类型：标量属性（如 `PartyName`、`ItemName`）和导航属性（如 `Guests` 和 `ShoppingList`），用于查找类之间的关系。

我们将 virtual 关键字添加到导航属性，以启用实体框架的延迟加载功能。延迟加载，也称为延迟加载，是一个术语，用于仅在尝试访问该属性时才加载依赖对象。最后，我们使用 JSON.NET（`Newtonsoft.Json` 命名空间）的一部分 `JsonIgnoreAttribute` 来忽略 `ShoppingItem` 类中的 `Party` 属性，使其不被序列化。JSON.NET 具有一系列内置选项，可以微调从序列化对象写入的内容。

注意 JSON.NET 是 .NET Framework 的一个流行的高性能 JSON 框架，具有一系列内置选项，可以微调从序列化对象写入的内容。请访问 [`www.json.net`](http://www.json.net/) 了解更多关于 JSON.NET 的信息。

### Web API 控制器

模型就位后，接下来我们向项目添加一个 ASP.NET Web API 控制器 `PartyPlannerController`。此控制器处理来自客户端的 HTTP 请求。要添加控制器，请在解决方案资源管理器中右键单击 Controllers 文件夹，然后选择“添加”上下文菜单和“控制器”以打开“添加控制器”向导。设置选项，如图 7-5 所示。

注意 在添加控制器之前构建项目，以便 PartyPlanner 模型显示在“添加控制器”向导中。

![A978-1-4302-4993-1_7_Fig5_HTML.jpg](img/A978-1-4302-4993-1_7_Fig5_HTML.jpg)

图 7-5. 用于从模型创建 WebAPI 控制器的控制器模板

单击“添加”后，系统会提示您输入新数据上下文的名称，如图 7-6 所示。输入名称后，Visual Studio 控制器模板会创建两个类：`PartyPlannerController` 和 `PartyPlannerContext`。

![A978-1-4302-4993-1_7_Fig6_HTML.jpg](img/A978-1-4302-4993-1_7_Fig6_HTML.jpg)

图 7-6. 用于输入数据上下文类名称的输入窗口

控制器模板还将更新 `Web.config`（参见清单 7-2），添加一个 `connectionString`，将 `PartyPlannerContext` 指向一个名为 `PartyPlannerContext` 的 LocalDB 数据库。

清单 7-2. 更新了连接字符串的 Web.config 文件

  `<connectionStrings>`
    `<add name="PartyPlannerContext"`
        `connectionString="Data Source=(localdb)\v11.0; Initial Catalog=PartyPlannerContext-20130115012310; Integrated Security=True; MultipleActiveResultSets=True; AttachDbFilename=|DataDirectory|PartyPlannerContext-20130115012310.mdf"`
      `providerName="System.Data.SqlClient" />`
  `</connectionStrings>`

### 添加控制器

生成的 `PartyPlannerController` 派生自基类 `ApiController`，而不是标准的 MVC 控制器基类。此控制器具有执行基本 CRUD 操作的必要方法。

HTTP/1.1 协议定义了一组常见的方法，如 GET、POST、PUT 和 DELETE，对于这些方法中的每一个，ASP.NET Web API 框架通过查阅路由表来决定哪个控制器接收请求。在我们的例子中，我们使用默认路由，该路由在 `global.asax` 页面中映射如下。

*   GET /api/GetParties：获取所有派对的列表。
*   GET /api/GetParty /id：按 ID 获取派对。
*   PUT /api/PartyPlanner/id：更新一个派对。
*   POST /api/PartyPlanner：创建一个新派对。
*   DELETE /api/PartyPlanner/id：删除一个派对。

由于此代码仅足以从 Party 表存储和检索信息，我们将在本章后面部分在此控制器中包含其他方法，以存储和检索 Guest 和 ShoppingList 信息以及派对信息。不过，目前清单 7-3 显示了模板生成的代码。

清单 7-3. 由控制器模板生成的 PartyPlannerController 代码

 `public class PartyPlannerController : ApiController`
`{`
    `private PartyPlannerContext db = new PartyPlannerContext();`
    `// GET api/PartyPlanner`
    `public IEnumerable<Party> GetParties()`
    `{`
        `return db.Parties.AsEnumerable();`
    `}`
    `// GET api/PartyPlanner/5`
    `public Party GetParty(int id)`
    `{`
        `Party party = db.Parties.Find(id);`
        `if (party == null)`
        `{`
            `throw new HttpResponseException(Request.CreateResponse(HttpStatusCode.NotFound));`
        `}`
        `return party;`
    `}`
    `// PUT api/PartyPlanner/5`
    `public HttpResponseMessage PutParty(int id, Party party)`
    `{`
        `if (ModelState.IsValid && id == party.PartyID)`
        `{`
            `db.Entry(party).State = EntityState.Modified;`
            `try`
            `{`
                `db.SaveChanges();`
            `}`
            `catch (DbUpdateConcurrencyException)`
            `{`
                `return Request.CreateResponse(HttpStatusCode.NotFound);`
            `}`
            `return Request.CreateResponse(HttpStatusCode.OK);`
        `}`
        `else`
        `{`
            `return Request.CreateResponse(HttpStatusCode.BadRequest);`
        `}`
    `}`
    `// POST api/PartyPlanner`
    `public HttpResponseMessage PostParty(Party party)`
    `{`
        `if (ModelState.IsValid)`
        `{`
            `db.Parties.Add(party);`
            `db.SaveChanges();`
            `HttpResponseMessage response = Request.CreateResponse(HttpStatusCode.Created, party);`
            `response.Headers.Location = new Uri(Url.Link("DefaultApi", new { id = party.PartyID }));`
            `return response;`
        `}`
        `else`
        `{`
            `return Request.CreateResponse(HttpStatusCode.BadRequest);`
        `}`
    `}`
    `// DELETE api/PartyPlanner/5`
    `public HttpResponseMessage DeleteParty(int id)`
    `{`
        `Party party = db.Parties.Find(id);`
        `if (party == null)`
        `{`
            `return Request.CreateResponse(HttpStatusCode.NotFound);`
        `}`
        `db.Parties.Remove(party);`
        `try`
        `{`
           `db.SaveChanges();`
        `}`
        `catch (DbUpdateConcurrencyException)`
        `{`
           `return Request.CreateResponse(HttpStatusCode.NotFound);`
        `}`
        `return Request.CreateResponse(HttpStatusCode.OK, party);`
    `}`
    `protected override void Dispose(bool disposing)`
    `{`
        `db.Dispose();`
        `base.Dispose(disposing);`
    `}`
`}`

### 添加 DataContext

模板还创建了一个 DataContext `PartyPlannerContext`，如清单 7-4 所示，它派生自 EntityFramework 基类型 `DbContext`。`DbContext` 使用实体类模式自动生成数据库，并且还表示与数据库的会话，允许查询数据库。上下文包含一个属性 `DbSet`，它表示我们模型中的 POCO 类型 Party。

清单 7-4. 由控制器模板创建的 PartyPlannerContext

`public class PartyPlannerContext : DbContext`
`{`
    `public PartyPlannerContext() : base("name=PartyPlannerContext")`
    `{`
    `}`
    `public DbSet<Party> Parties { get; set; }`
`}`

服务层就位后，我们可以通过构建派对策划者应用将其与 Windows 8 应用集成。

如前所述，派对策划者应用有两个页面：`home.html` 和 `manageparty.html`。

### 设计应用起始页

`Home.html` 是此应用的起始页面。它使用 `WinJS.UI.ListView` 元素，通过绑定到 `Home.js` 中的集合，在网格布局中显示派对，如图 7-7 所示。我们还定义了一个项目模板，其中包含用于显示每个派对详细信息的标记。此页面还有一个应用栏按钮，允许我们创建新派对（参见清单 7-5）。

![A978-1-4302-4993-1_7_Fig7_HTML.jpg](img/A978-1-4302-4993-1_7_Fig7_HTML.jpg)

图 7-7. home.html 显示派对列表

注意 我们删除了 `default.html` 页面，并通过更新 `package.appmanifest` 的“应用程序 UI”部分下的起始页面，将 `home.html` 设为默认起始页面。

清单 7-5. 带有 ListView 和应用栏按钮的 home.html

`<!DOCTYPE html>`
`<html>`
`<head>`
    `<meta charset="utf-8" />`
    `<title>homePage</title>`
    `<!-- WinJS 引用 -->`
    `<link href="//Microsoft.WinJS.1.0/css/ui-dark.css" rel="stylesheet" />`
    `<script src="//Microsoft.WinJS.1.0/js/base.js"></script>`
    `<script src="//Microsoft.WinJS.1.0/js/ui.js"></script>`
    `<link href="/css/default.css" rel="stylesheet" />`
    `<link href="/pages/home/home.css" rel="stylesheet" />`
    `<script src="/pages/home/home.js"></script>`
`</head>`
`<body>`
    `<!--ListView 项目模板-->`
     `<div id="dbItemtemplate"`
        `class="itemtemplate"`
        `data-win-control="WinJS.Binding.Template">`
        `<div class="item">`
            `<div class="item-content">`
                `<h2`
                 `class="item-title win-type-x-small win-type-ellipsis"`
                         `data-win-bind="innerHTML: PartyName" />`
                `<h4`
                  `class="item-subtitle win-type-x-small win-type-ellipsis"`
                  `data-win-bind="innerHTML: DateTime"></h4>`
            `</div>`
        `</div>`
    `</div>`
    `<!-- 将被加载和显示的内容。 -->`
    `<div class="fragment homepage">`
        `<header`
        `aria-label="Header content"`
        `role="banner">`
            `<button`
        `class="win-backbutton"`
        `aria-label="Back"`
        `disabled`
        `type="button"></button>`
            `<h1 class="titlearea win-type-ellipsis">`
                `<span class="pagetitle">派对策划者</span>`
            `</h1>`
        `</header>`
        `<section aria-label="Main content" role="main">`
            `<div id="listView"`
        `class="resultslist win-selectionstylefilled"`
        `aria-label="我的派对"`
                `data-win-control="WinJS.UI.ListView"`
        `data-win-options="{`
                `itemTemplate: select('#dbItemtemplate'),`
                 `}">`
            `}"></div>`
        `</section>`
    `</div>`
     `<!--应用栏-->`
    `<div`
        `data-win-control="WinJS.UI.AppBar"`
        `class="appBar"`
        `id="appBar">`
        `<button`
        `data-win-control="WinJS.UI.AppBarCommand"`
        `data-win-options="{id:'newButton', label:'新派对', icon:'add',section:'global'}">`
        `</button>`
    `</div>`
`</body>`
`</html>`

### Home.js

`Home.js` 是 `home.html` 页面的 JavaScript 文件，此文件中的大部分活动发生在页面就绪函数中。在此函数内部，我们使用 `WinJS.xhr` 函数调用 `PartyPlanner` 服务的 `GetParties`。`WinJS.xhr` 抽象了 `XMLHttpRequest` 的所有复杂性，并提供了一个简单的接口，该接口使用 Promises 来处理异步响应。`GetParties` 以 JSON 格式返回 HTTP 响应，然后将其解析为 JSON 对象。此 JSON 对象随后被绑定到 ListView。此页面还有一个 `itemInvoked` 函数，该函数附加到 `ListView`，并在从 `ListView` 中选择一个项目时被调用。一旦被调用，此函数使用 `WinJS.Navigation.navigate` 函数导航到 `manageParty.html`。此函数将详情页面位置和所选的 `Party` 对象作为参数（参见清单 7-6）。

清单 7-6. Home.js 通过调用 ASP.NET Web API 服务获取派对列表

`(function () {`
     `"use strict";`
     `var partiesLV;`
     `WinJS.UI.Pages.define("/pages/home/home.html", {`
        `ready: function (element, options) {`
            `partiesLV = document.getElementById('listView').winControl;`
            `partiesLV.oniteminvoked = this._itemInvoked;`
            `partiesLV.element.focus();`
            `document.getElementById("newButton")`
               `.addEventListener("click", doClickNew, false);`
            `//将以下 URL 的端口更新为 Visual Studio 分配的端口`
            `var createurl = "` [`http://localhost:21962/api/PartyPlanner/`](http://localhost:21962/api/PartyPlanner/) `";`
            `WinJS.xhr({`
                `type: "GET",`
                `url: createurl,`
                `headers: { "Content-type": "application/json; charset=utf-8" }`
            `}).then(success, error);`
        `}, _itemInvoked: function (args) {`
            `args.detail.itemPromise.done(function itemInvoked(item) {`
                `//在 ListItem 点击时导航到 manageparty.html`
                `WinJS.Navigation.navigate("/pages/manageparty/manageparty.html", { partyDetail: item.data });`
            `});`
        `}`
    `});`
    `function success(arg) {`
        `//HTTP 响应绑定到 ListView`
        `var parties = [];`
        `parties = JSON.parse(arg.responseText);`
        `partiesLV.itemDataSource = new WinJS.Binding.List(parties).dataSource;`
    `}`
    `function error(arg) {`
        `//显示错误`
    `}`
    `function doClickNew() {`
        `//应用栏按钮点击`
        `WinJS.Navigation.navigate("/pages/manageparty/manageparty.html", null);`
    `}`
`})();`

### 检索派对列表

如清单 7-6 所示，为了在主页上显示派对列表，我们调用位于 `PartyPlannerController` 中的 `GetParties` 方法。当第一次调用此方法时，EntityFramework Code First 使用一组约定来确定模式，并创建数据库以及必要的表和表之间的参照完整性。它使用来自 `Web.config` 文件的数据库连接信息。创建完成后，我们将能够在 VS.NET SQL Server 对象资源管理器（按 Ctrl + \、Ctrl + S）中看到该数据库，如图 7-8 所示。

![A978-1-4302-4993-1_7_Fig8_HTML.jpg](img/A978-1-4302-4993-1_7_Fig8_HTML.jpg)

图 7-8. 使用 EntityFramework Code First 创建的数据库

`PartyPlannerController` 中为 `GetParties` 生成的默认代码（参见清单 7-3）只会返回 Party 实体，而不会获取每个派对的相关实体，如 Guests 和 ShoppingList。为了获取这些，我们添加了三行代码，如清单 7-7 所示。

清单 7-7. GetParties 包含 Guests 和 ShoppingList

`public IEnumerable<Party> GetParties()`
`{`
    `db.Configuration.LazyLoadingEnabled = false;`
    `return db.Parties.Include(g => g.Guests)`
                        `.Include(s => s.ShoppingList)`
                        `.AsEnumerable();`
`}`

首先，我们禁用延迟加载选项，然后使用 EntityFramework 的 `Include` 方法包含那些必须与 Party 实体一起返回的实体。

### 设计管理派对的页面

`manageparty.html` 页面有助于创建新派对或更新现有派对。它也可以用于向现有派对添加新宾客或购物项目。此页面有两个部分（参见清单 7-8）：左侧是我们放置用于创建派对的 HTML 元素的地方，这些 HTML 元素使用 `WinJS` 的 `data-win-bind` 属性绑定到 `Party` 对象的属性。右侧我们有两个 ListView 控件，一个在另一个下面，用于显示宾客和购物项目。在页面底部，我们有两个应用栏按钮，点击后会显示两个不同的 Flyout UI：一个用于添加宾客，另一个用于向购物清单添加项目。

清单 7-8. 带有左右列的 manageparty.html

`<body>`
    `<!--ShoppingItem ListView 的项目模板-->`
    `<div id="shoppingTemplate" data-win-control="WinJS.Binding.Template">`
         `<div class="item">`
            `<div class="item-content">`
                `<h2`
         `class="item-title win-type-x-small win-type-ellipsis"`
         `data-win-bind="innerHTML: ItemName"></h2>`
                `<h4`
         `class="item-subtitle-shoppingitem win-type-x-small win-type-ellipsis"`
         `data-win-bind="innerHTML: Quantity"></h4>`
            `</div>`
         `</div>`
    `</div>`
    `<!--Guest ListView 的项目模板-->`
    `<div id="guestTemplate" data-win-control="WinJS.Binding.Template">`
         `<div class="item">`
            `<div class="item-content">`
                `<h2`
         `class="item-title win-type-x-small win-type-ellipsis"`
         `data-win-bind="innerHTML: FamilyName"></h2>`
                `<h4`
         `class="item-subtitle-guests win-type-x-small win-type-ellipsis"`
         `data-win-bind="innerHTML: NumberOfPeople"></h4>`
            `</div>`
         `</div>`
    `</div>`
    `<div class="manageparty fragment">`
         `<header aria-label="Header content" role="banner">`
            `<button`
         `class="win-backbutton"`
         `aria-label="Back"`
         `disabled`
         `type="button"></button>`
            `<h1 class="titlearea win-type-ellipsis">`
                `<span class="pagetitle">添加/编辑派对详情</span>`
            `</h1>`
         `</header>`
         `<section aria-label="Main content" role="main">`
            `<!—左侧 - 派对 HTML 元素-->`
            `<div id="divDetail" class="leftColumn">`
                `<label for="partyName">派对名称</label>`
                `<input`
                     `type="text"`
             `id="partyName"`
             `name="partyName"`
             `data-win-bind="value: PartyName Binding.Mode.twoway">`
        `<br />`
                `<label for="datetime">日期时间：</label>`
                `<input`
                `type="text"`
                        `id="datetime"`
                        `name="datetime"`
                        `data-win-bind="value: DateTime Binding.Mode.twoway">`
         `<br />`
                `<label for="completed">已完成？</label>`
                `<input`
        `type="checkbox"`
        `id="completed"`
        `name="completed"`
        `class="boxes"`
        `data-win-bind="checked: Completed Binding.Mode.twoway" />`
        `<br />`
               `<input`
               `type="button"`
               `name="saveParty"`
               `id="saveParty"`
               `value="保存派对详情" />`
            `</div>`
            `<!--右侧-->`
            `<div class="rightColumn">`
                `<h2>宾客名单</h2>`
                `<div class="item">`
                `<label class="labelMessage" id="lblGuestMessage"/> </div>`
               `<div`
               `id="guestListView"`
               `data-win-control="WinJS.UI.ListView"`
               `data-win-options="{itemTemplate:select('#guestTemplate')}">`
               `</div>`
               `<br />`
               `<h2>购物清单</h2>`
               `<div class="item"> <label class="labelMessage" id="lblItemMessage"/></div>`
               `<div`
               `id="shoppingListView"`
               `data-win-control="WinJS.UI.ListView"`
               `data-win-options="{itemTemplate:select('#shoppingTemplate')}">`
               `</div>`
            `</div>`
            `<!--购物 Flyout UI-->`
            `<div id="shoppingItemFlyout" data-win-control="WinJS.UI.Flyout">`
                `<p>`
                    `<label for="Item">`
                        `名称`
                        `<br />`
                    `</label>`
                    `<input type="text" id="shopppingItem" />`
                `</p>`
                `<p>`
                    `<label for="Item">`
                        `数量`
                        `<br />`
                    `</label>`
                    `<input type="text" id="quantity" />`
                `</p>`
                `<button id="addToShoppingList">`
                    `添加</button>`
            `</div>`
            `<!--宾客 Flyout UI-->`
            `<div id="guestFlyout" data-win-control="WinJS.UI.Flyout">`
                `<p>`
                    `<label for="guestName">`
                        `姓氏`
                        `<br />`
                    `</label>`
                    `<input type="text" id="guestName" />`
                `</p>`
                `<p>`
                    `<label for="Item">`
                        `宾客人数`
                        `<br />`
                    `</label>`
                    `<input type="text" id="noofguest" />`
                `</p>`
                `<button id="addToGuestList">`
                    `添加</button>`
            `</div>`
        `</section>`
    `</div>`
    `<!--应用栏-->`
    `<div data-win-control="WinJS.UI.AppBar" class="appBar" id="appBar">`
        `<button`
        `data-win-control="WinJS.UI.AppBarCommand"`
        `data-win-options="{id:'showGuest', label:'添加宾客', icon:'add',section:'global'}">`
        `</button>`
        `<button`
        `data-win-control="WinJS.UI.AppBarCommand"`
        `data-win-options="{id:'showShopping', label:'添加项目', icon:'add',section:'global'}">`
        `</button>`
    `</div>`
`</body>`

### manageparty.js

`manageParty.js` 是 `manageparty.html` 的 JavaScript 页面。此页面的就绪函数包含 `manageparty.html` 中所有按钮的事件处理程序。此函数还处理从 `home.html` 传递过来的 `Party` 对象，方法是将 `Party` 对象分配给一个局部变量，并调用 `UpdateUI` 函数。`UpdateUI` 将 `Party` 对象的 `Guests` 和 `ShoppingItems` 属性绑定到相应的 ListView 控件（参见清单 7-9）。

清单 7-9. 页面就绪设置按钮的事件处理程序并将 Party 对象绑定到 HTML 元素

`WinJS.UI.Pages.define("/pages/manageparty/manageparty.html", {`
    `ready: function (element, options) {`
        `//页面就绪时隐藏右侧列`
        `$('.rightColumn').hide();`
        `//为按钮分配事件处理程序`
        `document.getElementById("saveParty").addEventListener("click", onSaveParty, false);`
        `document.getElementById("showShopping").addEventListener("click", onShowShopping, false);`
        `document.getElementById("showGuest").addEventListener("click", onShowGuest, false);`
        `document.getElementById("addToShoppingList").addEventListener("click", onAddToShoppingList, false);`
        `document.getElementById("addToGuestList").addEventListener("click", onAddToGuestList, false);`
        `//将 ListView 控件分配给局部变量`
        `shoppingLV = document.getElementById('shoppingListView').winControl;`
        `guestLV = document.getElementById('guestListView').winControl;`
        `//获取作为参数的 Party 对象并更新 listview`
        `if (options != null && options.partyDetail != null) {`
            `party = options.partyDetail;`
            `UpdateUI();`
        `}`
        `else {`
            `party = { PartyID: 0, PartyName: "", DateTime: "", Completed: "false" };`
        `}`
        `var src = WinJS.Binding.as(party);`
        `var form = document.getElementById("divDetail");`
        `WinJS.Binding.processAll(form, src);`
    `},`
`});`
`function UpdateUI() {`
    `//检查派对是否已创建`
    `if (party.PartyID > 0) {`
        `$('.rightColumn').show();`
        `if (party.Guests == null) {`
            `$("#lblGuestMessage").text('此派对尚未邀请任何宾客！')`
        `} else {`
            `$("#lblGuestMessage").text('');`
        `}`
        `if (party.ShoppingList == null) {`
            `$("#lblItemMessage").text('尚未向购物清单添加任何项目。')`
        `} else {`
            `$("#lblItemMessage").text('');`
        `}`
    `}`
    `//将 Guests 和 ShoppingItem 绑定到 ListViews`
    `shoppingLV.itemDataSource = new WinJS.Binding.List(party.ShoppingList).dataSource;`
    `guestLV.itemDataSource = new WinJS.Binding.List(party.Guests).dataSource;`
`}`

### 创建新派对

要创建派对，请输入派对信息，如图 7-7 所示。输入信息后，单击“保存派对详情”，我们将调用 `manageparty.js` 中的 `onSaveParty` 函数，该函数又调用另一个函数 `sendPartyToService`，该函数使用 `WinJS.xhr` 函数（参见清单 7-10）将 `Party` JavaScript 对象发布到 PartyPlanner Web API 服务，然后由 `PartyPlannerController` 的 `PostParty` 方法处理。

清单 7-10.onSaveParty 创建或更新派对

`function onSaveParty() {`
    `sendPartyToService("POST")`
`}`
`function sendPartyToService(method) {`
    `var createurl = "` [`http://localhost:21962/api/PartyPlanner/`](http://localhost:21962/api/PartyPlanner/) `" + party.PartyID;`
    `WinJS.xhr({`
        `type: method,`
        `url: createurl,`
        `headers: { "Content-type": "application/json; charset=utf-8" },`
        `data: JSON.stringify(party)`
    `}).then(success, error);`
`}`
`function success(arg) {`
    `party = JSON.parse(arg.responseText);`
    `UpdateUI();`
`}`
`function error(arg) {`
    `//显示错误`
`}`

`PostParty` 方法（参见清单 7-11）用于添加或更新派对详情。在此方法中，我们首先检查 `PartyID` 是否为零；如果是，我们通过调用 `Add` 方法将 `Party` 对象插入到数据上下文中；否则，我们将实体状态更新为 `Modified`。完成后，我们调用数据上下文的 `SaveChanges` 方法，将派对信息永久保存到数据库中。保存后，我们将 `Party` 对象作为 HTTP 响应返回。

清单 7-11. PostParty 在保存更改之前设置实体状态

`public HttpResponseMessage PostParty(Party party)`
`{`
    `if (ModelState.IsValid)`
    `{`
        `if (party.PartyID == 0)`
            `db.Parties.Add(party);`
        `else`
        `{`
            `db.Entry(party).State = EntityState.Modified;`
        `}`
        `db.SaveChanges();`
        `HttpResponseMessage response = Request.CreateResponse(HttpStatusCode.Created, party);`
        `response.Headers.Location = new Uri(Url.Link("DefaultApi", new { id = party.PartyID }));`
        `return response;`
    `}`
    `else`
    `{`
        `return Request.CreateResponse(HttpStatusCode.BadRequest);`
    `}`
`}`

### 添加宾客或购物项目

当用户在 `Flyout` UI 中单击“添加”时，会添加一个 Guest 或 ShoppingItem，如图 7-9 所示。用户输入的信息用于构造一个 Guest 或 ShoppingItem 数组，并添加到 `Party` 对象的 `Guests` 或 `ShoppingItems` 集合中（参见清单 7-12）。然后，`Party` JavaScript 对象被 PUT 到 PartyPlanner Web API 服务 `PutParty`。

![A978-1-4302-4993-1_7_Fig9_HTML.jpg](img/A978-1-4302-4993-1_7_Fig9_HTML.jpg)

图 7-9. 派对详情，带有用于向派对添加新宾客的 Flyout UI

清单 7-12. 向数据库添加宾客和购物项目

`function onAddToShoppingList() {`
    `if (party.ShoppingList == null) {`
        `party.ShoppingList = [];`
    `}`
    `party.ShoppingList.push(`
        `{ShoppingItemID:"0", ItemName: $("#shopppingItem").val() , Quantity: $("#quantity").val()}`
    `);`
    `sendPartyToService("PUT");`
    `document.getElementById("shoppingItemFlyout").winControl.hide();`
`}`
`function onAddToGuestList() {`
    `if (party.Guests == null) {`
        `party.Guests = [];`
    `}`
    `party.Guests.push(`
        `{GuestID:"0", FamilyName: $("#guestName").val() , NumberOfPeople: $("#noofguest").val()}`
    `);`
    `sendPartyToService("PUT");`
    `document.getElementById("guestFlyout").winControl.hide();`
`}`

`PutParty` 方法位于 `PartyPlannerController` 中，它遍历 `Guests` 和 `ShoppingList` 集合中的项目，以更新实体状态，然后调用 `SaveChanges` 上下文方法，将更改永久更新到数据库中（参见清单 7-13）。

清单 7-13. 在保存到数据库之前更新实体状态

`public HttpResponseMessage PutParty(int id, Party party)`
`{`
    `if (ModelState.IsValid )`
    `{`
        `db.Entry(party).State = EntityState.Modified;`
        `if (party.ShoppingList != null)`
        `{`
            `foreach (var item in party.ShoppingList)`
            `{`
                `if (item.ShoppingItemID == 0)`
                `{`
                    `item.Party = party;`
                    `db.Entry(item).State = EntityState.Added;`
                `}`
                `else`
                `{`
                    `db.Entry(item).State = EntityState.Modified;`
                `}`
            `}`
        `}`
        `if (party.Guests != null)`
        `{`
            `foreach (var item in party.Guests)`
            `{`
                `if (item.GuestID == 0)`
                `{`
                    `item.Party = party;`
                    `db.Entry(item).State = EntityState.Added;`
                `}`
                `else`
                `{`
                    `db.Entry(item).State = EntityState.Modified;`
                `}`
            `}`
        `}`
        `try`
        `{`
            `db.SaveChanges();`
        `}`
        `catch (DbUpdateConcurrencyException)`
        `{`
            `return Request.CreateResponse(HttpStatusCode.NotFound);`
        `}`
        `HttpResponseMessage response = Request.CreateResponse(HttpStatusCode.Created, party);`
        `response.Headers.Location = new Uri(Url.Link("DefaultApi", new { id = party.PartyID }));`
        `return response;`
    `}`
    `else`
    `{`
        `return Request.CreateResponse(HttpStatusCode.BadRequest);`
    `}`
`}`

现在所有代码都已就位，当我们运行派对策划者应用时，用户将能够创建派对，并且能够添加宾客和购物清单项目，如图 7-9 所示。

## 改进思路

派对策划者应用可以进一步开发和改进，使其成为一个功能丰富的应用。以下是可以添加的一些功能。

*   使用联系人选择器合约从“人脉”应用导入宾客名单。
*   与社交网络选项集成，将派对添加为 Facebook 事件，并从 Facebook 导入宾客。
*   支持动态磁贴和发送派对提醒通知。

## 结论

在本章中，我们学习了如何使用 ASP.NET Web API 构建服务层，从而使用 SQL Server 作为数据库，从 Windows 8 应用存储和检索数据。ASP.NET Web API 是一种灵活、可扩展且直接的方式来构建 HTTP 端点，可以在 Windows 8 应用中消费。此外，在本章中，我们还学习了使用 EntityFramework Code First 方法作为我们的数据访问框架。

在下一章中，我们将学习如何通过构建另一个应用来使用 WCF 服务与 Windows 8 应用。此外，在下一章中，我们将学习使用适用于 Windows Runtime 的 Prism。

