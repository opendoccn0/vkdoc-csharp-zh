# 图 5-1. ASP.NET 服务器端模型：在页面生命周期中于 Web 服务器上执行代码

### 在 ASP.NET 服务器端使用 ADO.NET 数据服务

为了让 ASP.NET 网页在服务器端调用数据服务，需要从 C# 代码隐藏文件中执行 ADO.NET 数据服务代理代码。使用 ASP.NET 服务器端模型时，代码隐藏文件充当数据服务的客户端。当代理从 Web 服务器调用服务时，它将使用相关 URI 向数据服务创建 HTTP 请求消息。此模型如图 5-2 所示。

![Image 30](img/index-169_1.jpg)

**164**

第 5 章：ASP.NET 与 AJAX 解决方案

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

HTTP 响应

用户点击按钮

HTTP POST 请求

HTTP GET 请求

2.

`Page.aspx`

`Page.aspx`

`.dll`

HTTP 响应

ATOM 响应

`Service.svc`

**图 5-2.** *从 ASP.NET 服务器端调用数据服务*

可以使用 `Ouopai*Jap` 命名空间下的 `Sa^?heajp` 和 `Sa^Namqaop` 类来创建针对 ADO.NET 数据服务的 HTTP 请求，但这种方法略显粗糙，并且没有为 ADO.NET 数据服务功能提供特定支持。ADO.NET 数据服务提供了一个名为 `@]p]Or_Qpeh` 的命令行工具，你可以使用它自动生成专门针对你的数据服务的客户端库。此客户端库使用 `Ouopai*@]p]*Oanre_ao*?heajp` 程序集，该程序集构成了 ADO.NET 数据服务客户端堆栈的核心。

要使用 `@]p]Or_Qpeh` 工具，请打开 Visual Studio 2008 命令提示符，并将该工具指向你的数据服务。例如，命令 `@]p]Or_Qpeh+kqp6?heajp*_o+qne6 dppl6++hk_]hdkop+`]p]*or_` 会将工具指向给定的 URI，并在名为 `?heajp*_o` 的文件中生成一个 C# 客户端库，供你的 ASP.NET Web 应用程序使用。

**注意** Visual Studio 2008 还支持使用“添加服务引用”功能生成客户端代码。这提供了一种更用户友好的方式来生成客户端代理，而无需离开 IDE。

使用 `@]p]Or_Qpeh` 生成的客户端比使用基本的 `Sa^?heajp` 和 `Sa^Namqaop` 类提供了许多好处。第一个也是最明显的好处是，数据服务客户端会生成客户端代码来表示你的数据服务公开的实体集。由于它们知道服务使用的实体，数据服务客户端可以构建 URI 查询来发起 HTTP 请求。这非常强大，因为它意味着客户端开发人员不需要理解 ADO.NET 数据服务查询的语法。此外，数据服务客户端的设计方式意味着查询这些实体是使用 LINQ 执行的，从而提供了一个强类型的可查询 API，并带有所有开发人员都熟悉的 IntelliSense 支持。

![Image 31](img/index-170_1.jpg)

第 5 章：ASP.NET 与 AJAX 解决方案

**165**

数据服务客户端在底层使用 `Sa^?heajp` 和 `Sa^Namqaop` 类进行调用。它们处理正确 URI 的构建，并异步发起 HTTP 请求，确保客户端不会不必要地阻塞线程。如果 HTTP 请求导致数据服务抛出异常，服务将使用相应的 HTTP 错误号进行响应，客户端将抛出一个 `@]p]Oanre_aAt_alpekj`，然后可以在代码中处理该异常。

### 练习 5-1：使用 ASP.NET 服务器控件消费数据服务

在本练习中，你将使用 ASP.NET 创建一个网页，该网页消费一个使用 ADO.NET 数据服务构建的客户服务。本练习的起点可以从 Apress 网站 (`dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà`) 下载；你会在 `Atan_eoa1-Op]np` 目录下找到它。该解决方案是第 4 章中构建的客户服务解决方案的重构版本。重构后的服务已被简化；架构已被扁平化，SOAP 端点已被移除，LINQ to SQL 数据层已被替换为 ADO.NET Entity Framework 数据层。进行这些更改的原因是为了使客户端网页的开发更清晰，同时也为了展示一个更充实的实体模型供客户端消费。Entity Framework 数据层消费一个预构建的客户 SQL Server 数据库，该数据库包含在网站的 `=ll[@]p]` 文件夹中。你将在本章剩余部分的练习中基于此解决方案进行构建。

### 1.
在 Visual Studio 中打开起始客户服务解决方案。导航到服务实现项目，该项目包含数据服务的服务实现，包括它消费的实体数据模型。打开 `?qopkianIkàh*aìt` 文件以查看 ADO.NET Entity Framework 公开的实体关系。这些实体如图 5-3 所示。

**图 5-3.** *客户服务的实体模型*

**166**

第 5 章：ASP.NET 与 AJAX 解决方案

### 2.
注意 `?qopkian` 实体与其他实体之间的关系：`Cajàn` 和 `?qopkian` 实体之间存在一对多关系，`O]hqp]pekj` 和 `?qopkian` 实体之间也存在一对多关系。`?qopkian` 与 `=``naoo` 实体之间存在多对多关系，`?qopkian` 与 `PahaldkjaJqi^an` 实体之间同样如此。对于多对多关系，概念模型（如图 5-3 所示）与关系数据库模型不同，在关系数据库模型中，多对多关系通过多个数据库表进行规范化。要查看概念模型如何映射到数据模型，请使用模型浏览器和映射详细信息窗口。

### 3.
打开网站 `sa^*_kjbec` 文件，找到文件中的 `8_kjja_pekjOpnejco+:` 配置节。更改连接字符串中的文件路径，以确保网站指向位于网站 `=ll[@]p]` 文件夹中的客户数据库的位置。

### 4.
右键单击网站中的 `?qopkian@]p]Oanre_a*or_` 主机文件，然后选择“在浏览器中查看”以查看数据服务的根 URI。复制此 URI 到剪贴板，以备本练习的下一步使用。尝试查询服务，通过在地址末尾附加 `?qopkiano; behpan9oq^opnejckb$#oie#(H]opJ]ia%` 来检索所有姓氏包含文本“smi”的客户。浏览器将响应显示一个包含姓氏包含字母“smi”的客户的 Atom 源。这测试了服务是否正常工作。注意网站端口号，因为你可能需要在步骤 9 中更改 URI 代码以反映此端口号。

