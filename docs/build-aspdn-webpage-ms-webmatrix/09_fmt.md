# 九、TechieTogs：一个示例电子商务网站

在过去的八章中，我们介绍了许多新技术、技能和技巧，并了解了如何应用它们来实现特定的编程目标。现在是时候通过构建一个现实的电子商务应用将 WebMatrix 应用于现实环境中了。

我们将构建的应用 TechieTogs 将是一个销售服装的电子商务网站。该网站面向公众的一面将包含购物网站上常见的所有元素，比如目录、购物车和收银台。产品目录将使用一系列只有网站管理员才能访问的页面进行管理，从而提供完整的 CRUD（创建、读取、更新和删除）功能。

我们将在接下来的三章中构建网站：

*   本章将着重于基础阶段：设计网站的核心基础设施，包括数据库、布局和网站结构。我们还将创建页面，允许用户浏览和搜索产品目录，并将利用网络助手添加社交网络功能。
*   第 10 章将帮助我们为网站添加更多功能，包括会员、购物车和结账流程。
*   最后的组件将在第 11 章中讨论，在那里我们将实现站点管理页面；这是站点管理员管理目录、查看和修改订单的地方。

在此过程中，我们将了解如何最好地利用 WebMatrix 和 ASP.NET 网页提供的功能丰富的环境，以帮助我们开发真实的网站。这将包括以下内容：

*   使用 Microsoft SQL Server Compact Edition 创建数据库来存储产品和订单数据
*   利用布局页面、助手和函数最大化代码重用
*   使用 WebMatrix 会员系统对用户进行认证并保护网站的各个部分
*   使用网络助手提供与流行社交网络和书签网站的互动
*   利用 ASP.NET 网页的 HTML 助手和验证，以提供最佳的用户体验。

## 开始使用

首先，我们需要在 WebMatrix 中创建一个新网站。选择基于空站点模板创建一个站点，并将其命名为`TechieTogs`。接下来，我们将花几分钟时间设置基本的站点基础设施。

### 页面布局

我们将利用 WebMatrix 布局页面为我们网站面向公众的一侧创建一个包含页眉和页脚部分的模板。我们随后在站点中创建的页面将把它们的内容放在这两个部分之间。这种方法将使将来更改网站设计变得容易，因为网站中的所有公共页面将使用单一布局。

在网站根目录下创建一个名为“共享”的文件夹。在这个文件夹中，创建两个名为“布局”和“局部”的子文件夹。我们将分别使用这些文件夹来组织布局和部分页面。

在布局文件夹内，创建一个名为`_Layout.cshtml`的新文件（见[图 9-1](#fig_9_1)）。该文件将包含应用中面向用户的页面的默认布局。

![images](img/square.jpg)

**注意**：默认情况下，IIS 不会将带有前导下划线（`_`）的页面直接发送到客户端浏览器。在这里，我们利用了这个约定，以这样的方式命名我们的布局页面。这将阻止用户直接浏览它们。

![images](img/0901.jpg)

**图 9-1。** 共享文件夹的结构，其中将包含我们所有的布局和部分页面

用以下内容替换`_Layout.cshtml`中 WebMatrix 生成的默认标记：

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <title>TechieTogs - @Page.Title</title>
        <link href="@Href("~/Css/Style.css")" rel="stylesheet" />
        @RenderSection("head", required: false)
    </head>
    <body>
        <div id="page">
            <div id="header">
                <p class="logo"><a href="@Href("~/")">TechieTogs</a></p>
            </div>
            <div id="content">
                @RenderBody()
            </div>
            <div id="footer">
                &copy;@DateTime.Now.Year TechieTogs. All rights reserved.
            </div>
        </div>
    </body>
</html>
```

在这个标记中，我们定义了一个 header 和 footer 部分，并包含了一个对 `RenderBody()` 方法的调用，页面的内容将插入到这个方法中。还要注意，我们已经定义了一个名为“head”的 `@RenderSection`，我们可以用它将代码和标记插入到页面的 `<head>` 标签中。然而，由于我们可能不希望在每个内容页面中都使用这个部分，我们通过将 `required` 参数设置为 `false` 将它标记为可选的：

```cshtml
@RenderSection("head", required: false)
```

在 `<title>` 标签中，我们输出存储在 `Page` 对象的 `Title` 属性中的值。这将使我们能够在每个内容页面中单独设置页面标题。

布局页面依赖于 CSS（级联样式表）文件来定义其外观。在站点的根目录下创建一个名为“Css”的新文件夹，并在其中添加一个名为`Style.css`的新样式表文件。`Style.css`的内容如下：

```css
/* General Styles
---------------------------------*/
*, html, body {
    margin: 0px;
    padding: 0px;
}
body {
    background-color:#efefef;
    color: #333;
    font-family: Verdana, Helvetica, Sans-Serif;
    font-size: .75em;
}
a:link {
    color: #333399;
    text-decoration: none;
}
a:visited {
    color: #333399;
    text-decoration: none;
}
a:hover {
    color: #a70202;
    text-decoration: none;
}
h1, h2 {
    margin-bottom: 10px;
}
input, select
{
    padding: 5px;
}
input[type="text"]
{
    border: 1px solid #cdcdcd;
}

/* Layout
---------------------------------*/
#page {
    margin: 0 auto;
    width: 960px;
    background-color: #fff;
}
#header {
    height: 60px;
}
#content, #footer {
    border-top: 1px solid #cdcdcd;
    clear: both;
    margin: 0px 10px 0px 10px;
    padding: 20px;
}
#footer {
    color:#cdcdcd;
    padding: 10px;
    text-align: center;
}
.logo a {
    float: left;
    margin: 15px;
    font-size: 3em;
}
```

这两个文件的组合定义了我们站点的默认布局页面。随着网站的发展，我们将在这两个文件中添加额外的元素。

![images](img/square.jpg)

**注**：如果你不熟悉级联样式表的使用，并希望找到进一步的信息，我强烈推荐安迪·巴德的优秀书籍 *CSS 掌握: 高级 Web 标准解决方案- 2<sup>nd</sup> Edition*，由 ed 之友出版。

让我们通过向站点添加一个默认页面来看看布局页面的运行情况。在站点根目录下创建一个名为`Default.cshtml`的文件，并用一段占位符文本替换默认标记（注意这里没有`<html>`、`<head>`和`<body>`标签，这些标签是由布局页面提供的，我们的内容页面被合并到布局页面中）：

```cshtml
@{
    Layout = "~/Shared/Layouts/_Layout.cshtml";
    Page.Title = "Home Page";
}

