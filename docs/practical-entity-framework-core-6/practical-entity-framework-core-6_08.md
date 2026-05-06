# 5. 约束、键和关系

在本章中，你将学习如何使用数据注解（Data Annotations）进一步从代码层面约束数据库结构。此外，你还将学习如何在模型中轻松构建一些关系，这些关系会直接转换为数据库中的关系。

当你完成本章学习后，你将能够正确地创建实体，不仅指定类型，还能添加进一步的约束，例如主键和外键、限制字符串长度等。此外，你还将学习如何强制执行必填字段和默认值，以及如何在代码中构建一对多和一对一关系，并在 `EF` 中强制执行。

再次提醒，本书目前聚焦于 `EF Core 6` 版本的 Entity Framework；但是，你在本级别所做的所有操作，同样可以在 `EF Core 3`、`EF Core 5` 甚至 `EF6`（如果你恰好在维护遗留代码库）中以相同或非常相似的方式完成。

## 约束数据以增强解决方案

到目前为止，在本书中你只在唯一的模型 `Item` 上创建了属性。你可以毫无问题地使用 `Item` 类；然而，正如你可能预期的那样，所有内容都使用默认模式通常不被视为首选方式。因此，你需要更多地学习如何构建模型，以便以更优的方式构建解决方案。

将 `Item` 的属性保留在默认状态的一个问题是没有任何约束。在处理数据库时，约束数据意味着你需要对其进行锁定，以便只允许进行适当的操作。你将在本章中详细研究的一些约束示例如下：

*   大小限制——例如，字符串的最小和最大长度
*   值约束——即数值字段上可接受值的最小值、最大值和范围
*   默认值——例如确保一个 bit 类型默认总是 true 或 false

在处理这些约束中的每一个时，你都需要评估你的系统，以确保你应用到数据库的约束是合理的。在维护现有项目时，你也很可能需要依赖其中一些约束，以避免进行进一步的操作来保护现有数据。


### 大小限制

在本章末尾的活动中，你将学习如何为字符串属性设置大小限制。这一点非常重要，尽管你在之前的活动中尚未应用过这种约束。

你可能已经注意到，在原始数据库中，所有字符串字段的值都是 `NVARCHAR(MAX)`。虽然这确实是一种可行的方案，但使用无限制的大小既不必要，也被视为不良实践。

大多数情况下，字符串字段不需要超过 250、500 或 1000 个字符。另一些场景中，你可能需要 4000 或 8000 个字符来容纳更长的输入，比如 `Notes` 或 `Comments` 字段。然而，几乎没有任何理由需要为单个列分配 2GB 的存储空间。

算一下就知道，1GB 有十亿字节，那么 2GB 就是 *二十亿可用字节*。使用 `NVARCHAR` 可以支持 `unicode` 字符，这在需要存储复杂字符（如变音符号、西里尔字母、阿拉伯字母、中文汉字或其他类似字符）时非常有用。顺便提一下，`VARCHAR` 数据类型只能存储 `非 unicode` 字符。无论你使用哪种数据类型，你都极不可能需要在一个字段中存储一整部小说的文本，更不用说在同一张表上还需要多个无长度限制的字段了。

更进一步说，`unicode` 字符每个字符占用两个字节，而 `非 unicode` 字符每个字符只需一个字节。假设你使用 `NVARCHAR`，那么当字段被设为 `NVARCHAR(MAX)` 时，你可以在单个字段中存储 *十亿个字符*。幸运的是，大多数数据库实例会根据需要自动扩容，而不是在创建列时就完全占用 2GB 的分配空间。即便如此，你真的希望每一行都拥有一个或多个可以扩展至 2GB 的字段吗？*SQLExpress* 数据库以及 Azure 最便宜套餐的总容量也只有 2GB，因此如果让一个字符串列就耗尽全部容量，那将是非常糟糕的。

想象一下，你拥有人类最强大的超级计算机，并且配备了无限的存储空间，这样一来，大小限制就不再是约束文本字段的理由了。那么在这种情况下使用 `NVARCHAR(MAX)` 还会有问题吗？答案仍然是毫无疑问的“会”。

作为一名数据库开发者，你不仅要考虑存储数据时会发生什么，还要考虑在查询中获取或解析数据时会发生什么。假设你只有少数几个无长度限制的列，并且其中许多列已经变得非常庞大（比如，每个列都因为某种原因存储了一整部小说的文本），那么当你运行一个查找部分匹配的查询（例如“`WHERE field like '%contains_text%'`”）时，会发生什么？

可以合理推断，在一个数据没有得到恰当约束的系统中，上述查询很快就会变得毫无用处。由于需要在多行中搜索可能无限长的文本，执行时间会迅速呈指数级增长，远超合理的响应时间（想象一下，在一个以纯文本字段存储了所有 *星球大战* 系列书籍全文的数据库中搜索“jedi”这个词，需要花费多长时间，又会返回多少结果）。

要限制字符串字段的长度，只需添加一个名为 `StringLength` 的数据注解，将其作为属性应用到模型中任何字符串属性的上方，代码如下：

```
[StringLength()]
```

此外，大多数注解都支持添加错误消息，当验证失败时，该消息会作为默认错误信息发送给 UI 客户端，例如：

```
[StringLength(50, ErrorMessage = "The value of this field is limited to 50 characters")]
```

### 值约束

除了大小限制，另一类重要的约束是对列预期值的限制。这个值可以是任何形式，例如限制数值的取值范围（比如最小值和最大值）。也可以简单到确保字段不能设置为 *null*。

必填字段通过简单的 `[Required]` 属性来创建，该属性引用必填的*数据注解*，并放置在任何现有属性的上方。每当数据库字段需要存储非 *null* 的值时（例如*主键*或*外键*），就应该使用该属性。

用于在代码中设置属性最小值和最大值约束的数据注解是 `Range` 属性。例如，范围从 0 到最大整数的写法为 `[Range(0, int.MaxValue)]`。在任何范围注解中，第一个数字是最小值，第二个数字是最大值。

### 默认值

约束数据的最后一个考量因素是未设置列的默认值。在一个成熟的系统中，这一点极其重要，因为行中的 null 值或不准确的值可能会给现有代码库和用户带来许多问题。

当你向任何新表或现有表添加字段时，可以对该字段设置约束以强制执行默认值。在很多情况下，这种方法可以为你省去不少麻烦。

该功能的一个关键用途是：向一个已有数据的现有表添加一个需要赋值的新字段。这个字段可以是一个易于管理的字段，比如一个 `IsActive` 布尔标志；也可能更复杂，比如一个用于存储用户偏好 ID 的数字，该 ID 来自一个预定义的选项列表，并引用另一个表中存储的可用选项。

对于第一种情况，你可以简单地将每一行的默认值设为 active（激活）。第二种情况则永远不会那么简单，因为针对现有数据的每种选择都会带来连锁影响。如果你默认设为一个简单值会怎样？如果你在选项中添加一个“未设置”元素呢？这在当前系统中将如何工作？

添加默认值也可以通过数据注解完成，写法如下：

```
[DefaultValue()]
```


### 其他数据注解

除了已讨论过的数据注解外，还有一些需要了解的其他数据注解。在每种情况下，这些注解的存在都是为了对可存入数据库的内容施加进一步的约束。其中几个注解的主要区别在于：虽然约束仍然适用，但在某些情况下，约束是在代码层面而非数据库层面实现的。

`StringLength`、`Range` 和 `DefaultValue` 特性各自对底层数据库结构产生了特定的影响。但如果你只想允许电子邮件地址、邮政编码、电话号码或其他特殊类型的数据存入字段呢？在这种情况下，你可以使用另一个注解，但请记住，这些注解并不在数据库层面生效。例如，限制为电子邮件地址可以轻松地通过以下特性实现：

```
[EmailAddress(ErrorMessage = "Invalid Email Address")]
```

在此情况下，如果输入不符合预定义的电子邮件地址格式，你的代码将阻止插入和更新操作。然而，数据库仍然只存储 `NVARCHAR` 或 `VARCHAR`，并不包含关于该字符串格式的任何其他信息。

其他需要注意的一些注解/特性包括：

*   `RegularExpression` – 格式必须与你的表达式匹配，模型状态才能有效。
*   `Display` – 设置用于替换 UI 中字段显示文本的文本。如果你有一个像 `FirstName` 这样的字段，并希望显示“名字”，这非常有用。
*   `Table` – 如果需要，可以将表命名为与模型不同的名称（影响数据库结构）。
*   `Index` – 对列应用索引（影响数据库结构）（将在下一节展示）。
*   `NotMapped` – 允许存在一个不在数据库中跟踪的字段。
*   `Compare` – 用于确保一个字段与另一个字段相同（例如，为用户创建密码时通过第二次输入进行验证）（不影响数据库结构）。

通过查看 `DataType` 枚举可以找到更多注解：[`https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.datatype?view=netcore-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.datatype%253Fview%253Dnetcore-6.0)。

通过查看此处的 `DataAnnotations` 文档可以找到相关特性：[`https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations%253Fview%253Dnet-6.0)。

## 使用数据库表中的键实现唯一性和关系结果

如果你已完成前面章节的活动，应该已经看到使用 `Id` 字段如何在 `Items` 表上生成主键。然而，有时你需要做的不只是定义主键。

默认情况下，`Id` 字段将隐式成为主键。除了隐式生成之外，你也可以显式定义键。这可以通过将 `[Key]` 注解作为特性来实现。

但是，假设你有一个连接表，并且希望在这两个 ID 上创建一个组合键。在 `EF6` 中，可以通过几种方式使用数据注解来实现这一点。第一种方法是使用 `[Key]` 特性配合列顺序 `[Column(Order=n)]`（顺序对键进行分组）。问题在于，如果已经定义了主键，则不能使用此方法。第二种方法是使用索引注解作为特性。这是在 `EF6` 中创建组合键的好方法，但不幸的是，在撰写本文时，它在任何版本的 `EFCore` 中都无法实现。要在本章后面的最终活动中创建组合键，你必须使用 Fluent API。

索引允许我们告诉数据库表中哪些字段最重要，以便数据库可以使用这些字段预编译一些统计信息。这可以实现更高效的查询，尤其是在这些字段对搜索结果至关重要的场景中。此外，索引还可以用于确保列组合的唯一性。

为任何字段单独应用索引，只需对该字段添加 `[Index]` 注解特性即可。在创建组合键或非聚集索引时，你可以使用带有顺序的 `[Index]` 注解（就像之前带列顺序的键一样），并且还可以设置第三个属性，通过唯一约束使组合唯一。例如，考虑这样一个系统：你有一些具有唯一对象组（比如电影与演员）的项目，并且你创建了一个名为 `ItemObjects` 的表，用于存储各种演员的名字以及你在各个对象中关心的其他常见属性。在这种情况下，你需要一个多对多关系来将对象和项目存储在一起，并且不希望创建重复的关系。为了实现这一点，你可以在名为 `ItemObjects` 的连接表中使用如下设置：

