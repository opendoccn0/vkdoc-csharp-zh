# 说明
如前所述，通用术语“LINQ”将多种底层实现归为一组，例如 LINQ to Objects、LINQ to SQL、LINQ to Entities、LINQ to Datasets 和 LINQ to XML。当您阅读到术语 LINQ 时，理解所指的是哪种 LINQ 实现非常重要，因为不同风格的 LINQ 具有细微不同的特性。

#### 定义 LINQ

本章开头描述了基于集合的逻辑这一关键概念，即使用查询（例如用 SQL 编写的查询）来操作一组数据。LINQ 是 `.NET 3.5` 的一个新特性，它将基于集合的逻辑概念引入了 .NET 世界。

LINQ 的核心是一个在 `Ouopai*Hejm` 命名空间下定义的框架，当它与 C# 3.0 的新语言结构相结合时，提供了编写 LINQ 查询的能力，无论是针对本地持有的对象还是远程数据源。

对于编写 LINQ 查询至关重要的 C# 3.0 关键特性是扩展方法和 Lambda 表达式。`扩展方法` 使您能够扩展现有类型的方法。例如，您可以为 `Opnejc` 类创建一个名为 `PkOpnejc=nn]u$%` 的扩展方法，该方法在被调用时会将字符串变量转换为字符串数组。`Lambda 表达式` 使您能够在方法签名内编写一个在运行时计算的表达式。Lambda 表达式是编写委托的一种简写方式。

LINQ 提供了包含通常称为 `查询运算符` 的扩展方法的类。LINQ 查询运算符的示例有 `Oaha_p`、`Sdana` 和 `Cnkql>u`。对于 SQL 开发者来说，这些方法中的许多会感觉很熟悉，因为 LINQ 中的大部分基于集合的逻辑遵循与 SQL 相同的语义。查询运算符接受 Lambda 表达式，作为评估查询运算符输入以返回输出的一种方式。

#### LINQ to 本地数据

LINQ 定义了一个名为 `Ajqian]^ha` 的类，其中包含用于对内存中的本地对象编写 LINQ 查询的查询运算符。这些查询运算符是 `EAjqian]^ha8P:` 接口的扩展方法，该接口是一个现有的 .NET 接口，所有泛型集合（如 `Heop8P:`）都继承自它。以这种方式使用扩展方法意味着任何继承自 `EAjqian]^ha8P:` 的类型都可以使用 LINQ 进行查询。实现 `EAjqian]^ha8P:` 的对象是加载到内存中的对象集合或 XML 文档。这两种 LINQ 风格通常分别被称为 LINQ to Objects 和 LINQ to XML。

在 `Ajqian]^ha` 类中定义的查询运算符通常接受一个输入集合并返回一个输出集合。输出集合的内容取决于 Lambda 表达式的条件。一个简单的 LINQ 查询如清单 1-4 所示。

**清单 1-4.** *使用扩展方法和 Lambda 表达式的 LINQ 查询示例*