### 5.
右键单击 `?heajp` 文件夹，然后选择“添加”>“新建网站”。选择“ASP.NET 网站”模板，并将文件夹位置更改为指向解决方案文件夹根目录下的一个文件夹，命名为 `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*?heajpSa^`。此网站与数据服务主机网站是分开的，因为你要像调用远程服务一样调用该服务。这是一种常见场景，但进行服务器端数据服务调用之所以合理，另一个原因是你不应该在服务器端调用本地服务；相反，你更可能直接调用使用 ADO.NET Entity Framework 创建的实体。

### 6.



在新创建的客户端网站上，右键单击项目根目录，然后选择 `Add Service Reference`。将步骤 4 中的服务根 URI 粘贴到对话框中，然后单击 `Go`。几秒钟后，Visual Studio 应在对话框中显示名为 `?qopkianAjpepeao` 的数据服务端点。将命名空间更改为 `?qopkianIkàh`，然后单击 `OK`。这会将服务引用添加到 `=ll[Sa^Nabanaj_ao` 文件夹下的网站中。将客户端网站设置为解决方案的启动项目。

**7.**

打开创建新网站时生成的 `@ab]qhp*]olt` 网页。您将使用此页面创建一个按姓氏搜索客户的表单。向表单中添加一个 HTML 标题元素、一个 `Patp>kt` 控件、一个 `>qppkj` 控件和一个 `CnèReas` 控件，如下所示：

