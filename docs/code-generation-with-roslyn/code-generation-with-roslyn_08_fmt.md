# 5. 生成代码

到目前为止，我们已经探讨了将业务逻辑从应用程序代码迁移到数据库引用数据的好处。你看到了在应用程序逻辑中手动编写业务规则如何导致代码脆弱且难以应对变化。至少，这种代码会让你对市场变化的响应速度变慢，甚至可能让你完全退出市场。随后，我们探讨了在标准决策表的变体中存储不同类型业务规则的各种策略。

接着，我们将注意力转向在代码中实现这些表驱动业务规则可能是什么样子。正如第 1 章所述，我们仍然不希望手动编写这些业务规则；让计算机编写业务规则将让你绕过在第 1 章中遇到的问题。在第 4 章中，我们概览了 Roslyn，以了解其各个组件如何协同工作。你看到，Roslyn 非常适合让你粗略描述业务规则，然后从包含业务规则的决策表中填充细节。这可以让你两全其美——既拥有编译代码的速度，又拥有表驱动逻辑的维护便利性。

## 创建枚举

数据库中的任何查找表都可以在代码中视为`Enum`。在第 2 章中，你看到了几种不同的查找表结构变体。在事务系统中，通常需要为每种查找类型单独建表，以获得最佳的数据完整性支持。对于不太依赖参照完整性的规则引擎或报表数据库，你可能会发现某些（甚至全部）查找表被合并为 OTLT（单一通用查找表）。无论原始来源如何，生成的`enum`通常都会遵循一个通用结构。毕竟，`enum`之间的差异方式并不多。请参见清单 5-1。

```
public enum Occupancy
{
[Description("Owner Occupied")]
OwnerOccupied = 1
}
```
清单 5-1. 一个简单的枚举

**注意**

尽管`enum`非常简单，但创建一个枚举可能比你最初想象的要繁琐，尤其是当你希望将尽可能多的元数据整合到最终代码结构中时。

在使用 Roslyn 时，你会发现代码的每个部分都有一个名称，并由`SyntaxTree`中的特定数据类型表示。可以回想一下语法课上的句子分析。这看似繁琐，但它能让你非常精确地构建和操作代码。从清单 5-1 的第一行开始，我们有一个由`Public`关键字修饰、名为`Occupancy`的`EnumDeclaration`。第 2 行和第 5 行分别是`OpenBraceToken`和`CloseBraceToken`。第 4 行是一个`EnumMemberDeclaration`，第 3 行是附加到该`EnumMemberDeclaration`上的特性。`EnumMemberDeclaration`还包含一个`EqualsValueClause`，你可以在其中显式地为成员赋值。对于这样一个简单的结构来说，组件已经相当多了。

回顾表 3-7，你可以很容易地看出填充`enum`细节的数据来源。对于`LoanCodeType`表中的每条记录，我们都会有一个`EnumDeclaration`。`Enum`的名称来自“简短描述”列。对于`LoanCode`表中的每条匹配记录，我们定义一个`EnumMemberDeclaration`。其名称来自“简短描述”，分配给`EnumMember`的值来自“贷款代码 ID”列，而传递给`DescriptionAttribute`的`AttributeArgument`则来自“详细描述”列。

你可以将这些相关细节整合到简单的对象中——`EnumTypeItem`和`EnumTypeDetailItem`（参见清单 5-2）。

```
public class EnumTypeItem
{
    public string ShortDescription { get; set; }
    public string LongDescription { get; set; }
    public bool IsRange { get; set; }
    public int Id { get; set; }
}
public class EnumTypeDetailItem
{
    public int LoanCodeId { get; set; }
    public int LoanCodeTypeId { get; set; }
    public string ShortDescription { get; set; }
    public string LongDescription { get; set; }
}
```
清单 5-2. 枚举细节的容器对象

**提示**

创建这样简单的对象来保存代码生成的元数据，有助于将元数据与代码生成逻辑分离，并使代码生成逻辑更简单，因为它无需处理元数据的获取和映射。

你可以通过几个简单的 SQL 查询来填充这些类型，如清单 5-3 所示。

```
public static IList GetEnumData(Database database)
{
    if (database == null) throw new Exception("Playground database was not found ");
    var sql = @"SELECT
        LoanCodeTypeId,
        ShortDescription,
        LongDescription,
        IsRange
        FROM dbo.LoanCodeType";
    var data = database.ExecuteWithResults(sql);
    var table = data.Tables[0];
    var enumTypes = new List<EnumTypeItem>();
    foreach (DataRow record in table.Rows)
    {
        var item = (new EnumTypeItem
        {
            Id = (int)record[0],
            ShortDescription = (string)record[1],
            LongDescription = (string)record[2],
            IsRange = (bool)record[3],
            Details = new List<EnumTypeDetailItem>()
        });
        sql = @"SELECT  LoanCodeId ,
                        LoanCodeTypeId ,
                        ShortDescription ,
                        ISNULL(LongDescription, '')
                FROM    LoanCode
                WHERE   LoanCodeTypeId = " + record[0].ToString();
        var details = database.ExecuteWithResults(sql);
        foreach (DataRow row in details.Tables[0].Rows)
        {
            item.Details.Add(new EnumTypeDetailItem
            {
                LoanCodeId = (int)row[0],
                LoanCodeTypeId = item.Id,
                LongDescription = (string)row[3],
                ShortDescription = (string)row[2]
            });
        }
        enumTypes.Add(item);
    }
    return enumTypes;
}
```
清单 5-3. 填充 EnumDetail

