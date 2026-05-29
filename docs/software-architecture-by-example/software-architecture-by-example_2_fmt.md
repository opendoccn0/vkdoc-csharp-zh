# 2. 收银台问题

现金正逐渐成为一个过时的概念。许多人即使支付小额款项，也使用银行卡甚至手机。公司总体上并未因现金销售下降而错失良机；现金存在安全风险——它可能被组织外部和内部人员盗窃；现金可能被伪造；而且，无论你的检查多么严格，最终你都会发现至少接受了一些假币。尽管如此，现金仍被广泛使用，因此必须对其进行管理和核算。

如果你的客户使用信用卡、借记卡甚至支票支付账单，交易会自动记录；然而，在轮班结束时，收银台出现小额差额并非不可想象。在繁忙的商店或餐厅，20 英镑的钞票很容易被误认为是 10 英镑；人们从钱箱里借零钱却没有正确记录，诸如此类，不一而足。

![](img/495492_1_En_2_Figa_HTML.jpg)

在本章中，我们将讨论解决这个看似简单问题的一些方法。

## 背景

***EZ Bolts*** 是一家大型 DIY 连锁店。他们委托我们为其设计一套新的收银系统。目前，他们在全球拥有 200 家门店，通常是销售基础 DIY 产品的小型店铺：从手动工具（如锤子和螺丝刀）到大型设备（如角磨机、曲线锯和电钻）一应俱全。

该连锁店在过去几年中收购了几家较小的连锁店和个体店铺，但它们都在运行不同的系统，因此主要需求是将所有系统整合为一个统一的系统。他们约 80% 的销售额仍以现金形式完成。

在与总经理交谈后，他抱怨说，他最大的问题是，要么有些销售没有被录入现有的结账系统，要么录入有误；然而，现有的系统（主要是手动的）无法提供任何关于可能发生情况的线索。

## 需求

与上一章一样，我们首先应考虑，为了满足需求，我们必须具备的绝对最低限度是什么。在本例中，需求是全新的。在与客户讨论后，我们确定了以下最低可行产品（MVP）：

*   记录所有门店的现金交易。

*   能够查看单个收银机的余额。

*   能够查看整个门店网络的当前现金余额。

*   交易审计。

让我们思考一下如何向客户提供这些功能。

### 可选方案

尽管这些需求表面上相对简单，但我们处理的是金融交易，这意味着我们在某些方面受到限制；例如，假设我们的收银系统由下表支持：

| 收银机编号 | 余额 |
| --- | --- |
| 001 | 254.76 |
| 002 | 1,239.45 |
| 003 | 68.91 |

现在，假设一位顾客回到其中一家店铺，想要退货。你查看了一下商品；假设这是一把锤子：价格标签上写着 25.50 英镑；然而，顾客声称上周他们为这把锤子支付了 30.00 英镑。他们来到的是 *001* 号收银台，那么你如何知道当时向顾客收取了多少钱呢？

和之前一样，让我们考虑手动方案，希望解决方案会自行显现。

### 手动流程

手动流程有非常完善的文档记录：簿记比计算机早出现数千年。

注意

鉴于这是一个收银系统，我们将讨论使用单式记账法。对会计系统的解释，或单式记账法与复式记账法的比较，远远超出了本书的范围。

对于我们的手动系统，可以想象整个系统基本上记录在一张纸上。当有人进入店铺购买商品时，店主收下钱，然后记下刚刚售出的商品，例如：

| 2020-10-01 | 锤子 | 30.00 英镑 |

在一天或一周结束时，店主可能会浏览页面并加总这些数字；让我们看看可能是什么样子：

| 2020-10-01 | 1 × 锤子 | 30.00 英镑 |
| 2020-10-01 | 1 × 飞利浦螺丝刀 (PH3) | 15.35 英镑 |
| 2020-10-01 | 1 × 套筒扳手套装 (14 件套 1/4 英寸) | 20.02 英镑 |
| 2020-10-02 | 2 × 合页 (镀锌钢 – 75×49×1.4) | 1.54 英镑 |
| 2020-10-03 | 2 × 钉子 (70×2.65 – 500 克袋装) | 6.10 英镑 |
| 2020-10-03 | 总计 | 73.01 英镑 |

我们并没有赚大钱，但这就是单式记账法的基础：你只需记下交易发生时你卖出或买入了什么，以及金额是多少。

注意

这里值得指出的是，虽然我们被要求创建一个收银系统，但并未被要求创建一个会计系统。我们的任务仅仅是记录收银机里的现金情况。

在我们查看其他需求之前，让我们先设想一下，在我们的店铺里，有一名员工是不诚实的。归根结底，如果你雇佣了一个不诚实的人，你能采取的保护措施是有限的；但让我们花点时间看看他们可能做哪些事情：

*   他们可能收下商品的钱，但不记录交易，也从不把钱放进收银机。

*   他们可能篡改现有记录，使得看起来收到的钱比预期的少，然后自己私吞差额。

*   他们可能添加并未发生的退款——同样，自己私吞差额。

其中一些威胁可以通过库存盘点以及让员工在录入的记录上署名来缓解；显然，一个不诚实的人可能会认为，在这样的记录上署上自己的真名并不符合他们的最佳利益。

