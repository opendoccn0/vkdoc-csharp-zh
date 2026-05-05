# 2. 使用 MVVM 和 Knockout 的 HTML5 与 JavaScript 应用

摘要

在第 1 章中，我们使用 MVVM 构建了一个基于 XAML 的应用；在本章中，我们将使用 HTML5、CSS 和 Knockout JS 构建一个基于 JavaScript 的数据驱动型应用。

在第 1 章中，我们使用 MVVM 构建了一个基于 XAML 的应用；在本章中，我们将使用 HTML5、CSS 和 Knockout JS 构建一个基于 JavaScript 的数据驱动型应用。

Knockout JS 是一个流行的开源 MVVM JavaScript 框架。该框架帮助我们采用诸如 BaseModel、继承和数据绑定等原则，从而编写出易于管理、可测试且可维护的代码。

本章首先帮助你入门 Knockout，介绍开始使用 Knockout 所需的资源和工具，以及如何在 Visual Studio 中使用它。然后，我们将演示如何使用 MVVM 与 Knockout、数据绑定和 jQuery 来开发一个 Pocket（稍后阅读）客户端 Windows 8 应用。

## 什么是 Knockout？

每个 Web 应用开发者要么使用过 jQuery，要么至少听说过它，jQuery 旨在极大地简化 JavaScript 编程。然而，jQuery 并非万能解决方案，因为在开发复杂 Web 应用时，让 UI 和数据动态通信会变得棘手。此外，jQuery 没有底层数据模型的概念，因此在进行数据操作时，jQuery 总是与 DOM 交互。因此，我们需要一个库来提供更复杂的 UI 与底层数据模型之间的通信方式；这个解决方案就是 Knockout。



## 理解 Knockout

Knockout 是一个 JavaScript 库，有助于创建丰富、类似桌面的 Web 用户界面。它简化了用户交互，并且完全适应任何数据源的变化。通过使用观察机制，Knockout 帮助用户界面与底层数据模型保持同步。

*   Knockout 是一个免费、开源的 JavaScript 库。
*   Knockout 实现了我们在第 1 章中讨论过的 JavaScript MVVM 模式。
*   Knockout 是一个小巧轻量的库。
*   Knockout 兼容 Internet Explorer 6+、Firefox 2+ 以及最新版本的 Chrome、Safari 和 Opera。
*   Knockout 提供了一种补充性的、高级的方法来将数据模型链接到用户界面。
*   Knockout 本身不依赖 jQuery，但当然可以同时使用 jQuery。

Knockout 完全建立在三个核心概念之上（见图 2-1）：

*   **通过可观察对象进行依赖追踪**：如果熟悉 XAML 技术，那么可以将此概念与 `INotifyPropertyChanged` 接口联系起来。例如，如果一个属性被加载或更改，它将自动通知 UI 在一个或多个地方绑定它，而这些地方正是更改发生之处。UI 将反映这些更改，并且还可以选择是否允许 UI 更改该值以再次自动更新源对象。
*   **声明式绑定**：这个概念有助于以简单便捷的方式将 UI 的各个部分连接到数据模型。这是通过 HTML 本身将源对象绑定到目标元素的地方。无需使用 JavaScript 代码通过 ID 查找元素，或通过嵌入在 JSON 数据 JavaScript 对象值中的其他方式，然后将其推入或拉出 UI，这可以通过声明式绑定来完成。这是在 HTML 绑定中通过设置元素的 ID 来从源对象获取特定属性、特性或值来实现的。
*   **模板化**：网页中的重复结构，如行或列表框，可以使用模板创建。这类似于 WPF/Silverlight 和基于 XAML 的 Windows 8 应用中的项模板或数据模板。jQuery 模板也可以与 Knockout 一起用作模板，同时还可以使用 Knockout 的原生模板或其他模板引擎。

![A978-1-4302-4993-1_2_Fig1_HTML.jpg](img/A978-1-4302-4993-1_2_Fig1_HTML.jpg)

图 2-1.

Knockout 核心概念

## 创建 Pocket（稍后阅读）应用

Pocket 是一个非常流行的书签服务，允许用户对文章进行分类，并创建他们感兴趣项目的个人存档。在本章中，我们将使用 HTML5、JavaScript、CSS 和 Knockout JS 为 Pocket 书签服务创建一个名为“稍后阅读”的 Windows 8 应用。

