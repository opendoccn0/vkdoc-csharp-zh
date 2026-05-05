# 3. 将表驱动逻辑引入代码

## 概述

在第 2 章中，我们探讨了在表中存储业务逻辑的各种方法。你可以使用所讨论的表的变体或组合来构建你的业务逻辑。这里你有很大的灵活性。你只需要了解你所从事的业务并具备一些创造力。

现在，你将把注意力转向这些表中存储的逻辑在代码中表达出来会是什么样子。

**注意**

并非到目前为止你看到的所有示例都适合在代码中构建。这些是高级技术，并非在所有情况下都是必需的。请遵循解决问题的最简单方法。

-   如果逻辑可以通过查询轻松解释，则将其保留在数据库中。
-   如果实现逻辑需要过滤大量记录以找到适用的规则，则让数据库处理过滤。数据库正是为处理此类过滤任务而设计的。
-   如果实现一个常见事务的逻辑需要多次往返数据库，那么这可能是一个适合迁移到代码中的候选方案。
-   如果逻辑是交互式的，即下一条规则的选择取决于前一条规则的结果，那么此逻辑应移至代码中。

在这里，我们将探讨一些非常适合在代码中构建的示例。你将看到的一种常见模式是：在数据库中过滤适用的规则，然后在代码中评估选定的规则或关联的动作。请使用最符合你需求的组合。



### 将查找表视为枚举

即使你的表中除了存储有效值列表之外没有其他业务逻辑，你也可以轻松地将其引入代码中并从中获益。每个应用程序都会包含大量的查找值。即使你遵循了“唯一真查找表”反模式，将查找类型结构化为代码中的枚举仍然能带来好处。考虑一个包含以下查找类型的系统：

- `LoanPurpose`（贷款用途）（见表 3-1）

  表 3-1. `LoanPurpose` 的示例查找数据

  | 贷款用途 ID | 名称 | 简短描述 |
  | --- | --- | --- |
  | 1 | `BusinessLaunching` | 创办新企业 |
  | 2 | `HomePurchase` | 购买房屋 |
  | 3 | `HomeImprovement` | 房屋装修 |
  | 4 | `Investment` | 融资投资 |
  | 5 | `DebtConsolidation` | 套现偿还债务 |
  | 6 | `Education` | 教育融资 |
  | 7 | `EmergencyExpendenture` | 应对意外支出的应急资金 |
  | 8 | `CarPurchase` | 购买汽车 |
  | 9 | `Wedding` | 婚礼融资 |
  | 10 | `Travel` | 旅行融资 |

- `Occupancy`（占用类型）（见表 3-2）

  表 3-2. `Occupancy` 的示例查找数据

  | 占用类型 ID | 名称 | 简短描述 | 详细描述 |
  | --- | --- | --- | --- |
  | 1 | `OwnerOccupied` | 业主自住 | 房产由业主本人居住 |
  | 2 | `SecondHome` | 第二居所 | 房产是业主的兼职住所 |
  | 3 | `InvestmentProperty` | 投资房产 | 房产用作投资，从未作为业主的住所 |

- `PropertyType`（房产类型）（见表 3-3）

  表 3-3. `PropertyType` 的示例查找数据

  | 房产类型 ID | 名称 | 简短描述 |
  | --- | --- | --- |
  | 1 | `DetachedHouse` | 独立式独户住宅 |
  | 2 | `SemiDetachedHouse` | 半独立式房屋，前、后及任意一侧或两侧开放 |
  | 3 | `Townhome` | 非公寓的联排住宅 |
  | 4 | `Condominium` | 多单元建筑中的单个独立产权单元 |
  | 5 | `BrownStone` | 拥有棕色砂岩外墙的多层联排房屋 |

#### 查找数据

### 代码

> **提示：** 使用以下枚举编写的代码将更易于编写、理解和维护。

根据这些查找数据，你可以轻松地创建枚举，如清单 3-1 所示。