```
[Index("IX_ItemObjectUnique", 1, IsClustered = false, IsUnique = true)] public int ItemId {get;set;}
[Index("IX_ItemObjectUnique", 2, IsClustered = false, IsUnique = true)] public int ActorId {get;set;}
```

通过创建索引并确保其唯一性，你可以确保记录不会具有重复的索引键。现在，你已经对约束和键有了很好的理解，接下来可以研究在数据库表之间建立关系需要做些什么。

## 处理关系数据

你为业务线应用程序构建的大多数系统都需要某种类型的关系数据。订单需要带有数量的商品。地址需要州/省和地区/国家。用户偏好需要选项。SaaS 系统通常具有版本、功能和多租户等特性。虽然可以在不使用 RDBMS（此处可理解为 NoSQL）的情况下实现解决方案，但如果你使用 Entity Framework，你也会处理关系数据。

### 第一、第二和第三范式

快速深入关系数据库理论将有助于你理解规范化以及第一范式（1NF）、第二范式（2NF）和第三范式（3NF）之间的区别。此外，还有第四范式（4NF）和 Boyce-Codd 范式（BCNF）等其他规范化模式。

在大多数业务应用程序中，既实用又高效的规范化最深层次是 3NF。因此，本书在正文中不会涉及 4NF 或 BCNF，但如果规范化对你而言很重要或很有趣，你可能希望进一步研究它们。同样需要注意的是，ORM 默认违反 BCNF 和 4NF，以提高效率并适应实际使用场景，这也是本书不再深入讨论它们的另一个原因。

### 第一范式（1NF）

1NF 是最简单的规范化形式。要满足 1NF，数据库表中的每一行必须具有唯一键，并且其余字段的任意组合都不能与其他任何行完全相同。

查看 `AdventureWorks` 数据库，其中有一个 `Production.Location` 表，包含几个字段：`LocationID`、`Name`、`CostRate`、`Availability` 和 `ModifiedDate`。`LocationID` 字段是唯一键，可以假设虽然 `CostRate`、`Availability` 和/或 `ModifiedDate` 可能存在重复，但 `Name` 字段很可能不会重复。即使 `Name` 字段重复，只要 `CostRate` 和 `Availability` 不同，该表仍然满足 1NF。因此，这个表是 1NF 的一个很好的例子。但请注意，`CostRate` 和 `Availability` 等字段可能在多行中具有相同的值（例如 0.00、120.00、12.25）。图 [5-1] 展示了 `Production.Location` 表。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig1_HTML.jpg](img/491632_2_En_5_Fig1_HTML.jpg)

图 5-1

来自 `AdventureWorks` 的 `Production.Location` 表，作为第一范式（1NF）的示例

### 第二范式（2NF）

2NF 要求表已经满足 1NF，并且避免出现可以直接关联到表中另一列的重复数据。例如，在 `AdventureWorks` 中，表 `Person.Address` 有一个字段 `StateProvinceId`。假设除了跟踪 `StateProvinceId` 之外，你还将州或省的名字也作为一个字段来跟踪。那么如果 `StateProvinceId` 发生变化，州或省的名字字段也必须随之变化。

另一个违反 2NF 的例子可能是：一个名为 `FullAddress` 的字段，它仅仅是表中两个字段 `AddressLine1` 和 `AddressLine2` 的组合。在这种情况下，如果任一地址行发生变化，`FullAddress` 也必须变化。

以下查询展示了 `Person.Address` 表在同时包含 `StateProvinceName` 时可能出现的违反 2NF 的情况：

```sql
SELECT pa.AddressID, pa.AddressLine1, pa.AddressLine2, pa.AddressLine1 + ' ' + COALESCE(pa.AddressLine2, '') as FullAddress
, pa.City, pa.StateProvinceID, psp.[Name] as StateProvinceName
, pa.PostalCode, pa.SpatialLocation, pa.rowguid, pa.ModifiedDate
FROM Person.Address pa
LEFT JOIN Person.StateProvince psp on pa.StateProvinceID = psp.StateProvinceId
```

图 [5-2] 展示了执行该查询的结果。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig2_HTML.jpg](img/491632_2_En_5_Fig2_HTML.jpg)

图 5-2

`Person.Address` 表可能以几种不同方式违反第二范式（2NF）时的样子

在 `AdventureWorks` 中还有另一个避免了违反 2NF 的例子。这种情况在我们的日常工作中更为常见，并且非常类似于我们将在示例中构建的内容。

表 `Person.StateProvince` 的设计符合 2NF。例如，该表的主键是 `StateProvinceID`，然后，不是重复 `Country` 名称或 `Territory` 名称这样的数据，而是通过与表 `Person.CountryRegion` 和 `Sales.SalesTerritory` 的外键关系来引入这些信息。

通过遵循这种规范化，可以推导出 `Country` 和 `Territory` 的名称，但如果因某种原因国家名称或区域名称发生变化，则不需要在 `StateProvince` 表中更改额外的字段。图 [5-3] 突出显示了 2NF 的一个示例。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig3_HTML.jpg](img/491632_2_En_5_Fig3_HTML.jpg)

图 5-3

`Person.StateProvince` 表遵循第二范式（2NF）

### 第三范式（3NF）

3NF 试图进一步将 2NF 分解为唯一的列组（即数据库中不存在传递依赖），从而避免因相关数据变化而导致组合数据损坏或无法计算的问题。对我而言，这有点令人困惑，所以你可以从审计数据库的角度来思考，可能会有帮助。

例如，在 `AdventureWorks` 中，表 `Sales.SalesOrderHeader` 包含列 `SubTotal`、`TaxAmt`、`Freight` 和 `TotalDue`。已知 `TotalDue` 是根据 `SubTotal`、`TaxAmt` 和 `Freight` 计算得出的，这存在几个潜在的规范化问题：要么该表违反了 2NF（如果因某种原因 `SubTotal`、`Tax` 和/或 `Freight` 发生变化，`TotalDue` 也会变化），要么违反了 3NF。由于 `TotalDue` 字段是计算得到的，2NF 的问题基本上被消除了，因为该值会自动更新。

然而，由于 `TaxAmt` 字段很可能等于 `SubTotal` 乘以客户居住的 `StateProvince` 送货地址的 `TaxRate`，并且很可能在订单处理时计算，因此问题就变成了一个没有 3NF 情况下的审计问题。

查看 `Sales.SalesTaxRate` 表，其中有一个列 `TaxRate` 和一个指向 `StateProvinceId` 的外键。如果某个 `StateProvince` 的立法发生变化，提高了该地区的 `TaxRate`，会发生什么？在这种情况下，新的 `TaxRate` 将用于未来的订单，但原始计算中使用的旧税率来生成 `TaxAmt`。正因如此，由于 `TaxRate` 的变化，在审计期间原始 `TotalDue` 金额很可能会显示为不同的金额。图 [5-4] 展示了违反 3NF 的情况。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig4_HTML.jpg](img/491632_2_En_5_Fig4_HTML.jpg)

图 5-4

当一个表中的某个字段依赖于另一个表中的值，而那个表又依赖于第三个表时，就会发生违反 3NF 的情况。当第三个表发生变化并导致相关表发生变化时，最终的依赖关系也会受到影响

如果 `Sales.SalesOrderHeader` 表符合正确的 3NF，则税率会在下单时存储，以便能够使用下单时的税率乘以小计来正确计算应付总额。

为了更清楚，请考虑以下销售值。

假设 `SubTotal` 为 99.99，原始销售时的 `TaxRate` 为 7%。在这个例子中忽略 `Freight`，`TotalDue` 将是 99.99 美元 + (99.99 美元 * 0.07)，约等于 106.98 美元。现在假设立法通过，税率提高到 8%，并相应地更新了 `TaxRate` 列。然后一位审计员看到 `SubTotal` 为 99.99 美元，`TaxRate` 为 8%。根据这些数字预期的 `SubTotal` 大约为 107.98 美元。该值因依赖关系而发生了变化。如果没有审计跟踪，这可能会给公司带来严重问题。

虽然理解 1NF、2NF 和 3NF 之间的区别远远超出了本书的深度，但在创建实体时了解它们非常重要。有了这些了解，你现在可以开始创建正确的、规范化的关系了。

### 关系类型

在处理关系数据时，你可以利用三种类型的关系。它们分别是：

*   一对一
*   一对多
*   多对多

这三种关系各有不同的用途，并且在代码优先的实现方式中很容易构建。它们的构建方式与模型之间如何引用代码直接相关。此外，在多对多关系中，你可以显式定义连接表，也可以依赖表的隐式创建。在大多数情况下，即使最终结果是一对一的关联，你也会使用一对多或多对多关系。不过，你也应该了解一对一关系的工作原理，以便在需要时进行设置。

另外，从 `EF Core 5` 开始，围绕这些关系增加了一个新特性，使得处理它们更加容易。使用 `EF Core 5`，你现在可以创建多对多关系，而无需显式映射连接表。例如，在 `EF Core 5` 之前，如果你想建立多对多关系，你需要创建三个实体——左表、右表，以及用于映射左右表关系的连接表。而在 `EF Core 5`（以及 `EF Core 6`）中，你只需在每个模型中将另一张表引用为 `ICollection<T>`，`EF Core 6` 就会通过自 `EF Core 5` 起新增的功能隐式创建连接表。如有必要，你仍然可以在连接表上进一步定义字段。

### 一对一关系

当两张表直接关联，且每张表中只有一行数据参与连接时，一对一关系非常有用。这种关系通过一张表中的主键和另一张表中的外键构建，为了实现真正的一对一，关系应该双向成立（两张表都通过外键修改，以关联对方表中唯一匹配的行）。

一对一关系通常用于提供额外的属性，以进一步定义某个对象，这些属性组合起来可以创建更详细的对象实现。

`AdventureWorks` 中一对一关系的例子：`Person.BusinessEntity` 与 `Person.Person` 之间，`Person.Person` 与 `HumanResources.Employee` 之间，以及 `HumanResources.Employee` 与 `Sales.SalesPerson` 之间。在这种设置下，每个 `Person.BusinessEntity` 都有一个 `ID`，该 `ID` 用于直接关联 `Person.Person` 表中更详细的个人信息，再关联到 `HumanResources.Employee` 表中的更多细节，最后，如果该员工是销售员，则关联到 `Sales.SalesPerson` 表中的更多信息。这样，一个 `BusinessEntity` 就可以拥有 `Person` 的属性（`Title`、`FirstName`、`LastName`）以及 `Employee` 的详细信息（如 `HireDate` 和 `VacationHours`）。最后，如果该员工恰好是销售员，还可以进一步关联其 `TerritoryID` 和 `CommissionPct`。图 5-5 展示了这些表如何逐层形成一对一关系，每一层都进一步定义了该人员的更多细节。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig5_HTML.jpg](img/491632_2_En_5_Fig5_HTML.jpg)

