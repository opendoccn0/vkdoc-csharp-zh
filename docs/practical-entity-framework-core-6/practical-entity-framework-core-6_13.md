# 10. 数据加密

## 保障系统数据安全

你已经实现了一个系统，并设计了你能架构出的最佳数据库结构。系统正在蓬勃发展，服务器上有成百上千的客户以及海量的客户数据。一切看起来都很完美，对吧？然后你收到通知：数据库出了问题。由于你一直以明文形式在数据库中存储客户信息，某个恶意实体获取了所有客户的数据。如果你不采取哪怕最低限度的防范措施，这种噩梦般的场景就可能发生在你身上。

### 静态数据

在当今世界，系统中以未加密形式保留任何个人客户数据基本上是绝对不可接受的。以明文形式存储这些数据，一旦发生数据泄露，会让你和公司面临重大诉讼的风险。即使将数据存储在 *CSP*（云服务提供商，如 *Microsoft Azure*、*Amazon AWS* 或 *Google GCP*）的异地，也不足以保护你和你的数据。

### 过去的加密与如今的加密

本章中，你将深入了解使用 *Microsoft SQL Server* 进行加密的一些原则。此外，你将通过研究 *透明数据加密（TDE）* 解决方案和 *始终加密* 解决方案，了解两种不同的静态数据加密实现方法。

提到加密时，你可能首先想到的是密码，因此我们先来看看如何正确保护用户密码，然后再介绍数据库表中的其他字段。

### 密码

密码管理不善可能是系统开发者最严重的失误。如今，有很多方案可以帮助解决这一问题。最简单的方案是通过第三方提供商使用单点登录。

### 通过社交登录实现 SSO

如今有许多平台提供了工具，你可以利用它们的平台来识别用户，轻松构建单点登录（SSO）解决方案。如果你不喜欢管理用户，并且正在构建一个非企业级的业务解决方案，那么几乎没有理由不使用其中某个或多个平台的 SSO 功能。

Facebook、Google、Microsoft、LinkedIn 等都提供了易于集成到应用程序中的解决方案。这样，你可以让这些提供商承担管理用户密码的重任，你只需将系统中的用户与提供商返回的身份验证信息（例如来自第三方提供商的已验证的用户邮箱）关联起来即可。

通常，要设置这些第三方解决方案，只需前往所选提供商的开发者工具门户创建一个应用程序，即可获得用于向第三方提供商进行身份验证所需的应用程序 ID 和令牌密钥。用户完成身份验证后，相应的用户信息（如邮箱或其他标识符）会返回给你，供你在系统中使用。

### ASP.Net 内置身份验证

另一个有助于防止用户密码管理不当的选项是 `IdentityDbContext`，它属于 `AspNetCore.Identity.EntityFramework` 命名空间。

使用 `IdentityDbContext` 时，你可以轻松创建一个处理用户身份验证的新解决方案。系统初始化时会创建所有必要的表，用于存储用户、角色以及身份声明。这一切就绪后，你只需执行几个操作即可注册和/或验证用户，这些操作在 `.Net 6` 解决方案中也是内置的。

使用内置身份管理注册用户时，用户密码会自动进行哈希加盐处理。这使得我们无法将用户密码还原为明文。在这种情况下，如果用户丢失了密码，他们需要通过验证流程将密码重置为新密码。

### 加盐与哈希

如果你必须自行创建自定义的数据库用户解决方案，应当遵循哈希加盐的模式，确保对用户密码进行哈希和加盐处理。如果不了解为何如此重要，不妨考虑以下几种情况。

即便在开始本章之前，你可能也认同：除了简单的演示版 MVP 方案（即便如此，也应尽可能避免）之外，根本不会考虑使用明文密码存储方案。

既然我们一致认为以明文形式存储密码是个糟糕的主意，那么你是否认为仅靠加密就足够了？答案当然是否定的。加密是一个双向过程。任何被加密的数据，只要知道通用的加密算法和密钥，都可以被解密。因此，在字段上启用 `Always Encrypted` 只是让它们不再是明文，但并不能阻止加密被逆向还原（如果真的无法还原，我们就无法在始终加密的列中存储用户名、社保号等信息了）。

使用哈希时，你会运用一种独特的算法，将数据的长度固定下来。通过将用户密码与哈希值结合，并在加密时应用哈希算法，你会得到一个在数学上极难逆向推导的值。将此哈希值存储在数据库表中，认证时可将用户输入的密码与该哈希值结合，再用相同算法解密以完成验证。因此，你存储的不再是密码本身，而是一个哈希值——当与用户输入结合后，可以用该哈希值加密并比较，从而判断哈希结果是否匹配。

然而，如果两个用户的密码相同会怎样？在没有其他干预的情况下，哈希值也将相同，这可能导致安全问题。虽然破解难度依然很大，但能够访问你数据的恶意用户可能通过常用密码尝试，从相同的哈希值中确定原始密码。此外，如果他们知道某个特定密码的哈希值，并拥有适当的访问权限，就可以将所有用户的存储哈希值更新为该已知哈希，然后以任何人的身份登录系统，包括管理员。

在这个假设的例子中，假设三个用户的密码相同。图 10-1 展示了当生成密码哈希时，若每个用户都使用完全相同的哈希值，会是什么样子。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig1_HTML.jpg](img/491632_2_En_10_Fig1_HTML.jpg)

图 10-1  
三个用户的密码相同，且生成时使用了相同的哈希值

在哈希之外再使用盐值，可以为每个用户创建一个独一无二的哈希值，同时又能与基于盐值和用户输入重新生成的哈希正确匹配。其原理是：盐值会根据某种其他生成策略（例如时间戳、计算机序列号或其他唯一信息）对每个用户保持唯一。将密码与盐值结合后再进行哈希，因此即使密码完全一致，每个用户也会生成唯一的哈希密码值。图 10-2 展示了使用相同密码注册的用户，但由于生成了带盐值的哈希，每个用户的密码哈希都是唯一的。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig2_HTML.jpg](img/491632_2_En_10_Fig2_HTML.jpg)

图 10-2  
三个用户的密码相同，但使用盐值后，每个用户的 `PasswordHash` 值都唯一

## 保护敏感的用户信息

在 `SQL Server` 中有几种方法可以对静态数据实施加密。如果你的 `SQL Server` 版本是 2016 或更高，最简单的加密方式是使用 SQL Server 的 `Always Encrypted` 功能。如果使用的是更早版本的 SQL Server，加密依然直接，但需要更手动地与数据交互。

### 加密基础

要加密数据库中的列，你需要两个密钥。第一个是主密钥，用于保护系统中的其他密钥。第二个是用于加密各列的独立密钥。

使用 `Always Encrypted` 时，通过 SSMS 加密列可以非常轻松地创建加密密钥。如果不存在主密钥，系统会创建一个。加密列时，可以生成一个列加密密钥，或者重用已有的密钥。

使用 `Always Encrypted` 方法加密时，可以采用两种加密类型：确定性加密和随机化加密。主要区别在于：如果你需要基于该列进行联接，或将其用作查询中的条件，则应当使用确定性加密。如果只是加密数据，且不涉及联接或其他查询的关键操作，则可以使用随机化加密。

在 2016 之前的 SQL Server 版本中，或者虽然版本较新但不想使用 `Always Encrypted` 的情况下，你可以借助 `透明数据加密 (TDE)` 方法。