<h1>Home Page</h1>
<p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed nec interdum nisi.
</p>
```

Ut dui ligula, porttitor sit amet feugiat nec, sodales eget magna.

Donec id eros et felis vulputate porttitor euismod vel est.

Vivamus posuere interdum quam a faucibus. Mauris vestibulum cursus dictum.

Duis blandit eleifend metus, in suscipit arcu faucibus at.

Curabitur ipsum enim, molestie sit amet faucibus ac, vehicula ac libero.

Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos
himenaeos.

注意在页面顶部的代码块中，我们指定了布局页面并设置了`Page.Title`属性。我们不需要在这里定义`head`部分来匹配`_Layout.cshtml`中的`@RenderSection`调用，因为我们已经声明它是可选的。

通过按`F12`或单击`WebMatrix` IDE功能区控件中的“运行”按钮来运行该页。[图 9-2](#fig_9_2) 显示了输出到浏览器的页面:

![images](img/0902.jpg)

**图 9-2。** 包含占位符文本的默认页面，用于测试页面布局

现在我们有了一个工作布局页面，我们最终将使用它来显示我们的产品目录，是时候向我们的站点添加一个数据库了。

### 添加数据库

在本节中，我们将使用`WebMatrix` IDE创建一个新的SQL Server Compact数据库。该数据库将存储我们的应用运行所需的所有数据。这将包括与产品目录、订单和帐户成员资格相关的数据。

要向站点添加数据库，请使用`WebMatrix` IDE左下角的工作区选择器导航到数据库工作区。单击功能区控件的数据库部分中的新建数据库按钮(参见[图 9-3](#fig_9_3))向项目添加一个新的SQL Server Compact Edition数据库。

![images](img/0903.jpg)

**图 9-3。** 点击功能区控件中的“新建数据库”按钮，将数据库添加到项目中

在位于IDE左侧的导航窗格中右键单击数据库，并将数据库重命名为`TechieTogsData.sdf`。

#### 创建表格来存储产品目录

鉴于我们的第一项工作是创建一个产品目录，我们现在将为此创建表。我们将在开发过程中向数据库添加任何我们需要的附加表。对于产品目录，我们需要两个表。这两个表中的第一个将包含产品；第二个表将包含这些产品所属的类别。在我们的网站上，每个产品将被分配到一个单独的类别。

点击功能区控件中的新建表格按钮，使用`WebMatrix` IDE的集成表格编辑器，添加[表 9-1](#tab_9_1) 中描述的字段:

![images](img/t0901.jpg)

*   `productID`列将存储一个唯一的整数，我们将用它作为每个产品的参考。当向表中插入新行时，SQL Server Compact将自动生成此列的值。
*   `title`列将包含最多50个字符的产品名称。
*   `description`列将用于存储表中每个产品的最多200个字符的描述性文本。
*   `price`列的数据类型声明为`money`；该列用于存储货币数据值，并将存储每个产品的单价。
*   `keywords`列将保存与产品相关的一串不同的单词，这在用户执行产品搜索时可能会有用，但不一定会出现在产品`title`或`description`列中。
*   最后一列`category`是外键字段，用于将单个产品链接到产品类别。

在表格编辑器中添加完所有列后，单击IDE左上角的保存图标保存表格，并在出现提示时将表格命名为“产品”(参见[图 9-4](#fig_9_4)):

![images](img/0904.jpg)

**图 9-4。** `WebMatrix`表格编辑器中的`Products`表格和保存表格对话框

接下来，我们将创建`Categories`表。这个表将只包含两列:第一列将是唯一的类别ID，它将被`Products`表的`category`列引用，第二列将存储类别的标题。

点击Ribbon控件左侧的New Table按钮，输入[表 9-2](#tab_9_2) 中详述的两列:

![images](img/t0902.jpg)

创建完列后，将表格保存为“类别”。

#### 向表格中添加数据

为了在导航窗格中查看表格，右键单击`TechieTogsData.sdf`下的表格节点，并从上下文菜单中选择刷新。现在，双击`Categories`表，在数据视图中打开它。

在数据视图中，`WebMatrix` IDE允许我们通过直接在表中键入值来输入值。我们现在将使用这个方法来创建一些样本数据，但是稍后，在第11章中，我们将创建一个允许站点管理员在站点内执行这个功能的界面。

进入[图 9-5](#fig_9_5) 所示的三个类别。注意，在`categoryID`列中输入一个值会产生一个错误，因为它是一个标识列，其值只能由数据库生成。

![images](img/0905.jpg)

**图 9-5。** 输入到`Categories`表中的数值

接下来，我们将通过双击导航窗格中的`Products`表，并在编辑器中直接输入如图[图 9-6](#fig_9_6) 所示的数据，将一些样本数据添加到`Products`表中。

![images](img/0906.jpg)

**图 9-6。** 输入到`Products`表中的数值

现在我们有了一些合适的示例产品和类别，我们可以开始制作产品目录页面，以便向用户展示它们。

### 创建产品目录

产品目录可以分为两个主要部分:我们在每个页面上显示的类别列表和另一个显示所选类别的项目的页面。假设我们希望在每个页面上显示类别列表，那么实现这一点的最佳位置就是布局页面。

打开我们之前在共享文件夹中创建的`_Layout.cshtml`文件。在这个文件中，我们将插入一个对包含类别列表的逻辑和表示的部分页面的引用。类别列表将显示在页面左侧的一列中，因此请修改`_Layout.cshtml`中的标记，如下所示:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <title>TechieTogs - @Page.Title</title>
        <link href="@Href("~/Css/Style.css")" rel="stylesheet" />
        @RenderSection("head", required: false)
    </head>
    <body>
        <div id="page">
            <div id="header">
                <p class="logo"><a href="@Href("~/")">TechieTogs</a></p>
            </div>
            <div id="content">
                <div id="categories">
                    @RenderPage("~/Shared/Partials/_Categories.cshtml")
                </div>
                <div id="main">
                    @RenderBody()
                </div>
            </div>
            <div id="footer">
                &copy;@DateTime.Now.Year TechieTogs. All rights reserved.
            </div>
        </div>
    </body>
</html>
```