图 5-5

`Person.BusinessEntity` 与 `Person.Person` 之间存在一对一关系，`Person.Person` 又与 `HumanResources.Employee` 存在一对一关系，而 `HumanResources.Employee` 与 `Sales.SalesPerson` 之间也存在潜在的一对一关系。每张表都在原始实体的基础上进一步定义了更多细节。

### 一对多关系

在处理关系数据时，一对多关系可能是最常见的关系类型。通常，一对多关系依赖一个关键对象，然后通过选项对其进行配置或进一步定义。在构建 UI 中选择项的下拉列表或选项列表时，可以轻松地建立一对多关系。例如，在 `AdventureWorks` 中，`Sales.SalesOrderHeader` 与 `Sales.SalesOrderDetail` 之间存在一对多关系。对于每个销售订单标题，你都可以根据需要添加任意多个相关的细节来完成订单。图 5-3 中已经展示了一个更简单的例子：`Person.CountryRegion` 表与 `Person.StateProvince` 之间是一对多关系，而 `Sales.SalesTerritory` 表与 `Person.StateProvince` 之间也是一对多关系。图 5-6 展示了 `SalesOrderHeader` 到 `SalesOrderDetail` 的一对多关系。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig6_HTML.jpg](img/491632_2_En_5_Fig6_HTML.jpg)

图 5-6

`AdventureWorks` 数据库中的一对多关系示例：`Sales.SalesOrderHeader` 表与 `Sales.SalesOrderDetail` 表之间，一个 `SalesOrderHeader` 条目可能关联多个 `SalesOrderDetail` 条目。

### 多对多关系

与其他两种关系类型相比，多对多关系稍微复杂一些。在任何多对多关系中，都存在一张连接表，用于关联两个独立的实体，关系的每一侧都是从实体表到连接表的一对多关系。

这张连接表允许两个实体之间建立双向关系。第一张表可以通过连接表中的分组来连接并获取第二张表中所有匹配的元素，第二张表也可以反向进行同样的操作。

以一个简单的例子来说，我们可以将多对多关系用于用户偏好设置等场景。我们可以查找设置了某个偏好值的所有用户，也可以查找某个用户的所有偏好。这对于正确地映射数据非常有用。

`AdventureWorks` 中的一个示例：`HumanResources.Employee` 表与 `HumanResources.Department` 表之间存在多对多关系。这意味着一名员工可能有在多个部门工作的历史记录，或者一个部门可以轻松地映射到所有当前和过去的员工。你可以从任一侧执行查询，只要数据通过 `HumanResources.EmployeeDepartmentHistory` 表正确连接，你就能从查询中获得有效结果。图 5-7 展示了 `Department` 和 `Employee` 之间通过连接表 `EmployeeDepartmentHistory` 建立的多对多关系。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig7_HTML.jpg](img/491632_2_En_5_Fig7_HTML.jpg)

图 5-7

`Employee` 到 `Department` 的关系是多对多关系，`EmployeeDepartmentHistory` 表作为该关系的连接表。这样，一名员工可以有多个部门的历史记录，或者一个部门可以轻松地映射到当前和/或过去的员工。

### 关于关系与规范化的几点思考

在使用任何 `RDBMS` 时，为了有效地处理数据，建立正确的关系至关重要。通过了解不同类型的规范化和可用的关系，你将能够根据需要构建最佳解决方案。

由于存在多种规范化形式，你还需要在“可行方案”与“期望效率”之间找到平衡。作为数据库开发人员，你的职责是理解：如果要将数据库设计为达到 `3NF`、`BCNF` 或 `4NF` 会带来哪些权衡，而如果只使用 `1NF` 规范化策略又可能引发哪些问题。


## 活动 5-1：为 `Item` 模型添加长度、范围等约束

在此活动中，你将再次深入 `Item` 类，以构建更完善的数据库结构。这将让你了解如何在模型中使用一些常见的数据注解来约束数据库实体。

通过本活动，你将能够设置字符串字段的最小和最大长度，了解如何使字段成为必需字段或键，设置数据的范围限制，还将知道如何为表中的列应用默认值。借助 EFCore6 和数据注解，你可以在任何代码优先的数据库开发项目中完成所有这些工作。

### 创建约束

到目前为止，你尚未创建任何约束，这使得数据字段可以没有任何限制地构建，包括必需值或空值。此外，字符串字段被设置为默认的 `NVARCHAR(MAX)`，这并不理想——正如前文所述。

在本活动中，你将学习如何创建约束来限制数据，从而使应用程序更加健壮。最终，保证数据完整性将成为构建一个运行良好且无需因用户可能在表单上输入的 bug 或无效场景而大量额外支持的系统关键要素之一。例如，你不会希望一个人的年龄为负数，也不会希望你销售的某个产品价格为负数。你可能还希望每个产品都有名称，并希望对该名称的长度设置限制，以防止 UI 中因过长的文本字符串而出现溢出问题。

### 先决条件：为本活动做好准备

要开始此活动，你可以使用自己一直在编写的代码（包含前四章活动中所有实现），也可以获取 `EFCore_Activity05-1_StarterFiles`，它能让你精确地定位到本活动所需代码的起始位置。请记得查阅附录 A 以获取有关使用入门文件的更多信息。

### 任务 1：设置列的长度约束

在此第一个任务中，你将通过对 `Item` 模型类设置约束，确保字符串列不再被设为 `NVARCHAR(MAX)`，而是具有最大长度。

#### 步骤 1：确定需要约束的字段并为约束值创建常量

首先，观察数据库中的 `Items` 表。目前，`Name`、`Description` 和 `Notes` 字段的长度都是 `NVARCHAR(MAX)`。此外，如图 [5-8] 所示，`CreatedByUserId` 和 `LastModifiedUserId` 也是 `NVARCHAR(MAX)` 长度。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig8_HTML.jpg](img/491632_2_En_5_Fig8_HTML.jpg)

*图 5-8*  
当前所有字符串字段长度均为 `NVARCHAR(MAX)`

在实际场景中，如果表中已有数据，更改长度可能会出现问题，因为当你减小字段长度时可能导致数据丢失。一种避免问题的方法是通过查询快速将表中的数据选入备份表，然后在操作完成后，再将数据从备份表选回原表进行恢复。确保此类情况不出错的一个好方法是编写脚本并验证其按预期工作。你甚至可以将整个操作作为一系列迁移来执行，以确保操作能在任何环境中运行。

本例中你不必担心数据丢失，因此可以继续操作。

在添加约束之前，为了提高代码的可重用性、可测试性和整体组织性，一个好的做法是设置一些静态常量。这样就不必在代码中使用魔术数字（魔术数字是硬编码的数字，如果某人在未预料到的情况下更改它，尤其是该值在多个位置使用时，可能会引发问题）。在 `InventoryModels` 项目中，创建一个名为 `InventoryModelConstants.cs` 的文件，并向其中添加以下代码：

```csharp
public class InventoryModelsConstants
{
    public const int MAX_DESCRIPTION_LENGTH = 250;
    public const int MAX_NAME_LENGTH = 100;
    public const int MAX_NOTES_LENGTH = 2000;
    public const int MAX_USERID_LENGTH = 50;
}
```

这里你可以根据需要选择不同的数值。描述字段长度应该较短，名字字段应该更短，而备注字段应该最长。此外，假设用户 ID 是 `GUID`（长度为 32），那么 `MAX_USERID_LENGTH` 设为 32 可能就够了。如果需要更多字符，现在或将来都可以轻松扩展。为了确保有足够空间，只需设为 50。如果你特别谨慎，甚至可以设为 64。

你可能会问：“为什么类或变量不是 `static`？” 提醒一下，C# 中的 `const` 值默认就是 `static` 的。

#### 步骤 2：在 `Item` 和 `FullAuditModel` 类中为适当属性添加约束

常量设置好后，打开 `Item` 模型的 `Item.cs` 文件，在 `Name` 属性上方添加以下代码：

```csharp
[StringLength(InventoryModelsConstants.MAX_NAME_LENGTH)]
```

添加 `StringLength` 注释特性需要在该文件顶部添加 `using System.ComponentModel.DataAnnotations`，请务必添加相应的 `using` 语句。

重复操作，在 `Description` 上方添加以下代码：

```csharp
[StringLength(InventoryModelsConstants.MAX_DESCRIPTION_LENGTH)]
```

并在 `Notes` 上方添加以下代码：

```csharp
[StringLength(InventoryModelsConstants.MAX_NOTES_LENGTH, MinimumLength = 10)]
```

此示例设置了最小长度，只是为了展示可以这样做以及其效果。在实际项目中，最小长度可能留空，也可能根据解决方案的需求进行设置。

请注意，虽然最大长度在数据库架构层面会强制实施，但最小长度只能通过模型状态来强制。即使设置了此项，仍可能有人手动向表中插入一条 `Notes` 条目，其长度小于 10。另外，这里对 `Notes` 字段设置的最小长度仅用于演示，因此没有为最小长度 10 创建常量。如果需要，你也可以像对待其他字段一样，将最小长度映射为常量。

图 [5-9] 展示了应用约束后重新编写的 `Item` 模型。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig9_HTML.jpg](img/491632_2_En_5_Fig9_HTML.jpg)

*图 5-9*  
`Item` 类被配置为对其中的字符串属性强制实施最大长度

`UserId` 属性属于 `FullAuditModel` 的一部分。因此，打开 `FullAuditModel`，使用以下数据注解更新 `CreatedByUserId` 和 `LastModifiedUserId`：

```csharp
[StringLength(InventoryModelsConstants.MAX_USERID_LENGTH)]
```

确保保存并生成项目。


#### 步骤 3：创建迁移

现在所有字符串属性都已配置了最大长度，打开 `PMC`（包管理器控制台），确保已选中 `EFCore_DbLibrary` 项目，然后执行命令 `add-migration updateItem_enforceStringMaxLength`。

应当不会出现任何错误，但你会收到一条警告：“*已生成了一个操作，该操作可能导致数据丢失。请仔细检查迁移的准确性*”。这是因为你正在缩短字段的长度，如果当前存在数据长度超过新约束，这些字段将会发生数据截断。花点时间检查迁移。图 5-10 展示了迁移的部分内容，并高亮显示了迁移将如何在数据库中设置字段以强制执行最大长度。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig10_HTML.jpg](img/491632_2_En_5_Fig10_HTML.jpg)

**图 5-10**  
新迁移在许多字段上添加了长度约束

#### 步骤 4：更新数据库

