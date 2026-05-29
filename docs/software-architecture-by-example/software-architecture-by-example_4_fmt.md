# 4. 社交媒体问题

社交媒体的历史可能比你想象的要长。在我还在上学、远在任何人听说“Facebook”（与一个网站相关）这个词之前，我曾运营过一个公告板系统（BBS）。人们会拨入我家的电话号码，然后访问这个系统中的功能，其中包括一个“留言墙”——这个术语现在对任何使用 Facebook 的人来说都很熟悉，并且概念非常相似。还有一个消息网络，允许跨其他 BBS 进行通信，称为 FidoNet（至今仍在运行）。

虽然 BBS 世界很有趣，但它并不是一个特别可扩展的系统，也没有必要如此；在我家，只有一条电话线，这意味着一次只能有一个人访问公告板（假设没有人试图用电话真正打电话——这个限制经常惹恼我的其他家庭成员）。然而，近年来，社交媒体变得流行得多。

![](img/495492_1_En_4_Figa_HTML.gif)

> **注意**
>
> 在撰写本文时，Facebook 拥有近 30 亿活跃用户，Twitter 约 3.5 亿，LinkedIn 约 2.5 亿。

在本章中，我们将探讨处理这种极端可扩展性的方法，以及此类架构的成本。

## 背景

我们受一家现有公司 **Get Moving** 的委托，创建一个社交媒体平台。**Get Moving** 是一家国际休闲公司，拥有遍布全球的一系列健身房；他们还拥有一套成功的应用程序，允许人们远程参加健身课程。他们想要一个社交媒体平台，让用户能够与品牌的其他成员互动（无论是健身房会员还是仅使用应用程序的人）。

Get Moving 在全球拥有 300 个地点，全球会员总数接近 300 万。他们还有另外 200 万人使用他们的应用程序。与市场总监交谈后，他认为这个社交媒体平台的推出将使这个数字翻倍，并且他预计一些用户会每天使用该服务。

## 需求

在与 **Get Moving** 的总经理交谈后，你确定该软件应具备以下功能：

*   用户应能够发布他们的锻炼详情以及评论。

*   其他用户应能够回复或评论这些状态更新。

*   对谁可以查看帖子没有地域限制。

*   应具有大规模可扩展性（最初，他们预计约有 2 万名用户，但随着向健身房用户推广，他们很快预计活跃用户将达到约 100 万）。

*   虽然他们希望更新能出现在发布更新的用户和评论用户的动态时间线上，但这不必是即时的。此外，评论的顺序并不重要。

经过进一步讨论，你提出了一个可能的外观线框示例。

> **注意**
>
> 熟悉隐私法的读者可能会注意到这些需求中的一个问题。由于本章不涉及这些具体问题（尽管它们可能很重要），我将忽略它们，因为这样做能更好地服务于说明目的；然而，如果你面临这种情况，应确保你的系统确实遵守目标受众所在地区的任何规定。

### 选项

实际上，这一系列需求相当独特。当你通常与客户谈论他们对系统的需求时，他们不会提及 *非功能性需求*，例如可扩展性。原因在于，他们会假设无论他们要求什么功能，都将是可扩展、可靠、可用、可扩展、安全、可访问的，以及所有其他作为软件架构师需要明确考虑的特性。这是因为大多数现代系统几乎都开箱即用地具备所有这些特性。以 ASP.NET 为例（因为我们的示例代码是 .Net 的），你可以创建一个 ASP.NET 网站，无需编写任何代码，就能实现安全、可用、可扩展和可访问；根据你处理托管的方式，它还可以具备很高的可扩展性。

作为系统设计者，你需要识别这些需求是否需要在其他方面做出牺牲。细节决定成败。我们所说的 *可用* 到底是什么意思？可靠又意味着什么？是指系统应该零停机时间吗？系统的哪些部分需要可扩展：是系统的用户需要具备扩展系统的能力，还是仅仅意味着对功能的修改能够快速且简便？

事实上，当我们对任何非功能性需求走向极端时，往往会牺牲其他方面。以让系统既可用又可访问为例；如果我们需要让视力极差的人也能访问系统，我们可能会增大控件和文本的尺寸，在屏幕上放置更少的项目，并可能加入某种形式的语音控制；然而，当你把这个系统交给一个视力正常的人时，他们可能不会认为这个系统是易用的。

