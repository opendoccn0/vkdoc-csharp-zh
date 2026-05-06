# TABLESDIRECTLY4HISWILLGIVETHEABILITYTOCREATEASEPARATE31,DATABASEROLETHATCANTHENBE

`granted permissions` 仅授予视图和存储过程，而不授予基础表。

此外，你还需要配置 IIS 以允许额外的 HTTP 方法通过，因为默认情况下 IIS 不允许 HTTP 动词 `DELETE`、`PUT` 和 `MERGE`。原因是这会造成安全风险，因为你实际上赋予了直接在服务器上删除或替换项目的能力。为了让网络管理员接受这一安全问题，你需要与他们坐下来，详细讲解 ADO.NET 数据服务的架构，并说明为什么允许这些动词实际上能让他们更好地了解互联网中被访问的资源。同时，告诉他们这些动词只会被授予 ADO.NET 数据服务的虚拟目录，这将提供一定程度的隔离。

### 练习 2-3：在 IIS 中托管数据服务

本练习概述了如何在 IIS 6.0 中托管 Northwind 数据服务。本练习的主要目的是演示你必须更改 IIS 的默认行为，通过允许 HTTP 动词 `DELETE`、`PUT` 和 `MERGE` 来使服务投入生产环境。本练习假设你的本地开发机器上已安装了 IIS 6.0。如果尚未安装，请参考 Microsoft MSDN 文档了解如何在本地机器上安装 IIS。

**1.** 打开在练习 2-1 中创建的 Visual Studio 2008 Northwind 网站项目。

**2.** 创建一个新的虚拟目录来托管数据服务：在解决方案资源管理器中，右键单击 Northwind 项目，然后从上下文菜单中选择“属性”。单击“Web”选项卡，并将 Visual Studio 开发服务器更改为本地 IIS 服务器。单击“创建虚拟目录”，这将把服务放入 IIS 中，如图 2-10 所示。

**图 2-10.** *创建新的虚拟目录*

**3.** 修改 `*.or_` 应用程序扩展以允许使用额外的 HTTP 动词，首先转到“开始”菜单，选择“管理工具”>“Internet 信息服务 (IIS) 管理器”以打开 IIS 6.0。

展开“(本地)服务器”节点，展开“网站”节点，然后展开“默认网站”。右键单击 NorthwindDataService 虚拟目录并选择“属性”。将出现“虚拟目录属性”对话框。在此对话框中，单击“虚拟目录”选项卡上的“配置”按钮。将出现“应用程序配置”对话框。向下滚动应用程序扩展列表以找到 `*.or_` 扩展（如果 `*.or_` 扩展不存在，请按照步骤 4 创建它）。单击“编辑”，然后将 `DELETE`、`PUT` 和 `MERGE` 动词添加到此对话框中，如图 2-11 所示。确保“脚本引擎”选项已启用，然后单击“确定”。

![图片 14](img/index-73_1.jpg)

**图 2-11.** *允许 HTTP DELETE、PUT 和 MERGE*

**4.** 如果 `*.or_` 扩展不存在，则需要通过在“应用程序配置”对话框中单击“添加”按钮来创建它。在“可执行文件”文本框中输入 `c:\windows\microsoft.net\framework\v2.0.50727\aspnet_isapi.dll`，并在“扩展名”文本框中输入 `.svc`。在“动词”区域中，将“限制为”选项设置为 `DELETE`、`PUT`、`GET`、`HEAD`、`POST`、`DEBUG` 和 `MERGE`。确保“脚本引擎”选项已启用，然后单击“确定”。

**注意** 如果你需要从 Visual Studio 2008 以调试模式运行数据服务，则需要确保虚拟目录已关闭匿名访问并启用 Windows 身份验证。为此，请打开 IIS 6.0 并导航到 NorthwindDataService 虚拟目录。右键单击并选择“属性”。选择“目录安全性”选项卡，然后单击“编辑”。取消选中“启用匿名访问”选项，并选中“集成 Windows 身份验证”选项。



### 使用 CLR 类公开自定义数据源

如果我们需要访问除受支持数据库之外的其他数据源，则必须创建一个与该数据源交互的 CLR 类，然后返回一个支持 `EMqanu]^ha8P:` 接口的对象集合。这些自定义数据源的示例包括：

- 自定义 .NET 集合
- Excel 电子表格
- XML 文档
- 自定义数据库

在下面的练习中，我们将引导您完成设置自定义数据源的步骤。

### 练习 2-4：创建 .NET CLR 数据源

在本练习中，您将创建一个自定义数据源。首先，您需要创建一个名为 `CustomDataSource` 的新 Visual Studio 2008 网站项目。