```
qoejcOuopai7
qoejcOuopai*Hejm7
j]iaol]_a=lnaoo*@]p]*Sa^*O]ilhao*J]iaCajan]pkn
w
_h]ooLnkcn]i
w
op]pe_rkeÌ]ej$opnejcWY]nco%
w
opnejcWYj]iao9jasopnejcWYwOeikj(Fkdj(=jcd]n]`(Peiy7
opnejcWYhkjcj]iao9CapHkjcJ]iao$j]iao%7
bkna]_d$opnejcj]iaejhkjcj]iao%
w
?kjokha*SnepaHeja$j]ia%7
y
y
op]pe_opnejcWYCapHkjcJ]iao$opnejcWYj]iao%
w
r]nhkjcj]iao9j]iao*Sdana$j9:j*Hajcpd:0%7
napqnjhkjcj]iao*Pk=nn]u$%7
y
y
y
```

执行此代码将返回两个名字：Simon 和 Angharad。`Sdana$%` 方法是在 `Ajqian]^ha` 中定义的查询运算符。它执行的 Lambda 表达式返回一个长度超过四个字符的字符串对象的输出集合。`j` 变量的类型是 `opnejc`，因为数组 `j]iao` 是一个字符串数组。`Sdana$%` 查询运算符能够直接从 `j]iao` 字符串数组执行，因为该字符串数组继承自 `EAjqian]^ha8P:`。

请注意，对象 `hkjcj]iao` 被声明为类型 `r]n`。C# 3.0 中的 `r]n` 关键字是一种隐式类型。这意味着它是强类型的，采用 `Sdana$%` 方法的返回类型，即类型为 `EAjqian]^ha8opnejc:` 的输出集合。最后，调用查询运算符 `Pk=nn]u$%` 将输出序列转换为类型 `opnejcWY`。这是前面代码中的一个重要步骤，因为只有在这里查询才实际执行；这个过程被称为 `延迟执行`，这可能会误导那些认为查询结果是在返回原始输出序列的代码行上设置的开发者。

#### LINQ to 远程数据

LINQ 定义了一个名为 `Mqanu]^ha` 的类，其中包含用于对远程数据编写 LINQ 查询的查询运算符。这些查询运算符是 `EMqanu]^ha8P:` 接口的扩展方法，该接口是由表示远程数据源的集合继承的接口。`Mqanu]^ha` 类下的查询运算符在很大程度上镜像了 `Ajqian]^ha` 类中的运算符，这意味着对于开发者来说，无论查询的是本地对象还是远程数据，编写 LINQ 查询的语法都是相同的。

表示底层数据源的 `EMqanu]^ha8P:` 对象是由 LINQ 实现提供的对象。.NET Framework 内置的两种 LINQ 实现是 LINQ to SQL 和 LINQ to Entities。LINQ to SQL 将 LINQ 查询转换为用于 SQL Server 的 Transact SQL (T-SQL)。LINQ to Entities 将 LINQ 查询转换为用于 ADO.NET Entity Framework 的 Entity SQL (E-SQL)。E-SQL 是 ADO.NET Entity Framework 用于查询由 ORM 定义的概念模型的一种特殊形式的 SQL。

**注意** 可以通过继承 `EMqanu]^ha8P:` 来编写自己的 LINQ 提供程序。或者，如前所述，互联网上免费提供了许多 LINQ 提供程序，例如 LINQ to LDAP，用于将 LINQ 查询转换为 LDAP 查询。

LINQ 实现提供了包含实现细节的 `EMqanu]^ha8P:` 类，用于为特定数据源解释查询。例如，LINQ to SQL 提供了诸如 `P]^ha8P:` 之类的类来表示 SQL Server 中的数据表，并提供了针对 SQL Server 数据表执行的具体方法。

使用 LINQ 查询远程数据源与查询内存中的对象非常相似，但多了一项额外任务：您必须开发特殊的实体类来表示存储在底层数据库中的实体。这些实体将 C# 类型映射到底层数据结构。在 LINQ to SQL 中，这是通过将属性附加到实体中的类型，并指定底层表中的列和键约束来实现的。LINQ to SQL 使用这些元数据来理解如何将 LINQ 查询转换为 T-SQL。

为数据源生成实体类型的额外工作可以通过提供基于数据源本身结构自动生成这些类的工具来减轻。在 Visual Studio 中，您可以从 SQL Server 数据库生成 LINQ to SQL 类，并使用可视化设计器来操作创建的类。类似地，ADO.NET Entity Framework 提供了一个设计器，用于创建实体的概念模型，这些实体继承自 `EMqanu]^ha8P:`。

通过使用 LINQ to SQL 或 LINQ to Entities 生成的 `EMqanu]^ha8P:` 类被包装在一个上下文类中（对于 LINQ to SQL 命名为 `@]p]?kjpatp`，对于 LINQ to Entities 命名为 `K^fa_p?kjpatp`）。正是这个类被连接到 ADO.NET Data Services 的 `@]p]Oanre_a8P:` 服务实现中，其中 `P` 是您的强类型上下文对象。ADO.NET Data Services 的 WCF 服务实现将传入的 URI 和 HTTP 动词转换为针对您在 `Lnk_aooNamqaopBknIaoo]ca` 方法内选择的 `EMqanu]^ha` 数据源的 LINQ 查询。



### 随后，底层 LINQ 实现会对该 LINQ 查询进行解释，以执行数据源原生的查询。

#### LINQ to SQL 与 LINQ to Entities 对比

此时你可能会疑惑，为什么 .NET Framework 中有两种适用于数据库的 LINQ 实现？两者都能与 `ADO.NET Data Services` 配合使用，但你应该选择哪一个呢？

`LINQ to SQL` 与 `LINQ to Entities` 的关键区别在于：`LINQ to Entities` 为数据库提供了概念模型，而 `LINQ to SQL` 则更紧密地贴合数据库的关系数据模型。`LINQ to Entities` 从数据库结构本身提供的额外抽象层，使你能够为关系数据库设计面向对象的表示（概念模型）。使用 `LINQ to Entities` 编写的查询会通过 `E-SQL` 针对此概念模型执行。实体框架通过 ORM 处理实体概念模型与数据库中关系模型之间的映射，从而解决了理想的数据建模方式与代码中对象模型表示方式之间可能存在的阻抗不匹配问题。

`LINQ to SQL` 的映射能力有限，且与 `LINQ to Entities` 不同，它仅适用于 SQL Server。

然而，如果你的数据库设计与对象模型之间没有严重的阻抗不匹配，并且你使用的是 SQL Server，那么 `LINQ to SQL` 是一种更简单、因此开发速度更快的选择。

### 总结

本章涵盖了 .NET 领域的诸多内容，因为 `ADO.NET Data Services` 涉及众多概念和技术。显然，这里有很多内容需要吸收和思考：REST 对面向服务世界的影响，以及 WCF 和 LINQ 对 `ADO.NET Data Services` 架构乃至更广泛企业级应用的贡献。

`ADO.NET Data Services` 是一个整体价值大于部分之和的绝佳范例；REST 的概念与 `ADO.NET Data Services` 的实现堪称极致优雅。当你编写第一个 REST 服务并理解它对你世界的真正意义时，你可能会问自己：“接下来我该做什么？” 它确实感觉非常简单，但无论使用何种技术，糟糕的设计总是可能发生。

使用 `ADO.NET Data Services` 开发服务，使你能够专注于服务设计的重要方面，而这些方面在过去可能因其他繁重工作而被忽视。专注于关系数据库设计，以确保数据存储的最佳结构。专注于对象模型设计，以确保最自然的编程模型。专注于服务设计，通过选择最佳数据格式和 URI 结构，方便客户端消费。最后，学会判断何时该应用 REST 服务架构，何时不该应用。

## 第 2 章：寻址 RESTful ADO.NET Data Services

如果你是一名开发者，你可能希望尽快了解 `ADO.NET Data Services` 的所有内容，以便在公司中实施它。然而，与大多数软件开发一样，你应该遵循某些原则。从架构上看，`ADO.NET Data Services` 是一个奇特的存在，因为它是一项真正促使你将资源视为资产并思考如何利用它们的技术。事实上，暴露这些资源的方式相当简单。要理解 `ADO.NET Data Services`，你需要忘记传统上如何将服务暴露为 RPC 调用的方式。幸运的是，存在一些指导原则来帮助你设计服务。

本章开头部分通过探讨 REST 与传统 Web 服务编程之间的差异，以及在开发服务时应遵循的 RESTful 设计原则，为后续内容奠定基础。

接着，本章将解释如何使用微软的“最新最强大”技术配置你的环境。然后通过一个入门练习，向你展示如何创建第一个数据服务。通过分析这个数据服务，你将了解查询字符串的特性——它是 `ADO.NET Data Services` 的核心，以及它如何通过 URL 提供 RESTful 的可寻址能力。在尝试编写自己的数据服务接口之前，必须彻底理解这个查询字符串及其表达式语言。

本章将讨论的主题如下：

- **简要发展历程**：在此讨论中，你将了解服务如何演变成今天的样子，以及 RESTful 服务在现代服务中的定位。
- **入门准备**：设置你的环境，以便能够跟随本书后续内容进行实践。
- **创建第一个数据服务**：本练习提供逐步指南，创建将在本章及本书中使用的 Northwind 服务。
- **数据寻址**：了解 `ADO.NET Data Services` 如何以资源集、资源和链接的形式描述数据，以促进数据的统一可寻址接口。
- **数据表示**：服务暴露的数据格式可以在不更改任何服务器端代码的情况下更改。
- **构建数据服务查询**：学习如何使用所有标准查询操作（`$filter`、`$orderby`、`$top`、`$skip` 和 `$select`）构建 URL 查询。

### Web 服务简史

回顾过去 15 年 Web 服务的发展历程，它们实际上是分层构建的，每一层解决不同的问题，并且比前一层更先进。这一切始于企业意识到 Web 本质上是一个网络，它们可以利用它在内部办公室和贸易伙伴之间自由交换数据。许多企业选择 HTTP 协议作为在 Web 上传输数据的机制。部分原因是该协议能够穿透企业防火墙，并且基于 SGML，因此本质上与平台/语言无关。然而，将 HTTP 用作远程编程模型也带来了自身的问题，因为该协议本质上非常简单，不包含远程调用对象所需的所有属性。大型软件公司认识到这一局限性，开始着手开发简单对象访问协议（SOAP），该协议将扩展 HTTP 的能力，允许通过 HTTP 远程调用对象。这是添加在 HTTP 之上的第一层。在随后的几年里，围绕事务处理、可寻址性、大型负载等问题又出现了其他挑战，需要引入另一套标准（WS*）。这再次增加了一层，如图 2-1 所示。

**图 2-1.** 历年来的 HTTP 协议层

打个比方来描述当前 Web 服务的状态，如今许多企业的服务架构就像罗马城一样，建立在如此多代不同的架构之上，以至于道路工程师有时需要等待数年才能挖掘城市的某些部分，以便考古学家研究这样做的后果。事实上，要创建

![Image 7](img/index-34_1.jpg)



#### 一个简单的现代 Web 服务

一个简单的现代 Web 服务（例如 `WCF`）需要理解各种协议和架构风格。这导致一些软件开发人员忽视新标准，固守他们已知的内容。如果你看一下图 2-2 中所示的 Web Services 3.0 .NET 编程模型，这一点就更加突出：即使排除了 `ADO.NET Data Services` 程序集，该图也极其复杂。

**图 2-2.** *Web Services 3.0 标准*

最后，传统 Web 服务的最大问题是它们与 Web 的交互不佳，主要原因有两个：HTTP 动词的使用和请求的范围信息。

#### HTTP 动词的使用

如果不查看消息正文，就无法确定传统 Web 服务调用的实际操作。这是因为 Web 服务 SOAP 请求使用 HTTP `POST` 动词将请求传输到端点。在这些请求中，实际的方法名称存储在一个名为 `SOAPMethodName` 的特殊 HTTP 标头中，如清单 2-1 所示。SOAP 解析器获取 `SOAPMethodName` 和调用的参数，并针对服务执行这些操作。在此示例中，正在对数据源执行 `GET` 类型的请求，如方法名称中包含的 `cap` 所示，但该请求可能很容易是其他内容，例如 `Napneara>]h]j_a`、`CapBkk>]h]j_a`、`K^p]ej>]h]j_a` 等。外界要了解正在对底层数据源执行的操作类型，唯一的方法是拥有一个用于命名 SOAP 方法的标准约定。这里的问题是开发人员完全控制此名称，并且许多人不遵循相同的约定。

另一个潜在问题是，开发人员可以在操作执行过程中随意编程，而 SOAP 解析器会自由地允许这样做。例如，即使方法名称与数据检索有关，也可以执行 `@AHAPA` 操作。

这些点会导致服务消费者感到困惑。

**清单 2-1.** *SOAP 请求标头*

```
LKOP+k^fa_pQNEDPPL+-*-
Dkop6sss*bkk*_ki
OK=LIapdk`J]ia6qnj6àrahkl)_ki6E>]jgcap>]h]j_a
?kjpajp)Pula6patp+tih
?kjpajp)Hajcpd6/,,
```