在我们的案例中，客户已经意识到他们对用户数量的需求并不标准，因此需要特别提及。我们在这个阶段的工作是向他们强调，为了提供这种可扩展性，我们需要牺牲什么（如果有的话）。

在前几章中，我们通过首先探索没有自动化时系统会是什么样子来解决问题。

### 手动流程

诚然，这个场景可能比本书迄今为止讨论的任何场景都更不适合采用手动流程；不过，让我们完成这个思想实验，看看它会走向何方。

这里的需求，以其最简单的形式来说，是用户可以发布他们锻炼的详细信息，其他用户可以对此进行评论——其他要点仅仅是约束和让步。如果我们从这里开始，我们可能会设想在每个健身房设置一个公告板，人们可以在上面填写一张卡片，如图 4-1 所示。

![](img/495492_1_En_4_Fig1_HTML.jpg)

图 4-1 锻炼表单

在这里，我们要求用户填写锻炼时长、消耗的卡路里、评论等。然后我们可以想象，一旦这张卡片被张贴出来，其他用户会在这张卡片上添加便利贴。这在某种程度上似乎运作良好，但我们在使其可扩展方面遇到了问题：即使是在同一个健身房内也是如此。例如，在达到一定数量的帖子后，公告板就会满；此外，评论本身也会遮挡帖子。

那么，让我们想象一个略有不同的场景：一张打印出来的本周锻炼清单。会员完成训练后，他们仍然会填写一张卡片，但这次，他们会把卡片交给健身房的一名工作人员。卡片会堆叠起来，每天一次，有人会把它们打出来并打印出来。我们可以对评论采用类似的原理：每次有会员想要评论时，他们会填写一张卡片并交给一名工作人员，工作人员会将评论包含在第二天的打印件中。

如果我们想让这在所有场地都适用，那么，我们可能会让工作人员将评论发送到一个中心位置，由该中心位置的人打出帖子和评论，然后将这些表单发送到每个健身房。

我们一开始确实说过，这不太适合手动流程，但我猜想，这种心理图像在思考系统设计时会有所帮助。

### CQRS

我们在第 2 章讨论事件溯源时已经讨论过 CQRS 的概念。然而，在这种情况下，我们是在独立地审视 CQRS。让我们首先回顾一下 CQRS 是什么，然后探讨它是否能帮助我们解决当前的问题。

CQRS 代表命令查询职责分离。根据 Martin Fowler 在 2011 年的一篇文章，这是由 Greg Young 引入公共领域的。

这种模式背后的思想，顾名思义，是将应用程序中读取数据的部分与写入数据的部分分离开来。这带来了一些巨大的好处，但绝非没有代价；我们将在这里探讨这两方面。

#### 优势

让我们想象一下，我们决定为社交媒体设计使用一个典型的事务性数据库。图 4-2 展示了一个熟悉的模式。

![](img/495492_1_En_4_Fig2_HTML.png)

图 4-2 典型的数据库访问架构

这种情况下的数据存储很可能符合 ACID 特性（参见第 3 章）。这意味着每次你向表中写入数据时，应用程序（和用户）必须等待数据写入、索引更新、约束检查等过程完成。这个过程非常快，因此可以处理高吞吐量。同时，你也在从这些相同的表中读取信息，并且很可能也在更新记录。让我们看看我们的社交媒体解决方案的关系数据结构可能是什么样子。

图 4-3 展示了一个潜在的数据结构（实际上，就本次讨论的目的而言，数据结构是什么并不重要）。

![](img/495492_1_En_4_Fig3_HTML.png)

图 4-3 数据库表结构

当帖子被写入数据库时，评论可能正在被添加。正如我们已经说过的，现代数据库在执行这类任务时速度极快，但当你的用户基数变得非常大时，可能就不够 *快* 了。如果是这种情况，那么我们需要问一下我们能对此做些什么，以及什么 *是* 重要的，什么 *不是*。

既然我们在这里列举 CQRS 的优势，让我们思考一下使用 CQRS 如何能帮助我们。一种可能的帮助方式是，我们创建一个单独的数据存储，并改为向其中写入数据。需要明确的是，这不一定非得是一个单独的数据库（尽管可以是）；例如，我们可以引入一个如图 4-4 所示的系统。

![](img/495492_1_En_4_Fig4_HTML.png)

图 4-4 使用 CQRS 的数据库结构

然后，你将有一个离线进程，它只需获取队列表中的元素，并将它们写入 *Post* 和 *Comment* 表。尽管这确实带来了一些好处，但更典型的情况是，*命令* 端会写入一个不同的存储。

