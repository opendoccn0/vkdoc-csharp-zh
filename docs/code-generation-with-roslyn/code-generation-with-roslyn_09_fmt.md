# 6. 部署生成的代码

到目前为止，我们只是将生成的代码输出到屏幕上，但这并非唯一选择。请记住，Roslyn 就是编译器。当你拥有一个生成的 `SyntaxTree` 时，你已经处于编译过程的中途了。

为了简化从 `SyntaxTree` 到编译程序集的过程，我们将从一个预加载了所需引用和一个空项目的简单解决方案开始。此项目中仅包含你生成的代码。

注意：用作参数的接口等支持代码应定义在单独的程序集中，由生成的代码和使用生成代码的代码共同访问。

## 设置示例解决方案

首先创建一个新的解决方案。在此解决方案中，你需要两个项目，一个称为 `EmptyProject`，另一个称为 `CommonProject`。`EmptyProject` 将如其名，是一个空项目。此项目应仅包含生成的代码。`CommonProject` 将包含生成代码所使用的各种接口。之所以称为公共项目，是因为它将被空项目中的生成代码以及任何调用生成代码中方法的项目所引用。因此，`EmptyProject` 需要引用 `CommonProject`，如图 6-1 所示。

![A395717_1_En_6_Fig1_HTML.jpg](img/A395717_1_En_6_Fig1_HTML.jpg)

图 6-1. 用于编译生成代码的项目设置

提示：我们建议将这两个项目放在一个单独的解决方案中，因为你要运行的代码会操作 `EmptyProject`，如果它不在单独的解决方案中，调试会变得复杂。

## 基本流程

构建过程很简单：

1.  将示例解决方案加载到工作区中。

2.  在该解决方案中找到空项目。

3.  将生成的代码对应的 `SyntaxTree` 添加到项目中。

4.  设置编译选项。

5.  获取编译结果。

6.  检查诊断消息。

7.  发出编译后的程序集。

听起来很简单，但有一些细节需要处理。一旦你处理完这些细节，此过程便可用来编译任何生成的代码。

你可以用清单 6-1 所示的方式来表达编译生成代码的流程。

```csharp
public static void CompileUnderwritingRules()
{
    var work = MSBuildWorkspace.Create();
    var project = LoadEmptyProject(work);
    var generator = new UnderwritingRuleGenerator();
    var tree = generator.GenerateRules();
    var doc = SafeAddDocument(project, tree, "UnderwritingRules");
    if (!work.TryApplyChanges(doc.Project.Solution))
        Console.WriteLine("Failed to add the generated code to the project");
    project = doc.Project;
    project = AddCompilationOptions(project);
    var compiler = project.GetCompilationAsync().Result;
    if (ReviewDiagnosticMessages(compiler))
        compiler.Emit("UnderwritingRules.dll");
}
```

清单 6-1. 编译生成代码的基本流程

### 加载 EmptyProject

我们逐一查看这些独立的部分，首先从加载空项目开始，如清单 6-2 所示。

```csharp
private static Project LoadEmptyProject(MSBuildWorkspace work)
{
    var solution = work.OpenSolutionAsync(PATH_TO_SOLUTION).Result;
    var project = solution.Projects.FirstOrDefault(p => p.Name == "EmptyProject");
    if (project == null)
        throw new Exception("Could not find the empty project");
    return project;
}
```

清单 6-2. 加载空项目

此方法在大多数代码生成方法中都是标准的。唯一可能改变的是你要添加代码的项目名称（并非所有人都想将其命名为 `EmptyProject`）以及此项目所在解决方案的路径。你甚至可能希望从配置文件中读取此值。

注意：包含 `GenerateRules` 方法的 `UnderwritingRuleGenerator` 与第 5 章中开发的对象相同。稍后你将对其进行一些修改。

### 安全地添加新文档

`SafeAddDocument` 有一些你需要了解的细微差别。我们称其为 `SafeAddDocument`，是因为它可以安全地处理要添加的文档已存在于项目中的情况。如果没有这个安全网，同一个文档会被多次添加到项目中，这会在你尝试编译项目时导致错误。清单 6-3 展示了 `SafeAddDocument` 的完整实现。