我并不是想暗示在 DIY 商店工作的人中不诚实行为很普遍，或者在任何行业中尤其如此；但如果你会锁好你的汽车和家门，那么如果可行的话，你大概也会认为防范不诚实行为是明智之举。让我们在调查系统的其他方面时牢记这一点。

不过，我们这里还有另一个需求：我们需要查看所有门店的现金余额。为了实现这一点，我们可以建立某种形式的中央分类账。让我们模拟一下这个场景：

| 2020-10-01 | 贝辛斯托克 | 1 × 锤子 | 30.00 英镑 |

1.  顾客进入贝辛斯托克的一家门店，购买了一把锤子；他支付了 30.00 英镑并带走了商品。

2.  店主像之前一样记录交易，同时也打电话给曼彻斯特的总部，告知他们这笔交易。

3.  在总部，接电话的人将交易记录在另一张纸条上，如下所示：

这看起来可行，但如果记录出现不同步的情况怎么办？假设曼彻斯特的电话占线，或者另一家门店被错误地记录为贝辛斯托克。

我们这里需要的是一个单一事实来源；因此，也许收银员不是自己在分类账上记录交易，而是简单地将产品、金额和日期写在便利贴上。然后，定期有人通过电话将这些信息报给总部。这样，本地就没有分类账了，所以当我们想要查询余额时，我们会打电话给曼彻斯特，请他们提供一份。

这个过程听起来确实有些古怪——这很好地表明可能需要一个自动化系统（或者说明这个系统本身就不对）。

事实上，如果我们要将信息存储在多个位置，那么实际上只有两种选择：要么像上面那样，将信息“运送”到“主”存储库；要么采用某种形式的对账。让我们想象一下对账可能是什么样子。

店主记录销售情况，然后像之前一样通过电话报告给总部；但现在，在一天结束时，他会打电话给总部，逐一核对所记录的交易；当出现冲突时，每次都必须决定哪条记录是正确的。

同样，在讨论如何使用自动化系统处理这个问题时，请记住这一点；但在那之前，我们只说明一点：与第 1 章中因数据量过大而完全无法进行人工处理的情况不同，这里的人工解决方案**并非**完全不可行。诚然，它会耗费时间、容易出错，并可能让企业面临少量欺诈风险，但它绝对*可以*做到。

作为一名架构师，如果你受雇设计这样一个系统，你有责任指出实现该系统最快、最便宜的方法，而在这个案例中，那就是人工系统。人工系统的缺点也（大致）是可量化的；例如，人工系统更耗时；让我们快速估算一下这涉及多少额外的人工工时——记录交易的时间、电话报告交易的时间、总部人员处理的时间等等。一旦我们有了这些数据，就可以将其转化为成本；这就是不实施该系统的成本，它可能远低于实施该系统的成本。

此外，人工系统也不必完全依赖人工；共享的 Excel 电子表格或 Google Docs 可以解决人工系统带来的一些问题。

为了本章的目的，我们将继续基于这样一个前提：由于已概述的原因，人工系统是不可接受的。

## 目标架构

到目前为止，在本章中，我们已经确立了一些明确的目标：我们需要一个系统，能够记录所有门店的现金交易，提供查看这些交易的能力，审计这些交易，并且能够提供整个企业或单个门店的现金余额。

在上一节中，我们讨论了以粗略方式存储信息（例如每个门店或收银机的余额）是不可行的，因为它无法提供足够的审计能力；那么现在让我们讨论如何提供审计能力。

### 审计

为了便于说明，我们将讨论这在通过 Web 应用程序提交的销售订单文档中可能是什么样子。稍后我会解释为什么转向这个例子，并将其与我们具体的案例研究联系起来。

审计任何系统基本上有两种方式，它们与现实生活中的审计方式相关：如果你收到一份订单并保留订单文档，这本身就是一种审计；第二种选择是在收到订单后单独记录。从这些选项来看，保留原始文档的概念直观上似乎是更好的选择，因为你可以回溯客户看到的内容，并保留原始上下文。你还可以降低在记录交易过程中出错的风险。

这一原则同样适用于计算机系统。当订单下达时，它通常以 JSON 或 XML 文档的形式从客户端发送到服务器（最近 XML 已不再流行，为简单起见，我们将重点放在 JSON 上）。

![](img/495492_1_En_2_Fig1_HTML.png)

图 2-1

典型审计

如图 2-1 所示，大多数系统采用的方法是：当收到订单（或任何文档）时，将数据转换为关系结构并存储在数据库中。这在大多数情况下运行良好；然而，我们应该承认，这种方法几乎肯定会丢失数据；至少，数据会与客户输入的内容有所不同。让我们看看这是如何发生的。

想象一下，客户看到了如图 2-2 所示的屏幕。

![](img/495492_1_En_2_Fig2_HTML.png)

图 2-2

用户销售订单视图

用户已下达此订单，屏幕上的字段已转换为 JSON 文档。

```json
{
"ProductCode": "HAMMER",
"UnitPrice": "15.50",
"CustomerName": "E. John Smithson"
}
```

清单 2-1
销售订单的 JSON 表示

在清单 2-1 中，我们可以看到屏幕内容已正确且忠实地反映在发送给服务的消息中。现在，让我们考虑一下存储此信息的关系数据库可能是什么样子（我们将使用 SQL Server）：