内容`<div>`现在有两个子`<div>`标签:一个包含对`RenderPage()`的调用，这将显示包含类别列表的部分页面，另一个包含对`RenderBody()`的现有调用，我们的主页内容将在这里呈现。

“类别”`<div>`中的`RenderPage()`方法调用从`/Shared/Partials`文件夹中请求一个名为`_Categories.cshtml`的部分页面。我们稍后将创建此页面。

首先，我们需要向 CSS 文件中添加一些样式，以便在主 `<div>` 左侧的 150 像素宽的列中布置与类别相关的 `<div>`。将以下内容添加到您的 `/Css/Style.css` 文件的底部：

```css
#categories {

    float:left;

    width:150px;

}

#main {

    float:right;

    width: 720px;

    margin-bottom: 20px;

    border-left: 1px solid #cdcdcd;

    padding-left:20px;

}
```

## 类别列表

现在我们已经准备好在布局页面中创建由 `RenderPage()` 方法请求的 `/Shared/Partials/_Categories.cshtml` 文件。我们用一个前导下划线来命名该页面，以防止 IIS 在用户直接浏览该页面时提供服务。将页面添加到项目中，并用以下内容替换默认标记:

```cshtml
@{

    var db = Database.Open("TechieTogsData");

    var sqlSelect = "SELECT * FROM Categories;";

}

<ul>

@foreach (var category in db.Query(sqlSelect))

{

    <li><a href="/Products/@category.categoryTitle">@category.categoryTitle</a></li>

}

</ul>
```

在这段代码中，我们从数据库中选择了所有类别，然后遍历查询结果，将每个类别标题以列表项的形式添加到一个 HTML 无序列表中。

列表项 `<li>` 的内容呈现为一个指向产品页面的超链接，我们将在下一节中创建该页面。这个超链接还传递 URL 中的 `categoryTitle` 字段的值。通过在超链接的 `href` 属性中传递 `categoryTitle`，而不是 `categoryID`，我们能够提供人类可读的、搜索引擎友好的 URL。

例如，要查看帽衫类别中的所有产品，而不是要求在 URL 中输入 `categoryID`:

```
http://domain-name/Products/2
```

用户可以直接浏览到:

```
http://domain-name/Products/hoodies
```

从搜索引擎优化(SEO)和可用性的角度来看，这显然是一个更简洁的解决方案。但是，这需要稍后做一些额外的工作，既要显示类别中的产品，又要确保不会创建重复的类别名称。

最后，我们将在样式表的底部添加三种新的 CSS 样式:

```css
#categories ul {

    border-bottom: 1px solid #cdcdcd;

    margin-bottom: 20px;

}

#categories ul li {

    list-style: none;

    border-top: 1px solid #cdcdcd;

    margin: 0;

    padding: 10px;

}

#categories ul li:hover {

    background-color: #ddd;

}
```

现在当你在浏览器中运行 `Default.cshtml` 时，你会看到页面左侧垂直列出的类别，如图 9-7 所示。