警告：多次添加文档时不会立即报错；错误会在你尝试编译时出现，并且可能令人困惑。此外，在解决方案资源管理器中，同一个文件会多次列出，看起来很奇怪。你会收到一条错误消息，指出该文件被 `Sources` 参数指定了多次。

```csharp
private static Document SafeAddDocument(Project project, SyntaxTree tree, string documentName)
{
    var targetDocument = project.Documents.FirstOrDefault(d => d.Name.StartsWith(documentName));
    if (targetDocument != null)
    {
        project = project.RemoveDocument(targetDocument.Id);
    }
    var doc = project.AddDocument(documentName, tree.GetRoot().NormalizeWhitespace());
    return doc;
}
```

清单 6-3. 安全地向项目添加新文档

你可以先搜索与你要查找的名称匹配的文档。如果找到，则显式地将其移除。然后，你就可以安全地添加文档了。一旦文档被添加到项目中，你必须使用工作区将更改应用到项目。请记住，Roslyn 对象是不可变的。

### 指定编译选项

使用 Roslyn，你可以指定所需的每个编译器选项。清单 6-4 展示了如何添加选项来指定针对任何 CPU 运行的 DLL 的发布版本。

```csharp
private static Project AddCompilationOptions(Project project)
{
    var options = new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary)
        .WithOptimizationLevel(OptimizationLevel.Release)
        .WithPlatform(Platform.AnyCpu)
        .WithModuleName("GeneratedCode");
    project = project.WithCompilationOptions(options);
    return project;
}
```

清单 6-4. 添加编译选项

这将涵盖你在生成业务逻辑时可能遇到的大多数场景，但 Roslyn 库完整地支持所有可能的场景。`CSharpCompilationOptions` 提供了支持以下此类晦涩场景的方法：

-   允许不安全代码

-   并发构建

-   程序集签名选项

-   禁用溢出检查

一旦指定了编译器选项，你就可以获取编译结果了。这可能是一个长时间运行的方法，因此被设置为异步运行，但在等待该方法完成时，你实际上没有其他事情可做。你可以通过立即访问结果任务的 `Result` 属性来使其同步运行：

```csharp
var compiler = project.GetCompilationAsync().Result;
```

注意：你可以通过立即访问返回任务的 `Result` 属性，将异步过程转换为同步过程。此属性的 `get` 访问器确保任务在返回之前已完成。

### 审查诊断消息

其结果是一个编译对象，你可以用它来审查任何诊断消息，并在没有错误时输出生成的程序集。清单 6-5 展示了审查错误消息的通用流程。

# 生成程序集

```csharp
private static bool ReviewDiagnosticMessages(Compilation compiler)
{
    var results = compiler.GetDiagnostics();
    var returnValue = true;
    foreach (var item in results.Where(i => i.Severity == DiagnosticSeverity.Error))
    {
        returnValue = false;
        Console.WriteLine(item.GetMessage() + item.Location);
    }
    return returnValue;
}
```
清单 6-5. 审查来自编译器的诊断消息

如果没有错误，你可以成功发出程序集。如果有错误，它会显示诊断消息以及导致问题的代码的详细信息。

**提示**

根据你的标准，你可能希望更严格一些，要求所有警告也一并解决。如果是这样，只需更改 `Where` 子句中为 `foreach` 提供数据的条件即可。

使用第 5 章的代码生成器，你会得到一些错误消息。这并不奇怪。代码很少能一次编译通过（见清单 6-6）。