```csharp
public enum LoanPurpose
{
[Description("创办新企业")]
Business Launching = 1,
[Description("购买房屋")]
HomePurchase = 2,
[Description("房屋装修")]
HomeImprovement = 3,
[Description("融资投资")]
Investment = 4,
[Description("套现偿还债务")]
DebtConsolidation = 5,
[Description("教育融资")]
Education = 6,
[Description("应对意外支出的应急资金")]
EmergencyExpendenture = 7,
[Description("购买汽车")]
CarPurchase = 8,
[Description("婚礼融资")]
Wedding = 9,
[Description("旅行融资")]
Travel = 10
}
public enum Occupancy
{
[Description("业主自住")]
OwnerOccupied = 1,
[Description("第二居所")]
SecondHome = 2,
[Description("投资房产")]
InvestmentProperty = 3
}
public enum PropertyTypes
{
[Description("独立式独户住宅")]
DetachedHouse = 1,
[Description("半独立式房屋，前、后及任意一侧或两侧开放")]
SemiDetachedHouse = 2,
[Description("非公寓的联排住宅")]
Townhome = 3,
[Description("多单元建筑中的单个独立产权单元")]
Condominium = 4,
[Description("拥有棕色砂岩外墙的多层联排房屋")]
BrownStone = 5
}
```

清单 3-1. 根据查找表中的元数据生成的示例代码

> **注意：** 你可能需要对项目结构进行一些微调，以便将这些生成的组件隔离到单个程序集中，从而可以按需重新生成和重新部署。我们将在第 7 章中探讨这些部署问题。

> **提示：** 在生成的代码中，将元数据中的任何可用注释作为注释或扩展属性包含进来，始终是一个好主意。

## 表驱动的 Hello World

一个 Hello World 示例并不像它最初看起来那样刻意。想象一个内容管理系统，它有一个决策表来支持确定对用户的适当问候语（见图 3-1）。

![A395717_1_En_3_Fig1_HTML.jpg](img/A395717_1_En_3_Fig1_HTML.jpg)

图 3-1. 问候规则的示例数据模型

对于这个 CMS 系统，你可能希望定义控制问候语的规则。假设你想根据一天中的时间、用户的性别和婚姻状况来自定义问候语。你可以有一个像图 3-1 所示的决策表。

### 数据

用表 3-4 中显示的记录加载决策表，该表将定义十几条规则，用于区分对男性、已婚女性和单身女性的问候。我们还根据一天中的时间设置了几个调整问候语的时段。

表 3-4. 问候规则的示例数据

| 问候规则 ID | 起始小时 | 结束小时 | 性别 | 婚姻状况 | 问候语 |
| --- | --- | --- | --- | --- | --- |
| 1 | NULL | 11 | 1 | NULL | 早上好，先生。 |
| 2 | NULL | 11 | 2 | 1 | 早上好，夫人。 |
| 3 | NULL | 11 | 2 | 2 | 早上好，女士。 |
| 4 | 12 | 17 | 1 | NULL | 下午好，先生。 |
| 5 | 12 | 17 | 2 | 1 | 下午好，夫人。 |
| 6 | 12 | 17 | 2 | 2 | 下午好，女士。 |
| 7 | 18 | 22 | 1 | NULL | 晚上好，先生。 |
| 8 | 18 | 22 | 2 | 1 | 晚上好，夫人。 |
| 9 | 18 | 22 | 2 | 2 | 晚上好，女士。 |
| 10 | 23 | NULL | 1 | NULL | 晚安，先生。 |
| 11 | 23 | NULL | 2 | 1 | 晚安，夫人。 |
| 12 | 23 | NULL | 2 | 2 | 晚安，夫人。 |

> **注意：** 随着时间的推移，你可能会发现根据婚姻状况区别问候女性已经过时，并希望放弃这种区分。这种更改可以通过更改查找数据轻松实现，而无需更改任何评估查找数据的代码。你可以选择将所有记录的 `MaritalStatus` 设置为 null，然后简单地删除当 `Gender = 2` 时不再需要的记录。或者，你也可以更新当 `Gender = 2` 时的问候语，使其对 `MaritalStatus` 列中的两个值都相同。你有很多选择，但都不需要你实际更改代码。



