# 代码复用与 LINQ

## 代码复用的概念

借用的代码通过简单的复制粘贴方式演示了代码复用。但请注意，用于处理二进制对象的代码现在被用在一个全新的上下文中。

被复制粘贴的代码复用了来自另一个问题上下文的类和功能。我们复制粘贴了解析和实例化`Ticket`类型的功能，但复用了`Ticket`类型本身。

当我们编写`Ticket`类型的代码时，你可能完全没想到我们会复用同一段代码。事实上，连*我*自己也没想到会复用这段代码。我发现这种情况在我的项目中经常发生。

那么这是如何实现的呢？我编写代码时遵循两个标准：足够精简以解决问题，同时足够通用以不限制后续使用。所以我实际上并不是为了代码复用而设计，我脑子里想的也不是代码复用。我想的是以*可能*被复用的方式来设计代码。

让我们看看之前可能解决频率问题的代码：

```
string[] splitUpText = lineOfText.Split(new char[] { ' ' });
frequency[int.Parse(splitUpText[0])] ++;
frequency[int.Parse(splitUpText[1])] ++;
...
```

这段代码精简吗？不。虽然代码行数很少，但代码本身并不精简。如果我想用同样的代码执行另一次频率分析（这种情况可能发生），我就需要再次复制粘贴，因此这段代码并不精简。

这段代码足够通用以用于其他上下文吗？绝对不通用，因为要复用这段代码，你需要复制粘贴它，然后做一些细微的修改。

这是一个极好的例子，展示了可以快速编写并通过到处复制粘贴来高效使用的代码。这种代码生产力很高，能快速解决问题，但不易扩展或维护。想象一下，在复制粘贴了十次之后发现了一个 bug，这意味着你需要检查所有十个不同的位置来寻找这个 bug。

## 使用 LINQ

要查找特定数字的频率，你其实不需要使用 LINQ。事实上，LINQ 总是可以通过使用 C# 代码来避免。那么为什么要使用 LINQ 呢？因为它让你更容易编写独立于数据源的复杂搜索查询。下面是一个例子，展示了解决频率问题的两个版本代码：一个不可复用，一个可复用。不可复用的代码是不使用 LINQ 的查询，可复用的代码是使用 LINQ 的查询。

让我们看看不可复用的频率代码：

```
int FrequencyOfANumberNotReusable(int numberToSearch) {
    int runningTotal = 0;
    foreach (Ticket ticket in _tickets) {
        if (ticket.Numbers[0] == numberToSearch ||
            ticket.Numbers[1] == numberToSearch ||
            ticket.Numbers[2] == numberToSearch ||
            ticket.Numbers[3] == numberToSearch ||
            ticket.Numbers[4] == numberToSearch ||
            ticket.Numbers[5] == numberToSearch) {
            runningTotal++;
        }
    }
    return runningTotal;
}
```

注意这里的代码与第 9 章展示的代码的相似性。这段代码的问题在于你是在迭代并解决一个特定问题，代码不易被改编来解决其他问题。

可复用的代码以 LINQ 表达式的形式呈现：

```
int FrequencyOfANumber(int numberToSearch) {
    var query = from ticket in _tickets
                where ticket.Numbers[0] == numberToSearch
                   || ticket.Numbers[1] == numberToSearch
                   || ticket.Numbers[2] == numberToSearch
                   || ticket.Numbers[3] == numberToSearch
                   || ticket.Numbers[4] == numberToSearch
                   || ticket.Numbers[5] == numberToSearch
                select ticket.Numbers;
    return query.Count();
}
```

LINQ 表达式使用了许多类似于 SQL `SELECT` 语句的结构。以下是 LINQ 的基本规则：

- 所有 LINQ 查询必须有一个数据源（`from`）。
- 所有 LINQ 查询必须有一个过滤器（`where`）；但如果过滤器不存在，则会隐式包含一个包含所有内容的过滤器。
- 所有 LINQ 查询必须有一个结果数据集创建器（`select`）。