#### 范围信息

传统 Web 服务与 Web 交互不佳的第二个原因是，向传统 Web 服务发出的请求的范围不明确。这是因为 SOAP 方法是使用作用于资源的动词构建的。表 2-1 显示了一些典型 Web 服务方法的示例。

**表 2-1.** *典型的 Web 服务方法*

| 方法 | 操作 |
|--------|--------|
| `capQoan$%` | 获取单个用户 |
| `]``Qoan$%` | 添加单个用户 |
| `àhapaQoan$%` | 删除用户 |
| `o]raQoan$%` | 保存用户 |
| `heopQoano$%` | 列出用户 |
| `capBhecdp@ap]eho$%` | 获取航班详情 |
| `^kkgBhecdp$%` | 预订航班 |

当你往下看列表时，越来越难以确定正在执行的请求的范围。例如，在前三个示例中，你可以安全地假设请求应用程序正在对单个用户的数据进行操作。但是，如果用户对象具有以下形状呢：

```
QoanK^fa_p
Lanokj]h@ap]eho
=``naooao
Dkia
>ehhejc
```

这就是范围信息难以确定的地方，因为应用程序可能只被允许更新用户对象的地址详细信息部分。如果方法名称被命名为 `O]raQoan$%`，你可以猜测这是用于保存用户详细信息，但方法中没有明确定义哪些详细信息。可以通过针对用户对象的每个部分为每个操作设置单独的方法来克服这种遗漏。然而，这既不实用也不高效。