| `Field Name` | `Type` |
| --- | --- |
| `ProductCode` | `VARCHAR(30)` |
| `UnitPrice` | `DECIMAL` |
| `CustomerFirstName` | `VARCHAR(30)` |
| `CustomerLastName` | `VARCHAR(30)` |

这看起来并非不合理的表设计；也许客户字段会被分离到自己的表中，但为了说明我反复强调的观点（我相信你已经猜到了），它们仍保留在这里：是谁下了这个订单？

输入的客户名称并不完全适合我们可用的字段。你可能会建议我们将“E. John”存储为名字，也许在这个案例中这足够了；但你已经*更改*了数据，并且丢失了其*上下文*。事实上，我们*设计*了一个会丢失数据的系统。我可以通过列举某些文化中姓氏在名字之前、姓氏带连字符或人们有两个姓氏的例子来进一步强调这一点。

如果这是我们的审计，那么我们能坦然地对客户说锤子的价格是 15.5，但我们更改了一些字段吗？`ProductCode` 字段的限制是 30 个字符，那么如果（由于糟糕的系统设计）我们返回的产品代码超过这个长度呢？

让我们继续接受这样的观点：在这种情况下，存储原始文档是好的，因为它更接近客户在屏幕上看到的内容。然而，在我们的系统中，客户永远不会看到这些信息；只有员工会看到。嗯，我之所以从客户可见的销售订单开始，是为了说明我们正在篡改信息。

让我们回到之前讨论过的对账问题。资金已经易手，我们需要一份当时发生情况的准确记录。假设在我们之前的例子中，负责解析 JSON 文档数据以在表中创建记录的例程存在一个 bug：不知何故，它没有将 `15.5` 录入成本，而是录入了 `£15.5`（并且用户界面允许了这种输入）。在这种情况下，很可能发生以下三种情况之一：

1.  系统静默失败，完全没有留下任何交易记录——**这是迄今为止最糟糕的结果**。

2.  系统失败，但仅遗漏了成本。

3.  系统崩溃，收银员必须在顾客等待时处理问题——尽管结果同样糟糕，但总比其他选项要好。

现在，想象一下，我们不再尝试解析数据，而是原封不动地接受它。顾客现在可以离开商店，而我们已经记录了这笔交易。我们可能无法解析它或进行汇总，但我们拥有这份文档，因此没有数据丢失，顾客也意识不到出了问题。

更进一步，如果我们接受整个文档并存储该信息，那么为什么我们不使用这些未经篡改的信息作为整个系统的源信息呢？

### 事件溯源

事件溯源是指，一个系统的当前状态仅仅是自该系统创建以来所有发生事件的累积。你可能熟悉的一个事件溯源系统的绝佳例子是棋盘。^(¹)

![棋盘（来源：John Pablok）](img/495492_1_En_2_Fig3_HTML.jpg)

图 2-3

棋盘（来源：John Pablok）

图 2-3 展示了^(²)棋盘的初始状态；现在让我们考虑一个自此刻起已经发生变化的棋盘。

![棋盘状态已改变](img/495492_1_En_2_Fig4_HTML.jpg)

图 2-4

棋盘状态已改变

图 2-4 展示了同一棋盘处于改变后的状态。对于不熟悉国际象棋规则的人来说，棋盘从图 2-3 变化到图 2-4 实际上有很多种方式。当你下棋时，棋局会按以下方式记录：

1.  d2 d4

2.  d7 d5

    **注意** 棋盘有坐标，从左下角的 A1 开始，到右上角的 H8 结束——坐标对应棋盘上棋子的位置。除非你有兴趣学习国际象棋，否则这些信息可能就足够了（如果你有兴趣，那已经远远超出了本书的讨论范围）。

这里的重点是，棋盘从初始状态移动到当前状态的方式不止一种；然而，通过记录发生的***事件***，我们可以重新创建状态；但不仅如此：我们可以在游戏过程中的任何时刻重新创建状态。这就是**事件溯源**背后的原理：你记录系统中发生的一切，从而能够**从这些事件中**重新创建系统。

同样的道理也适用于我们的收银台系统。让我们设想以下一系列交易：

1.  向 001 号收银台存入 100.00

2.  从 001 号收银台售出产品代码“HAMMER”，金额 15.50

3.  向 002 号收银台存入 100.00

4.  从 001 号收银台售出产品代码“PHSCREW13”，金额 14.21

5.  从 002 号收银台售出产品代码“HAMMER”，金额 15.50

001 号收银台的余额应为 129.71。系统的当前***状态***取决于创建它的事件；然而，根据你的需求，该***状态***可以以任何合理的方式呈现。这意味着我们可以拥有一个针对 001 号收银台的视图、一个针对 002 号收银台的视图，或者一个跨所有收银台的视图。

#### 不可变事件

认识到这些事件是（并且必须是）不可变的这一点很重要，部分原因是，在这个特定系统中更改事件将构成欺诈，但也因为如果事件可能发生变化，你就无法将它们用作源。让我们考虑一下，如果我们能够更改一个事件，会有什么后果。沿用上一节的事件，让我们修改第 3 行：

1.  向 001 号收银台存入 100.00

2.  从 001 号收银台售出产品代码“HAMMER”，金额 15.50

3.  向 002 号收银台存入 90.00

4.  从 001 号收银台售出产品代码“PHSCREW13”，金额 14.21

5.  从 002 号收银台售出产品代码“HAMMER”，金额 15.50