**注意**

此代码使用 SMO（SQL Server 管理对象）库来获取元数据。你可以使用任何你熟悉的数据访问逻辑。

现在你已经掌握了相关细节并知道它们的位置，就可以开始生成代码了。有几种不同的方法可供选择。一种方法依赖于解析示例代码，然后操作生成的`SyntaxTree`中的`SyntaxNodes`来获得你想要的结果。另一种方法依赖于使用`SyntaxFactory`逐块构建你想要的代码。`SyntaxFactory`为每种语言构造都提供了创建相应`SyntaxNode`的方法。

C# 语法通常是无歧义的。`ParseText`构建`SyntaxTree`的方式通常只有一种，因此只需做出少量假设。然而，由于使用`SyntaxFactory`方法时一切都是强类型的，你将能对最终的`SyntaxTree`拥有最大的控制权。一些性能测试表明`ParseText`方法性能更优。这很可能是 Roslyn 内部优化的结果。

**提示**

你会听到人们争论哪种方法更好。最终，请使用你最熟悉的方法。这里我们将混合使用两种方法，从一些示例代码开始，但在需要时使用`SyntaxFactory`。

我们将从一些待解析的文本开始，如清单 5-4 所示。

```
var code = @"
[EnumDescription("" "")]
public enum EnumName
{
    [MemberDescription ("" "")]
    Name = Value;
}";
var syntaxTree = CSharpSyntaxTree.ParseText(code);
```
清单 5-4. 创建初始 SyntaxTree

**注意**

清单 5-4 中的`SyntaxTree`将作为每个`enum`的基础。当你遍历`EnumTypeItems`列表时，我们会引用这个`SyntaxTree`。

这里的主要过程是找到你想要操作的相关节点，并用元数据中的细节替换关键信息。如果`LongDescription`有实际值，你可以先填充`EnumDescription`特性的细节（参见清单 5-5）。

### 清单 5-5. 为枚举添加 DescriptionAttribute

```csharp
var newSyntaxTree = syntaxTree.GetRoot();
if (!string.IsNullOrEmpty(data.LongDescription))
{
    var literal = newSyntaxTree.DescendantNodes()
        .OfType<LiteralExpressionSyntax>().FirstOrDefault();
    var newLiteral = SyntaxFactory.LiteralExpression
        (SyntaxKind.StringLiteralExpression,
        SyntaxFactory.Literal(data.LongDescription));
    newSyntaxTree = newSyntaxTree.ReplaceNode(literal,
        newLiteral);
}
else
{
    var attribute = newSyntaxTree.DescendantNodes()
        .OfType<AttributeSyntax>().FirstOrDefault();
    if (attribute != null)
        newSyntaxTree = newSyntaxTree.RemoveNode
            (attribute, SyntaxRemoveOptions.KeepNoTrivia);
}
```

如果你有一个`LongDescription`要放入`EnumDescription`属性中，你需要找到与该参数关联的`LiteralExpressionSyntax`，并用一个新的`Literal`替换它。如果没有`LongDescription`可用，则找到`AttributeSyntax`并将其从语法树中移除。接下来，我们将填充`enum`的真实名称。为此，你需要找到`EnumDeclaration`的`IdentifierToken`，并用一个包含`enum`名称的新标识符替换它，如清单 5-6 所示。

### 清单 5-6. Renaming the Enum

```csharp
var identifierToken = newSyntaxTree.DescendantTokens()
    .First(t => t.IsKind(SyntaxKind.IdentifierToken)
    && t.Parent.Kind() == SyntaxKind.EnumDeclaration);
var newIdentifier = SyntaxFactory.Identifier
    (data.ShortDescription.Replace(" ", ""));
newSyntaxTree = SyntaxFactory.SyntaxTree
    (newSyntaxTree.ReplaceToken(identifierToken, newIdentifier)).GetRoot();
```

## 提示

这里我们去除`ShortDescription`中的空白字符（如果有的话），以便为`enum`获取一个有效的名称。根据你的数据和需求，你可能需要进行额外的数据清理，以便为`enum`生成合适的名称。

现在，你可以准备遍历`EnumTypeItem.Details`，并将成员添加到`enum`中。首先从原始语法树中找到`EnumMemberDeclarationSyntax`，然后通过重命名来修改成员声明，如清单 5-7 所示。

### 清单 5-7. Renaming the Enum Member

```csharp
var memberDeclaration = newSyntaxTree.DescendantNodes()
    .OfType<EnumMemberDeclarationSyntax>()
    .FirstOrDefault();
memberDeclaration = memberDeclaration.WithIdentifier
    (SyntaxFactory.Identifier(item.ShortDescription
    .Replace(" ", "")));
```

你还需要显式设置`enum`项的值，如清单 5-8 所示。

### 清单 5-8. Assigning a Value to the Enum Member

```csharp
memberDeclaration = memberDeclaration.
    WithEqualsValue(SyntaxFactory
    .EqualsValueClause(SyntaxFactory.LiteralExpression
    (SyntaxKind.NumericLiteralExpression,
    SyntaxFactory.Literal(item.LoanCodeId))));
```

