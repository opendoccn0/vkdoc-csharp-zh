# WSa^EjrkgaY

`lq^he_rkèQl`]paOqllhean?kqjpnu$opnejcoqllheanE@(opnejc_kqjpnu%`

`Oqllheanooqllhean9pdeo*?qnnajp@]p]Okqn_a*Oqllheano*Sdana$OqllheanE@(jasK^fa_pL]n]iapan$<OqllheanE@(oqllheanE@%%*Benop$%`

`eb$oqllhean9jqhh%`

`oqllhean*?kqjpnu9_kqjpnu`

`pdeo*?qnnajp@]p]Okqn_a*O]ra?d]jcao$%`

要从浏览器访问 `WSa^CapY` 服务操作，只需输入 `+Jknpdsej`*or_+Oqllheano>u?kqjpnu;_kqjpnu9#QO=#`。这将返回所有位于美国的供应商。该服务操作的一个优点是，对于 GET 请求，其返回类型为 `EMqanu]^ha8P:`。`EMqanu]^ha8P:` 接口允许对结果进行进一步分解，这基本上意味着可以在 URL 后附加更多查询运算符。这意味着该服务操作可以像任何其他资源一样以 RESTful 方式运行，并能够使用 ADO.NET 数据服务的全部功能；例如，以下 URL 允许对返回的结果进行排序：`+Jknpdsej`*or_+Oqllheano>u?kqjpnu;_kqjpnu9#QO=#" knàn^u9?epu`。

为了确保数据服务符合 RESTful 模型，服务操作的表示方式存在某些限制：

- 只有使用 `WSa^CapY` 和 `WSa^EjrkgaY` 特性修饰的方法才被归类为服务操作。
- 服务操作只能接受 `WejY` 类型的参数。
- 如果定义了参数，参数类型必须是基本类型（字符串、整数、布尔值等）。
- 方法只能返回 `void`、`EAjqian]^ha8P:` 或 `EMqanu]^ha8P:`。泛型类型 `8P:` 必须表示数据模型中存在的资源类型。如果使用了 `EAjqian]^ha8P:`，则不允许进一步分解（例如，不能在 URL 上添加更多查询字符串）。

### 批处理

ADO.NET 数据服务支持两种形式的批处理：简单批处理和高级批处理。简单批处理选项实际上并非一个可选项，因为它在正常数据服务使用的查询和更新语义中默认提供。尽管如此，这仍然是批处理，因为可以在一次操作中处理多个结果。例如，在查询实体时，当使用 `atl]j` 查询字符串运算符来检索多个相关实体时，可以执行类似批处理的操作。类似地，当插入一个资源（例如 `?qopkian`）并内联附加相关资源（例如 `Knàno`）时，也是在执行一种批处理形式。

在大多数情况下，可以使用简单批处理来解决业务需求。然而，在某些情况下，可能需要在客户端将多个 HTTP 请求打包，然后通过单个原子性的 HTTP POST 提交到服务器。当应用程序拥有包含相关和不相关实体的数据源时，可能会发生这种情况。使用 `atl]j` 选项无法查询不相关的实体，因为没有导航链接；此外，保存这些实体将涉及多次往返，无法保证原子性要求。

ADO.NET 数据服务中实现的批处理语义使用附加到 URL 的 `^]p_d` 查询操作。当在 `O]ra?d]jcao$%` 方法上使用 `O]ra?d]jcaoKlpekjo*>]p_d` 或使用 `Ata_qpa>]p_d` 方法时，该操作会被附加到 URL。

我们可以通过 Fiddler 捕获 HTTP 请求来演示高级批处理的工作原理。为此，我们首先必须按照第 2 章“托管数据服务”部分所述，从 Visual Studio Web 开发服务器切换到 IIS。现在，我们将演示未启用批处理时会发生什么。为此，我们将在不使用批处理的情况下对上下文进行多次更改。在此示例中，我们将在将两个产品的属性持久化到服务器之前更新它们，如清单 3-21 所示。

**清单 3-21.** *不使用批处理保存更改*

