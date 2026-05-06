# EMqanu]^ha8P: 提供程序

这些提供程序接收数据服务提供的查询表达式树，并将其映射为 SQL Server 查询或存储过程调用。从查询表达式树构建查询语句的逻辑涉及实现多个接口层，绝非易事（可能需要数月开发时间）。这是您最后才应考虑的选项，可在以下情况下使用：

- 底层数据源实现了非 SQL 查询语言。
- 数据源没有对应的 Entity Framework 提供程序。
- 需要为大型数据集实现静态内存数据源选项。

一个实际案例是：实现一个 `EMqanu]^ha8P:` 提供程序，将数据服务的 RESTful 查询映射为轻量级目录访问协议（LDAP）查询。

LDAP 用于查询 Active Directory 中的域内用户和计算机。这些实体（用户和计算机）类似于数据库中的客户和订单等资源，因此，提供一个可从浏览器使用的标准 RESTful 接口，对系统管理员而言将是一个实用工具。

---

## 第 2 章：处理 RESTful ADO.NET 数据服务

图 2-3 展示了 ADO.NET 数据服务架构的概览。

**静态数据服务**

GET  
PUT  
POST  
DELETE

**ADO.NET 数据服务**

URL 与谓词  
负载格式  
拦截器  
服务操作  
转换  
数据访问组件

`IQueryable<T>`  
`IUpdatable<T>`

**待呈现的数据**

**数据源提供程序**

- ADO.NET Entity Framework
- 自定义 CLR 模型
- LINQ to SQL

**数据源**

- SQL Server
- Oracle 数据库

**图 2-3.** *ADO.NET 数据服务概览*

以下是逐步指导您使用 Northwind 数据库创建第一个数据服务的练习，该数据库通过 ADO.NET Entity Framework 提供程序公开。这些步骤适用于任何版本的 Visual Studio，包括 Visual Studio Standard、Professional 和 Team Edition。数据服务所使用的 Northwind 数据库可以位于 SQL Server Developer、Standard 或 Enterprise Edition，或带有高级服务的 SQL Server Express Edition (SP1) 上。

我们在这些练习中创建的 Northwind 数据服务将在本书中被各种客户端使用。为了促进复用，我们特意没有在数据服务项目中包含任何用户界面（UI）组件。在创建自己的数据服务时，最佳实践是遵循此方法，将 UI 和数据服务分离到各自的项目中。这使得数据服务能够轻松地被多种 UI 接口使用，例如 .NET 客户端、Silverlight 和 ASP.NET AJAX 客户端。

---

### 练习 2-1：创建 ASP.NET 数据服务项目

本练习概述了如何创建一个 C# ASP.NET 网站项目，您将使用该项目来托管您的 Northwind 数据服务。创建服务时，您需要公开服务所操作的底层数据源。

为简化本练习，您将使用大多数 Microsoft 示例中都包含的 Northwind 数据库。该数据库具有简单的关系结构，包含 `Lnk`q_po`、`?qopkiano`、`Knàno`、`Knàn@ap]eho` 和 `Oqllheano` 等表，如图 2-4 所示。请参考此模型以了解服务响应的结构。您将使用 Entity Framework，它将提供一个自动生成的 LINQ to Entities 层。完成的 Northwind 数据服务可从 Apress 网站 (`dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà`) 下载；您可以在 `JknpdsejÒanre_a` 文件夹中找到它。

**图 2-4.** *Northwind 数据库结构*

1. 从 `dppl6++sss*ie_nkokbp*_ki+`ksjhk]Ò+àp]eho*]olt;b]iehuè9,22-2.-.),/12)02=,)4@=.)AA>?1/=24,/0"èolh]uh]jc9en` 下载 Northwind 和 pubs 示例数据库，然后双击 `OMH.,,,O]ilha@^*ioe` 文件安装示例数据库。在安装程序中接受所有默认选项，然后单击 **完成**。