现在，你可以将注意力转向`MemberDescription`属性。如果你有一个`LongDescription`，则将其添加到描述中；如果没有，则直接移除该属性。无论哪种情况，首先找到该属性。参见清单 5-9。

### 清单 5-9. Adding a Description Attribute to the Enum Member

```csharp
var attributeDeclaration =
    memberDeclaration.DescendantNodes()
    .OfType<AttributeSyntax>()
    .FirstOrDefault();
if (!string.IsNullOrEmpty(item.LongDescription))
{
    var description =
        attributeDeclaration.DescendantNodes()
        .OfType<LiteralExpressionSyntax>()
        .FirstOrDefault();
    var newDescription = SyntaxFactory.LiteralExpression
        (SyntaxKind.StringLiteralExpression,
        SyntaxFactory.Literal(item.LongDescription));
    var newAttribute = attributeDeclaration.ReplaceNode
        (description, newDescription);
    memberDeclaration = memberDeclaration.ReplaceNode
        (attributeDeclaration, newAttribute);
}
else
{
    memberDeclaration = memberDeclaration.RemoveNode
        (attributeDeclaration,
        SyntaxRemoveOptions.KeepNoTrivia);
}
```

## 警告

始终记住，`Roslyn`对象是不可变的。你必须跟踪函数调用的返回值，并将新对象重新合并到语法树中，否则你所做的任何更改都将丢失。

处理完`EnumTypeItem`中的所有详细信息后，你应该清理并移除用作起点的第一个成员：

```csharp
var firstMember = newSyntaxTree.DescendantNodes()
    .OfType<EnumMemberDeclarationSyntax>().FirstOrDefault();
newSyntaxTree = newSyntaxTree.RemoveNode(firstMember, SyntaxRemoveOptions.KeepNoTrivia);
```

## 注意

由于条件属性需要为`enum`及其值提供额外的元数据，生成`enum`比预期的要困难，但在生成的代码中提供这些数据是值得额外付出的努力。

针对你在第 3 章末尾看到的`LoanCodeType`和`LoanCode`表运行此代码，将生成清单 5-10 中所示的`enum`。

### 生成的枚举

```
[EnumDescription("Type of documentation used to verify income")]
public enum DocumentationType
{
[MemberDescription("Full Documentation")]
FullDoc = 2,
[MemberDescription("Lite Documentation")]
LiteDoc = 3,
[MemberDescription("No Documentation")]
NoDoc = 4
}
[EnumDescription("Number of Months Bank Statements available")]
public enum BankStatements
{
[MemberDescription("Six Months")]
SixMonths = 5,
[MemberDescription("Twelve Months")]
TwelveMonths = 6,
[MemberDescription("Twenty Four Months")]
TwentyFourMonths = 7
}
[EnumDescription("Reason for this loan")]
public enum LoanPurpose
{
[MemberDescription("Purchase")]
Purchase = 8,
[MemberDescription("Cash Our Refinance")]
CashOurRefinance = 9,
[MemberDescription("Debt Consolidation")]
DebtConsolidation = 10
}
[EnumDescription("Property Type")]
public enum PropertyType
{
[MemberDescription("Detached")]
Detached = 11,
[MemberDescription("Semi Detached")]
SemiDetached = 12,
[MemberDescription("Townhome")]
Townhome = 13,
[MemberDescription("Condo")]
Condo = 14,
[MemberDescription("Brownstone")]
Brownstone = 15
}
[EnumDescription("Appraisal Type")]
public enum AppraisalType
{
[MemberDescription("Tax Appraisal")]
TaxAppraisal = 16,
[MemberDescription("Market Comparison")]
MarketComparison = 17,
[MemberDescription("Drive By Appraisal")]
DriveByAppraisal = 18,
[MemberDescription("Full Walk Through")]
FullWalkThrough = 19
}
[EnumDescription("Number of comparable properties included in the appraisal")]
public enum Comps
{
[MemberDescription("One Comp")]
OneComp = 20,
[MemberDescription("Two Comps")]
TwoComps = 21,
[MemberDescription("Three Comps")]
ThreeComps = 22
}
[EnumDescription("Location")]
public enum Location
{
[MemberDescription("Urban")]
Urban = 23,
[MemberDescription("Suburban")]
Suburban = 24,
[MemberDescription("Rural")]
Rural = 25
}
```

## Hello World

现在让我们将注意力转回到第 3 章的`GreetingRules`。为方便参考，`表 5-1`中重复列出了其中定义的规则。

`表 5-1.` 问候规则定义

| 问候规则 ID | 最小小时 | 最大小时 | 性别 | 婚姻状况 | 问候语 |
| --- | --- | --- | --- | --- | --- |
| 1 | NULL | 11 | 1 | NULL | Good Morning Mr. |
| 2 | NULL | 11 | 2 | 1 | Good Morning Mrs. |
| 3 | NULL | 11 | 2 | 2 | Good Morning Ms. |
| 4 | 12 | 17 | 1 | NULL | Good Afternoon Mr. |
| 5 | 12 | 17 | 2 | 1 | Good Afternoon Mrs. |
| 6 | 12 | 17 | 2 | 2 | Good Afternoon Ms. |
| 7 | 18 | 22 | 1 | NULL | Good Evening Mr. |
| 8 | 18 | 22 | 2 | 1 | Good Evening Mrs. |
| 9 | 18 | 22 | 2 | 2 | Good Evening Ms. |
| 10 | 23 | NULL | 1 | NULL | Good Night Mr. |
| 11 | 23 | NULL | 2 | 1 | Good Night Mrs. |
| 12 | 23 | NULL | 2 | 2 | Good Night Mrs. |

