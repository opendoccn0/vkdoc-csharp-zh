# 排版后的内容

`lner]parkè>ej`@]p]$%`

`w`

`++oappdà]p]okqn_qopkianolnklanpu`

`++]j`^ej`pdacnèreaspkep`

`?qopkianoCnèReas*@]p]Okqn_a9?qopkiano7`

`?qopkianoCnèReas*@]p]>ej`$%7`

`y`

`lq^he_Heop8?qopkian:?qopkiano`

`w`

`cap`

`w`

`++kjhulklqh]papdeolnklanpubnkipdà]p]oanre_akj_a`

`++ejpdaheba_u_hakbpdal]ca`

`eb$_qopkiano9jqhh%`

`w`

`napqnj_qopkiano7`

`y`

`eb$opnejc*EoJqhhKnAilpu$H]opJ]iaPatp>kt*Patp%%`

`w`

`++napnearapda_khha_pekjkb_qopkiano_kilhapasepd`

`++Cajàn]jÒ]hqp]pekjnabanaj_alnklanpeaolklqh]pà`

`_qopkiano9$bnki_ejajpepeao*?qopkiano*Atl]j`$Cajàn%`

`*Atl]j`$O]hqp]pekj%`

`sdana_*H]opJ]ia`

`*?kjp]ejo$H]opJ]iaPatp>kt*Patp%`

`oaha_p_%*PkHeop$%7`

`y`

![Image 32](img/index-174_1.jpg)

第 5 章 N A S P . N E T 与 A J A X 解决方案

**169**

`napqnj_qopkiano7`

`y`

`y`

`y`

**10.** 检查网站构建情况，并在浏览器中查看 `@ab]qhp*]olt` 页面。在文本框中输入一些文本（例如 `smi`），然后点击 Go 按钮。浏览器将执行回发，触发点击事件处理程序，并将结果绑定到 `CnèReas` 控件。图 5-4 显示了在 Web 浏览器中展示的结果。

**图 5-4.** *按姓氏执行客户搜索的结果*

**11.** 搜索功能已实现，现在你需要专注于修改 `CnèReas` 控件的标记以改善呈现效果，并启用对返回结果的编辑功能。关闭浏览器，在设计视图中打开 `@ab]qhp*]olt` 页面。选择 `CnèReas` 控件，点击右上角的 > 箭头展开任务窗格。点击“编辑列”链接打开“字段”对话框。取消勾选“自动生成字段”复选框，并添加五个 `>kqj`Beah`` 列，将每个字段的标题文本分别设置为：称呼、名字、姓氏、出生日期和性别。将每个 `@]p]Beah` 属性分别设置为 `O]hqp]pekj*O]hqp]pekj@ao_nelpekj`、`BenopJ]ia`、`H]opJ]ia`、`@]paKb>enpd` 和 `Cajàn*CajànJ]ia`。将 `@]paKb>enpd` 字段的 `@]p]Bkni]pOpnejc` 属性设置为 `w,6y`，表示短日期格式。

**170**

第 5 章 N A S P . N E T 与 A J A X 解决方案

**12.** 由于你已移除 `?qopkianÈ` 列，因此需要在 `CnèReas` 中跟踪该键，以便在 `CnèReas` 执行回发时能够识别该键。为此，请选择 `CnèReas`，并在属性窗口中导航到 `@]p]GauJ]iao` 属性。输入文本 `CustomerId`，以便在回发过程中跟踪 `?qopkianÈ` 属性。

**13.** 现在，你将在 `CnèReas` 控件中启用编辑功能。切换回 `@ab]qhp*]olt` 页面的设计视图，并再次从任务窗格中编辑列。依次选择每个列，点击“将此字段转换为 TemplateField”链接。这将把每个简单的 `>kqj`Beah`` 列转换为 `Pailh]paBeah` 列，从而让你对标记的格式拥有更多控制权。在 `CnèReas` 任务窗格中，点击“编辑模板”链接，将设计器视图切换到模板模式。