```
JknpdsejÀjpepeaoajpepeao9jas
```



```markdown
# JknpdsejÀjpepeao$dppl6++dkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_%7

`ajpepeao*IancaKlpekj9IancaKlpekj*Kransnepa?d]jcao7`

`Heop8Lnk`q_po:lnk`q_po9$bnkilejajpepeao*Lnk`q_po`

`sdanal*Lnk`q_pE@99-xxl*Lnk`q_pE@99.`

`oaha_pl%*PkHeop$%7`

`lnk`q_poW,Y*QjepLne_a91,7`

`lnk`q_poW-Y*QjepLne_a9-,7`

`++I]ng]oQl`]paèjajpepeao`

`ajpepeao*Ql`]paK^fa_p$lnk`q_poW,Y%7`

`ajpepeao*Ql`]paK^fa_p$lnk`q_poW-Y%7`

`++O]ra_d]jcaosepdkqp^]p_dejc`

`ajpepeao*O]ra?d]jcao$O]ra?d]jcaoKlpekjo*Jkja%7`

**104**

第 3 章 ADO.NET 数据服务开发

当代码执行时，针对请求中的两次独立更新，会分别收到两个 HTTP 204 响应。这是数据服务 HTTP 流量交换的正常操作，因为客户端通过为请求的每个部分分别发送单个 HTTP 动词、标头和正文来与服务器通信。服务器返回的响应与请求一一对应，如清单 3-22 所示。

**清单 3-22.** *普通 HTTP 请求与响应* 名称

```
CAP+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Lnk`q_poDPPL+-*-
Qoan)=cajp6Ie_nkokbp=@K*JAP@]p]Oanre_ao
=__alp6]llhe_]pekj+]pki'tih(]llhe_]pekj+tih
Dkop6]`kjap)`]p])lk_
Lnktu)?kjja_pekj6Gaal)=hera
```

***

```
Naolkjoa
DPPL+-*-.,,KG
@]pa6Oqj(-1Fqj.,,4..6/16/-CIP
Oanran6Ie_nkokbp)EEO+2*,
T)Lksanà)>u6=OL*JAP
T)=olJap)Ranoekj6.*,*1,3.3
?]_da)?kjpnkh6jk)_]_da
?kjpajp)Pula6]llhe_]pekj+]pki'tih7_d]noap9qpb)4
?kjpajp)Hajcpd6-.-5.1
8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:
8baà:
8ajpnu:
8))Ajpepu?kjpajp)):
8+ajpnu:
8+baà:
```

为了演示批处理请求，我们将代码的最后一行修改为：

```
@]p]Oanre_aNaolkjoanaolkjoa9
ajpepeao*O]ra?d]jcao$O]ra?d]jcaoKlpekjo*>]p_d%7
```

再次执行查询将返回单个 HTTP 202 响应，如清单 3-23 所示。

**清单 3-23.** *批处理 HTTP 请求与响应* 名称

```
LKOP+`]p]oanre_a*or_+ ^]p_dDPPL+-*-
Dkop6hk_]hdkop
?kjpajp)Pula6iqhpel]np+ietà7^kqj`]nu9^]p_d$/21..]`3)b_31)0¹²)4_3-)12,3-/4/a33^%
```

第 3 章 ADO.NET 数据服务开发

**105**

```
))^]p_d$/21..]`3)b_31)0¹²)4_3-)12,3-/4/a33^%
?kjpajp)Pula6iqhpel]np+ietà7^kqj`]nu9
_d]jcaoap[4]2-.5-,)234_)0/42)]].,)5aaaà_`53,3
?]_da)?kjpnkh6jk)_]_da
```

**Naolkjoa**