如第 3 章所述，这些规则可以通过`清单 5-11`所示的逻辑来实现。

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
```

`清单 5-11.` 问候规则的示例实现

> **注意：** 这只是查找数据所隐含规则的一个示例。为简洁起见，其余规则已省略。

为了简化生成代码所需的逻辑和代码，我们将反转规则定义中隐含的所有条件语句。我们不再测试以确保`IGreetingProfile`参数的数据满足所有条件，而是检查`IGreetingProfile`可能不满足条件的所有方式，并在任何条件不满足时立即返回`null`。实现`GreetingRule1`最直接、最直观的方法可能如`清单 5-12`所示。

```
public string Rule1(IGreetingProfile data)
{
if ((data.Hour <= 11) && (data.Gender == 1))
return "Good Morning Mr. " + data.LastName;
else return null;
}
```

`清单 5-12.` 问候规则的直接字面解释

这是对参考数据的直接字面解释，但通过反转条件，你可以得到更简单的实现，如`清单 5-13`所示。

### 清单 5-13. 基于反转逻辑的简化实现

```csharp
public string Rule1(IGreetingProfile data)
{
    if (data.Hour > 11) return null;
    if (data.Gender != 1) return null;
    return "Good Morning Mr. " + data.LastName;
}
```

无论条件语句的数量及其相对复杂性如何，第二种方法都能让你避免所有嵌套的条件语句，并绕过复合条件语句。

> 提示： 这将使代码生成器更易于编写、更易于理解，并且生成器中逻辑错误的可能性更小。

正如你对`enum`所做的那样，你从一个用于保存`GreetingRule`详细信息的简单对象开始，如清单 5-14 所示。

### 清单 5-14. 用于保存 GreetingRule 元数据的简单对象

```csharp
public class GreetingRuleDetail
{
    public int GreetingRuleId { get; set; }
    public int? HourMin { get; set; }
    public int? HourMax { get; set; }
    public int? Gender { get; set; }
    public int? MaritalStatus { get; set; }
    public string Greeting { get; set; }
}
```

> 注意： 这些属性大多可为空，这反映了数据模型。如果某个属性未指定值，则该属性将不作为规则评估的因素。

我们将使用这个对象以及第 3 章的`IGreetingProfile`，如清单 5-15 所示。

### 清单 5-15. 传递给每个待评估问候规则的 IGreetingProfile

```csharp
public interface IGreetingProfile
{
    int Hour { get; set; }
    int Gender { get; set; }
    int MaritalStatus { get; set; }
    string FirstName { get; set; }
    string LastName { get; set; }
}
```

要生成代码，首先运行一个简单的查询来获取详细信息。获取这些详细信息后，你遍历`GreetingRuleDetail`项，并为每个项创建一个新方法。由于我们简化了逻辑，你可以单独处理每个条件，并仅为有值的每个条件添加一个条件（参见清单 5-16）。

### 清单 5-16. 生成问候规则的主驱动程序

```csharp
var code = @"public class GreetingRules{}";
var method = @"public string Rule(IGreetingProfile data){}";
var syntaxTree = CSharpSyntaxTree.ParseText(code).GetRoot();
var methodSyntaxTree = CSharpSyntaxTree.ParseText(method)
    .GetRoot();
var classDeclaration = syntaxTree.DescendantNodes()
    .OfType<ClassDeclarationSyntax>()
    .FirstOrDefault();