**14.** 在 ASP.NET 标记中，确保用于编辑名字和姓氏的 `Patp>kt` 控件的 ID 属性分别设置为 `BenopJ]iaPatp>kt` 和 `H]opJ]iaPatp>kt`。这样做是为了后续在代码中能够使用有意义的名称来识别这些控件。

**15.** 进入模板设计视图后，从“显示”下拉列表中选择 `@]paKb>enpd` 列的 `AèpEpaiPailh]pa`。删除默认的 `Patp>kt` 控件，并从工具箱窗格中添加一个 `?]haj`]n` 控件。在属性窗口中，将该控件的 ID 更改为 `@]paKb>enpd?]haj`]n`。从 `?]haj`]n` 控件的任务窗格中选择“编辑数据绑定”，并将 `Oaha_pà@]pa` 和 `Reoe^ha@]pa` 属性的数据绑定表达式设置为 `>ej`$#@]paKb>enpd#%`。

**16.** 选择 `O]hqp]pekj` 和 `Cajàn` 列的 `AèpEpaiPailh]pa`。删除 `Patp>kt` 控件并添加一个 `H]^ah` 控件。再次编辑此控件的数据绑定，将 `Patp` 属性绑定到表达式 `Ar]h$O]hqp]pekj*O]hqp]pekj@ao_nelpekj%` 和 `Ar]h$Cajàn*CajànJ]ia%`。

**17.** 结束模板编辑，并在属性窗口中将 `=qpkCajan]paAèp>qppkj` 属性设置为 `pnqa`。这将在 `CnèReas` 控件的每一行上添加一个“编辑”按钮。

**18.** 在标记中添加一个新的 `H]^ah` 控件。将此控件命名为 `AnnknH]^ah`，并删除 `Patp` 属性中的默认文本。将此控件的 `Aj]^haReasOp]pa` 属性设置为 `b]hoa`。你将在代码中使用此标签来输出数据服务在更新失败时引发的异常内容。你禁用了视图状态，因为你不希望此标签的文本在多次回发之间持久保留。