要在任何 SQL Server 实例中使用 TDE，需要为服务器生成一个证书，然后生成一个或多个用于加密列的密钥。读取列数据时，需要将加密密钥作为事务的一部分使用。此外，你将使用脚本进行列加密。

由于 TDE 需要更多手动交互，一个效果良好的通用做法是：在查询或转换加密列中的数据时，一律使用存储过程。

### 应选择哪种类型

每种加密类型都有其优缺点。对于任何正在开发安全系统的人来说，有几个重要因素需要考虑。

`TDE` 加密是一种服务器端加密，数据在服务器上被妥善加密，但解密也在服务器上进行，随后原始数据会通过管道传输到用户界面。虽然也可以通过额外配置强制对管道中的数据进行加密，但这需要额外的设置。此外，加密密钥必须在数据库级别进行管理，因此它们依赖于生成密钥的数据库和服务器。

`TDE` 的一个优点是性能可能更优，因为加解密都在服务器上完成。另外，`TDE` 适用于自 2008 年以来所有版本的 `SQL Server`。

关于 `TDE` 最后需要说明的是：由于其在服务器端处理，任何拥有执行权限的数据库管理员都可以解密数据并查看表中存储的实际敏感数据；而且一旦数据库被入侵，密钥也很可能随之泄露。

`Always Encrypted` 仅限用于 `SQL Server 2016` 及更高版本，因此旧系统或后端 `SQL Server` 版本低于 2016 的任何系统都无法使用 `Always Encrypted`。然而，`Always Encrypted` 的功能并非特定于某个数据库。加密操作发生在客户端，加密后的数据通过管道传输并直接存储到数据库表中。这意味着数据在管道中传输时已经处于加密状态，无需额外配置。

这种客户端加密也意味着：如果没有客户端库，任何 `SQL Server` 管理员都无法仅通过服务器证书解密信息。当然，`SSMS` 可以通过简单的连接调整轻松配置为客户端库，因此对于拥有正确服务器凭证的恶意数据库管理员来说，你的数据仍然存在风险。

正如你将在后续活动中看到的，使用 `Always Encrypted` 功能加密特定列只需点击几下即可完成，无论表中是否有数据。相比之下，使用 `TDE` 加密数据（如果你要针对特定列）则需要经历完整的数据迁移过程。`Always Encrypted` 采用客户端解密，而 `TDE` 则是在服务器与客户端之间以明文形式传输数据。`TDE` 通常比 `Always Encrypted` 具有更高的性能，这也弥补了它较长的设置时间。

最后一点思考（如果你更深入地阅读加密相关主题，可以找到更多信息）：你需要实施一个好的密钥管理策略。考虑密钥被泄露的风险，并制定一个计划，以便在发生此类事件时能够迁移到新密钥。同时，考虑并测试在各种场景下备份和还原时密钥的变化情况，以及迁移到新数据库服务器时的表现。

最终，你有责任通过妥善管理密钥来降低风险，并且也需要实施风险管理策略来处理密钥泄露或服务器故障等场景。

## 第 10 章活动：使用 Always Encrypted 和透明数据加密

在本章活动中，你将学习两种不同的静态数据加密方法。首先从实施 `Always Encrypted` 开始，最后以实施 `TDE` 的活动结束。你将在 `EFCore6` 中完成这两种方案，但可以确定的是，早期版本的 `EF` 同样可以用于这些活动。实际上，在 `EF6`（或更早）的实现中更常见的是 `TDE`，这主要是因为 `TDE` 存在时间更长，而 `Always Encrypted` 直到几年前才可用。

## 活动 10-1：使用 Always Encrypted

在第一个活动中，你将学习如何在 `InventoryManager` 数据库解决方案中添加 `Always Encrypted`，然后在代码库中使用它。`Always Encrypted` 的一大优点是：你可以在全新的解决方案、创建新表时的遗留解决方案，或者已存在的表（即使加密列中已有数据）中使用它。

请记住，一旦你启用了此功能，如果回头重做本书中之前的其他活动，系统仍会期望你启用 `Always Encrypted`，因此在重新处理之前的示例时，你需要相应地进行调整。

### 任务 0：准备工作

要开始本活动，你可以继续使用完成第 9 章活动 2 和 3 后一直在使用的文件。如果你想从头开始，可以直接获取 `EFCore_Activity10-1_StarterFiles` 项目并使用其中的文件。与往常一样，请务必查看附录 A 以获取有关使用初学者文件的更多信息。

请注意，如果你使用的是初学者文件，建议运行额外的脚本来为 `Items` 和 `Categories` 填充关系。

作为参考，在本活动开始时，我的项目中已经注释掉了所有 `GetXXXX` 方法的调用，只从两个构建方法开始，然后在主方法中调用 `ListInventory`、`ListInventoryWithProjection` 和 `ListCategoriesAndColors`（详见初学者文件）。

### 任务 1：在 InventoryManagerDb 上启用 Always Encrypted

在此任务中，你将在 `InventoryManagerDb` 上启用 `Always Encrypted`。然后，你将通过连接字符串中的几处简单修改来了解如何处理加密列。

#### 步骤 1：创建备份 [可选]

如果你担心数据丢失，可以花点时间创建一个备份。在 `InventoryManagerDb` 中，实际上没有任何新数据是你不能从头开始填充和运行的，因此备份的必要性并不大。然而，在实际生产环境中，你应该对你将要依赖的任何数据库进行备份，以防加密过程中出现问题。

要创建备份，请打开 `SSMS`，然后右键单击要备份的数据库（参见图 [10-3]）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig3_HTML.jpg](img/491632_2_En_10_Fig3_HTML.jpg)

**图 10-3**  
在 `SSMS` 中使用上下文菜单“任务 ➤ 备份…”创建数据库备份

接下来，选择“仅复制备份”的整个数据库。其他选项保持默认，然后备份数据库（参见图 [10-4]）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig4_HTML.jpg](img/491632_2_En_10_Fig4_HTML.jpg)

**图 10-4**  
选择默认设置和“仅复制备份”来创建备份

点击“确定”，你将看到一条提示数据库已备份完成的消息。


## 步骤 1：准备加密字段

在 `SSMS` 中打开库存数据库以查看表。展开 `Items` 表查看列，并运行类似 `SELECT TOP 1000 * FROM [InventoryManager].[dbo].[Items]` 的查询。该查询的结果如图 10-5 所示。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig5_HTML.jpg](img/491632_2_En_10_Fig5_HTML.jpg)

图 10-5

查询显示的数据与对 `Items` 表进行简单选择操作时的预期一致

在您正在构建的实际应用程序中，您需要确定要加密哪些列。对于此应用程序，您将加密 `Items` 表中的 `Name`、`Description` 和 `Notes` 字段。

右键单击该表并选择 `Encrypt Columns`，如图 10-6 所示。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig6_HTML.jpg](img/491632_2_En_10_Fig6_HTML.jpg)

图 10-6

通过选择上下文菜单中的“加密列”来使用 `始终加密`

当 `始终加密` 向导启动时，选择 `Next`（查看图 10-7）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig7_HTML.jpg](img/491632_2_En_10_Fig7_HTML.jpg)

图 10-7

点击 `Next` 跳过第一个信息屏幕