002 号收银台的余额应为 £84.50，但现在系统认为它是 £74.50。从技术上讲，这意味着任何当前已构建的现有系统现在都会与数据不一致；如果你重建状态，数据就会改变。

**注意**

在诸如此类的金融系统中，更改过去的事件，即使技术上可行，也会留下指向无效条目的线索。那笔 £100 的存款并非凭空而来，因此该存款会在多个地方，甚至可能在多个系统中被记录。

话虽如此，想象一下你犯了一个错误——你为锤子输入的不是 15.50，而是误输入了 115.50。

#### 如何更改不可变事件

实际上，有两种方法；然而，它们都遵循一个原则：添加一个新事件来纠正旧事件。第一种解决方案是添加一个新事件来*纠正*上一个事件。让我们以锤子销售金额错误的情况为例：

1.  向 001 号收银台存入 100.00

2.  从 001 号收银台售出产品代码“HAMMER”，金额 15.50

3.  向 002 号收银台存入 90.00

4.  从 001 号收银台售出产品代码“PHSCREW13”，金额 14.21

5.  从 002 号收银台售出产品代码“HAMMER”，金额 115.50

纠正此问题的方法是简单地添加另一个事件：

1.  向 001 号收银台存入 100.00

2.  从 001 号收银台售出产品代码“HAMMER”，金额 15.50

3.  向 002 号收银台存入 90.00

4.  从 001 号收银台售出产品代码“PHSCREW13”，金额 14.21

5.  从 002 号收银台售出产品代码“HAMMER”，金额 115.50

6.  对 002 号收银台调整 -100.00

通常，这并不被认为是最佳实践，仅仅因为它更复杂，因此所发生的情况不那么明显。此外，如果我们使用的是复式记账系统，撤销这笔交易将极其复杂。

**注意**

在复式记账系统中，交易会记录在多个账户中；例如，在英国（至少在撰写本文时），交易的 20% 会进入增值税账户。按额外 100 中包含的增值税金额来减少这个数额，至少会很复杂，但更重要的是，会使账簿处于不清晰的状态。

第二种，也是迄今为止更优选的选项，是通过冲销来撤销整个交易，这意味着我们实际上需要添加两笔交易，例如：

1.  向 001 号收银台存入 100.00

2.  从 001 号收银台售出产品代码“HAMMER”，金额 15.50

3.  向 002 号收银台存入 90.00

4.  从 001 号收银台售出产品代码“PHSCREW13”，金额 14.21

5.  从 002 号收银台售出产品代码“HAMMER”，金额 115.50

6.  从 002 号收银台退款产品代码“HAMMER”，金额 -115.50

7.  从 002 号收银台售出产品代码“HAMMER”，金额 15.50

这样清晰得多，因为我们现在可以确切地看到发生了什么以及为什么。

在我们的案例中，在运行这个收银台系统几年后，我们可能会发现数据量变得非常大。在这种情况下，从头开始读取每一个事件可能不再实际；接下来我们将讨论**投影**和**快照**的概念，以及它们如何帮助缓解这个问题。

#### 投影与快照

投影的概念很简单，即我们以特定方式呈现事件数据。这里的关键（几乎也是唯一）规则是：我们不能改变底层事件。这意味着我们可以基于收银台构建一个投影，用于显示收银机的余额。我们可以在每天开始时拍摄一张快照：相当于一个累计总额。然后，我们可以应用快照之后发生的事件，来获取最新的数据视图。

让我们看看现实中的投影可能是什么样子：

1.  2021-05-01：向收银机 001 存入 100.00
2.  2021-05-01：从收银机 001 售出产品代码“HAMMER”，金额 15.50
3.  2021-05-01：向收银机 002 存入 90.00
4.  2021-05-01：从收银机 001 售出产品代码“PHSCREW13”，金额 14.21
5.  2021-05-01：从收银机 002 售出产品代码“HAMMER”，金额 115.50
6.  2021-05-01：从收银机 002 退货产品代码“HAMMER”，金额 -115.50
7.  2021-05-01：从收银机 002 售出产品代码“HAMMER”，金额 15.50
8.  2021-05-01：收银机 001 总计 – 129.71
9.  2021-05-01：收银机 002 总计 – 105.50

如你所见，历史记录看起来和我们之前看到的一样，但第 8 项和第 9 项代表了当天的总计。

因此，这两个概念的区别在于：投影是我们所拥有事件的一种特定视图；例如，我们可能想查看售出锤子数量的投影——数据本身不变，我们只是看到了它的一个特定视图。而快照本质上是该投影在某个特定时间点的版本。

在事件溯源中使用快照的原因，与现实中使用相同方法的原因完全一致：每天都要累加之前每一天的所有交易，会非常耗时。在我们的特定案例中，可能很长一段时间内都没问题——我们存储的数据非常简单，而加法运算正是计算机的强项；然而，在某个阶段，它就会开始影响性能。

其美妙之处在于，你可以随时根据需要向数据添加投影。因为我们拥有底层事件，我们实际上只是在创建这些事件的摘要表示；我们可以先为每个收银机每天创建一个投影，但六个月后，我们可能决定为所有收银机每天创建一个投影，或者为所有收银机每月创建一个投影。我们甚至可以创建一个投影，让我们看到每天中午 12 点各收银机的余额；显然，如果你只存储每个收银机的当前余额，试图做到这一点是不可能的！

