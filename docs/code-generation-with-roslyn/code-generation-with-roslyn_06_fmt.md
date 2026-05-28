# 4. Roslyn 简介

Roslyn 是微软的新编译器。它不仅代表了编译器的重写，也代表了编译过程的整体重新构想。过去，编译代码是一个黑盒。代码行输入，编译后的程序集输出，或者可能是一堆错误消息。你无法中断此过程来访问任何中间步骤。这一切都随着 Roslyn 而改变。图 4-1 显示了 Roslyn 编译代码的步骤，并标识了在每个阶段用于与结果交互的 API。

![A395717_1_En_4_Fig1_HTML.jpg](img/A395717_1_En_4_Fig1_HTML.jpg)

图 4-1. Roslyn 管道

## Roslyn 管道

使用 Roslyn，你可以在过程中的各个点中断并与之交互，如图 4-1 中的管道所示。

- 解析通过语法 API 公开。这将是生成代码的主要驱动力。
- 符号和元数据通过符号 API 公开，并提供正在编译的代码的元数据（比单独使用反射所能想象的要多得多）。
- 绑定和流分析。API 公开了编译器对代码进行语义分析的结果，有助于理解代码逻辑和依赖关系的内部工作原理。
- 发出 API 公开错误消息（如果有），以及为程序集创建的 IL。

这开启了许多可能性，例如定义特定领域的错误消息、自动化常见重构、标记已识别的反模式以及生成代码。代码生成是我们最感兴趣的。正如你将看到的，Roslyn 让你对生成的代码有极大的控制权，同时使其比过去任何可用的代码生成策略都简单得多。

### 代码生成如何融入其中

过去的代码生成策略通常基于通过模板（如 `T4`）运行元数据，或通过库（如 `CodeDom`）中的对象来结构化代码。我们甚至不会考虑直接使用 `StringBuilder` 生成代码的痛苦前景，但就在不久之前，这很可能还是你唯一的选择。

许多框架，例如 Entity Framework 和 ASP.NET 的 MVC 框架，都使用 `T4` 来处理其代码生成需求。这带来了一个额外的好处：你可以简单地更改模板来影响生成的代码。如果生成的代码非常一致且遵循清晰的模式，`T4` 会工作得很好，但基于模板的方法并不擅长处理复杂的条件逻辑以及那些永远无法被描述为一致的业务逻辑的细微之处。

`CodeDom` 可以处理复杂的业务逻辑，但使用和维护起来可能很繁琐。它也显露出了其年代感。它不支持高级语言特性，例如 lambda、匿名类型、自动属性、类型初始化器等。甚至在这些语言特性被添加之前，就已经缺少了核心语言特性，例如 `case` 语句和大多数循环结构。你通常可以绕过许多这些限制，但这可能会变得很别扭。

对 `CodeDom` 的另一个常见批评是无法逆转这个过程。给定一个 `CodeDom` 树，你可以轻松地用任何语言生成代码，但没有机制可以从给定的代码库生成这样一个 `CodeDom` 树。

> **注意**
> `CodeDom` 最强大的卖点之一是其语言无关性。一旦你用 `CodeDom` 构建了一个代码生成器，你就可以用任何 DotNet 语言生成代码，但很少有人真正需要针对多种语言，而这个特性正是 `CodeDom` 许多限制的根源。

如果我们能从示例代码开始，并获取生成起始代码所需的 `CodeDom` 代码，那么构建代码生成器就会容易得多。然后我们可以轻松地在此基础上进行调整，以获得我们所需的内容。不幸的是，这从来都是不可能的。因此，每个代码生成器几乎都必须从头开始构建。使用 `CodeDom`，这常常感觉就像你在盖房子，却不得不自己锻造钉子。它可能会变得别扭且冗长。