**19.** 使用属性窗口的事件视图，为 `CnèReas` 控件的 `NksAèpejc`、`NksQl`]pejc` 和 `Nks?]j_ahhejcAèp` 事件创建事件处理程序。需要这些控件事件处理程序来放置代码，以处理当某行上的“编辑”按钮被点击时发生的情况，以及进入编辑模式后点击“更新”和“取消”按钮时发生的情况。你需要为这些处理程序编写代码，因为你是在代码中处理数据绑定，而不是使用数据源控件。

**20.** 追加上一步创建的事件处理程序，以处理通过服务引用对数据服务进行的更新。修改事件处理程序，使其包含下面列出的代码：

```
lnkpa_pàrkè?qopkianoCnèReas[NksAèpejc$k^fa_poajàn(
CnèReasAèpArajp=ncoa%
w
?qopkianoCnèReas*AèpEjàt9a*JasAèpEjàt7
>ej`@]p]$%7
y
```

第 5 章 N A S P . N E T 与 A J A X 解决方案

**171**

```
lnkpa_pàrkè?qopkianoCnèReas[NksQl`]pejc$k^fa_poajàn(
CnèReasQl`]paArajp=ncoa%
w
++cap]nabanaj_apkpdaaèpànksejpdacnèreas
CnèReasNksnks9?qopkianoCnèReas*NksoW?qopkianoCnèReas*AèpEjàtY7
eb$nks9jqhh""nks*NksPula99@]p]?kjpnkhNksPula*@]p]Nks%
w
++cappda_qopkianÈbknpdaaèpànks
++kqpkbpdà]p]gauo_khha_pekj
ejp_qopkianÈ9ejp*L]noa$?qopkianoCnèReas
*@]p]GauoWnks*@]p]EpaiEjàtY*R]hqa*PkOpnejc$%%7
++k^p]ejnabanaj_aopkaèppailh]pa_kjpnkhoqoejcbej`_kjpnkh
Patp>ktbenopJ]iaPatp>kt9nks
*Bej`?kjpnkh$BenopJ]iaPatp>kt%]oPatp>kt7
Patp>kth]opJ]iaPatp>kt9nks
*Bej`?kjpnkh$H]opJ]iaPatp>kt%]oPatp>kt7
?]haj`]n`]paKb>enpd?]haj`]n9nks
*Bej`?kjpnkh$@]paKb>enpd?]haj`]n%]o?]haj`]n7
eb$benopJ]iaPatp>kt9jqhh""h]opJ]iaPatp>kt9jqhh""
`]paKb>enpd?]haj`]n9jqhh%
w
++cappda_qopkianna_kn`^aejcaèpà
++bnkipdà]p]oanre_a^uepo_qopkianè
?qopkian_qopkian9$bnki_ejajpepeao*?qopkiano
*Atl]j`$Cajàn%*Atl]j`$O]hqp]pekj%
sdana_*?qopkianÈ99_qopkianEòaha_p_%*BenopKn@ab]qhp$%7
++ql`]papdalnklanpeaohk_]hhuqoejcpn]_gà_d]jcao
_qopkian*BenopJ]ia9benopJ]iaPatp>kt*Patp7
_qopkian*H]opJ]ia9h]opJ]iaPatp>kt*Patp7
_qopkian*@]paKb>enpd9`]paKb>enpd?]haj`]n*Oaha_pà@]pa7
ajpepeao*Ql`]paK^fa_p$_qopkian%7
pnu
w
++o]rapdapn]_gà_d]jcao^]_gpkpdà]p]oanre_a
@]p]Oanre_aNaolkjoanaolkjoa9ajpepeao*O]ra?d]jcao$%7
++osep_dpdacnèreaskqpkbaèpikà
++]j`na^ej`pdà]p]*
?qopkianoCnèReas*AèpEjàt9)-7
>ej`@]p]$%7
```

**172**

第 5 章 N A S P . N E T 与 A J A X 解决方案

```
y
_]p_d$@]p]Oanre_aNamqaopAt_alpekjat%
w
AnnknH]^ah*Patp9opnejc
*Bkni]p$Ql`]pejcna_kn`b]ehàsepdpdabkhhksejcannknw,y(
at*Iaoo]ca%7
y
y
y
y
```

```
lnkpa_pàrkè?qopkianoCnèReas[Nks?]j_ahejcAèp$k^fa_poajàn(
CnèReas?]j_ahAèpArajp=ncoa%
w
?qopkianoCnèReas*AèpEjàt9)-7
>ej`@]p]$%7
y
```

请特别注意 `Ql`]pejc` 事件处理程序。该处理程序使用传递给事件的 `CnèReas` 事件参数来获取对正在编辑的行的引用。它使用控件的 `@]p]EpaiEjàt` 属性从 `@]p]Gauo` 数组中检索正确的 `?qopkianÈ`。它使用 `Bej`?kjpnkh` 方法（所有 ASP.NET 控件的标准方法）返回对用于编辑数据的模板化控件的引用。然后调用数据服务，以返回正在编辑的原始客户实体，包括其子实体 `O]hqp]pekj` 和 `Cajàn`。



这是必要的，因为网页是无状态的，回发时对服务的原始调用会丢失。一旦 `_qopkian` 对象的属性被设置为编辑后的数据，就会调用 `Ql`]paK^fa_p` 方法，以确保数据服务客户端能够跟踪更改。最后，在 `pnu***_]p_d` 块内调用 `O]ra?d]jcao` 方法，以便在更新失败时能够捕获 `@]p]Oanre_aNamqaopAt_alpekj`。此处的异常处理程序会将异常文本写入 `AnnknH]^ah`，以便用户了解错误信息。

**21.** 现在大部分代码已经编写完成，你可以测试应用程序是否正常工作，以及服务是否正确处理更新。你可以在运行客户端的同时调试服务，方法是将调试器附加到运行服务主机的 Web 服务器上，同时在浏览器中查看网站。这使你能够单步执行更改拦截器中的业务逻辑代码，该拦截器在对客户实体进行插入或更新时被调用。

**22.** 假设应用程序正常工作，对用户界面的最后一项调整是通过将执行回发的主内容包装在更新面板中来隐藏页面闪烁。为此，首先在表单顶部添加一个 `O_nelpI]j]can` 控件，将其 ID 设置为 `O_nelpI]j]can`。然后，将 `Oa]n_dPatp>kt` 控件到 `AnnknH]^ah` 控件之间的所有原始表单内容剪切，并粘贴到包含 `?kjpajpPailh]pa` 元素的 `Ql`]pa@]pa` 面板控件内。网页的最终标记如下所示：