> **注意**
>
> 我特意使用了“数据存储”这个术语，而不是“数据库”，原因是存在许多可行的位置来存储此类数据，而且它们并非都在典型的数据库中。

这里的原则很简单：你从一个 *只读* 位置读取数据。你写入数据的位置显然不是 *只写* 的，因为你永远无法从中提取信息，但实际上你是写入一个缓冲区位置。你可能决定将这种方法与 *事件溯源* 结合起来；然而，你也可以简单地将你的写入位置设为一个消息总线。

与所有与软件相关的事物一样，这是一种权衡。

#### 缺点

既然我们已经看到了使用 CQRS 的好处，现在来谈谈你需要付出的代价。第一个也是最明显的缺点，实际上与优点相同。也就是说，优点是你分离了读写功能，从而解耦了可能最大的可扩展性限制；缺点也是你分离了读写功能，因此你的数据不再 **强** 一致；也就是说，当你读取数据时，无法保证你读取到的是数据的最新版本。

#### 一致性模型

数据一致性指的是数据在整个系统中的状态。例如，如果我对数据进行了更改，一个被称为强一致的系统会向该系统的所有用户展示相同的数据状态；此外，最初进行更改的用户也应该看到该更改已生效。

图 4-5 展示了一个强一致系统的样子。在某个时间点，图 4-5 中显示的所有三位用户在查找字段 1 时，都需要看到相同的信息。

![](img/495492_1_En_4_Fig5_HTML.png)

图 4-5

强一致

这种模型在处理具有单一数据存储的系统时很典型。这是大多数关系型数据库管理系统（RDBMS）的拿手好戏——用户更新一个字段，所有其他用户都能看到该更改。然而，让我们设想一下图 4-6 中的场景。

![](img/495492_1_En_4_Fig6_HTML.png)

图 4-6

非强一致

观察图 4-6，很难（尽管并非不可能——请参见第 3 章的“分布式事务”部分）想象这种设置能够实现强一致的情况。

注意

一致性模型有几十种。在本节中，我将把它们分为三类，并对每一类进行宽泛的解释；然而，这样做会遗漏某些具体模型的一些细微差别。

## 强一致性或严格一致性

正如我们已经提到的，强一致数据是指以这样一种方式在整个系统中反映出来的数据：当数据被写入时，它按照写入的顺序对系统的所有其他部分可见。

在这种模型中，为了在整个系统中看到相同的数据视图，我们需要付出性能代价。

## 顺序一致性或因果一致性

在因果一致性中，我们不再期望在数据写入系统时立即看到它；但是，我们确实期望按照数据写入系统的顺序看到它。例如，如果我写入了三条数据 `[a, b, c]`，我希望看到它们按此顺序写入。

在这种模型中，我们获得了比强一致性更好的性能，但需要维护顺序；这意味着数据本身必须附带一个额外的有效载荷，该载荷提供了数据的依赖关系图。因此，这会增加传递的数据量，并且为了维护顺序，可能导致阻塞调用。

## 弱一致性或最终一致性

最终一致性模型允许这样一种情况：我可以写入一些数据，这些数据将在未来的某个阶段可供读取，但无法保证读取的顺序。

这是迄今为止最快的模型，但我们付出了高昂的代价，即你可能最终陷入要么无法看到已写入的数据，要么看到的数据处于非最终状态的情况；例如，设想以下客户数据：

*   客户记录：客户 ID，客户地址 ID。

*   客户地址记录：地址

在最终一致性中，我们可能会遇到地址存在但客户不存在，或者客户存在但地址不存在的情况。事实上，我们唯一能保证的是，当我们完成处理时（即最终），所有内容都会被正确创建。

就我们的目的而言，最终一致性似乎是一个极好的选择——如果网站上发布了一篇帖子，该帖子没有立即被看到并不重要，评论没有在发布的那一刻出现也不重要。

## 目标架构

我们的目标架构将优先考虑性能和可扩展性，而不是即时一致性。让我们看一下我们的目标架构图，然后讨论这在现实世界中是什么样子。

![](img/495492_1_En_4_Fig7_HTML.png)

图 4-7

目标架构

查看图 4-7 所示的图表，我们可以看到有许多客户端从系统中的数据读取和写入；然而，在写入（或用 CQRS 术语来说，命令）之后，数据被不加区分地转储到 NoSQL 数据库中。正如本章前面所述，这里本身并不一定需要 NoSQL 数据库，也不需要单独的数据库：CQRS 可以在单个数据库内工作。