确认长度约束已按预期设置后，继续执行 `update-database` 命令以将更改应用到数据库。现在执行该命令。很可能不会遇到错误，可以直接进入下一步。但是，如果当前表中存在会被截断的数据，则会出现错误，如图 5-11 所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig11_HTML.jpg](img/491632_2_En_5_Fig11_HTML.jpg)

**图 5-11**  
如果数据库中当前存在数据，迁移将无法执行

虽然刚开始这可能看起来令人恼火，但这个错误实际上是 EF 做的一件非常好的事情。你看，`PMC update-database` 命令刚刚阻止了你意外地擦除部分数据。

如果你想看到这个错误，在添加迁移之前，可以将用户 ID 的长度设置为类似 30 这样。那么数据将被截断。如果发生这种情况，此时你有几种选择。第一件事是手动清除数据（对于此测试场景是合理的，但对于生产场景则不太好）。第二种选择是编写脚本手动备份表并清除数据（如果生产场景中对数据有约束，这也不是一个很好的选择）。第三种选择是向此迁移中添加脚本，备份字符串字段，然后直接清除这些列中的数据，最后恢复数据。长期来看，这同样不太可能顺利工作。第四种选择是编写脚本删除所有关系，备份数据，运行迁移，然后恢复数据，最后恢复关系。在真实的生产环境中，最后一种选项可能是你所需要的。在这里，执行任何选项都不会有什么损失，因为只有一个表，而且数据是易失的，可以通过运行程序轻松恢复，程序会确保你的默认记录。为了模拟你在真实世界中的操作，可以将以下代码添加到迁移的顶部（除非遇到错误，否则不要这样做；如果遇到错误，请确保适当地增加字段长度以避免截断数据）：

```
migrationBuilder.Sql("SELECT * INTO ItemsBackup FROM Items");
migrationBuilder.Sql("DELETE FROM Items");
```

你也可以运行一个快速脚本来确保删除所有关系。

在迁移结束时，再添加还原语句（这些语句未经测试，仅供说明，可能包含一些小错误）：

```
migrationBuilder.Sql("SET IDENTITY_INSERT Items ON");
migrationBuilder.Sql("INSERT INTO Items (Id, Name, CurrentOrFinalPrice, Description," +
"IsOnSale, Notes, PurchasePrice, PurchasedDate, Quantity, SoldDate," +
"CreatedByUserId, CreatedDate, IsActive, LastModifiedDate, LastModifiedUserId)" +
"SELECT * FROM ItemsBackup");
migrationBuilder.Sql("SET IDENTITY_INSERT Items OFF");
migrationBuilder.Sql("DROP TABLE ItemsBackup");
```

如果你对删除表感到紧张，可以避免删除表，稍后手动删除即可。此时也可以添加语句来恢复任何关系。一旦代码就位，就可以继续更新，只要在从备份重新插入数据时不再截断任何数据，它就应该能工作。

无论如何，到现在你应该已经设置了新的约束并应用了迁移。图 5-12 显示了 SSMS 中数据库表上的新约束已经生效。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig12_HTML.jpg](img/491632_2_En_5_Fig12_HTML.jpg)

**图 5-12**  
迁移按预期应用，现在数据库字段已设置为字符串值设置了合适的最大长度

与其他活动一样，在活动的任务结束时，将更改签入源代码管理是一个很好的习惯，可以为将来任务中出现问题时创建一个安全的恢复点。

### 任务 2：为数值字段创建范围

在处理数据库时，通常会有一些字段需要进一步约束，以限制合理的数值范围。例如，数量不应为负数，而且你可能希望锁定商品的价格使其也不为负数。

#### 步骤 1：为数量和价格字段添加范围值

同样，你不希望使用魔法数字，因此在本步骤中，你将首先在 `InventoryModelsConstants` 文件中为最小/最大数量和价格添加一些常量。将以下代码添加到常量类中 `MAX_USERID_LENGTH` 之后：

```
public const int MINIMUM_QUANTITY = 0;
public const int MAXIMUM_QUANTITY = 1000;
public const double MINIMUM_PRICE = 0.0;
public const double MAXIMUM_PRICE = 25000.0;
```

接下来，将约束添加到 `Item` 类中的相应字段上。

在 `Quantity` 字段上方，按如下方式添加约束：`[Range(InventoryModelsConstants.MINIMUM_QUANTITY, InventoryModelsConstants.MAXIMUM_QUANTITY)]`

在 `PurchasePrice` 和 `CurrentOrFinalPrice` 上方，添加以下代码：

```
[Range(InventoryModelsConstants.MINIMUM_PRICE, InventoryModelsConstants.MAXIMUM_PRICE)]
```

再次说明，这些范围值不会在表上生成约束，而只是你的代码在模型状态中需要遵守的约束，你可以通过检查确保没有错误数据保存到数据库中。为了清晰起见，图 5-13 显示了当前的 `Item` 类。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig13_HTML.jpg](img/491632_2_En_5_Fig13_HTML.jpg)

**图 5-13**  
为清晰起见，展示了 `Item` 类的当前代码

#### Step 2: Create the migration

请确保保存并生成项目，然后使用命令 `add-migration updateItems_setMinMaxValuesOnQuantityAndPrice` 添加迁移。

生成迁移证实了我们之前的预期——这些数据注解中的约束仅作用于模型状态，而不会在数据库中强制实施。因此，生成的迁移是空白的。你可能会想直接运行 `remove-migration` 命令就置之不理，但这是一个很好的机会，可以运行脚本来同时强制实施数据库字段上的这些约束。不过，接下来的文本仅会更新数量字段。为此，请运行 `remove-migration` 命令，然后再运行 `add-migration updateItems_setMinMaxValuesOnQuantity` 命令，以生成一个新的空白迁移。

在空白迁移的空的 `Up` 方法中，添加以下代码：

```
migrationBuilder.Sql("UPDATE Items SET Quantity = 0 WHERE Quantity  1000");
migrationBuilder.Sql(@"IF NOT EXISTS(SELECT *
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE CONSTRAINT_NAME='CK_Items_Quantity_Minimum')
BEGIN
ALTER TABLE [dbo].[Items] ADD CONSTRAINT CK_Items_Quantity_Minimum CHECK (Quantity >= 0)
END
IF NOT EXISTS(SELECT *
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE CONSTRAINT_NAME='CK_Items_Quantity_Maximum')
BEGIN
ALTER TABLE [dbo].[Items] ADD CONSTRAINT CK_Items_Quantity_Maximum CHECK (Quantity <= 1000)
END");
```

请注意，执行前两条语句是为了确保表中不存在超出所需约束值范围的数据。如果数据违反了约束，您将无法添加该约束，因此前两条语句用于确保数据合规。

请记得同时包含一条“回滚”语句，用于在约束存在时将其删除。此外，需要注意的是，确保您的 `Down` 语句和 `Up` 语句具有幂等性是一种良好的实践。这样，无论相关对象是否存在，迁移都可以无错误地运行。将以下代码添加到您的 `Down` 方法中：

```
migrationBuilder.Sql(@"IF EXISTS(SELECT *
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE CONSTRAINT_NAME='CK_Items_Quantity_Minimum')
BEGIN
ALTER TABLE [dbo].[Items] DROP CONSTRAINT CK_Items_Quantity_Minimum
END");
migrationBuilder.Sql(@"IF NOT EXISTS(SELECT *
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE CONSTRAINT_NAME='CK_Items_Quantity_Maximum')
BEGIN
ALTER TABLE [dbo].[Items] DROP CONSTRAINT CK_Items_Quantity_Maximum
END");
```

尽管此处未展示也未添加到数据库代码中，但您可以针对价格列重复这些语句，以添加对价格值的检查约束。在这种情况下，您需要再次从确保所有数据符合预期约束开始。

保存并生成项目后，运行命令 `update-database`。命令执行完成后，在 *SSMS* 中右键单击并编写 `Items` 表的创建脚本，以查看约束和字段信息。

图 5-14 显示了刷新后的当前表，并且约束部分已展开。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig14_HTML.jpg](img/491632_2_En_5_Fig14_HTML.jpg)

图 5-14

该表包含迁移中定义的两个约束。

### Task 3: Ensuring a field is a key, making fields required, and setting default values on a column

正如您所见，模型上一个名为 `Id` 的属性会隐式地充当表的主键。但也可以显式地将数据库字段指定为键。事实上，可以将多个字段作为键。

#### Step 1: Ensure the Id field is a key

虽然并非必须这样做，但您可以显式地将 `Id` 字段定义为数据库中的键。通过数据注解，您可以将任何字段标记为键。要查看实际操作，请打开 `FullAuditModel` 类，并在 `Id` 字段上方添加数据注解 `[Key]`。为清晰起见，图 5-15 展示了更新后的代码。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig15_HTML.jpg](img/491632_2_En_5_Fig15_HTML.jpg)

图 5-15

数据注解 `[Key]` 被添加到 `Id` 字段，以显式地将 `Id` 定义为模型上的键。

#### Step 2: Making some fields required (not able to be set to null – must have value)

在大多数情况下，能否在数据库中将字段设置为必需取决于数据类型。如果您希望字段不可为空，则使用不可为空的类型。如果您希望字段可为空，则使用问号来表示可为空的类型。查看 `FullAuditModel`，注意 `CreatedDate` 是不可为空的，而 `LastModifiedDate` 由于具有 `DateTime?` 数据类型，因此可以为空。此外，在 `Item` 类中，请注意 `Quantity` 和 `IsActive` 字段不能为空，因为它们被设置为 `int` 和 `bool`，这两种类型都是不可为空的。

但是，某些字段可能具有二义性，比如字符串。为了确保在处理数据时字段始终有值（即使是可为空的类型），您可以使用 `[Required]` 数据注解。该必需注解将强制数据库中的字段为必需字段，并且如果字段留空，则会使模型状态无效（注意：null 和空字符串不是一回事，因此即使设置了此注解，仍然可能存储空字符串！）。

由于每个项都应该有一个名称，请将 `[Required]` 注解特性添加到 `Item.cs` 文件中的 `Name` 字段，如图 5-16 所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig16_HTML.jpg](img/491632_2_En_5_Fig16_HTML.jpg)

图 5-16

使用 `[Required]` 数据注解确保字段始终有值。

您可以根据需要将其他字段设置为必需。此外，您可以随时添加新的迁移并运行 `update-database` 命令来应用更改。本活动的最后一项任务是生成一个新的迁移，该迁移将包含所有的更改。在实际项目中，您可能不希望将这么多更改合并到一个迁移中，因此由您自己决定如何继续。

您也可能希望将迁移数量保持在最低限度，以避免产生成百上千个迁移。出于这个原因，等到您准备好再操作是个好主意。关于这一点有几点需要注意。您可以随时删除并重新创建一个尚未应用的迁移。因此，如果您想查看迁移，可以使用 `add-migration` 命令生成它。然后，如果之后想用更多的更改重做迁移，只需删除它，然后运行完全相同的命令来重新生成尚未应用的迁移。

