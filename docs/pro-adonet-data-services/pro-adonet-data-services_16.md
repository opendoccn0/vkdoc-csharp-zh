# 排版后的文档

`lq^he_JknpdsejÀjpepeao$chk^]h66Ouopai*Qneoanre_aNkkp%6`

`^]oa$oanre_aNkkp%`

`w`

***

`y`

`lq^he_Ouopai*@]p]*Oanre_ao*?heajp*@]p]Oanre_aMqanu8?qopkiano:?qopkiano` `w`

`cap`

`w`

`eb$$pdeo*[?qopkiano99jqhh%%`

`w`

`pdeo*?qopkiano9^]oa*?na]paMqanu8?qopkiano:$?qopkiano%7`

`y`

`napqnjpdeo*?qopkiano7`

`y`

`y`

***

`lq^he_rkè=``Pk?qopkiano$?qopkiano_qopkiano%`

`w`

`^]oa*=``K^fa_p$?qopkiano(_qopkiano%7`

`y`

***

`y`

现在，如果你返回到已生成的类型，你会注意到在数据服务的 RTM 版本中，这些类型不支持 `EJkpebuLnklanpu?d]jcaòr EJkpebuLnklanpu?khha_pekj?d]jcà`。这些接口在 .NET 中非常重要，因为它们用于通知客户端（通常是绑定客户端）某个属性值已更改。自动生成中省略这些接口的原因是 ADO.NET 数据服务团队希望这些类尽可能简洁。如果你的客户端需要这些绑定接口，你可以手动将这些接口添加到客户端类型中；对 `?qopkiano` 类型执行此操作的示例如清单 3-8 所示。

**86**

第 3 章 ADO.NET 数据服务开发

**清单 3-8.** *INotifyPropertyChanged 接口的实现* `lq^he_l]npe]h_h]oo?qopkiano6`

`Ouopai*?kilkjajpIkàh*EJkpebuLnklanpu?d]jcà`

`w`