![images](img/0907.jpg)

**图 9-7.** 默认页面，左侧显示类别链接列表

该页面的内容在发送到用户的浏览器之前，由 WebMatrix 从三个来源(不包括样式表)进行组合。页眉和页脚来自布局页面 (`_Layouts.cshtml`)，类别列表由部分页面 (`_Categories.cshtml`) 生成，页面主体部分的内容由 `Default.cshtml` 生成。图 9-8 进一步说明了这一点。

这种布局页面技术对我们非常有用，因为我们现在只需将布局页面设置为 `/Shared/Layouts/_Layout.cshtml`，就可以在每一页上显示页眉、页脚和类别。如果我们想在未来对设计进行更改，我们可以在这一个文件中完成，而不必更改网站中的每个页面。记住:保持干燥——不要重复自己！

![images](img/0908.jpg)

**图 9-8.** 这三个文件组合起来呈现最终的输出

现在不要担心占位符文本。我们将在第 11 章中用更有用的东西来代替它。现在，我们需要专注于创建我们的产品列表页面。

## 产品列表页面

产品列表页面将显示所选类别中所有产品的摘要。每个产品摘要将包含一个到产品详细信息页面的链接，在这里我们将为用户提供下订单的能力。

在站点的根目录下创建一个名为 `Products.cshtml` 的新文件。在页面顶部输入以下代码块:

```cshtml
@{

    Layout = "~/Shared/Layouts/_Layout.cshtml";

    var categoryTitle = UrlData[0];

    if (categoryTitle.IsEmpty())

    {

        Response.Redirect("/Default");

    }

    Page.Title = categoryTitle;

    var db = Database.Open("TechieTogsData");

    var sqlSelect = "SELECT productID, title, price FROM Products " +

                "LEFT OUTER JOIN Categories ON Products.category = Categories.categoryID " +

                "WHERE Categories.categoryTitle = @0";

    var products = db.Query(sqlSelect, categoryTitle);

}
```

在这个代码块中，我们设置布局页面，从 `UrlData` 集合中获取类别标题，该集合包含作为 URL 的一部分传递的任何数据，并将其赋给变量 `categoryTitle`。接下来，我们检查 `categoryTitle` 变量的值是否为空，如果为空，则将用户重定向回默认页面:

```cshtml
var categoryTitle = UrlData[0];

if (categoryTitle.IsEmpty())

{

    Response.Redirect("/Default");

}
```

然后我们将 `Page` 的 `Title` 属性设置为 `categoryTitle`，并打开一个到 `TechieTogsData` 数据库的连接:

```cshtml
Page.Title = categoryTitle;

var db = Database.Open("TechieTogsData");
```

接下来，我们创建检索所选类别中所有产品的 `productID`、`title,` 和 `price` 所需的 SQL。

为了提供用户和 SEO 友好的 URL，我们只将类别列表中链接的类别标题传递给页面。因为我们在 `Products` 表中只存储每个产品的类别 ID，所以我们需要在 `SELECT` 语句中的 `Products` 和 `Categories` 之间执行一个 SQL `LEFT OUTER JOIN`，以便在 `WHERE` 子句中使用 `Categories.categoryTitle` 作为标准。

> **注意** 如果你以前从未遇到过 SQL 连接，不要担心；只要相信代码能做到它所说的。然而，如果你像我一样，无法忍受不知道某些东西是如何工作的，那么看看位于 http://msdn.microsoft.com/en-us/library/ms191472.aspx 的 MSDN 在线图书馆的“使用连接”页面。

最后，我们对数据库调用 `Query()` 方法，将 SQL 语句和 `categoryTitle` (代替 `@0` 插入到查询中)作为参数传入:

```cshtml
var sqlSelect = "SELECT productID, title, price FROM Products " +

            "LEFT OUTER JOIN Categories ON Products.category = Categories.categoryID " +

            "WHERE Categories.categoryTitle = @0";

var products = db.Query(sqlSelect, categoryTitle);
```

现在，我们将向页面主体添加一些标记和 Razor 代码，以显示所选类别中包含的产品摘要。每个产品摘要将显示在一个 HTML 无序列表中，并将说明产品的标题和价格。产品标题将提供到产品详细信息页面的链接，我们将在下一节中创建该页面。从产品详细信息页面，客户可以将商品添加到他或她的购物车中。为了清晰起见，我们还将在用户界面中提供一个指向同一页面的“更多详细信息”链接，以防用户没有意识到产品标题是一个超链接。

将以下代码添加到页面中刚刚添加的代码块的正下方，移除任何默认标记:

```razor
<div id="contentTitle">

    <h1>@categoryTitle</h1>

</div>

@if (products.Count() == 0)

{

    <p>

        No items found in this category.

        Try browsing one of the categories listed to the left.

    </p>

}

else

{

    <ul id="productsList">

        @foreach (var item in products) {

            <li>

                <h3>
                    <a href="/ProductDetails/@item.productID">@item.title</a>

                </h3>

                <p class="price">

                    £@item.price

                </p>

                <p>

                    <a href="/ProductDetails/@item.productID" class="detailsButton">

                        More Details

                    </a>

                </p>

            </li>

        }

    </ul>

}
```

