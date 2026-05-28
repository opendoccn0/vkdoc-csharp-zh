# 排版后的内容

我进行过测试，发现固定维度数组的执行速度比等效的面向对象应用程序快两到三倍。然而，性能并非总是首要考虑因素。此外，固定维度数组并不总能带来预期的性能提升，因为代码的其他部分可能慢得多。因此，总的来说，你不应该使用固定维度数组。

`Cells` 数据成员是一个委托或 lambda 表达式，我们使用类似以下代码来定义它：

```csharp
static class CellFactories
{
    public static Func<object> DoAdd(Func<object> cell1, Func<object> cell2)
    {
        return () => (double)cell1() + (double)cell2();
    }

    public static Func<object> DoMultiply(Func<object> cell1, Func<object> cell2)
    {
        return () => (double)cell1() * (double)cell2();
    }

    public static Func<object> Static(object value)
    {
        return () => value;
    }
}
```

正如你在第 9 章中所见，`DoAdd()` 包含一个 lambda 表达式，该表达式利用另外两个 lambda 表达式来获取用于生成加法结果的值。这种设置形成了一个执行链。

第 9 章的示例电子表格实现如下所示：

```csharp
Spreadsheet spreadsheet = new Spreadsheet();
spreadsheet.Cells[1, 0] = CellFactories.Static(10.0);
spreadsheet.Cells[0, 1] = CellFactories.Static(10.0);
spreadsheet.Cells[1, 2] =
    CellFactories.DoAdd(spreadsheet.Cells[1, 0], spreadsheet.Cells[0, 1]);
spreadsheet.Cells[2, 2] = CellFactories.DoMultiply(spreadsheet.Cells[1, 2], CellFactories.Static(2.0));
spreadsheet.Execute();
```

第 9 章的代码展示了一个电子表格的基本示例，以及如何有效使用 lambda 表达式。本章的重点是如何创建一个高效、主要采用面向对象且易于维护的电子表格实现。

## 第 11 章：探索 .NET 泛型

### 架构设计服务端电子表格

要设计一个服务端电子表格，必须满足以下要求：

- **性能**：在可能的情况下，设计不应牺牲性能。

- **易用性**：从 C# 的角度来看，服务端电子表格必须易于编程。如果服务端电子表格过于复杂或难以理解，则无法正确使用，可能导致错误。

- **可维护性**：服务端电子表格的实现应具有一定的可维护性。否则，错误可能会潜入代码中，影响电子表格的有效使用。

未列出的要求是可扩展性。电子表格本身不具备可扩展性，因为它实现了一种特定的范式，即一个包含数字和计算的二维文档。

如果你想知道电子表格代码的来源，它是我在自己的安全交易系统中使用的实际代码的一个子集。

> **注意**：让电子表格执行超出其原始设计范围的功能可能是一个有趣的目标，但并非值得追求。有时，最好的做法是解决一个问题，而将范式思考留待其他时候。我见过一些开发者思考范式，却没有完成代码，然后代码被他们未曾考虑过的范式所淘汰。

为此示例定义了三个项目：

- `Devspace.Trader.Common`：一个类库，是我交易库的精简版本。我决定包含这样一个库，让你感受一下生产级类库的外观和感觉。

- `ServerSideSpreadsheet`：一个类库，代表服务端电子表格的实现。

- `TestServerSideSpreadsheet`：一个控制台应用程序，用于测试 `ServerSideSpreadsheet` 程序集。

### 设计架构

电子表格代码的原始实现提供了一个很好的起点。使用 lambda 表达式计算单元格的状态，可以轻松创建数字工作表。

不幸的是，`SpreadSheet` 类仅限于单个工作表。大多数电子表格应用程序（如 Microsoft Excel）都提供创建多个工作表的功能。