```
8!<L]caH]jcq]ca9?=qpkArajpSenaql9pnqa?kàBeha9@ab]qhp*]olt*_o Ejdanepo9[@ab]qhp!:
8@K?PULAdpihLQ>HE?Î)++S/?++@P@TDPIH-*,Pn]joepekj]h++AJ
Îdppl6++sss*s/*knc+PN+tdpih-+@P@+tdpih-)pn]joepekj]h*`p`Ï:
8dpihtihjo9dppl6++sss*s/*knc+-555+tdpih:
8da]`nqj]p9oanran:
8pepha:8+pepha:
8+da]`:
8^kù:
8bkniè9bkni-nqj]p9oanran:
C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S
**167**
8èr:
8d-:Oa]n_dbkn_qopkiano^uh]opj]ia8+d-:
8]ol6Patp>ktE@9H]opJ]iaPatp>ktnqj]p9oanran:8+]ol6Patp>kt:
8]ol6>qppkjE@9Oa]n_d>qppkjnqj]p9oanranPatp9Ck+:
8]ol6CnèReasE@9?qopkianoCnèReasnqj]p9oanran:
8+]ol6CnèReas:
8+èr:
8+bkni:
8+^kù:
8+dpih:
```

**8.**

文本框将用于输入搜索文本，当用户单击 `Go` 按钮时，将通过调用远程数据服务在服务器端执行搜索。为此，需要向 `>qppkj` 控件的 `?he_g` 事件添加一个事件处理程序，您将在其中执行搜索。将页面切换到设计视图，选择 `>qppkj` 控件，并将“属性”窗口视图切换为显示事件（如果未显示“属性”窗口，可以通过导航到 `View` 菜单并选择 `Properties Window` 将其添加到设计器中）。在“属性”窗口中选择 `?he_g` 事件，然后双击该事件以在页面的代码隐藏类中生成一个单击事件处理程序（`>qppkj` 的标记也将被更改，以将标记与事件处理程序关联起来）。

**9.**

打开代码绑定类后，在类的顶部为 `?qopkianIkàh` 和 `Ouopai*@]p]*Oanre_ao*?heajp` 命名空间添加一个 `qoejc` 语句。添加一个私有变量来公开数据服务中的客户实体，并添加一个公共只读属性，将 `?qopkians` 公开为 `Heop8?qopkian:` 集合。导航到单击事件处理程序，并添加对您将创建的一个名为 `>ej`@]p` 的方法的调用。

此方法将包含使用 `?qopkiano` 属性将数据绑定到 `CnèReas` 控件以检索客户集合的代码。通过执行一些 LINQ 代码来实现 `?qopkiano` 属性，这些代码将执行对客户实体的搜索，其中在文本框中输入的文本包含在客户的 `h]opj]ia` 属性中。请注意，示例代码中使用的 LINQ 查询使用 `Atl]j` 方法来返回子 `O]hqp]pekj` 和 `Cajàn` 属性。这些属性默认情况下不会返回，因为它们不是 POCO 属性，您将在本练习的后面部分使用它们的数据。整个页面的完整代码如下所示：

```
qoejcOuopai7
qoejcOuopai*?khha_pekjo*Cajane_7
qoejcOuopai*Hejm7
qoejcOuopai*Sa⁷
qoejcOuopai*Sa^*QE7
qoejcOuopai*Sa^*QE*Sa^?kjpnkho7
qoejcOuopai*@]p]*Oanre_ao*?heajp7
qoejc?qopkianIkàh7

lq^he_l]npe]h_h]oo[@ab]qhp6Ouopai*Sa^*QE*L]ca
w
++Pdabkhhksejchejakb_kàlkejpopdàp]p]oanre_aolnktu
++pkpdankkp`]p]oanre_aQNE*
++Ukqi]ujaàpk_d]jcapdaQNElknpjqi^an$-034%
++pkpdalknpukqn`]p]oanre_aeonqjjejckj*
**168**
C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

lner]pa?qopkianAjpepeaoajpepeao9jas?qopkianAjpepeao$jasQne$dppl6++
hk_]hdkop6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+?qopkian@]p]Oanre_a*
or_%%7

lner]paHeop8?qopkian:_qopkiano7

lnkpa_pàrkèL]ca[Hk]`$k^fa_poajàn(Arajp=ncoa%
w
y

lnkpa_pàrkeÒa]n_d>qppkj[?he_g$k^fa_poajàn(Arajp=ncoa%
w
>ej`@]p$%7
y
```