2. 将 Northwind 数据库附加到 SQL Server Express Edition 实例：首先打开 SQL Server 2005 Management Studio Express：选择 **文件** > **所有程序** > **Microsoft SQL Server 2005** > **SQL Server Management Studio Express**，然后单击 **连接** 按钮以建立与 `Xomhatlnaoo` SQL Server 实例的连接。在窗口左侧窗格中，您将看到一个资源管理器树；右键单击 **数据库** 节点并选择 **附加**。将出现 **附加数据库** 对话框；单击 **添加**，浏览到 `_6XOMHOanran.,,,O]ilha@]p]^]oaoXJknpdsej`，然后单击 **确定**。

3. 在 Visual Studio 2008 中，通过选择 **文件** > **新建** > **项目** 来创建一个新的 C# ASP.NET 网站项目。选择 **ASP.NET 网站** Visual Studio 项目模板，并输入 `NorthwindService` 作为项目名称。

4. 从解决方案资源管理器中删除 `àb]qhp*]olt` 页面：右键单击 `àb]qhp*]olt` 并选择 **从项目中排除**。

5. 通过选择 **工具** > **连接到数据库** 向 Visual Studio 添加数据库连接。在 **添加连接** 对话框中，输入您的本地 SQL Server 详细信息，并从 **数据库名称** 下拉列表中选择 **Northwind** 数据库。单击 **确定**。

6. 从解决方案资源管理器中，右键单击 ASP.NET 项目名称并选择 **添加新项**，将实体数据模型项目项添加到项目中。在 Visual Studio 模板对话框中，选择 **数据** 项目类别。突出显示 **ADO.NET 实体数据模型** 项目项模板，并将该项命名为 `JknpdsejÌkàh*àt`。

7. 将出现 **实体数据模型向导** 对话框。从此对话框中选择 **从数据库生成** 选项，如图 2-5 所示，然后单击 **下一步**。

**图 2-5.** *从数据库生成选项*

8. 向导中的下一个对话框指定与数据库的连接以及将放置在 `sa^*_kjbec` 文件中的数据服务实体连接字符串的名称。在此对话框中，从 **数据连接** 下拉列表中选择 **Northwind** 数据库连接，并在文本框中输入 `NorthwindEntities`。单击 **下一步**。

9. 最后一个对话框指定需要生成数据库的哪些部分。选择所有表，如图 2-6 所示。输入 `NorthwindModel` 作为需要生成的模型命名空间的名称。单击 **完成**。

**图 2-6.** *要生成的 Northwind 数据库表*

> **注意：** 如果您检查已生成的实体数据模型，您会注意到没有为 `?kjpajp=__kqjp` 和 `?qopkian?qopkian@aik` 表创建实体。这是因为 Entity Framework 在概念模型中会自动忽略多对多表。这类似于您创建业务对象的方式，因为多对多数据库链接通常不会作为单独的对象创建，而是封装在对象本身内部。

现在您已向项目添加了数据库访问，接下来需要创建实际的数据服务并为其启用安全访问。默认情况下，该服务是锁定的，不会公开任何实体集或元数据。出于安全目的，您需要在 `Ejeje]hevaOanre_a$%` 方法中显式启用对服务的访问。当您指定安全权限时，您可以选择更改所公开的各个实体集的读/写安全设置。但是，在本示例中，您将通过使用安全设置中的 `"*"` 来授予对所有实体集的完全访问权限。

---

### 练习 2-2：启用对数据服务的访问

本练习中的步骤概述了如何创建数据服务并启用安全访问。



#### 1. 添加 ADO.NET 数据服务项

1.  在解决方案资源管理器中，右键单击 ASP.NET 项目名称，选择**添加新项**，将 ADO.NET 数据服务项添加到项目中。在 Visual Studio 模板对话框中，从左侧窗格中选择 **Web** 类别。突出显示 **ADO.NET 数据服务**项目项，并将其命名为 `Jknpdsej`*or_`，如图 2-7 所示。

**图 2-7.** *ADO.NET 数据服务组件*

2.  打开 `Jknpdsej`*_o` 文件，找到类开头的 `PK@K` 代码段。这是服务将操作的 `K^fa_p?kjpatp` 泛型类型。将 `PK@K` 替换为 `JknpdsejÀjpepeao`。