```
))^]p_dnaolkjoa[,/`501-/)4041)0`25)4__3)b2/a]1³⁰,b,
?kjpajp)Pula6iqhpel]np+ietà7^kqj`]nu9
_d]jcaoapnaolkjoa[.3/,-a^.)bà^)0ab_)⁵_,)1/0ab,ba,1ba
```

***W>]p_dànaolkjoa-Y***

```
))_d]jcaoapnaolkjoa[.3/,-a^.)bà^)0ab_)⁵_,)1/0ab,ba,1ba
?kjpajp)Pula6]llhe_]pekj+dppl
?kjpajp)Pn]joban)Aj_kèjc6^ej]nu
DPPL+-*-.,0Jk?kjpajp
?kjpajp)E@6/
?]_da)?kjpnkh6jk)_]_da
?kjpajp)Pula6iqhpel]np+ietà7^kqj`]nu9
^]p_dnaolkjoa[,/`501-/)4041)0`25)4__3)b2/a]1³⁰,b,
@]p]Oanre_aRanoekj6-*,7
```

***W>]p_dànaolkjoa.Y***

```
))_d]jcaoapnaolkjoa[.3/,-a^.)bà^)0ab_)⁵_,)1/0ab,ba,1ba
?kjpajp)Pula6]llhe_]pekj+dppl
?kjpajp)Pn]joban)Aj_kèjc6^ej]nu
DPPL+-*-.,0Jk?kjpajp
?kjpajp)E@60
?]_da)?kjpnkh6jk)_]_da
@]p]Oanre_aRanoekj6-*,7
))_d]jcaoapnaolkjoa[.3/,-a^.)bà^)0ab_)⁵_,)1/0ab,ba,1baÍ
))^]p_dnaolkjoa[,/`501-/)4041)0`25)4__3)b2/a]1³⁰,b,))
```

批处理由一个或多个`MqanuKlan]pekjo`和一个或多个`?d]jcaOapKlan]pekjo`组成。`MqanuKlan]pekj`通常包含 HTTP GET 请求，而`?d]jcaOapKlan]pekj`包含 HTTP POST、PUT 和 DELETE 操作。批处理操作通过 HTTP 使用 multipart/mixed MIME 消息发送。这种方法使得请求和响应中的二进制内容与基于文本的内容在物理上得以分离。批处理响应包含针对每个接收到的请求的一个或多个`MqanuNaolkjoas`和`?d]jcaOapNaolkjoas`。如果批处理中的任何`?d]jcaOap`操作出现异常，此规则将被打破。这是因为`?d]jcaOaps`是原子性的，因此如果任何一个失败，不会为每个请求返回单独的失败响应，而是返回单个 HTTP 响应。这将导致整个批处理事务回滚。

**106**

第 3 章 ADO.NET 数据服务开发

### 实现并发

如果你曾经上过严肃的计算机科学课程，你就会知道并发主题总是会出现。讲师会花数小时讲解关于分布式计算、信号量超时、互斥、竞态条件、死锁和饥饿的理论。这个话题让我（John）提不起兴趣，因为我个人找不到任何真正让我兴奋的地方——直到我进入职场，才意识到它实际上非常重要！

并发是多个计算进程同时执行的一种属性：它对于扩展大型分布式系统至关重要，因为你希望多个服务器能够同时与多个资源交互。当数据需要同时更改时，问题就出现了。突然间，你必须理解原始请求的状态，并将其与新请求进行比较。此外，你需要确保在更改某些数据之前，锁定其他用户，直到你的更改执行完毕。这时，讲师关于信号量超时、互斥和其他概念的话语开始在你耳边回响。

为了实现资源上的原子性并发，通常需要一些比较依据来识别资源是否已更改。在传统应用程序中，会使用版本号，每次更改时递增。如果你的版本号不匹配，就会发生并发异常。在现代应用程序中，设计良好的数据库结构包含时间戳，可用于确定某一行自上次请求以来是否已更改。当你想要同步多个离线数据库时，这种机制也用于复制。

在实践中，不同类型的应用程序对并发有不同的要求，本质上，你要么关心并发，要么不关心！如果你不关心并发，默认情况下 ADO.NET 数据服务使用“最后更改获胜”模型，这意味着每次更改都会被最后一次更改覆盖，而不进行任何检查。如果并发是你关心的问题，那么你会很高兴地知道 ADO.NET 数据服务实现了一种简洁的方式来处理这种情况，并且遵循 HTTP 标准。

