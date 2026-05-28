# 10. 模式验证

正如你在前面章节中学到的，MongoDB 的优势之一是其灵活的*模式*，这意味着并非所有文档都必须具有相同的结构。术语*结构*指的是存在的字段。这意味着你可以添加一个文档，它可能只包含另一个文档中的部分字段，甚至不包含任何字段。

然而，这在生产环境中并不总是理想的，许多人发现他们希望强制执行文档结构。这可以包括字段、值限制（例如字符长度），甚至数据类型。

在本章中，你将学习 MongoDB 如何允许你设置并利用模式验证，通过了解如何将一些验证应用于我们的游戏数据库。

可以从许多 MongoDB 工具（包括 Compass、Atlas 以及本章中展示的工具 `mongosh`）中定义模式并设置规则。

## 数据建模

在进入模式验证之前，我想花几段文字谈谈数据建模，因为它对你的模式有影响。

这是因为数据建模的方式在你的应用程序中扮演着关键角色。如果你在开始之前至少没有考虑过这一点，那么你的数据建模方式不一定能经得起未来考验，并且在存储、查询和操作大量数据时也无法带来良好的性能。别误会我的意思，MongoDB 开箱即用就能表现得非常好，但考虑这一点仍然是一个好习惯。

首先，如果你来自关系型数据库背景，你可能习惯于规范化数据，但实际上，使用 MongoDB 时，最好保持数据的非规范化。这是因为它更侧重于嵌入，而不是将相关数据分散到多个集合中。你经常会听到 MongoDB 员工说一句我们深以为然的口头禅：*“一起访问的数据应该存储在一起。”* 如果数据是相关的，将它们保存在单个文档中会获得更好的性能。

当然，也有跨集合建立关系的理由——例如，客户集合和订单集合。你可以在客户文档中嵌入一个订单 ID 列表，以显示他们购买了什么，但订单的详细信息可能存储在订单集合的文档中，该文档的 `_id` 就是客户文档中的 `order_id`。

如何建模数据取决于你的应用程序将如何使用它。嵌入始终是首选。虽然这超出了本书的范围，但如果你想了解更多，有许多关于使用 MongoDB 进行数据建模的资源，包括文章和网络研讨会。

## 验证必填字段

尽管你的文档可以包含任意字段，但你可能有一些认为至关重要的字段，希望确保它们出现在每个文档中。这就是必填字段的作用。

以下代码示例展示了如何添加验证，以确保游戏文档中的 `name`、`price` 和 `category` 字段存在：

```
db.runCommand(
{
collMod: "Games",
validator: {
$jsonSchema: {
bsonType: "object",
required: [ "name", "price", "category" ]
}
}
}
);
```

上述命令与在集合尚未存在时运行的命令略有不同。

在此例中，我们运行了 `collMod` 命令，意为集合修改。然后，我们向 `validator` 字段传递了一个 `$jsonSchema`，指定了我们的必填字段。你会注意到，MongoDB 中的一切，包括 schema，都使用文档。因此，我们的 `$jsonSchema` 是一个 `validator` 能够理解的字段文档，用于指定我们的需求。

以下代码展示了在创建集合时应用此验证的情况：

```
db.createCollection("Games",
{
validator: {
$jsonSchema: {
bsonType: "object",
required: [ "name", "price", "category" ]
}
}
}
);
```

这与第一个命令非常相似。但这意味着，如果你希望从一开始就应用验证，也是可以的。

图 10-1 展示了当你尝试向集合中添加一个不符合验证规则的文档时，会出现的错误。

![](img/523701_1_En_10_Fig1_HTML.jpg)

一个 16 行的 mongo D B 命令。它尝试向游戏集合中插入一个仅包含 `price` 字段的文档。由于 schema 验证失败，因为 schema 要求包含 `name`、`price` 和 `category` 字段，而该文档缺少 `name` 和 `category` 属性。

