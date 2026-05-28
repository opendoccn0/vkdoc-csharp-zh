# 第 3 章

## 枚举：`LoanPurpose`

- 字段：`BusinessLaunching`
- 字段：`HomePurchase`
- 字段：`HomeImprovement`
- 字段：`Investment`
- 字段：`DebtConsolidation`
- 字段：`Education`
- 字段：`EmergencyExpendenture`
- 字段：`CarPurchase`
- 字段：`Wedding`
- 字段：`Travel`

## 枚举：`Occupancy`

- 字段：`OwnerOccupied`
- 字段：`SecondHome`
- 字段：`InvestmentProperty`

## 枚举：`PropertyTypes`

- 字段：`DetachedHouse`
- 字段：`SemiDetachedHouse`
- 字段：`Townhome`
- 字段：`Condominium`
- 字段：`BrownStone`

## 类：`GreetingRules`

- 方法：`Rule1`
- 方法：`Rule2`
- 方法：`Rule3`
- 方法：`Rule4`

## 接口：`IGreetingProfile`

- 属性：`Hour`
- 属性：`Gender`
- 属性：`MaritalStatus`
- 属性：`FirstName`
- 属性：`LastName`

## 类：`GreetingProfile`

- 属性：`FirstName`
- 属性：`Gender`
- 属性：`Hour`
- 属性：`LastName`
- 属性：`MaritalStatus`

## 接口：`ILoanCodes`

- 属性：`Code1`
- 属性：`Code2`
- 属性：`Code3`
- 属性：`Code4`
- 属性：`Code5`
- 属性：`Code6`
- 属性：`Code7`
- 属性：`Code8`
- 属性：`Code9`
- 属性：`Code10`

## 类：`Program`

- 方法：`Main`

## 类：`UnderwritingRules`

- 方法：`Rule1`

列表 4-11. 查看与 `GreetingRules` 类关联的符号数据

这只是你现在可以使用的元数据的冰山一角。

> **注意**
> 这对于将来将原始源代码作为元数据用于代码生成将非常有用。

## 绑定与分析 API

与符号 API 的情况一样，分析 API 将依赖于管道中的前一步骤。因此，你在探索符号时创建的 `CSharpCompilation` 将成为驱动分析细节的源。管道中的分析步骤被称为绑定，因为它考虑了 Roslyn 在将 `SyntaxTrees` 绑定到符号后，对其正在处理的代码所了解的一切。事实证明，它了解得相当多。

你可以通过 `SemanticModel` 来解锁这一信息源泉，只需将一个 `SyntaxTree` 传递给 `Compilation` 对象公开的 `GetSemanticMethod` 即可。通过 `SemanticModel`，编译器会将其了解到的关于该 `SyntaxTree` 如何融入正在编译的代码的所有信息全盘托出。

你可能经常需要回答关于类型声明的基类型的问题。一旦你知道某个类派生自特定类，你可能经常对其元数据感兴趣。你可以使用 `SemanticModel` 来遍历继承树，并验证这是我们感兴趣的 `TypeDeclaration`。仍在刚刚创建的 `Symbols` 类中，添加列表 4-12 中所示的 `GetBaseClasses` 静态方法。

```csharp
public static IEnumerable GetBaseClasses(SemanticModel model,
BaseTypeDeclarationSyntax type)
{
var classSymbol = model.GetDeclaredSymbol(type);
var returnValue = new List();
while (classSymbol.BaseType != null)
{
returnValue.Add(classSymbol.BaseType);
if (classSymbol.Interfaces != null)
returnValue.AddRange(classSymbol.Interfaces);
classSymbol = classSymbol.BaseType;
}
return returnValue;
}
```

列表 4-12. 使用 `SemanticModel` 获取完整的继承层次结构

此方法将向上遍历继承树直至 `System.Object`，并返回在每个级别实现的每个接口。使用此方法，你可以轻松过滤出派生自你感兴趣的特定类型或实现特定接口的类型，如列表 4-13 所示。

```csharp
public static IEnumerable
FindClassesDerivedOrImplementedByType(Compilation compilation, INamedTypeSymbol target)
{
foreach (var tree in compilation.SyntaxTrees)
{
var semanticModel = compilation.GetSemanticModel(tree);
foreach (var type in tree.GetRoot().DescendantNodes().OfType())
{
var baseClasses = GetBaseClasses(semanticModel, type);
if (baseClasses != null)
if (baseClasses.Contains(target))
yield return type;
}
}
}
var targetType = compilation.GetTypeByMetadataName("Chapter3.IGreetingProfile");
var type = Symbols.FindClassesDerivedOrImplementedByType(compilation, targetType);
Console.WriteLine(type.First().Identifier.ToFullString());
```