`Roslyn` 解决了这些问题。我们获得了比 `CodeDom` 所提供的对生成代码更强大的控制。用于表达代码的库与 `Roslyn` 在解析代码时使用的对象是相同的。这自动意味着我们完全支持每一种语言特性。因为编译器使用这些对象，并且我们可以拦截编译器，所以我们现在可以从示例代码开始，看看 `Roslyn` 如何处理它。我们可以从这个点开始，并在此基础上修改代码。

## Roslyn 入门

让我们从创建一个新解决方案开始。我们将向此解决方案添加一个控制台应用程序项目。将此项目命名为 `Chapter4`。我们将在这个新项目中构建本章的代码。

在 Visual Studio 的程序包管理器控制台中运行以下命令：

```
install-package Microsoft.CodeAnalysis     Install Language APIs and Services
```

在 nuget 发挥其魔力之后，我们将拥有与 `Roslyn` 交互所需的所有引用，如图 4-2 所示。

![A395717_1_En_4_Fig2_HTML.jpg](img/A395717_1_En_4_Fig2_HTML.jpg)

图 4-2. 添加了所有引用的 `Chapter4` 项目

### 语法 API

编译管线的第一步是将源代码字符串解析为目标语言中的标记。这些可以是关键字、标识符、运算符等。例如，编译器可能会收到如下输入字符串：

```
a=b+c;
```

编译器会将其解析为标识符 `a`、一个 `EqualsToken`、标识符 `b`、一个 `PlusToken`、标识符 `c` 和一个 `SemicolonToken`。

> **注意**
> 解析器实际上会深入到比这更多的细节。该 API 是“全保真”的。输入中的每个字符都将在生成的 `SyntaxTree` 中表示，包括空格、注释等。因为原始输入字符串中的每个字符都在生成的语法树中表示，所以这个过程是可逆的。你可以轻松地解析一段代码字符串以获得一个 `SyntaxTree`，然后在 `SyntaxTree` 上调用 `ToString()` 方法以返回到原始字符串。你可以任意多次执行此操作，而不会丢失任何数据，也不会最终对代码产生任何更改。

一旦输入字符串被解析，你就可以在返回的 `SyntaxTree` 上调用 `ToString` 方法，并获得原始代码。这种可逆性对于代码生成非常有价值。

此时，你没有任何语义含义，也没有上下文来理解这些标记将如何交互和使用，但你可以将自己的标记和节点添加到组合中，或者交换标记或节点以创建你想要的代码。让我们看一些示例代码，以启动编译器并在解析阶段结束时与其交互。

`Roslyn` 包含一个抽象类，可以轻松地“访问” `SyntaxTree` 中的所有节点。你可以从 `CSharpSyntaxWalker` 类派生，创建自己的遍历器，以轻松查看 `Roslyn` 对你告诉它要解析的代码了解多少。让我们从一个如清单 4-1 所示的 `Walker` 类开始。

```
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using System;
namespace Chapter4
{
public class Walker : CSharpSyntaxWalker
{
public Walker() : base(SyntaxWalkerDepth.StructuredTrivia)
{
}
static int Tabs = 0;
public override void Visit(SyntaxNode node)
{
Tabs++;
var indents = new String(' ', Tabs * 3);
Console.WriteLine(indents + node.Kind());
base.Visit(node);
Tabs--;
}
public override void VisitToken(SyntaxToken token)
{
var indents = new String(' ', Tabs * 3);
Console.WriteLine(string.Format("{0}{1}:\t{2}", indents , token.Kind() , token));
base.VisitToken(token);
}
}
```

清单 4-1. 用于遍历 `SyntaxTree` 节点的 `Walker` 类

基类定义了许多可以重写的“visit”方法，以处理访问特定的语言结构。如果你对 LINQ 查询中的 `Let` 子句特别感兴趣，可以重写 `VisitLetClause` 方法，如清单 4-2 所示。

```
public override void VisitLetClause(LetClauseSyntax node)
{
Console.WriteLine("Found a let clause " + node.Identifier.Text);
base.VisitLetClause(node);
}
```

清单 4-2. 重写 `VisitLetClause` 方法