#### 聚合

我们的系统不会使用聚合，或者只会使用一个单一的聚合（收银台），但有必要补充说明一下什么是聚合，以及为什么在更复杂的系统中我们应该牢记这一点。

本质上，聚合代表一个单一的、完整的数据领域（你可以将其视为一个业务实体）。在我们的案例中，这个实体就是收银台，所以它就是一个单一的聚合；但我们可以想象一个拥有库存系统的情况；进入仓库的货物交付将代表一个独立的聚合。实际上，这形成了一个独立的事件流。

这样做有几个原因；虽然投影可以包含多个聚合，但它们很可能仅限于一个聚合；例如，我们需要了解的收银台数据不太可能包含库存水平。这意味着我们可以更快地读取相关的事件流。聚合还为我们提供了一种组织代码的方式——确定给定聚合当前状态的逻辑可以放在一个地方，这个位置对应其通用的功能领域。

聚合是事件溯源之外的一个概念，但就本章而言，关于聚合我们就说这么多。

现在我们有了一个可以存储事件并根据这些事件计算状态的系统。这种方法只有一个小问题，那就是我们不能再从同一个通道进行读写操作了。

### CQRS

当你拥有一个标准的数据存储时，你可以很容易地从同一个通道进行读写；也就是说，如果我有一个 `SALES` 表，我可以向表中添加数据、从表中读取数据，甚至更新表；在大多数情况下，关系型数据库管理系统（RDBMS）会为我处理这个过程；它通过使用各种锁定技术来实现，例如：

```sql
SELECT * FROM SALES
'DRILL', 42.30, 1
'PHSCREW13', 14.21, 1
INSERT INTO SALES (ProductCode, Amount, Quantity)
VALUES ('HAMMER', 15.50, 1)
SELECT * FROM SALES
'DRILL', 42.30, 1
'PHSCREW13', 14.21, 1
'HAMMER', 15.50, 1
```

> **注意**
> 虽然我在这里使用了 SQL 语法，但该原理适用于任何托管数据存储。

现在，假设我们正在使用一个事件溯源系统；在数据插入到数据可供检索之间会有一个处理过程。这导致我们根本无法使用与写入相同的流程来进行读取。

幸运的是，使用不同的“通道”进行读写，实际上是系统架构中一个众所周知的范式。通常，它被有意地作为一种策略来实现，以减轻数据库的负载。在我们的场景中，这只是我们采用事件溯源系统后带来的一个结果。

### 目标架构图

现在我们已经了解了系统的基本原理，让我们来看看目标架构图。

![img/495492_1_En_2_Fig5_HTML.png](img/495492_1_En_2_Fig5_HTML.png)

图 2-5 目标架构

图 2-5 展示了目标架构。在示例部分，我们将深入探讨代码，但现在，我们先考虑一下整体流程。

每当系统发生某些*事情*时，那个*事情*就被称为一个事件；在我们的案例中，我们有一个单一事件，即收银台交易已添加到系统中（`CashDeskTransactionAddedEvent`）。该事件包含交易本身的详细信息（`Transaction`）——即金额、日期、产品描述等。接下来，有一个类负责持有和管理事件流；也就是说，每次事件发生时，都会有东西将该事件添加到一个事件集合中——这就是 `CashDeskEventStream`；它包含系统已发生事件的列表，以及与事件发生时如何处理该事件相关的逻辑。

随着事件的添加，任何投影都会被构建起来，我们将从投影中读取数据——而不是从事件中。

现在我们已经了解了事件溯源和 CQRS 背后的原理，让我们看看一个事件溯源系统是如何实际运作的。

## 示例

在深入探讨示例之前，有必要明确事件溯源究竟是什么，以及它不是什么：它是一种理念，而非框架、软件包或工具集。市面上存在一些专为简化事件溯源而构建的工具，其中较为知名的包括：