这些问题使得防火墙和安全管理员难以确定哪些请求应该被允许进入网络：本质上，所有请求都是范围不明确的 `POST`。通常发生的情况是，网络管理员只是允许所有 HTTP 流量进入，这否定了最初允许 HTTP 流量通过公司防火墙的原因。

### 什么使服务具有 RESTful 特性？

如第一章所述，我们尽量避免争论 REST 服务是否优于传统 Web 服务；相反，我们更倾向于相信 Web 服务可以与 RESTful 服务共存。回顾 Web 服务的历史，我们可以看到这些服务是分层构建的，这是有原因的：它们主要解决应用程序服务空间中的问题。另一方面，RESTful 服务则完全不同，因为它们向客户端公开以数据为中心的服务。在某些情况下，应该使用传统的 Web 服务，而在其他情况下，应该使用 RESTful 服务。`ADO.NET Data Services` 的主要好处是它构建在 `WCF` 框架之上，该框架允许扩展性，以便你可以插入可能需要的传统 Web 服务的功能。要学习如何开发 RESTful 服务，第一步是理解什么使服务具有 RESTful 特性。术语“表述性状态转移（REST）”最早由 Roy Thomas Fielding 在其论文中提出。¹ 在他的工作中，Fielding 回顾了当今的现代 Web 架构，以推动一种不同的架构风格，使开发人员能够与 Web 协同工作，而不是与之对抗。