这里，我们向页面添加了一个`<h1>` header 标签，显示类别标题。接下来，我们检查对由`Database`对象的`Query()`方法返回的`IEnumerable<dynamic>`的`Count()`方法的调用结果，以查看是否有任何行被返回（即，所选类别包含至少一个产品）。如果没有返回任何行，我们会向用户显示一条有用的消息:

```razor
@if (products.Count() == 0)

{

    <p>

        No items found in this category.

        Try browsing one of the categories listed to the left.

    </p>

}
```

如果在类别中至少找到了一个产品，我们使用一个`foreach`循环迭代查询结果，将每个产品作为一个列表项添加到一个无序列表中:

```razor
<ul id="productsList">

    @foreach (var item in products) {

        <li>

            <h3>

                <a href="/ProductDetails/@item.productID">@item.title</a>

            </h3>

            <p class="price">

                £@item.price

            </p>

            <p>

                <a href="/ProductDetails/@item.productID" class="detailsButton">

                    More Details

                </a>

            </p>

        </li>

    }

</ul>
```

下面的 CSS 将被添加到`/Css/Style.css`的底部，样式化`<h1>`标题标签和`productsList`无序列表。CSS 在页面上以三列显示产品（参见[图 9-9](#fig_9_9)）:

```css
#main h1 {

    border-bottom: 1px dashed #cdcdcd;

}

/* Product List

---------------------------------*/

#productsList {

    list-style: none;

    margin: 0px;

    padding: 0px;

}

#productsList li{

    float: left;

    margin: 12px;

    width: 215px;

}

#productsList h3 {

    font-size: 1.75em;

    font-weight: normal;

    margin-bottom: 5px;

    padding: 0px;

}

#productsList .price {

    font-size: 1em;

    font-style: italic;

    color: #999;

}
```

![images](img/0909.jpg)

**图 9-9。** 显示 t 恤类别产品摘要的产品页面

### 产品详情页面

我们产品目录的最后一页将显示完整的产品详细信息，并为用户提供一种将产品添加到购物车的方式。我们将在下一章中实现购物车和结帐，所以在这一节中，我们将简单地在产品页面中提供 UI 来实现这一点。

该页面的代码相当简单，所以让我们直接开始吧。在站点的根目录下创建一个名为`ProductDetails.cshtml`的页面，并用下面的代码块替换自动生成的内容:

```razor
@{

    Layout = "~/Shared/Layouts/_Layout.cshtml";

    var productID = !UrlData[0].IsEmpty() ? UrlData[0] : "0";

    var db = Database.Open("TechieTogsData");

    var sqlSelect = "SELECT * FROM Products WHERE productID = @0";

    var product = db.QuerySingle(sqlSelect, productID);

}
```

在这段代码中，我们从设置布局页面并从`UrlData`获取`productID`开始。如果`UrlData[0]`不包含空字符串，我们使用 C# 三元运算符（`?:`）将`UrlData[0]`参数的值赋给变量`productID`。

如果`UrlData[0]`包含一个空字符串，即 URL 中没有传递产品 ID，我们将`productID`变量设置为`"0"`。因为`Products.productID`列已经被定义为一个自动生成的标识字段，所以我们可以确定表中永远不会有`productID`为零的产品行。

```razor
var productID = !UrlData[0].IsEmpty() ? UrlData[0] : "0";
```

接下来，我们打开一个到`TechieTogsData`的数据库连接，使用`Database`对象上的`QuerySingle()`方法，拉出带有匹配`productID`的行，并传入包含 SQL `SELECT`语句和`productID`的变量。

现在我们已经设置了初始数据，我们可以添加一些标记和 Razor 代码来显示产品细节和订单。在我们刚刚添加的代码块下面插入以下内容:

```razor
@if (product == null)

{

    <p>

        Unable to fetch product details.

        Try browsing one of the categories listed to the left.

    </p>

}

else

{

    Page.Title = product.title;

    <text>

        <h1>@product.title</h1>

        <div id="productDetails">
            <p class="price">

                £@product.price

            </p>

            <p>@product.description</p>

        </div>

        <div id="orderForm">
```

# 增加社交网络功能

在这一部分中，我们将利用 `ASP.NET` 网络助手包将社交网络功能添加到我们的产品目录中。特别是，我们将在产品详情页面中添加 Twitter、脸书和 Google +1 按钮。这将允许用户轻松地与朋友/关注者共享目录中他们喜欢的项目的链接。

导航到网站工作区，并使用内容窗格中的链接打开 `ASP.NET` 网站管理网站。输入密码，并在提示时删除 `/App_Data/Admin/_Password.config` 文件文件名中的前导下划线。

接下来，在包管理器中搜索 `ASP.NET Web` 助手库 1.15 和 `Google +1` 助手 0.1.1 包，并单击这两个包旁边的安装按钮。

![images](img/square.jpg) **注意** 关于如何使用 `WebMatrix` 软件包管理器安装软件包的更详细的解释可以在“[第 8 章](08.html#ch8)-使用 Web 助手软件包”中找到，特别是，本章还包括关于使用 `ASP.NET Web` 助手库包的详细说明。

## Google +1 助手包

在你的页面上显示一个 `Google +1` 按钮可以让 `Google +` 用户在网上公开推荐页面。

当您安装 `Google +1` 助手包时，包管理器向您的项目添加了一个文件：`App_Code/GooglePlusOne.cshtml`。这个文件只有一个助手方法，`PlusOneButton()`。它有三个可选参数，在下面的表 9-3 中列出。在软件包安装的 `App_Code/GooglePlusOne.cshtml` 文件中可以看到 `Languages`、`Sizes`、`DisplayTypes` 枚举的值。

![images](img/t0903.jpg)

要将 `Google +1` 按钮插入到名为 `PlusOneButton()` 方法的页面中，需要设置任意可选参数。例如，下面的代码显示了图 9-11 中所示的按钮：

```cshtml
@GooglePlusOne.PlusOneButton(language: GooglePlusOne.Languages.EnglishUK,
                             size: GooglePlusOne.Sizes.Tall)
```

![images](img/0911.jpg)
*图 9-11。由 `PlusOneButton()` 方法呈现的 `Google +1` 按钮*

## 添加 Google +1、Twitter 和脸书按钮

在 `WebMatrix IDE` 中打开 `ProductDetails.cshtml` 文件，并将下面以粗体突出显示的 `<fieldset>` 添加到 `orderForm` `<div>` 的底部：

```html
<div id="orderForm">
    <form action="/Cart" method="post">
        <fieldset>
            <legend>Place Order</legend>
            <p>
                <label for="size">Size:</label>
                <select name="size">
                    <option value="S">Small</option>
                    <option value="M">Medium</option>
                    <option value="L">Large</option>
                    <option value="XL">Extra Large</option>
                </select>
            </p>
            <p>
                @Html.Hidden("productID", productID)
                @Html.Hidden("price", product.price)
                <input type="submit" value="Add to Cart" />
            </p>
        </fieldset>
    </form>
</div>
```

这段代码执行的第一个任务是检查查询是否返回了产品。如果没有产品被退回，它会向用户显示一条有用的消息：

```cshtml
@if (product == null)
{
    <p>
        Unable to fetch product details.
        Try browsing one of the categories listed to the left.
    </p>
}
```

为了考虑已被退回的产品，我们将页面标题设置为产品标题的值，并将产品详细信息呈现在页面上。除了产品详情，我们还展示了一份订单。订单表单首先包含一个下拉列表，用户可以从中选择他或她需要的产品尺寸，其次包含两个存储产品 ID 和价格的隐藏字段，最后包含一个提交按钮，客户可以使用该按钮将产品添加到购物车中。注意，`<form>` 标签的 `action` 和 `method` 属性指定我们希望数据被 `post` 到 `Cart.cshtml` 页面。在这里，我们将只为订单定义基本的 UI；表单将其值发送到 `Cart.cshtml`，我们将在下一章实现它。

剩下的工作就是通过向默认样式表添加以下样式来设置页面样式，`/Css/Style.css`：

```css
/* Product Details ---------------------------------*/
#productDetails {
    float: left;
    width: 450px;
}
#productDetails .price {
    font-size: 1em;
    font-style: italic;
    color: #999;
    margin-bottom: 10px;
}
#orderForm {
    float:left;
}
#orderForm fieldset {
   width: 230px;
    margin: 0px;
    padding: 10px;
    border: 1px solid #cdcdcd;
}
#orderForm legend {
    font-weight: bold;
    padding:0px 10px 0px 10px;
}
#orderForm label {
    font-weight: bold;
    padding-right: 5px;
}
#orderForm p {
    padding: 5px 0px 5px 0px;
}
#orderForm input[type="submit"] {
    margin-top:20px;
    padding: 5px;
    width: 100%;
}
```

从默认页面运行项目，选择一个类别和一个产品，然后你会看到一个类似于图 9-10 中的页面。

![images](img/0910.jpg)
*图 9-10。产品详情页面*

```markdown
@Html.Hidden("price", product.price)

<input type="submit" value="Add to Cart" />

</fieldset>

</form>

<fieldset>
<legend>Share</legend>
<p>
@GooglePlusOne.PlusOneButton()
</p>
<p>
@Twitter.TweetButton(tweetText: "Check this out on the TechieTops site!",
                    userName: "stevelydford",
                    dataCount: "horizontal")
</p>
<p>
@{ string currentUrl = Request.Url.ToString(); }
@Facebook.LikeButton(currentUrl,
                     width:230,
                     buttonLayout:"standard",
                     height:25,
                     showFaces:false)
</p>
</fieldset>

</div>

Google +1 按钮、Twitter tweet 按钮和脸书 like 按钮现在将直接显示在订单下方(见图 9-12)。

![images](img/0912.jpg)

*图 9-12。添加到产品详情页面的 Google +1、Twitter 和脸书按钮*

### 搜索目录

除了提供按类别浏览目录的能力，我们还希望用户能够在数据库中搜索产品。在这一节中，我们将通过创建一个包含搜索表单的部分页面来为我们的站点添加这个特性，我们将在布局页面中呈现这个页面。当用户提交搜索表单时，他或她将被带到一个单独的页面，该页面将查询数据库并显示搜索结果。

因此，让我们从将搜索表单添加到布局页面开始。将名为`_Search.cshtml`的文件添加到`/Shared/Partials`文件夹中。用以下形式替换自动生成的内容:

```html
<form action="/Search.cshtml" method="post">
    @Html.TextBox("searchTerm")
    <input type="Submit" value="Search" />
</form>
```

这个部分页面呈现了一个非常简单的表单，只包含一个文本框和一个提交按钮。表单属性被设置为在`/Search.cshtml`将控件的值发送到我们的搜索页面。

现在让我们将搜索表单添加到布局页面。打开`/Shared/Layouts/_Layout.cshtml`并修改标题`<div>`以匹配以下示例:

```html
<div id="header">
    <p class="logo"><a href="@Href("~/")">TechieTogs</a></p>
    <div id="headerRight">
        <div id="search">@RenderPage("~/Shared/Partials/_Search.cshtml")</div>
    </div>
</div>
```

我们将把下面的样式添加到样式表的`/Css/Style.css`处，它将搜索表单放置在页面标题的右侧(见图 9-13 ):

```css
#headerRight{
    float:right;
    margin-right: 20px;
}
#search {
    margin-top: 40px;
    text-align: right;
}
```

![images](img/0913.jpg)

*图 9-13。添加到布局页面页眉的搜索表单*

现在我们已经有了搜索表单，向站点的根目录添加一个新文件`Search.cshtml`；这将是接受表单发布数据、查询数据库并显示结果的页面。删除 WebMatrix 生成的标记，并输入以下内容:

```csharp
@{
    Layout = "~/Shared/Layouts/_Layout.cshtml";
    Page.Title = "Catalog Search";
    var db = Database.Open("TechieTogsData");
    var searchWords = Request["searchTerm"].Split(' ');
    IEnumerable<dynamic> result = Enumerable.Empty<string>();
    var sqlSelect = "SELECT productID, title FROM Products WHERE " +
                    "title LIKE @0 OR description LIKE @0 OR keywords LIKE @0";
    foreach(var word in searchWords)
    {
        result = result.Concat(db.Query(sqlSelect, "%" + word + "%").ToList());
    }
}
```

这段代码的前三行设置布局页面和标题，并打开到`TechieTogsData`数据库的连接。用户可能决定在搜索文本框中输入多个单词，所以下一行获取发送到页面的`searchTerm`表单项的值，并使用一个空格字符作为分隔符将其拆分成一个字符串数组。

```csharp
var searchWords = Request["searchTerm"].Split(' ');
```

调用`Split()`方法返回的数组的每个元素现在包含一个单独的单词。

为了在数据库中搜索多个单词，我们将对每个单词执行单独的数据库查询，选择单词与`title`、`description`或`keywords`列匹配的所有行。我们将把所有独立的查询结果连接到一个名为`result`的`IEnumerable<dynamic>`变量中，并对其进行迭代以向用户显示组合结果。

为了实现这一点，我们首先需要实例化一个空的`IEnumerable<dynamic>`:

```csharp
IEnumerable<dynamic> result = Enumerable.Empty<string>();
```

当稍后调用`IEnumerable.Concat()`扩展方法时，执行该实例化失败将导致“使用未赋值的局部变量”编译器错误。

然后，我们定义 SQL 语句，该语句将用于查询`Products`表并遍历`searchWords`数组，对数组中的每个单词执行 SQL。我们通过将由`Database.Query()`方法返回的`IEnumerable<dynamic>`传递给`Concat()`扩展方法，将每个单独查询的结果附加到名为`result`的`IEnumerable<dynamic>`中:

```csharp
var sqlSelect = "SELECT productID, title FROM Products WHERE " +
                "title LIKE @0 OR description LIKE @0 OR keywords LIKE @0";