### 代码

你可以使用类似清单 3-2 中的代码来实现此决策表所隐含的业务逻辑。

```
public class GreetingRules
{
public string Rule1(IGreetingProfile data)
{
if (data.Hour > 11) return null;
if (data.Gender != 1) return null;
return "Good Morning Mr. " + data.LastName;
}
public string Rule2(IGreetingProfile data)
{
if (data.Hour > 11) return null;
if (data.Gender != 2) return null;
if (data.MaritalStatus != 1) return null;
return "Good Morning Mrs. " + data.LastName;
}
public string Rule3(IGreetingProfile data)
{
if (data.Hour > 11) return null;
if (data.Gender != 2) return null;
if (data.MaritalStatus != 2) return null;
return "Good Morning Ms. " + data.LastName;
}
public string Rule4(IGreetingProfile data)
{
if (data.Hour < 12) return null;
if (data.Hour < 17) return null;
if (data.Gender != 1) return null;
return "Good Afternoon Mr. " + data.LastName;
}
}
清单 3-2.
生成的用于实现表 3-4 中定义的问候规则的代码
```

需要考虑的几个关键点：

-   你需要一个接口，为决策表中的每个参数提供一个属性。
-   如果规则通过，返回值应填充规则操作中的详细信息。
-   如果规则未通过，则返回值将为 null 或空。
-   在 `GreetingRules` 类中，你为每条规则定义一个方法，并且每个方法应具有相同的签名，以便在运行时更容易发现这些规则。
-   根据你的业务逻辑和特定需求，你可能需要运行所有规则并审查通过的规则，或者你只要知道有任何规则通过即可，并在看到一条规则通过时立即停止评估规则。在此例中，我们预期只有一条规则会通过，因此一旦找到通过的规则，我们就可以停止评估。

对于此示例，`IGreetingProfile` 可以像清单 3-3 一样简单。

```
public interface IGreetingProfile
{
int Hour { get; set; }
int Gender { get; set; }
int MaritalStatus { get; set; }
string FirstName { get; set; }
string LastName { get; set; }
}
清单 3-3.
生成的问候规则所使用的 IGreetingProfile 接口的定义
```

当你准备好评估这些规则时，你将定义一个实现此接口的对象，然后用来自数据源的数据填充它。然后，我们创建一个 `GreetingRules` 类型的实例，并遍历这些方法，调用那些与预期签名匹配的方法。

**注意**

我们将在第 6 章中详细介绍如何实现这种发现和动态调用。

## 自动核保

你会发现一些最复杂的业务规则出现在核保过程中。这对于抵押贷款、汽车贷款、个人贷款以及各种保险来说都是如此。当业务部门开始尝试管理风险时，业务逻辑很容易变得非常复杂。我们需要尽可能多的灵活性来处理更细微的业务逻辑，因为这些业务规则可能很复杂，并且会定期更改。

### 数据模型

让我们从一个表达式决策表开始，并添加一些 `LoanCodes` 查找数据，如图 3-2 所示。

![A395717_1_En_3_Fig2_HTML.jpg](img/A395717_1_En_3_Fig2_HTML.jpg)

图 3-2. 核保规则的数据模型

在此数据模型中，`LoanCode` 和 `LoanCodeType` 表实现了 OTLT 反模式。理想情况下，这应该与你的事务数据分开保存，以尽量减少第 2 章开头讨论的数据完整性问题。`UnderwritingRule` 表定义了规则的操作，而 `UnderwritingRuleDetail` 表定义了规则何时适用。这两个表共同定义了我们的规则定义。在此例中，“规则”将定义一个在结案前必须满足的核保条件。

**注意**