在 `列选择` 窗口中，选择要加密的三个列。对于此加密，假设您可能对 `Name` 和 `Description` 进行限制或搜索，但不对 `Notes` 进行。因此，为 `Name` 和 `Description` 选择 `确定性` 选项，为 `Notes` 选择 `随机化` 选项。

不幸的是，您首先会发现当前无法加密 `Name` 字段。这是因为该列被施加了默认约束——该列类型为 `NVARCHAR` 且为必填（见图 10-8）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig8_HTML.jpg](img/491632_2_En_10_Fig8_HTML.jpg)

图 10-8

由于必填 `nvarchar` 列的默认约束，当前无法加密 `Name` 列

为了使该字段可加密，您需要修改名称字段类型并使用迁移来更新它。首先，取消加密操作。

返回到 `InventoryModels` 项目，然后修改 `Item` 类，使其 `Name` 列默认为 `VARCHAR` 而非 `NVARCHAR`。为此，在字段上添加以下数据注解：

```
[Column(TypeName = "VARCHAR")]
```

确保同时引入 `using System.ComponentModel.DataAnnotations.Schema`。

接下来，打开 `PMC`，选择 `EFCore_DBLibrary` 项目，并使用命令 `add-migration update-itemname-type-to-varchar` 添加迁移。

请注意，这会给出一个警告：*已搭建的操作可能导致数据丢失。请查看迁移的准确性*。这是因为更改列可能导致数据被删除或截断。在这种情况下，除非您的 `Item` 名称中使用了特殊字符，否则通常没问题。如果您想确保万无一失，可以轻松地在同一迁移中创建并添加前后脚本，先备份到临时表，然后更改，再从临时表恢复，最后删除临时表（如果确实有特殊字符，这会出错，因此您必须先将它们移除）。但是，就像奥斯汀·鲍尔斯一样，是时候大胆冒险了。继续运行 `update-database` 命令来转换列。操作完成后对 `Items` 表执行简单查询，即可确保在此转换过程中没有数据受损。

## 步骤 2：加密 Name、Description 和 Notes 三个列

返回到 `SSMS` 并重新启动加密过程。这次您应该可以顺利加密所有三个列（见图 10-9）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig9_HTML.jpg](img/491632_2_En_10_Fig9_HTML.jpg)

图 10-9

您现在可以选择所有三个列，其中 `Name` 和 `Description` 为 `确定性` 类型，`Notes` 为 `随机化` 类型

需要明确的是，`确定性` 和 `随机化` 的主要区别在于能否解密列。如果您想在查询中使用加密列进行筛选或排序，必须将其设为 `确定性`。

选择 `Next` 继续进入 `始终加密` 向导中的 `主密钥配置` 步骤。

将列主密钥保留为 `自动生成列主密钥`，并选择存储位置。您可以将密钥存储在 Windows 证书存储区或 `Azure Key Vault` 中。将主密钥源保留为证书存储区的 `当前用户`。或者，您可以登录 Azure 并选择密钥保管库来存储加密主密钥。在本示例中，您将密钥存储在证书存储区中（见图 10-10）。在实际生产环境中，对于高度安全的解决方案，建议将密钥存储在 `Azure Key Vault` 中。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig10_HTML.jpg](img/491632_2_En_10_Fig10_HTML.jpg)

图 10-10

自动生成列主密钥，并将其存储在 `当前用户` 的 Windows 证书存储区中

请注意，如果您过去曾为数据库创建过证书（而不是创建新密钥），您在此处可以选择使用现有密钥，并可能看到类似 *无需进一步配置* 的消息。

点击 `Next` 按钮，在 `运行设置` 屏幕上选择 `立即完成`，然后点击 `Next`（见图 10-11）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig11_HTML.jpg](img/491632_2_En_10_Fig11_HTML.jpg)

图 10-11

选择“立即完成”以加密列

系统将显示一个摘要屏幕，告知您将要执行的操作概要（见图 10-12）。查看摘要，如果您对即将进行的操作满意，请点击 `Finish` 按钮。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig12_HTML.jpg](img/491632_2_En_10_Fig12_HTML.jpg)

图 10-12

查看加密向导的选择，然后点击 `Finish` 运行加密操作

点击 `Finish` 后，操作不会花费太长时间（大约几分钟）。操作完成如图 10-13 所示。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig13_HTML.jpg](img/491632_2_En_10_Fig13_HTML.jpg)

图 10-13

操作已按预期完成

操作完成后关闭向导。


#### 步骤 3：审查数据

运行你在步骤 2 中执行的相同查询，查看 `Items` 表中的数据。结果现在应包含预期的加密字段（见图 10-14）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig14_HTML.jpg](img/491632_2_En_10_Fig14_HTML.jpg)

图 10-14

数据现已按预期加密

从该查询可以清楚地看到，原有的 `Name`、`Description` 和 `Notes` 字段现在已按预期加密。如果数据未显示为加密状态，可能是 SSMS 根据你的设置对字段进行了解密（更多内容见下一步）。快速重新运行向导即可验证哪些字段已加密（如果查看，请勿重新应用向导）。详情见图 10-15。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig15_HTML.jpg](img/491632_2_En_10_Fig15_HTML.jpg)

图 10-15

字段已加密。查看向导后发现，由于字段已加密，这些选项不可用

#### 步骤 4：修改 SSMS 以自动解密列

如果你已经看到解密后的数据，说明可能已启用此设置。如果之前看到的是加密列的结果，则需要确保查询结果应用了 `Always Encrypted`，以便在查询中看到明文结果。

返回 SSMS 并断开数据库连接。

打开一个新的连接对话框，连接到 SSMS 上的 SQL Server 实例，然后选择 `选项 ➤` 按钮（见图 10-16）。在选项中，切换到 `Always Encrypted` 选项卡，并勾选 `启用 Always Encrypted（列加密）` 旁边的复选框。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig16_HTML.jpg](img/491632_2_En_10_Fig16_HTML.jpg)

图 10-16

通过选项可以启用 `Always Encrypted`

你的解决方案未使用 `Enclave 证明`，但如果使用了，可以在此处设置 enclave 信息。另请注意，如果你使用的是旧版 SSMS，则可能没有 `Always Encrypted` 选项卡。如果可能，建议直接升级 SSMS。如果无法升级，则可以在 `选项` 对话框的 `其他连接参数` 选项卡中添加额外设置。请注意，如果你已有 `Always Encrypted` 选项卡，则无需执行此操作；仅当没有该选项卡时才需要。

如果需要添加额外参数，请在文本框中输入 `Column Encryption Setting=enabled`（见图 10-17）。顺便提一下，这与你稍后将在 `.Net` 项目的连接字符串中添加的设置相同。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig17_HTML.jpg](img/491632_2_En_10_Fig17_HTML.jpg)

图 10-17

使用旧版 SSMS 的用户可能需要在连接选项中为列加密添加额外的连接参数

使用正确设置建立新连接后，打开一个新查询并运行查询以选择前 1000 条 Items。这次你将看到数据按预期解密。

如果你在 `其他连接参数` 选项卡中添加了参数，首次连接时可能会弹出提示。请按预期继续操作。

最后一点：如果你已有打开的查询窗口，仍无法看到解密后的字段。为确保看到解密字段，你可能需要关闭查询窗口并创建新查询，以使新设置生效。

现在你已经设置了始终加密的数据库字段，接下来看看在应用程序中操作时会发生什么。

#### 步骤 5：运行应用程序