var originalDeclaration = classDeclaration;
foreach (var rule in GetGreetingRuleDetails())
{
    var greetingRule = methodSyntaxTree.DescendantNodes()
        .OfType<MethodDeclarationSyntax>()
        .FirstOrDefault();
    var identifierToken = greetingRule.DescendantTokens()
        .First(t => t.IsKind(SyntaxKind.IdentifierToken)
            && t.Parent.Kind() == SyntaxKind.MethodDeclaration);
    var newIdentifier = SyntaxFactory.Identifier
        ("Rule" + rule.GreetingRuleId);
    greetingRule = greetingRule
        .ReplaceToken(identifierToken, newIdentifier);
    if (rule.HourMin.HasValue)
    {
        var newBlock = ProcessHourCondition(rule.HourMin.Value,
            greetingRule.Body, SyntaxKind.LessThanExpression);
        greetingRule = greetingRule.WithBody(newBlock);
    }
    if (rule.HourMax.HasValue)
    {
        var newBlock = ProcessHourCondition(rule.HourMax.Value,
            greetingRule.Body, SyntaxKind.GreaterThanExpression);
        greetingRule = greetingRule.WithBody(newBlock);
    }
    if (rule.Gender.HasValue)
    {
        var newBlock = ProcessEqualityComparison("Gender",
            rule.Gender.Value, greetingRule.Body);
        greetingRule = greetingRule.WithBody(newBlock);
    }
    if (rule.MaritalStatus.HasValue)
    {
        var newBlock = ProcessEqualityComparison("MaritalStatus",
            rule.MaritalStatus.Value, greetingRule.Body);
        greetingRule = greetingRule.WithBody(newBlock);
    }
    var currentBlock = AddRuleReturnValue
        (greetingRule.Body,  rule);
    greetingRule = greetingRule.WithBody(currentBlock);
    classDeclaration = classDeclaration.AddMembers(greetingRule);
}
```

这向你展示了生成规则的一般结构，但大部分细节都在辅助方法`ReturnNull`、`AddRuleReturnValue`、`ProcessHourCondition`和`ProcessEqualityComparison`中。这些方法允许你重用大量逻辑，并使逻辑结构更加清晰。

让我们从最简单的开始。`ReturnNull`将生成一个带有字面量`null`的`ReturnStatementSyntax`，如清单 5-17 所示。

### 清单 5-17. ReturnNull 辅助方法

```csharp
private static ReturnStatementSyntax ReturnNull()
{
    return SyntaxFactory.ReturnStatement
        (SyntaxFactory.LiteralExpression(
            SyntaxKind.NullLiteralExpression));
}
```

`AddRuleReturnValue`稍微复杂一些。在这里，你需要生成如下所示的代码：

```csharp
return "Good Morning Mr. " + data.LastName;
```

字符串字面量来自`rule.Greeting`。如果所有内部测试均未失败，每个方法将返回此值，如清单 5-18 所示。

### 清单 5-18. 从规则返回成功值的代码

```csharp
private static BlockSyntax AddRuleReturnValue
(BlockSyntax currentBlock, GreetingRuleDetail rule)
{
    var ruleGreeting = SyntaxFactory.LiteralExpression
    (SyntaxKind.StringLiteralExpression,
    SyntaxFactory.Literal(rule.Greeting));
    var lastName = SyntaxFactory.MemberAccessExpression
    (SyntaxKind.SimpleMemberAccessExpression,
    SyntaxFactory.IdentifierName("data"),
    SyntaxFactory.IdentifierName("LastName"));
    var assignment = SyntaxFactory.BinaryExpression
    (SyntaxKind.AddExpression, ruleGreeting, lastName);
    var returnStatement = SyntaxFactory.ReturnStatement(assignment);
    return currentBlock.AddStatements(new StatementSyntax[]
    { returnStatement });
}
```

由于传入了比较类型，你可以使用同一方法来处理最小小时和最大小时的比较。清单 5-19 展示了如何反转逻辑。

### 清单 5-19. `ProcessHourCondition`

```csharp
ProcessHourCondition(rule.HourMin.Value, greetingRule.Body, SyntaxKind.LessThanExpression);
ProcessHourCondition(rule.HourMax.Value, greetingRule.Body, SyntaxKind.GreaterThanExpression);

private static BlockSyntax ProcessHourCondition(int hourValue,
    BlockSyntax currentBlock, SyntaxKind comparisonType)
{
    var hourExpression = SyntaxFactory.MemberAccessExpression(
        SyntaxKind.SimpleMemberAccessExpression,
        SyntaxFactory.IdentifierName("data"),
        SyntaxFactory.IdentifierName("Hour"));
    var condition = SyntaxFactory.BinaryExpression(comparisonType,
        hourExpression,
        SyntaxFactory.LiteralExpression(
            SyntaxKind.NumericLiteralExpression,
            SyntaxFactory.Literal(hourValue)));
    var newConditional = SyntaxFactory.IfStatement(
        condition, ReturnNull());
    return currentBlock.AddStatements(new StatementSyntax[] {
        newConditional });
}
```

对于`Gender`和`MaritalStatus`参数，你可以通过传入要测试的`IGreetingProfile`中的参数来重用相同的评估逻辑，如清单 5-20 所示。

### 清单 5-20. `ProcessEqualityComparison`

```csharp
private static BlockSyntax ProcessEqualityComparison
    (string whichEquality, int value, BlockSyntax currentBlock)
{
    var genderReference = SyntaxFactory.MemberAccessExpression(
        SyntaxKind.SimpleMemberAccessExpression,
        SyntaxFactory.IdentifierName("data"),
        SyntaxFactory.IdentifierName(whichEquality));
    var condition = SyntaxFactory.BinaryExpression
    (SyntaxKind.NotEqualsExpression,
        genderReference, SyntaxFactory.LiteralExpression(
            SyntaxKind.NumericLiteralExpression,
            SyntaxFactory.Literal(value)));
    var newConditional = SyntaxFactory.IfStatement(condition,
        ReturnNull());
    return currentBlock.AddStatements(new StatementSyntax[] {
        newConditional });
}
```

> **注意**：尽管规则定义为需要匹配，但你反转了逻辑，因此如果条件不匹配，代码将返回`null`。

运行此代码时，你将得到与第 3 章中手动编写的相同代码。你可以在清单 5-21 中看到运行此代码的结果。

### 清单 5-21. 生成的`GreetingRules`

```csharp
public class GreetingRules
{
    public string Rule1(IGreetingProfile data)
    {
        if (data.Hour > 11)
            return null;
        if (data.Gender != 1)
            return null;
        return "Good Morning Mr." + data.LastName;
    }

    public string Rule2(IGreetingProfile data)
    {
        if (data.Hour > 11)
            return null;
        if (data.Gender != 2)
            return null;
        if (data.MaritalStatus != 1)
            return null;
        return "Good Morning Mrs. " + data.LastName;
    }

    public string Rule3(IGreetingProfile data)
    {
        if (data.Hour > 11)
            return null;
        if (data.Gender != 2)
            return null;
        if (data.MaritalStatus != 2)
            return null;
        return "Good Morning Ms." + data.LastName;
    }

