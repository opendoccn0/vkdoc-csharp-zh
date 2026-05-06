# 排版后的文本

`@]p]Oanre_a*mqanu` 方法引用的成功回调函数包含三个参数：第一个是结果对象，第二个是数据服务上下文，最后一个参数是服务操作（这是 URI 末尾的查询字符串）。结果对象包含数据服务请求响应中返回的实体。`Ouo*@]p]*@]p]Oanre_a` 客户端库会自动将请求的 HTTP Accept 头设置为 JSON，确保响应采用 JavaScript 原生的 JSON 格式。这个 JSON 对象就是您可以在成功回调中处理的结果对象。您可以使用 JavaScript 中结果对象包含的数据来操作 HTML DOM 并在标记中渲染数据（参见图 5-5）。

**最终用户 PC**

**Web 服务器**

**浏览器**

**网站**

用户输入 URI

HTTP GET 请求

1.

Page.aspx

Page.aspx

HTML 响应

用户点击按钮

HTTP GET 请求

2.

XMLHTTP

JSON 响应

Service.svc

**图 5-5.** *使用 XMLHTTP 的 ASP.NET AJAX 客户端模型*

#### 绑定数据

当前随 ASP.NET 3.5 一起提供的 Microsoft AJAX 库版本，并未像服务器端模型那样提供对数据绑定的原生支持。

这意味着您需要手动编写 JavaScript 代码来将 HTML 元素渲染到 DOM 中，或者依赖第三方解决方案来解决此问题。

第 5 章 ASP.NET 与 AJAX 解决方案

**181**

幸运的是，ASP.NET 团队通过 CodePlex 上提供的 ASP.NET AJAX 预览版提供了一个解决方案。在撰写本文时，当前版本的预览版是 ASP.NET AJAX 4.0 Preview 2。这可能会在未来 12 个月内继续发展，但您可以从 ASP.NET CodePlex 网站 `dppl6++sss*_kàlhat` `ki+]oljap` 获取最新信息。虽然无法保证此预览版中包含的功能会全部进入下一版 ASP.NET，但所演示的数据绑定功能很可能会随着时间的推移演变为原生支持。

使用此预览库，您可以像处理服务器端数据绑定控件一样，以类似的方式对 HTML 标记进行模板化。这创建了更清晰的客户端 JavaScript，实现了标记与数据服务返回的数据之间的关注点分离。清单 5-3 显示了 HTML 中模板的语法（此代码用于后面的练习 5-2）。

**清单 5-3.** *示例模板 HTML*

```
8èrè9@]p]Pailh]pa_h]oo9Ïouo)pailh]paÏ:
8d/:?qopkianÈww?qopkianÈyy8+d/:
J]ia68ol]j:wwO]hqp]pekj@ao_nelpekj'##'BenopJ]ia'##'H]opJ]iayy8+ol]j:
8^n+:
@]pakb>enpd68ol]j:ww@]paKb>enpd*bkni]p$#II+``+uuuu#%yy8+ol]j:8^n+:
Cajàn68ol]j:wwCajànJ]iayy8+ol]j:8^n+:
8+èr:
```

此模板 HTML 被 `Ouo*QE*Pailh]pa` 类用作模板，为集合中的每个项目生成 HTML。针对此模板执行数据绑定的关键 JavaScript 代码如清单 5-4 所示（此代码用于后面的练习 5-2）。

**清单 5-4.** *处理模板化的 JavaScript 代码*