图 10-1 必填字段验证失败

很棒的一点是，当验证失败时，无需指定任何额外细节，服务器会自动返回一个错误，解释失败原因以及缺少了哪些字段。

### 处理无效文档

然而，你可能并不总是希望在尝试插入或修改不符合你设定的验证规则的文档时，简单地让其失败。正如你从图 10-1 中看到的，默认行为是拒绝任何未通过验证的更新或创建操作。

如果你希望它不报错，而只是在日志中记录错误——这也是可行的。

除了传递包含 `$jsonSchema` 的 `validator` 之外，你还可以传递一个值为“warn”的 `validationAction` 属性，而不是默认的“error”。

以下是你现有集合的早期代码示例，如果传递 `warn` 值，会是什么样子：

```
db.runCommand(
{
collMod: "Games",
validator: {
$jsonSchema: {
bsonType: "object",
required: [ "name", "price", "category" ]
}
},
validationAction: "warn"
}
);
```

如你所见，除了多了一个属性外，它几乎完全相同。如果你现在尝试添加一个未通过验证的文档，它仍然会被创建，但如果你查看日志，会看到类似图 10-2 中的条目。

![](img/523701_1_En_10_Fig2_HTML.jpg)

一个 4 行的 mongo D B 命令。它指示一个文档因缺少必填字段而未通过 schema 验证。该文档包含 `price`，而 schema 要求包含 `name`、`price` 和 `category`。验证错误会连同缺失属性的详细信息一起记录在日志中。

图 10-2 会在日志中显示的未通过验证的文档

## 指定字段的数据类型

到目前为止，你已经了解了如何指定文档中必须包含哪些字段。但是，如果你想对字段中值的类型应用规则呢——例如，要求 `name` 字段必须是字符串？这也是可行的，并且实现起来很简单。

以下代码示例展示了与之前为必填字段设置的相同验证，但同时传递了一组包含要设置类型的字段的文档：

```
db.runCommand(
{
collMod: "Games",
validator: {
$jsonSchema: {
bsonType: "object",
required: [ "name", "price", "category" ],
properties: {
"name": {
bsonType: "string",
description: "must be a string and is required"
},
"price": {
bsonType: "double",
description: "must be a double and is required"
}
}
}
},
validationAction: "error"
}
);
```

这里添加了 `validationAction` 字段，因为它正在更新一个之前验证设置为 `warn` 的现有 schema。但如果这仍然是默认的 `error` 值，则不需要添加。

图 10-3 展示了尝试添加一个 `price` 数据类型错误的文档以及由此产生的错误，其中显示了 schema 中定义的描述。

![](img/523701_1_En_10_Fig3_HTML.jpg)

一个 27 行的 mongo D B 命令。它尝试插入一个包含 `name`、`price` 和 `category` 字段的文档。验证失败，因为 `price` 是字符串，但 schema 要求它是 `double` 类型。错误消息明确指出 `price` 必须是数值类型，而不是字符串。

图 10-3 一个未通过数据类型验证的文档及其产生的错误

同样巧妙的是，不仅返回了描述，服务器还能提供它认为你尝试使用的替代类型的详细信息——在此例中，是字符串而非 `double`。

## 指定字段的允许值

另一种有用的验证类型是将字段的值限制为仅某些值。例如，在游戏文档中，这可能有助于为 `category` 字段提供一个类别列表，比如 board game、card game 和 video game。

这使用了你在数据类型示例中看到的相同 `properties` 字段，但这次，你可以提供一个选项列表。以下代码示例展示了一个验证 schema，限制了 `category` 字段的值：

```
db.runCommand(
{
collMod: "Games",
validator: {
$jsonSchema: {
bsonType: "object",
required: [ "name", "price", "category" ],
properties: {
"category": {
enum: ["Board Game", "Video Game", "Card Game"],
description: "Must be either Board Game, Video Game, or Card Game"
}
}
}
}
}
);
```