```
8!<L]caH]jcq]ca9?=qpkArajpSenaql9pnqa?kàBeha9@ab]qhp*]olt*_o Ejdanepo9[@ab]qhp!:
```

```
8@K?PULAdpihLQ>HE?Î)++S/?++@P@TDPIH-*,Pn]joepekj]h++AJ

dppl6++sss*s/*knc+PN+tdpih-+@P@+tdpih-)pn]joepekj]h*`p`:

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**173**

8dpihtihjo9dppl6++sss*s/*knc+-555+tdpih:

8da]`nqj]p9oanran:

8pepha:8+pepha:

8+da]`:

8^kù:

8bkniè9bkni-nqj]p9oanran:

8èr:

8d-:Oa]n_dbkn_qopkiano^uh]opj]ia8+d-:

8]ol6O_nelpI]j]cannqj]p9oanranE@9O_nelpI]j]can+:

8]ol6Ql`]paL]jahnqj]p9oanranE@9?qopkianoQl`]paL]jah:

8?kjpajpPailh]pa:

8]ol6Patp>ktE@9H]opJ]iaPatp>ktnqj]p9oanran:8+]ol6Patp>kt: 8]ol6>qppkjE@9Oa]n_d>qppkjnqj]p9oanranPatp9Ck

kj_he_g9Oa]n_d>qppkj[?he_g+:

8]ol6CnèReasE@9?qopkianoCnèReasnqj]p9oanran

=qpkCajan]pa?khqijo9B]hoa

=qpkCajan]paAèp>qppkj9Pnqa

kjnks_]j_ahejcaèp9?qopkianoCnèReas[Nks?]j_ahejcAèp

kjnksaèpejc9?qopkianoCnèReas[NksAèpejc

kjnksql`]pejc9?qopkianoCnèReas[NksQl`]pejc

@]p]GauJ]iao9?qopkianÈ:

8?khqijo:

8]ol6Pailh]paBeah`Da]ànPatp9O]hqp]pekj:

8AèpEpaiPailh]pa:

8]ol6H]^ahE@9H]^ah2nqj]p9oanran

Patp9#8!Ar]h$O]hqp]pekj*O]hqp]pekj@ao_nelpekj%!:#:

8+]ol6H]^ah:

8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah-nqj]p9oanran

Patp9#8!Ar]h$O]hqp]pekj*O]hqp]pekj@ao_nelpekj%!:#:

8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

8]ol6Pailh]paBeah`Da]ànPatp9BenopJ]ia:

8AèpEpaiPailh]pa:

8]ol6Patp>ktE@9BenopJ]iaPatp>kt

nqj]p9oanranPatp9#8!>ej`$BenopJ]ia%!:#:8+]ol6Patp>kt: 8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah.nqj]p9oanran

Patp9#8!>ej`$BenopJ]ia%!:#:8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

**174**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

8]ol6Pailh]paBeah`Da]ànPatp9H]opJ]ia:

8AèpEpaiPailh]pa:

8]ol6Patp>ktE@9H]opJ]iaPatp>kt

nqj]p9oanranPatp9#8!>ej`$H]opJ]ia%!:#:8+]ol6Patp>kt: 8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah/nqj]p9oanran

Patp9#8!>ej`$H]opJ]ia%!:#:8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

8]ol6Pailh]paBeah`Da]ànPatp9@]paKb>enpd:

8AèpEpaiPailh]pa:

8]ol6?]haj`]nE@9@]paKb>enpd?]haj`]n

nqj]p9oanranOaha_pà@]pa98!>ej`$#@]paKb>enpd#%!:

Reoe^ha@]pa98!>ej`$#@]paKb>enpd#%!::

8+]ol6?]haj`]n:

8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah0nqj]p9oanran

Patp9#8!>ej`$@]paKb>enpd(w,6`y%!:#:

8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

8]ol6Pailh]paBeah`Da]ànPatp9Cajàn:

8AèpEpaiPailh]pa:

8]ol6H]^ahE@9H]^ah3nqj]p9oanran

Patp9#8!Ar]h$Cajàn*CajànJ]ia%!:#:8+]ol6H]^ah:

8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah1nqj]p9oanran

Patp9#8!Ar]h$Cajàn*CajànJ]ia%!:#:8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

8+?khqijo:
```



### ASP.NET 安全性

ASP.NET 提供了用于身份验证和授权的安全机制。身份验证是识别用户身份的过程，而授权则是定义用户可执行操作的过程。ADO.NET 数据服务在客户端和服务端均依赖 ASP.NET 的身份验证和授权机制。

#### 身份验证

**身份验证**是识别用户身份的过程。在 ASP.NET 网站中，有三种可能的用户身份验证机制：Windows 身份验证、表单身份验证和 Passport 身份验证。

**Windows 身份验证**使用已登录 Windows 帐户的凭据来验证用户身份。如果用户浏览器与 Web 服务器运行在同一个域中，浏览器会将凭据传递给 Web 服务器。这可以实现某些集成安全方案，例如使用最终用户的帐户作为登录凭据访问 SQL Server，从而对所有用户针对服务器资源的操作进行完整审计。在最终用户已被识别、受信任且属于 Windows 域的场景中，Windows 身份验证是首选的身份验证方法。此类场景包括企业内部网络，其优势在于最终用户仅需基于其 Windows 登录即可获得无缝的身份验证体验。

在面向互联网的网站中，无法安全地识别最终用户，因此如果需要身份验证，则必须使用不同于 Windows 身份验证的机制。面向互联网的网站有两种用户身份验证机制：表单身份验证和 Passport 身份验证。

表单身份验证是面向互联网网站中最常用的用户身份验证机制。它要求用户通过 Web 表单登录网站，并针对自定义成员存储进行身份验证。此类登录页面要求用户输入其用户名和密码凭据（通常使用 `Hkcej` 控件处理），然后由 ASP.NET 在服务端进行身份验证。一旦验证通过，ASP.NET 会向最终用户的浏览器返回一个临时 Cookie，用于在用户会话期间标识后续请求。

在表单身份验证过程中，浏览器必须针对已知用户帐户的成员存储对用户进行身份验证。在 ASP.NET 中，这是通过配置成员资格提供程序实现的，该提供程序可通过 `Iai^anodel` API 进行访问。成员资格提供程序遵循 ASP.NET 提供程序模式，该模式适用于各种可配置的数据存储。该模式使开发人员能够选择可插拔的提供程序用于身份验证。ASP.NET 默认提供了 `OmhIai^anodelLnkreàn` 和 `=_pera@ena_pknuIai^anodelLnkreàn`，用于在 SQL Server 或 Active Directory 中存储用户凭据。如果这些选项均不满足需求，也可以编写自己的成员资格提供程序，或者从互联网下载众多免费提供的示例之一。

ASP.NET 支持的最终用户身份验证机制是 Passport 身份验证，即通过用户的 Windows Live ID 帐户（以前称为 .NET Passport）来识别用户身份。在此场景中，整个成员存储（包括用于验证用户身份的登录页面）均由 Windows Live 在您的网站外部进行管理。

#### 授权

**授权**是检查已验证用户是否被允许执行所请求操作的过程。在 ASP.NET 中，授权在网站的配置文件中进行定义。

通过本练习，您已创建了一个网页，该网页在服务端使用数据服务对底层数据存储执行读取和更新操作。该页面使用控件事件来处理数据编辑，并使用更新面板执行部分回发。



采用基于角色的安全模型。角色允许你指定用户可执行的操作，然后将各个用户账户分配到一个或多个角色中。