列表 4-13. 查找派生自特定类的 `TypeDeclarationSyntax`

## 发出 API

使用发出 API，你可以发出由编译创建的程序集。这可以输出到磁盘或内存流。你可以完全控制输出。使用 `CompilationsOptions` 对象，你可以以编程方式设置和访问项目属性页面中的每个设置，以及优化级别和平台。

在开发代码生成器时，你还会大量使用调用 `Emit` 返回的诊断信息。`EmitResult` 对象包含一个表示成功的属性，以及一个诊断集合，该集合提供对消息和源代码中出现问题的位置的访问。一旦你的代码生成器稳定下来，这将变得不那么重要，但在此之前，你会非常熟悉这些对象。

> **注意**
> 这些诊断信息也可以从多个来源获得，包括甚至在调用 `GetCompilation` 之前的 `SyntaxTree`。如果没有通过编译创建的符号信息，许多诊断可能无法通过 `SyntaxTree` 找到，但在生成代码时，在每个阶段检查诊断仍然可以揭示语法错误。

使用工作区 API，你可以轻松编译并发出生成的程序集，如列表 4-14 所示。

```csharp
var solution = work.OpenSolutionAsync(@"..\..\..\RoslynPlayGround.sln").Result;
var project = solution.Projects.FirstOrDefault(p => p.Name == "Chapter3");
if (project == null)
throw new Exception("Could not find the Chapter 3 project");
var compilation = project.GetCompilationAsync().Result;
var results = compilation.Emit("Chapter3.dll", "Chapter3.pdb");
if (!results.Success)
{
foreach (var item in results.Diagnostics)
{
if (item.Severity == DiagnosticSeverity.Error)
{
Console.WriteLine(item.GetMessage());
}
}
}
```

列表 4-14. 发出编译结果并检查诊断信息

如果发出结果不成功，那么你指定的两个文件将为空。你可以对诊断信息应用各种过滤器以突出显示最相关的信息。`DiagnosticsSeverity` 会将每个诊断分类为警告、错误、信息或隐藏。每个诊断还包含一个名为 `IsWarningAsError` 的属性，以便你可以跟踪警告是否升级为错误。

## 内存加载程序集

> **提示**
>
> 作为最佳实践，应力争在你生成的代码中不报告任何诊断信息。

或者，你可能希望将编译结果发出到 `MemoryStream`，并直接从内存加载生成的程序集，而无需将其持久化到磁盘。列表 4-15 展示了如何执行此操作，然后报告在 `GreetingRules` 类型中找到的方法。

```csharp
var memory = new MemoryStream();
var results = compilation.Emit(memory);
var assembly = Assembly.Load(memory.ToArray());
var types  = assembly.GetTypes();
var greetingRules = types.FirstOrDefault(t => t.Name == "GreetingRules");
if (greetingRules == null)
throw new Exception("Could not find the GreetingRules");
foreach (var rule in greetingRules.GetMethods(BindingFlags.Instance
| BindingFlags.DeclaredOnly
| BindingFlags.Public))
{
Console.WriteLine(rule.Name);
}
```

列表 4-15. 将程序集发出到内存

> **提示**
>
> 从内存而非磁盘加载程序集可以避免程序集被锁定的潜在风险，从而避免使未来的部署复杂化。

最后，你可能希望显式地给出一些编译选项。默认情况下，你将获得一个针对任何 CPU 的调试版本。很可能你需要一个针对特定平台的发布版本。列表 4-16 展示了一个设置最常见编译选项的示例。

```csharp
var options = new CSharpCompilationOptions(OutputKind.ConsoleApplication,
optimizationLevel: OptimizationLevel.Release, platform : Platform.X64);
project = project.WithCompilationOptions(options);
var compilation = project.GetCompilationAsync().Result;
```

列表 4-16. 为 64 位服务器上的发布版本指定编译选项

## 生成代码

有了这些背景知识，你现在知道生成代码其实就是向正在处理的 `SyntaxTree` 中添加 `SyntaxNodes` 的过程。你有几种方法可以实现这一点。你已经了解了如何使用 `CSharpSyntaxTree` 解析文本并返回一个 `SyntaxTree`。你也可以使用 `CSharp.SyntaxFactory` 来创建各种 `SyntaxNodes` 和 `SyntaxTokens`。在这里，你将同时使用这两种技术来构建一个非常简单的代码生成器。