foreach(var word in searchWords)
{
    result = result.Concat(db.Query(sqlSelect, "%" + word + "%").ToList());
}
```

在代码块下添加下面的标记和 Razor 代码，它在一个 HTML 无序列表中向用户显示结果。这可以通过简单地迭代结果集合并呈现一个指向产品详细信息页面的超链接来实现:

```html
<h1>Search Results</h1>
<p>@result.Count() products found matching: <em>@Request["searchTerm"]</em></p>
<ul id="searchResult">
    @foreach (var item in result)
    {
```

### 然后，将以下样式添加到`/Css/Style.css`中，以格式化搜索结果。

```css
/* Search Results
---------------------------------*/
#searchResult li {
    margin-top: 10px;
    font-size: 1.2em;
    list-style: none;
}
```

当用户执行搜索时，他或她会看到一个类似于图 9-14 所示的结果页面。

![images](img/0914.jpg)

`图 9-14。显示给用户的搜索结果`

### 自定义错误页面

虽然尝试处理任何可能的用户操作并防止错误是很好的编码实践，但是处理所有这些操作几乎是不可能的任务。

目前，如果您的应用中出现错误，用户将会看到一个类似于[图 9-15](#fig_9_15) 的错误页面（如果错误来自 IIS），或者类似于[图 9-16](#fig_9_16) 的错误页面（如果错误是由 ASP.NET 运行时产生的）。

![images](img/0915.jpg)

`图 9-15。IIS 产生的 HTTP 403 错误页面`

![images](img/0916.jpg)

`图 9-16。ASP.NET 运行时产生的错误页面`

虽然这些页面在开发过程中可以提供丰富的信息，但是如果用户遇到错误时，向他们呈现一个更友好的页面会更好。幸运的是，在 ASP.NET 网页中这是一个相对简单的任务。

#### 显示默认错误页面

首先，我们需要显示一个错误页面。在站点的根目录下创建一个名为`Error.cshtml`的新文件，并用以下内容替换默认标记：

```cshtml
@{
    Layout = "~/Shared/Layouts/_Layout.cshtml";
    Page.Title = "ERROR";
}