最后一点是基于 EF Core 6 即将推出的一个新功能，我对此感到非常兴奋。该功能是压缩迁移的能力。它将允许您将多个迁移合并为一个迁移，类似于将 Git 提交压缩成一个提交。我希望这个功能能够及时实现，以便在本书后面部分进行介绍。如果没有，我会确保在它可用时撰文介绍，以便您能通过某种方式了解更多。

#### 步骤 3：为字段添加默认值

在之前的活动中，你可能已经了解到，可以通过向表中添加一个 `IsDeleted boolean` 值来实现软删除。然而，一旦表中已有数据，除非强制指定默认值，否则只能添加可为空的字段。

假设现在你希望在不丢失数据的情况下删除条目，可以在对象层级中实现。首先，在 `InventoryModels` 项目中创建另一个名为 `ISoftDeletable` 的接口，并添加 `IsDeleted` 属性，类型为 `boolean`。

```
public interface ISoftDeletable
{
bool IsDeleted { get; set; }
}
```

然后，你需要将该值设置为 `false`，并将字段设为必需，以避免任何歧义（例如，*null* 表示记录已删除还是未删除？你不希望在这方面有任何模糊不清的地方）。

在 `FullAuditModel` 上实现该接口，并添加以下数据注解：

```
[Required]
[DefaultValue(false)]
```

`DefaultValue` 需要引入 using 语句 `using System.ComponentModel;`，请务必添加，以避免生成错误。

更新后的 `FullAuditModel` 如图 5-17 所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig17_HTML.jpg](img/491632_2_En_5_Fig17_HTML.jpg)

图 5-17

将默认值和必需属性添加到 `IsDeleted` 属性

请注意，添加 `DefaultValue` 约束需要 using 语句 `using System.ComponentModel;`。

### 任务 4：添加新迁移并将这些更改应用到数据库

如前所述，在上一任务中，为了练习，最好进行多次迁移，但并没有硬性规定必须进行小型迁移。然而，等到现在才创建迁移，你是在承担一定的风险。风险在于，此时你可能会遇到不少错误，从而阻止迁移的成功执行。

#### 步骤 1：创建新迁移

完成所有数据格式化后，继续创建一个新迁移，以固化数据库并应用你在最后三个任务中实现的更改。运行命令 `add-migration updateItems_addSoftDeleteIdKeyAndRequiredName`。生成的迁移应类似于图 5-18 所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig18_HTML.jpg](img/491632_2_En_5_Fig18_HTML.jpg)

图 5-18

由必需字段和默认值的额外约束生成的迁移已准备好应用到数据库

再次，你会看到警告：某个操作已搭建，可能导致数据丢失。在这个小型系统中，无需担心数据丢失，但在实际场景中如果看到此警告，请记得评估备份选项，确保不会丢失关键数据。

#### 步骤 2：更新数据库

现在迁移已就绪，运行 `update-database` 命令以应用更改。

这应该能顺利执行。你可以检查数据库，确保有一个新的 `IsDeleted` 字段，且所有行的该字段值为 `false`。另外，确保 name 字段不再可为空。见图 5-19。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig19_HTML.jpg](img/491632_2_En_5_Fig19_HTML.jpg)

图 5-19

数据库已按要求更新，包含新的必需字段和非空字段约束

#### 步骤 3：运行程序

要完成此活动，你应该确保代码按预期工作。不幸的是，当前代码并不完全正确。直接运行程序可能会因为新的最大数量检查约束而暴露出潜在的违规（见图 5-20）。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig20_HTML.jpg](img/491632_2_En_5_Fig20_HTML.jpg)

图 5-20

如果数量大于 1000，最大数量检查约束会阻止插入新条目

要解决此问题，找到 `EnsureItem` 方法中的代码行 `Quantity = r.Next()`，该方法位于 `EFCore_Activity0501` 项目的 `Program` 类中。

将代码修改为使用数量的最小和最大范围，如下所示：`Quantity = r.Next(1, 1000)`。

应用新约束并将数量范围设置为 1 到 1000 后，再次运行程序。这次程序应能按预期运行。你可以多运行几次，以确保不是偶然成功。

为清晰起见，最终输出和更新后的代码行如图 5-21 所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig21_HTML.jpg](img/491632_2_En_5_Fig21_HTML.jpg)

图 5-21

代码按预期执行，并显示了为数量生成的随机数范围

## 活动 5-1 小结

本活动让你深入了解了如何使用注解和迁移来修改数据库架构。你学到的内容包括：

*   使用 `[Key]` 注解设置表的主键字段。
*   使用 `[Required]` 注解使字段成为必需。
*   使用 `[StringLength]` 设置字符串的最大和最小长度。
*   使用 `[DefaultValue(<值>)]` 设置字段的默认值。
*   某些注解（特性）仅适用于模型状态。在这些情况下，我们可以创建脚本来运行 *T-SQL* 语句。`Quantity` 和 `Price` 属性上的 `Range` 特性就突出了这一点。
*   使用 `[Range]` 在模型状态中设置字段的最小值和最大值。

活动 5-1 到此结束。

## 活动 5-2：处理关系

在本活动中，你将创建一对一关系、一对多关系和多对多关系。你将在代码中构建这些关系和数据结构，但不会在用户界面中实现它们（你将在下一章关于 *CRUD* 操作的内容中完成实现）。

活动结束时，你将能够在代码中定义一对一、一对多和多对多关系。你还将理解两类关系之间的区别，以及何时适合使用哪一种。

### 创建一对多关系

最常见的关系之一是一对多关系。在本系统中，为了建模一对多关系，你将创建一个存储 *类别* 的表，然后创建一对多关系，以便你可以创建几个类别，然后每个类别中有多个条目。在这种情况下，每个条目只能被分配一个类别（否则，这将是多对多关系）。实际上，每个条目只有一种类别可能略显局限。稍后你还会创建多对多关系，因此你可以把这里的类别理解为宽泛的分类（电影、书籍、游戏等），而之后的多对多关系则更具体（如奇幻、恐怖、科幻等体裁）。

### 任务 0：开始之前

与每个活动一样，你需要一个良好的起点。这里，你需要使用上一活动结束时正在处理的文件，或者你也可以再次直接使用初始文件 `EFCore_Activity05-2_StarterFiles`。请记住查阅附录 A 以获取有关使用初始文件的更多信息。同时请记住，如果活动说明中有不清楚的地方，每个活动的最终文件也都提供。


### 任务 1：创建与 Items 具有一对多关系的 Categories

在某种程度上，我想直接给你一个简单的规范，让你去为这个模型构建数据库（暂不涉及关系）。如果你想挑战一下，你要构建的是一个名为 `Category` 的新实体，它继承自 `FullAuditModel`，目前只增加一个简单的属性 `Name`，该属性应有长度限制且为必填。一个不错的挑战是：尝试自己动手完成这一步，然后回到这里寻求帮助或验证，并通过与 `Items` 表建立正确的关系来完整体现。

#### 步骤 1：创建 Category 实体模型

开始实操，打开 `InventoryModels` 项目，在名为 `Category.cs` 的文件中添加一个名为 `Category` 的新实体。对于 `Category`，你将使用 `FullAuditedModel`，并为分类的 `Name` 设置一个额外字段。

```
public class Category : FullAuditModel
{
[StringLength(InventoryModelsConstants.MAX_NAME_LENGTH)]
public string Name { get; set; }
}
```

有了这个 Category 实体后，打开 `EFCore_DBLibrary` 项目中的 `InventoryDbContext` 文件，并在 `InventoryDatabaseCore` 文件中的 `InventoryDbContext` 内添加 `DBSet<Category>`：

```
public DbSet Categories { get; set; }
```

这行代码应直接放在包含 `DbSet<Item> Items { get; set; }` 那一行的下方。

有了上下文引用和实体设置后，你就可以创建迁移了。但此时你尚未创建一对多关系，所以应该先建立关系，然后再添加迁移。

#### 步骤 2：创建一对多关系

在代码优先（code-first）的实现中建立关系，需要在关系两侧的模型中引用相关的类型。

对于本例，每个 `Item` 对象应属于一个 `Category`，每个 Category 可以包含多个 Items。大声说出这句话，就能确定每个实体中应该放置哪种类型。例如，你可以这样大声描述关系：“一个分类包含许多条目，而每个条目只属于一个分类。”

由于 `Item` 只属于一个 `Category`，你需要创建一个指向该单一分类的虚拟引用。在 `InventoryModels` 项目中，打开 `Item.cs` 文件，在文件末尾的 `CurrentOrFinalPrice` 属性之后添加以下代码：

```
public int? CategoryId { get; set; }
public virtual Category Category { get; set; }
```

这段代码放在 `Item` 类中的什么位置其实并不重要——可以放在文件中的任何地方。不过，我个人认为将关系实体定义在实体模型的常规属性之后会更清晰。

你需要将 `CategoryId` 设为可空（nullable），因为此时数据库中可能已经存在数据。在这些数据存在的情况下，除非已有可映射的分类，否则无法设置分类 ID。因此，目前你先允许这种关系中的空值，以避免迁移失败。

如果必须为每个 Item 要求有 `Category`，那么你需要备份数据、删除表中数据、使用非空的 `CategoryId` 属性运行迁移，然后重新插入数据并为每一行选择有效的分类 ID，这还需要 Categories 表中至少有一个分类可供选择。再次强调，执行此类备份操作的最佳方式是编写脚本，确保不丢失任何数据，并通过一次或多次迁移运行整个过程，以便每个环境都能获得相同的数据架构更新过程和现有数据的一致性。

另外请注意，你的 `Id` 字段名称必须与虚拟项的名称完全匹配。如果名称不一致，按照约定，除非添加特定的注解来映射外键关系，否则会自动添加一个额外的 `Id` 字段来对应你的虚拟 `Category` 字段。

如果由于某种原因你的 `Items` 表中已经有一个名为 `CategoryId` 的字段，你可以通过数据注解 `[ForeignKey("CategoryId")]` 显式设置 Id 字段的名称，将其作为你想要映射为外键分类 Id 的任何可空 int 属性的特性。另一种选择是将 `Category` 属性重命名为 `ItemCategory` 之类，并使用字段 `ItemCategoryId`。

此外，你应该在任何关系上使用 `virtual` 关键字，以便 EF 能够重写和/或扩展这些属性，从而支持关系数据的延迟加载。当稍后你想使用 LINQ 选择数据并将关系数据包含在模型状态中时，这将变得极其重要。