> **注意**
> 你必须重写基构造函数，并指定在遍历代码时要深入的程度。在这里，你指示要访问所有内容。默认是只访问顶级声明，这不一定能给你提供那么多信息。除了调用基构造函数并指定深入程度之外，你实际上在构造函数中什么也没做。

每种语言结构都有其自己的“visit”方法，这些方法可能被重写。你可以解析一些代码，并通过一个简单的控制台应用程序启动 `walker`，如清单 4-3 所示。

# 语法分析与符号 API

## 代码示例与运行结果

```csharp
// 要解析和遍历的示例代码
using System;
using Microsoft.CodeAnalysis.CSharp;
namespace Chapter4
{
    class Program
    {
        static void Main(string[] args)
        {
            var tree = CSharpSyntaxTree.ParseText("a=b+c;");
            var walker = new Walker();
            walker.Visit(tree.GetRoot());
            Console.WriteLine("We can get back to the original code by call ToFullString ");
            Console.WriteLine(tree.GetRoot().ToFullString());
            Console.ReadLine();
        }
    }
}
```
代码清单 4-3. 在此简单代码片段上调用 `Walker`

运行此代码时，你将获得如代码清单 4-4 所示的输出。

```
CompilationUnit
  EndOfFileToken:
    SkippedTokensTrivia
  IdentifierToken:  a
    SkippedTokensTrivia
  EqualsToken:      =
    SkippedTokensTrivia
  IdentifierToken:  b
    SkippedTokensTrivia
  PlusToken:        +
    SkippedTokensTrivia
  IdentifierToken:  c
    SkippedTokensTrivia
  SemicolonToken:   ;
We can get back to the original code by call ToFullString
a=b+c;
```
代码清单 4-4. 遍历简单解析后的代码

## 扩展示例：解析 GreetingRules

现在，稍微扩展此示例，以解析一些更实际的代码。解析你在第 3 章的代码清单 3-2 中看到的 `GreetingRules`。为方便参考，此代码也显示在代码清单 4-5 中。