返回 Activity 10-1 项目。按原样运行应用程序。你认为会发生什么？

在这种情况下，你会立即收到一个加密方案不匹配的错误（见图 10-18）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig18_HTML.jpg](img/491632_2_En_10_Fig18_HTML.jpg)

图 10-18

应用程序因加密问题报错

要开始修复问题，请在 `appsettings.json` 文件的连接字符串中，于 `Trusted Connection=True` 文本后添加以下内容（添加分号与前面的语句分隔）：

```
Column Encryption Setting=Enabled;
```

确保更新所有项目中的所有连接字符串以使用此新设置。具体来说，不要忘记在 `InventoryDataMigrator` 项目中执行此操作。

现在重新运行程序。这次会发生什么？不幸的是，你仍然会遇到与之前相同的错误。

注释掉主方法中除 `GetItemsForListing` 之外的所有调用。注意，此方法运行无误。返回并注释掉除 `ListInventoryWithProjection` 之外的所有内容。运行程序会再次产生相同的错误。

发生这种情况的原因是 `Always Encrypted` 使用客户端解密。在这种情况下，你试图在实际解密之前对 `Name` 和 `Description` 的加密 `Item` 字段进行操作。

如果你已将 `Always Encrypted` 解决方案设置为包含 enclave，则可能可以继续使用这些投影，因为更多操作可以在服务器端处理。

在不使用 enclave 的情况下，对 `Always Encrypted` 数据库列使用 `LINQ` 时，这将是最大的问题。如果不先解密数据，你将无法利用这些列。这就是使用 `Always Encrypted` 可能导致性能大幅下降的地方。

在当前解决方案中，你仍然可以创建投影，但在整个结果集在客户端解密之前，无法进行任何排序、分页或筛选。

更新 `ListInventoryWithProjection` 的查询，在方法中使用以下代码：

```
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
var items = db.Items
.ProjectTo(_mapper.ConfigurationProvider)
.ToList();
items.OrderBy(x => x.Name).ToList().ForEach(x => Console.WriteLine($"新项目: {x}"));
}
```

运行程序。这次你将看到预期的结果（见图 10-19）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig19_HTML.jpg](img/491632_2_En_10_Fig19_HTML.jpg)

图 10-19

投影有效，但排序必须在查询之后进行，因此解密已经发生

此外，更新原始的 `ListInventory` 方法，使用以下查询以查看另一个问题：

```
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
var result = db.Items.OrderBy(x => x.Name).Take(20)
.Select(x => new ItemDto
{
Name = x.Name,
Description = x.Description
})
.ToList();
result.ForEach(x => Console.WriteLine($"新项目: {x}"));
}
```

确保取消注释 `Main` 方法中的调用，以便调用 `ListInventory` 方法。

这次结果将按预期显示（见图 10-20）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig20_HTML.jpg](img/491632_2_En_10_Fig20_HTML.jpg)

图 10-20

显示了 `ListInventory` 方法的结果，字段已按预期正确解密


#### 步骤 6：修复启用 Always Encrypted 后的联接问题

至此，您已经了解了如何加密以及如何修复投影。请取消注释 `Main` 方法中除 `GetAllActiveItemsAsPipeDelimitedString` 和 `GetFullItemDetails` 调用之外的其他方法调用（`FromSqlRaw` 将不再有效，但问题更为深层，将在步骤 7 中详细说明），以便运行所有 Get 和 List 操作。运行程序时，您应该会看到另一个错误。

需要修复的问题是 `GetItemsForListingLinq` 方法。这里同样存在一个带有排序的投影，因此需要修复，但此外还有一个与 `Categories` 的联接。要解决此问题，您需要做几件事。

首先，您必须尽早将结果集转换为列表，以便在客户端进行解密。另一个问题是，代码需要通过使用 include 语句来处理联接以获取类别。由于代码不再使用投影来获取数据，您必须回到手动声明联接信息的方式。按如下方式修改 `GetItemsForListingLinq` 方法中的代码：

```
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
var results = db.Items.Include(x => x.Category).ToList().Select(x => new ItemDto
{
CreatedDate = x.CreatedDate,
CategoryName = x.Category.Name,
Description = x.Description,
IsActive = x.IsActive,
IsDeleted = x.IsDeleted,
Name = x.Name,
Notes = x.Notes,
CategoryId = x.Category.Id,
Id = x.Id
}).Where(x => x.CreatedDate >= minDateValue && x.CreatedDate <= maxDateValue).OrderBy(y => y.CategoryName).ThenBy(z => z.Name)
.ToList();
foreach (var itemDto in results)
{
Console.WriteLine(itemDto);
}
}
```

这段新代码与之前类似，但强制您在能够进行任何筛选或排序之前获取所有项目，并且同样要求您手动包含导航属性以获取数据。

最终输出如图 10-21 所示（您的输出应类似）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig21_HTML.jpg](img/491632_2_En_10_Fig21_HTML.jpg)

图 10-21

显示了该活动的最终输出。

#### 步骤 7：修复剩余问题

修复剩余的两个函数 `GetAllActiveItemsAsPipeDelimitedString` 和 `GetFullItemDetails`，它们都使用了 `FromSqlRaw` 调用。在最后一步中，您将修复这两个函数。

首先，取消注释对 `GetAllActiveItemsAsPipeDelimitedString` 方法的调用。运行程序以便查看错误。您将再次看到关于 *加密方案不匹配* 的错误。

在这种情况下，数据库正尝试执行一个需要解密数据的函数。由于数据已加密，在没有安全 enclave 的情况下，数据无法被解析并联接成逗号分隔的字符串。因此，需要注意的是，当您在列上使用 Always Encrypted 时，如果不先建立安全 enclave，将无法在数据库级别使用内置的聚合函数。

因此，要解决此问题，您只需在客户端编写代码来创建管道分隔的字符串。将 `GetAllActiveItemsAsPipeDelimitedString` 方法中的代码更改为以下内容：

```
var result = db.Items.Where(x => x.IsActive).ToList();
var pipeDelimitedString = string.Join("|", result);
Console.WriteLine($"所有活动项目: {pipeDelimitedString}");
```

运行该方法以查看结果。这可以工作，但您不再利用数据库的能力来创建字符串——现在它在客户端完成。

取消注释对 `GetFullItemDetails` 的调用，并运行代码以查看错误。您将再次看到 *加密方案不匹配* 的错误。

然而，这次的问题不在于视图，而在于解密之前发生的客户端排序。将查询结果的代码更改为以下内容：

```
var result = db.FullItemDetailDtos
.FromSqlRaw("SELECT * FROM [dbo].[vwFullItemDetails]")
.ToList()
.OrderBy(x => x.ItemName).ThenBy(x => x.GenreName)
.ThenBy(x => x.Category).ThenBy(x => x.PlayerName);
```

运行程序以查看结果。通过将排序操作移至客户端，该方法按预期工作，并使用视图正确返回结果。

## 活动 10-1 总结

在此活动中，您成功地在 `InventoryManager` 数据库上设置并利用了 Always Encrypted。通过实施此加密，您看到了使用此方法的一些陷阱，并验证了数据（即使在传输过程中）确实是加密的。

展望未来，您可以确信您的静态数据更加安全。然而，为了完全保护数据安全，您应考虑将密钥存储在 Azure Key Vault 中，而不是 Windows 证书存储中。

## 活动 10-2：使用透明数据加密