    public string Rule4(IGreetingProfile data)
    {
        if (data.Hour  17)
            return null;
        if (data.Gender != 1)
            return null;
        return "Good Afternoon Mr. " + data.LastName;
    }

    public string Rule5(IGreetingProfile data)
    {
        if (data.Hour  17)
            return null;
        if (data.Gender != 2)
            return null;
        if (data.MaritalStatus != 1)
            return null;
        return "Good Afternoon Mrs. " + data.LastName;
    }

    public string Rule6(IGreetingProfile data)
    {
        if (data.Hour  17)
            return null;
        if (data.Gender != 2)
            return null;
        if (data.MaritalStatus != 2)
            return null;
        return "Good Afternoon Ms. " + data.LastName;
    }
}
```

## 自动化核保

如第 3 章所述，核保规则的定义需要多个表。本节将探讨一种实现方案，该方案可通过两个表——`UnderwritingRule` 和 `UnderwritingRuleDetail`——来定义核保规则。`UnderwritingRule` 表中的每条记录对应一条核保规则，而 `UnderwritingRuleDetail` 表中所有具有相同 `UnderwritingRuleId` 的记录，都将构成该核保规则定义的一部分。

> **注意**
> 核保规则的定义因分散在多个表以及明细表中的多条记录而变得复杂。

你可以通过两个 SQL 查询来收集定义核保规则所需的所有相关细节，如代码清单 5-22 所示。

```sql
SELECT  RuleName ,
        ShortDescription ,
        EffectiveDate ,
        ExpirationDate ,
        UnderwritingRuleId
FROM    dbo.UnderwritingRule;
```

*代码清单 5-22. 获取核保规则元数据的查询*

以及

```sql
SELECT  UnderwritingRuleDetailId ,
        UnderwritingRuleDetail.UnderwritingRuleId ,
        UnderwritingRuleDetail.LoanCodeId ,
        [Min] ,
        [Max] ,
        Sequence ,
        LoanCode.LoanCodeTypeId ,
        LoanCode.ShortDescription ,
        LoanCode.LongDescription,
        IsRange