这个概念被称为实体标签（ETag），在 HTTP 1.1 规范中有描述。ETag 本质上是一个 HTTP 响应标头，放置在来自 Web 服务器的响应中。ETag 可以是任何适合并发检查的字段，例如时间戳或版本号。当你修改任何实体时，ETag 值会在 HTTP `If-Match` 请求标头中发送，然后与服务器上存储的值进行核对。

如果 ETag 不匹配，服务器将返回 HTTP 412“前提条件失败”状态响应。此状态响应表明请求失败，因为客户端的某个条件未满足，在我们的案例中，这是因为 `If-Match` 标头中的值与服务器不匹配。并发请求的流程如图 3-8 所示。

第 3 章 ADO.NET 数据服务开发

**107**

```
HTTP GET
Http Header : ETAG “xxxeert”
Resource

HTTP PUT,
DELETE,
UPDATE
Http Header : If-Match :“xxxeert”

Client
Updated Resource
Server

Success : HTTP 2*
Concurrency Failure: HTTP Exception 412
```

**图 3-8.** *并发请求/响应*

为了使用 ETag 实现并发令牌，框架必须在给定时间点对资源有一致的视图。ADO.NET 数据服务框架仅对开发人员明确标记的资源执行并发检查。
```


这是通过开发团队首先识别出一组在每次更新资源时都会发生变化的属性来实现的。时间戳属性是 ETag 的理想候选，因为它具有 ETag 语义所需的一致性。因此，实现并发检查的第一步是在底层物理数据结构的每个实体中添加时间戳属性。如果数据源由另一个应用程序提供或由第三方拥有，则无法进行这些更改，因此必须找到其他并发属性。ADO.NET Data Services 框架解决了这个问题，并提供了在数据模型上标记一个或多个属性的能力，这些属性将构成 ETag“并发令牌”。ETag 通过在类上使用 `WAP]cY` 属性来实现，如清单 3-24 所示，或作为 EDM 中的注释。

**清单 3-24.** *CLR 类上的 ETag 属性*

```
W@]p]Oanre_aGau$Nk_gOp]nEj`q_paaE@%Y

WAP]c$@]paIkèbeà%Y

lq^he__h]ooEj`q_paa

w

lq^he_ejpNk_gOp]nEj`q_paaE@wcap7oap7y

lq^he_opnejcBenopJ]iawcap7oap7y

lq^he_opnejcH]opJ]iawcap7oap7y

lq^he_^kkhCnkqlwcap7oap7y

**108**

第 3 章 ADO.NET 数据服务开发

lq^he_opnejcLanbknian?]packnuwcap7oap7y

lq^he_ejpUa]nEj`q_pàwcap7oap7y

lq^he_@]paPeia@]paIkèbeàwcap7oap7y

y
```

要为实体框架模型中的实体设置并发检查，需要将每个属性的并发模式设置为 `Betà`，这会将 `WAP]cY` 属性分配给这些属性。如果 ADO.NET Data Services 框架遇到一个类，其属性已被标记了 `WAP]cY` 属性，它将使用 ETag 规则；否则，它将回退到默认的“最后更改生效”持久性策略。

根据 HTTP 规范，当从服务器返回资源时，ETag 属性应应用于 HTTP 标头。这在处理单个资源时完全符合 Atom 发布协议规则，但当存在资源集合时，这根本不起作用。这是因为现在我们在 HTTP 标头中为多个资源设置了一个 ETag。ADO.NET Data Services 框架通过将 ETag 应用于作为返回集合一部分的单个资源来解决此问题。在 JSON 中，ETag 应用于 JSON 的 `[[iap]`]p]` 属性。本质上，这意味着在集合的标头中返回的 ETag 标头将被忽略。清单 3-25 给出了一个返回集合的示例，显示了这些 ETag 值。

**清单 3-25.** *数据馈送中的 ETag*

```
=pkiBkni]psepdAP]c

8baà:

8ajpnui6pula9JknpdsejÌkàh*?qopkiano

i6ap]c9#=hbnaò!.,Bqppangeopa#(#I]ne]!.,=jàno#:

8))Ajpepu?kjpajpo)):

***

8+ajpnu:

8ajpnui6pula9JknpdsejÌkàh*?qopkiano

i6ap]c9#=j]!.,Pnqfehhk!.,Ail]nà]`ko

!.,u!.,dah]`ko#(#=j]!.,Pnqfehhk#:

8))Ajpepu?kjpajpo)):

***

8+ajpnu:

8+baà:

FOKJBkni]psepdAP]c

第 3 章 ADO.NET 数据服务开发

**109**

w`6