图 10-4 展示了当你尝试添加一个 `category` 值不在指定列表中的文档时会发生什么。

![](img/523701_1_En_10_Fig4_HTML.jpg)

一个 28 行的 `mongo` `DB` 命令。它尝试插入一个包含 `name`、`price` 和 `category` 字段的文档。验证失败，因为 `category` 值 `V` `R` `game` 不在 `schema` 指定的允许列表（`board` `games`、`video` `games` 或 `card` `games`）中。

图 10-4

尝试为 `category` 字段使用不在指定列表中的值

同样，服务器不仅很好地解释了验证失败是因为该值不是 `category` 的选项之一，还清晰地显示了哪些是可能的有效选项。

## 对现有文档应用验证

你可能已经注意到，到目前为止，所有验证都是针对新文档进行测试和应用的。这是因为如果你将模式应用于现有集合（例如 `games` 集合），它不会自动验证现有文档。

这是通过一个名为 `validationLevel` 的属性设置的，它可以是 `strict`（严格）或 `moderate`（宽松）。

`strict` 是默认值，这意味着如果你尝试更新一个不符合新模式的现有文档，更新将会失败。

以下代码示例展示了将 `validationLevel` 设置为 `strict` 的验证过程：

```
db.runCommand(
{
collMod: "Games",
validator: {
$jsonSchema: {
bsonType: "object",
required: [ "name", "price", "category" ],
properties: {
"price": {
bsonType: "string",
description: "Must be a string and is required"
}
}
}
},
validationLevel: "strict"
}
);
```

如果现在更新一个现有文档，并且其某些内容与模式不匹配，将会报错，如图 10-5 所示。

![](img/523701_1_En_10_Fig5_HTML.jpg)

一个 37 行的 `mongo` `DB` 命令。它尝试更新一个 `id` 为 `6` `5` `b` `6` `6` `9` `7` `e` `7` `4` `a` `5` `2` `e` `5` `3` `d` `0` `1` `2` `9` `e` `ca` 的文档，设置 `name`、`price` 和 `category` 字段。验证失败，因为 `price` 是 `double` 类型（`24.99`），但模式要求它是字符串。

图 10-5

更新不符合新模式时出现的错误

模式已更新，将 `price` 的数据类型设置为字符串并启用严格验证，因此当文档以 `double` 类型更新 `price` 时，服务器会识别并返回错误。

另一个选项是将 `validationLevel` 设置为 `moderate`，这意味着如果现有文档验证失败，它们仍然可以被更新。如果你不关心在模式之前添加的文档是否通过验证，这很有用。

### 临时允许无效文档

有时，你可能希望允许插入或更新一个文档，即使它验证失败。对于这些情况，有一个属性可以允许这样做：`bypassDocumentValidation`。

如果你在命令中将其设置为 `true`，它将允许该操作发生。

```
db.runCommand( {
insert: "Games",
documents: [
{
name: "Fluxx",
price: 6.99,
category: "Card Game"
}
],
bypassDocumentValidation: true
} );
```

`price` 字段验证失败，因为它传递的是小数而不是字符串，但由于该字段设置为 `true`，它将被允许。

### 查找需要更新的无效文档

与其等待文档更新来暴露不符合模式验证的文档，你可以选择手动识别任何需要更新的文档。

第一步是将模式定义为一个变量，以便后续使用：

```
let myschema =
{
$jsonSchema: {
required: [ "name", "price", "category" ],
properties: {
name: { bsonType: "string" },
price: { bsonType: "string" },
category: {
enum: ["Board Game", "Card Game", "Video Game"],
description: "Must be either Board Game, Card Game, or Video Game"
}
}
}
}
```

然后，你可以对集合运行一个 `find` 查询，以查找任何不符合该模式的文档：

```
db.Games.find({$nor: [myschema]});
```