```
++cappdapailh]paahaiajp^uè_]hhà@]p]Pailh]paqoejc capodknp_qpbqj_pekj
r]npailh]pa9jasOuo*QE*Pailh]pa$ cap$@]p]Pailh]pa%%7

***

++hkklnkqjòa]n_dnaoqhpo(_na]pejcejop]j_aokbpdapailh]paejpda
++`]p]_kjp]ejanahaiajp
bkn$r]ne9,7e8naoqhp*hajcpd7e''%w
    pailh]pa*_na]paEjop]j_a$`]p]?kjp]ejan(
    w
        ?qopkianÈ6naoqhpWeY*?qopkianÈ(
        BenopJ]ia6naoqhpWeY*BenopJ]ia(
        H]opJ]ia6naoqhpWeY*H]opJ]ia(
        CajànJ]ia6naoqhpWeY*Cajàn*CajànJ]ia(
        O]hqp]pekj@ao_nelpekj6naoqhpWeY*O]hqp]pekj*O]hqp]pekj@ao_nelpekj(
        @]paKb>enpd6naoqhpWeY*@]paKb>enpd
    y%
y7
```

**182**

第 5 章 ASP.NET 与 AJAX 解决方案

### 练习 5-2：使用 ASP.NET AJAX 消费数据服务

在本练习中，您将使用上一个练习开始时使用的起始服务，并采用 ASP.NET AJAX 中的客户端中心模型来消费一个私有数据服务。您将开发的页面将允许您调用数据服务，按姓氏搜索客户。您将使用数据服务 AJAX 库调用该服务，并将 JSON 响应绑定到 JavaScript 中的 HTML DOM，从而在浏览器上渲染 HTML。本练习的代码可以从 Apress 网站 (`dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà`) 下载；您可以在 `atan_eoa1) 2` 下找到它。

**1.** 在 Visual Studio 中打开起始解决方案，并检查它是否正在运行，就像您在练习 5-1 开始时所做的那样。

**2.** 向网站添加一个名为 `=ll[O_nelpo` 的文件夹。在此文件夹中，放置从 CodePlex 下载的数据服务库和模板库的脚本（即 `@]p]Oanre_a*à^qc*fo` 和 `Ie_nkokbp=f]tPailh]pao*à^qc*fo`）。请记住在文件夹中包含这些脚本的调试版和发布版。

**3.** 右键单击网站，从菜单中选择“添加”>“新建项”。从模板列表中选择“Web 窗体”，并将页面命名为 `@ab]qhp*]olt`。重复此过程，这次向网站添加“样式表”模板。将样式表命名为 `_kiikj*_oo`。

**4.** 打开 `@ab]qhp*]olt` 文件。现在您将向页面添加核心 HTML 标记。将 `_kiikj*_oo` 文件拖到 HTML 的头部区域，以创建一个指向该样式表的链接元素。添加一个标题元素、两个输入元素（一个文本框和一个按钮）以及一个 div 元素。

向页面添加一个 `O_nelpI]j]can` 服务器控件，其中包含两个脚本引用，分别指向添加到 `=ll[O_nelpo` 文件夹的两个脚本库。生成的标记如下：

```
8!<L]caH]jcq]ca9?=qpkArajpSenaql9pnqa?kàBeha9@ab]qhp*]olt*_o
Ejdanepo9[@ab]qhp!:
8@K?PULAdpihLQ>HE?Î)++S/?++@P@TDPIH-*,Pn]joepekj]h++AJ
dppl6++sss*s/*knc+PN+tdpih-+@P@+tdpih-)pn]joepekj]h*`p`:
8dpihtihjo9dppl6++sss*s/*knc+-555+tdpih:
8da]`nqj]p9oanran:
8pepha:Oa]n_d_qopkiano^uh]opj]ia8+pepha:
8hejgdnab9_kiikj*_oonah9opuhaodaappula9patp+_oo+:
8+da]`:
8^kù:
8bkniè9bkni-nqj]p9oanran:
8d-:Oa]n_d_qopkiano^uh]opj]ia8+d-:
8èr:
8]ol6O_nelpI]j]cannqj]p9oanranE@9O_nelpI]j]can:
8O_nelpo:
8]ol6O_nelpNabanaj_a
L]pd9z+=ll[O_nelpo+@]p]Oanre_a*à^qc*fo+:
8]ol6O_nelpNabanaj_a
```

第 5 章 ASP.NET 与 AJAX 解决方案

**183**

