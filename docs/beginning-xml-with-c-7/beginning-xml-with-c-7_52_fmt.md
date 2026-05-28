# 使用 XML 注释记录代码

记录源代码是任何专业开发中的常见需求。大家都知道良好文档化代码的重要性。然而，记录源代码只是故事的一部分。通常，你还需要生成随应用程序一起发布并由最终用户使用的专业帮助文件。

创建文档和帮助文件有多种方法。其中大多数是手动的，需要有人（开发人员或技术文档撰写者）以 HTML 或 PDF 格式输入帮助文本。然后使用工具（如 Microsoft HTML Help Workshop）将源文件编译成`.CHM`文件。这意味着存在重复工作。首先，开发人员需要在源代码中编写注释。然后，相同的信息在帮助文件中被重复。

幸运的是，.NET Framework 和 Visual Studio 支持一个名为 XML 注释的功能。通过使用此功能，你可以使用特定的 XML 词汇表向源代码添加注释。之后，你可以将这些 XML 注释提取到一个单独的 XML 文件中，并将其转换为 HTML 或其他格式。这样，代码的文档化就实现了自动化，并避免了重复。

在 C# 中，XML 注释由三个正斜杠（`///`）表示。你可以在 XML 注释中使用多个 XML 标签。在接下来的章节中，你将学习其中的许多标签。

## 创建一个类库

首先，你需要创建一个名为`XmlComments.dll`的类库。这个类库代表一个简单的数学计算器，包含一个名为`Calculator`的类。`Calculator`类允许你进行数字的加、减、乘、除运算。尽管这个例子听起来可能过于简单（确实如此），但你的目标是学习 XML 注释语法。

在 Visual Studio 中创建一个新的类库项目。将项目命名为`XmlComments`，将类命名为`Calculator`。将清单 12-31 中的代码输入到`Calculator`类中。

```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return (a + b);
    }
    public int Subtract(int a, int b)
    {
        return (a - b);
    }
    public int Divide(int a, int b)
    {
        return (a / b);
    }
    public int Multiply(int a, int b)
    {
        return (a * b);
    }
}
```

**清单 12-31.** `Calculator`类

该类包含四个方法：`Add()`、`Subtract()`、`Divide()`和`Multiply()`。每个方法接受两个参数并对它们执行相应的操作。计算结果返回给调用者。现在类已经准备好了，让我们为其添加 XML 文档注释。

## 记录摘要和备注