接下来，在 Category 对象上，你需要创建一个 items 列表，以映射另一方向的关系。记住，任何一个分类都可以包含多个 items——这意味着应该有一个 `ICollection<Item>`，最好是 `IQueryable` 和/或 `IEnumerable`。因此，通常使用 `List` 对象来建模这种关系。默认情况下，`List` 是一个 `IEnumerable` 对象。如果需要对 `List` 进行查询，你需要进行强制转换或使用 LINQ 表达式 `.AsQueryable()`。为了完成关系，转到 `Category` 实体模型，在 `Name` 属性后添加以下代码：

```
public virtual List Items { get; set; } = new List();
```

你需要在 `Category` 代码文件的顶部添加 using 语句 `using Systems.Collections.Generic`。

务必确保将 `List` 默认设置为一个新列表，以避免在相关项未加载到作用域时出现列表的空引用异常。这是 EF 和 LINQ 编程中最容易踩的坑之一。简单地添加这个新列表将省去很多麻烦，无需总是为每个实体新建列表，或者在不存在 items 或原始查询从未包含 items 时，尝试从 `Category` 中引用 `Items`。

为清晰起见，`Category` 类的当前代码如图 [5-22]（#491632_2_En_5_Chapter.xhtml#Fig22）所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig22_HTML.jpg](img/491632_2_En_5_Fig22_HTML.jpg)

图 5-22

此处清晰展示了新的 Category 实体代码。请确保你已添加对 `FullAuditModel` 的继承，并按所示创建了两个属性。

#### 步骤 3：创建迁移

如果一切设置正确，迁移将生成新的 `Categories` 表，并会在 Items 表中正确设置新的 `CategoryId`。

确保你的 PMC（程序包管理器控制台）指向 `EFCore_DBLibrary` 项目，然后运行命令 `add-migration createCategoriesTable_withItemsRelationship`。这应该会生成一个类似图 [5-23]（#491632_2_En_5_Chapter.xhtml#Fig23）所示的迁移。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig23_HTML.jpg](img/491632_2_En_5_Fig23_HTML.jpg)

图 5-23

图中显示了外键，以及 Categories 表和将用于将 Item 映射到 Category 的 `CategoryId` 列。

检查迁移，确认其看起来能够正确创建新的架构更改后，继续运行 `update-database` 命令以应用更改。


#### 步骤 4：检查数据库

应用更改后，打开 SSMS 并检查各表，以确保它们已存在，并且为 `Categories` 表与 `Items` 表创建了适当的关联。为清晰起见，图 5-24 中的示意图展示了数据关系。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig24_HTML.jpg](img/491632_2_En_5_Fig24_HTML.jpg)

图 5-24

新的 `Categories` 表已存在，并且数据与 `Items` 表正确地建立了一对多关系。

顺便提一下，如果你想创建自己的数据库关系图，可以使用 SSMS，右键单击 `Database Diagrams`，然后选择 `New Database Diagram`（参见图 5-25）。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig25_HTML.jpg](img/491632_2_En_5_Fig25_HTML.jpg)

图 5-25

创建新数据库关系图的过程从右键单击并选择 `New Database Diagram` 开始，如上所示。

首次创建关系图时，你需要允许数据库创建用于数据库关系图的支持对象。如果看到如图 5-26 所示的对话框，请选择 `Yes`。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig26_HTML.jpg](img/491632_2_En_5_Fig26_HTML.jpg)

图 5-26

允许数据库创建使用数据库关系图所需的对象。

获得创建新关系图的能力后，系统会显示可供选择的表列表。在此示例中，你只需要选择 `Categories` 和 `Items` 表（参见图 5-27）。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig27_HTML.jpg](img/491632_2_En_5_Fig27_HTML.jpg)

图 5-27

`Add Table` 对话框允许你创建数据库关系图。

选择两个表后，单击 `Add` 按钮创建关系图。按下 `Add` 按钮后，需要点击 `Close`，然后就会看到与图 5-24 类似的关系图。你可以根据需要拖放和调整表格的大小。

为了进一步清晰，图 5-28 展示了数据结构的检查结果，其中索引现在存在于 `Items` 表中。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig28_HTML.jpg](img/491632_2_En_5_Fig28_HTML.jpg)

图 5-28

`Items` 表上存在索引，显示了从 `CategoryId` 到 `Categories` 表的外键关系。

### 任务 2：创建从 Category 到 CategoryDetail 的一对一关系

如果你还记得前面关于 *AdventureWorks* 数据库设置的介绍，你会看到业务实体对象是如何通过一对一关系按需进一步修饰的。假设在此系统中可能有多个用户，系统希望提供一些所有人都能看到的基本默认类别；但也许你还希望允许一些自定义类别，这些类别既可用作类别，又可以与特定颜色关联，甚至附带更多信息（如描述）。

顺便快速说明一下，实现此目标的方法有很多，不一定要使用一对一关系（例如，只需向 `Categories` 表添加几个字段即可）；这里的目的是学习一对一关系，而这个刻意构造的例子为你提供了一个很好的机会。就像《王牌大贱谍 2》中奥斯汀·鲍尔斯告诉你不要纠结于时间旅行剧情漏洞一样，在进行本练习时，请尽量不要过度思考实现此代码的更优方式。

#### 步骤 1：创建 CategoryDetail 表

首先，你需要几个新的常量来保持字符串长度合理。在 `InventoryModels` 项目中，将以下代码添加到 `InventoryModelsConstants` 文件中：

```
public const int MAX_COLORVALUE_LENGTH = 25;
public const int MAX_COLORNAME_LENGTH = 25;
```

接下来，转到 `InventoryModels` 项目，在名为 `CategoryDetail.cs` 的文件中添加一个名为 `CategoryDetail` 的新库存模型，使用以下代码：

```
public class CategoryDetail : IIdentityModel
{
    [Required]
    public int Id { get; set; }
    [Required]
    [StringLength(InventoryModelsConstants.MAX_COLORVALUE_LENGTH)]
    public string ColorValue { get; set; }
    [Required]
    [StringLength(InventoryModelsConstants.MAX_COLORNAME_LENGTH)]
    public string ColorName { get; set; }
}
```

确保已解决缺失的 using 语句：`using InventoryModels.Interfaces` 和 `using System.ComponentModel.DataAnnotations`。

还有一件要做的事情（以免遗忘）：进入 `EFCore_DbLibrary` 项目，在包含 `public DbSet<Category> Categories ...` 的行之后添加以下代码：

```
public DbSet<CategoryDetail> CategoryDetails { get; set; }
```

如果忘记这一步，后续迁移将无法按预期工作。参见图 5-29。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig29_HTML.jpg](img/491632_2_En_5_Fig29_HTML.jpg)

图 5-29

`InventoryDbContext` 将新表作为 `DbSet` 包含进来。

这段代码很好地建立了两张表，但尚未构建一对一关系。

#### 步骤 2：为 `Category` 到 `CategoryDetail` 表创建一对一关系

与一对多关系类似，你仍需要在创建迁移之前，先在代码中建立关系。此处，你需要通过为颜色对象指定一个类别、为类别对象指定一个颜色，来直接添加一对一关系。问题在于，这会形成一种略显奇怪的场景：究竟哪个是主键、哪个是外键。解决方法是在实体代码中直接指明外键。

在 `CategoryDetail` 实体中，添加以下代码：

```
public virtual Category Category { get; set; }
```

然后将 `Key` 字段也设置为指向 `Category` 的外键（这样设置后，表之间会建立关联，但不会在表中额外存储 `CategoryId` 字段）。你需要在 `CategoryDetail` 对象的 `Id` 字段上执行此操作，从而指示该表使用与 `Category` 表相同的 `Id` 来建立直接的一对一关系：

```
[Key, ForeignKey("Category")]
[Required]
public int Id { get; set; }
```

你需要引入 `System.ComponentModel.DataAnnotations.Schema` 的 using 语句，千万别忘了。

为清晰起见，请查看图 5-30，了解此时 `CategoryDetail` 实体模型应呈现的样子。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig30_HTML.jpg](img/491632_2_En_5_Fig30_HTML.jpg)

图 5-30

`CategoryDetail` 实体，包含对 `Category` 实体的引用，用于创建一对一关系

切勿遗漏 `Id` 字段上的 `ForeignKey` 约束。如果遗漏此设置，一对一关系将无法映射，解决方案也不会按预期工作。

`CategoryDetail` 实体就位后，按预期方式（就像前一个任务中将 `Category` 添加到 `Item` 一样）为 `Category` 类添加关系。这次的主要区别在于，你不会添加外键 ID 来做映射，因为这里的映射使用的键与 `Category` 表中的主键完全相同。

```
public virtual CategoryDetail CategoryDetail { get; set; }
```

为更清晰起见，请查看图 5-31。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig31_HTML.jpg](img/491632_2_En_5_Fig31_HTML.jpg)

图 5-31

`Category` 实体，包含对 `CategoryDetail` 的引用，用于建立一对一关系

之所以要使用虚拟映射，是为了能够利用它将生成的导航属性。然而，你并不希望像通常在关系中那样引用另一张表的 `Id`，因为这样做只会因使用与 `Category` 表主键相同的 `Id` 而造成混乱，而且 `EF` 默认期望你在两个表中使用相同的 ID 来直接映射一对一关系，因此该 `Id` 无法正确更新或设置。

#### 步骤 3：创建迁移并更新数据库

现在，实体已添加到上下文中，并且已为构建一对一关系对关系进行建模，使用命令 `add-migration createCategoryDetail_withCategoriesRelationship` 添加迁移。

对于这次迁移，你会看到创建了新表。要查看更详细信息，需要深入 `FluentAPI`。

迁移完成后，应与图 5-32 所示类似。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig32_HTML.jpg](img/491632_2_En_5_Fig32_HTML.jpg)

图 5-32

为构建 `Category` 到 `CategoryDetail` 一对一关系而生成的迁移

请注意，表已创建，但除了约束列表中显示的外键映射之外，并不清楚实体之间如何关联。另外注意，`onDelete` 动作设置为 `ReferentialAction.Cascade`，这意味着如果删除某个 `Category`，对应的 `CategoryDetail` 也会被删除。仔细想想，这很合理，因为如果没有 `Category`，`CategoryDetail` 就毫无意义。

#### 步骤 4：检查迁移中的 `ModelBuilder` `FluentAPI` 代码

到目前为止，你几乎还没怎么使用 `FluentAPI`（如果用过的话）。这没关系——但当你继续阅读本书并普遍使用 `EFCore6` 时，你需要在这方面加强。

在底层，`FluentAPI` 代码一直在为你生成。在 `EFCore6` 中，`FluentAPI` 使用模型生成器快速对代码中的实体进行建模和关联。

打开嵌套在你迁移下的文件，该文件同名，但名称中带有 `Designer` 扩展名。见图 5-33。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig33_HTML.jpg](img/491632_2_En_5_Fig33_HTML.jpg)

图 5-33

`Designer` 文件包含 `FluentAPI` 代码，这些代码直接来源于整个数据库状态以及你刚刚生成的当前迁移