虽然您更可能在较旧的 EF6 项目中遇到需要使用 TDE 的情况，尤其是在使用 SQL Server 2016 之前版本的 SQL Server 的项目中，但在当前版本的 SQL 和 .Net 6/EFCore6 中实现 TDE 也完全是可行的。

因此，为了学习 TDE，您将使用连接到 `AdventureWorks` 数据库的 .Net Core 项目来完成此活动。无论您实现此解决方案时使用的是哪个 EF 版本，此活动的核心部分都将在数据库层面进行，包括生成密钥、更改列（这可能是/将是代码优先的更改），以及在字段加密后大量使用存储过程进行数据的读写操作。

如前所述，可以使用 TDE，然后通过管道发送加密数据到客户端进行解密；在此实现中，您将仅加密静态数据。这种加密类型的另一个潜在问题是，恶意的内部团队成员更容易访问您的静态数据，并且如果您将证书与数据库一起存储，那么如果恶意行为者同时获取了您的证书和数据，服务器入侵也可能带来问题。

### 任务 0：开始

本项目将使用 `AdventureWorks` 数据库。如果您打算使用自己的文件，上次使用此代码是在第 9 章末尾。如果您想重新开始，像往常一样，您可以直接使用提供的入门文件 `EFCore_Activity10-2_StarterFiles`。

由于这是 `AdventureWorks` 项目，如果您使用入门文件，只需确保连接字符串指向正确的服务器和数据库名称即可。此活动将使用几次迁移，但这是本书中最后一次针对 `AdventureWorks` 数据库进行操作，因此迁移冲突应该不是问题。确保运行 `update-database` 命令以确保没有待处理的迁移。到目前为止，您不应进行任何需要新迁移的更改。

这里有一个关键注意事项：在之前的活动中，一个名为 `ImprovementPlans` 的类被添加到库中，然后一个 `DbSet<ImprovementPlan>` 被添加到 `AdventureWorksContext`。至关重要的是，您的 `AdventureWorksContext` 中至少不能有 `DbSet<ImprovementPlan>`，否则第一次迁移将尝试重新生成该表。如果您在第一次迁移时确实添加了该表，也不会造成任何损害，但与本次活动的结果相比，它看起来会不正确。

### 任务 1：规划迁移策略

在第一个任务中，您将规划迁移策略，以便将 TDE 应用于 `AdventureWorks` 数据库中的几个列。


#### 步骤 1：评估流程以确保数据完整性

此迁移策略适用于任何已有数据、并需实施 TDE 来保护静态数据的数据库。AdventureWorks 数据库方案是一个现有的 EFCore 实现，且包含大量数据。在实际工作中，你的方案很可能与此类似，尤其是较旧的方案。

将现有数据迁移为使用 TDE 加密的静态数据，你需要考虑以下步骤：

1.  你可能要做的第一件事是备份整个现有数据库，以防加密过程中出现问题。

2.  第二步，为每个将要加密的列添加一个临时列，并将现有数据备份到临时列中，以便在加密过程中保留原始数据。

3.  第三步，你需要创建使用 TDE 加密和解密数据所需的所有密钥和证书。

4.  第四步，必须删除目标列上的所有约束。

5.  第五步，你需要将待加密列的数据类型更改为 `varbinary(max)`。这将销毁这些列中的现有数据，因此之前需要备份数据。列被加密后，约束将不再可用。此外，无论原始数据类型是什么，加密后的列类型都是 `varbinary(max)`。

6.  第六步，运行脚本执行转换操作：选择备份列中的数据，进行加密，最后将加密后的数据插入原始列。

7.  第七步，数据已加密并恢复到原始列后，从表中删除备份列。在删除每个临时列之前，请务必完整记录该列的类型和长度。这在解密过程中至关重要；如果不保留列数据类型和长度的记录，你将需要审查备份，或翻阅迁移文件/脚本来查看加密前的列类型和长度。在解密时，你将显式使用这些列类型和长度来恢复原始数据。

听起来相当简单，对吧？其实也不算太难。在本活动中，你将从头到尾完成这些步骤，确保一切按计划进行。

然而，还有最后一点需要注意。如果你是按本书章节的非顺序阅读，那么有些章节依赖 `AdventureWorks` 数据库保持原样（即没有加密列）。虽然你随时可以从原始下载文件恢复数据库，但为避免与其他章节冲突，你可能希望在执行本活动后续步骤之前备份该数据库。

如果你是在处理实际工作或个人项目的数据库，我建议在开始之前备份所有内容，以防万一出现问题。

#### 步骤 2：确定要加密的列

参照前面的步骤，你首先要做的是执行一次迁移，为每个要加密的字段添加备份列。为此，你必须先确定要加密的列。

在实际场景中，可能有许多表和列需要加密或解密，而我们将在 `AdventureWorks` 数据库的 `HumanResources.Employee` 表上重点操作。如果你希望做更多练习，或最终实现真实方案，将此活动中学到的知识推广到其他表和字段应该没有问题。

初步检查该表中的敏感数据后，最合理的加密列包括：

*   `NationalIDNumber`
*   `JobTitle`
*   `BirthDate`
*   `MaritalStatus`
*   `Gender`
*   `HireDate`

你也可以处理其他字段和表，但本活动就到此为止。这些字段的一个不便之处是，结果集中没有 decimal 字段可供加密/解密；不过解密策略与其他字段相同——只是如果你有需要加密/解密的 decimal 字段，别忘了在解密时将其转换为正确的类型和大小。

### 任务 2：创建备份列

在此任务中，你将创建一个迁移，以便备份待加密列中的现有数据。

#### 步骤 1：向模型添加列

作为策略的第一步，你需要将备份字段添加到模型中，以便迁移在数据库中生成这些列。另一种方法是直接编写脚本并将其包含在迁移中，这类似于传统数据库优先方法中的做法。选择哪种方式由你决定。如果使用脚本，你还可以考虑将整个表选入一个备份表，然后通过查询该备份表进行加密。有很多迁移方案可供选择。

在本书的示例中，我们将使用完整的数据库迁移，这样即使出现问题，也有较小概率能回滚迁移而不会遇到太多麻烦。同样，你也可以编写手动回滚脚本并用它们来保护数据，就像传统数据库优先方法中那样。

如果你尚未验证过没有挂起的迁移，在继续之前，应尝试添加迁移并确保它是空的。如果不是空的，请评估并运行它。如果迁移如预期为空，请运行 `Remove-Migration` 命令。

找到 `EFCore_DBLibrary` 项目中的 `Employee.cs` 文件。此代码映射到数据库中的 `HumanResources.Employee` 表（其架构通过 `AdventureWorksContext` 中的 Fluent API 映射，具体行为由 `OnModelCreating` 方法中的 `entity.ToTable("Employee", "HumanResources");` 这一行定义）。在类文件的底部添加以下代码，以创建在加密过程中存储临时数据的备份列：

```
[StringLength(15)]
public string NationalIDNumberBackup { get; set; }
[StringLength(50)]
public string JobTitleBackup { get; set; }
[Column(TypeName = "date")]
public DateTime BirthDateBackup { get; set; }
[StringLength(1)]
public string MaritalStatusBackup { get; set; }
[StringLength(1)]
public string GenderBackup { get; set; }
[Column(TypeName = "date")]
public DateTime HireDateBackup { get; set; }
```