**1.** 在 Visual Studio 2008 中，通过选择“文件”→“新建”→“项目”来创建一个新的 C# ASP.NET 网站项目。选择“ASP.NET 网站”Visual Studio 项目模板，并输入 `CustomDataSource` 作为项目名称。

接下来，您需要创建要公开的数据源。该数据源将包含一个实体集合，这些实体代表摇滚名人堂的入选者。首先，您必须按照以下步骤创建一个代表入选者实体的 CLR 类：

**2.** 在您的新项目中，通过在解决方案资源管理器中右键单击网站项目并选择“添加新项”来创建一个名为 `Inductee` 的新类。从 Visual Studio 模板对话框中选择类模板，并将该类命名为 `Inductee`。系统将出现提示，建议将该类放置在 `App_Code` 文件夹中；单击“是”。

**3.** 使用清单 2-13 中的代码覆盖 `Inductee` 类中的代码。

**清单 2-13.** *Inductee 类*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Data.Services.Common;

public class Inductee
{
    public string Name { get; set; }
    public bool Group { get; set; }
    public int YearInducted { get; set; }
}
```

**68**

第 2 章 处理 RESTful ADO.NET 数据服务

每当您在 ADO.NET 数据服务中手动创建类时，都需要为每个类提供一个用于填充实体集合的静态方法。其主要原因是无法访问调用方正在使用的查询表达式。因此，无法确定具体需要哪些实体。

**4.** 使用清单 2-14 中的静态方法来填充入选者集合。

**清单 2-14.** *填充入选者的静态方法*

```
public static List<Inductee> MakeInducteeList()
{
    return new List<Inductee>()
    {
        new Inductee()
        {
            Name = "Rolling Stones",
            Group = false,
            YearInducted = 1989,
        },
        new Inductee()
        {
            Name = "Beatles",
            Group = false,
            YearInducted = 1988,
        }
    };
}
```

为了返回一个公开给数据服务的实体列表查询，您必须创建一个类，其中包含每个公开实体的 `EMqanu]^ha8P:` 属性。

**5.** 通过在解决方案资源管理器中右键单击网站项目并选择“添加新项”来创建新类。从 Visual Studio 模板对话框中选择类模板，并将该类命名为 `DataModel`。

**6.** 使用清单 2-15 中的代码覆盖 `DataModel` 类中的代码。

**清单 2-15.** *DataModel 类*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Data.Services.Common;

public class MyDataModel
{
    static List<Inductee> inductee;

    static MyDataModel()
    {
        inductee = Inductee.MakeInducteeList();
    }

    public IQueryable<Inductee> Inductees
    {
        get
        {
            return inductee.AsQueryable();
        }
    }
}
```

**69**

第 2 章 处理 RESTful ADO.NET 数据服务

现在，您将创建用于查询新数据源的数据服务。该数据源将使用 `MyDataModel` 类作为公开的 `DataService<P>` 类。

**7.** 通过在解决方案资源管理器中右键单击网站项目并选择“添加新项”来创建数据服务。从 Visual Studio 模板对话框中选择“ADO.NET 数据服务”模板，并将其命名为 `CustomSource`。

**8.** 导航到 `CustomSource.cs` 文件，并将 `/* TODO: put your data source class name here */` 替换为 `MyDataModel`。



**9.** 数据服务仅支持 `EMqanu]^ha8P:` 接口。使用以下代码将此规则添加到数据服务的 `Ejepe]hevaOanre_a` 方法中：

```
_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hhNa]`%7
```

你必须添加对项目中将要使用的 ADO.NET 数据服务程序集的引用。

**10.** 通过在解决方案资源管理器中右键单击网站项目并选择**添加引用**来创建引用。

在**添加引用**对话框的 **.NET** 选项卡中，突出显示 `Ouopai*@]p]*Oanre_ao`、`Ouopai*@]p]*Oanre_ao*?kiikj` 和 `Ouopai*@]p]*Oanre_ao*@aoecj`，然后单击**确定**。

现在你已经创建了类、数据模型和数据服务，应该只需按 `Ctrl+F5` 并修改 `sa^*_kjbec` 即可运行。当你这样做时，会注意到浏览器返回了一个请求错误。出现此错误的原因是你需要确保从服务返回的实体实例具有唯一可寻址性。这可以通过向 `Ej`q_paa` 类添加 `@]p]Oanre_aGauWY` 属性来实现。该属性指向构成唯一实例的一个或多个属性。

**11.** 打开 `Ej`q_paa` 类，并在 `Ej`q_paa` 类的顶部添加 `W@]p]Oanre_aGau$J]ia%Y` 属性，如清单 2-17 所示。

**清单 2-17.** *更新后的 Inductee 类*

```
qoejcOuopai7
qoejcOuopai*?khha_pekjo*Cajane_7
qoejcOuopai*Hejm7
qoejcOuopai*Sa⁷
qoejcOuopai*@]p]*Oanre_ao*?kiikj7
```