```csharp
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
代码清单 4-5. 第 3 章中显示的 `GreetingRule` 类的实现

你可以解析此类，并通过一个简单的控制台应用程序再次启动 `Walker`，如代码清单 4-6 所示。

```csharp
static void Main(string[] args)
{
    var code = "";
    using (var sr = new StreamReader("../../Code3_2.cs"))
    {
        code = sr.ReadToEnd();
    }
    var tree = CSharpSyntaxTree.ParseText(code);
    var walker = new Walker();
    walker.Visit(tree.GetRoot());
    Console.ReadLine();
}
```
代码清单 4-6. 解析第 3 章代码清单 3-2 中的问候规则

**注意**
`StreamReader` 只是读取代码清单 4-5 中显示的代码。如果你将该代码存储在其他地方，或者想要解析其他代码，只需更改 `StreamReader` 的读取位置即可。

当你在此示例规则上运行 `Walker` 时，会得到大量输出。即使是一个很小的简单示例代码，解析成标记后，也依赖于编译器跟踪大量细节（参见代码清单 4-7）。

```
ClassDeclaration
  PublicKeyword: public
  ClassKeyword:  class
  IdentifierToken:       GreetingRules
  OpenBraceToken:        {
  MethodDeclaration
    PublicKeyword:      public
    PredefinedType
      StringKeyword:   string
    IdentifierToken:    Rule1
    ParameterList
      OpenParenToken:  (
      Parameter
        IdentifierName
          IdentifierToken:   IGreetingProfile
        IdentifierToken:      data
      CloseParenToken: )
    Block
      OpenBraceToken:  {
      IfStatement
        IfKeyword:    if
        OpenParenToken:       (
        GreaterThanExpression
          SimpleMemberAccessExpression
            IdentifierName
              IdentifierToken:     data
            DotToken:       .
            IdentifierName
              IdentifierToken:     Hour
          GreaterThanToken:  >
          NumericLiteralExpression
            NumericLiteralToken:    11
        CloseParenToken:      )
      ReturnStatement
        ReturnKeyword:     return
        NullLiteralExpression
          NullKeyword:    null
        SemicolonToken:    ;
```
代码清单 4-7. 解析代码清单 3-2 时 `Walker` 输出的示例

**注意**
我们将在后续内容中重新讨论解析。能够解析示例代码并将其转换为 Roslyn 对象，是 Roslyn 相对于其他代码生成策略具有显著优势的特性之一。

## 符号 API

虽然语法 API 是上下文无关的，但符号 API 需要一些上下文来理解已解析的各种标记并赋予其含义。你将提供的上下文将包括一个 `SyntaxTrees` 集合、一个程序集引用集合，以及可能的编译器选项。

**注意**
语法 API 的输出成为符号 API 的输入。这对于管道中的每一步都是如此。

我们可以使用工作区 API 轻松创建所需的上下文。创建一个 `MSBuildWorkspace`，并传入解决方案文件的路径。工作区将使用解决方案文件中的信息来创建访问编译所需的上下文。代码清单 4-8 展示了如何设置此上下文并访问 `Compilation` 对象。

# 代码清单 4-8.
使用 `MSBuildWorkspace` 设置编译第 3 章的上下文

```csharp
using System;
using System.Linq;
using Microsoft.CodeAnalysis.MSBuild;
namespace Chapter4
{
    class Program
    {
        static void Main()
        {
            var work = MSBuildWorkspace.Create();
            var solution = work.OpenSolutionAsync(@"..\..\..\RoslynPlayGround.sln").Result;
            var project = solution.Projects.FirstOrDefault(p => p.Name == "Chapter3");
            if (project == null)
                throw new Exception("Could not find the Chapter 3 project");
            var compilation = project.GetCompilationAsync().Result;
            // Do something with the compilation
        }
    }
}
```

从代码生成的角度来看，你最感兴趣的是使用符号 API 来访问可以驱动进一步代码生成的元数据。符号表将允许你访问正在编译的源代码中的类似反射的数据。首先创建一个名为 `Symbols` 的新类，如代码清单 4-9 所示。

# 代码清单 4-9.
`ReviewSymbolTable` 探索符号表中公开的一些数据

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;
using System;
using System.Collections.Generic;
using System.Linq;
namespace Chapter4
{
    public static class Symbols
    {
        public static void ReviewSymbolTable(Compilation compilation)
        {
            foreach (var member in compilation.Assembly.GlobalNamespace.GetMembers()
                .Where(member => member.CanBeReferencedByName))
            {
                Console.WriteLine(member.Name);
                foreach (var item in member.GetTypeMembers()
                    .Where(item => item.CanBeReferencedByName))
                {
                    Console.WriteLine("\t{0}:{1}", item.TypeKind, item.Name);
                    foreach (var innerItem in item.GetMembers()
                        .Where(innerItem => innerItem.CanBeReferencedByName))
                    {
                        Console.WriteLine("\t\t{0}:{1}", innerItem.Kind, innerItem.Name);
                    }
                }
            }
        }
    }
}
```

现在，你可以更新代码清单 4-8 以调用 `ReviewSymbolTable` 方法，如代码清单 4-10 所示。

# 代码清单 4-10.
调用 `ReviewSymbolTable` 方法

```csharp
using System;
using System.Linq;
using Microsoft.CodeAnalysis.MSBuild;
namespace Chapter4
{
    class Program
    {
        static void Main()
        {
            var work = MSBuildWorkspace.Create();
            var solution = work.OpenSolutionAsync(@"..\..\..\RoslynPlayGround.sln").Result;
            var project = solution.Projects.FirstOrDefault(p => p.Name == "Chapter3");
            if (project == null)
                throw new Exception("Could not find the Chapter 3 project");
            var compilation = project.GetCompilationAsync().Result;
            Symbols.ReviewSymbolTable(compilation);
            Console.ReadLine();
        }
    }
}
```

当你运行代码清单 4-10 中的代码时，你将获得如代码清单 4-11 所示的输出。