W

w

[[iap]`]p]6

w

QNH6dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+?qopkiano$X#=HBGEX#%(

ap]c6XX#=hbnaò!.,BqppangeopaX#(X#I]ne]!.,=jànoX#X(

pula6JknpdsejÌkàh*?qopkiano

y(

8))Ajpepu?kjpajpo)):

***

y(

w

[[iap]`]p]6

w

QNH6dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+?qopkiano$X#=J=PNX#%(

ap]c6XX#=j]!.,Pnqfehhk!.,Ail]nà]`ko!.,u!.,dah]`koX#(

X#=j]!.,PnqfehhkX#X(pula6JknpdsejÌkàh*?qopkiano

y

8))Ajpepu?kjpajpo)):

***

y

y
```

每次发送 HTTP PUT、DELETE 或 POST 请求时，都会在服务器端验证并发令牌。默认情况下，只要在实体上定义了并发属性，数据服务就会在服务器上进行并发比较。这要求客户端包含带有正确值的 `If-Match` 标头；默认情况下，并发资源必须包含此标头。有时客户端不知道这个并发令牌，或者即使存在潜在的并发问题，您也可能想要覆盖资源。ADO.NET Data Services 使用 `If-Match=“*”` 标头（表示“任何值都将匹配”）来强制覆盖资源。以下练习展示了如何在上一章创建的 Northwind 实体数据模型上实现并发。

**练习 3-4：实现并发**

本练习使用 Northwind 数据库演示如何向实体数据模型添加并发令牌。然后，它使用 Fiddler 演示并发冲突。您将为 `Oqllheano` 实体的 `=``naoo`、`?epu` 和 `Lkop]h?kà` 属性包含并发检查。

**1.** 在 Northwind 实体数据模型中，突出显示 `Oqllheano` 实体的 `=``naoo` 字段属性。在属性区域中，将并发模式设置修改为 `Fixed`，如图 3-9 所示。对 `?epu` 和 `Lkop]h?kà` 字段重复此过程。完成后，关闭模型并重新生成 Northwind 项目。

![Image 21](img/index-117_1.jpg)

**图 3-9.** *在实体框架中更改并发选项*

**2.** 按 `Ctrl+F5` 运行 Northwind Visual Studio 项目。打开 Fiddler，在请求构建器中输入 `dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+Oqllheano$-%`，并对此数据执行 HTTP GET。如果在 Fiddler 的会话检查器中查看响应，您应该会看到 ETag HTTP 标头包含 `AP]c6S+#05!.,Ceh^anp!.,Op*-#(#H=#(#A?-!.,0O@#`。

**3.** 在 Fiddler 中输入清单 3-26 所示的标头和请求正文，将 HTTP 动词更改为 PUT，然后单击执行。这将尝试将 `?epu` 值修改为 `Hkj`kj`，但会失败，并返回 HTTP 412 状态码，错误描述为“请求标头中的 etag 值与对象的当前 etag 值不匹配。”

**清单 3-26.** *并发请求*

```
NamqaopDa]àn