3.  现在找到 `Ejepe]hevaOanre_a` 函数，并添加以下代码行：`_kjbec*OapAjpepuOap=__aoo) Nqha$&(AjpepuOapNecdpo*=hhNa]`%` 和 `_kjbec*OapOanre_aKlan]pekj=__aooNqha$&( Oanre_aKlan]pekjNecdpo*=hh%`；如清单 2-2 所示。

**清单 2-2.** *权限访问脚本*

```
qoejcOuopai7
qoejcOuopai*?khha_pekjo*Cajane_7
qoejcOuopai*@]p]*Oanre_ao7
qoejcOuopai*Hejm7
qoejcOuopai*Oanre_aIkàh*Sa⁷
qoejcOuopai*Sa⁷
j]iaol]_aJknpdsejÒanre_a
w
lq^he__h]ooJknpdsej`6@]p]Oanre_a8JknpdsejÀjpepeao:
```

![Image 12](img/index-46_1.jpg)

第 2 章 寻址 RESTful ADO.NET 数据服务

**39**

```
w
++Pdeoiapdkèo_]hhàkjhukj_apkejepe]hevaoanre_a)seàlkhe_eao*
lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%
w
_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hhNa]`%7
_kjbec*OapOanre_aKlan]pekj=__aooNqha$&(
Oanre_aKlan]pekjNecdpo*=hh%7
y
y
y
```

4.  要允许项目导航到该服务，请在解决方案资源管理器中右键单击 `Jknpdsej`*or_`，然后从上下文菜单中选择**设为起始页**，将该服务设置为默认项目项。

5.  您需要关闭 IE 7 中的自动源功能，因为数据服务的默认数据表示形式是 Atom，IE 7 会尝试使用其源阅读器来显示它，这将阻止您查看服务的文本。要禁用 IE 7 中的源阅读器，请从**工具**菜单中选择**Internet 选项**。单击**内容**选项卡。单击**设置**，然后取消选中**打开源阅读视图**选项，如图 2-8 所示。

**图 2-8.** *关闭 IE 7 源阅读视图选项*

**40**

第 2 章 寻址 RESTful ADO.NET 数据服务

练习 2-2 以一个完全可用的数据服务结束。要在 Visual Studio 中测试此服务，只需按 `Ctrl+F5`。您可能产生的第一印象是“这太简单了”。这是因为 ADO.NET 数据服务团队已经将 WCF 的基础知识（地址、绑定和契约）隐藏了起来。

### 尝试新的数据服务

可以理解，您可能很想尝试新的数据服务。如后续章节所述，各种 .NET 客户端都可以使用数据服务。您将看到如何使用简单的 Windows 控制台（第 3 章）、AJAX 客户端（第 5 章）、Popfly 块（第 6 章）、Silverlight（第 7 章）和 BizTalk（第 8 章）来使用该服务。然而，理解数据服务最简单的方法是使用浏览器直接查询它。数据服务 URL 包含三个主要部分：

