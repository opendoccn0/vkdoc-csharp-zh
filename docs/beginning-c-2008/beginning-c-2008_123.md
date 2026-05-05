# 执行 LINQ 表达式

要执行 LINQ 表达式，你需要一个数据源。数据源可以是对象列表、XML 文档，甚至是关系数据库表。在示例中，数据源是一个对象列表，并使用 `from` 语句进行定义。

```
from ticket in _tickets
```

当你看到 `from` 语句时，你可能会很自然地认为它只是一个没有类型的 `foreach` 语句。确实，这正是它的作用。`from` 语句本质上表示需要遍历数据源，并将每个元素（一个 `Ticket`）赋值给变量 `ticket`。但请注意，这里不存在任何类型信息，这正是 LINQ 的优势之一——你可以轻松地对数据进行切片和切块，以满足你的需求。

当你检索每个项目时，需要验证该项目是否符合你的需求。如果你查看不可重用的代码，会发现该代码使用 `if` 语句来检查这一需求。在 LINQ 中，你使用 `where` 语句，它与 SQL 中的 `where` 语句完全相同。通过 `where` 语句，你可以测试项目是否符合你的条件。在我们的例子中，我们检查 `Ticket` 实例中的每个数字，看它是否与我们当前正在查找的数字匹配。

如果 `where` 返回 `true`，则表示匹配成功，我们将执行某些操作。在不可重用的代码中，这意味着递增 `runningTotal` 整数。在 LINQ 中，目标是过滤数据集（在我们的例子中是 `_tickets`）。因此，使用 `select` 语句来创建一个新的抽奖号码数据集。该数据集包含所有包含我们正在查找的数字（`numberToSearch`）的抽奖结果，如果对这些抽奖结果进行计数，我们就可以得到该数字的出现频率，然后将其返回。

以下是不可重用的 C# 版本代码：

```csharp
List<int[]> FrequencyOfANumberNotReusable(int numberToSearch) {
    List<int[]> retval = new List<int[]>();
    foreach (Ticket ticket in _tickets) {
        if (ticket.Numbers[0] == numberToSearch ||
            ticket.Numbers[1] == numberToSearch ||
            ticket.Numbers[2] == numberToSearch ||
            ticket.Numbers[3] == numberToSearch ||
            ticket.Numbers[4] == numberToSearch ||
            ticket.Numbers[5] == numberToSearch) {
            retval.Add(ticket.Numbers);
        }
    }
    return retval;
}
```

正如我之前所说，任何能用 LINQ 完成的事情，都可以用 C# 的手写代码实现。然而，手写代码既不可重用，也不简洁，而 LINQ 代码则兼具这两点。由于已经进行了过滤，你完全可以将该数据集用于进一步的过滤目的，例如统计一次抽奖中两个数字的出现频率。如果我们使用原始的遍历并递增 `runningTotal` 变量的频率代码，就需要使用复制粘贴技术来计算新的频率。

让我们看看可以用来查找两个数字同时出现频率的 LINQ 代码。

```csharp
int FrequencyOfTwoNumbers(int number1ToSearch, int number2ToSearch) {
    var query = from ticket2 in
                    (from ticket in _tickets
                     where ticket.Numbers[0] == number1ToSearch
                        || ticket.Numbers[1] == number1ToSearch
                        || ticket.Numbers[2] == number1ToSearch
                        || ticket.Numbers[3] == number1ToSearch
                        || ticket.Numbers[4] == number1ToSearch
                        || ticket.Numbers[5] == number1ToSearch
                     select ticket)
                where ticket2.Numbers[0] == number2ToSearch
                   || ticket2.Numbers[1] == number2ToSearch
                   || ticket2.Numbers[2] == number2ToSearch
                   || ticket2.Numbers[3] == number2ToSearch
                   || ticket2.Numbers[4] == number2ToSearch
                   || ticket2.Numbers[5] == number2ToSearch
                select ticket2.Numbers;
    return query.Count();
}
```