一旦数据写入 NoSQL 存储，就会有一个服务负责读取该存储中的内容，并将其写入关系型数据库。

注意

你在此阶段感到强烈的似曾相识感并非偶然。我们描述的许多内容与我们在第 2 章讨论的事件溯源非常相似。然而，虽然实现细节可能相似，但设计原则是不同的；也就是说，在本章中，我们为了性能而分离读写访问，而在事件溯源中，我们是出于必要（即你不能——或者至少不应该——直接从事件流中读取）而分离它们。

你可以决定添加一个消息代理队列，作为获取数据并将其转换为关系型数据的服务的缓冲器。这允许在发现写入数据的时间比读取数据的时间长时对流程进行调整；然而，在我们的案例中，NoSQL 数据库本身可以充当队列。

最后，一旦我们以关系形式拥有了数据，我们的客户端就可以再次查询它。

## 示例

在我们的示例中，我们将使用 MongoDB 的本地实例和 SQL Server 的本地实例。实际上，这里的架构原则并不需要这些特定的数据库，因此它应该是跨平台适用的；然而，虽然 SQL 语法在大多数关系型数据库中大致通用，但 NoSQL 语法是特定于 Mongo API（或任何模拟它的东西，如 Cosmos）的。

注意

我将假设你的机器上本地安装了 SQL Server 实例和 MongoDB 实例。对这些数据库的完整解释超出了本章（和本书）的范围；但是，MongoDB 可以在这里找到：[`www.mongodb.com/`](http://www.mongodb.com/)，SQL Server 在这里：[`www.microsoft.com/en-gb/sql-server/sql-server-downloads`](http://www.microsoft.com/en-gb/sql-server/sql-server-downloads)。

虽然我们不需要为 Mongo 创建模式，但我们需要为 SQL Server 创建一个模式。

### 创建架构

清单 4-1 应在 SQL Server 中创建一个适用于本示例的架构。

```sql
CREATE TABLE [dbo].Post NULL,
WorkoutDate datetime NULL,
Id uniqueidentifier DEFAULT NEWSEQUENTIALID(),
PRIMARY KEY (Id)
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
CREATE TABLE [dbo].Comment NULL,
PostId uniqueidentifier,
Id uniqueidentifier DEFAULT NEWSEQUENTIALID(),
PRIMARY KEY (Id),
FOREIGN KEY (PostId) REFERENCES dbo.Post(Id)
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
```

清单 4-1

创建架构

注意

使用顺序 GUID 相比使用标准整数索引表有一些优势；但据我所知，这是 SQL Server 独有的变量类型。如果你决定使用其他关系数据库管理系统，只需将其替换为整数即可。

观察我们的目标架构，它仅包含两个概念部分（不包括数据库）：客户端和流程数据服务。

### 更新数据库

在决定如何更新数据库时，需要考虑一些架构决策。

#### 直接更新数据库的本地版本

此方法将 Mongo 实例用作本地缓存——Mongo 实例可以直接安装在客户端机器上，客户端可以直接写入该实例。

与任何架构决策一样，安全性也应纳入考量。此处的安全模型是：托管网站的机器同时也托管 MongoDB 安装，因此可通过防火墙进行保护；但在某个阶段，应用程序需要将该信息传输到我们正在读取的关系存储中。这可能导致需要围绕服务器和云提供商做出决策，以使此过渡更轻松、更便宜、更安全。

此场景在客户端为网站的情况下效果良好；网站的服务器端可以直接写入 MongoDB。其优势在于写入速度大幅提升；但这也将客户端与数据库技术直接耦合。

注意

关于为何应抽象化数据库访问的典型示例是：你可能希望更换数据库提供商。虽然这通常是一种良好实践（例如，用于测试），但你真正更换数据库提供商的可能性非常低。

使用本地 Mongo 实例的方法在以下情况下会失效：例如，你的客户端是桌面客户端。在这种情况下，在所有安装应用程序的位置安装 Mongo 实例并不可行；对于移动应用程序也是如此——此时，这不仅不切实际，而且不可能实现。

注意

虽然在每个客户端上安装 Mongo 并不可行，但还有其他数据库和缓存技术可以实现这一点。在第 6 章中，我们将讨论此类场景。

在我们的具体案例中，调用 Web 服务来更新数据库似乎更为合理。

#### 调用 Web 服务更新数据库

调用 Web 服务是在数据访问层之上提供抽象层的绝佳方式，同时也意味着你可以处理客户端和数据不在同一位置的情况。

注意

在此上下文中，“客户端”一词用于指代使用服务的任何进程或进程集。在我们的案例中，客户端可能是一个网站；但“客户端”一词存在重载，因为网站中在用户机器上运行的部分也称为“客户端”。

由于你使用某种形式的基于令牌的身份验证来保护 Web 服务，因此你不太可能遇到与直接更新 MongoDB 相同的安全问题。

我们的用例要求用户能够从移动设备更新数据，因此我们别无选择，只能将更新封装在 Web 服务中。

### 检查数据

在以下部分中，我们将对数据进行写入和读取操作。为了验证操作是否正确执行，我们需要查看数据。有多种选择；但对于 SQL Server，我建议下载 SQL Server Management Studio (SSMS)，对于 Mongo，则建议下载 MongoDB Compass。

```
SELECT p.*,
(SELECT COUNT(1)
FROM Comment c
WHERE c.PostId = p.Id) as "Comment Count"
FROM Post p
```
清单 4-2
检查帖子和评论

清单 4-2 提供了一个 SQL 脚本，该脚本将显示帖子及其旁边的评论数量。这将在后续步骤中非常有用。

与之前的章节一样，所有代码都可以在以下 GitHub 仓库中找到：

[`https://github.com/Apress/software-architecture-by-example`](https://github.com/Apress/software-architecture-by-example)

### Web 服务

由于我们需要一个 Web 服务，第一步是创建一个 Web 服务来封装数据库更新调用。

*附录 A* 涵盖了在 .Net 中创建 API 的详细细节——因此，此处我们仅列出 API 创建完成后的更改（本质上，是在默认 API 项目创建完成后）。

![](img/495492_1_En_4_Fig8_HTML.jpg)

图 4-8

更新服务

如图 4-8 所示，此项目中有两个控制器；我们先来看一下 `PostController.cs`。

```
[ApiController]
[Route("[controller]")]
public class PostController : ControllerBase
{
    private readonly IMongoDBWrapper _mongoDBWrapper;
    public PostController(IMongoDBWrapper mongoDBWrapper)
    {
        _mongoDBWrapper = mongoDBWrapper;
    }
    [HttpPost]
    public async Task Create() =>
        await _mongoDBWrapper.CreatePost(DateTime.Now, $"test post {DateTime.Now}");
}
```
清单 4-3
`PostController.cs`

如你所见，这个类非常简单。然而，我们使用了一个包装类（`MongoDBWrapper`），它提供了 `CreatePost` 方法。我们稍后会介绍那个辅助项目，但首先，让我们看看清单 4-4 中用于评论更新的代码。

```
[ApiController]
[Route("[controller]")]
public class CommentController : ControllerBase
{
    private readonly IMongoDBWrapper _mongoDBWrapper;
    public CommentController(IMongoDBWrapper mongoDBWrapper)
    {
        _mongoDBWrapper = mongoDBWrapper;
    }
    [HttpPost]
    public async Task Create(string postId) =>
        await _mongoDBWrapper.CreateComment($"test comment {DateTime.Now}", postId);
}
```
清单 4-4
`CommentController.cs`

在讨论包装器本身之前，让我们看看它如何在 Asp.Net DI 容器中注册（清单 4-5）。

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers();
    services.AddSwaggerGen(c =>
    {
        c.SwaggerDoc("v1", new OpenApiInfo { Title = "SocialMedia.UpdateService", Version = "v1" });
    });
    services.AddSingleton<IMongoDBWrapper, MongoDBWrapper>();
}
```
清单 4-5
`Startup.cs`

现在，让我们讨论如何访问 MongoDB 以更新它——剧透：这基本上就是填充我们之前使用过的方法。

### 访问 MongoDB

为了访问 MongoDB，我们将创建一个包装项目。

注意

`包装器`或`代理`项目或类，本质上是一种将自身与第三方隔离的方式。其理念是你的代码调用包装器，而包装器再调用第三方。这带来了诸多优势：如果第三方对某个方法做出了破坏性更改，你只需在一个地方修改交互逻辑；此外，你可以为了测试目的，在自己的项目中控制抽象层；最后，你还能有一个统一的地方来记录和调试与第三方交互相关的问题。

![](img/495492_1_En_4_Fig9_HTML.jpg)

图 4-9

MongoDBWrapper 项目

如图 4-9 所示，我们有一个非常简单的项目，包含一个接口和一个实现类。

注意

从代码中可以看到，MongoDB 的位置和数据库名称是硬编码的——这样做部分是为了简化示例，同时也是为了可读性。这些值不应存储在代码中。

清单 4-6 展示了 `CreateComment` 和 `CreatePost` 方法。

```
public class MongoDBWrapper : IMongoDBWrapper
{
    readonly IMongoDatabase _db;
    public MongoDBWrapper()
    {
        var dbClient = new MongoClient("mongodb://localhost:27017");
        _db = dbClient.GetDatabase("SocialMedia");
    }
    public async Task<string> CreateComment(string comment, string postId)
    {
        var newComment = new Comment()
        {
            PostId = postId,
            Text = comment
        };
        var collection = _db.GetCollection<Comment>("Comments");
        await collection.InsertOneAsync(newComment);
        return newComment.Id.ToString();
    }
    public async Task<string> CreatePost(DateTime workoutDate, string comment)
    {
        var newPost = new Post()
        {
            WorkoutDate = workoutDate,
            Text = comment
        };
        var collection = _db.GetCollection<Post>("Posts");
        await collection.InsertOneAsync(newPost);
        return newPost.Id.ToString();
    }
}
```
清单 4-6
`MongoDBWrapper.cs`

我将这两个方法一起列在清单 4-6 中，因为它们本质上做的是同一件事——首先，它们用适当的值实例化一个对象（例如 `Comment` 或 `Post`）。接着，我们从 Mongo 获取一个类型化集合；也就是说，我们向数据库请求一个 Posts 或 Comments 的集合；然后，一旦获取到集合，我们就向其中添加数据并返回 ID。

我们还需要一些方法来返回下一个 `Post` 和下一个 `Comment`。清单 4-7 展示了这些方法。

```
public async Task<Post> GetNextPost()
{
    var collection = _db.GetCollection<Post>("Posts");
    var result = await collection.FindOneAndDeleteAsync(a => true);
    return result;
}
public async Task<Comment> GetNextComment(string postId)
{
    var collection = _db.GetCollection<Comment>("Comments");
    var result = await collection.FindOneAndDeleteAsync(a => a.PostId == postId);
    return result;
}
```
清单 4-7
`MongoDBWrapper.cs`

在清单 4-7 中，我们可以看到，我们首先像之前一样使用 `GetCollection` 方法返回集合；然后，我们不再执行插入操作，而是调用 `FindOneAndDeleteAsync`；该方法会根据提供的条件找到第一条记录，返回该记录，然后将其删除（这样我们就不会重复读取该记录）。

注意

本质上，有两种方式可以这样处理数据，它们各有利弊。我们这里使用的方式是先读取并删除记录，然后将该记录写入另一个位置；这样做的缺点是，如果系统在两个过程之间崩溃，记录可能会丢失。另一种方式是先读取记录，然后将其写入目标系统，最后再从源系统中删除；这样做的好处是不会丢失数据，但缺点是速度较慢——在某些情况下，会慢得多。

接下来我们需要做的是创建我们的客户端应用程序。

### 客户端

在本示例中，客户端应用程序将只是一个控制台应用程序。我们基本上会调用 Web 服务——正如我们之前讨论过的，考虑到所需的部署模型，我们在这方面几乎没有选择。

清单 4-8 展示了应用程序的菜单。

```
static async Task Main(string[] args)
{
while (true)
{
Console.WriteLine("Choose action");
Console.WriteLine("1: Create Post");
Console.WriteLine("2: Comment on Post");
Console.WriteLine("3: Create Post and Comment");
Console.WriteLine("4: Small Bulk Test");
Console.WriteLine("5: Large Bulk Test");
Console.WriteLine("0: Exit");
var result = Console.ReadKey();
switch (result.Key)
{
case ConsoleKey.D1:
await CreatePost();
break;
case ConsoleKey.D2:
await CreateComment();
break;
case ConsoleKey.D3:
var postId = await CreateSinglePost();
await CreateComment(postId);
break;
case ConsoleKey.D4:
for (int i = 1; i <= 100; i++)
{
await CreatePost();
await CreateComment();
}
break;
case ConsoleKey.D5:
for (int i = 1; i <= 100; i++)
{
Console.WriteLine($"Processing batch {i}");
for (int j = 1; j <= 100; j++)
{
await CreatePost();
await CreateComment();
}
await Task.Delay(20);
}
break;
case ConsoleKey.D0:
return;
}
}
}
```

`Listing 4-8 Program.cs`

这里的代码相当多，但都非常简单：我们显示菜单，然后响应按键。选项 1 和 2 创建单个 `Post` 或 `Comment`；选项 3 创建一个 `Post`，然后为该 `Post` 创建一个 `Comment`；选项 4 和 5 用于测试负载，它们会创建大量帖子和评论。

在清单 4-9 中，我们可以看到 `CreateSinglePost` 方法。

```
private static async Task CreateSinglePost()
{
var httpClient = HttpClientFactory.Create();
var httpContent = new StringContent("");
var result = await httpClient.PostAsync("https://localhost:44388/Post", httpContent);
Debug.Assert(result.IsSuccessStatusCode);
return result.Content.ToString();
}
```

`Listing 4-9 Program.cs`

我们在这里做的第一件事是使用 `HttpClientFactory` 创建一个 `HttpClient` 对象。`HttpClient` 对象允许我们在应用程序外部进行 HTTP 调用。

> **注意**
> 与直接实例化 `HttpClient` 相比，`HttpClientFactory` 提供了几个优势；但最重要的是，它可以防止*套接字耗尽*：问题在于，当一个 `HttpClient` 被释放时，底层套接字需要额外的时间才能被释放；使用工厂模式意味着可以重用同一个 `HttpClient` 实例。

之后，我们调用 `PostAsync` 来调用控制器的 `HttpPost` 方法。

> **注意**
> 你可能会注意到一个 `Debug.Assert()` 调用。这是一种机制，用于确保在开发过程中，你的代码满足某些条件；如果不满足，代码将会中断（本质上，它起到条件断点的作用）。

`CreateComment` 是一个几乎相同的方法，如清单 4-10 所示。

```
private static async Task CreateComment(string postId = null)
{
if (postId == null) postId = _posts.GetRandom();
var httpClient = HttpClientFactory.Create();
var httpContent = new StringContent(postId);
var result = await httpClient.PostAsync("https://localhost:44388/Comment", httpContent);
Debug.Assert(result.IsSuccessStatusCode);
}
```

`Listing 4-10 Program.cs`

从清单 4-10 的代码中，我们可以看到唯一真正的区别是 `CreateComment` 方法接受一个参数，并将其传递给 `/comment` 端点。此外，`CreateComment` 不返回值，而 `CreateSinglePost` 会返回值；你会注意到，我们将这个参数视为可选的，当没有提供时，我们会随机选择一个 `Post`。

> **注意**
> 随机选取帖子的想法仅用于测试目的。显然，如果这是一个真实的系统，每条评论都会关联到它所针对的帖子。

这段代码中唯一缺失的部分是 `CreatePost` 方法，我们可以在清单 4-11 中看到该方法以及一个类级别的静态变量。

```
static readonly List _posts = new List();
private static async Task CreatePost()
{
var createPostResult = await CreateSinglePost();
_posts.Add(createPostResult);
}
```

`Listing 4-11 Program.cs`

清单 4-11 显示，当创建一个帖子时，我们会将该帖子添加到一个内存中的帖子列表中。

最后一块拼图是离线处理过程，它从 MongoDB 读取数据，并将这些信息写入 SQL Server。

### 数据处理服务

`ProcessDataService` 是一个非常简单的控制台应用程序。

![img/495492_1_En_4_Fig10_HTML.jpg](img/495492_1_En_4_Fig10_HTML.jpg)

图 4-10 `ProcessDataService`

如图 4-10 所示，`ProcessDataService` 只有一个代码文件。实际上，它只包含三个方法；清单 4-12 展示了 `Main` 方法。

```
static async Task Main(string[] args)
{
using var connection = new SqlConnection(@"Data Source=.\SQLEXPRESS;Initial Catalog=SocialMedia;Integrated Security=True;");
connection.Open();
await ReadPosts(connection, new MongoDBWrapper());
}
```

`Listing 4-12 Program.cs`

正如我们所看到的，这里所做的只是建立一个 SQL Server 连接，创建一个 `MongoDBWrapper` 实例，并将两者传递到一个单独的方法 `ReadPosts` 中。

清单 4-13 展示了 `ReadPosts` 方法。

```
private static async Task ReadPosts(SqlConnection connection, MongoDBWrapper wrapper)
{
    while (true)
    {
        // 从 Mongo 读取
        var nextPost = await wrapper.GetNextPost();
        if (nextPost == null) break;
        Console.WriteLine($"ReadPosts: 读取 {nextPost.Id}");
        using var transaction = connection.BeginTransaction();
        // 写入 Sql Server
        string sql = "DECLARE @newRecord table(newId uniqueidentifier); "
            + "INSERT INTO Post "
            + "(Text, WorkoutDate) "
            + "OUTPUT INSERTED.Id INTO @newRecord "
            + "VALUES "
            + "(@text, @workoutDate) "
            + "SELECT CONVERT(nvarchar(50), newId) FROM @newRecord";
        var result = await connection.QueryAsync(sql,
            new { text = nextPost.Text, workoutDate = nextPost.WorkoutDate },
            transaction);
        // 获取帖子的所有评论
        await ReadComments(transaction, connection,
            result.Single(), nextPost.Id.ToString(), wrapper);
        transaction.Commit();
    }
    Console.WriteLine("ReadPosts: 结束");
}
```

在清单 4-13 中，我们可以看到 `ReadPosts` 方法是一个循环，只有在 `GetNextPost` 返回 `null` 时才会退出；也就是说，当没有更多可用帖子时。随后，会建立一个事务（关于事务的更多讨论，请参见第 3 章）。然后我们将帖子插入到 SQL 表中，接着调用 `ReadComments`（参见清单 4-14）。之后，我们提交事务。

> **注意**
> 值得注意的是，正如我们之前所说，如果事务失败且代码崩溃，从 Mongo 数据库读取的帖子将会丢失；在我们的场景中，我们决定可以接受这种数据丢失；然而，许多系统无法容忍任何形式的数据丢失。

```
private static async Task ReadComments(SqlTransaction transaction, SqlConnection connection,
    string postId, string filterPostId, IMongoDBWrapper wrapper)
{
    while (true)
    {
        // 从 Mongo 读取
        var nextComment = await wrapper.GetNextComment(filterPostId);
        if (nextComment == null) break;
        // 写入 Sql Server
        string sql = "INSERT INTO Comment "
            + "(Text, PostId) "
            + "VALUES "
            + "(@text, @postId)";
        var result = await connection.ExecuteAsync(sql,
            new { text = nextComment.Text, postId = postId },
            transaction);
    }
}
```

清单 4-14 中的 `ReadComments` 方法与我们之前看到的 `ReadPosts` 方法非常相似；我们从 Mongo 数据库读取评论，并尝试将它们插入到关系数据库中；我们使用同一个事务来完成此操作，这意味着帖子和评论要么一起写入，要么都不写入。

> **注意**
> 正如我们所说，事务在第 3 章中有更详细的介绍；然而，事务，或者至少是跨越多个操作的事务，并不总是一件好事。如果发生系统错误，拥有不带 `Comment` 的 `Post` 可能仍有价值；放弃这个事务肯定会提高吞吐量。

图 4-11 显示了已从 MongoDB 传输到关系数据库的数据。

![图 4-11](img/495492_1_En_4_Fig11_HTML.jpg)

图 4-11 SQL Server 数据

## 总结

在本章中，我们重点讨论了可扩展性，并为此付出了高昂的代价。这里讨论的扩展规模远远超出了普通系统需要处理的范围——在许多情况下，像这样的 CQRS 系统会显得大材小用，只会增加复杂性。然而，如果在合适的时机使用，它可以帮助你扩展系统：尤其是在即时一致性不是限制因素的情况下。

在本章中，我们还介绍了将 NoSQL 数据库用作一种数据转储的方式。这是使用 CQRS 的另一种视角，即你可以允许客户离开交互点（销售、购买或其他操作），只保留原始事务以便稍后处理。然后，你可以在之后的时间里对这些数据进行任何你选择的处理。这个特定方面更关注性能（或者至少是感知性能），而非可扩展性——尽管它与两者都有关。

如果我们回到现在熟悉的技巧，想象一个现实场景中的销售（例如），将事务写入 SQL 关系数据库，就好比在客户面前拿出总分类账，录入他们的交易，核对增值税和其他账户。显然，计算机做这些事情很快，所以你也许可以在他们等待时完成这些操作，但如果你发现结账过程需要几秒钟，而不是几毫秒，那么也许是时候重新考虑你到底让客户在等待什么了。