特别值得关注的是关系在 `FluentAPI` 中的定义方式。搜索文本“`modelBuilder.Entity("InventoryModels.CategoryDetail", b =>`”，然后找到该文本的第二个实例，它应位于文件末尾附近。要检查的代码应类似于以下内容：

```
modelBuilder.Entity("InventoryModels.CategoryDetail", b =>
{
b.HasOne("InventoryModels.Category", "Category")
.WithOne("CategoryDetail")
.HasForeignKey("InventoryModels.CategoryDetail", "Id")
.OnDelete(DeleteBehavior.Cascade)
.IsRequired();
b.Navigation("Category");
});
```

注意 `CategoryDetail` 如何拥有一个（`.HasOne`）`Category`，而该 `Category` 拥有一个（`.WithOne`）`CategoryDetail`，由 `CategoryDetail` 的 `Id` 字段映射。这就是创建关系的方式。花点时间浏览一下文件中的其他 `FluentAPI` 代码。在非常靠后的位置，你还会看到 `InventoryModels.Category` 的导航属性，如下代码所定义：

```
modelBuilder.Entity("InventoryModels.Category", b =>
{
b.Navigation("CategoryDetail");
b.Navigation("Items");
});
```

你不需要修改 `Designer` 文件中的任何代码，但检查一下是有好处的，可以开始更多地了解底层发生的机制。

#### 步骤 5：更新数据库

检查完迁移后，保存并生成，然后运行 `update-database` 命令以执行更改。数据库迁移完成后，在 `SSMS` 中打开表进行检查。图 5-34 显示了数据库关系图中已建立关系的两个表。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig34_HTML.jpg](img/491632_2_En_5_Fig34_HTML.jpg)

图 5-34

应用数据库迁移后的 `Categories` 和 `CategoryDetails` 表的一对一关系

### 任务 3：创建多对多关系

在第三个任务中，你将了解一个自 `EFCore5` 起可用的新功能，该功能在 `EFCore` 的早期版本中不可用。此功能在 `EF6` 中是已有的，因此如果你过去习惯在那里使用它，你会很高兴它再次在 `EFCore5` 和 `EFCore6` 中可用。在此任务中，你将使用代码创建一个多对多关系，而无需显式构建联接表。`EFCore` 会按照约定自动为你提供联接表。

#### 步骤 1：创建新的 Player 实体

前面你已经了解了不同的规范化形式。其中提到，第二范式（2NF）要求每一行的数据唯一。另外没有直接讨论的一点是，数据中不应包含复合数据。当前设置的一个问题是，使用 `Notes` 字段存放电影中的演员名字。为了能够以第二范式的方式轻松实现这一点，你需要让每个实体唯一，并且与 `Item` 直接关联。

最终你可能不止要存储电影，还可能会增加其他内容，比如书籍的作者或游戏的制作公司。为了学习目的，你将创建一个名为 `Players` 的表，用于存储个人或公司的名称（即 `Player` 对象），并且如果需要，后续可以方便地扩展以记录其他详细信息。`Players` 表将与 `Items` 表建立多对多关系。例如，汤姆·克鲁斯可能出演多部电影，而《壮志凌云》也有其他许多演员，如方·基默和汤姆·斯凯里特，因此多对多关系是合理的。

首先，打开 `InventoryModels` 项目中的 `InventoryModelsConstants` 文件，并添加以下常量：

```
public const int MAX_PLAYERNAME_LENGTH = 50;
public const int MAX_PLAYERDESCRIPTION_LENGTH = 500;
```

同样在 `InventoryModels` 项目中，新建一个名为 `Player.cs` 的文件，包含以下代码，用于创建一个名为 `Player` 的新 `FullAuditModel`：

```
public class Player : FullAuditModel
{
[Required]
[StringLength(InventoryModelsConstants.MAX_PLAYERNAME_LENGTH)]
public string Name { get; set; }
[StringLength(InventoryModelsConstants.MAX_PLAYERDESCRIPTION_LENGTH)]
public string Description { get; set; }
public virtual List Items { get; set; } = new List();
}
```

注意 `Name` 和 `Description` 属性，以及作为多对多关系一部分的虚拟 `List` `Items`。此外，你需要引入 `System.Collections.Generic` 和 `System.ComponentModel.DataAnnotations` 的 using 语句。

图 5-35 清晰地展示了新的类代码。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig35_HTML.jpg](img/491632_2_En_5_Fig35_HTML.jpg)

**图 5-35**  
新的 `Player` 类包含名称、描述以及对 `Items` 的 `List` 的引用

接下来，打开 `Item.cs` 文件，并在 `Item` 类的底部添加以下代码（不要忘记引入任何缺失的 using 语句）：

```
public virtual List Players { get; set; } = new List();
```

这个 `Player` 列表将表示多对多关系的另一端。过去，你需要手动创建和定义一个实体来表示 `ItemPlayers` 的连接表。在 `EF Core 6` 中，这将按约定完成。

#### 步骤 2：创建新的迁移

所有准备就绪以创建多对多关系，请确保项目可以生成，然后运行命令 `add-migration createPlayers_withItemsRelationship`。当你创建迁移时，会看到它将创建新的 `Players` 表，以及将作为连接表的 `ItemPlayer` 表。

这里需要注意的一点是，由于 `ItemPlayer` 表是自动生成的，从代码优先的角度你无法对这个对象进行太多控制。将来如果想要向该表添加更多信息，你可能需要直接添加新的模型实体，或者使用脚本来更改架构。

检查迁移，确保两个表都带有相应的字段和关系。同时注意将要创建的索引。

迁移应如图 5-36 所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig36_HTML.jpg](img/491632_2_En_5_Fig36_HTML.jpg)

**图 5-36**  
生成的迁移用于创建 `Player` 和 `ItemPlayer` 表，从而在 `Players` 与 `Items` 之间建立多对多关系

你可能注意到连接表中的字段名并不理想，连接表的名字也是如此。例如，你可能不希望将单数 `ItemId` 引用为 `ItemsId`，同样 `PlayerId` 被引用为 `PlayersId`。另外，你可能希望表名是复数形式，比如 `ItemPlayers` 而不是 `ItemPlayer`。

要完成这个任务，你可以手动修改迁移。但是有更好的方法可以确保你没有挂起的迁移。

由于你将重新创建迁移，只需运行 `remove-migration` 命令来删除挂起的迁移。

#### 步骤 3：更新 `FluentAPI` 以按预期命名字段

与其继续进行迁移更新，不如在 `InventoryDbContext.cs` 文件中的 `OnConfiguring` 和 `SaveChanges` 方法之间添加以下代码：

```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
modelBuilder.Entity()
.HasMany(x => x.Players)
.WithMany(p => p.Items)
.UsingEntity(
"ItemPlayers",
ip => ip.HasOne()
.WithMany()
.HasForeignKey("PlayerId")
.HasConstraintName("FK_ItemPlayer_Players_PlayerId")
.OnDelete(DeleteBehavior.Cascade),
ip => ip.HasOne()
.WithMany()
.HasForeignKey("ItemId")
.HasConstraintName("FK_PlayerItem_Items_ItemId")
.OnDelete(DeleteBehavior.ClientCascade)
);
}
```

这段代码将重写 `OnModelCreating` 方法，并使用 `ModelBuilder` 运行 `FluentAPI` 命令来进一步定义关系和约束，甚至在后续章节中会用于一些简单的数据库种子数据。

对于这个具体实例，注意 `modelBuilder` 对象将进一步定义 `Items` 和 `Players` 的关系，并将字段值分别设置为 `PlayerId` 和 `ItemId`。此外，该实体将被定义为 `ItemPlayers`。使用 PMC 中的上箭头找回你的 `add-migration` 命令并再次运行它。作为参考，该命令是 `add-migration createPlayers_withItemsRelationship`。得益于 `FluentAPI` 中预定义的模型关系，这一次迁移生成的字段名称将如你所预期（参见图 5-37）。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig37_HTML.jpg](img/491632_2_En_5_Fig37_HTML.jpg)

**图 5-37**  
迁移生成后，连接表的表名和字段名符合传统开发标准中对连接表的预期命名

#### 步骤 4：更新数据库

现在迁移已经就位，可以通过名为 `ItemPlayers` 的表在 `Players` 和 `Items` 之间创建多对多关系，运行 `update-database` 命令将更改应用到数据库。

#### 步骤 4：检查数据库

最后，花点时间检查数据库，确保表和关系已按预期创建。图 5-38 显示了刚刚创建的多对多关系的数据库关系图。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig38_HTML.jpg](img/491632_2_En_5_Fig38_HTML.jpg)

**图 5-38**  
通过 `ItemPlayers` 表建立的 `Items` 与 `Players` 之间的关系在此数据库关系图中显示

#### 步骤 5：确保代码执行

运行程序，确保程序按预期执行。最终输出没有变化，因此与你在图 5-21 中看到的相同。


## 活动 5-2 总结

在本活动中，我们学习了如何构建一对多关系、一对一关系，以及另一个一对多关系。需要记住的要点如下：

*   先构建实体，然后使用虚拟对象在实体中建立关系。
*   如果使用一对多关系，请在“一”方表中创建相关对象的`List`，并在“多”方对象实体中创建对“一”方对象的直接引用。
*   在一对一关系中，需同时在表的`Id`上设置键（Key）和外键（Foreign Key）属性。
*   若实体存在带数据的相关依赖项，级联删除可阻止删除操作。
*   级联删除可以在关系另一方被删除时删除相关的数据条目，而不会留下孤立的数据行。
*   命名遵循约定，因此使用简单的`Id`字段，然后将关联字段命名为`EntityId`，以便轻松映射到正确的关系字段。
*   在`EFCore5`和`EFCore6`中，只需在多对多关系的每一侧添加对另一实体列表的引用，即可按约定自动构建多对多关系。
*   在`DbContext`中使用`OnModelCreating`重写方法，可以进一步定义关系信息。我们将来还会看到此方法和`FluentAPI`用于约束，也会将此方法与`FluentAPI`结合使用来创建简单的种子数据。

## 活动 5-3：使用非聚集唯一索引

第 5 章的最后一个活动有双重目的。首先，你将了解以传统方式（在`EFCore5`新的多对多关系约定之前）构建多对多关系需要做什么。建立关系之后，你还将了解如何创建针对多对多关系的非聚集唯一索引。唯一约束对于确保数据库中不存在重复记录至关重要。

### 软删除还是硬删除——无论如何，确保其正常工作

关于此设置需要记住的一点是：如果你使用软删除方法，则需要确保在删除然后恢复对象时，所有关系仍然完好。这可以通过软删除连接条目来实现，或者干脆保留它，同时确保数据在两个方向上都得到正确处理。

如果使用硬删除方法，则删除关系的一侧也应通过级联删除操作删除连接表中的条目。