“稍后阅读”是一个非常基础的应用，用于显示已添加书签的文章（见图 2-2）。在构建此应用的过程中，我们将学习一些 Windows 8 的概念和实践。

![A978-1-4302-4993-1_2_Fig2_HTML.jpg](img/A978-1-4302-4993-1_2_Fig2_HTML.jpg)

图 2-2.

“稍后阅读”Windows 8 应用显示来自 Pocket 书签服务的文章

*   学习允许应用使用互联网身份验证和授权协议（如 OpenID 或 OAuth）连接到在线身份提供商（如 Facebook、Twitter、Google 和 Microsoft 帐户）。
*   学习使用 `WinJS.xhr` JavaScript 函数进行跨域请求和 Intranet 请求。一些常见场景包括上传和下载文件，以及连接到 Web 服务以对 REST API 执行 GET 和 POST 操作。
*   通过将 JavaScript 对象中的数据绑定到 HTML 元素，学习 JavaScript 数据绑定。

### 工具与实用程序

使用工具和扩展不仅能让开发者的生活更轻松，还能提高生产力并减少新项目的启动时间。让我们看看可以在“稍后阅读”应用中使用的工具和扩展。

#### JsFiddle

JsFiddle 是一个免费的在线 shell 编辑器，通过基于 JavaScript 框架创建约定环境，并为由 HTML、CSS 和 JavaScript 构建的代码片段编写代码，从而简化 JavaScript 代码的编写，托管在 [`http://jsfiddle.net`](http://jsfiddle.net/) 。这个免费的代码共享工具界面分为四个部分，如图 2-3 所示。

![A978-1-4302-4993-1_2_Fig3_HTML.jpg](img/A978-1-4302-4993-1_2_Fig3_HTML.jpg)

图 2-3.

JsFiddle 在线编辑器测试 Knockout 的依赖追踪和声明式绑定

注意

访问 [`http://jsfiddle.net/QFasF/1/`](http://jsfiddle.net/QFasF/1/) 来体验实时示例。

有时需要快速构建概念验证或想法时，JsFiddle 就派上用场了，因为你可以快速设置并运行代码，而无需一个完整的 IDE。开箱即用，JsFiddle 提供了共享工作的选项，以及内置的版本控制、调试和代码分叉功能。

JsFiddle 能够通过生成的唯一 URL 共享和保存代码，并且可以选择默认的 JavaScript 框架，如 JQuery、Mootools、Prototype、Vanilla 等，还可以添加新资源，如 Knockout 插件或 JQuery UI。

#### Visual Studio 扩展

在 Visual Studio 2012 中使用 JavaScript 进行开发的最佳之处之一，就是使用各种可以增强体验的 Visual Studio 扩展。以下是一些推荐的扩展。

*   **NuGet**：此免费扩展用于管理第三方库和引用。
*   **Web Essentials**：用于代码折叠、添加特定于供应商的 CSS 属性等。
*   **JSLint**：这个用于 JavaScript 的代码检查工具有助于发现代码中的错误。
*   **CSSCop**：这使得理解编写样式表的最佳实践变得容易，并帮助用户捕获影响浏览器兼容性的常见问题。
*   **Resharper**：这是 Visual Studio 最好的生产力工具之一，但它不是免费的。

### 开始入门

首先，让我们创建一个新的“Windows 应用商店空白应用 (JavaScript)”项目，并将其命名为 ReadItLater。空白应用（见图 2-4）是一个用于 Windows 8 应用的单页项目，没有预定义的控件或布局。

注意

与空白应用类似，Visual Studio 还提供了更多模板，例如拆分应用、固定布局应用、导航应用和网格应用。

![A978-1-4302-4993-1_2_Fig4_HTML.jpg](img/A978-1-4302-4993-1_2_Fig4_HTML.jpg)

图 2-4.

用于 JavaScript 的 Visual Studio 模板创建了一个包含 HTML、CSS 和 JavaScript 文件的空白应用

空白应用包含使用 JavaScript 的 Windows 8 应用所必需的文件，如图 2-5 所示。

![A978-1-4302-4993-1_2_Fig5_HTML.jpg](img/A978-1-4302-4993-1_2_Fig5_HTML.jpg)

图 2-5.

Visual Studio 解决方案资源管理器显示空白应用模板的默认文件和项目结构

### 设置 KnockoutJS

可以通过两种方式将 KnockoutJS 引用到项目中：一种是从 [`http://knockoutjs.com`](http://knockoutjs.com/) 直接获取 Knockout.js 文件，另一种是使用 NuGet 添加对 Knockout 和 JQuery 的引用，如图 2-6 所示。

![A978-1-4302-4993-1_2_Fig6_HTML.jpg](img/A978-1-4302-4993-1_2_Fig6_HTML.jpg)

图 2-6.

使用 NuGet 添加对 Knockoutjs 和 JQuery 的引用



### 设计应用启动页面

如图 2-4 所示，Visual Studio 空白应用模板将 `default.html` 作为应用的启动页面。该页面包含对应用代码文件和样式表的引用。我们按照清单 2-1 所示更新了此页面布局。该布局由一个显示应用标题的标题区域组成。右侧列包含用于显示已收藏文章列表的必要 HTML 元素，左侧列则显示所选文章的内容。

清单 2-1. 更新后的 default.html 页面，采用双列布局

`<!DOCTYPE html>`

`<html>`

`<head>`

    `<meta charset="utf-8" />`

    `<title>稍后阅读</title>`

    `<!-- WinJS 引用 -->`

    `<link href="//Microsoft.WinJS.1.0/css/ui-dark.css" rel="stylesheet" />`

    `<script src="//Microsoft.WinJS.1.0/js/base.js"></script>`

    `<script src="//Microsoft.WinJS.1.0/js/ui.js"></script>`

    `<!-- ReadItLater 引用 -->`

    `<link href="/css/default.css" rel="stylesheet" />`

    `<script src="/js/default.js"></script>`

    `<!-- 第三方引用 -->`

    `<script src="/scripts/jquery-1.8.3.js"></script>`

    `<script src="/scripts/knockout-2.2.0.js"></script>`

`</head>`

`<body>`

    `<div`

        `class="fragment homepage">`

        `<header`

            `aria-label="标题内容" role="banner">`

            `<button`

                `class="win-backbutton"`

                `aria-label="返回"`

                `disabled`

                `type="button" />`

            `<h1 class="titlearea win-type-ellipsis">`

                `<span class="pagetitle">稍后阅读</span>`

            `</h1>`

        `</header>`

        `<section`

            `aria-label="主要内容"`

            `role="main">`

            `<div class="colmask leftmenu">`

                `<div class="colleft">`

                    `<!--左侧列-->`

                    `<div class="col1"`

                        `data-bind="with: selectedItem">`

                        `<!-- 主要内容开始-->`

                        `<h2>`

                            `<span data-bind="text: $root.ShowContent(url)"/>`

                        `</h2>`

                            `<div id="siteloader"></div>`

                        `<!-- 主要内容结束 -->`

                    `</div>`

                      `<!--右侧列-->`

                    `<div class="col2">`

                        `<!-- 文章列表开始 -->`

                        `<div data-bind="foreach: model">`

                            `<div data-bind="foreach: keys"`

                                `class="link-container">`

                                `<h2>`

                                    `<span data-bind="click: $root.setItem, text: title" />`

                                `</h2>`

                                `<p><span data-bind="text: excerpt"></span></p>`

                            `</div>`

                        `</div>`

                         `<!-- 文章列表结束 -->`

                    `</div>`

                `</div>`

            `</div>`

        `</section>`

    `</div>`

`</body>`

`</html>`

### 启用 Windows 8 Web 身份验证

Pocket 服务在调用 Pocket API 时，会通过 oAuth 授权来访问数据。对 API 的调用使用包含过期时间的加密详细信息进行签名。有许多类似 Pocket 的服务，如 Facebook、Digg 和 Google，都使用 oAuth，学习 oAuth 授权将极大地帮助开发使用 Web 服务的 Windows 8 应用。

第一步是向 Pocket 服务注册应用。注册时会提供一个消费者密钥，如图 2-7 所示。

![A978-1-4302-4993-1_2_Fig7_HTML.jpg](img/A978-1-4302-4993-1_2_Fig7_HTML.jpg)

图 2-7.

Pocket 开发者仪表板

### 获取请求令牌

要开始此过程，需要将消费者密钥和重定向 URL 传递给服务以获取请求令牌。WinRT 提供了 `WinJS.xhr` 函数来发送跨域请求和内部网请求。`WinJS.xhr` 抽象了 `XMLHttpRequest` 的所有复杂性，并提供了一个使用 Promise 处理异步响应的简单接口，如清单 2-2 所示。

清单 2-2. 使用 WinJS.xhr 函数将消费者密钥作为 HTTP POST 发送到 Pocket 服务

    `function launchPocketWebAuth() {`

    `var pocketReqUrl = "` [`https://getpocket.com/v3/oauth/request`](https://getpocket.com/v3/oauth/request) `";`

    `var callbackURL = "readitlater123:authorizationFinished";`

    `var dataString = "consumer_key=" + consumer_id`

                        `+ "&redirect_uri=" + callbackURL;`

    `try {`

        `WinJS.xhr({`

            `type: "post"`

            `, data: dataString`

            `, url: pocketReqUrl`

            `, headers: {`

                `"Content-type": "application/x-www-form-urlencoded; charset=UTF8"`

            `}`

            `}).done(`

                `function (request) {`

                    `request_code = getParameterByName("code", request.responseText);`

                    `var pocketAuthUrl = "` [`https://getpocket.com/auth/authorize?request_token=`](https://getpocket.com/auth/authorize?request_token=) `";`

                    `var authCallbackURL = "` [`http://www.myweb.com`](http://www.myweb.com/) `";`

                    `pocketAuthUrl += request_code`

                        `+ "&redirect_uri=" + encodeURIComponent(authCallbackURL)`

                        `+ "&webauthenticationbroker=1";`

                    `var startURI = new Windows.Foundation.Uri(pocketAuthUrl);`

                    `var endURI = new Windows.Foundation.Uri(authCallbackURL);`

                    `Windows.Security.Authentication.Web.WebAuthenticationBroker.authenticateAsync(`

                        `Windows.Security.Authentication.Web.WebAuthenticationOptions.useTitle,`

                        `startURI,`

                        `endURI).then(callbackPocketWebAuth, callbackPocketWebAuthError);`

                `},`

                `function error(error) {`

                    `//在此处处理错误`

                `},`

                `function progress(result) {`

                    `//执行某些操作以显示进度`

                `});`

    `}`

    `catch (err) {`

        `/*启动 WebAuth 时出错"*/`

        `return;`

    `}`

`}`

Pocket API 的先决条件之一是，我们必须以 POST 方式发送请求，并手动将请求头设置为 `application/x-www-form-urlencoded; charset=UTF8`，如清单 2-2 所示。不同的服务会有不同的要求，确定这些要求的最佳方法是查阅服务提供的开发者文档。



### 将请求令牌交换为访问令牌

下一步是将请求令牌交换为访问令牌。WinRT 内置了一个名为 Web 身份验证代理的 API，它为应用使用 OAuth 和 OpenID 等互联网身份验证与授权协议提供了必要的基础设施。当使用 `WebAuthenticationBroker.authenticateAsync` 函数（参见清单 2-3）调用 Web 身份验证代理时，用户会看到一个如图 2-8 所示的对话框，其中显示 Pocket 服务授权页面，供用户登录。

**清单 2-3.** 使用 Web 身份验证代理调用 Pocket 登录窗口

`var pocketAuthUrl = "` [`https://getpocket.com/auth/authorize?request_token=`](https://getpocket.com/auth/authorize?request_token=) `";`

`var authCallbackURL = "` [`http://www.myweb.com`](http://www.myweb.com/) `";`

`pocketAuthUrl += request_code`

    `+ "&redirect_uri=" + encodeURIComponent(authCallbackURL)`

    `+ "&webauthenticationbroker=1";`

`var startURI = new Windows.Foundation.Uri(pocketAuthUrl);`

`var endURI = new Windows.Foundation.Uri(authCallbackURL);`

`Windows.Security.Authentication.Web.WebAuthenticationBroker.authenticateAsync(`

    `Windows.Security.Authentication.Web.WebAuthenticationOptions.useTitle`

    `, startURI`

    `, endURI).then(callbackPocketWebAuth, callbackPocketWebAuthError);`

![A978-1-4302-4993-1_2_Fig8_HTML.jpg](img/A978-1-4302-4993-1_2_Fig8_HTML.jpg)

**图 2-8.** 应用启动时打开的模态对话框，用于授权用户

### 接收访问令牌

一旦登录 Pocket 服务，并且“稍后阅读”应用获得了使用该服务的必要授权，对话框将关闭，Pocket 服务会返回一个访问令牌，如清单 2-4 所示。此访问令牌将存储在本地，供后续请求使用。

**清单 2-4.** 存储访问令牌的回调方法

`function callbackPocketWebAuth(result) {`

    `var pocketAuthUrl = "` [`https://getpocket.com/v3/oauth/authorize`](https://getpocket.com/v3/oauth/authorize) `";`

    `var dataString = "consumer_key=" + consumer_id`

        `+ "&code=" + request_code;`

    `WinJS.xhr({`

        `type: "post"`

        `, data: dataString`

        `, url: pocketAuthUrl`

        `, headers: { "Content-type": "application/x-www-form-urlencoded; charset=UTF8" }`

    `}).done(`

            `function (request) {`

                `var access = request.responseText;`

                `access_token = getParameterByName("access_token", access);`

                `var username = getParameterByName("username", access);`

                `var localSettings = applicationData.localSettings;`

                `localSettings.values["pocket_access_token"] = access_token;`

                `localSettings.values["pocket_username"] = access_token;`

                `retriveList(access_token);`

            `},`

            `function error(error) {`

                `//在此处处理错误`

            `},`

            `function progress(result) {`

                `//执行某些操作以显示进度`

            `});`

    `if (result.responseStatus == 2) {`

        `response += "Error returned: " + result.responseErrorDetail + "\r\n";`

    `}`

`}`

**注意**

Pocket 提供了一组 REST API 来执行各种操作，例如检索、添加、修改和删除书签。更多详情请访问 [`http://getpocket.com/developer/docs/overview`](http://getpocket.com/developer/docs/overview) `.`

### 使用 OAuth 凭据（访问令牌）检索书签

为了检索书签，我们将使用 `WinJS.xhr` 将消费者 ID 连同访问令牌一起发布到 Pocket 的 `/v3/get` 端点，如清单 2-5 所示。由于请求 URL 中指定的 `detailType` 为 simple，此请求会返回一个包含每个项目标题和 URL 的 JSON 列表对象。

**清单 2-5.** 从 Pocket 服务检索书签

`function retrieveList(token) {`

    `var pocketGetUrl = "` [`https://getpocket.com/v3/get`](https://getpocket.com/v3/get) `";`

    `var dataString = "detailType=simple&consumer_key=" + consumer_id`

        `+ "&access_token=" + token;`

    `WinJS.xhr({`

        `type: "post"`

        `, data: dataString`

        `, url: pocketGetUrl`

        `, headers: { "Content-type": "application/x-www-form-urlencoded; charset=UTF8" }`

    `})`

    `.done(`

        `function (response) {`

            `var json = JSON.parse(response.responseText);`

            `ko.applyBindings(new ArticleViewModel(response.responseText));`

        `},`

        `function error(error) {`

            `//在此处处理错误`

        `},`

        `function progress(result) {`

            `//执行某些操作以显示进度`

        `});`

`}`

**注意**

访问 [`http://getpocket.com/developer/docs/v3/retrieve`](http://getpocket.com/developer/docs/v3/retrieve) 以了解有关使用 Pocket API 可访问的各种类型信息的更多信息。

### 定义 ViewModel 并将其绑定到视图

现在我们已经从 Pocket 服务获取了数据，下一步是使用 KnockoutJS 框架将数据绑定到视图。为此，我们创建一个 ViewModel `ArticleViewModel`（参见清单 2-6）。`ArticleViewModel` 将有一个 `selectedItem` 可观察对象来跟踪当前选中的文章，以及一个 `ShowContent` 方法，该方法将在右侧列中显示文章内容。

**清单 2-6.** 定义具有函数和属性的 ArticleViewModel

`function ArticleViewModel(data) {`

    `var self = this;`

    `self.selectedItem = ko.observable();`

    `self.setItem = function (item) {`

        `self.selectedItem(item);`

    `}`

    `self.ShowContent = function (url) {`

        `$.get(url, function (data) {`

            `var szStaticHTML = toStaticHTML(data);`

            `$('#siteloader').html(szStaticHTML);`

        `});`

    `};`

    `self.model = ko.utils.arrayMap(data, function (jsonData) {`

        `return new ListStatus(jsonData.list);`

    `});`

`}`

此外，为了使 JSONObject 在 Knockout 中可用，我们需要进行一些计算。为此，我们使用 Knockout 的映射插件，通过 `ko.utils.arrayMap`（参见清单 2-6）来映射对象数组的值，该函数对数组中的每个项目执行一个函数，并将函数的结果推送到一个新数组中并返回，如清单 2-7 所示。

**清单 2-7.** 将 JavaScript 对象映射到 ArticleViewModel

`function Item(item) {`

        `var self = this;`

        `self.title = item.given_title;`

        `self.url = item.given_url;`

        `self.excerpt = item.excerpt;`

    `}`

    `function ListStatus(list) {`

        `var self = this;`

        `self.keys = ko.observableArray(ko.utils.arrayMap(list, function (article) {`

            `return new Item(article);`

        `}));`

    `}`

**注意**

映射插件为我们提供了一种直接的方法，可以将 Pocket 书签 JavaScript 对象映射到具有适当可观察对象的 `ArticleViewModel`，而无需我们手动编写自己的 JavaScript 代码来基于数据创建视图模型。

要将视图模型绑定到视图，我们只需调用 KnockoutJS 的 `applyBinding` 函数，并传入一个 `ArticleViewModel` 的新实例，该实例将来自 Pocket 服务的 JSON 对象作为参数（参见清单 2-8）。

**清单 2-8.** ArticleViewModel 对象用于将数据绑定到页面

`ko.applyBindings(new ArticleViewModel(response.responseText));`

`ko.applyBindings` 方法激活 Knockout 并将视图模型连接到视图。



### 使用 foreach 绑定渲染文章列表

现在我们有了一个 ViewModel，接下来创建如清单 2-9 所示的绑定，以在左侧列生成已收藏的文章列表。在 Knockout.js 中，我们通过向 HTML 元素添加 `data-bind` 属性来实现这一点。`foreach` 绑定会遍历数组，并为数组中的每个对象（即每篇文章）创建子元素。

**清单 2-9. 将文章列表绑定到 HTML 元素**

`<!-- 文章列表开始 -->`

`<div data-bind="foreach: model">`

    `<div data-bind="foreach: keys" class="link-container">`

        `<h2><span data-bind="click: $root.setItem, text: title"></span></h2>`

        `<p><span data-bind="text: excerpt"></span></p>`

    `</div>`

`</div>`

`<!-- 文章列表结束 -->`

子元素上的绑定可以引用数组对象的属性；例如，`<div>` 元素出现在 `foreach` 绑定的作用域内。这意味着 Knockout.js 会为 articles 数组中的每篇文章渲染一次该元素。`<div>` 元素内的所有绑定都指向该文章实例。我们使用 `text` 绑定来设置文章标题和摘要的值。`<span>` 元素还绑定到了 `click` 绑定，其中文章实例作为参数传递给每个函数。

现在所有代码都已就位，当我们运行“稍后阅读”应用时，它会显示 Pocket 服务的登录页面（见图 2-8），在验证用户身份后，该用户已收藏的文章将从 Pocket 服务中检索出来，并显示在应用中，如图 2-2 所示。

## 结论

本章介绍了如何使用 HTML、JavaScript 和 CSS 开发 Windows 8 应用，但并非采用传统的 WinJS UI 控件方式，而是使用了 JavaScript MVVM 框架 KnockoutJS。在第 5 章和第 8 章中，我们将看到使用 HTML、JavaScript 和 CSS 开发数据驱动型 Windows 8 应用的推荐方法。此外，在本章中，我们还学习了如何实现 oAuth 授权，使用 JsFiddle 作为在线 HTML 编辑器，以及利用各种 Visual Studio 扩展来完善我们的应用开发体验。

在下一章中，我们将讨论在构建 Windows 8 应用时可以考虑的各种数据存储选项，以及可以使用的各种 WinRT API。