`UnderwritingRule` 表定义了规则的操作。在此例中，操作将向用户显示关于结案前需要满足的条件的消息。通常，`UnderwritingRule` 可以作为外键，指向定义费率调整、贷款产品限制、可选保险、LTV 限制等的其他“操作”表。单个规则可以作为任意数量关联操作的触发器。

使用这种表结构，你可以定义各种各样的规则，例如：

-   完整文件要求提供购买独栋住宅两年内的银行对账单
-   购买需要包含三个可比案例的完整评估
-   对于再融资，如果信用评分低于 650，则最高 LTV 为 80%，除非 DTI 低于 40%

**注意**

这些并非任何真实抵押贷款公司的实际核保规则。真实的规则可能更加令人困惑。在现实场景中，可能会有成千上万条这样的规则。随着业务适应市场变化、监管变化以及竞争对手的行动，每条规则都可能以惊人的频率进行更新。

每个行业都有自己特有的缩写词。这并非技术术语所独有。抵押贷款业务也不例外。理解业务逻辑同样重要的是理解这些缩写词周围容易形成的“字母汤”。在此例中，LTV 指的是贷款价值比，DTI 指的是债务收入比。虽然通常的最佳实践是拼写出缩写词，而不是假设每个人都认识它们，但有些缩写词非常常见，不使用它们反而可能引起混淆，尤其是在将逻辑翻译给领域专家时。FICO 是另一个有趣的例子。FICO 分数指的是你的信用评分。大多数抵押贷款专业人士都熟悉 FICO 分数或信用评分这两个术语，并且可能会互换使用，但很少有人能理解你所说的 Fair Isaac Corporation 是什么意思，而 FICO 正是基于此公司名称的缩写。

**提示**

你也可以用组合模式来定义核保规则，其中一条核保规则可以被定义为一个或多个核保规则加上其自身的定义。这将简化核保规则的定义和实现，因为单个规则可以被分解为最简单的形式，并且公共规则无需重复多次。

现在让我们看看这些参考表中的数据。核保规则表将有三条记录，列出前面确定的三个规则。每个规则在此表中都有一条记录。

查看我们的示例规则，你需要在 `LoanCodeType` 表中存储 10 条记录。这些记录将是：

-   文件类型
-   银行对账单月数
-   贷款用途
-   房产类型
-   评估类型
-   评估中的可比案例数量
-   位置
-   DTI
-   LTV
-   信用评分



确定`LoanCode`表所需的记录数量稍微有些困难。对于已确定的 10 个`LoanCodeType`记录中的每一个，都需要为每个可能的值创建一条记录。`DTI`、`LTV`和信用评分会略有不同。我们将把这些`LoanCodeTypes`定义为范围，因为如果明确列出所有潜在值，数量会过于庞大。

有趣的部分发生在`UnderwritingRuleDetail`表中。该表定义了业务规则生效所必须满足的条件。为了解释该表中的逻辑，我们将首先选择一个规则的所有记录，并按`Sequence`列排序。在处理这些记录时，只要`LoanCodeId`引用的是同一个`LoanCodeTypeId`，那么这些值将通过`OR`表达式连接。当一条记录引用了一个新的`LoanCodeTypeId`时，我们就创建一个新的条件语句。如果引用的`LoanCodeType`是一个范围，则检查该记录的`Min`和`Max`列，并将其与传递给每个规则的`ILoanCodes`对象中的相应属性进行比较。如果一笔贷款的值通过了所有条件测试，则`BusinessRule`通过，您将向用户显示关联的消息，并注明该条件必须在贷款结清前得到满足。

### 数据

为了了解这些内容如何组合在一起，让我们填入一些实际数据，如表 3-5 至 3-8 所示。

**表 3-8. 定义第一条承保规则的详细记录**

| Underwriting Rule Detail ID | Underwriting Rule ID | Loan Code ID | Min | Max | Sequence |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1 | NULL | NULL | 1 |
| 2 | 1 | 7 | NULL | NULL | 2 |
| 3 | 1 | 10 | NULL | NULL | 3 |
| 4 | 1 | 11 | NULL | NULL | 4 |
| 5 | 1 | 4 | NULL | NULL | 5 |
| 6 | 1 | 5 | NULL | NULL | 6 |
| 7 | 1 | 6 | NULL | NULL | 7 |