你还需要为此代码中的数据注解添加 using 语句，请将以下 using 语句添加到文件顶部：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
```

好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


#### 步骤 2：添加迁移并更新数据库

打开 PMC（包管理器控制台），确保已选中 `EFCore_DBLibrary` 项目。使用命令 `add-migration EncryptionMigration_Step1` 添加一个迁移来更新表。迁移运行后，验证它是否只包含预期的字段。生成迁移时，某些字段可能被设置为 `nullable: false`，并且可能设置了默认值。只要您要备份的字段也是不可为空的，这应该不是问题。如果要备份的字段允许空值，但备份字段不允许，则覆盖迁移中的定义，将值设置为 `nullable: true` 并移除默认值。为清晰起见，请查看图 10-22 中显示的迁移。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig22_HTML.jpg](img/491632_2_En_10_Fig22_HTML.jpg)

**图 10-22**  
生成的迁移用于添加备份列，这些列将在加密操作期间保存加密列的数据

运行 `update-database` 命令，将备份列添加到数据库中。如果需要，您可以在 SSMS 中查询该表和/或刷新该表，以确保它们按预期存在（见图 10-23）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig23_HTML.jpg](img/491632_2_En_10_Fig23_HTML.jpg)

**图 10-23**  
新列按预期存在

#### 步骤 3：运行脚本以备份目标列的数据

首先，使用命令 `add-migration EncryptionMigration_Step2_BackupData` 添加一个新的迁移。

创建迁移后，可以添加一些内联 T-SQL 来备份表数据，或者也可以实现一个文件管理解决方案，就像本文前面介绍的那样（有关使用文件管理策略编写脚本的更多信息，请参见第 7 章）。为了本练习的简洁性，您将直接在迁移中编写脚本。

前面的命令应该已经生成了一个空迁移。在新迁移的 `Up` 方法中，添加以下代码，将目标列数据选择到备份列中，为加密处理做准备：

```csharp
migrationBuilder.Sql(@"UPDATE [HumanResources].[Employee]
SET [NationalIDNumberBackup] = [NationalIDNumber]
,[JobTitleBackup] = [JobTitle]
,[BirthDateBackup] = [BirthDate]
,[MaritalStatusBackup] = [MaritalStatus]
,[GenderBackup] = [Gender]
,[HireDateBackup] = [HireDate]"
);
```

对于此迁移，`Down` 方法中无需执行任何操作。如果需要回滚，您可以从这些数据中重置原始列中的数据。但是，这很容易手动执行，并且在极少数需要这样做的情况下，您可能希望确保自己已准备好。出于这些原因，只需将 `Down` 方法留空即可。

运行 `update-database` 命令来执行脚本，然后在 SSMS 中查询该表，以确保数据按预期存在。

与其他活动一样，如果您使用的是本地 GIT 仓库，任务的结束点始终是检入更改的好时机。

### 任务 3：创建密钥和证书

为了成功创建数据库密钥，您需要准备三样东西。首先，需要一个证书。其次，需要创建对称密钥。最后，需要一个地方来备份您的密钥。您还需要一个可用于密钥的强密码。一个重要的注意事项是，任何执行迁移以创建脚本的人都需要确保将硬编码的文件路径放在适当的位置，以存储本地备份证书和密钥。另一个考虑因素是将您的加密证书和密钥存储在 Azure Key Vault 中。

运行以下脚本时，请确保验证物理驱动器是否包含用于存储由迁移脚本生成的证书和密钥备份的适当文件夹，该脚本用于创建加密密钥。

#### 步骤 1：创建用于存储密钥的文件夹

首先，验证用于备份的文件夹。对于本练习，建议使用 `C:\Data\DatabaseKeys`。在实际环境中，您需要对这些文件进行一些处理，以确保它们在生成后的安全。创建文件夹 `C:\Data\DatabaseKeys` 或您选择的类似文件夹，用于存储物理密钥文件。

#### 步骤 2：创建证书和密钥

存储位置就绪后，通过运行命令 `add-migration EncryptionMigration_Step3_CertsAndKeysGeneration` 创建一个新的迁移。

同样，这应该会生成一个空迁移。创建迁移后，您需要将四个语句按以下确切顺序添加到 `Up` 方法中执行（您应该使用更好的密码，但请确保您会记住所使用的密码）：

```csharp
migrationBuilder.Sql(@"IF NOT EXISTS (SELECT *
FROM sys.symmetric_keys WHERE symmetric_key_id = 101)
BEGIN
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'Password#123'
END");