这个 LINQ 语句是两个 LINQ 查询的串联，其中一个 LINQ 查询已加粗显示。当我们执行该查询时，内嵌的查询也会被执行并生成一个结果集。该结果集是外部（即第二个）查询操作的数据源，然后生成另一个结果集。

你不需要像前面代码那样内嵌 LINQ 查询。你可以编写函数，并将一个 LINQ 查询的结果作为另一个 LINQ 查询的数据源。LINQ 的强大之处在于，理论上你可以在其他查询中任意内嵌多个查询，因为你正在创建一个过滤机制，其中一个结果集是另一个查询的数据源。

> **注意：** LINQ 的优势在于它能够对数据进行切片和切块，以找到你想要的信息。LINQ 比类似的手写 C# 代码需要更多的资源。但你从 LINQ 中获得的好处是可重用且易于维护的代码。

在前面的章节中，我们使用 LINQ 以促进可重用性的方式解决了频率问题。例如，如果你想了解更多关于彩票抽奖的统计数据，你可以专注于统计数据本身，而不是支持统计的基础设施。你只需要编写更多的 LINQ 语句来对现有的彩票抽奖列表进行切片和切块。这只需要在 `IExtendedProcessor.Finalize()` 方法中添加方法调用即可。不过，让我们先认为这个问题已经解决，然后思考一下 LINQ 还能做些什么。

## 学习更多 LINQ 技巧

LINQ 并不是过滤数据的唯一方法。与 LINQ 相关的还有许多可以应用于列表的扩展方法。例如，要过滤特定数字的频率，也可以使用以下代码：

```csharp
int FrequencyOfANumberList(int numberToSearch) {
    var query = _tickets.Where(
        (ticket, index) =>
            ticket.Numbers[0] == numberToSearch
            || ticket.Numbers[1] == numberToSearch
            || ticket.Numbers[2] == numberToSearch
            || ticket.Numbers[3] == numberToSearch
            || ticket.Numbers[4] == numberToSearch
            || ticket.Numbers[5] == numberToSearch);
    return query.Count();
}
```

LINQ 包含 `from`、`where` 和 `select`，但到目前为止我们还没有使用它们。在这里，`from` 部分就是 `_tickets` 变量本身。`where` 部分是 `Where()` 方法，而 `select` 部分是对当前选定节点的默认选择。

为了使用 `Where()` 指定操作，我们使用一个 lambda 表达式，它有两个参数：对象和对象的索引。该 lambda 表达式期望我们返回一个布尔值，以指示是否应将票证项添加到返回的列表中。

当你使用与该类型关联的列表方法时，你使用的是与抽象意义上的 LINQ 不同的功能。LINQ 是一种包装了类似 SQL 文本的语法，但比 SQL 更容易理解和编程。使用方法提供了更大的灵活性，但编写起来也更复杂。

例如，如果你想查找列表中两个数字的出现频率，可以使用以下代码：

```csharp
int FrequencyOfTwoNumbersList(int number1ToSearch, int number2ToSearch) {
    var query = _tickets.Where(
        (ticket, index) =>
            ticket.Numbers[0] == number1ToSearch
            || ticket.Numbers[1] == number1ToSearch
            || ticket.Numbers[2] == number1ToSearch
            || ticket.Numbers[3] == number1ToSearch
            || ticket.Numbers[4] == number1ToSearch
            || ticket.Numbers[5] == number1ToSearch
    ).Where(
        (ticket, index) =>
            ticket.Numbers[0] == number2ToSearch
            || ticket.Numbers[1] == number2ToSearch
            || ticket.Numbers[2] == number2ToSearch
            || ticket.Numbers[3] == number2ToSearch
            || ticket.Numbers[4] == number2ToSearch
            || ticket.Numbers[5] == number2ToSearch);
    return query.Count();
}
```

在代码中，加粗的行展示了如何将一个方法的输出作为另一个方法的输入。这种方法的链式调用之所以可行，是因为列表方法返回的是其他列表。因此，你可以通过串联多个 `Where()` 方法调用来添加多个条件。