`lq^he_arajpOuopai*?kilkjajpIkàh*Lnklanpu?d]jcaÀrajpD]j`han Lnklanpu?d]jcà7`

`lnkpa_pàrenpq]hrkèKjLnklanpu?d]jcà$opnejclnklanpuJ]ia%`

`w`

`eb$Lnklanpu?d]jcà9jqhh%`

`w`

`Lnklanpu?d]jcà$pdeo(jas`

`Ouopai*?kilkjajpIkàh*Lnklanpu?d]jcaÀrajp`

`=nco$lnklanpuJ]ia%%7`

`y`

`y`

***

`lq^he_opnejc=``naoo`

`w`

`cap`

`w`

`napqnjpdeo*[=``naoo7`

`y`

`oap`

`w`

`eb$r]hqa9pdeo*[=``naoo%`

`w`

`pdeo*Kj=``naoo?d]jcejc$r]hqa%7`

`pdeo*[=``naoo9r]hqa7`

`pdeo*Kj=``naoo?d]jcà$%7`

`pdeo*KjLnklanpu?d]jcà$=``naoo%7`

`y`

`y`

`y`

`lner]paopnejc[=``naoo7`

`l]npe]hrkèKj=``naoo?d]jcejc$opnejcr]hqa%7`

`l]npe]hrkèKj=``naoo?d]jcà$%7`

***

`y`

现在我们已经了解了客户端程序集的一些高级特性，接下来让我们使用一个 .NET 客户端来使用 Northwind 数据服务。为了保持练习的简洁性，你将使用一个 Windows 控制台应用程序来使用该服务。

![Image 19](img/index-94_1.jpg)

第 3 章 ADO.NET 数据服务开发

**87**

**练习 3-2：使用 .NET 客户端使用数据服务**

本练习中的步骤概述了如何使用一个简单的 .NET 客户端控制台应用程序来使用数据服务。

**1.** 在 Visual Studio 2008 中，通过选择“文件”->“新建”->“项目”来创建一个新的控制台项目。选择“控制台应用程序”项目类型，输入 **ClientConsoleApp** 作为项目名称，然后单击“确定”。

**2.** 你必须运行 Northwind 数据服务才能添加服务引用。打开 Northwind 数据服务 Visual Studio 2008 项目，然后按 Ctrl+F5 以调试模式运行该服务。这应该在浏览器中以 URL `dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+` 的形式运行该服务。

**3.** 通过右键单击 `ClientConsoleApp` 项目并选择“添加服务引用”来生成将与 Northwind 数据服务交互的 .NET 客户端代理类。在出现的对话框中，在“地址”文本框中输入 `dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+`，然后单击“前往”。Northwind 数据服务应显示在对话框的左侧窗格中，如图 3-6 所示。在“命名空间”文本框中输入 **NorthwindDataService**，然后单击“确定”。

**图 3-6.** *添加数据服务引用*

**4.** 将清单 3-9 中的代码添加到控制台应用程序中现有的 `Lnkcn]i*_o` 类中，以从数据服务中检索完整的客户列表。这等同于在 Web 浏览器中输入 `dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+?qopkiano`。

**88**

第 3 章 ADO.NET 数据服务开发

**清单 3-9.** *检索客户列表*

```
qoejcOuopai7
qoejcOuopai*?khha_pekjo*Cajane_7
qoejcOuopai*Hejm7
qoejcOuopai*Patp7
qoejcOuopai*@]p]*Oanre_ao*?heajp7
qoejc?heajp?kjokha=ll*Jknpdsej`@]p]Oanre_a7
j]iaol]_a?heajp?kjokha=ll
w
_h]ooLnkcn]i
w
op]pe_rkeÌ]ej$opnejcWY]nco%
w
JknpdsejÀjpepeaojknpdsej`@]p]?pt9jas
JknpdsejÀjpepeao$jas
Qne$dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+%%7
@]p]Oanre_aMqanu8?qopkiano:_qopkiano9
jknpdsej`@]p]?pt*?na]paMqanu8?qopkiano:$+?qopkiano%7
bkna]_d$?qopkiano_qopkianej_qopkiano%
w
?kjokha*SnepaHeja$Opnejc*Bkni]p$?qopkianE@6w,y(
?kil]ju
J]iaw-y(_qopkian*?qopkianE@(_qopkian*?kil]juJ]ia%%7
y
?kjokha*Na]`Heja$%7
y
y
y
```

**语言集成查询支持**

如第 1 章所述，语言集成查询 (LINQ) 是 .NET Framework 3.0 中引入的一组新功能。LINQ 的核心是一组称为标准查询运算符 (SQO) 的集合扩展方法。这些方法代表一组可以在任何数据源上执行的函数，类似于 SQL 语句，例如 `OAHA?P`、`FKEJ`、`SDANA`、`CNKQL>U` 等。LINQ 使开发人员能够跨多个数据源（例如 LINQ to XML 和 LINQ to Dataset）以标准方式操作对象。最近，该库已扩展为支持 LINQ to Entities 操作，作为实体框架的一部分。这在使用这些不同的数据源时提供了相同级别的通用性。

第 3 章 ADO.NET 数据服务开发

**89**

ADO.NET 数据服务附带了自己的用于数据服务的 LINQ 提供程序，该提供程序允许你编写 LINQ 查询，然后将其转换为基于 URL 的查询字符串。这是因为数据源是使用 `EAjqian]^ha8P:` 和 `EMqanu]^ha8P:` 接口公开的，这意味着它们继承了 SQO 列表，从而允许编写 LINQ 语句。

这非常有用，因为这意味着你无需成为 URL 查询语言专家即可使用 ADO.NET 数据服务。它还减少了编写 URL 查询所需的代码量——你可以想象一下否则必须包含的所有字符串追加函数！

LINQ to REST（我们将这样称呼这个 LINQ 提供程序）支持大多数 LINQ SQO，并将 LINQ 查询表达式或方法调用语法转换为 URL 请求。LINQ to REST 不支持的主要 LINQ 语义是展开、联接和子查询相关数据。

分组或聚合操作（例如 `=ju`、`Cnkql>u`、`?kqjp`、`I]t`、`Iej` 等）也是不允许的。这些表达式的问题在于它们无法映射到目标服务中的 URL，因为 LINQ 语言比 URL 更丰富。如果你尝试这些操作之一，请在查询之后设置一个断点，以查看从 LINQ 表达式构造的错误数据服务 URL。

清单 3-10 显示了一个受支持的 LINQ 查询示例，该查询等同于前面清单 3-6 中显示的基于 URL 的 `@]p]Oanre_aoMqanu`。请注意，查询的结果使用匿名类型将查询结果转换为新类型 `@]p]Oanre_aMqanu8?qopkian:`。

**清单 3-10.** *LINQ 查询示例*

```
@]p]Oanre_a?kjpatpoanre_a9jas@]p]Oanre_a?kjpatp$QNH%7
r]nmqanu9bnki_ejoanre_a*Oqllheano
knàn^u_*?kqjpnu
oaha_p_7
```

**什么是匿名类型？**

匿名类型提供了一种封装一组一个或多个公共只读属性的方法。它们由编译器使用，避免了显式定义新类型。它们通常用于 LINQ `oaha_p` 表达式中，因为它们允许从另一个类型的某些属性创建新类型。例如，以下查询将生成一个新的匿名类型，其中包含两个只读属性 `?khkn` 和 `Lne_a`：

```
r]nlnk`q_pMqanu9bnkilnkèjlnk`q_po
oaha_pjaswlnk`*?khkn(lnk`*Lne_ay7
bkna]_d$r]nrejlnk`q_pMqanu%
w
?kjokha*SnepaHeja$?khkn9w,y(Lne_a9w-y(r*?khkn(r*Lne_a%7
y
```