在第 4 章的项目中，创建一个新类并将其命名为 `SimpleGenerator`。列表 4-17 显示了需要添加到这个类中的代码。

```csharp
public static SyntaxTree CreateEmptyClass(string className)
{
var code = @"
public class Class1
{
}
";
var syntaxTree = CSharpSyntaxTree.ParseText(code);
var identifierToken = syntaxTree.GetRoot().DescendantTokens()
.First(t => t.IsKind(SyntaxKind.IdentifierToken)
&& t.Parent.Kind() == SyntaxKind.ClassDeclaration);
var newIdentifier = SyntaxFactory.Identifier(className);
return SyntaxFactory.SyntaxTree(syntaxTree.GetRoot()
.ReplaceToken(identifierToken, newIdentifier));
}
```

列表 4-17. 使用 `SimpleGenerator` 创建一个空类

你从一个字符串字面量开始，定义一个代码片段，作为类的骨架。这个骨架可以根据你的需要简单或复杂。在这里，你只是输出了类名并断言它是公共的。当然，你可能不希望将生成的每个类都命名为 `Class1`。要更改这个类的名称，你需要找到负责为类命名的 `IdentifierToken`。列表 4-18 展示了如何找到这个标记。

```csharp
var identifierToken = syntaxTree.GetRoot().DescendantTokens()
.First(t => t.IsKind(SyntaxKind.IdentifierToken)
&& t.Parent.Kind() == SyntaxKind.ClassDeclaration);
```

列表 4-18. 查找类的 `IdentifierToken`

你正在寻找的是一个标记（token），而不是一个节点（node）。这可能会引起一些混淆，因为你通常寻找的是节点。接下来，你需要添加一些过滤器来确保你找到了正确的标记。你需要一个 `IdentifierToken`，并且它必须位于 `ClassDeclaration` 中。

> **注意**
>
> 如果没有这些检查，你很容易找错标记。标识符标记可能相当常见。

接下来，你需要使用所需的名称创建一个新的标识符标记。如列表 4-19 所示。

```csharp
var newIdentifier = SyntaxFactory.Identifier(className);
```

列表 4-19. 创建一个新的标识符标记

最后，你用新标记替换旧标记，如列表 4-20 所示。

```csharp
return SyntaxFactory.SyntaxTree(syntaxTree.GetRoot()
.ReplaceToken(identifierToken, newIdentifier));
```

列表 4-20. 用新标记替换旧标记

> **提示**
>
> 始终记住，所有 Roslyn 对象都是不可变的。你调用的任何会改变对象的方法都会返回该对象的一个新实例。如果你忽略了像 `ReplaceToken` 这样的函数的返回值，你将永远看不到替换的效果。

列表 4-21 展示了如何调用此方法并显示生成的类。

```csharp
var emptyClassTree = SimpleGenerator.CreateEmptyClass("GreetingBusinessRule");
var emptyClass =
emptyClassTree.GetRoot().DescendantNodes().
OfType<ClassDeclarationSyntax>().FirstOrDefault();
if (emptyClass == null)
return;
Console.WriteLine(emptyClass.NormalizeWhitespace().ToString());
```

列表 4-21. 调用 `CreateEmptyClass` 并显示输出

在这里，你搜索第一个 `ClassDeclarationSyntax`，这将是刚刚创建的类。在打印之前，你应该在 `ClassDeclarationSyntax` 上调用 `NormalizeWhiteSpace` 函数，以便输出格式良好，便于阅读。

此时，生成的类将类似于你在列表 4-22 中看到的样子。

```csharp
public class GreetingBusinessRule
{
}
```

代码清单 4-22：当前版本的生成类

目前看来还不太起眼，但这只是开始。现在让我们为这个新类添加几个属性。代码清单 4-23 展示了一段可用于添加属性的代码。