**70**

第 2 章 寻址 RESTful ADO.NET 数据服务

```
W@]p]Oanre_aGau$J]ia%Y
lq^he__h]ooEj`q_paa
w
***
y
```

如果你现在再次测试该服务，类似于 Northwind 服务，你将看到服务主页，其中列出了服务上显示的实体。该服务相当单调，因为只公开了一个实体集。

**总结**

微软于 2007 年夏季构思了 ADO.NET 数据服务项目，并将其命名为 Astoria，以美国多云地区命名。微软选择此名称的原因尚不清楚，因为当时该公司还没有数据库云解决方案（至少我们不知道。我们现在知道，随着微软的 SQL Server 数据服务（SSDS）产品（我们称之为托管 SQL Server）的推出，情况已经发生了变化，这将挑战其他托管数据解决方案，如 Amazon S3 和 Google Base。ADO.NET 数据服务将成为 SSDS 的核心。

ADO.NET 数据服务在许多方面都是独一无二的，并且是微软内部首个采用透明设计方法的技术。这基本上意味着所有设计决策都是公开的，并且积极的反馈有助于塑造服务的最终发布方式。这个过程非常成功，并且已经宣布下一版本的 Astoria 和实体框架将采用这种方法。

本章通过代码示例介绍了 ADO.NET 数据服务的许多功能。该平台是运行时和 RESTful 可寻址接口的组合，通过该接口公开其服务。可以使用不同的 API 从许多不同的环境查询数据服务，并且对传统的 .NET、Silverlight 和 AJAX 客户端提供了广泛的支持。我们将在后续章节中演示如何将这些客户端与 ADO.NET 数据服务结合使用。

第 3 章

ADO.NET 数据服务开发

**在**上一章中，我们重点介绍了如何查询数据服务。然而，你可能希望你的服务不仅仅具有查询功能。ADO.NET 数据服务支持启用创建、更新和删除（CUD）操作。此外，复杂的数据服务通常需要对资源执行业务逻辑。开发人员无需将此逻辑直接写入底层数据源，而是可以将其转移到 ADO.NET 数据服务层，该层在执行 CUD 操作时执行。这可用于限制服务公开的数据并确保数据完整性。

业务逻辑是通过在针对底层数据源执行查询和更新之前拦截它们来实现的。RESTful 接口在概念上总是非常容易理解，但通常存在查询或更新无法直接映射到资源的情况。在这些情况下，编写函数调用通常更容易；为了快速实现这一目标，微软提供了类似于传统 RPC 调用的服务操作。

本章将讨论以下主题：

- **ADO.NET 数据服务程序集**：我们提供了构成 ADO.NET 数据服务的 WCF 3.5 程序集列表，以及它们如何在概念上融入 ADO.NET 数据服务。
- **使用 Fiddler 进行调试**：Fiddler 是一个重要的调试工具，用于捕获对数据服务的 HTTP 请求和响应。我们提供了一个快速入门指南，介绍如何将本工具与你上一章创建的 Northwind 数据服务一起使用。
- **客户端支持**：我们展示了如何在传统的 .NET 应用程序以及 Silverlight 和 AJAX 风格的富交互应用程序（RIA）中提供客户端支持。这些程序集支持丰富的 LINQ 功能集，能够对数据源进行查询、插入、更新和删除。
- **标量值**：可以通过向 URL 附加标准查询操作将标量值返回给客户端接口。
- **数据拦截器**：在针对底层数据源执行操作之前，会在服务器端捕获对查询和更新的拦截。这允许开发人员注入业务逻辑，以便在请求执行之前执行验证和安全检查。

**71**

**72**

第 3 章 ADO.NET 数据服务开发

- **服务操作**：这些操作与传统的 RESTful 接口不同，因为它们允许直接的 RPC 函数调用。包含这些功能的主要原因是，有时 RESTful 接口无法满足功能需求。
- **批处理**：在 HTTP 1.1 范围内，数据服务通过使用多部分 MIME 类型来处理批处理，这些类型由服务器作为请求批次进行处理。
- **并发性**：与批处理类似，并发性支持符合 HTTP 1.1 标准，通过使用实体标签（ETag）提供了一种在 HTTP 操作上执行并发性的方法。ETag 基本上是一个放置在 Web 服务器响应头中的令牌。然后在每次更新操作时检查此令牌的一致性。
- **保护服务**：在 ADO.NET 数据服务中有四种使用安全服务的方法：使用主机的内置身份验证模型、限制资源的可见性、在执行前拦截数据以及服务操作。
- **错误处理支持**：ADO.NET 数据服务中的错误处理涉及将自定义异常映射到从数据服务返回的 HTTP 状态代码。我们提供了关于如何从数据服务中呈现异常的最佳实践。

**ADO.NET 数据服务程序集**

ADO.NET 数据服务框架提供了在 Web 上创建以数据为中心的服务的功能。技术特性分为两个方面：服务器和客户端。回顾第 1 章，关键的服务器端类 `@]p]Oanre_a8P:`、`@]p]Oanre_aDkop` 和 `@]p]Oanre_aDkopB]_pknu` 是在 WCF 3.5 之上实现的，WCF 3.5 使用 WCF 联合层通过 JSON 和 Atom 等开放格式传递数据。由于数据服务的工作方式与传统 WCF 服务不同，消费者无需了解服务的协定、寻址和绑定。客户端只需使用能够构建对端点的 HTTP 请求的 HTTP 程序集即可与服务进行交互。



### ADO.NET Data Services 开发

如果选择此选项，客户端将负责创建 HTTP 请求，然后将结果转换为客户端对象。为了简化此交互，可以使用一个功能强大的 `ADO.NET Data Services` 客户端程序集。`Ouopai*@]p]*Oanre_ao*?heajp*&` 程序集为 Windows 窗体、Windows Presentation Framework、Silverlight 和网站等客户端提供支持，并允许从数据服务无缝发送和接收类型化资源。此外，客户端程序集还能够对数据服务资源执行基本的 `LINQ` 查询。表 3-1 列出了构成 `ADO.NET Data Services` 的程序集。

**表 3-1.** `ADO.NET Data Services` 程序集

| 程序集 | 描述 |
| --- | --- |
| `Ouopai*@]p]*Oanre_ao*&` | 包含用于在服务器上开发数据服务的核心程序集。关键类包括 `@]p]Oanre_a8P:`、`@]p]Oanre_aDkop` 和 `@]p]Oanre_aDkopB]_pknu`，用于实例化数据服务并提供对 URL 和数据转换的支持。 |
| `Ouopai*@]p]*Oanre_ao*?heajp*&` | 提供使用 URL 和 `LINQ` 查询从客户端对数据服务执行标准查询操作的能力。使用 `@]p]?kjpatp8P:` 类维护客户端状态表示。 |
| `Ouopai*@]p]*Oanre_ao*?kiikj*&` | 提供在客户端和服务器上共享的类。当前 RTM 版本仅包含 `W@]p]Oanre_aGauY` 属性类，该类是共享的。 |
| `Ouopai*@]p]*Oanre_ao*@aoecj*&` | 包含代码生成库用于在客户端上创建强类型类的程序集。`@]p]Or_Qpeh` 可执行文件和“添加服务引用”向导使用这些库。 |
| `Ouopai*@]p]*Oanre_ao*Ejpanj]h*&` | 包含用于实现对相关实体进行预先加载的查询支持的内部类。 |
| `Ouo*@]p]*@]p]Oanre_a*&` | 在 AJAX 应用程序中提供数据服务查询执行和 JSON 支持。此程序集在 CodePlex 上提供（`]p]oanre_ao*fo` 和 `]p]oanre_ao@a^qc*fo` 库）。 |

图 3-1 展示了这些程序集在 `ADO.NET Data Services` 中的概念性概述。

**图 3-1.** `ADO.NET Data Services` 概念性概述

**注意** 在 `ADO.NET Data Services` 文档中，您会看到 Atom 发布协议（`AtomPub`）和 Atom 格式被同时提及。Atom 和 `AtomPub` 之间的区别在于：Atom 是数据的格式，而 `AtomPub` 是应用程序级协议或与数据交互的规则。

`AtomPub` 标准描述了通过 HTTP 使用 Atom 格式表示（如 Atom 联合格式中所述）来发布和编辑 Web 资源。Atom 和 `AtomPub` 标准作为独立的 RFC（互联网协议标准）提交。RFC 4287 于 2005 年 12 月提交，用于 Atom 格式；RFC 5023 于 2007 年 10 月提交，用于 Atom 发布协议。有关这些标准的更多信息，请访问 `dppl6++sss*nb_)aèpkn*knc+nb_+nb_1,./*ptp` 或 `dppl6++sss*nb_)aèpkn*knc+nb_+nb_0.43*pxt`。



### 使用 Fiddler 调试数据服务

查询字符串是 ADO.NET 数据服务与 REST 编程模型的基础部分。它决定了返回数据的形状及其表示方式。当你初次学习如何使用 ADO.NET 数据服务时，可能希望测试各种排列组合，并发现操作数据是多么简单。为此，你可能会使用浏览器，因为只需轻松指向一个 URL 即可开始尝试。然而，使用浏览器存在一些限制：例如，你无法更改默认表示形式，对查询操作的访问也有限制，并且无法对数据执行 `PUT`、`POST` 或 `DELETE` 操作。为了克服这些限制，我们将介绍一个在 REST 编程中非常有价值的工具：Fiddler。

Fiddler 由微软创建，是一个 Web 调试代理，可记录计算机与互联网之间的所有 HTTP(S) 流量。它允许你检查所有 HTTP(S) 流量、设置断点，并“摆弄”传入或传出的数据。Fiddler 还包含一个强大的基于事件的脚本子系统，可使用任何 .NET 语言进行扩展。如果你的应用程序出现问题，且不确定是 ADO.NET 数据服务还是其他原因导致的，那么 Fiddler 就是你应当求助的工具；它将捕获客户端应用程序与服务器之间的所有数据服务 HTTP 流量。此外，正如你将看到的，Fiddler 允许你在无需创建客户端的情况下测试 ADO.NET 数据服务中的各种概念，因此在你想重放测试场景时非常有用。

#### 练习 3-1：将 Fiddler 与 ADO.NET 数据服务结合使用

本练习中的步骤详细说明了如何设置 Fiddler，以及如何通过 HTTP 请求使用它来测试数据服务。

1. 从 `dppl6++bè`han.*_ki+bè`han.+ranoekj*]ol` 下载 Fiddler。

2. 对该工具执行默认安装。

3. 阅读 MSDN 上关于该工具的文章（位于 `dppl6++iòj*ie_nkokbp*_ki+aj)qo+he^n]nu+^^.1,002*]olt`），并在 Fiddler 网站上观看“入门”视频：`dppl6++sss*bè`hanpkkh*_ki+bè`han`。

![图 15](img/index-83_1.jpg)

现在你已经安装了 Fiddler，可以开始进行一些“摆弄”了！首先，你将针对 Northwind 数据服务提交一个简单的查询字符串，并以 Atom 格式查看 HTTP 结果。然后，通过更改 HTTP 标头，你将看到将 HTTP 结果的数据表示形式更改为 JSON 格式是多么容易。最后，你将更新数据服务返回的资源上的某个值。

##### 在 Fiddler 中执行 HTTP GET 查询

1. 打开上一章创建的 `NorthwindDataService` Visual Studio 2008 项目。数据服务应使用 Visual Studio 开发 Web 服务器运行。为此，请在解决方案资源管理器中右键单击 `NorthwindDataService`，然后从上下文菜单中选择“属性”。单击“Web”选项卡，确保已设置“Visual Studio Web 开发服务器”选项。单击“特定端口”选项，并在“特定端口”文本框中输入 `1101`。

2. 在 Visual Studio 2008 中按 `Ctrl+F5` 运行 Northwind 数据服务。

3. 执行 HTTP GET 请求。首先打开 Fiddler，然后单击“请求生成器”。从下拉列表中选择 GET 动词。将 `dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+Lnk`q_po$-%` 指定为 HTTP 请求 URL。

4. 通过单击左侧窗格中的最后一个 Web 会话来查看 HTTP 响应。选择“会话检查器”选项卡，然后单击“文本视图”选项卡，如图 3-2 所示。

**图 3-2.** *Fiddler 对 `/Northwind.svc/Products(1)` 的 GET 请求输出（Atom 格式）*

![图 16](img/index-84_1.jpg)

5.



通过点击 Request Builder，将数据表示形式更改为 JSON 格式。在请求头区域输入 HTTP 头 `Content-Type: application/json` 和 `Accept: application/json`，如图 3-3 所示，然后点击 Execute。

**图 3-3.** *在 Fiddler 中修改内容头* **6.**

点击 Session Inspector 选项卡查看 HTTP 响应输出，如图 3-4 所示。

![Image 17](img/index-85_1.jpg)

**78**

第 3 章 ADO.NET 数据服务开发

**图 3-4.** *Fiddler 中针对 /Northwind.svc/Products(1) 的 JSON 格式 GET 请求输出* **在 Fiddler 中执行 HTTP UPDATE**

**1.**

要对 Northwind 数据服务执行更新操作，请将第一个产品的订购量增加到 1：在 Fiddler 中，将清单 3-1 中的代码输入到 Request Builder 的请求正文区域。将 HTTP 动词更改为 PUT，然后点击 Execute。

**清单 3-1.** *PUT 请求*

```
w
@eo_kjpejqà6b]hoa(
Lnk`q_pE@6-(
Lnk`q_pJ]ia6?d]e(
Mq]jpepuLanQjep6-,^ktaot.,^]og(
NaknànHarah6-,(
QjepLne_a6-4*,,,,(
QjepoEjOpk_g6/5(
QjepoKjKnàn6-
y
```

第 3 章 ADO.NET 数据服务开发

**79**

**2.**

此 PUT 请求因服务中的权限问题而故意失败。要了解此问题，请注意 Fiddler 左侧窗格中返回的 HTTP 状态码为 HTTP 403。要查看返回的实际 JSON HTTP 错误响应，请点击 HTTP 403 会话，点击 Session Inspector 选项卡，然后点击 TextView 选项卡查看输出，如清单 3-2 所示。

**清单 3-2.** *返回的 JSON 错误*

```
w
annkn6
w
_kà6(iaoo]ca6w
h]jc6Îaj)QOÏ(r]hqa6Bkn^èàj
yy
y
```

**提示** 要了解 ADO.NET Data Services 如何处理错误，请参阅本章的“错误处理支持”部分。

**3.**

该错误是由于原始数据服务仅设置为允许读取访问所致。要解决此问题，您必须授予 Northwind 数据服务写入权限。首先打开 `Jknpdsej`*or_*_o`。导航到 `Ejepe]hevaOanre_a$%` 方法，并将 `OapAjpepuOap=__aooNqha` 更改为 `AjpepuOapNecdpo*=hh` 枚举，如清单 3-3 所示。

**清单 3-3.** *允许完整的实体集权限*

```
lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%
w
_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hh%7
***
y
```

**4.**

在 Fiddler 中重试 HTTP PUT 请求。HTTP 响应现在应为 HTTP 204，这表示 PUT 请求成功。

**注意** 如果您使用 Visual Studio Web 开发服务器运行服务，Fiddler 默认不会捕获这些请求。如果数据服务在 IIS 中运行，只要使用计算机的主机名而不是 localhost，该工具就会捕获 HTTP 请求。

**80**

第 3 章 ADO.NET 数据服务开发

### 客户端支持

要开始使用数据服务，只需能够向端点发送 HTTP 请求即可。这实现了与多种开发平台（如 Java、Ruby 等）的互操作性，因为只需要一个 HTTP 库和用于检索基于字符串结果的端点。大多数有价值的开发平台都会有一个 HTTP 库来实现这种交互。在 .NET 中，该库位于 `Ouopai*Jap` 程序集中，具体可以使用 `DpplSa^Namqaop` 对象。要了解如何使用 HTTP 库，请创建一个简单的控制台应用程序，添加对 `Ouopai*Jap`、`Ouopai*EK` 和 `Ouopai*Tih` 库的引用，并将清单 3-4 中的代码复制到默认 `Lnkcn]i*_o` 类的 Main 方法中。

**清单 3-4.** *使用 .NET HTTP 库的示例 HTTP GET 请求*

```
DpplSa^Namqaopnamqaop9$DpplSa^Namqaop%Sa^Namqaop*?na]pa$
dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+?qopkiano$#=HBGE#%%7
namqaop*Iapdk`9CAP7
DpplSa^Naolkjoanaolkjoa9$DpplSa^Naolkjoa%namqaop*CapNaolkjoa$%7
Opna]iNa]ànna]àn9jasOpna]iNa]àn$naolkjoa*CapNaolkjoaOpna]i$%%7
Tih@k_qiajptihNaoqhp9jasTih@k_qiajp$%7
tihNaoqhp*Hk]`$na]àn%7
naolkjoa*?hkoa$%7
?kjokha*SnepaHeja$tihNaoqhp*KqpanTih%7
?kjokha*Na]`Heja$%7
```

此代码演示了如何初始化 `DpplSa^Namqaop` 对象并将 HTTP 方法设置为 GET。最后，使用 `namqaop*CapNaolkjoa` 流将结果读入名为 `tihNaoqhp` 的 XML 文档中。然后，客户端可以选择对 XML 文档执行 XPath 查询以检索请求的属性。显然，以这种方式操作数据服务既耗时又容易出错。为了在 .NET 环境中创建更丰富的客户端体验，提供了一组支持 Silverlight 和传统 .NET 客户端的客户端程序集。此外，还有一个第三方 CodePlex JavaScript 库支持 AJAX。这个第三方库将在第 5 章中讨论。

客户端库程序集 `Ouopai*@]p]*Oanre_ao*?heajp*&` 由 Microsoft 提供，适用于 Windows Forms、Windows Presentation Foundation、Silverlight 和 Web 应用程序。此程序集占用空间小，支持与数据服务进行自然的基于对象的交互，例如遍历实体关联（例如，客户的订单集合）。使用此程序集的一个限制是，默认情况下它仅使用 Atom 格式与数据服务发送和接收请求；此格式无法更改。这就是为什么存在一个单独的用于 AJAX 应用程序的库，其中交换的数据量最小。

此程序集中的两个主要构造是 `@]p]Oanre_a?kjpatp` 和 `@]p]Oanre_aMqanu` 对象。这些对象镜像了 Entity Framework 的 `K^fa_p?kjpatp` 和 `K^fa_pMqanu` 类型。`@]p]Oanre_a?kjpatp` 和 `@]p]Oanre_aMqanu` 构造与表示定义数据服务的实体的客户端 .NET 对象一起工作。这些对象可以手动创建，也可以由 ADO.NET Data Services 提供的工具之一自动生成。

第 3 章 ADO.NET 数据服务开发

**81**

当手动定义这些对象时，ADO.NET Data Services 允许使用普通旧式 CLR 对象（POCO）来创建它们。这意味着该对象不需要包含许多客户端代理中通常需要的其他属性或围绕类的代码。因此，可以使用如清单 3-5 所示的简单类。这样做有优势，因为这些类型非常简洁且易于使用。

**清单 3-5.** *普通旧式 CLR 类*

```
lq^he__h]oo?qopkian
w
lq^he_ejpE@
w
capw7y
oapw7y
y
lq^he_ejp?kil]juJ]ia
w
capw7y
oapw7y
y
```

使用 POCO 类时，唯一需要考虑的类修饰是 `W@]p]Oanre_aGauY` 属性。此属性用于标记哪个属性是标识键，这对于标识和更改管理是必需的，如下文“DataServiceContext”部分所述。通常并不总是需要 `W@]p]Oanre_aGauY` 属性，因为如果未应用此属性，ADO.NET Data Services 将尝试从名为 `8pulaj]ia:E@` 或 `E@` 的任何属性中推断出键。在清单 3-5 的示例中，ID 属性将自动被识别为键，而无需应用 `W@]p]Oanre_aGauY` 属性。

### DataServiceContext

客户端库通过 `@]p]Oanre_a?kjpatp` 对象支持身份解析和乐观并发跟踪。`@]p]Oanre_a?kjpatp` 主要用于在客户端保存状态。尽管数据服务本身是无状态的，但此对象将用于存储每个响应的状态，这是支持更改跟踪所必需的，并且通过跟踪 `@]p]Oanre_a?kjpatp` 中实体的身份来实现。为此，必须使用 `W@]p]Oanre_aGauY` 属性修饰客户端实体类（如果数据服务未像前面描述的那样自动处理）。然后，该键在 `K^fa_pOp]paI]j]can` 中使用。



### DataServiceContext

`DataServiceContext` 用于唯一标识每个数据服务响应中需要更新或追加的实体。`DataServiceContext.MergeOption` 属性在跟踪实体变更方面扮演着重要角色。该属性用于将数据服务响应返回的实体与上下文同步。它有四个可选选项：

`AppendOnly`、`NoTracking`、`OverwriteChanges` 和 `PreserveChanges`，如表 3-2 所示。

**表 3-2.** *合并选项*

| **成员名称** | **描述** |
| --- | --- |
| `AppendOnly` | 仅追加新实体，不修改先前已获取的现有实体。这是默认行为。 |
| `NoTracking` | 不修改 `ObjectStateManager`。 |
| `OverwriteChanges` | 用存储中的值替换 `ObjectStateEntries` 中的当前值。这将用服务器数据覆盖本地所做的更改。 |
| `PreserveChanges` | 替换原始值而不修改当前值。这在乐观并发异常后强制本地值成功保存时非常有用。 |

例如，如果上下文设置为 `AppendOnly` 并向数据服务发出请求，则只会添加上下文中尚不可用的新实体。

如果 `ObjectStateManager` 遇到上下文中已存在的实体，则会保留该实体的客户端状态。`OverwriteChanges` 选项与 `AppendOnly` 类似，区别在于新的和现有的更改将被自动覆盖。当您希望从服务器刷新对象时，这非常有用。当您希望确保来自先前调用的任何未更改值从服务器更新，而其他值保持不变时，`PreserveChanges` 选项会很有用。要启用对 `DataServiceContext` 的跟踪，必须将上下文上的 `MergeOption` 属性设置为 `NoTracking` 以外的值。

### DataServiceQuery

`DataServiceQuery` 对象用于使用 URL 查询数据服务。从服务器请求数据时，此对象必须始终与 `DataServiceContext` 结合使用。

实际上，查询数据服务的唯一方法是使用 `DataServiceContext` 对象上的某个查询方法。`DataServiceContext` 上主要有两种方法用于执行同步 URL 查询：`CreateQuery<T>` 和 `Execute<T>`。

这些方法中使用的泛型类型 `<T>` 是一个本地 .NET 对象类型，代表服务器数据模型中的一个实体。当执行数据服务查询时，`DataServiceContext` 对象服务将尝试将来自服务器的查询响应序列化为此泛型类型 `<T>`。`CreateQuery<T>` 和 `Execute<T>` 之间的主要区别在于，`Execute<T>` 方法接受要执行的完整 URL（例如，`/Customers?$filter=City`），而 `CreateQuery<T>` 方法仅接受实体集名称（例如，`/Customers`）。

即使有此限制，`CreateQuery<T>` 方法仍然可用于构造 `Execute<T>` 类型的查询。这是通过将多个 `AddQueryOption` 实例追加到查询末尾来实现的。此外，如清单 3-7 所示，`CreateQuery<T>` 方法广泛用于 `DataSvcUtil` 工具或“添加服务引用向导”生成的客户端代码输出中。

清单 3-6 中显示的代码演示了这两种方法，使用一个查询来返回按国家/地区排序的供应商列表。`CreateQuery<T>` 和 `Execute<T>` 方法之间的差异非常小，因为它们都建立了指向 Northwind 数据服务终结点的 `DataServiceContext`。如前所述，主要区别在于 `CreateQuery<T>` 方法追加查询选项，而 `Execute<T>` 方法将这些选项包含在 URL 字符串中。一旦通过这两种方法中的任何一种执行了数据服务查询 (`DataServiceQuery`)，`DataServiceContext` 的对象服务就会将来自服务器的 `Suppliers` 对象序列化为本地 .NET 客户端类型。这些实体将根据默认的 `AppendOnly` 跟踪行为添加到 `DataServiceContext` 中。这意味着只有检索到的新实体才会被追加到本地 `DataServiceContext` 中。

**清单 3-6.** *使用 URL 进行查询*

**`CreateQuery<T>` 选项**

```
DataServiceContext service = new DataServiceContext(new Uri("http://localhost:--,-+/Northwind.svc"));
DataServiceQuery<Suppliers> query = service.CreateQuery<Suppliers>("/Suppliers");
query.AddQueryOption("$filter", "Country");
```

**`Execute<T>` 选项**

```
DataServiceContext service = new DataServiceContext(new Uri("http://localhost:--,-+/Northwind.svc"));
IEnumerable<Suppliers> suppliers = service.Execute<Suppliers>(new Uri("Suppliers?$filter=Country", UriKind.Relative));
```

### 创建本地客户端类型

当数据服务增长时，手动创建客户端类型的过程变得复杂且耗时。为了帮助开发人员生成这些客户端类型，ADO.NET 数据服务与 Visual Studio 2008 SP1 中的“添加服务引用向导”集成。在练习 3-2 中，您将看到如何使用此向导生成客户端类型。如果需要对客户端类型的生成方式进行更多控制，您将需要使用一个名为 `DataSvcUtil` 的工具。

此工具位于 .NET Framework 3.5 目录中，因此可以从 Visual Studio 命令提示符使用它。该工具能够从服务的物理 URL 或概念架构定义语言 (CSDL) 文件生成客户端类型。无论如何，生成的输出与“添加服务引用向导”的输出相同。

该工具的选项如图 3-5 所示。

![Image 18](img/index-91_1.jpg)

**图 3-5.** *DataSvcUtil 选项*

必须从命令行指定 `DataSvcUtil` 工具的两个关键选项之一：`/in:` 用于指示输入的 CSDL 文件，或 `/uri:` 用于指示服务的 URI。让我们使用将使用 Northwind 数据服务物理 URL 的命令行工具来检查生成的输出。为此，首先按 Ctrl+F5 运行 Northwind 数据服务 Visual Studio 2008 项目。通过选择“开始”>“程序文件”>“Visual Studio 2008”>“Visual Studio 2008 命令提示符”来加载 Visual Studio 2008 命令提示符。在命令提示符下键入以下内容：

```
DataSvcUtil /out:C:\output.cs /uri:http://localhost:--,-+/Northwind.svc
```

这将在 `C:\output.cs` 文件中生成客户端类型。如果您打开此文件，您会注意到诸如 `Customers` 和 `Suppliers` 之类的客户端类型与您之前创建的 POCO 类类似。主要区别在于这些类型还包含可用于创建对象实例的静态帮助器方法。如果您将焦点移到 `NorthwindEntities` 类，该类继承自 `DataServiceContext` 对象，并为每个实体具有 `DataServiceQuery` 属性。这意味着可以直接从上下文引用实体，而无需担心如何首先将此实体放入上下文中，因为在后台会自动为您执行 `DataServiceQuery`。`NorthwindEntities` 类还具有通过 `AddTo<EntityName>` 方法将实体添加到上下文的方法，如清单 3-7 所示。这些方法和属性提供了更丰富的客户端体验，因为可以使用类型化名称与这些实体进行交互。

**清单 3-7.** *客户端生成的代理*

```
public partial class NorthwindEntities : global::System.Data.Services.Client.DataServiceContext
{
    // ...摘要：
    // 初始化一个新的 NorthwindEntities 对象。
    // ...摘要：
}
```