**90**

第 3 章 ADO.NET 数据服务开发

**创建、更新和删除数据 (CUD 操作)**

在执行创建、读取、更新和删除 (CRUD) 操作时，会使用三种类型的 HTTP



### HTTP 成功状态码

成功状态码由服务器返回。表 3-3 中列出的这些状态码之间的主要区别在于，更新和删除操作不返回响应正文，而 GET 和 POST 操作会返回。所有状态码都会暴露给客户端，但 HTTP GET 除外，当使用 `@]p]Oanre_aMqanu8P:` 查询数据服务时，该状态码对客户端是屏蔽的。在使用 Fiddler 等工具调试问题时，了解这些状态码会很有用。

**表 3-3.** *HTTP 操作成功返回码*

| 操作 | 成功码 |
|-----------|-------------|
| GET | 200 OK |
| POST | 201 Created |
| PUT | 204 No-Content |
| DELETE | 204 No-Content |
| MERGE | 204 No-Content |

客户端程序集 `Ouopai*@]p]*Oanre_ao*?heajp*&` 包含用于处理表 3-4 中列出的 CUD 操作的基础方法。从客户端更新更改的基本流程是使用这些方法中的一个或多个来在 `@]p]Oanre_a?kjpatp` 中添加、更新和删除实体。一旦对本地上下文进行了更改，就会使用 `@]p]Oanre_a?kjpatp` 上的 `O]ra?d]jcao$%` 方法持久化这些更改。客户端的本地 `@]p]Oanre_a?kjpatp` 对象包含所有已更改的实体，并通过适当的 HTTP 请求（POST、PUT、DELETE 或 UPDATE）将这些更改发送到数据服务。然后，服务器将尝试使用 `EQl`]p]^ha` 接口将这些更改更新到数据源，并将 `@]p]Oanre_aNaolkjoa` 对象返回给客户端。我们将在“批处理”部分讨论 `@]p]Oanre_aNaolkjoa` 对象。

**表 3-4.** *客户端 CUD 方法*

| 方法 | 描述 |
|--------|-------------|
| `=``Hejg` | 标记 `@]p]Oanre_a?kjpatp` 中要创建的关系链接（注意，这是一个冗余方法；我们建议您使用 `OapHejg`。） |
| `=``K^fa_p` | 标记 `@]p]Oanre_a?kjpatp` 中要添加到实体集的对象 |
| `=pp]_dHejg` | 将链接附加到实体集 |
| `=pp]_dPk` | 将实体添加到 `@]p]Oanre_a?kjpatp` |
| `@ahapaHejg` | 从 `@]p]Oanre_a?kjpatp` 中删除链接 |
| `@ahapaK^fa_p` | 标记 `@]p]Oanre_a?kjpatp` 中要删除的对象 |
| `@ap]_d` | 从 `@]p]Oanre_a?kjpatp` 中移除实体 |
| `@ap]_dHejg` | 从 `@]p]Oanre_a?kjpatp` 中移除请求的关系 |
| `OapHejg` | 标记 `@]p]Oanre_a?kjpatp` 中要创建的关系链接 |
| `Ql`]paK^fa_p` | 标记 `@]p]Oanre_a?kjpatp` 中要在实体集中更新的对象 |