这里的 `$nor` 表示“非或”，它要求数据库查找任何与查询（即我们的模式）不匹配的文档。通过执行此查询并传入之前定义的模式，它将返回任何不符合模式定义的文档。

图 10-6 显示了搜索 `games` 数据库并查找不符合验证规则的文档的输出结果。

![](img/523701_1_En_10_Fig6_HTML.jpg)

一个 30 行的 `mongo` `DB` 命令。它从 `games` 集合中检索不符合我的模式的文档。结果包括各种字段名称和类型不一致的文档，例如 `name`、`price` 和 `category` 字段。一些 `price` 是字符串，另一些是数字。

图 10-6

集合中不符合新模式的文档数组

如果你愿意，可以将 `updateMany` 操作与 `$set` 阶段结合使用，不仅可以查找无效文档，还可以更新它们，例如添加一个字段来表明文档无效：

```
db.Games.updateMany(
{
$nor: [ myschema ]
},
{
$set: { isValid: false }
}
);
```

运行上述命令将产生如图 10-7 所示的输出，显示新字段已添加到集合的文档中。

![](img/523701_1_En_10_Fig7_HTML.jpg)

一个 8 行的 `mongo` `DB` 命令。它更新 `games` 集合中所有不符合我的模式条件的文档，将 `valid` 字段设置为 `false`。它确认了操作，匹配并修改了 8 个文档，没有执行任何插入或 `upsert` 操作。

图 10-7

服务器显示无效文档已使用 `isValid` 字段更新

## 模式反模式

你已经了解了如何将不同类型的模式应用于应用程序并处理针对它们的验证。但第一次就创建完美的模式并不总是可能的。为了简化操作，`Atlas` 中有一个功能可以帮助识别需要改进的领域。

当你在 `Atlas` 的数据浏览器中查看一个集合时，顶部有一个名为 *Schema Anti-Patterns*（模式反模式）的选项卡，如图 10-8 所示。如果你的模式中存在任何可以改进的常见问题，它会识别出来并向你展示如何改进，包括指向相关文档的链接，以帮助你了解更多。非常方便！

![](img/523701_1_En_10_Fig8_HTML.jpg)

一个包含两个窗格的窗口截图。在左窗格中，在 `games` `DB` 下选择了 `games` 选项。右窗格显示 `games` `DB` dot `games`，其中 `schema` `anti` `patterns` 选项卡被高亮显示。

图 10-8

`Atlas` 中显示的 Schema Anti-Patterns 选项卡

`games` 集合只有少量文档，且内部字段很少，因此没有识别出反模式。但如果存在，它们会显示在此部分。

反模式的一个例子可能是在文档内的数组中包含太多子文档，这会影响性能。解决方案通常是将这些文档移动到一个单独的集合，然后从原始文档中引用它们。

但请记住之前说过的话——*“一起访问的数据应该存储在一起”*——因此引用永远不应该是默认做法，而应该是在你有充分理由时才这样做。如果你来自关系型数据库系统，其中通过表之间的键进行引用是常态，那么引用可能会感觉很自然，但要享受文档数据库模型的强大功能，确实需要转变思维，从一开始就避免将数据分散到“表”（即集合）中。

## 总结

数据建模和模式是充分利用数据库非常重要的一部分。对于 MongoDB 的文档数据库模型也是如此。在本章中，你学习了以下内容：

*   MongoDB 的灵活模式并不意味着你不能对集合施加模式。

*   你可以对该模式应用规则来指定如何处理无效文档。

*   你可以应用的不同类型的模式和验证，包括数据类型、必填字段和限制可能的值。

*   如何识别无效文档。

*   `Atlas` 如何通过 Schema Anti-Pattern 工具帮助改进模式。

在本书的下一章也是最后一章中，你将进一步了解如何使用你新获得的关于 MongoDB、文档数据模型以及使用 MongoDB `C#` 驱动程序的新 Web API 的知识来做更多事情。