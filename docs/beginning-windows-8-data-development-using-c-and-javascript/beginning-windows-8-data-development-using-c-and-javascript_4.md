# 4. 本地数据访问：I：IndexedDB

摘要

WinRT 没有像 SQL Server CE 这样的内置数据库功能。它不提供任何直接连接到 SQL Server 的 API；相反，我们需要使用云存储解决方案或依赖 SQLite 等第三方选项。云存储并非在许多情况下都是理想的解决方案，因为它需要复杂的数据管理。此外，它可能不是一个负担得起的解决方案，因为在大多数情况下，将数据存储在云端并非免费。在接下来的三章中，我们将学习本地存储选项，如 indexedDB、JET API、应用程序存储和 SQLite。首先，在本章中，我们将学习如何使用 IndexedDB 在本地存储结构化数据，并构建一个使用 IndexedDB 作为数据存储的电影收藏和库存应用。

WinRT 没有像 SQL Server CE 这样的内置数据库功能。它不提供任何直接连接到 SQL Server 的 API；相反，我们需要使用云存储解决方案或依赖 SQLite 等第三方选项。云存储并非在许多情况下都是理想的解决方案，因为它需要复杂的数据管理。此外，它可能不是一个负担得起的解决方案，因为在大多数情况下，将数据存储在云端并非免费。在接下来的三章中，我们将学习本地存储选项，如 indexedDB、JET API、应用程序存储和 SQLite。首先，在本章中，我们将学习如何使用 IndexedDB 在本地存储结构化数据，并构建一个使用 IndexedDB 作为数据存储的电影收藏和库存应用。

## 什么是 IndexedDB？

IndexedDB 或索引数据库 API 是一种非关系型数据存储，旨在将结构化对象存储在称为对象存储的集合中。对象存储以键值对的形式保存记录。对象存储中的每条记录都有一个唯一的键，该键可以配置为自动递增，也可以由应用程序提供。此键类似于关系数据库表中的主键，对象存储中不能有两条记录由同一个键标识。

注意

IndexedDB 受 Firefox（4 版起）、Internet Explorer 10 和 Google Chrome（11 版起）支持。Safari 和 Opera 支持另一种称为 Web SQL Database 的客户端数据库存储机制。截至 2010 年 11 月，W3C Web 应用程序工作组已停止 Web SQL Database 规范的工作，理由是缺乏独立的实现。



## 在 Windows 8 应用程序中使用 IndexedDB

Internet Explorer 10 以及使用 JavaScript 的 Windows 应用商店应用均支持万维网联盟（W3C）Indexed Database API 规范所定义的 Indexed Database API，因此使用 HTML5 和 JavaScript 编写的应用程序将能够将 IndexedDB 作为本地存储选项之一。以下是 IndexedDB 的一些常见概念。

*   **数据库**：数据库由一个或多个用于保存数据的对象存储空间组成。它还包含索引，并用于管理事务。一个应用程序中可以有多个数据库。
*   **对象存储空间**：对象存储空间是用于在数据库中存储数据的主要存储结构。它是一个 JavaScript 对象的集合，其中的属性具有键值对。
*   **键**：键用于唯一标识数据库中的一个对象。其值类型包括浮点数、日期、字符串和数组。这与关系数据库表中的主键列非常相似。它还会对关联对象施加升序排序。
*   **值**：值是与给定键相关联的 JavaScript 对象。每条记录都与一个值相关联。它可以是一个没有模式化要求的复杂对象。
*   **键路径**：键路径是一个字符串，定义了从值中提取键的方法。当键路径为空字符串，或由句点分隔的多个 JavaScript 元素组成时，该键路径被认为是有效的。
*   **索引**：索引是检索对象存储空间中记录的另一种方法，而非直接使用键。它是一种专门的存储形式，支持通过属性值在存储空间中搜索对象。
*   **事务**：事务用于对数据库进行读取或写入操作。事务始终以三种模式之一运行：只读（read-only）、读写（readwrite）或版本变更（versionchange）。
*   **请求**：请求用于对数据库执行读取或写入操作。它类似于 SQL 语句。
*   **键范围**：键范围用于从对象存储空间和索引中检索记录。
*   **游标**：游标是一种用于遍历数据库中多条记录的轻量级机制。它是双向的，并且可以跳过非唯一索引中的重复记录。

尽管 IndexedDB 的概念看起来与关系数据库管理元素相似，但一个关键区别在于它没有关系语义，这意味着我们无法使用连接操作。通过以上介绍，我们将学习如何通过创建“我的收藏”（My Collections）应用来使用 IndexedDB 作为数据存储，该应用是一个使用 HTML5 和 JavaScript 构建的电影收藏与库存管理 Windows 应用商店应用。

## 创建“我的收藏”应用

许多电影爱好者都拥有大量的 DVD 和蓝光电影收藏，并与朋友和家人分享。有时，跟踪所有这些电影会变得非常繁琐。为了管理和跟踪收藏，我们在此构建一个简单的应用，帮助在收藏中添加和跟踪电影。该应用包含三个 HTML 页面。

![A978-1-4302-4993-1_4_Fig1_HTML.jpg](img/A978-1-4302-4993-1_4_Fig1_HTML.jpg)

图 4-1.

“我的收藏”Windows 8 应用展示收藏中的电影