FROM    dbo.UnderwritingRuleDetail
INNER JOIN dbo.LoanCode ON LoanCode.LoanCodeId = UnderwritingRuleDetail.LoanCodeId
INNER JOIN dbo.LoanCodeType ON LoanCodeType.LoanCodeTypeId = LoanCode.LoanCodeTypeId
WHERE   UnderwritingRuleId = @RuleId
ORDER BY Sequence;
```

你可以使用几个简单的对象在代码中承载这些细节，如代码清单 5-23 所示。

```csharp
public class UnderwritingRule
{
    public string RuleName { get; set; }
    public string ShortDescription { get; set; }
    public DateTime? EffectiveDate { get; set; }
    public DateTime? ExpirationDate { get; set; }
    public List<UnderwritingRuleDetail> Details { get; set; }
}
```

*代码清单 5-23. 用于承载核保规则元数据的容器对象*

以及

```csharp
public class UnderwritingRuleDetail
{
    public int UnderwritingRuleDetailId { get; set; }
    public int UnderwritingRuleId { get; set; }
    public int LoanCodeId { get; set; }
    public decimal? Min { get; set; }
    public decimal? Max { get; set; }
    public int Sequence { get; set; }
    public int LoanCodeTypeId { get; set; }
    public string ShortDescription { get; set; }
    public string LongDescription { get; set; }
    public bool IsRange { get; set; }
}
```

在实现规则时，我们将对第 3 章的做法稍作改动。我们将不再使用复合条件来列出给定贷款代码的每个有效值，而是将有效值加载到一个数组中，然后检查该数组是否包含传入的贷款代码值。这与你从原始数据中可能预期的逻辑略有不同，但它使生成的条件语句不那么复杂。通过这种实现，像代码清单 5-24 中所示的复杂条件，可以转换为代码清单 5-25 中所示的更精简的实现。

```csharp
private bool DirectLogic (ILoanCodes data)
{
    if (data.Code4 == 1 || data.Code4 == 2 || data.Code4 == 3 || data.Code5 == 4)
        return true;
    return false;
}
```

*代码清单 5-24. 评估有效值的直接实现*

```csharp
private bool ContainsLogic (ILoanCodes data)
{
    var target = new[] { 1, 2, 3, 4 };
    if (!target.Contains(data.Code4))
        return false;
    return true;
}
```

*代码清单 5-25. 重构逻辑以降低复杂度*

> **注意**
> 无论给定贷款代码有多少个有效值，评估每个条件的复杂度将保持不变。

> **提示**
> 任何时候，只要你能降低待生成代码的复杂度，你也就降低了生成器的复杂度，从而减少生成器中出现错误的可能性。

生成这些规则的基本驱动逻辑遵循你已经见过的基本模式，但有一些变化。你从一个简单的类 `SyntaxTree` 和一个简单的方法 `SyntaxTree` 开始。同样，你在生成的类中为每条核保规则实现一个独立的方法，每个方法都将接收一个已知的接口，该接口公开了评估这些规则所需的所有数据。基本的生成器如代码清单 5-26 所示。

```csharp
public static void GenerateRules()
{
    var code = @"public class UnderwritingRules{}";
    var method = @"public bool Rule(ILoanCodes data)
    {
        var target = new []{};
    }";
    var syntaxTree = CSharpSyntaxTree.ParseText(code).GetRoot();
    var classDeclaration = syntaxTree.DescendantNodes()
        .OfType<ClassDeclarationSyntax>().FirstOrDefault();
    var originalDeclaration = classDeclaration;
    foreach (var rule in GetUnderwritingRules())
    {
        var methodSyntaxTree =
            CSharpSyntaxTree.ParseText(method).GetRoot();
        var underwritingRule = methodSyntaxTree.DescendantNodes()
            .OfType<MethodDeclarationSyntax>().FirstOrDefault();
        underwritingRule = RenameRule(rule.RuleName, underwritingRule);
        underwritingRule = underwritingRule
            .WithLeadingTrivia(new SyntaxTrivia[] {
                SyntaxFactory.Comment("// " + rule.ShortDescription) });
        underwritingRule = underwritingRule
            .WithBody( ProcessLoanCodes(rule, underwritingRule.Body));
        var currentBlock = underwritingRule.Body;
        currentBlock = currentBlock
            .AddStatements(new StatementSyntax[] { ReturnTrue() });
        underwritingRule = underwritingRule.WithBody(currentBlock);
        classDeclaration = classDeclaration
            .AddMembers(underwritingRule);
    }
    Console.WriteLine(classDeclaration.NormalizeWhitespace());
}
```

*代码清单 5-26. 生成核保规则的主驱动程序*

实现规则的大部分工作由 `ProcessLoanCodes` 方法处理。你需要处理两种类型的处理。更常见的情况是实际值必须匹配有效值列表中的一个，例如 `LoanPurpose` 必须是 Refi Cash Out 或 Refi Debt Consolidation。另一种情况是 `LoanCodeType` 是一个范围，实际值必须在指定的最小值和最大值之间，例如 LTV 必须在 80% 到 85% 之间。

> **注意**
>
> 对于基于范围的规则，必须指定最小值或最大值。可以指定其中一个，也可以两者都指定。如果两者都留空，则该规则将毫无意义，并且可能定义不当。

无论你处理的是哪种类型的 `LoanCode`，你都需要先按 `LoanCodeType` 进行分组。当给定的 `LoanCodeType` 有多个明细记录时，每个明细记录将为该 `LoanCode` 定义一个有效值。当 `LoanCodeType` 是一个范围时，通常只有一个明细记录，但存在多个记录也是有效的，并且应该予以支持。代码清单 5-27 展示了如何处理和支持这两种类型的贷款代码。

```csharp
private static BlockSyntax ProcessLoanCodes(UnderwritingRule rule,
BlockSyntax underwritingRule)
{
var loanCodeTypes = from d in rule.Details
group d by new { d.LoanCodeTypeId, d.IsRange }
into loanCodes
select loanCodes;
foreach (var loanCodeType in loanCodeTypes)
{
var loanCodeTypeId = loanCodeType.Key.LoanCodeTypeId;
if (!loanCodeType.Key.IsRange)
{
var initializationExpressions = new
List();
foreach (var detail in loanCodeType)
{
initializationExpressions
.Add(SyntaxFactory.LiteralExpression
(SyntaxKind.StringLiteralExpression,
SyntaxFactory.Literal(detail.LoanCodeId)));
}
underwritingRule = ProcessLoanCodeCondition(loanCodeTypeId,
underwritingRule, initializationExpressions);
}
else
{
foreach (var detail in loanCodeType)
{
if (detail.Max.HasValue)
underwritingRule = ProcessLoanCodeRangeCondition
(loanCodeTypeId, underwritingRule,
SyntaxKind.GreaterThanExpression,
detail.Max.Value);
if (detail.Min.HasValue)
underwritingRule = ProcessLoanCodeRangeCondition
(loanCodeTypeId, underwritingRule,
SyntaxKind.LessThanExpression,
detail.Min.Value);
}
}
}
return underwritingRule;
}
```

清单 5-27. `ProcessLoanCodes`

**注意**

`underwritingRule` 通过这些方法调用的返回值进行追踪，因为 `SyntaxTree` 是不可变的。原始树永远不会改变，因此每次做出更改时，都必须用最新创建的版本替换对它的引用。

`ProcessLoanCodeCondition` 如清单 5-28 所示，负责构建目标数组，并确保传入的实际值位于有效值列表中。否则，返回 false。

```csharp
private static BlockSyntax ProcessLoanCodeCondition(int loanCode,
BlockSyntax currentBlock, List initializationExpressions)
{
var assignmentStatement = ReinitializeTargetArray(currentBlock,
initializationExpressions);
currentBlock = currentBlock.AddStatements
(new StatementSyntax[] { assignmentStatement });
var codeExpression = SyntaxFactory.MemberAccessExpression(
SyntaxKind.SimpleMemberAccessExpression,
SyntaxFactory.IdentifierName("data"),
SyntaxFactory.IdentifierName("Code" + loanCode));
var target = SyntaxFactory.MemberAccessExpression
(SyntaxKind.SimpleMemberAccessExpression,
SyntaxFactory.IdentifierName("target"),
SyntaxFactory.IdentifierName("Contains"));
var argument = SyntaxFactory.Argument(codeExpression);
var argumentList = SyntaxFactory.SeparatedList(new[] { argument });
var contains = SyntaxFactory.InvocationExpression(target,
SyntaxFactory.ArgumentList(argumentList));
var notContains = SyntaxFactory.BinaryExpression
(SyntaxKind.NotEqualsExpression, contains,
SyntaxFactory.LiteralExpression
(SyntaxKind.TrueLiteralExpression));
var newConditional = SyntaxFactory.IfStatement(notContains,
ReturnFalse());
return currentBlock.AddStatements(new StatementSyntax[] {
newConditional });
}
```

清单 5-28. `ProcessLoanCodeCondition`

`ReinitializeTargetArray` 将处理用新代码类型的有效代码值重置局部变量 `target` 的逻辑。该逻辑如清单 5-29 所示。

```csharp
private static ExpressionStatementSyntax ReinitializeTargetArray
(BlockSyntax currentBlock,
List initializationExpressions)
{
var declarator = currentBlock.DescendantNodes()
.OfType()
.FirstOrDefault();
var init = declarator.Initializer;
var initializationExpression = currentBlock.DescendantNodes()
.OfType()
.FirstOrDefault();
initializationExpression = initializationExpression
.AddInitializerExpressions
(initializationExpressions.ToArray());
var variableIdentifier = SyntaxFactory.IdentifierName("target");
var assignment = SyntaxFactory.AssignmentExpression
(SyntaxKind.SimpleAssignmentExpression,
variableIdentifier, initializationExpression);
var assignmentStatement =
SyntaxFactory.ExpressionStatement(assignment);
return assignmentStatement;
}
```

清单 5-29. `ReinitializeTargetArray`

评估范围条件的逻辑更简单，只需更改比较类型即可利用相同的生成逻辑，如清单 5-30 所示。

# 总结

在本书中，我们重点讨论了两种反复出现的业务逻辑类型，这有助于突出更广泛的可能业务场景。虽然我们花了很多篇幅关注 Hello World 问候规则和通用的核保规则，但这里遵循的概念和最佳实践适用于许多不同的场景。其中一些最佳实践包括：

*   定义一个单独的简单类来容纳驱动代码生成的元数据。

*   将元数据的检索和映射与代码生成过程分离。

*   尽可能简化待生成代码的逻辑。这将简化代码生成器，从而提高生成代码的质量。

*   始终记住 Roslyn 对象是不可变的。必须保存方法调用的返回值并将其合并回原始的 `SyntaxTree`，否则更改将丢失。

现在你已经探索了如何构建数据以表达业务逻辑，以及如何使用 Roslyn 生成业务逻辑，你可以将注意力转向如何部署这些生成的代码。

```csharp
private static BlockSyntax ProcessLoanCodeRangeCondition
(int loanCodeTypeId, BlockSyntax underwritingRule,
SyntaxKind comparisonType, decimal codeValue)
{
var codeExpression = SyntaxFactory.MemberAccessExpression(
SyntaxKind.SimpleMemberAccessExpression,
SyntaxFactory.IdentifierName("data"),
SyntaxFactory.IdentifierName("Code" + loanCodeTypeId));
var condition = SyntaxFactory.BinaryExpression(comparisonType,
codeExpression,SyntaxFactory.LiteralExpression
(SyntaxKind.NumericLiteralExpression,
SyntaxFactory.Literal(codeValue)));
var newConditional = SyntaxFactory.IfStatement(condition,
ReturnFalse());
return underwritingRule.AddStatements(new StatementSyntax[]
{ newConditional });
}
```

清单 5-30. `ProcessLoanCodeRangeCondition`

如果你对第 3 章中的三个核保规则运行生成器，你将得到清单 5-31 所示的实现。

```csharp
public class UnderwritingRules
{
// 完整文档要求：购买独栋住宅需提供 2 年银行对账单
public bool FullDocRequirements(ILoanCodes data)
{
var target = new int [] { };
target = new[] { 1 };
if (target.Contains(data.Code1) != true)
return false;
target = new[] { 7 };
if (target.Contains(data.Code3) != true)
return false;
target = new[] { 10, 11 };
if (target.Contains(data.Code4) != true)
return false;
target = new[] { 4, 5, 6 };
if (target.Contains(data.Code2) != true)
return false;
return true;
}
// 购买房产需进行含 3 个可比案例的评估
public bool AppraisalRequirements(ILoanCodes data)
{
var target = new int [] { };
target = new[] { 7 };
if (target.Contains(data.Code3) != true)
return false;
target = new[] { 21 };
if (target.Contains(data.Code6) != true)
return false;
target = new[] { 16, 17, 18 };
if (target.Contains(data.Code5) != true)
return false;
return true;
}
// 再融资时，若信用评分低于 650，则最高 LTV 为 80%，除非 DTI 低于 40%
public bool LTVGuideline(ILoanCodes data)
{
var target = new int[] { };
target = new[] { 8, 9 };
if (target.Contains(data.Code3) != true)
return false;
if (data.Code10 > 650M)
return false;
if (data.Code8 > 40M)
return false;
if (data.Code9 > 80M)
return false;
return true;
}
}
```

清单 5-31. 生成的核保规则

### 注意

数字字面量末尾的 `M` 指示编译器将该值视为 `decimal`。你可能还会遇到后缀 `L`、`D`、`F` 和 `U`。它们分别代表 `Long`、`Double`、`Float` 和 `Unsigned`。这是 C# 中少数不区分大小写的情况之一。你也可以使用小写 `m`、`l`、`d` 或 `u`，但通常惯例是使用大写。