migrationBuilder.Sql(@"CREATE CERTIFICATE AW_tdeCert
WITH SUBJECT = 'AdventureWorks TDE Certificate'");

migrationBuilder.Sql(@"BACKUP CERTIFICATE AW_tdeCert TO
FILE = 'C:\Data\DatabaseKeys\AW_tdeCert.crt'
WITH PRIVATE KEY
(
FILE = 'C:\Data\DatabaseKeys\AW_tdeCert_PrivateKey.crt',
ENCRYPTION BY PASSWORD = 'Password#123'
)");

migrationBuilder.Sql(@"CREATE SYMMETRIC KEY AW_ColumnKey
WITH ALGORITHM = AES_256
ENCRYPTION BY CERTIFICATE AW_tdeCert;
");
```

再次强调，对于此迁移，您无需在 `Down` 方法中执行任何操作。

一切就绪后，运行 `update-database` 命令来执行证书生成。执行完成后，检查您的物理文件夹，查看生成的新证书（见图 10-24）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig24_HTML.jpg](img/491632_2_En_10_Fig24_HTML.jpg)

**图 10-24**  
运行迁移已在您在脚本中指定的文件夹中生成了物理证书

您应该会看到 `AW_tdeCert.crt` 和 `AW_tdeCert_PrivateKey.crt` 这两个文件。如果您在脚本中更改了名称，则物理位置中的名称应与之匹配。

此外，返回 SSMS 并查看数据库，以查看最近操作添加的密钥（查看图 10-25）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig25_HTML.jpg](img/491632_2_En_10_Fig25_HTML.jpg)

**图 10-25**  
密钥和证书也存在于本地数据库的“证书”和“对称密钥”下

完成后，您将在 AdventureWorks 数据库的“安全性”下的“证书”文件夹中看到 `AW_tdeCert`，在“对称密钥”文件夹中看到 `AW_ColumnKey`。

### 任务 4：删除目标列上的约束

现在您已准备好加密数据，并且已备份了目标列数据，接下来需要准备数据库中用于存储加密数据的列。

首先，必须删除将要更改的字段上的所有约束和索引。您可以通过迁移中的脚本轻松完成此操作。

如果在此过程中遗漏了某个约束或索引，只需更新脚本文件，然后手动运行删除命令即可。否则，请确保将脚本修改为幂等的，以便在必要时可以多次运行。


#### 步骤 1：删除现有约束

使用命令 `add-migration EncryptionMigration_Step4_DropConstraints` 添加一个新的迁移。在此迁移中，你将添加额外的脚本来删除约束和索引。和之前一样，这应当生成一个空迁移。

要完成此步骤，你需要删除这些列上的多个检查约束。你可能希望记录它们的作用，因为将来你可能需要在插入和/或更新数据的过程中强制执行这些约束。记住，一旦列被加密，你就无法再将约束加回到该列。

在迁移的 `Up` 命令中，你需要添加删除语句，以移除正在加密的字段上的所有约束。为此，请在 SSMS 中打开 `HumanResources.Employee` 表，并查看 `Constraints` 文件夹。更多信息请参考图 10-26。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig26_HTML.jpg](img/491632_2_En_10_Fig26_HTML.jpg)

图 10-26

这四个字段都带有约束，在加密之前需要先删除这些约束

需要删除的四个约束分别是 `BirthDate`、`Gender`、`HireDate` 和 `MaritalStatus` 上的检查约束。此外，还有一个索引需要删除。更多信息请参考图 10-27。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig27_HTML.jpg](img/491632_2_En_10_Fig27_HTML.jpg)

图 10-27

`NationalIDNumber` 字段有一个需要删除的索引

这里可以看到 `NationalIDNumber` 字段带有一个索引，在加密该字段之前需要先将其删除。

为了执行删除这四个约束和一个索引的必要修改，请将以下代码添加到迁移的 `Up` 方法中：

```
migrationBuilder.Sql(@"ALTER TABLE[HumanResources].[Employee]
DROP CONSTRAINT[CK_Employee_MaritalStatus]");
migrationBuilder.Sql(@"ALTER TABLE[HumanResources].[Employee]
DROP CONSTRAINT[CK_Employee_HireDate]");
migrationBuilder.Sql(@"ALTER TABLE[HumanResources].[Employee]
DROP CONSTRAINT[CK_Employee_Gender]");
migrationBuilder.Sql(@"ALTER TABLE[HumanResources].[Employee]
DROP CONSTRAINT[CK_Employee_BirthDate]");
migrationBuilder.DropIndex(
name: "AK_Employee_NationalIDNumber",
schema: "HumanResources",
table: "Employee");
```

此处，你实际上应该将恢复代码放到 `Down` 方法中，以便将这些约束加回表中并重新应用索引。但这并不像看起来那么简单，因为每个约束都需要三条可执行语句才能重新应用。因此，你可以跳过这一步。

要查看脚本，你可以右键单击每个对象并选择“编写脚本为”->“创建”，以生成到新的查询编辑器窗口。然后你可以合并整个脚本并保存。我已经这样做了，并将副本放在最终文件中，如果你想查看脚本的样子的话。

如果你想将每条语句添加到 `Down` 方法中，请记住将每条可执行语句包装为 `migrationBuilder.Sql(@"some_code_here...")`。每次在普通 T-SQL 代码中遇到 `GO` 语句时，都需要使用一个新语句。

运行 `update-database` 命令以删除这四个约束和一个索引，这样列就可以在下一步中被正确修改。执行完成后，验证约束和索引已不再属于数据库架构（见图 10-28）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig28_HTML.jpg](img/491632_2_En_10_Fig28_HTML.jpg)

图 10-28

约束已删除，索引已移除

### 任务 5：删除将要加密的目标列，然后重新创建它们

这样做可能看起来有违直觉。你可能会说：“我不能直接转换类型吗？”答案是，如果你直接在数据库中运行脚本，是可以的。但使用代码优先迁移，就没那么简单。如果你尝试迁移任何目标列的更改，你会收到一个错误，提示你无法从某种类型转换为 `varbinary(max)`。有一种方法可以在一次迁移中通过交换策略来实现。我在本书第一版中使用了该策略。

对于本练习，为了加密这些列，你将首先删除现有列，然后以正确的类型重新创建它们。在执行此操作之前，请确保已将所有数据完全备份到临时列中，以免数据永久丢失。

#### 步骤 1：删除现有列

返回到 `Employee.cs` 类，并从模型中注释掉 `NationalIdnumber`、`JobTitle`、`BirthDate`、`MaritalStatus`、`Gender` 和 `HireDate` 的属性（为清晰起见，请参阅图 10-29）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig29_HTML.jpg](img/491632_2_En_10_Fig29_HTML.jpg)

图 10-29

暂时注释掉要删除的字段

完成后，打开 `AdventureWorksContext`，在 `OnModelCreating` 中找到用于 Employee 实体 Fluent API 表示的代码。在那里，你可能会找到如下代码行

```
entity.HasIndex(e => e.NationalIdnumber)
.HasName("AK_Employee_NationalIDNumber")
.IsUnique();
```

你需要删除这行代码（见图 10-30），以避免重新创建之前删除的索引（正确删除索引的方法应该是一开始就删除此代码，而不是使用脚本）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig30_HTML.jpg](img/491632_2_En_10_Fig30_HTML.jpg)

图 10-30

删除用于创建上一个迁移中已删除索引的 Employee Fluent API 代码

此外，注释掉映射目标列信息的代码（并非所有列都显示在图 10-31 中）。例如，搜索短语 `entity.Property(e => e.BirthDate` 或任何其他目标。注释掉（而非删除）`Employee` 实体中六个目标列的 Fluent API 代码（见图 10-31）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig31_HTML.jpg](img/491632_2_En_10_Fig31_HTML.jpg)

图 10-31

在 `AdventureWorksContext` 的 Entity Builder 中注释掉了目标字段

确保项目能够生成。这将帮助你判断是否遗漏了 `OnModelCreating` 方法中的任何代码。

运行以下 `add-migration` 命令，为任务 5 添加一个新迁移以影响这些初步更改：`add-migration EncryptionMigration_Step5a_DropTargetedFields`。

在生成的迁移中，第一条语句将是删除索引的语句。只需注释掉该语句。其余语句应该是六个目标字段的删除列语句（见图 10-32）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig32_HTML.jpg](img/491632_2_En_10_Fig32_HTML.jpg)

图 10-32

该迁移的 `Up` 方法中仅有删除索引语句和六条删除列语句。删除索引语句已被注释掉

确保情况确实如此，并且你已经注释掉了删除语句，然后运行 `update-database` 命令。迁移完成后，你就可以重新创建列了。你可能还需要检查数据库，以确认字段已按预期删除。

#### 步骤 2：重新创建目标字段

回到 `Employee.cs` 类，取消所有目标字段的注释。将每个字段的数据类型改为 `byte[]`（见图 10-33）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig33_HTML.jpg](img/491632_2_En_10_Fig33_HTML.jpg)

图 10-33

原始属性已恢复，类型变为 `byte[]`，而非原来的类型

接下来，你需要回到 `AdventureWorksContext`，找到之前为每个字段注释掉的 Fluent API 代码。取消映射的注释，但删除所有字段中关于类型或长度的信息，只保留注释和列名映射等内容。以下代码是这六个字段的新映射。复制时要小心，因为它们在上下文中并不连续，注意不要删掉不受此操作影响的列（例如，不要意外清除 `ModifiedDate`）。另外，不要更改其他任何字段的类型。你修改的 Fluent API 代码必须只与要迁移的字段直接相关。

```
entity.Property(e => e.BirthDate)
.HasComment("Date of birth.");
entity.Property(e => e.Gender)
.IsRequired()
.HasComment("M = Male, F = Female");
entity.Property(e => e.HireDate)
.HasComment("Employee hired on this date.");
entity.Property(e => e.JobTitle)
.IsRequired()
.HasComment("Work title such as Buyer or Sales Representative.");
entity.Property(e => e.MaritalStatus)
.IsRequired()
.HasComment("M = Married, S = Single");
entity.Property(e => e.NationalIDnumber)
.IsRequired()
.HasColumnName("NationalIDNumber")
.HasComment("Unique national identification number such as a social security number.");
```

在 `Employee` 模型上恢复了新属性，并按上述内容放置好 Fluent API 代码后，运行命令 `add-migration EncryptionMigration_step5b_RestoreTargetColumnsAsVarBinaryMax`。

生成此迁移时，你应该会看到预期的六个添加列语句，所有列类型都是 `varbinary(max)`。确认无误后，运行 `update-database` 命令应用更改。

迁移运行后，刷新表以确保这些列以 `varbinary(max)` 类型存在（见图 10-34）。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig34_HTML.jpg](img/491632_2_En_10_Fig34_HTML.jpg)

图 10-34

原始列已恢复，现在类型为 `varbinary(max)`

验证列已就位后，在 SSMS 中对表运行以下 T-SQL 查询：

```
OPEN SYMMETRIC KEY AW_ColumnKey
DECRYPTION BY CERTIFICATE AW_tdeCert;
SELECT BusinessEntityID, LoginID,
ISNULL(CONVERT(nvarchar(15), decryptbykey([NationalIDNumber])), '') [NationalIDNumber], [NationalIDNumberBackup],
ISNULL(CONVERT(nvarchar(50), decryptbykey([JobTitle])), '') [JobTitle], [JobTitleBackup],
ISNULL(CONVERT(DateTime, decryptbykey([BirthDate])), null) [BirthDate], [BirthDateBackup],
ISNULL(CONVERT(nvarchar(1), decryptbykey([MaritalStatus])),'') [MaritalStatus] ,[MaritalStatusBackup],
ISNULL(CONVERT(nvarchar(1), decryptbykey([Gender])),'') [Gender],[GenderBackup],
ISNULL(CONVERT(datetime, decryptbykey([HireDate])), null) HireDate,[HireDateBackup]
FROM [AdventureWorks].[HumanResources].[Employee]
CLOSE ALL SYMMETRIC KEYS
```

该查询显示原始列中没有数据，同时也让您初步了解如何在查询中使用密钥和证书对数据进行解密。

### 任务 6：选择备份数据，转换为加密数据，并存储到原始列中

此步骤中，您将运行一个迁移，对存储在备份列中的数据进行加密，并将其放入现在保存加密数据的 `varbinary` 列中。

#### 步骤 1：将备份列中的所有数据加密到新的原始列中

使用命令 `add-migration EncryptionMigration_Step6_EncryptBackupDataIntoOriginalColumns` 创建一个新的迁移。该迁移应为空白。

在迁移的 `Up` 方法中，您将运行一些自定义 SQL 将备份数据移动到目标列中。为此，需要在移动数据的同时对其进行加密。

此过程的重要操作是：首先打开对称密钥以允许加密过程，并指定用于加密的证书。在上一步末尾的快速检查中，您使用了相同的过程。您还使用了内置函数 `decryptByKey` 进行解密。在这里，您将反过来使用 `encryptByKey` 函数对数据进行加密。

打开和关闭密钥的简单命令是：`OPEN SYMMETRIC KEY AW_ColumnKey`、`DECRYPTION BY CERTIFICATE AW_tdeCert;` 用于打开加密，以及 `CLOSE ALL SYMMETRIC KEYS` 用于结束在查询会话中使用密钥进行加密和解密的能力。

要将脚本放入正确位置，请转到迁移的 `Up` 方法并添加以下代码：

```
migrationBuilder.Sql(@"OPEN SYMMETRIC KEY AW_ColumnKey
DECRYPTION BY CERTIFICATE AW_tdeCert;
UPDATE [HumanResources].[Employee]
SET [NationalIDNumber] = encryptByKey(Key_GUID('AW_ColumnKey'), CONVERT(varbinary(max), [NationalIDNumberBackup]))
,[JobTitle] = encryptByKey(Key_GUID('AW_ColumnKey'), CONVERT(varbinary(max), [JobTitleBackup]))
,[BirthDate] = encryptByKey(Key_GUID('AW_ColumnKey'), CONVERT(varbinary(max), [BirthDateBackup]))
,[MaritalStatus] = encryptByKey(Key_GUID('AW_ColumnKey'), CONVERT(varbinary(max), [MaritalStatusBackup]))
,[Gender] = encryptByKey(Key_GUID('AW_ColumnKey'), CONVERT(varbinary(max), [GenderBackup]))
,[HireDate] = encryptByKey(Key_GUID('AW_ColumnKey'), CONVERT(varbinary(max), [HireDateBackup]))
CLOSE ALL SYMMETRIC KEYS; ");
```

请注意，函数 `encryptByKey(Key_GUID('keyname'), ….)` 允许您使用对称加密密钥。另请注意，脚本的第一部分通过证书打开密钥，最后一部分关闭所有密钥。今后，在 SSMS 和存储过程中，要获取或插入/更新这些加密列中的数据，都需要使用类似的命令。

使用 `update-database` 命令运行迁移。

#### 步骤 2：验证数据

迁移应用后，运行任务 5 末尾执行的脚本，查看数据如何转移到列中。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig35_HTML.jpg](img/491632_2_En_10_Fig35_HTML.jpg)

图 10-35

这些列现在已恢复数据

为了进一步验证加密是否有效，请在新的查询窗口中直接对表运行 `select top 1000`，而不使用密钥。您应该会看到类似图 10-36 所示的结果。

![../images/491632_2_En_10_Chapter/491632_2_En_10_Fig36_HTML.jpg](img/491632_2_En_10_Fig36_HTML.jpg)

图 10-36

数据已加密，没有证书、密钥和解密函数则无法恢复

### 任务 7：清理表

现在您已成功对目标字段进行了表加密，是时候删除备份列了。

#### 步骤 1：从 Employee 模型中移除属性

回到 `Employee.cs` 模型，删除任务 2 中添加的那些表示备份字段的属性。


#### 步骤 2：创建迁移并更新数据库

从 `Employee` 模型中移除临时存储列后，运行命令 `add-migration EncryptionMigration_Step7_DeleteBackupColumns`。这将生成一个包含六条删除备份列语句的迁移，且不包含其他内容。

确认该迁移仅用于删除备份列无误后，运行 `update-database` 命令。

### 活动 10-2 总结

在本活动中，你学习了如何在 `AdventureWorks` 数据库中围绕六个敏感列构建 TDE。

你遵循了迁移策略以确保数据得以保留，并成功加密了数据，且在加密后仍能在查询中处理这些数据。

## 章节总结

在本章中，你学习了两种非常重要且不同的数据库表数据加密方式。第一种加密方式是使用始终加密，第二种是使用 TDE。

在应用这两种加密方式时，你看到始终加密易于应用，但可能在性能方面存在一些不足。同时，你也看到 TDE 的设置稍显复杂，但一旦部署完成，它便是一种非常强大且高效的静态数据加密与解密方式。

### 重要要点

完成本章学习后，你应该掌握以下内容：

-   始终加密数据库
-   处理与数据转换相关的迁移
-   使用 Fluent API 进一步定义索引和列约束
-   如何利用 `EncryptByKey` 和 `DecryptByKey` 进行 TDE 加密
-   创建用于加密的证书和密钥

### 结语

在学习了如何构建强大的数据解决方案并掌握了数据加密之后，下一步你需要学习的是通过两种关键模式——仓储模式和工作单元模式——来构建更健壮的数据解决方案。你将在下一章中了解这些内容。