**表 3-7. 显示有效`LoanCodeTypes`和 ID 的示例数据**

| Loan Code ID | Loan Code Type ID | Short Description |
| --- | --- | --- |
| 1 | 1 | Full Doc |
| 2 | 1 | Lite Doc |
| 3 | 1 | No Doc |
| 4 | 2 | 6 Months |
| 5 | 2 | 12 Months |
| 6 | 2 | 24 Months |
| 7 | 3 | Purchase |
| 8 | 3 | Cash Out Refinance |
| 9 | 3 | Debt Consolidation |
| 10 | 4 | Detached |
| 11 | 4 | Semi Detached |
| 12 | 4 | Townhome |
| 13 | 4 | Condo |
| 14 | 4 | Brownstone |
| 15 | 5 | Tax Appraisal |
| 16 | 5 | Market Comparison |
| 17 | 5 | Drive By Appraisal |
| 18 | 5 | Full Walk Through |
| 19 | 6 | 1 |
| 20 | 6 | 2 |
| 21 | 6 | 3 |
| 22 | 7 | Urban |
| 23 | 7 | Suburban |
| 24 | 7 | Rural |
| 25 | 8 | DTI |
| 26 | 9 | LTV |
| 27 | 10 | Credit Score |

**表 3-6. 显示 OTLT 中使用的有效`LoanCodeTypes`的示例数据**

| Loan Code Type ID | Short Description | Long Description | Range |
| --- | --- | --- | --- |
| 1 | `Documentation Type` | 用于验证收入的文档类型 | 0 |
| 2 | `Bank Statements` | 可用的银行对账单月数 | 0 |
| 3 | `Loan Purpose` | 此贷款的原因 | 0 |
| 4 | `Property Type` | 房产类型 | 0 |
| 5 | `Appraisal Type` | 评估类型 | 0 |
| 6 | `Comps` | 评估中包含的可比房产数量 | 0 |
| 7 | `Location` | 位置 | 0 |
| 8 | `DTI` | 债务收入比 | 1 |
| 9 | `LTV` | 贷款价值比 | 1 |
| 10 | `Credit Score` | 主要借款人的中间信用评分 | 1 |

**表 3-5. 命名承保规则的示例数据**

| Underwriting Rule ID | Rule Name | Short Description |
| --- | --- | --- |
| 1 | `Full Doc Requirements` | 完整文档要求：购买独栋住宅需提供两年银行对账单 |
| 2 | `Appraisal Requirements` | 评估要求：购买需提供包含三个可比房产的评估报告 |
| 3 | `LTV Guideline` | LTV 指南：再融资时，若信用评分低于 650，则最高 LTV 为 80%，除非 DTI 低于 40% |

#### 承保规则

> **提示**
> 在实践中，您很可能还需要包含生效日期和失效日期，以维护过去哪些规则生效的历史记录。许多业务场景需要了解利率锁定、保单生效、员工入职等时间信息。

#### 贷款代码类型

#### 贷款代码

> **警告**
> 此处使用的实际值很可能是客户特定的，并且可能随时间变化。您可能会看到业务在跟踪关键值的粒度上发生变化。一个企业可能从关注再融资的不同原因，转变为将所有再融资贷款归为一组，或者他们可能决定将所有房产类型视为独栋或多户。根据市场变化，您可能会看到收入证明选项的增加或减少。即使是看似一成不变的项目，也应被视为可能具有流动性。

#### 承保规则详情

> **注意**
> 这里仅展示了第一条业务规则的详细信息。根据其他表格的详细信息，您可以自行填充空白，以了解其他规则的样子。



### 代码