```
L]pd9z+=ll[O_nelpo+Ie_nkokbp=f]tPailh]pao*à^qc*fo+:
8+O_nelpo:
8+]ol6O_nelpI]j]can:
8ejlqpè9Oa]n_dPatp>ktpula9patp+:
8ejlqpè9Oa]n_d>qppkjpula9^qppkjr]hqa9Ck+:
8èrè9@]p]?kjp]ejan:
8+èr:
8+èr:
8+bkni:
8+^kù:
8+dpih:
```

**5.** 现在您已经创建了核心标记，需要使用 JavaScript 将其连接到数据服务。在按钮输入元素上，添加一个事件处理程序来处理 `_he_g` 事件，将该事件指向一个名为 `kjoa]n_d_he_g$%` 的 JavaScript 函数。为此，请将代码 `kj_he_g9kjoa]n_d_he_g$%7` 添加到输入元素中。在结束的 HTML 元素下方，创建一个脚本元素，并添加 `kjoa]n_d_he_g$%` 函数。

将此函数指向另一个名为 `kOa]n_d$%` 的函数。添加一个 `l]caHk]` 函数，该函数将在页面加载完成后由 ASP.NET AJAX 自动调用。在此处创建一个变量，该变量获取（使用 `cap` 函数）对名为 `@]p]?kjp]ejan` 的 div 元素的引用。到目前为止的 JavaScript 代码应如下所示：

```
8o_nelppula9patp+f]r]o_nelp:
r]n`]p]?kjp]ejan7
bqj_pekjl]caHk]`$%w
    ++cappdaahaiajp^uè_]hhà@]p]?kjp]ejan
    qoejc capodknp_qpbqj_pekj
    `]p]?kjp]ejan9 cap$@]p]?kjp]ejan%7