*   **起始页**：此页面显示收藏中的电影列表。
*   **搜索页**：搜索页面通过 Windows 8 搜索超级按钮调用。此页面显示来自收藏的匹配结果，同时还会在广受欢迎的电影评论和信息网站 [`www.Rottentomatoes.com`](http://www.rottentomatoes.com/) 上搜索匹配结果，并展示出来。
*   **添加/编辑页**：此页面可从起始页或搜索结果页面访问。它显示电影详细信息，并提供将其添加到个人收藏的选项。我们还可以编辑电影信息及其可用状态（见图 4-1）。

### 开始使用

首先，让我们创建一个新的 Windows 应用商店空白应用（JavaScript）项目，并将其命名为 MyCollections（见图 4-2）。我们向项目添加两个新页面：`Home.html` 和 `Details.html`。

![A978-1-4302-4993-1_4_Fig2_HTML.jpg](img/A978-1-4302-4993-1_4_Fig2_HTML.jpg)

图 4-2.

用于 JavaScript 的 Visual Studio 模板会创建一个包含 HTML、CSS 和 JavaScript 文件的空白应用程序

我们还要添加一个搜索合约，并将其命名为 `searchResults.html`，如图 4-3 所示。如前所述，当我们从 Windows 8 搜索超级按钮搜索电影时，将调用此页面。

![A978-1-4302-4993-1_4_Fig3_HTML.jpg](img/A978-1-4302-4993-1_4_Fig3_HTML.jpg)

图 4-3.

使用 Visual Studio 模板添加对搜索合约的支持

最后，我们添加一个 JavaScript 文件 `Movie.js`。这是主文件，包含驱动整个应用程序的功能。

所有文件就位，并且移动部分文件以重构项目实现更好管理后，最终的 MyCollections Windows 8 应用项目将如图 4-4 所示。

![A978-1-4302-4993-1_4_Fig4_HTML.jpg](img/A978-1-4302-4993-1_4_Fig4_HTML.jpg)

图 4-4.

Visual Studio 解决方案资源管理器显示 MyCollections 项目结构

### 定义架构

MyCollections 的 IndexedDB 数据库 CollectionDB 将只有一个名为 Movies 的对象存储空间。Movies 对象存储空间将包含以下六个键路径。

*   **Id**：自动递增，充当主键。
*   **Title**：存储电影标题。
*   **Year**：存储电影的发行年份。
*   **Thumbnail**：存储 Rotten [`tomatoes.com`](http://tomatoes.com) 的缩略图链接。
*   **poster**：存储 Rotten [`tomatoes.com`](http://tomatoes.com) 的海报链接。
*   **Status**：电影的当前状态，例如“可借出”、“已借出”、“已外借”。



### 创建数据库

我们在 `default.js` 的激活事件中，当应用程序启动时，通过调用 `createDB` 函数来创建 CollectionDB 数据库，从而开始编码，如清单 4-1 所示。

清单 4-1. 在激活事件中调用 createDB 函数

`app.addEventListener("activated", function (args) {`

`if (args.detail.kind === activation.ActivationKind.launch) {`

`if (args.detail.previousExecutionState !== activation.ApplicationExecutionState.terminated) {`

`// TODO: 此应用程序是新启动的。在此处初始化`

`// 您的应用程序。`

`} else {`

`// TODO: 此应用程序已从挂起状态重新激活。`

`// 在此处恢复应用程序状态。`

`}`

`if (app.sessionState.history) {`

`nav.history = app.sessionState.history;`

`}`

`args.setPromise(WinJS.UI.processAll().then(function () {`

`if (nav.location) {`

`nav.history.current.initialPlaceholder = true;`

`return nav.navigate(nav.location, nav.state);`

`} else {`

`return nav.navigate(Application.navigator.home);`

`}`

`}));`

`//创建 indexeddb 数据库`

`createDB();`

`}`

`});`

`CreateDB` 函数创建打开数据库的请求。如果数据库不存在，则创建它并立即升级到版本 1。在应用程序中的任何给定时间，只能存在一个数据库版本。创建后，只能通过一种称为 `versionchange` 的特殊事务模式来更改数据库及其对象存储。要在创建后更改数据库，我们必须使用更高的版本号打开数据库，这就是将其更改为版本 1 的原因。此操作会触发 `upgradeneeded` 事件，并在 `onupgradeneeded` 中执行创建 Movies 对象存储的代码。

Movies 对象存储是使用 IndexedDB 的 `createObjectStore` 函数创建的。此函数为对象存储获取一个名称，并设置键路径和键生成器。该对象存储还包含保存附加信息的索引。这些索引是使用 `createIndex` 函数创建的。打开数据库时会调用成功回调。在这里，我们将数据库上下文设置到一个属性中，如清单 4-2 所示。

清单 4-2. 在 createDB 函数中创建数据库和表

`function createDB() {`

`// 创建打开数据库的请求，数据库名为 CollectionDB。如果不存在，则创建它并立即`

`// 升级到版本 1。`

`var dbRequest = window.indexedDB.open("CollectionDB", 1);`

`dbRequest.onupgradeneeded = function (e) {`

`MyCollection.db = e.target.result;`

`var txn = e.target.transaction;`

`var movieTable = MyCollection.db.createObjectStore(`

`"Movies"`

`,{`

`keyPath: "id"`

`, autoIncrement: true`

`});`

`movieTable.createIndex("title"`

`, "title"`

`, { unique: false });`

`movieTable.createIndex("year"`

`, "year"`

`, { unique: false });`

`movieTable.createIndex("image"`

`, "image"`

`, { unique: false });`

`movieTable.createIndex("poster"`

`, "poster"`

`, { unique: false });`

`movieTable.createIndex("status"`

`, "status"`

`, { unique: false });`

`txn.onerror = function () {`

`WinJS.log && WinJS.log("数据库创建失败"`

`, "Log"`

`, "Status");`

`};`

`txn.oncomplete = function () {`

`WinJS.log && WinJS.log("数据库表已创建"`

`, "Log"`

`, "Status");`

`};`

`};`

`dbRequest.onsuccess = function (e) {`

`MyCollection.db = e.target.result;`

`};`

`}`

### 在 Windows 8 JavaScript 中创建 Movie 对象

Movie.js 包含一个自执行的匿名函数，在该函数中，对象在 `MyCollections` 命名空间内创建。此对象包含一个属性 `Movie`。

Movie 对象是使用 `WinJS.Class.define()` 方法定义为 `WinJS.Class` 的。如清单 4-3 所示，此方法接受多个参数，这些参数被分配给 `Movie` 类的相应属性。`Movie` 类有五个与 IndexedDB 对象存储 Movie 匹配的属性，以及另一个属性 `IsInCollection`，用于确定该对象是否已在集合中。

清单 4-3. 在 Movie.js 中定义 Movie 对象

`WinJS.Namespace.define("MyCollection", {`

        `Movie: WinJS.Class.define(`

            `function () {`

                `this.title = "";`

                `this.year = 0;`

                `this.image = "";`

                `this.isInCollection = false;`

                `this.status = "";`

                `this.poster = "";`

                `this.id = 0;`

            `},`

            `{`

                `getTitle: function () { return this.title; },`

                `setTitle: function (newValue) { this.title = newValue; },`

                `getImage: function () { return this.image; },`

                `setImage: function (newValue) { this.image = newValue; },`

                `getIsInCollection: function () { return this.isInCollection; },`

                `setIsInCollection: function (newValue) { this.isInCollection = newValue; },`

                `getYear: function () { return this.year; },`

                `setYear: function (newValue) {`

                    `this.year = newValue;`

                `},`

                `getPoster: function () { return this.poster; },`

                `setPoster: function (newValue) { this.poster = newValue; },`

                `getStatus: function () { return this.status; },`

                `setStatus: function (newValue) { this.status = newValue; },`

                `getID: function () { return this.id; },`

                `setID: function (newValue) {`

                    `this.id = newValue;`

                `},`

            `},`

Movie 对象还具有 CRUD 函数，我们使用这些函数向 IndexedDB 添加、删除和更新数据。让我们逐一详细了解它们。



#### 保存电影对象

要将电影添加到电影收藏中，我们调用 `saveMovie` 函数。此函数首先检查电影详情是否已存在于 IndexedDB 的 Movie `objectStore` 中。如果该信息已存在，它将更新现有行；否则，它将在 IndexedDB 的 Movie `objectStore` 中添加新行。为此，首先创建一个涉及 Movie `objectStore` 的新事务，如清单 4-4 所示，并将模式设置为 `readWrite`，然后获取 Movie 对象存储的句柄。现在我们可以访问 `objectstore`，只需根据 ID 参数的值，将一个 JSON 对象传递给 `add` 或 `put` 命令即可。

清单 4-4. 使用 saveMovie 函数将电影对象保存到 IndexedDB

`saveMovie: function (id, title, year, image, poster, status ) {`

                    `var txn = MyCollection.db.transaction(["Movies"], "readwrite");`

                    `var movieTable = txn.objectStore("Movies");`

                    `var saveRequest;`

                    `if (id > 0)`

                        `saveRequest = movieTable.put(`

                        `{`

                            `id: id,`

                            `title: title,`

                            `year: year,`

                            `image: image,`

                            `poster: poster,`

                            `status: status`

                        `});`

                    `else {`

                        `saveRequest = movieTable.add(`

                        `{`

                            `title: title,`

                            `year: year,`

                            `image: image,`

                            `poster: poster,`

                            `status: status`

                        `});`

                    `}`

                    `saveRequest.onsuccess = function () {`

                        `WinJS.log && WinJS.log("Movie Updated: " + this + ".", "Log", "Status");`

                    `};`

                    `saveRequest.onerror = function () {`

                        `WinJS && WinJS.log("Failed to update Movie: " + this + ".", "Log", "error");`

                    `};`

                `}`

注意

在 IndexedDB 中，`objectStore.add()` 用于向存储中添加对象，而 `objectStore.put()` 用于更新对象。

#### 删除电影对象

`deleteMovie` 函数从 Movie `objectStore` 中删除一行。与 `saveMovie` 类似，我们启动一个事务，引用包含 `Movie` 对象的对象存储，并使用对象的唯一 ID 发出删除命令（参见清单 4-5）。

清单 4-5. 使用 deleteMovie 函数从 IndexedDB 删除电影对象

`deleteMovie: function ( id ) {`

                    `var txn = MyCollection.db.transaction(["Movies"], "readwrite");`

                    `var movieTable = txn.objectStore("Movies");`

                    `var deleteRequest = movieTable.delete(id)`

                    `deleteRequest.onsuccess = function () {`

                        `WinJS.log && WinJS.log("Movie Deleted: " + this + ".", "Log", "Status");`

                    `};`

                    `deleteRequest.onerror = function () {`

                        `WinJS && WinJS.log("Failed to delete Movie: " + this + ".", "Log", "error");`

                    `};`

                `}`

#### 检索电影详情

电影详情可以从用户收藏的数据库中检索，也可以使用 REST API 从烂番茄数据库中检索。这两个操作在 JavaScript 函数 `loadFromDB` 和 `loadSearchResult` 中执行。这些函数进而调用 `buildMovie` 函数来构建一个 `Movie` 对象。`buildMovie` 函数检查作为参数传入的模型，创建一个新的 `Movie` 对象，尝试从传入的模型中设置其值，并借助 `WinJS.Binding.as()` 方法返回一个可绑定的对象（参见清单 4-6）。

清单 4-6. buildMovie 函数从模型创建电影对象

`buildMovie: function (model) {`

`var newMovie = new MyCollection.Movie();`

`if (model.hasOwnProperty("title")) {`

`newMovie.setTitle(model.title);`

`}`

`if (model.hasOwnProperty("year")) {`

`newMovie.setYear(model.year);`

`}`

`if (model.hasOwnProperty("movieId")) {`

`newMovie.setID(model.id);`

`newMovie.setIsInCollection(true);`

`}`

`if (model.hasOwnProperty("status")) {`

`newMovie.setStatus(model.status);`

`}`

`if (model.hasOwnProperty("thumbnail")) {`

`newMovie.setImage(model.thumbnail);`

`}`

`if (model.hasOwnProperty("poster")) {`

`newMovie.setPoster(model.poster);`

`}`

`//仅当请求来自烂番茄时`

`if (model.hasOwnProperty("posters")) {`

`newMovie.setImage(model.posters.thumbnail);`

`newMovie.setPoster(model.posters.detailed);`

`}`

`return new WinJS.Binding.as(newMovie);`

`}`

清单 4-7 中所示的 `loadFromDB` 函数接受一个字符串作为参数，并返回一个 `Movie` 对象数组，这些对象与存储在 IndexedDB Movie `objectStore` 中的电影标题匹配。与 `saveMovie` 和 `deleteMovie` 方法类似，我们首先创建一个涉及 Movie `objectStore` 的新事务，并将模式设置为只读，因为这里只检索数据。然后我们打开一个游标来遍历 Movie 对象存储中的记录。结果通过游标的成功回调传递，我们在其中渲染结果。回调每个结果只触发一次，并会调用 `continue` 来继续遍历结果对象上的数据。从结果中构建一个 JSON 对象，并将其传递给 `buildMovie` 函数，以返回一个 `WinJS.Binding` 对象，该对象最终被添加到数组中。

清单 4-7. 搜索 indexedDB 并将结果填充到数组中

`loadFromDB: function (searchText) {`

`var collection = new Array();`

`var txn = MyCollection.db.transaction(["Movies"], "readonly");`

`var movieCursorRequest = txn.objectStore("Movies").openCursor();`

`movieCursorRequest.onsuccess = function (e) {`

`var cursor = e.target.result;`

`if (cursor) {`

`var data = cursor.value;`

`if (data.title.indexOf(searchText) > -1) {`

`var movieData = {`

`movieId: data.id`

`, title: data.title`

`, year: data.year`

`, thumbnail: data.image`

`, poster: data.poster`

`, status: data.status`

`};`

`var newMovie = MyCollection.Movie.buildMovie(movieData);`

`collection.push(newMovie);`

`}`

`cursor.continue();`

`}`

`};`

`return collection;`

`}`

与 `loadFromDB` 类似，清单 4-8 中所示的 `loadSearchResult` 函数接受搜索文本作为参数，并返回一个 `Movie` 对象数组。此函数执行两个操作。首先，它使用公共 API 查询烂番茄电影数据库，并将结果加载到数组中。接下来，它调用 `loadFromDB` 并将匹配的电影对象添加到现有数组中。现在，该数组包含了与 IndexedDB `Movie` 对象存储以及烂番茄搜索结果匹配的对象。

清单 4-8. 搜索烂番茄数据库并将结果添加到数组中

`loadSearchResult: function (searchText) {`

`var searchUrl = "` `http://api.rottentomatoes.com/api/public/v1.0/movies.json?apikey=XXXXXXXXXXXXXf8&page_limit=10&q=` `" + searchText;`

`return WinJS.xhr({ url: searchUrl }).then(`

`function (result) {`

`var result = window.JSON.parse(result.responseText).movies;`

`var collection = new Array();`

`if (result) {`



`result.forEach(function (newObject) {`

`var newMovie = MyCollection.Movie.buildMovieFromRottentomatoes(newObject);`

`collection.push(newMovie);`

`});`

`var txn = MyCollection.db.transaction(["Movies"], "readonly");`

`var movieCursorRequest = txn.objectStore("Movies").openCursor();`

`movieCursorRequest.onsuccess = function (e) {`

`var cursor = e.target.result;`

`if (cursor) {`

`var data = cursor.value;`

`if (data.title.indexOf(searchText) > -1) {`

`var movieData = {`

`movieId: data.id`

`, title: data.title`

`, year: data.year`

`, thumbnail: data.image`

`, poster: data.poster`

`, status: data.status`

`};`

`var newMovie = MyCollection.Movie.buildMovie(movieData);`

`collection.push(newMovie);`

`}`

`cursor.continue();`

`}`

`};`

`}`

`return collection;`

`});`

`}`

### 设计应用启动页面

`Home.html` 是该应用的启动页面（见图 4-1）。它通过绑定 `Home.js` 中的电影集合，使用 `WinJS.UI.ListView` 元素以网格布局显示 IndexedDB 集合中的电影。我们还定义了一个项目模板，其中包含用于显示每部电影详细信息的标记（见代码清单 4-9）。

代码清单 4-9. Home.html 页面包含一个带有项目模板的 ListView，用于显示电影详细信息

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

    `<!-- 将被加载并显示的内容。 -->`

      `<div id="dbItemtemplate"`

          `class="itemtemplate"`

          `data-win-control="WinJS.Binding.Template">`

        `<div class="item">`

            `<img`

                `class="item-image"`

                `src="#"`

                `data-win-bind="src: image; alt: title" />`

            `<div class="item-content">`

                `<h3`

                    `class="item-title win-type-x-small win-type-ellipsis"`

                    `data-win-bind="innerHTML: title"></h3>`

                `<h4`

                    `class="item-subtitle win-type-x-small win-type-ellipsis"`

                    `data-win-bind="innerHTML: year"></h4>`

                `<h4`

                    `class="item-subtitle win-type-x-small win-type-ellipsis"`

                    `data-win-bind="innerHTML: status"></h4>`

            `</div>`

        `</div>`

    `</div>`

    `<div class="fragment homepage">`

        `<header`

            `aria-label="页眉内容"`

            `role="banner">`

            `<button`

                `class="win-backbutton"`

                `aria-label="返回"`

                `disabled type="button"></button>`

            `<h1 class="titlearea win-type-ellipsis">`

                `<span class="pagetitle">我的收藏!</span>`

            `</h1>`

        `</header>`

        `<section aria-label="主要内容" role="main">`

            `<div`

                `id="listView"`

                `class="resultslist win-selectionstylefilled"`

                `aria-label="我的收藏中的电影"`

                `data-win-control="WinJS.UI.ListView"`

                `data-win-options="{`

                `itemTemplate: select('#dbItemtemplate'),`

                 `}">`

            `}"></div>`

        `</section>`

    `</div>`

`</body>`

`</html>`

### Home.js

`Home.js` 是我们编写额外代码的地方，这些代码为 `home.html` 页面提供交互功能。该脚本文件仅实现了 `ready` 函数。此函数在页面加载时被调用。在此函数内部，我们遍历 IndexedDB 的 Movies 对象存储，将其存入一个数组，并将该数组绑定到 `ListView`，如代码清单 4-10 所示。此页面还有一个 `itemInvoked` 函数，它附加到 `ListView` 上，当从 `ListView` 中选择一个项目时被调用。一旦被调用，该函数会使用 `WinJS.Navigation.navigate` 函数将用户导航到 `MovieDetail.html`（见代码清单 4-11）。该函数将详情页面的位置和选中的电影对象作为参数。

代码清单 4-10. 集合中的电影被绑定到 ListView 元素

`(function () {`

`"use strict";`

`WinJS.UI.Pages.define("/pages/home/home.html", {`

`// 每当用户导航到此页面时，都会调用此函数。它`

`// 用应用的数据填充页面元素。`

`ready: function (element, options) {`

`var listView = element.querySelector(".resultslist").winControl;`

`var tapBehavior = listView.tapBehavior;`

`listView.tapBehavior = tapBehavior;`

`listView.oniteminvoked = this._itemInvoked;`

`var collection = new Array();`

`var txn = MyCollection.db.transaction(["Movies"], "readonly");`

`var movieCursorRequest = txn.objectStore("Movies").openCursor();`

`movieCursorRequest.onsuccess = function (e) {`

`var cursor = e.target.result;`

`if (cursor) {`

`var data = cursor.value;`

`var movieData = {`

`movieId: data.id`

`, title: data.title`

`, year: data.year`

`, thumbnail: data.image`

`, poster: data.poster`

`, status: data.status`

`};`

`var newMovie = MyCollection.Movie.buildMovie(movieData);`

`collection.push(newMovie);`

`cursor.continue();`

`}`

`else {`

`listView.itemDataSource = new WinJS.Binding.List(collection).dataSource;`

`}`

`}`

`},`

`_itemInvoked: function (args) {`

`args.detail.itemPromise.done(function itemInvoked(item) {`

`WinJS.Navigation.navigate("/pages/details/movieDetail.html"`

`, { movieDetail: item.data });`

`});`

`},`

`});`

`})();`

### 设计电影详情页面

`MovieDetail.html` 页面是从主页或搜索结果页面重定向而来的，并显示其上一页面中选中的电影的详细信息。`MovieDetail.html` 还提供了添加或编辑电影对象的选项。此页面的标记包含一个 HTML 元素，该元素使用 WinJS 的 `data-win-bind` 属性绑定到 `Movie` 对象的属性。此页面还有两个应用栏按钮，允许我们保存或删除 `Movie` 对象，如图 4-5 所示。

代码清单 4-11. MovieDetail.html 包含用于显示选中电影详细信息的 HTML 元素

`<!DOCTYPE html>`

`<html>`

`<head>`

`<meta charset="utf-8" />`

`<title>movieDetail</title>`

`<!-- WinJS 引用 -->`

`<link href="//Microsoft.WinJS.1.0/css/ui-dark.css" rel="stylesheet" />`

`<script src="//Microsoft.WinJS.1.0/js/base.js"></script>`

`<script src="//Microsoft.WinJS.1.0/js/ui.js"></script>`

`<link href="/pages/details/movieDetail.css" rel="stylesheet" />`

`<script src="/pages/details/movieDetail.js"></script>`

`</head>`

`<body>`

`<div class="movieDetail fragment">`

`<header`

`aria-label="页眉内容"`

`role="banner">`

`<button`

`class="win-backbutton"`

`aria-label="返回"`

`disabled`

`type="button" />`

`<h1`

`class="titlearea win-type-ellipsis">`

`<span class="pagetitle">我的收藏</span>`

`</h1>`

`</header>`

`<section`

`aria-label="主要内容"`

`role="main">`

`<div`

`id="divDetail"`

`class="detailView">`

`<h3 id="title">编辑电影</h3>`

`<br />`

`<!--电影图片-->`

`<img`

`src="#"`

`data-win-bind="src: poster; alt: title" />`

`<!--电影标题-->`

`<label>标题</label>`

`<input`

`id="txtTitle"`

`type="text"`

`data-win-bind="value: title Binding.Mode.twoway" />`

`<br>`

`<!--电影发行年份-->`

`<label>年份</label>`

`<input`

`id="txtYear"`

`type="text"`

`data-win-bind="value: year Binding.Mode.twoway" />`

`<br>`

`<!--电影状态-->`

`<label>状态</label>`



`<select`

`id="status"`

`data-win-bind="selected: status; value: status Binding.Mode.twoway">`

`<option value="Avaliable">可借出</option>`

`<option value="Lend Out">已借出</option>`

`<option value="Rented">已租借</option>`

`</select>`

`<br />`

`</div>`

`</section>`

`</div>`

`<!--应用栏-->`

`<div`

`data-win-control="WinJS.UI.AppBar"`

`class="appBar"`

`id="appBar">`

`<!--保存电影按钮-->`

`<button`

`data-win-control="WinJS.UI.AppBarCommand"`

`data-win-options="{id:'saveButton', label:'保存', icon:'save',section:'global'}"/>`

`<!--删除电影按钮-->`

`<button`

`data-win-control="WinJS.UI.AppBarCommand"`

`data-win-options="{id:'deleteButton', label:'删除', icon:'delete',section:'global'}"/>`

`</div>`

`</body>`

`</html>`

![A978-1-4302-4993-1_4_Fig5_HTML.jpg](img/A978-1-4302-4993-1_4_Fig5_HTML.jpg)

图 4-5.

“我的收藏”应用显示电影详情，并带有用于保存和删除的应用栏

### MovieDetail.js

在这里，我们将传递给此页面的 `Movie` 对象绑定到页面 `ready` 函数内的 `div` 元素上。此函数（如代码清单 4-12 所示）还设置了保存和删除按钮的事件处理程序，这些处理程序进而调用 `Movie.js` 中的 `saveMovie`（见代码清单 4-4）和 `deleteMovie`（见代码清单 4-5）函数。

代码清单 4-12. 将 Movie 对象绑定到 div 元素以进行添加或删除

`WinJS.UI.Pages.define("/pages/details/movieDetail.html", {`

    `// 每当用户导航到此页面时，都会调用此函数。它`

    `// 用应用的数据填充页面元素。`

    `ready: function (element, options) {`

        `// TODO: 在此处初始化页面。`

        `movieDetail = options.movieDetail;`

        `var src = WinJS.Binding.as(movieDetail);`

        `var form = document.getElementById("divDetail");`

        `WinJS.Binding.processAll(form, src);`

        `document.getElementById("saveButton")`

             `.addEventListener("click", doClickSave, false);`

        `document.getElementById("deleteButton")`

            `.addEventListener("click", doClickDelete, false);`

        `if (movieDetail.fromSearch == true) {`

            `document.getElementById("deleteButton").disabled = true;`

            `document.getElementById("title").innerText = "添加到收藏";`

        `}`

    `}`

`});`

`function doClickSave() {`

    `MyCollection.Movie.saveMovie(movieDetail.id, movieDetail.title, movieDetail.year, movieDetail.image, movieDetail.poster, movieDetail.status);`

    `WinJS.Navigation.back();`

`}`

`function doClickDelete() {`

    `MyCollection.Movie.deleteMovie(movieDetail.id);`

    `WinJS.Navigation.back();`

`}`

尽管我们将元素绑定到了 `Movie` 对象的属性，但我们对元素所做的更改并不会反映到 `Movie` 对象中，因为 WinJS 不支持双向绑定。不过，借助 `WinJS.Binding.initializer` 函数，添加此功能相当容易。此函数在创建绑定时被调用。`WinJS.Binding.initializer` 允许访问源对象和目标对象及其属性，从而可以订阅目标元素的事件并将数据推送到源对象，如代码清单 4-13 所示。

代码清单 4-13. 使用 WinJS.Binding.initializer 定义双向绑定

`WinJS.Namespace.define("Binding.Mode", {`

      `twoway: WinJS.Binding.initializer(function (source, sourceProps, dest, destProps) {`

          `WinJS.Binding.defaultBind(source, sourceProps, dest, destProps);`

          `dest.onchange = function () {`

              `var d = dest[destProps[0]];`

              `var s = source[sourceProps[0]];`

              `if (s !== d) source[sourceProps[0]] = d;`

          `}`

      `})`

  `});`

定义完成后，我们只需将初始化器应用于绑定即可，如代码清单 4-14 所示。

代码清单 4-14. 在 HTML 元素中启用双向绑定

`<input type="text" data-win-bind="value: title Binding.Mode.twoway" />`

### 搜索电影

当我们使用搜索超级按钮进行应用级搜索时，会调用 `searchResults.html` 页面。此页面在 `ListView` 元素中显示匹配的结果（见代码清单 4-15）。结果显示在图 4-6 中。在 `ListView` 中显示电影信息与 `Home.html` 非常相似，但有一个例外：这里我们使用了两个项目模板，一个用于显示来自 Rotten Tomatoes 数据库的电影详情，另一个用于显示来自 IndexedDB 的电影详情，并通过 `searchResult.js` 中的 JavaScript 代码动态切换，如代码清单 4-16 所示。

代码清单 4-15. 从搜索超级按钮调用时，搜索页面在 ListView 中显示结果

`<!DOCTYPE html>`

`<html>`

`<head>`

`<meta charset="utf-8" />`

`<meta name="ms-design-extensionType" content="Search" />`

`<title>搜索合约</title>`

`<!-- WinJS 引用 -->`

`<link href="//Microsoft.WinJS.1.0/css/ui-dark.css" rel="stylesheet" />`

`<script src="//Microsoft.WinJS.1.0/js/base.js"></script>`

`<script src="//Microsoft.WinJS.1.0/js/ui.js"></script>`

`<link href="/css/default.css" rel="stylesheet" />`

`<link href="/pages/search/searchResults.css" rel="stylesheet" />`

`<script src="/js/data.js"></script>`

`</head>`

`<body>`

`<!-- 此模板用于显示下面声明的 ListView 中的每个项目。 -->`

`<!--用于显示来自 Rotten Tomatoes 数据库的搜索结果的 ItemTemplate -->`

`<div`

`id="onlineItemtemplate"`

`class="itemtemplate"`

`data-win-control="WinJS.Binding.Template">`

`<div class="item">`

`<img`

`class="item-image"`

`src="#" data-win-bind="src: image; alt: title" />`

`<div class="item-content">`

`<h3`

`class="item-title win-type-x-small win-type-ellipsis"`

`data-win-bind="innerHTML: title searchResults.title" />`

`<h4`

`class="item-subtitle win-type-x-small win-type-ellipsis"`

`data-win-bind="innerHTML: year searchResults.text" />`

`</div>`

`</div>`

`</div>`

`<!--用于显示来自 IndexedDB 的搜索结果的 ItemTemplate -->`

`<div id="dbItemtemplate"`

`class="itemtemplate"`

`data-win-control="WinJS.Binding.Template">`

`<div class="item">`

`<img`

`class="item-image"`

`src="#" data-win-bind="src: poster; alt: title" />`

`<div class="item-content">`

`<h3`

`class="item-title win-type-x-small win-type-ellipsis"`

`data-win-bind="innerHTML: title searchResults.title" />`

`<h4`

`class="item-subtitle win-type-x-small win-type-ellipsis"`

`data-win-bind="innerHTML: year searchResults.text" />`

`<h4`

`class="item-subtitle win-type-x-small win-type-ellipsis"`

`data-win-bind="innerHTML: status searchResults.text" />`

`</div>`

`</div>`

`</div>`

`<!-- 将要加载和显示的内容。 -->`

`<div class="searchResults fragment">`

`<!--页面标题-->`

`<header`

`aria-label="标题内容"`

`role="banner">`

`<button`

`class="win-backbutton"`

`aria-label="返回"`

`disabled`

`type="button" />`

`<div class="titlearea">`

`<h1 class="pagetitle win-type-ellipsis" />`

`<h2 class="pagesubtitle win-type-ellipsis" />`

`</div>`

`</header>`

`<section`

`aria-label="主要内容"`

`role="main">`

`<div`

`class="resultsmessage win-type-x-large">`

`没有与您的搜索匹配的结果。`

`</div>`

`<!--筛选区域-->`

`<div class="filterarea">`

`<ul class="filterbar"></ul>`

`<select class="filterselect" />`

`</div>`

`<!--ListView-->`

`<div`

`id="searchListView"`

`class="resultslist win-selectionstylefilled"`

`aria-label="搜索结果"`

`data-win-control="WinJS.UI.ListView" />`

`</section>`

`</div>`

`</body>`

`</html>`

![A978-1-4302-4993-1_4_Fig6_HTML.jpg](img/A978-1-4302-4993-1_4_Fig6_HTML.jpg)

图 4-6.

“我的收藏”应用显示搜索结果

### searchResult.js

`searchResult.js` 页面主要做三件事：获取结果数据并将其绑定到 `ListView`，动态切换模板，最后生成筛选器到页面，以便用户可以通过在线和收藏来筛选结果。



#### 动态模板更改

动态模板更改（参见代码清单 4-16）可以通过将函数 `itemTemplateFunction` 赋值给 `ListView` 的 `itemTemplate` 属性来实现。该函数根据 `Movie` 对象的 `isInCollection` 属性值返回一个 DOM 元素。

**代码清单 4-16.** 动态切换模板

`ready: function (element, options) {`

            `var listView = element.querySelector(".resultslist").winControl;`

            `// listView.itemTemplate = element.querySelector(".itemtemplate");`

            `listView.oniteminvoked = this._itemInvoked;`

            `listView.itemTemplate = itemTemplateFunction;`

            `this._handleQuery(element, options);`

            `listView.element.focus();`

        `}`

  `function itemTemplateFunction(itemPromise) {`

        `return itemPromise.then(function (item) {`

            `var itemTemplate = document.getElementById("onlineItemtemplate");`

            `if (item.data.isInCollection) {`

                `itemTemplate = document.getElementById("dbItemtemplate");`

            `};`

            `var container = document.createElement("div");`

            `itemTemplate.winControl.render(item.data, container);`

            `return container;`

        `});`

    `}`

#### 获取数据

当我们添加搜索合约页面时，Visual Studio 会自动包含满足搜索合约最低要求的必要代码。在 `searchResults.js` 中，有两个我们感兴趣的函数：`_handleQuery` 和 `_searchData`（参见代码清单 4-17）。`_handleQuery` 会依次调用 `_searchData` 函数。在 `_searchData` 函数中，我们通过调用 `loadFromDB` 和 `loadSearchResult` 方法，用搜索数据填充一个 `WinJS.Binding.List`。除了这两个函数，我们还会调用 `_generateFilters` 和 `_populateFilterBar` 函数。

**代码清单 4-17.** 处理搜索查询并将结果加载到数组中

`_handleQuery: function (element, args) {`

  `var originalResults;`

  `this._lastSearch = args.queryText;`

  `WinJS.Namespace.define("searchResults"`

   `, {`

      `markText: WinJS.Binding.converter(this._markText.bind(this))`

   `});`

  `this._initializeLayout(element.querySelector(".resultslist").winControl`

     `, Windows.UI.ViewManagement.ApplicationView.value);`

  `this._generateFilters();`

  `this._searchData(args.queryText, element, this);`

`},`

`// 此函数使用提供的查询的搜索结果填充 WinJS.Binding.List。`

`_searchData: function (queryText, element, object) {`

  `var originalResults;`

  `originalResults = MyCollection.Movie.loadFromDB(queryText);`

  `MyCollection.Movie.loadSearchResult(queryText).done(`

  `function (result) {`

    `for (var i = 0; i < result.length; i++)`

    `{`

        `originalResults.push(result[i]);`

    `}`

    `originalResults = new WinJS.Binding.List(originalResults);`

        `if (originalResults.length === 0) {`

            `document.querySelector('.filterarea').style.display = "none";`

        `} else {`

            `document.querySelector('.resultsmessage').style.display = "none";`

        `}`

        `object._populateFilterBar(element, originalResults);`

        `object._applyFilter(object._filters[0], originalResults);`

        `return originalResults;`

     `});`

  `}`

`});`

#### 生成筛选器

筛选器是在 `_generateFilters` 函数中创建的。根据 `isInCollection` 属性的值，我们为搜索结果添加两个筛选器，如代码清单 4-18 所示：一个用于展示 Rotten Tomatoes 的匹配结果，另一个用于展示来自 Indexed 数据库的匹配结果。

**代码清单 4-18.** 为搜索结果创建筛选器

`generateFilters: function () {`

 `this._filters = [];`

 `this._filters.push(`

  `{`

     `results: null`

     `, text: "全部"`

     `, predicate: function (item) {`

        `return true;`

      `}`

`});`

`this._filters.push(`

  `{`

     `results: null`

     `, text: "在线"`

     `, predicate: function (item) {`

        `return item.isInCollection === true;`

     `}`

  `});`

`this._filters.push(`

  `{`

     `results: null`

     `, text: "在我的收藏中"`

     `, predicate: function (item) {`

        `return item.isInCollection !== true;`

     `}`

  `});`

`}`

现在所有代码都已就位，当我们运行“我的收藏”应用时，首先会看到一个空白的开始屏幕，但我们可以使用搜索超级按钮搜索电影并将其添加到我们的电影收藏中。添加完成后，开始屏幕将如图 4-1 所示。

## 改进思路

“我的收藏”应用可以进一步开发和改进，使其成为一个功能完备的库存管理应用。以下是可以添加的一些功能：

*   你可以添加一个选项，使用第三方 API（如 [`http://www.thegamesdb.net/`](http://www.thegamesdb.net/) 和 Google Books）来搜索书籍或游戏。
*   目前，我们只能通过搜索 Rotten Tomatoes 数据库来添加电影到收藏。你可以提供一个添加临时条目的选项。
*   条形码扫描功能将允许用户通过快速扫描电影包装盒上的条形码来录入电影。
*   在 SkyDrive 或 Dropbox 中备份你的电影收藏。
*   增加高级搜索功能和筛选器的能力。
*   你可以将项目分类为书籍、电影、游戏等。

## 本章小结

在本章中，我们通过创建一个 Windows 8 JavaScript 应用，学习了如何使用 IndexedDB 作为本地存储选项。正如我们所看到的，IndexedDB API 是一个简单但功能强大的本地数据存储选项，尽管它与关系数据库有些不同。

还有一些 IndexedDB 封装库，如 IDBWrapper（ [`https://github.com/jensarps/IDBWrapper`](https://github.com/jensarps/IDBWrapper) `)`，可用于简化 IndexedDB 的使用。在下一章中，我们将继续探索本地存储选项，学习如何使用 Jet API 和应用程序存储。