```markdown
```csharp
public static ClassDeclarationSyntax AddProperty(this ClassDeclarationSyntax currentClass,
string name,INamedTypeSymbol type)
{
if (currentClass.DescendantNodes().OfType<PropertyDeclarationSyntax>()
.Any(p => p.Identifier.Text == name))
{
// 类已包含指定属性
return currentClass;
}
var typeSentax = SyntaxFactory.ParseTypeName(type.Name);
var newProperty = SyntaxFactory.PropertyDeclaration(typeSentax, name)
.WithModifiers(
SyntaxFactory.TokenList(
SyntaxFactory.Token(SyntaxKind.PublicKeyword)))
.WithAccessorList(
SyntaxFactory.AccessorList(
SyntaxFactory.List(
new[]
{
SyntaxFactory.AccessorDeclaration(SyntaxKind.GetAccessorDeclaration)
.WithSemicolonToken(SyntaxFactory.Token(SyntaxKind.SemicolonToken)),
SyntaxFactory.AccessorDeclaration(SyntaxKind.SetAccessorDeclaration)
.WithSemicolonToken(SyntaxFactory.Token(SyntaxKind.SemicolonToken))
})));
return currentClass.AddMembers(newProperty);
}
```

*代码清单 4-23：向生成的类添加属性*

首先要注意的是，该方法被定义为 `ClassDeclarationSyntax` 对象的扩展方法。这并非严格必要，但确实能让该方法很好地参与方法链式调用过程。另一个值得关注的细节是方法中的第一个条件语句。在这里，你检查类是否已存在同名属性。如果存在，则直接忽略并返回未修改的原始类。你也可以考虑通过类型匹配来检查，甚至在匹配时抛出异常。还可以考虑添加对 `Count()` 的调用，这样就能统计属性数量，并在类已有过多属性时抛出异常（参见代码清单 4-24）。

```csharp
if (currentClass.DescendantNodes().OfType<PropertyDeclarationSyntax>().Count() > 128)
throw new Exception("Class already has too many properties");
```

*代码清单 4-24：当类添加过多属性时发出警告*

> **注意**

> 代码清单 4-24 中使用的 128 阈值是随意设定的。类中属性的实际上限可达数百万，但良好的设计建议在此之前就进行限制。

这个方法可能稍微复杂一些，因为你需要为第二个参数提供一个 `INamedTypeSymbol`。获取 `INamedTypeSymbol` 最简单的方式是通过 `Compilation` 对象。这看起来有点反直觉，因为你是在生成代码而非编译代码，但 `Compilation` 对象拥有正确指定 `INamedTypeSymbol` 细节所需的上下文。让我们先创建 `Compilation` 对象并赋予所需的上下文，如代码清单 4-25 所示。

```csharp
var reference = MetadataReference.CreateFromFile(typeof (object).Assembly.Location);
var compilation = CSharpCompilation.Create("internal")
.WithReferences(reference);
```

*代码清单 4-25：创建包含上下文的 Compilation 以生成 `INamedTypeSymbols`*

> **注意**

> 代码清单 4-25 中提供的上下文是对定义 `System.Object` 的程序集的引用。

现在你可以创建类型了，如代码清单 4-26 所示。

```csharp
var intType = compilation.GetTypeByMetadataName("System.Int32");
var stringType = compilation.GetTypeByMetadataName("System.String");
var dateTimeType = compilation.GetTypeByMetadataName("System.DateTime");
```

*代码清单 4-26：为属性创建 `INamedTypeSymbols`*

现在向类添加一些属性，如代码清单 4-27 所示。

```csharp
emptyClass = emptyClass.AddProperty("Age", intType)
.AddProperty("FirstName", stringType)
.AddProperty("LastName", stringType)
.AddProperty("DateOfBirth", dateTimeType)
.NormalizeWhitespace();
Console.WriteLine(emptyClass.ToString());
```

*代码清单 4-27：向类添加属性并显示新类*

此时，这个类看起来已经有点模样了，如代码清单 4-28 所示。

```csharp
public class GreetingBusinessRule
{
public Int32 Age
{
get;
set;
}
public String FirstName
{
get;
set;
}
public String LastName
{
get;
set;
}
public DateTime DateOfBirth
{
get;
set;
}
}
```

*代码清单 4-28：包含属性的生成类*

我们仅仅触及了代码生成的皮毛，但已经介绍了一些模式，这些模式在你进行的任何代码生成工作中都会反复出现。我们将在第 5 章更全面地探讨这些策略以及更多方法。

## 本章小结

Roslyn 是一个庞大的主题。它与构建编译器并暴露编译器内部工作原理时通常采用的观点有本质区别。本章涉及了 Roslyn 的许多核心概念和组件。还有很多内容我们没有探讨，仅仅是因为它们与代码生成无关。

本章回顾了 Roslyn 的管道以及 Roslyn 在编译代码时所采取的步骤。你了解了如何拦截这些步骤中的每一步，并与 Roslyn 的内部机制进行交互。在每一步中，本章都从代码生成的角度探讨了其影响。在许多情况下，代码生成充其量只是 Roslyn 设计者真正目标的一个令人愉快的副产品。

在第 5 章中，我们将进一步探讨如何使用 Roslyn 生成代码。你将看到生成代码的新方法以及构建代码生成器的新方式。你还将学习如何生成我们在第 3 章中讨论将表驱动逻辑引入代码时所看到的代码。
```