我们将从 `ILoanCode` 接口开始，该接口将传递给每条规则（参见清单 3-4）。此接口将公开 `LoanType` 表中定义的贷款代码类型的属性。实际上，我们将能够基于 `LoanCodeType` 表中的参考数据生成此接口。

```
public interface ILoanCodes
{
/// 
/// 用于验证收入的文档类型
/// 
int Code1 { get; set; }
/// 
/// 可用的银行对账单月数
/// 
int Code2 { get; set; }
/// 
/// 此贷款的原因
/// 
int Code3 { get; set; }
/// 
/// 房产类型
/// 
int Code4 { get; set; }
/// 
/// 评估类型
/// 
int Code5 { get; set; }
/// 
/// 评估中包含的可比房产数量
/// 
int Code6 { get; set; }
/// 
/// 位置
/// 
int Code7 { get; set; }
/// 
/// 债务收入比
/// 
decimal Code8 { get; set; }
/// 
/// 贷款价值比
/// 
decimal Code9 { get; set; }
/// 
/// 主要借款人的中间信用评分
/// 
decimal Code10 { get; set; }
}
清单 3-4.
ILoanCode 接口的示例实现
```

**提示**

根据 `LoanCodeType` 数据的易变性，你也可以将此接口实现为一个包含 `LoanCodeTypeId` 和 `Value` 的元组数组。这种方式可能更难理解，但更能适应变化。

**提示**

另一方面，如果 `LoanCodeType` 数据相当稳定，你也可以显式实现该接口，使用简短描述来命名每个属性，而不是使用更通用的 `Code<LoanCodeTypeId>`。由于接口定义和规则实现是从元数据生成的，更改它们很简单，但每当接口定义发生变化时，任何实现该接口的对象都必须更新。

使用你为第一条规则定义的数据，你可以像清单 3-5 那样实现它。

```
/// 
/// 全额文件要求购买独栋住宅需提供 2 年银行对账单
/// 
/// 用于评估规则的贷款代码
/// 
public bool Rule1(ILoanCodes data)
{
var status = false;
if (data.Code1 == 1)
{
if (data.Code3 == 7)
{
if (data.Code4 == 10 || data.Code4 == 11)
{
if (data.Code2 == 4 || data.Code4 == 5 || data.Code4 == 6)
status = true;
}
}
}
return status;
}
清单 3-5.
使用正向逻辑的业务规则实现
```

或者，你可能更喜欢像清单 3-6 那样的实现。

```
public bool Rule1(ILoanCodes data)
{
if (data.Code1 != 1) return false;
if (data.Code3 != 7) return false;
if (data.Code4 != 10 && data.Code4 != 11) return false;
if (data.Code2 == 4 || data.Code4 == 5 || data.Code4 == 6)
return true;
return false;
}
清单 3-6.
使用负向逻辑的业务规则实现
```

两种实现是等效的，我们将探讨如何生成任一版本。第二种实现可能更清楚地表明，如果贷款未能通过任何条件测试，则它不受所定义的业务规则的约束。

**提示**

从这个实现中，你还可以看到，通过将限制性最强的条件放在前面，可以获得轻微的优化，因为一旦某个条件失败，规则就会立即失败。

## 总结

你了解了基于查找表中业务逻辑的代码是什么样的。你还看到了一些应遵循的指导原则和最佳实践，例如：

- 你需要一个接口，为决策表中的每个参数提供一个属性。
- 如果规则通过，返回值应填充实现规则操作所需的详细信息。
- 如果规则未通过，则返回值通常为 null、空或 false。
- 每个方法应具有相同的签名，以便在运行时更容易发现规则。
- 根据你的业务逻辑和特定需求，你可能需要运行所有规则并审查通过的规则，或者你可能满足于知道任何规则已通过，并在看到一条规则通过后立即停止评估规则。

到目前为止，此讨论与从参考数据生成代码的任何策略无关。无论你如何创建逻辑，这些最佳实践仍然适用。现在，我们将注意力转向生成所需代码的特定策略。我们将探讨 Roslyn 带来了什么，以及如何充分利用这项新技术。