对 Fielding 工作的最佳实践描述来自 Sam Ruby 和 Leonard Richardson。² 这些作者承认 REST 只是一种设计方法，应作为基于 HTTP 的服务开发的通用指南来应用。为了描述这种架构方法，他们正式定义了术语**面向资源的架构**。面向资源的架构描述了创建 RESTful 服务背后的原则或规则。这些原则在表 2-2 中概述，并在接下来进行更详细的讨论。

¹ Roy Thomas Fielding，“架构风格与基于网络的软件架构设计”（博士论文，加州大学尔湾分校，2000 年），第 5 章。

² Sam Ruby 和 Leonard Richardson，*RESTful Web 服务*（塞瓦斯托波尔，加利福尼亚州：O’Reilly，2007 年）

**表 2-2.** *REST 的原则*

| 原则 | 概述 |
|-------|----------|
| HTTP 方法 | 方法信息保存在 HTTP 标头中，而不是请求正文中。 |
| 基于资源 | 资源被表示为客户端消费的“服务”。 |
| 可寻址性 | 范围信息保存在 URL 中。 |
| 关系 | 数据之间的相互关系在 `ADO.NET Data Services` 中通过根据 CSDL 的资源链接来表示。 |
| 无状态性 | 资源之间不交换有状态消息。 |