- **数据服务 URL**：这通常是 URL 的第一部分，指向数据服务（例如，`http://host/JknpdsejService/Jknpdsej`*or_`）。默认情况下，所有数据服务 URL 都以 `*or_` 扩展名结尾。

- **实体集名称**：实体集名称是 URL 的可选参数。如果 URL 中包含实体集名称，则返回该实体集的所有实体（例如，`+?qopkiano` 将返回所有客户）。要返回单个实体，可以在实体集名称后的括号中包含实体键。还允许使用其他查询表达式来进一步筛选返回的数据。

- **导航属性**：导航属性可以放在实体集之后，用于指示关系的遍历，关系由 `/`（斜杠）定义。导航到另一个实体后，可以针对遍历的实体集执行查询字符串。



当使用 `+` 遍历更多关系时，返回的数据形状将根据指定的导航属性而变化。

要与前面练习中创建的数据服务进行交互，只需确保已通过按 `Ctrl` 键启动项目，这将打开一个浏览器并导航到该服务的主页，其地址为 `dppl6++hk_]hdkop6Wn]j`kilknpY+Jknpdsej`*or_`。

#### 查询 1：服务公开的实体集

数据服务的主页列出了其公开的所有实体集，如清单 2-3 所示。该文档使用默认的序列化格式（即 Atom）返回。当使用浏览器查询数据服务时，这是唯一支持的格式。

**清单 2-3.** *数据服务公开的实体集*

```
8oanre_atih6^]oa9dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a£
+Jknpdsej`*or_+tihjo6]pki9dppl6++sss*s/*knc+.,,1+=pkitihj£
o6]ll9dppl6++sss*s/*knc+.,,3+]lltihj£
o9dppl6++sss*s/*knc+.,,3+]ll:
8skngol]_a:
8]pki6pepha:@ab]qhp8+]pki6pepha:
C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S
**41**
8_khha_pekjdnab9=__kqjp:
8]pki6pepha:=__kqjp8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9?]packneao:
8]pki6pepha:?]packneao8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9?kjp]_p:
8]pki6pepha:?kjp]_p8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9?qopkian@aikcn]lde_o:
8]pki6pepha:?qopkian@aikcn]lde_o8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9?qopkiano:
8]pki6pepha:?qopkiano8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Ailhkuaao:
8]pki6pepha:Ailhkuaao8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Knàn[@ap]eho:
8]pki6pepha:Knàn[@ap]eho8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Knàno:
8]pki6pepha:Knàno8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Lnk`q_po:
8]pki6pepha:Lnk`q_po8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Nacekj:
8]pki6pepha:Nacekj8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Odellano:
8]pki6pepha:Odellano8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Oqllheano:
8]pki6pepha:Oqllheano8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Pannepkneao:
8]pki6pepha:Pannepkneao8+]pki6pepha:
8+_khha_pekj:
8_khha_pekjdnab9Pn]jo]_pekj:
8]pki6pepha:Pn]jo]_pekj8+]pki6pepha:
8+_khha_pekj:
8+skngol]_a:
8+oanre_a:
**42**
C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S
```

#### 查询 2：查询多个实体

下一个要尝试的查询是导航到已公开的某个实体集。这只需在 URL 末尾添加 `+Oqllheano` 即可实现，结果 URL 为 `dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano`。这将返回存储在 Northwind 数据库中的所有供应商实体，如清单 2-4 所示。

**清单 2-4.** *实体集中的实体列表*

```
8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:
8baàtih6^]oa9dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a£
+Jknpdsej`*or_+tihjo6`9dppl6£
++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_aotihj£
o6i9dppl6++o_dai]o*ie_nkokbp*£
_ki+]`k+.,,3+,4+`]p]oanre_ao+iap]`]p]tihjo9dppl6++sss*s/*knc+.,,1+=pki:
8pephapula9patp:Oqllheano8+pepha:
8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano8+è:
8ql`]pà:.,,4),5)-3P..6-.6-0V8+ql`]pà:
8hejgnah9oahbpepha9Oqllheanodnab9Oqllheano+:
8ajpnu:
8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-%8+è:
8pephapula9patp:8+pepha:
8ql`]pà:.,,4),5)-3P..6-.6-0V8+ql`]pà:
8]qpdkn:
8j]ia+:
8+]qpdkn:
8hejgnah9aèppepha9Oqllheanodnab9Oqllheano$-%+:
8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao£
+nah]pà+Lnk`q_popula9]llhe_]pekj+]pki'tih7pula9baà£
pepha9Lnk`q_podnab9Oqllheano$-%+Lnk`q_po+:
8_]packnupani9JknpdsejÌkàh*Oqllheano£
o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]£
`k+.,,3+,4+`]p]oanre_ao+o_daia+:
8_kjpajppula9]llhe_]pekj+tih:
8i6lnklanpeao:
8`6=``naoo:05Ceh^anpOp*-8+`6=``naoo:
8`6?epu:H=8+`6?epu:
8`6?kil]juJ]ia:Atkpe_Hemqeò8+`6?kil]juJ]ia:
8`6?kjp]_pJ]ia:?d]nhkppa?kklan8+`6?kjp]_pJ]ia:
8`6?kjp]_pPepha:Lqn_d]oejcI]j]can8+`6?kjp]_pPepha:
8`6?kqjpnu:QG8+`6?kqjpnu:
8`6B]ti6jqhh9pnqa+:
8`6DkiaL]cai6jqhh9pnqa+:
8`6Ldkja:$-3-%111)....8+`6Ldkja:
8`6Lkop]h?kà:A?-0O@8+`6Lkop]h?kà:
```


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