```
The type or namespace name 'ILoanCodes' could not be found (are you missing a using directive or an assembly reference?)
SourceFile(UnderwritingRules[161..171))
The type or namespace name 'ILoanCodes' could not be found (are you missing a using directive or an assembly reference?)
SourceFile(UnderwritingRules[783..793))
The type or namespace name 'ILoanCodes' could not be found (are you missing a using directive or an assembly reference?)
SourceFile(UnderwritingRules[1337..1347))
'int[]' does not contain a definition for 'Contains' and no extension method 'Contains' accepting a first argument of type 'int[]' could be found (are you missing a using directive or an assembly reference?)
SourceFile(UnderwritingRules[268..276))
'int[]' does not contain a definition for 'Contains' and no extension method 'Contains' accepting a first argument of type 'int[]' could be found (are you missing a using directive or an assembly reference?)
SourceFile(UnderwritingRules376..384))
```
清单 6-6. 原始编译器错误消息

**注意**

你也可以通过将生成的代码手动添加到现有项目并显式编译来查看这些相同的消息。无论你是直接使用 Visual Studio 还是 Roslyn，提供错误消息的编译器都是相同的。

为简洁起见，完整的错误消息已被截断。常见的情况是看到相同的错误消息重复出现几十次甚至几百次。不要被此吓倒。在这个例子中，实际上只有两个问题。你需要在类声明的开头添加几个 `using` 语句。

你可以通过修改 `UnderwritingRuleGenerator` 中的 `GenerateRules` 方法，使其反映清单 6-7 中所示的更改来解决这些编译器错误。

```csharp
public SyntaxTree GenerateRules()
{
    var code = @"using CommonProject;
using System.Linq;
public class UnderwritingRules{}";
    var method = @"public bool Rule(ILoanCodes data)
{
    var target = new []{0};
}";
    var syntaxTree = CSharpSyntaxTree.ParseText(code).GetRoot();
    var classDeclaration =
        syntaxTree.DescendantNodes().OfType<ClassDeclarationSyntax>()
        .FirstOrDefault();
    var originalClass = classDeclaration;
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
        underwritingRule =
            underwritingRule.WithBody(ProcessLoanCodes(rule,
                underwritingRule.Body));
        var currentBlock = underwritingRule.Body;
        currentBlock = currentBlock.AddStatements(new StatementSyntax[]
            { ReturnTrue() });
        underwritingRule = underwritingRule.WithBody(currentBlock);
        classDeclaration =
            classDeclaration.AddMembers(underwritingRule);
    }
    var newNode = syntaxTree.ReplaceNode(originalClass,
        classDeclaration);
    return newNode.SyntaxTree;
}
```
清单 6-7. 修订后的 `GenerateRules`

## 发出程序集

完成这些代码更改后，你可以运行编译器，这次将不会看到任何错误消息。由于没有报告错误，你可以从编译器发出程序集（见清单 6-8）。

```csharp
if (ReviewDiagnosticMessages(compiler))
    compiler.Emit("UnderwritingRules.dll");
```
清单 6-8. 发出程序集

将程序集发出到文件并非唯一选择，但这将是我们最常采用的方式。你也可以将其发出到流中，如清单 6-9 所示。

```csharp
private static Assembly EmitMemoryStream(Compilation compiler)
{
    using (var ms = new MemoryStream())
    {
        compiler.Emit(ms);
        ms.Seek(0, SeekOrigin.Begin);
        return Assembly.Load(ms.ToArray());
    }
}
```
清单 6-9. 发出到内存流

如果你计划生成程序集后立即运行，而不将其保存到磁盘，这会很有帮助。在某些情况下，当生成的代码极不稳定，或者跟踪何时重新生成程序集的开销很繁琐时，这种方法可能比较合适。

**提示**

在大多数情况下，你会按照设定的计划重新生成业务逻辑，并作为该计划的一部分重新部署新的程序集。这样，你就不会在计划之外承担重新生成代码的开销。

# 总结

在本章中，你了解了一种将生成的代码生成程序集的通用方法。无论你处理的是哪种类型的业务逻辑，这个过程都是相同的。基本流程是一样的，在个别场景中，你只需进行最小的更改以适应你的特定配置。

部署只是将生成的程序集复制到所需位置那么简单。无论业务逻辑是什么以及如何使用它，创建程序集的过程都是相同的，但如何使用程序集则很可能取决于所创建的业务逻辑。在第 7 章中，我们将把注意力转向如何使用程序集来调用我们生成的业务逻辑。