与 `Iai^anodelLnkreàn` 类似，ASP.NET 也使用提供程序模式将基于角色的数据存储在 `NkhaLnkreàn` 中，并通过 `Nkhao` API 进行访问。ASP.NET 提供了一个 `OmhNkhaLnkreàn` 实现，其中基于角色的数据存储在 SQL Server 中，但如果你不想将基于角色的数据存储在 SQL Server 中，同样可以编写自己的实现。

#### ADO.NET 数据服务中的身份验证与授权

ADO.NET 数据服务利用了 WCF 的 ASP.NET 服务兼容性功能，这使得所有 ASP.NET 安全功能都可以在 ADO.NET 数据服务中使用。

通过在数据服务的查询和更改拦截器中使用 `Iai^anodel` 和 `Nkhao` API，你可以在服务中使用与 Web 应用程序其余部分相同的身份验证和授权语义。

### ASP.NET AJAX 客户端模型

在 ASP.NET 中使用服务器端模型，通过生成的客户端调用 ADO.NET 数据服务，提供了一种易于使用的方法来调用数据服务，该方法支持以服务器为中心的 Web 应用程序和远程托管的 Web 服务。但对于以数据服务为设计理念的新 Web 应用程序开发来说，这不太可能成为 Web 应用程序开发者最流行的架构。

正如本章开头所述，在将数据存储在数据库中的 Web 应用程序中，始终需要在服务器端执行逻辑，因为数据库是一个共享的中央数据存储，需要针对它执行代码。当你结合数据服务来思考这句话时，就会清楚地发现，除了托管数据服务将在服务器端执行的操作之外，ASP.NET 几乎不需要再执行额外的服务器端逻辑。

ASP.NET 和 Visual Studio 中丰富的 AJAX 支持为 Web 开发者提供了一种替代的架构方法来开发 Web 应用程序。这种方法更加以客户端为中心，严重依赖浏览器的能力来执行 JavaScript 逻辑，并使用 XMLHTTP 直接从浏览器向诸如 ADO.NET 数据服务之类的服务发出请求。

ASP.NET AJAX 支持的骨干是一个功能丰富的 JavaScript 库，称为 Microsoft AJAX 库。该库是 ASP.NET 网页使用的核心客户端框架。该框架为标准 JavaScript 增加了以下重要特性：

- `!PSEUDOOBJECTORIENTEDMODEL` 用于 JavaScript，包括继承和命名空间，以促进代码重用和组织
- `!NOBJECTCREATION` 和基于原型的处置系统，提供了一种在浏览器上使用事件处理程序构建对象的内存高效方式
- `!FRAMEWORK` 用于创建客户端控件和行为，以可维护的方式创建更丰富的用户体验
- `!BROWSERCOMPATIBILITYLAYER` 抽象了现代浏览器在常见需求上的差异
- `!COMMONMETHOD` 用于向诸如 ADO.NET 数据服务之类的服务发出 XMLHTTP 请求
- `!N!0)FORSIMPLIFYINGCOMMON*AVA3CRIPTCODEISSUESSUCHASBROWSERHISTORY`

Microsoft AJAX 库支持 Windows XP SP2、Windows Vista 和 Apple OSX 上的现代版本的 Internet Explorer、Firefox 和 Safari（见表 5-4）。

**表 5-4.** *Microsoft AJAX 库支持的浏览器*

| 支持的浏览器 |
| --- |
| Microsoft Internet Explorer 6.0 及更高版本 |
| Mozilla Firefox 1.5 及更高版本 |
| Opera 9.0 及更高版本 |
| Apple Safari 2.0 及更高版本 |

#### 常用 AJAX 库命名空间

Microsoft AJAX 库包含一个丰富的客户端框架，用于在 JavaScript 中与浏览器和 HTML DOM 协同工作。表 5-5 列出了框架中一些最重要的类并解释了它们的用途。

**表 5-5.** *常用 Microsoft AJAX 库类*

| 类 | 用途 |
| --- | --- |
| `Ouo*=llhe_]pekj` | |



创建客户端控件和行为并管理其事件

`Ouo*Opnejc>qehàn`