- Event Store DB（[`www.eventstore.com/`](http://www.eventstore.com/)）
- SQL Stream Store（[`https://github.com/SQLStreamStore`](https://github.com/SQLStreamStore)）
- Marten DB（[`https://martendb.io/`](https://martendb.io/)）

在我们的示例中，我们不会使用任何现成的事件溯源工具或框架。我选择从零开始构建，主要是因为当前可用的系统在设置上存在诸多要求，这只会让示例变得臃肿，而且手动配置这些内容也并非特别复杂。更重要的是，我认为通过从零创建示例，能更好地演示其原理。

> **注意**
> 此处需补充一点说明：我们将要创建的示例仅用于演示目的的最小化示例；它本身并非（也无意成为）一个框架。

与所有示例一样，你可以在 GitHub 上找到完整代码，地址如下：

[`https://github.com/Apress/software-architecture-by-example`](https://github.com/Apress/software-architecture-by-example)

### 将事件持久化到内存

对于任何系统而言，一旦开始思考设计，很容易陷入细节而忽略系统的核心焦点。本质上，我们在这里所做的是存储状态的变化；因此，我们的首要关注点应该是负责此操作的类；在本例中，即 `CashDeskEventStream` 类。该类的目的仅仅是管理向*聚合*（即收银台事件流）添加事件的操作。在我们的场景中，逻辑非常精简，即维护系统中每个收银台余额的累计总额。

我们将把这个类拆分为两部分，以便为将来可能创建的其他聚合类提供一个通用基类；先来看基类部分。

```csharp
public abstract class EventStreamBase
{
    public string StreamName { get; set; }
    public List<object> Changes = new List<object>();
    public void Apply(object theEvent)
    {
        When(theEvent);
        Changes.Add(theEvent);
    }
    protected abstract void When(object theEvent);
}
```

代码清单 2-2 代码 – `CashDesk.Server/EventStreamBase.cs`

每个事件流都需要一个变更列表、一种引用方式（即名称），以及一个允许应用变更的方法；因此，我们设置了 `StreamName` 属性来存储名称，`Changes` 属性来存储事件，以及一个应用新变更的方法（`Apply`）。

这仅仅为我们的实际类定义了一个结构，实际类如下所示。

```
public class CashDeskEventStream : EventStreamBase
{
    public Dictionary CashDeskBalance { get; set; } =
        new Dictionary();
    public void AddTransaction(CashDeskTransaction transaction)
    {
        var trans = new CashDeskTransactionAddedEvent()
        {
            Transaction = transaction,
            IsNew = true
        };
        Apply(trans);
    }
    protected override void When(object theEvent)
    {
        switch (theEvent)
        {
            case CashDeskTransactionAddedEvent transactionEvent:
                var transaction = (CashDeskTransaction)transactionEvent.Transaction;
                if (!CashDeskBalance.ContainsKey(transaction.CashDeskId))
                    CashDeskBalance[transaction.CashDeskId] = 0;
                CashDeskBalance[transaction.CashDeskId] += transaction.Amount;
                break;
        }
    }
}
```

代码清单 2-3
代码 – `CashDesk.Server/CashDeskEventStream.cs`

我们来分解并分析一下各个组成部分。`AddTransaction` 可能是最容易理解的部分，因为它本质上不执行任何复杂操作；我们接收一个交易并将其转换为一个事件。该事件随后被传递回基类，接着再向上传递到具体类，以便应用领域特定的逻辑（然后由 `When` 方法处理）。

注意

`IsNew` 标志用于判断自上次从事件流读取数据后是否发生了新事件；这意味着我们只持久化自上次数据读取以来的变更。

`When` 方法处理与事件添加到事件流相关的逻辑；在本例中，这仅涉及维护收银台的余额总计。

下一步是将内存中的事件流写入磁盘。

### 将事件持久化到磁盘

在深入探讨具体实现方式之前，我再次强调，此示例仅用于说明目的。在我们的特定示例中，我将把事件流持久化到磁盘。事件流将存储在一组文件中，文件名包含事件流名称以及日期和时间戳。每个文件仅包含自上次文件写入以来的差异内容，例如：

```
2021-01-01-10-41-07-Stream1
2021-01-01-10-56-07-Stream1
2021-01-01-10-57-08-Stream1
```

每个文件将包含列出自上次文件写入以来变更的 JSON 数据。

让我们暂时岔开话题，讨论一下我为何选择这样做，以及为何在生产环境中你很可能不应效仿。

在撰写本书的研究过程中，我遇到了许多关于事件溯源的文章和示例，但大多数都轻描淡写地略过了数据具体如何写入（持久化）的细节；我不想这样做，但同样也不想花篇幅描述如何设置 MS SQL 数据库、CouchDB、MongoDB 或其他 NoSQL 方案。

鉴于此，我思考了数据库实际上为我们做了什么，而答案（至少就此类演示而言）似乎仅仅是增加了复杂性。在此澄清一下我的意思（更具体地说，我不是在暗示什么）：我绝对**不是**要发起一场反数据库革命，让所有人都回归到写入文本文件的方式。然而，归根结底，任何数据库为你做的**最重要**的事情就是将变更持久化到磁盘。因此，我们只是省去了中间环节。

至于为什么在设计系统时你*不应该*遵循这个思路：显然，所有关系型数据库管理系统（RDBMS）都提供了更多功能——尽管持久化数据是**最**重要的功能，但管理并发性紧随其后，而我们的解决方案在这方面表现不佳，也无法提供任何形式的索引、备份能力、事务控制或数据库系统几十年来提供的其他功能。

#### 保存

让我们看看将持久化变更的方法（代码清单 2-4）。

```
public void Save(TEventStreamBase eventStream)
    where TDataEvent : IDataEvent, new()
    where TEvent : IEvent
{
    var changes = eventStream.Changes;
    if (changes == null || !changes.Any())
    {
        return;
    }
    var dataStream = new List();
    foreach (var change in changes)
    {
        var eventChange = (TEvent)change;
        if (!eventChange.IsNew) continue;
        var dataEvent = new TDataEvent()
        {
            Transaction = eventChange.Transaction,
            EventType = typeof(TDataEvent).AssemblyQualifiedName
        };
        dataStream.Add(dataEvent);
    }
    var saveChanges = new SaveChanges()
    {
        Changes = dataStream.Select(a => (object)a).ToList(),
        StreamName = eventStream.StreamName
    };
    var dataStreamSerialised = JsonConvert.SerializeObject(saveChanges);
    _dataEvents.Append(eventStream.StreamName, dataStreamSerialised);
}
```

代码清单 2-4
代码 – `CashDesk.Server/Persistence/PersistData.cs`

我们或许应该先解决一个显而易见的问题：这段代码实际上并没有将任何内容写入磁盘。事实上，执行写入操作的代码位于其自身的项目中，我们稍后会介绍。如果你选择以此为基础将数据持久化到数据库，你应该修改那里的代码——而不是这里的。`_dataEvents` 属性是对此类的一个注入引用。

同样，让我们分解代码，看看发生了什么；首先要注意的是方法签名。

```
public void Save(TEventStreamBase eventStream)
    where TDataEvent : IDataEvent, new()
    where TEvent : IEvent
```

代码清单 2-5
代码 – `CashDesk.Server/Persistence/PersistData.cs`

如果你不熟悉 .Net，代码清单 2-5 中的代码可能看起来有点奇怪；然而，我们这里所做的只是接受方法的三个参数：两个类型 `TDataEvent` 和 `TEvent`，以及一个 `eventStream`。`where` 子句只是告诉编译器，我们给定的类型必须符合特定标准（例如，`TDataEvent` 必须是实现 `IDataEvent` 接口的类型，并且该类型必须可构造）。

实际上，因为我们只处理单一实体类型，这可能是多余的；不过，我认为以此为基类来扩展这个项目会是个好主意。

下一段代码（代码清单 2-6）处理遍历变更列表。

```
var changes = eventStream.Changes;
if (changes == null || !changes.Any())
{
    return;
}
var dataStream = new List();
foreach (var change in changes)
{
    var eventChange = (TEvent)change;
    if (!eventChange.IsNew) continue;
    var dataEvent = new TDataEvent()
    {
        Transaction = eventChange.Transaction,
        EventType = typeof(TDataEvent).AssemblyQualifiedName
    };
    dataStream.Add(dataEvent);
}
```

代码清单 2-6
代码 – `CashDesk.Server/Persistence/PersistData.cs`

代码清单 2-6 以一个简单的守卫检查开始——如果没有变更，则不执行任何操作。随后，我们创建一个新集合，并开始添加其中所有新的变更；也就是说，这些变更是自数据读取以来发生的。对于每个变更，我们存储事务本身以及该事务数据类型的引用。

```
var saveChanges = new SaveChanges()
{
Changes = dataStream.Select(a => (object)a).ToList(),
StreamName = eventStream.StreamName
};
var dataStreamSerialised = JsonConvert.SerializeObject(saveChanges);
_dataEvents.Append(eventStream.StreamName, dataStreamSerialised);
```

代码清单 2-7
代码 – `CashDesk.Server/Persistence/PersistData.cs`

最后，在代码清单 2-7 中，我们创建了一个新类 `SaveChanges`，然后将其序列化，接着将控制权传递给 `_dataEvents`，以将序列化后的类添加到磁盘上的持久化数据中。

正如我之前所说，`_dataEvents` 类上的 `Append` 方法几乎可以做任何它想做的事情（实际保存数据是该类的职责），尽管我们会在 `Load` 方法中做一个简单的假设。

#### 加载

同样，对于 `Load` 方法，我们先看完整的方法，然后再进行剖析。

```csharp
public TEventStreamBase Load(string streamName)
{
    var dataEventsSerialised = _dataEvents.Read(streamName);
    var dataEvents = new List<TEventStreamBase>();
    foreach (var dataEventSerialised in dataEventsSerialised)
    {
        var dataEvent = JsonConvert.DeserializeObject<TEventStreamBase>(dataEventSerialised);
        dataEvents.Add(new TEventStreamBase()
        {
            Changes = dataEvent.Changes,
            StreamName = dataEvent.StreamName
        });
    }
    if (dataEvents == null || !dataEvents.Any()
        || (!dataEvents.Where(a => a?.Changes?.Any() ?? false)?.Any() ?? false))
    {
        var newStream = new TEventStreamBase()
        {
            StreamName = streamName
        };
        return newStream;
    }
    var eventStream = new TEventStreamBase()
    {
        StreamName = dataEvents.First().StreamName
    };
    foreach (var dataEvent in dataEvents)
    {
        foreach (var eachEvent in dataEvent.Changes)
        {
            var obj = JObject.Parse(eachEvent.ToString());
            var eventType = obj["EventType"].Value<string>();
            var type = Type.GetType(eventType);
            if (type == typeof(DataCashDeskTransactionAddedEvent))
            {
                var settings = new JsonSerializerSettings();
                settings.Converters.Add(new CashDeskTransactionConverter());
                var deserialisedObject = JsonConvert.DeserializeObject(eachEvent.ToString(), type, settings);
                eventStream.Apply(deserialisedObject);
            }
        }
    }
    return eventStream;
}
```

代码清单 2-8
代码 – `CashDesk.Server/Persistence/PersistData.cs`

`Load` 方法的签名非常简单（代码清单 2-9）。

```csharp
public TEventStreamBase Load(string streamName)
```

代码清单 2-9
代码 – `CashDesk.Server/Persistence/PersistData.cs`

正如我们在代码清单 2-9 中看到的，我们这里所做的只是接受一个流名称，并返回一个 `TEventStreamBase`（该类本身接受一个泛型类型，用于确定具体类型）。在我们的例子中，这将返回一个 `CashDeskEventStream`。

下一步是简单地读取和反序列化数据。

```csharp
var dataEventsSerialised = _dataEvents.Read(streamName);
var dataEvents = new List<TEventStreamBase>();
foreach (var dataEventSerialised in dataEventsSerialised)
{
    var dataEvent = JsonConvert.DeserializeObject<TEventStreamBase>(dataEventSerialised);
    dataEvents.Add(new TEventStreamBase()
    {
        Changes = dataEvent.Changes,
        StreamName = dataEvent.StreamName
    });
}
if (dataEvents == null || !dataEvents.Any()
    || (!dataEvents.Where(a => a?.Changes?.Any() ?? false)?.Any() ?? false))
{
    var newStream = new TEventStreamBase()
    {
        StreamName = streamName
    };
    return newStream;
}
```

代码清单 2-10
代码 – `CashDesk.Server/Persistence/PersistData.cs`

代码清单 2-10 以调用 `_dataEvents.Read(streamName)` 开始。这个方法（我们稍后会看到）返回一个字符串数组。也就是说，我们期望得到多个返回值。这样做的原因是，由于数据是以交错方式写入的，我们应当以同样的方式读取。

> **注意**
> 虽然这种方法非常适合读写一系列文本文件，甚至 NoSQL 数据库，但它可能不太适合 Microsoft SQL Server 或 Oracle 这样的关系型数据库；话虽如此，也可以认为事件溯源这一概念本身就不太适合那些数据库。

在将数据反序列化为一组事件之后，我们进行一个守卫检查，以确保确实有内容需要加载。接下来的代码段只是简单地重建这些事件。

```csharp
foreach (var dataEvent in dataEvents)
{
    foreach (var eachEvent in dataEvent.Changes)
    {
        var obj = JObject.Parse(eachEvent.ToString());
        var eventType = obj["EventType"].Value<string>();
        var type = Type.GetType(eventType);
        if (type == typeof(DataCashDeskTransactionAddedEvent))
        {
            var settings = new JsonSerializerSettings();
            settings.Converters.Add(new CashDeskTransactionConverter());
            var deserialisedObject = JsonConvert.DeserializeObject(eachEvent.ToString(), type, settings);
            eventStream.Apply(deserialisedObject);
        }
    }
}
return eventStream;
```

清单 2-11
代码 – `CashDesk.Server/Persistence/PersistData.cs`

在清单 2-11 中，我们可以看到每个事件都被加载到内存中，并且调用了 `Apply` 方法，以便重新应用事件创建背后的任何逻辑。这部分很重要，因为事件流必须以与保存前完全相同的状态重新加载到内存中。

> **注意**
> 事件溯源在这方面提供了一个看不见的好处：如果你更改了代码，在事件溯源系统中，可以重新运行自系统启动以来发生的每一个事件。这种自动化验收测试在普通的基于状态的系统中实现起来会非常困难且耗时，但在事件溯源中却是免费的。

我不会深入介绍序列化自定义转换器的细节，因为它是我在 .Net 中使用的一个序列化库的特性。如果你对此感兴趣，我在 GitHub 上的代码中留下了一篇博客文章的链接，供你进一步了解。

在继续之前，让我们看看 `DataPersistence` 项目。

#### 写入文件

现在让我们看看我们是如何实际写入和读取文件系统的。这是为了完整性，因为数据的持久化方式对架构的影响微乎其微。

```csharp
public void Append(string streamName, string dataStream)
{
    if (!Directory.Exists("data"))
    {
        Directory.CreateDirectory("data");
    }
    string fileName = $"data/{DateTime.UtcNow.ToString("yyyy-MM-dd-hh-mm-ss")}-{streamName}";
    using var file = new StreamWriter(fileName, true);
    file.Write(dataStream);
}
```

清单 2-12 代码 – `CashDesk.DataPersistence/DataEventsPersistence.cs`

清单 2-12 是 `Append` 方法。它简单地创建一个新文件，文件名中包含日期/时间戳和流名称，然后将其写出。

最后，我们来看 `Read` 方法。

```csharp
public string[] Read(string streamName)
{
    if (!Directory.Exists("data"))
    {
        return new[] { string.Empty };
    }
    List returnList = new List();
    foreach (var file in Directory.GetFiles("data"))
    {
        if (!file.Contains(streamName))
            continue;
        string streamText = File.ReadAllText(file);
        returnList.Add(streamText);
    }
    return returnList.OrderBy(a => a).ToArray();
}
```

清单 2-13 代码 – `CashDesk.DataPersistence/DataEventsPersistence.cs`

同样，清单 2-13 也没有包含特别有趣的内容；我们只是读取目录中包含指定流名称的所有文件，并按日期顺序返回该列表。

## 总结

事件溯源为我们提供了许多开箱即用的好处：能够从其形成性事件重建系统状态；能够回溯到系统历史中的任何给定时间点，查看该时刻的确切状态；它甚至为测试提供了额外的途径，因为对系统的任何更改都可以对照系统历史上发生的一切进行检查。

我们讨论了事件溯源与审计之间的区别，以及如何处理事件无法更改的系统。

投影为我们提供了一种查看系统数据的方式，而快照则为我们提供了一种机制，用于汇总给定时间段内的一组事件，这样我们就不必每次都重新读取它们。

CQRS，虽然并非本章的唯一重点，但其本身也提供了许多好处。你可以获得大幅提升的读写数据速度——尽管你确实牺牲了即时一致性。

脚注 1   2   3   4