上下文中持有的每个实体和链接都使用实体状态进行跟踪，该状态指示对象是已添加、已更新、已删除还是未更改。然后，`K^fa_pOp]paI]j]can` 使用这些状态来确定哪些实体被发送到服务器进行更新。实体状态列在表 3-5 中。

**表 3-5.** *实体状态枚举*

| 枚举名称 | 描述 |
|-----------|-------------|
| `@ap]_dà` | 自上次 `O]ra?d]jcao$%` 调用以来，该实体已被分离。 |
| `Qj_d]jcà` | 自上次 `O]ra?d]jcao$%` 调用以来，该实体未更改。 |
| `=`à` | 自上次 `O]ra?d]jcao$%` 调用以来，该实体已被添加。 |
| `@ahapà` | 自上次 `O]ra?d]jcao$%` 调用以来，该实体已被删除。 |
| `Ikèbeà` | 自上次 `O]ra?d]jcao$%` 调用以来，该实体已被删除。 |

为了演示如何使用 CUD 操作，我们提供了示例，展示了插入、更新和删除实体，以及一个展示如何插入实体及其关联的示例。

#### 创建实体

如果要将新记录插入到数据源中，必须首先将对象添加到本地上下文中，然后再启动 `O]ra?d]jcao$%` 来持久化更改。有两种方法可以实现这一点：您可以使用重载方法 `=``PkWAjpepuY` 或 `=``K^fa_p` 方法。使用 `=``K^fa_p` 方法时，可以避免在方法调用中添加实体集字符串名称。无论您选择哪种方式，都必须在调用 `O]ra?d]jcao$%` 方法之前将实体添加到上下文中，如清单 3-11 所示。

**清单 3-11.** *插入数据示例*

```
JknpdsejÀjpepeaoajpepeao9jasJknpdsejÀjpepeao$jasQne$dppl6++hk_]hdkop6--,-
+Jknpdsej`*or_+%%7
?qopkiano_qopkian9jas?qopkiano$%7
_qopkian*?qopkianE@9PAOP-7
_qopkian*?kil]juJ]ia9Paopejc?knlEj_7
_qopkian*?kjp]_pJ]ia9FkaOiepd7
_qopkian*?kjp]_pPepha9Lnaoeàjp7
_qopkian*=``naoo90,,,Pahacn]ld=rajqa(Oqepa2,,7
_qopkian*?epu9>angahau7
_qopkian*Nacekj9?=7
_qopkian*Lkop]h?kà9503,17
_qopkian*?kqjpnu9QO=7
ajpepeao*=``K^fa_p$?qopkiano(_qopkian%7
ajpepeao*O]ra?d]jcao$%7
```

#### 更新实体

要成功更新实体，您首先需要通过查询服务或将其附加到上下文（如上一个示例所示）将其加载到 `@]p]Oanre_a?kjpatp` 中。如果您现在更改新客户实体的联系人名称字段并调用 `Ql`]paK^fa_p$%` 方法，这将在调用 `O]ra?d]jcao$%` 方法之前标记要更新的对象，如清单 3-12 所示。

**清单 3-12.** *更新数据示例*

```
_qopkian*?kjp]_pJ]ia9Fka>hkcco7
ajpepeao*Ql`]paK^fa_p$paop?qopkian%7
ajpepeao*O]ra?d]jcao$%7
```