#### HTTP 方法

在 `ADO.NET Data Services` 中，描述正在执行的操作的方法信息遵循 HTTP 标准，并保存在 HTTP 标头中。这些操作，例如 `HTTP GET`、`DELETE`、`PUT` 和 `POST`，直接对应于针对资源执行的 CRUD 操作。

#### 资源

任何东西都可以是资源：用户、地址、产品、产品类别等。这些资源在 `ADO.NET Data Services` 中根据实体数据模型（EDM）中指定的概念架构定义语言（CSDL）表示为实体。

#### 可寻址性

资源的可寻址性在 URL 中指定，能够使用数据服务操作（例如 `behpan`、`pkl`、`ogel` 和 `knàn^u`）来导航和过滤不同的资源。

#### 关系



### 处理 RESTful ADO.NET 数据服务

## 第 2 章

这指的是数据之间的关联方式，由针对每个实体返回的一组 URL 集合来指定。这些 URL 充当链接，描述了如何导航到相关实体。例如，一个客户可能包含一个关系链接元素，如 `8hejg dnab9?qopkiano$#=HBGE#%+Knàno:`，服务的消费者可以将此元素放入 URL 中，以导航到该客户的订单。

#### 无状态性

数据服务中的每个 HTTP 请求都是无状态的，这有助于提升解决方案的可扩展性。这会产生一些开销，因为每个请求都必须发送可重复的数据。通过在客户端使用数据上下文缓存请求来避免重复请求，并减小发送到服务器的数据负载，可以应对此问题。

### 入门：设置环境

创建第一个数据服务的第一步是确保你的机器具备所有必需的先决条件。在本书中，你将进行两种类型的开发练习：本地开发和企业级开发。本地开发不涉及任何企业级服务器产品（如 BizTalk），因此操作系统可以是 Vista 或 XP。我们建议你为企业级开发安装服务器级操作系统，例如 Windows 2003，这将在后续章节中介绍。因此，现在为本地开发安装 Windows 2003 比以后安装更合理。

本地开发环境应包含以下软件和硬件组件：

- **硬件**：
  - 处理器
  - 至少 2 GB 内存
  - 硬盘空间

- **软件**：
  - Microsoft Windows 2003 / Microsoft Windows Vista / Microsoft Windows R2（企业版）
  - Internet 信息服务 (IIS)
  - Visual Studio 2008
  - Visual Studio 2010
  - 带有 Advanced Services SP1 的 SQL Server Express Edition
  - Microsoft .NET Framework 3.5 SP1
  - Internet Explorer 7 或更高版本
  - Silverlight 3 SDK（第 11 章需要）
  - Expression Blend（可选）

#### Visual Studio 2008 组件

ADO.NET 数据服务是位于 Visual Studio 2008 Service Pack 1 中的 ADO.NET 3.5 Service Pack 1 的一部分。由于其中引入了大量的软件更新和新概念，此服务包更像是一个 Visual Studio 的主要版本。以下 MSDN 网页详细介绍了该服务包：`http://msdn.microsoft.com/en-us/library/bb264326.aspx`。安装服务包后，它会注册许多 ADO.NET 3.5 程序集和新的 Visual Studio 模板（显示为新项目图标和项目项图标）。可以将 ADO.NET 数据服务 Visual Studio 项目项添加到新的或现有的 ASP.NET 3.5 网站项目中。

### 开发方法