<h1>ERROR</h1>
<p>
    Unfortunately an error has occurred and
    we were unable to process your request.
</p>
<p>
    <br />Please try browsing the categories
    listed on the left to view our full
    product range.
</p>
```

自定义错误页面配置在 ASP.NET 网站的`Web.config`文件中。假设我们的站点中目前没有一个`Web.config`文件，那么在根文件夹中添加一个。你会发现`Web.Config (4.0)`文件类型被列为新文件对话框的“全部”选项卡下的最后一项（参见[图 9-17](#fig_9_17)）。

![images](img/0917.jpg)

`图 9-17。给你的应用添加一个 Web.config 文件`

`Web.config`文件是一个基于 XML 的文件，包含 ASP.NET 网站可用的各种配置选项的信息。该文件将已经创建了一些基本内容。将文件修改为如下所示：

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
        <compilation debug="false" targetFramework="4.0" />
        <customErrors mode="On" defaultRedirect="/Error"/>
    </system.web>
</configuration>
```

我们刚刚添加的`customErrors`元素告诉服务器显示在`defaultRedirect`属性值中指定的页面。现在，用户看到的不是图 9-15 或图 9-16 中的默认错误页面，而是图 9-18 中的页面。

要测试这个页面，您需要生成一个错误。一种方法是浏览到`ProductDetails.cshtml`，在 URLData 中传递一个无效的产品 id。例如：