#### 删除实体

如果要从服务器删除对象，请使用 `@ahapaK^fa_p$%` 方法标记要删除的对象；在下一个持久化点，该对象将从上下文中物理移除。从上下文中删除对象时，您需要在调用 `@ahapaK^fa_p$%` 方法之前将其加载到上下文中，如清单 3-13 所示。此示例展示了 `_qopkian` 对象由 LINQ 实例化，然后通过 `BenopKn@ab]qhp$%` 方法从可枚举列表中返回第一个对象。此方法使用泛型将此对象转换为客户实体对象。

**清单 3-13.** *删除数据示例*

```
?qopkiano_qopkian9ajpepeao*Ata_qpa8?qopkiano:$jas
Qne$?qopkiano$#PAOP-#%(QneGej`*Nah]pera%%*BenopKn@ab]qhp$%7
ajpepeao*@ahapaK^fa_p$_qopkian%7
```

**提示** 如果要对实体执行 CUD 操作，它们必须首先存在于上下文中。这可以通过将实体加载到上下文中来实现。如果对象是在客户端创建的，然后通过 `=pp]_dPk` 方法附加到上下文，则可以避免与服务器的往返。当您只想删除实体时，这可能很有用。在这种情况下，所需要的只是一个具有适当实体键值集的对象实例。您可以通过首先使用实体类型的静态构造方法创建实体来实现这一点。然后，在调用 `@ahapaK^fa_p` 方法之前，应将实体附加到上下文，最后调用 `O]ra?d]jcao$%` 方法将其从数据服务中移除，这只需要一次服务器往返。

#### 实体关联

除了添加、删除和更新实体的能力之外，还可以更改实体的链接。链接本质上保存了实体之间的关联方式；例如，一个客户有多个订单。实体链接基本上有三种状态：已添加、已删除和未更改，如实体状态枚举所指定的。

要创建实体之间的链接，请使用 `@]p]Oanre_a?kjpatp` 上的 `OapHejg` 方法。此方法具有以下签名：

```
OapHejg$K^fa_pAjpepuOapOkqn_a(opnejcOkqn_aLnklanpu(K^fa_p AjpepuOapP]ncap%
```

使用此方法时，它会通知上下文，源实体和目标实体之间现在存在一个由 `Okqn_aLnklanpu` 参数表示的链接。如果 `Okqn_aLnklanpu` 不为 null，则链接以“已添加”状态添加，然后由 `K^fa_pOp]paI]j]can` 在下次访问服务器时发送。如果 `Okqn_aLnklanpu` 为 null，则链接以“已删除”状态添加，这将从服务器中移除该链接；其工作方式类似于 `@ahapaHejg` 方法。以下是使用 `OapHejg` 的示例：

```
ajpepeao*OapHejg$_qopkian(Knàno(knàn%7
```



##### 删除链接

要删除链接，`@ahapaHejg` 方法会将已跟踪链接的状态更改为 `Deleted` 状态。它的方法签名与 `OapHejg` 方法类似，但区别在于它会将链接状态设置为 `Deleted` 而非 `Added`。以下是使用 `@ahapaHejg` 的示例：

```
ajpepeao*@ahapaHejg$_qopkian(Knàno(knàn%7
```

可以使用 `@ap]_dHejg` 方法分离已错误添加到上下文中的链接。此方法会将该链接从当前由上下文跟踪的链接列表中移除。这在构建和链接将在单次往返操作中更新到服务器的实体时非常有用。

#### 合并实体

当修改实体的某些属性时，可以通过执行 HTTP `MERGE` 操作将这些更改合并到服务器。此操作确保仅更新已更改的属性，而所有其他属性将在服务器上保留。这与 HTTP `PUT` 不同，后者会覆盖整个实体。此特性还意味着有效负载减少，因为请求中只需发送已更改的属性。

目前，`Ouopai*@]p]*@]p]Oanre_ao*?heajp*&` 程序集不支持此类操作。但是，可以通过 HTTP 库的调用实现。此特性的一个有用应用场景是在 AJAX 客户端中，您只想与服务器交换最少量的数据。

#### 延迟加载

延迟加载是一种软件设计模式，用于将对象的初始化推迟到需要时。当从数据服务请求数据时，包含在实体关系链接中的实体相关数据不会立即加载，因为加载这些相关数据可能会涉及大量潜在的不必要数据。如上一章所述，如果需要一次性获取相关数据，可以通过使用 `atl]j`` 查询字符串运算符进行即时加载。处理延迟加载数据有两种方式：隐式和显式。这种区别非常微妙但很重要。隐式模式本质上意味着模型处理相关数据的加载，并且不需要额外的代码来获取这些数据。基本上，如果您在客户端执行请求相关数据的查询，客户端会直接访问服务器获取这些数据，而无需任何额外代码。显式方法意味着您需要通过编写额外代码来显式加载这些相关数据。