ADO.NET 数据服务与 WCF 服务具有内在的协同作用，因为 WCF 服务包含存储在 `web.config` 文件中的绑定配置，并且实际服务在宿主中运行，对于 ADO.NET 数据服务而言，该宿主是 Internet 信息服务 (IIS)。如第 1 章所述，ADO.NET 数据服务服务器操作由两部分组成。第一部分是静态的 ADO.NET 数据服务层，它实现 URL 转换、数据表示的线路格式，以及使用拦截器和服务操作的可扩展性点。第二部分是实际的数据源，它被呈现给数据服务。为了促进一个可用于公开不同类型源的透明层，数据源和数据服务之间的所有通信都由实现两个接口的提供程序完成：`IQueryable<T>` 或 `IUpdatable<T>`。

在开发数据服务时，首先必须决定如何向外界公开你的数据源。此选择取决于数据源的类型以及你希望对数据源执行的操作。目前有四种方法可以将数据源公开给数据服务：

1.  Entity Framework
2.  LINQ to SQL
3.  使用 CLR 类公开自定义数据源
4.  创建自定义 `IQueryable<T>` 提供程序以公开自定义数据源

#### Entity Framework

第一个选项是使用 Entity Framework。Entity Framework 是 EDM 的一流实现。使用时，URL 会被转换为 Entity Framework 对象服务调用，然后与底层数据源进行交互。此方法特定于 Entity Framework，适用于底层数据模型是关系数据源的情况。ADO.NET 数据服务通过提供将 EDM 映射到 CLR 对象的自定义属性来实现此交互。当执行 URL 查询时，它会被转换为 LINQ 查询，该查询根据请求返回一个投影的对象列表。此主题将在第 4 章的“语言集成查询支持”部分进一步讨论。Entity Framework 通常是公开 CRUD（创建、读取、更新、删除）数据服务的最简单选择，因为它内置了对 `IQueryable<T>` 和 `IUpdatable<T>` 接口的支持。此外，它还拥有一套广泛的工具，可用于更改实体映射到底层数据源的方式。本章将演示如何使用 Entity Framework 提供程序公开数据源的示例。

#### LINQ to SQL

当底层数据源是 SQL Server 并且你不想进行 Entity Framework 的额外配置时（即，你只想公开你的数据库模型），可以使用 LINQ to SQL 选项。另一个原因可能是你的公司有政策规定不使用 Entity Framework，因为它与 LINQ to SQL 相比还比较新。在公开 SQL Server 数据源时，LINQ to SQL 的工具支持与 Entity Framework 类似，并且可以快速公开数据源。关键区别在于 LINQ to SQL 没有可用于更改实体映射到 SQL Server 表方式的概念层。使用此提供程序的主要问题是 LINQ to SQL 设计器只会生成 `IQueryable<T>` 接口。要启用更新、插入和删除操作，你必须手动实现 `IUpdatable<T>` 接口。在第 4 章中，我们将演示如何使用 LINQ to SQL 提供程序公开 SQL Server 数据源，并附带 `IUpdatable<T>` 接口的代码示例。

### 使用 CLR 类公开自定义数据源

当数据源不是关系数据库（例如，XML 文档、Excel 电子表格或其他自定义数据源）时，我们需要手动查询这些数据源并返回一个支持 `IQueryable<T>` 接口的对象集合。为此，我们必须手动构建构成所公开实体的 CLR 类。我们将在本章的最后一节“使用 CLR 类公开自定义数据源”中提供一个关于如何公开此类数据源的演练。这种公开数据源的方法存在局限性，因为无法捕获数据源上正在被查询的具体内容，因此通常的做法是，你需要通过静态方法将完整的实体列表加载到内存中。因此，此选项仅应用于模拟数据源或用于小型轻量级的数据服务。

#### 实现 `IQueryable<T>` 自定义提供程序以公开自定义数据源

不幸的是，最后一种公开数据源的方法也是最复杂的。正如上一种方法所指出的，我们无法知道正在查询哪些数据，因为我们无法访问发送到数据源的查询表达式树。因此，我们必须首先将完整的实体集合加载到我们的自定义数据存储中。解决此问题的方法是构建一个 `IQueryable<T>` 提供程序，该提供程序可用于拦截查询并将其转换为底层数据源能够理解的查询语句。这就是 Entity Framework 和 LINQ to SQL 提供程序的工作方式。在底层，它们都实现了 `IQueryable<T>`。