y
bqj_pekjkjoa]n_d_he_g$%w
    `kOa]n_d$%7
y
bqj_pekj`kOa]n_d$%w
y
8+o_nelp:
```

**6.**



到目前为止，你已经创建了骨架标记和 JavaScript 函数，这些函数将在浏览器处理搜索按钮的 `click` 事件时被调用。现在，你需要向 `doSearch` 函数添加代码，以针对数据服务执行搜索。你将获取文本框输入元素的引用，以获取输入的文本值，然后使用 `Sys.Net.WebRequest` 对象调用数据服务。由于数据服务对网站来说是私有的（由于使用 `XMLHTTP` 的安全限制，它必须是私有的），你将使用相对路径引用根 URI。一旦获得服务的引用，你就可以基于这个根 URI 执行查询。你将执行一个针对 `?customers; filterBy(substringof(#w,y#,LastName))&expand(Customer,Reservation)` 的查询。这个 URI 查询所有客户，其中客户的姓氏包含在文本框中输入的文本。请注意 `expand` 参数；它请求同时返回 `Customer` 和 `Reservation` 实体，以便你可以将这些信息展示给用户。修改后的 `doSearch` 函数如下：

```
function onSuccess(result, context, operation)
{
}

function onFailure(error, context, operation)
{
}

function doSearch()
{
    //通过调用 doSearchTextBox 获取元素
    var searchTextBox = get(searchTextBox);
    var searchText = searchTextBox.value;
    if(searchText.length>0)
    {
        //创建对数据服务的引用
        var svc = new Sys.Net.WebRequestService(DataService.svc);
        //查询数据服务，返回姓氏包含搜索文本的客户，
        //并在结果中包含 Customer 和 Reservation 引用。
        svc.query(String.format("?customers; filterBy(substringof(#w,y#,LastName))&expand(Customer,Reservation)", searchText), onSuccess, onFailure);
    }
    else
    {
        container.innerHTML="请输入姓氏";
    }
}
```

请注意，前面的代码在查询方法中包含了两个回调函数：`onSuccess` 和 `onFailure`。这些函数处理来自数据服务的响应，无论是成功响应还是发生异常。为了处理成功函数，你将使用模板库来生成一些 HTML，以便为结果数组中返回的每个项目重复渲染。在编写 JavaScript 之前，你需要将 HTML 模板附加到标记中。在搜索按钮输入元素和 `div` 元素之间，添加一个名为 `DataTemplate` 的新 `div` 元素。将该元素的 `class` 属性设置为 `sys-template`。这是你将用于在浏览器中隐藏模板标记的 CSS 类名。使 `DataTemplate` `div` 元素包含如下所示的标记：

```
<div id="DataTemplate" class="sys-template">
    <h3>客户 {{Customer}}</h3>
    姓名<span>{{ReservationDescription}}##FirstName##LastName</span><br/>
    出生日期<span>{{DateOfBirth.format("MM+dd+uuuu")}}</span><br/>
    性别<span>{{GenderName}}</span><br/>
</div>
```

上一步创建的模板 HTML 由 JavaScript 中的 `Template` 类使用，用于为服务返回的每个数据项重复渲染 HTML 布局。此标记中包含的特殊语法用于标识数据绑定的位置，由双括号内的变量指示（例如，`{{Variable}}`）。这些特殊标签由模板引擎使用，并在代码运行时被数据替换。

你需要创建模板引擎用来隐藏模板（不让用户看到）的 `sys-template` 类。打开 `common.css` 并添加以下 CSS 类定义：

```
.sys-template
{
    visibility:hidden;
    display:none;
}
```

现在，你已经在标记和 CSS 中完全定义了模板，需要向 `onSuccess` 函数添加一些 JavaScript 代码，以使用模板标记，并将输出渲染到 `DataContainer` `div` 元素中。你实例化 `Sys.UI.Template` 类，并为其提供对模板 `div` 元素的引用。然后，你遍历结果数组（从数据服务返回的 JSON 响应中的对象），并使用模板对象将结果数组中的数据绑定到模板标记。你还需要添加代码来处理来自数据服务的 `onFailure` 回调，以防查询失败。`onSuccess` 和 `onFailure` 函数的最终代码如下所示：

```
function onSuccess(result, context, operation)
{
    //通过调用 DataTemplate 获取模板元素
    //使用 getShortcut 函数
    var template = new Sys.UI.Template( get(DataTemplate) );
    container.innerHTML="";
    if(result.length>0)
    {
        //循环搜索结果，在数据容器元素中创建模板实例
        for(var i=0;i<result.length;i++)
        {
            template.createInstance( container,
            {
                Customer: result[i].Customer,
                FirstName: result[i].FirstName,
                LastName: result[i].LastName,
                GenderName: result[i].Gender.GenderName,
                ReservationDescription: result[i].Reservation.ReservationDescription,
                DateOfBirth: result[i].DateOfBirth
            });
        }
    }
    else
    {
        container.innerHTML="未返回任何记录";
    }
}

function onFailure(error, context, operation)
{
    //处理数据服务故障
    var dataContainer = get(DataContainer);
    dataContainer.innerHTML="检索客户时出错";
}
```

完成调用服务并绑定响应数据的代码后，你现在可以在浏览器中查看网页。在文本框中输入 `smi`，然后单击“开始”按钮。将向数据服务发出 AJAX 调用，JSON 响应将绑定到 HTML 模板，从而在浏览器中渲染重复的客户信息。

图 5-6 显示了在浏览器中执行此搜索的结果。

**图 5-6.** *使用客户端 AJAX 按姓氏执行客户搜索的结果*

Visual Studio 2008 将 JavaScript 视为一等语言，为开发 AJAX 应用程序提供调试支持，其方式类似于调试服务器端 ASP.NET 代码。针对此网页尝试此功能以查看来自数据服务的响应数据是很有用的。要启用此功能，你必须首先检查 Internet Explorer 中的设置。转到“工具”>“Internet 选项”>“高级”，确保取消选中“禁用脚本调试”选项。在页面上的 `onSuccess` 函数内的第一行代码处设置断点。正常运行站点（不调试），当浏览器打开时，切换到 Visual Studio 并转到“调试”>“附加到进程”。附加到 `iexplorer.exe` 进程，然后切换到浏览器并在网页上执行客户搜索。搜索完成后，Visual Studio 将像往常一样命中断点。Visual Studio 在解决方案资源管理器中提供了一个 `ScriptDocuments` 文件夹，其中包含页面上运行的可供调试的完整 JavaScript 库集。图 5-7 显示了 `result` 数组的快速监视窗口，其中包含从 JSON 响应返回的对象图。

**图 5-7.** *通过调试 JavaScript 在 Visual Studio 中评估来自数据服务的响应*

在本练习中，你创建了一个网页，该网页使用客户端 AJAX 技术调用数据服务并将其响应数据绑定到 HTML 标记。

### 公共与私有服务

在使用以客户端为中心的模型开发 Web 应用程序时，需要考虑的一个重要概念是，你计划使用的服务是私有的还是公共的。如果你使用的是第三方服务，那么这个决定已经为你做好了；它们是托管在 Internet 上其他位置、使用不同域的公共服务。这就产生了向服务发出**跨域** HTTP 请求的需求，因为你的网站与你要调用的 Web 服务运行在不同的域下。出于安全原因，`XMLHTTP` 不允许跨域 HTTP 请求。



#### 私有服务与跨域桥接

私有服务是指无法被互联网上的其他第三方调用的服务，因为它们已被保护起来，仅供预期的客户端 Web 应用程序使用。在许多场景中，私有服务非常理想；例如，如果你正在开发一个 AJAX Web 应用程序，该程序将使用包含个人信息的数据库服务，你需要确保没有第三方能够调用你的服务。解决此场景最简单的方法是将你的数据服务托管在与前端应用程序相同的网站（和域）中，并使用 ASP.NET 安全机制锁定服务的访问权限。

或者，你可能希望有意地将数据服务暴露在互联网上，供第三方公开使用。面向公众的 Web 服务（例如第 6 章中讨论的那些）使得第三方消费者能够实现混搭场景。在这些场景中，你可能会选择在与消费客户端不同的主机网站中创建数据服务，该网站位于不同的域下。这种场景会导致与调用任何其他面向公众的 Web 服务时遇到的相同跨域问题。

解决在网站域外调用服务的方法是实现一个跨域代理服务，也称为**桥接**。桥接模式涉及在你的网站域下创建一个私有服务，该服务充当你要调用的端点的中介。桥接服务将在服务器上向你要调用的服务发出 HTTP 请求。如果你正在使用 ADO.NET 数据服务开发面向公众的服务，桥接将使用本章服务器端部分讨论的相同自动生成的 .NET 客户端库。此模式如图 5-8 所示。

**最终用户 PC**

**Web 服务器**

**浏览器**

**网站**

**服务主机**

用户输入 URI

HTTP GET 请求

1.

`Page.aspx`

`Page.aspx`

`.dll`

HTML 响应

用户点击按钮

HTTP GET 请求

HTTP GET 请求

2.

`XMLHTTP`

JSON 响应

`CrossDomainProxy.svc`

ATOM 响应

`Service.svc`

**图 5-8.** *为对远程服务的 XMLHTTP 请求实现跨域代理模式*

ADO.NET 数据服务不直接支持创建跨域桥接，因此你需要依赖 WCF 来创建桥接，然后在桥接的服务实现中实现一个数据服务客户端。在 WCF 中，你可以使用 `Sa^Dppl>ejèjc` 和 JSON 序列化创建一个支持 ASP.NET AJAX 的端点。

使用 WCF 为桥接服务创建支持 AJAX 的端点涉及创建服务协定和数据协定，就像任何传统的基于 SOAP 的 WCF 服务一样。这意味着你的桥接将像 SOAP 服务一样基于动词，而不是数据服务端点的基于名词的方法。该服务将通过 `Sa^Dppl>ejèjc` 公开，并将使用 `>nèca*or_dkop` 文件中的 `Ouopai*Oanre_aIkàh*=_per]pekj*Sa^O_nelpOanre_aDkopB]_pknu`。

此主机工厂使得在 AJAX 场景中使用 JavaScript 消费 WCF 服务成为可能。

主机文件中的完整主机声明如下：

```
8!<Oanre_aDkopH]jcq]ca9?@a^qc9pnqaOanre_a9>nècaOanre_a
?kà>adej`9z+=ll[?kà+>nèca*_o
B]_pknu9Ouopai*Oanre_aIkàh*=_per]pekj*Sa^O_nelpOanre_aDkopB]_pknu!:
```

桥接服务的服务操作需要应用 `Sa^Cap` 或 `Sa^Ejrkga` 属性来指定要使用的 HTTP 动词，并将消息格式设置为 JSON，以便在 JavaScript 中轻松消费。

清单 5-5 展示了一个 WCF 桥接服务的示例服务实现，该服务公开了一个名为 `Cap?qopkiano>uH]opj]ia` 的服务操作。该代码使用 ADO.NET 数据服务代理将调用转发到公共数据服务。

**清单 5-5.** *消费 ADO.NET 数据服务的桥接服务示例*

```
qoejcOuopai7
qoejcOuopai*Hejm7
qoejcOuopai*Jap7
```



`qoejcOuopai*Nqjpeia*Oane]hev]pekj7`

`qoejcOuopai*Oanre_aIkàh7`

`qoejcOuopai*Oanre_aIkàh*=_per]pekj7`

`qoejcOuopai*Oanre_aIkàh*Sa⁷`

`qoejcOuopai*?khha_pekjo*Cajane_7`

`qoejcOuopai*@]p]*Oanre_ao*?heajp7`

`qoejc?qopkianIkàh7`

`W@]p]?kjpn]_pY`

`lq^he__h]oo?qopkianIkàh`

```
w
```

`W@]p]Iai^anY`

`lq^he_ejpÈwcap7oap7y`

`W@]p]Iai^anY`

`lq^he_opnejcBenopJ]iawcap7oap7y`

`W@]p]Iai^anY`

`lq^he_opnejcH]opJ]iawcap7oap7y`

`W@]p]Iai^anY`

`lq^he_@]paPeia@]paKb>enpdwcap7oap7y`

`W@]p]Iai^anY`

`lq^he_O]hqp]pekjIkàhO]hqp]pekjwcap7oap7y`

`W@]p]Iai^anY`

`lq^he_CajànIkàhCajànwcap7oap7y`

```
y
```

`W@]p]?kjpn]_pY`

`lq^he__h]ooCajànIkàh`

```
w
```

`W@]p]Iai^anY`

`lq^he_opnejcÈwcap7oap7y`

**190**

第 5 章 ASP.NET 与 AJAX 解决方案

`W@]p]Iai^anY`

`lq^he_opnejcJ]iawcap7oap7y`

```
y
```

`W@]p]?kjpn]_pY`

`lq^he__h]ooO]hqp]pekjIkàh`

```
w
```

`W@]p]Iai^anY`

`lq^he_ejpÈwcap7oap7y`

`W@]p]Iai^anY`

`lq^he_opnejc@ao_nelpekjwcap7oap7y`

```
y
```

`WOanre_a?kjpn]_p$J]iaol]_a9dppl6++iusa^oepa*_ki*oanre_ao+%Y`

`W=olJap?kil]pe^ehepuNamqenaiajpo$NamqenaiajpoIkà9`

`=olJap?kil]pe^ehepuNamqenaiajpoIkà*=hhksà%Y`

`lq^he__h]oo>nècaOanre_a`

```
w
++以下代码片段展示了如何将数据服务代理暴露给客户端
++以便访问根数据服务 URI。
++您需要将 URI 中的端口号（例如 -034）更改为您的
++数据服务正在运行的端口。
lner]pa?qopkianAjpepeaoajpepeao9jas?qopkianAjpepeao$jas
Qne$dppl6++hk_]hdkop6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+
?qopkian@]p]Oanre_a*or_%%7
WKlan]pekj?kjpn]_pY
WSa^Cap$NaolkjoaBkni]p9Sa^Iaoo]caBkni]p*Fokj%Y
lq^he_?qopkianIkàhCap?qopkiano>uH]opJ]ia$opnejch]opj]ia%
w
++此服务操作使用 HTTP GET 并将响应格式化为 JSON
Heop8?qopkianIkàh:_qopkiano9jasHeop8?qopkianIkàh:$%7
eb$opnejc*EoJqhhKnAilpu$h]opj]ia%%
w
++检索客户集合，并使用泛型和排序
++填充适合客户端消费的 CustomerData 契约。
++CustomerData 数据契约。
_qopkiano9$bnki_ejajpepeao*?qopkiano*Atl]j`$Cajàn%
*Atl]j`$O]hqp]pekj%
sdana_*H]opJ]ia*?kjp]ejo$h]opj]ia%
oaha_pjas?qopkianIkàh
w
È9_*?qopkianÈ(
BenopJ]ia9_*BenopJ]ia(
H]opJ]ia9_*H]opJ]ia(
@]paKb>enpd9_*@]paKb>enpd(
```

第 5 章 ASP.NET 与 AJAX 解决方案

**191**

```
Cajàn9jasCajànIkàh
w
È9_*Cajàn*CajànÈ*PkOpnejc$%(
J]ia9_*Cajàn*CajànJ]ia
y(
O]hqp]pekj9jasO]hqp]pekjIkàh
w
È9_*O]hqp]pekj*O]hqp]pekjÈ(
@ao_nelpekj9_*O]hqp]pekj*O]hqp]pekj@ao_nelpekj
y
y%*PkHeop$%7
y
napqnj_qopkiano7
y
y
```

清单 5-6 演示了如何在 JavaScript 中使用这个桥接服务。

**清单 5-6.** *在 JavaScript 内部使用桥接服务*

```
8]ol6O_nelpI]j]cannqj]p9oanranE@9O_nelpI]j]can:
8Oanre_ao:
8]ol6Oanre_aNabanaj_aL]pd9z+Oanre_ao+>nèca*or_+:
8+Oanre_ao:
8+]ol6O_nelpI]j]can:
8èr:
***页面内容在此处***
8+èr:
8o_nelppula9patp+f]r]o_nelp:
r]nlnktu7
r]nh]opj]ia9#Oiepd#7
bqj_pekjl]caHk]`$%
w
++此脚本管理器代理会自动生成一个
++JavaScript 代理来消费桥接服务。
lnktu9jasiusa^oepa*_ki*oanre_ao*>nècaOanre_a$%7
lnktu*Cap?qopkiano>uH]opJ]ia$h]opj]ia(Kj?kilhapa(KjAnnkn%7
y
bqj_pekjKj?kilhapa$naoqhp%
w
++在此处进行数据绑定***
y
```

**192**

第 5 章 ASP.NET 与 AJAX 解决方案

```
bqj_pekjKjAnnkn$naoqhp%
w
++在此处处理错误****
y
8+o_nelp:
```

### 混合使用 ASP.NET 客户端和服务器模型

实际上，大多数使用 ASP.NET 构建的网站都希望混合使用客户端和服务器模型，以便获得每种模型所提供的优势。对于从网页消费自己的数据服务而言，客户端模型很可能是首选武器，但您仍然希望利用 ASP.NET 服务器端的最佳特性来构建网站的某些部分。

如果一个网站包含一些完全使用服务器中心模型的页面，以及一些完全使用客户端中心模型的页面，这并不会带来任何实际问题。然而，在同一页面上混合使用客户端和服务器模型并不像最初看起来那么简单，应该谨慎对待并提前规划。这样做具有挑战性的原因是，ASP.NET 服务器控件会在服务器端渲染其 HTML ID 属性，这意味着 JavaScript 开发人员在设计时无法得知这些 ID。因此，使用 HTML DOM 操作这些渲染后元素的 JavaScript 无法保证正常工作，因为 HTML