ADO.NET 数据服务复用了实体框架 V1 的加载数据方法，默认情况下采用显式模型，通过使用 `Hk]`Lnklanpu$%` 方法将相关数据加载到 `@]p]Oanre_a?kjpatp` 中。这一设计决策是由 ADO.NET 数据服务开发团队做出的，因为他们希望开发人员意识到，每次需要相关数据时，都必须显式使用一个会涉及与数据存储往返的方法。要实现 `Hk]`Lnklanpu$%` 调用，您只需传递实体对象和要加载的关系名称即可。此代码的示例如清单 3-14 所示。

**清单 3-14.** *LoadProperty 方法示例*

```
r]nmqanu9bnki_ejajpepeao*?qopkiano
sdana_*?qopkianE@99=HBGE
oaha_p_7
++Bkn_ai]pane]hev]pekjkb_qopkian]hbgeajpepu
?qopkiano]hbge9mqanu*=oAjqian]^ha8?qopkiano:$%*BenopKn@ab]qhp$%7
++Hk]`nah]pàknàno
ajpepeao*Hk]`Lnklanpu$]hbge(Knàno%7
++Bkna]_dknàn
bkna]_d$Knànokej]hbge*Knàno%
w
o^Naoqhp*=llaj`$Opnejc*Bkni]p$KnànE@9w,y(Knàn@]pa9w-yXnXj(
k*KnànE@(k*Knàn@]pa%%7
++Hk]`Knàn@ap]ehobkna]_dknàn
ajpepeao*Hk]`Lnklanpu$k(Knàn[@ap]eho%7
bkna]_d$Knàn[@ap]ehokèjk*Knàn[@ap]eho%
w
o^Naoqhp*=llaj`$Opnejc*Bkni]p$Lnk`q_pE@9w,y(Mq]jpepu9w-y(
QjepLne_a9w.yXnXj(k`*Lnk`q_pE@(k`*Mq]jpepu(k`*QjepLne_a%%7
y
y
```

就个人而言，我们喜欢 `Hk]`Lnklanpu$%` 的行为，因为它让程序员意识到代码将涉及一次额外的往返。我们也能理解隐式延迟加载阵营的观点，因为进行这些调用需要额外的代码。虽然默认情况下不提供隐式方法，但可以编写客户端代码来实现此功能。

#### 异步操作

如果需要在单个持久化请求中执行多个 HTTP 操作或加载大量数据，我们可能需要异步执行这些操作，以避免阻塞当前线程。ADO.NET 数据服务客户端 .NET 程序集通过 `Begin/End` 方法对（`>acejAta_qpa$%/AjÀta_qpa$%`、`>acejAta_qpa>]p_d$%/AjÀta_qpa>]p_d$%`、`>acejO]ra?d]jcao$%/AjÒ]ra?d]jcao$%`、`>acejHk]`Lnklanpu$%/Aj`Hk]`Lnklanpu$%`）支持此类操作，这些方法对使用 `E=ouj_Naoqhp` 接口实现。清单 3-15 展示了实现 `>acejAta_qpa$%` 方法的示例。在此示例中，请注意将 LINQ 匿名类型隐式转换为 `@]p]Oanre_aMqanu` 对象。原因是我们必须显式地在 `@]p]Oanre_aMqanu` 上使用 `>acejAta_qpa` 方法，如果不进行此转换则无法实现。

**清单 3-15.** *Begin/End Execute 异步方法示例*

```
lner]parkeÒkiaIapdk`$%
w
r]nmnu9bnki_ejajpepeao*?qopkiano
knàn^u_*?kil]juJ]ia
oaha_p_7
@]p]Oanre_aMqanu8?qopkiano:_qopkianMqanu9$
$@]p]Oanre_aMqanu8?qopkiano:%mnu7
++Op]nppdaata_qpekj
_qopkianMqanu*>acejAta_qpa$jas=ouj_?]hh^]_g$KjHk]`?kilhapa%(
_qopkianMqanu%7
y
lner]parkèKjHk]`?kilhapa$E=ouj_Naoqhpnaoqhp%
w
@]p]Oanre_aMqanu8?qopkiano:_qopkianMqanu9
$@]p]Oanre_aMqanu8?qopkiano:%naoqhp*=ouj_Op]pa7
Heop8?qopkiano:_qopkiano9_qopkianMqanu*AjÀta_qpa$naoqhp%*PkHeop$%7
++Ql`]paQEPdna]`
pdeo*Ejrkga
$$IapdkÈjrkgan%àhac]pa
w
***ql`]papda_kjpnkho
y%7
y
```

**注意：** 在 Silverlight 和 AJAX 中，所有与服务器的交互默认都是异步的，因此在这些客户端中必须始终使用异步模式。这将在分别讨论 AJAX 和 Silverlight 的第 5 章和第 7 章中展示。

#### 先试后买

为了减少与服务器的往返次数并帮助编写预防错误的代码，`@]p]Oanre_a?kjpatp` 中提供了两个有用的方法，用于检查实体是否已存在于客户端：

- `PnuCapAjpepu$Qneeàjpepukqp(kqpAjpepuOap%`
- `PnuCapQne$k^fa_pAjpepuOap(Qneeàjpepukqp%`

`PnuCapAjpepu` 和 `PnuCapQne` 方法类似，它们都会返回一个实体集对象的引用或指向该实体集对象的 URL。清单 3-16 展示了 `PnuCapAjpepu` 方法的示例，该方法检查 `=HBGE` 客户是否已加载到客户端的上下文中。这些方法有助于编写预防性代码的原因是，如果您尝试向上下文中不存在的实体添加链接，客户端会抛出异常，因此先进行检查很有帮助。

**清单 3-16.** *TryGetEntity 示例*

```
++PnuCapQnep]gaopda]^okhqpaQNEbkn]naokqn_a
Qne_qopQne9jasQne$+?qopkiano$#=HBGE#%(QneGej`*Nah]peraKn=^okhqpa%7
eb$ajpepeao*PnuCapAjpepu8?qopkiano:$_qopQne(kqp_qopkian%%
w
?kjokha*SnepaHeja$?qopkianateopo%7
y
ahoa
w
?kjokha*SnepaHeja$?qopkian`kaoj#pateopo%7
y
```

#### 更多数据服务特性

表 3-6 中列出的特性表明 ADO.NET 数据服务不仅仅是另一个数据访问层。它具有内置特性，支持软件开发中面临的一些最常见问题，例如批处理和并发。它还具有可以简化媒体数据处理方式的特性。该表显示了特性及其适用的查询字符串操作。这些查询字符串运算符的工作方式类似于第 2 章中所示的标准查询字符串运算符 `knàn^u`、`atl]j`` 等。

**表 3-6.** *更多数据服务特性*

| **特性** | **操作** |
|-------------|---------------|