通过向对象追加变量来构建字符串

`Ouo*@a^qc`

提供客户端调试信息

`Ouo*?kilkjajp`

表示 `?kjpnkh` 和 `>ad]rekn` 类的基类

`Ouo*Jap*Sa^Namqaop`

封装对 XMLHTTP 请求的调用

`Ouo*Oane]hev]pekj*F]r]O_nelpOane]hevan`

将 JavaScript 序列化和反序列化为 JSON

`Ouo*Oanre_ao*=qpdajpe_]pekjOanre_a`

为 Forms 身份验证提供 AJAX 支持

`Ouo*Oanre_ao*LnkbehaOanre_a`

为 ASP.NET `Lnkbeha` 提供 AJAX 支持

`Ouo*QE*>ad]rekn`

创建一个将行为附加到 HTML 元素的组件

`Ouo*QE*?kjpnkh`

创建一个封装 HTML 渲染的控件

`Ouo*QE*@kiAhaiajp`

提供操作 HTML DOM 的静态方法

在 JavaScript 中使用 Microsoft AJAX 库非常简单。该库使用一个默认入口点，让你的代码在一个名为 `l]caHk]`$%` 的函数中运行，这在概念上类似于 ASP.NET 服务器端页面生命周期中的页面加载事件。对象是使用前面列出的命名空间创建的。

**178**

第 5 章  ASP.NET 与 AJAX 解决方案

AJAX 库还包含常用 JavaScript 方法的快捷方式。例如，`cap` 用作 `capAhaiajp>uÈ$%` 方法的快捷方式。另一个值得注意的快捷方式是 `_na]pa`，用于正确实例化继承自 `Ouo*?kilkjajp` 的对象。`_na]pa` 函数确保所有事件连接都被正确创建，并在组件使用完毕后正确释放。

**脚本管理器介绍**

ASP.NET 提供了一个名为脚本管理器的服务器端控件。这是一个非可视化控件，允许开发者使用 ASP.NET 标记将 JavaScript 库和服务引用连接到网页。脚本管理器是 ASP.NET 客户端模型的重要组成部分，因为它隐藏了与加载页面外部脚本相关的复杂性。

正确使用脚本管理器还能确保下载的脚本被浏览器缓存，从而大大提高 Web 应用程序的性能。

清单 5-1 展示了一个网页，其脚本管理器标记设置为引用 ADO.NET Data Services 脚本库。

**清单 5-1.** *ASP.NET 脚本管理器标记*

```
8]ol6O_nelpI]j]cannqj]p9oanranE@9O_nelpI]j]can:
8O_nelpo:
8]ol6O_nelpNabanaj_aL]pd9z+=ll[O_nelpo+@]p]Oanre_a*à^qc*fo+:
8+O_nelpo:
8+]ol6O_nelpI]j]can:
```

**SCRIPT#**

Script# 是由 Nikhil Kothari 构想的一个项目，可从 `dppl6++lnkfa_po*jegdehg*jap+O_nelpOd]nl+` 免费下载。该工具使 C# 开发者能够使用 Visual Studio 编写代码，但将代码编译成 JavaScript 而非 MSIL。这种方法的主要好处是，开发者可以获得像 C# 这样的真正面向对象语言的所有常规优势，因此能够比手动编写 JavaScript 更高效地生成 JavaScript。生成的 JavaScript 旨在与 ASP.NET AJAX 配合使用，编译器会生成代码的调试版和发布版，一个包含注释和空白，另一个则将 JavaScript 精简到最小的下载大小。

Script# 提出了一种有趣的 Web 开发范式，其中 JavaScript 被视为浏览器的中间语言。该工具被许多 Web 开发者广泛使用，对于复杂的 AJAX 应用程序，它是减少使用 JavaScript 开发的负面影响的必备工具。

**零售模式的重要性**

在开发 AJAX 解决方案期间，使用调试脚本库来开发 AJAX 网页，以便 JavaScript 具有人类可读性。脚本的调试版本在开发过程中很有帮助，因为它们使开发者能够单步执行代码并诊断问题。这些调试脚本因此非常冗长，因为它们包含空白，这会增加浏览器下载的文件大小。在生产环境中，你应该使用脚本库的非调试版本，这些版本已移除所有注释和空白。

如果你正在开发自己的脚本库，这是使用 Script# 开发 JavaScript 的一个好处。

除了使用脚本库的生产版本外，你还应确保生产 Web 服务器以零售模式运行。**零售模式**是 `i]_deja*_kjbec` 文件（位于 deployment 元素下）中的一个设置，当设置为 `pnqa` 时，会覆盖各种 Web 配置设置，例如跟踪和调试开关。对于 AJAX 开发者来说，更重要的是，这是确保 Web 应用程序使用的 JavaScript 库被浏览器缓存的唯一方法。换句话说，如果你没有在生产 Web 服务器上开启零售模式，那么你的网站多个页面使用的 JavaScript 库将在每次向 Web 服务器发出页面请求时被下载。你已经得到警告了！

**使用 Microsoft AJAX 库调用 ADO.NET Data Services**

目前，Microsoft AJAX 库并未在 ASP.NET 3.5 中直接提供对 ADO.NET Data Services 的支持，但别担心，因为可以通过一个 JavaScript 库获得支持，该库可从 CodePlex 免费下载，地址为 `dppl6++sss*_kàlhat*_ki+]oljap+Naha]oa+Lnkfa_pNaha]oao*]olt;Naha]oaÈ9-//13`。这个客户端 API 位于 `Ouo*@]p]` 命名空间下，使你能够从 JavaScript 内部对 ADO.NET Data Services 进行 AJAX 调用。为了调用 ADO.NET Data Services，你必须使用脚本管理器引用此脚本库。该库通过包装 `Ouo*Jap*Sa^Namqaop` 类来工作，该类以跨浏览器兼容的方式为你处理对 XMLHTTP 的调用。