```
http://localhost:<port>/ProductDetails/2h
```

![images](img/0918.jpg)

`图 9-18。自定义错误页面`

`Web.config`中的`customErrors`元素的`mode`属性可以包含三个可能值之一：`On`、`Off`或`RemoteOnly`。将属性设置为`On`或`Off`分别启用或禁用自定义错误页面。然而，从开发的角度来看，最有用的值通常是`RemoteOnly`，它指定自定义错误只显示给远程客户端，而 ASP.NET 错误通常显示有用的调试信息，显示给`localhost`。

#### 404–未发现错误

每当 web 服务器或 ASP.NET 遇到错误时，我们实现的自定义错误页面将显示友好的错误页面，如图 9-18 所示。然而，如果用户浏览到一个不存在的页面，他或她仍然会收到默认的 IIS HTTP 错误 404 页面，如图[图 9-19](#fig_9_19) 所示：

![images](img/0919.jpg)

`图 9-19。默认 IIS 404 未找到错误页面`

与默认错误页面一样，我们可以通过`Web.config`文件指示 WebMatrix 显示一个定制的 404 页面。修改您的`Web.config`文件，添加下面代码示例中突出显示的`<system.webServer>`元素：

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
        <compilation debug="false" targetFramework="4.0" />
        <customErrors mode="On" defaultRedirect="/Error"/>
    </system.web>

    <system.webServer>
        <httpErrors errorMode="Custom">
            <remove statusCode="404" subStatusCode="-1" />
            <error statusCode="404" subStatusCode="-1"
                prefixLanguageFilePath=""
                path="../Error/404"
                responseMode="Redirect" />
        </httpErrors>
    </system.webServer>
</configuration>
```

这个新元素指示 IIS 将 404 错误重定向到`../Error.cshtml`页面，在 URL 中传递一个值`404`。

我们将通过修改`Error.cshtml`页面来使用 UrlData，如果相关的话，显示“文件未找到”消息。对下面突出显示的`Error.cshtml`页面进行更改：

```cshtml
@{
    Layout = "~/Shared/Layouts/_Layout.cshtml";
    var message = UrlData[0] == "404" ? "File Not Found" : "ERROR!";
    Page.Title = message;
}

<h1>@message</h1>
<p>
    Unfortunately an error has occurred and
    we were unable to process your request.
</p>
<p>
    <br />Please try browsing the categories
    listed on the left to view our full
    product range.
</p>
```

这段代码检查参数`UrlData[0]`的值，并相应地设置变量`message`的值。然后用`message`变量的值来设置页面标题和`<h1>`标签的内容。

结果页面如[图 9-20](#fig_9_20) 所示。

![images](img/0920.jpg)

`图 9-20。自定义 404-未找到错误页面`

### 总结

在这一章中，我们已经完成了电子商务应用的第一部分，TechieTogs。我们有一个完整的、动态的、数据驱动的产品目录，它链接到 SQL Server Compact Edition 数据库，允许用户按类别浏览产品。

我们在产品详情页面添加了社交网络功能，允许用户在 Twitter、脸书和 Google+ 上分享我们产品的链接，并实现了搜索功能，帮助用户在目录中找到产品。

最后，我们定义了一个定制的错误页面，以便在必要时向用户显示友好的错误和“文件未找到”消息。

在下一章中，我们将添加一个购物车、结帐功能和会员系统。