Qoan)=cajp6Bè`han

Dkop6]`kjap)`]p])lk_

?kjpajp)Pula6]llhe_]pekj+fokj

=__alp6]llhe_]pekj+fokj

?kjpajp)Hajcpd6/-/

Eb)I]p_d6S+#05!.,Ceh^anp!.,Op*-#(#H=#(#A?-!.,0O@#

**Namqaop>kù**

w

OqllheanE@6-(

?kil]juJ]ia6Atkpe_Hemqeò(

?kjp]_pJ]ia6?d]nhkppa?kklan(

?kjp]_pPepha6Lqn_d]oejcI]j]can(

=``naoo605Ceh^anpOp*(

?epu6Hkj`kj(

Nacekj6jqhh(

Lkop]h?kà6A?-0O@(

?kqjpnu6QG(

Ldkja6$-3-%111)....Ï(

B]t6jqhh(

DkiaL]ca6jqhh

y
```

**注意** 这种应用并发的方法容易出错。为了有效地实现并发，强烈建议您更改底层数据模型并添加一个 `Peiaop]il` 字段。

### 保护服务

软件应用程序中的安全机制大致分为两类：身份验证和授权。简单来说，**身份验证**用于根据身份验证存储来验证用户提供的凭据。身份验证方法有多种示例，例如集成 Windows、摘要、基本和 .NET Passport 身份验证。**授权**发生在身份验证之后，本质上决定了用户可以访问哪些资源。系统中使用的典型角色可以是管理员、团队领导、经理和数据操作员。与身份验证类似，也有各种可用的授权选项，例如开箱即用的 ASP.NET Membership API，甚至是简单的将用户与角色关联的自定义数据库存储。



#### 数据服务中的授权与认证

数据服务中的授权与认证功能分布在四个特性中：主机认证模型的继承、资源的可见性、执行前的数据拦截以及服务操作。此外，还可以通过使用 SSL 实现传输级保护。这些特性如何映射到认证和授权机制，如表 3-7 所示。

**表 3-7.** *数据服务安全性*

| **特性** | **安全领域** |
| --- | --- |
| 主机认证模型的继承 | 认证 |
| 资源可见性 | 授权 |
| 拦截数据 | 授权 |
| 服务操作 | 授权 |

#### 主机认证的继承

`ADO.NET Data Services` 并未直接实现安全认证。做出这一设计决策的原因是为了简化模型，并且不引入另一种安全机制。因此，为了提供安全性，数据服务依赖于主机提供者来实现这一效果——这一点始终成立，因为运行时主机总是必需的。数据服务可以运行的主机类型包括 ASP.NET 以及一个可用于创建自定义 WCF 主机的接口。如果主机运行在 IIS 中，服务可以利用提供的认证模型之一，例如基本认证或集成 Windows 安全认证。此外，如果服务仅在 ASP.NET 认证模型下运行，还可以使用表单安全认证。

在规划认证时，开发者只需查看他们当前如何对 Web 服务进行认证，并接入相同的方法即可。为此，客户端程序集在 `@]p]Oanre_a?kjpatp` 上公开了一个 `E?naàjpe]ho` 接口，该接口可用于指向一个为服务实现安全性的对象。

#### 资源可见性

`ADO.NET Data Services` 的主要特性是能够使用 RESTful 接口向应用程序公开资源。必须实现的一个关键安全特性是限制应用程序与这些资源交互的能力。例如，您可能不希望允许应用程序浏览系统中的所有实体。同样，您可能希望阻止应用程序删除多个相关实体所需的引用数据。为了实现这一结果，`ADO.NET Data Services` 提供了资源容器级别的安全性，以限制对每个公开实体的查询、更新和写入操作。这些权限在表 3-8 中进行了概述。

**表 3-8.** *实体集范围权限*

| **资源容器权限** | **描述** |
| --- | --- |
| `AjpepuOapNecdpo*=hh` | HTTP GET 单/多个、PUT、DELETE、POST |
| `AjpepuOapNecdpo*=hhNa]` | HTTP GET 单/多个 |
| `AjpepuOapNecdpo*=hhSnepe` | HTTP PUT、POST、DELETE |
| `AjpepuOapNecdpo*Na]Ìqhpelha` | HTTP GET 单/多个 |
| `AjpepuOapNecdpo*Na]Òejcha` | HTTP GET 单个 |
| `AjpepuOapNecdpo*Snepa=llaj` | HTTP POST |
| `AjpepuOapNecdpo*Snepa@ahapa` | HTTP DELETE |
| `AjpepuOapNecdpo*SnepaQl`]pa` | HTTP PUT |
| `AjpepuOapNecdpo*Jkja` | 不允许任何动词权限，且在元数据中不可见 |