要调用数据服务，你需要实例化一个 `Ouo*@]p]*@]p]Oanre_a` 对象，该对象引用你服务的根 URI。创建后，你使用此对象通过 `@]p]Oanre_a*mqanu` 方法对你的数据服务创建查询。

`mqanu` 方法接受四个参数：第一个是表示服务根 URI 后缀的字符串（这是你的特定查询）。第二个参数是一个回调函数，将在数据服务成功响应时被调用。第三个参数是一个回调函数，将在数据服务返回错误响应时被调用。最后一个可选参数是一个用户上下文对象，表示用户上下文状态。清单 5-2 展示了一个使用 AJAX 库从 JavaScript 消费数据服务的示例（此代码用于本章后面的练习 5-2）。

**清单 5-2.** *JavaScript 中调用数据服务的示例函数*

```
bqj_pekj`kOa]n_d$%w
++cappdaahaiajp^uè_]hhaÒa]n_dPatp>kt
r]noa]n_dPatp>kt9 cap$Oa]n_dPatp>kt%7
r]noa]n_dPatp9oa]n_dPatp>kt*r]hqa7
eb$oa]n_dPatp*hajcpd:,%w
++_na]pa]nabanaj_apkpdà]p]oanre_a
r]nor_9jasOuo*@]p]*@]p]Oanre_a$?qopkian@]p]Oanre_a*or_%7
```

![Image 33](img/index-185_1.jpg)

**180**

第 5 章  ASP.NET 与 AJAX 解决方案

```
++mqanupdà]p]oanre_a(napqnjejc_qopkianosdkoah]opj]ia_kjp]ejopda oa]n_dpatp(ej_hqèjccàn]jò]hqp]pekjnabanaj_alnklanpeaoejpdanaoqhpo*
or_*mqanu$Opnejc*bkni]p$+?qopkiano; behpan9oq^opnejckb$#w,y#(H]opJ]ia%"
atl]j`9Cajàn(O]hqp]pekj(oa]n_dPatp%(kjoq__aoo(kjb]ehqna%7
y
ahoaw
`]p]?kjp]ejan*ejjanDPIH9#Lha]oaajpan]h]opj]ia#7
y
y
```