到活动结束时，你将能够用代码显式定义多对多关系。你还将理解使用代码优先方法在数据库上设置唯一约束作为非聚集索引的含义。

### 任务 0：开始

同样，你可以继续使用本章一直在编写的代码，或者获取`EFCore_Activity05-3_StarterFiles`并使用它们来完成此活动。请记得查阅附录 A 以了解如何使用初学者文件。

### 任务 1：创建流派（Genre）

在追踪项目时，你可能有一些库存类别，例如电影和书籍、游戏或其他媒体类型。跨类别可能存在的一个常见分组是`Genre`（流派）。例如，有些书籍和电影被认为是“西部片”或“科幻片”。

#### 步骤 1：添加 Genre 实体模型

首先，在`InventoryModels`项目的`InventoryModelConstants`文件中添加一个新常量，如下所示：

```
public const int MAX_GENRENAME_LENGTH = 50;
```

接下来，在`InventoryModels`项目中为`Genre`创建一个新实体，作为`FullAuditModel`。添加一个字符串`Name`属性来描述`Genre`，并使用已有的约束来限制`Name`字段。确保添加任何缺失的 using 语句，以便代码能够编译。为了演示和简洁，我们将保持`Genre`模型非常简单。

```
public class Genre : FullAuditModel
{
    [Required]
    [StringLength(InventoryModelsConstants.MAX_NAME_LENGTH)]
    public string Name { get; set; }
}
```

与往常一样，为了添加实体，需要将`Genre`放入`DbContext`。打开`EFCore_DbLibrary`中的`InventoryDbContext`文件，在包含`public DbSet<CategoryDetail> CategoryDetails...`的代码行之后添加以下代码：

```
public DbSet<Genre> Genres { get; set; }
```

为清晰起见，图 5-39 展示了`InventoryDbContext`的部分内容。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig39_HTML.jpg](img/491632_2_En_5_Fig39_HTML.jpg)

图 5-39

显示 InventoryDbContext 以说明代码更改

#### 步骤 2：添加迁移并更新数据库

这一次，我们不再试图将所有操作放在一次迁移中，而是将不同的操作分别放入各自的迁移中。这样可以更轻松地管理两个迁移。

请确保将 PMC 指向`EFCore_DbLibrary`，然后运行命令`add-migration createGenreTable`。

添加迁移后，验证迁移是否按预期创建了`Genres`表。

迁移就位并验证后，运行`update-database`命令将`Genres`表添加到数据库中。

### 任务 2：创建 ItemGenre 和多对多关系

现在 Genre 表已就位，你将创建一个新实体来为连接表建模，称为`ItemGenre`。然后，你将添加关联，将`Items`表和`Genres`表以多对多关系连接起来。

#### 步骤 1：创建 ItemGenre 实体模型

在`InventoryModels`项目中，添加一个名为`ItemGenre.cs`的新文件，用于创建新类`ItemGenre`。

在新类中添加以下代码：

```
public class ItemGenre : IIdentityModel
{
    public int Id { get; set; }
    public virtual int ItemId { get; set; }
    public virtual Item Item { get; set; }
    public virtual int GenreId { get; set; }
    public virtual Genre Genre { get; set; }
}
```


#### 步骤 3：创建新迁移

等式两边都已就位，这就足以通过迁移生成表及其关系，甚至无需将 `ItemGenre` 实体作为 `DbSet` 添加到 `InventoryDbContext` 中。如果你希望直接查询 `ItemGenre` 表，可以将其添加到上下文中。但通常你只会通过 `Item` 或 `Genre` 来查询此关系，而不需要直接对 `ItemGenre` 表进行查询。

运行命令 `add-migration createItemGenreJoinTableAndRelationships`。迁移生成后，请检查它以确保连接 `Item` 和 `Genre` 的表按预期创建。迁移应该如图 [5-40] 所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig40_HTML.jpg](img/491632_2_En_5_Fig40_HTML.jpg)

图 5-40

用于创建 `ItemGenre` 表的迁移包含了多对多关系中连接 `Item` 和 `Genre` 所必需的约束和索引

再次注意，这里的表名不是复数形式。有几种方法可以解决这个问题。和之前一样，你可以通过 `FluentAPI` 来定义。但这次我们将通过数据注解（Data Annotations）来完成。

运行 `remove-migration` 命令删除刚生成的迁移。删除迁移后，回到 `ItemGenre.cs` 类，并在该类顶部添加以下数据注解：

```
[Table("ItemGenres")]
```

这需要在该类顶部添加 `using System.ComponentModel.DataAnnotations.Schema` 语句。详见图 [5-41]。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig41_HTML.jpg](img/491632_2_En_5_Fig41_HTML.jpg)

图 5-41

展示了 `ItemGenre` 类的代码，突出显示了 `Table` 数据注解的使用

添加好注解后，使用命令 `add-migration createItemGenreJoinTableAndRelationships` 重新创建迁移。

检查迁移，可以看到表名已按预期更新。

如果想更仔细地查看，可以打开 `Designer` 文件再次查看 `modelBuilder` 是如何生成关系的。检查完迁移后，运行 `update-database` 命令以应用更改。

#### 步骤 4：检查数据库以确保结构符合预期

应用更改后，检查所有表，确保所有预期的表都已到位，并且关系和索引按预期存在。

图 [5-42] 显示了数据库关系图中的多对多关系。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig42_HTML.jpg](img/491632_2_En_5_Fig42_HTML.jpg)

图 5-42

`Item` 和 `Genre` 通过 `ItemGenres` 连接表形成多对多关系

这种方法的主要好处是，如果你有需要，可以完全控制连接表。

### 任务 3：使用 `Index` 特性创建唯一的非聚集索引

为了避免数据库中出现多行将相同的 `Item` 和 `Genre` 实体映射到同一个关系，需要创建一个新的索引，使该组合唯一。这一点很重要，它可以确保在创建新记录、更新行、执行软删除或从删除中恢复时，不会创建实质上映射相同两个实体的重复行。

在 `EF6` 中，使用 `Index` 特性可以轻松完成此任务。在 `EF Core 5` 之前的 `EF Core` 版本中，必须通过 Fluent API 来完成。在 `EF Core 5` 和 `EF Core 6` 中，`Index` 特性已经回归，因此只需向类添加一个特性即可创建唯一的非聚集索引。

#### 步骤 1：将 `Index` 添加到 `ItemGenre` 类

要创建非聚集的唯一索引，请从 `InventoryModels` 项目中打开 `ItemGenre.cs` 文件。

在文件顶部，类声明之前，添加以下代码：

```
[Index(nameof(ItemId), nameof(GenreId), IsUnique=true)]
```

添加此代码需要将 `Microsoft.EntityFrameworkCore` NuGet 包导入到 `InventoryModels` 项目中。图 [5-43] 显示了 `Index` 未被识别，但存在安装 `Microsoft.EntityFrameworkCore` 包的提示。你可以使用项目本地的版本，这会将适当的引用添加到项目中。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig43_HTML.jpg](img/491632_2_En_5_Fig43_HTML.jpg)

图 5-43

使用 `Index` 特性需要在 `InventoryModels` 项目中引用 `Microsoft.EntityFrameworkCore`

导入包后，请确保在类顶部添加 using 语句 `using Microsoft.EntityFrameworkCore` 和 `using Microsoft.EntityFrameworkCore.Metadata.Internal`。提示可能会要求你使用 `Metadata.Internal`，但如果它被添加到 using 语句中，则需要删除该语句。

#### 步骤 2：添加迁移

`Index` 特性就位后，你可以添加一个新的迁移来查看将应用于数据库的更改。运行命令 `add-migration createUniqueNonClusteredIndex_ItemGenres`。生成的迁移应类似于图 [5-44] 所示。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig44_HTML.jpg](img/491632_2_En_5_Fig44_HTML.jpg)

图 5-44

迁移删除现有索引，并在 `ItemId` 和 `GenreId` 两列上生成一个新的唯一非聚集索引

检查迁移后，继续运行 `update-database` 命令。

#### 步骤 3：检查数据库

应用数据库更改后，你可以检查 `ItemGenre` 表，确认索引已就位，以确保 `ItemId` 和 `GenreId` 组合成一个唯一的非聚集索引（见图 [5-45]）。

![../images/491632_2_En_5_Chapter/491632_2_En_5_Fig45_HTML.jpg](img/491632_2_En_5_Fig45_HTML.jpg)

图 5-45

创建唯一的非聚集索引，确保两个 Id 的组合在表中必须是唯一的

#### 步骤 4：确保代码能够执行

和往常一样，运行程序以确保程序按预期执行。最终输出没有变化，因此与你在图 [5-21] 中看到的相同。


## 活动 5-3 总结

在第三个活动中，你创建了一个多对多关系，用于跟踪流派并将其与项目关联。在这种场景下，一个流派可以关联多个项目，而一个项目也可以关联一个或多个流派。在之前的活动中，你看到了`EFCore6`如何按约定创建联接表，而在这个活动中，你学习了如何显式创建联接表。

你还有机会了解如何使用`Index`属性为表添加唯一、非聚集索引。`Index`属性在`EF6`中就已存在，但在`EFCore5`之前的`EFCore`版本中不可用。现在，从`EFCore5`开始，`Index`属性又可以再次使用了。

你未看到的一点是直接使用表的`Fluent API`来定义聚集索引，这也是可行的，而且可能正是你在`EFCore5`之前解决此问题的方式。事实上，有些人可能更喜欢使用`FluentAPI`，因为其命令相当简单。如果你希望或需要在`DbContext`文件的`OnModelCreating`方法中使用`FluentAPI`来定义关系，可以使用类似如下的代码：

```
modelBuilder.Entity()
.HasIndex(ig => new { ig.ItemId, ig.GenreId })
.IsUnique()
.IsClustered(false);
```

如你所见，`FluentAPI`代码用于创建索引既直接又易于使用。你不需要将该代码添加到你的解决方案中，除非你想亲自尝试一下。

## 章节总结

在本章中，你学习了如何在使用代码优先数据库方法时构建更优的数据库架构。至此，你已经具备了开始生成一些可靠的数据库架构和实现的基础。作为开发者，你需要了解如何处理约束和关系，并正确运用它们，以便在使用数据库时获得最佳整体效果。

### 重要要点

学习完本章后，你应该掌握以下内容：

*   限制字段长度
*   对字段值设置约束
*   设置字段默认值
*   创建一对一、一对多和多对多关系
*   在`FluentAPI`中以及通过使用数据注解来重新定义表名和关系
*   为表添加唯一索引

### 结语

在下一章中，你将更深入地学习在我们正在构建的这个系统中处理真实数据，这样你不仅会拥有构建可靠解决方案的工具，还将掌握使用常见的创建、读取、更新和删除（CRUD）操作来开发数据相关功能所需的技能。