实体权限除了 `Na]Òejcha` 权限外，都相当不言自明。此权限提供了阻止用户执行浏览操作的能力，当您拥有不应仅以单一形式返回给应用程序的敏感数据时，这非常有用。

默认情况下，当您首次创建数据服务时，所有资源都是锁定的。您必须采取的第一个操作是在提供给您的静态 `Ejepe]hevaOanre_a$%` 方法中为您的资源授予安全访问控制。这是通过移除该静态方法中的注释并将其替换为访问规则来实现的。为了减少代码行数，可以通过指定 `&` 来为所有实体授予通用权限，然后仅为不符合常规的实体应用单独的权限。清单 3-27 中的代码示例展示了一个默认允许对所有资源进行完全访问的服务。不符合此规则的实体是 `Lnk`q_p` 和 `?]packnu`。`Lnk`q_p` 实体允许完全读取访问。`?]packnu` 实体权限展示了一个示例，其中多个权限可以通过用 `x` 分隔每个权限来作为位掩码相加。这些限制不仅应用于顶层容器级别，而且每当资源作为更大 URL 查询的一部分被寻址时也会应用，例如，当实体作为带有 `atl]jò` 运算符的查询的一部分时。

**清单 3-27.** *资源权限访问脚本*

```
j]iaol]_aJknpdSejÒanre_a
w
lq^he__h]ooJknpdSej`@]p]Oanre_a6@]p]Oanre_a8JknpdSejÀjpepeao:
w
lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%
w
_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hh%7
_kjbec*OapAjpepuOap=__aooNqha$Lnk`q_p(AjpepuOapNecdpo*=hhNa]`%7
_kjbec*OapAjpepuOap=__aooNqha$?]packneao(AjpepuOapNecdpo*Na]Òejcha xAjpepuOapNecdpo*SnepaQl`]pa%7
y
y
y
```

以这种方式应用资源可见性的主要缺点是，可见性是针对服务硬编码的，并且安全性是针对整个实体设置的，而不是在行级别。这些缺陷可以通过结合使用拦截器和服务操作来解决。

##### 隐藏敏感数据

当您想要限制在实体的公共接口上显示的属性时，`WEcjknaLnklanpeaoY` 属性非常有用。这可以在类型级别指定，并可用于完全忽略模型中某些不应公开的属性。这可以在一个只有少数属性需要限制的模型上使用，并且当您不想对实体进行超类化时很有帮助。如何应用此属性的示例见清单 3-28。

**清单 3-28.** *应用忽略属性特性*

```
WEcjknaLnklanpeao$Lne_a%Y
lq^he__h]oo=qpkik^eha
w
lq^he_ejp=qpkik^ehaÈwcap7oap7y
lq^he_`kq^haLne_awcap7oap7y
***
y
```

#### 拦截数据

如本章前面所述，有两种类型的拦截器：更改拦截器和查询拦截器。拦截器提供了在针对数据模型执行查询或更新之前注入代码的能力。当您想要实现验证逻辑或基于每个请求的行级安全权限时，这非常有用。一个经常需要的典型安全策略是限制用户只能看到他们自己的数据。例如，在社交书签应用程序中，当您想要限制经过身份验证的用户只能看到他们自己的书签和相关数据项时，就会用到这一点。

为了实现这种限制，可以使用查询拦截器谓词来获取 HTTP 请求的安全主体。然后，您可以将此主体添加到将要执行的查询中。一旦针对此资源定义了谓词，无论应用程序如何导航到该资源（无论是在顶层还是作为更大查询的一部分，例如使用 `atl]j`` 查询字符串运算符时），它都将针对该资源执行。



