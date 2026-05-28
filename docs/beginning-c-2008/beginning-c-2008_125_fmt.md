# `select new { a, b, c };`

用伪代码表示，以下操作是等价的：

```
List<object> items = new List<object>();
foreach (int a in set1) {
    foreach (int b in set2) {
        foreach (int c in set3) {
            items.Add(new { a, b, c });
        }
    }
}
```

426 第 15 章 ■ 了解 LINQ

当我们指定多个 `from` 子句时，就创建了一个循环机制，其中每个元素都会与其他元素进行迭代。这听起来很有用，但它可能带来灾难性的副作用：一个看似无害的查询可能会花费比预期长得多的时间。在编写完各个 `from` 语句后，我们可以像往常一样使用 `where` 和 `select`。

## 对结果进行排序

选择元素后，我们现在希望对结果集进行排序。使用 LINQ，我们可以根据任何我们认为重要的内容进行排序。最直接的方法是按照数字或字母顺序排序，但我们也可以根据单词长度进行排序。

无论我们如何排序，在 LINQ 中使用的关键字是 `orderby` 或方法 `OrderBy()`。以下是一个执行字母排序的 LINQ 示例：

```
string[] words = { "cherry", "apple", "blueberry" };
var sortedWords =
    from w in words
    orderby w
    select w;
```

关键字 `orderby` 被插入在 `select` 之前。在这个例子中，`orderby` 将按字母升序对单词进行排序。`orderby` 的工作原理如下：比较的是变量的`值`，而不是变量本身。假设我们正在处理 LINQ 语句，并且有一个 `orderby word`。由于使用了标识符 `w`，这暗示我们想按字段 `w` 排序，但实际上，我们并不是按 `w` 排序，而是按 `w` 的值排序。

如果我们想按降序排序，可以使用 `descending` 关键字。

```
var sortedWords =
    from w in words
    orderby w descending
    select w;
```

这种方法允许我们根据其他值进行排序。例如，我们可以按单词长度排序，如下所示：

```
var sortedWords =
    from w in words
    orderby w.Length
    select w;
```

这里，`orderby` 查询 `w.Length` 的值，该值返回一个数字。如果这个数字比另一个单词的长度长或短，它就会被放在另一个单词之前或之后。

请注意，我们可以放入与列表中的元素完全无关的随机值，那么元素将根据这些随机值进行排序。

我们还可以根据多个条件进行排序。例如，我们可以先按字母顺序排序，再按长度排序。

```
var sortedWords =
    from w in words
    orderby w, w.Length
    select w;
```

第 15 章 ■ 了解 LINQ 427

要按多个条件排序，请将它们附加到 `orderby` 关键字后，每个条件用逗号分隔。

## 将结果拆分为组

在前面的示例中，LINQ 查询生成了一个应获得奖励的客户列表。但如果我们不想立即奖励客户呢？相反，我们只想将客户分为应获得奖励和不应获得奖励两组。我们可以通过使用 LINQ 的 `group` 功能来实现这一点。

以下查询将前面示例中的客户分为应获得奖励和不应获得奖励两组：

```
var groupedCustomers =
    from customer in customers
    group customer by customer.Points > 5 into rewarded
    select new { ShouldReward = rewarded.Key, Customers = rewarded };
```

当我们使用 `group` 关键字时，`select` 的性质发生了变化。可以将 `group` 关键字视为 `select` 关键字的一种特定形式。在到达 `select` 之前，`group` 会创建一个新的项目列表，这些项目作为单独的列表传递给 `select` 语句。

在这个例子中，`from` 会选取每个单独的客户。单个客户被传递给执行操作的代码，该代码返回一个值。返回的值是一个布尔值 `true` 或 `false`，用于指示该客户是否应获得奖励。如果值为 `true`，则该客户应获得奖励。无论状态如何，该客户都会被添加到临时称为 `rewarded` 的组中。

如果我们将 `from` 和 `group` 关键字翻译成 C#，代码将类似于以下内容（虽然不完全相同，但足以让你很好地理解其原理）：

```
Dictionary<bool, List<Customer>> grouped =
    new Dictionary<bool, List<Customer>>();
grouped.Add(true, new List<Customer>());
grouped.Add(false, new List<Customer>());
foreach (var customer in customers) {
    if (customers.Points > 5) {
        grouped[true].Add(customer);
    }
    else {
        grouped[false].Add(customer);
    }
}
```

`group` 关键字会创建一个键控列表，其中每个键都引用一个客户列表。翻译后的 C# 代码表明，`group` 会创建一个新的项目列表，当引用 `select` 时，该列表会被迭代。

`select` 代码会创建一个新的对象集，该对象集引用键或分组以及满足条件的客户列表。将 `select` 语句翻译成 C# 伪代码大致如下：

```
List<object> resultSet = new List<object>();
foreach (var key in grouped.Keys) {
    resultSet.Add(new { ShouldReward = key, Customers = grouped[key] });
}
```

结果是一个包含各种键以及匹配这些键的客户的对象列表。要迭代该列表，我们需要执行两级迭代（假设我们使用了本节开头展示的 LINQ 代码）。

```
foreach (var grouping in groupedCustomers) {
    Console.WriteLine("Should be rewarded (" + grouping.ShouldReward + ")");
    foreach (var customer in grouping.Customers) {
        Console.WriteLine("Customer (" + customer.ToString() + ")");
    }
}
```

在此示例中，我们首先迭代所有键，然后迭代与每个键关联的所有客户。

## 执行集合操作

使用 LINQ 时，你需要了解的最后一个主要主题是对数据集执行集合操作的能力。然而，执行集合操作的主要缺点是你必须使用方法，并且在撰写本文时，还没有用于集合操作的 LINQ 命令语法。

了解集合操作很有用，因为它们使你能够对多个结果集进行排序和组织。本节中的示例再次涉及 `Customer` 类型。但是，为了确保集合操作正常运行，我们需要实现 `Equals()` 和 `GetHashCode()` 方法，如下所示：

```markdown
为自定义类型实现 `Equals()` 和 `GetHashCode()` 是绝对必要的，因为集合操作会使用这些信息来确定两个对象是否相同。如果你没有实现这两个方法中的任何一个，集合操作将使用 `Equals()` 和 `GetHashCode()` 的默认实现，这些实现是不完整的，并且会给你带来错误的结果。

```csharp
class Customer {
    public string Identifier;
    public int Points;
    public override string ToString() {
        return "Identifier (" + Identifier + ") Points (" + Points + ")";
    }
    public override bool Equals(object obj) {
        if (obj is Customer) {
            Customer otherObj = obj as Customer;
            if (otherObj.Points == Points &&
                otherObj.Identifier.CompareTo(Identifier) == 0) {
                return true;
            }
        }
        return false;
    }
    public override int GetHashCode() {
        return Points * Identifier.GetHashCode();
    }
}
```

注意，这里的 `GetHashCode()` 实现是基础性的。在本书附带的源代码中，你会找到一个 `GetHashCode` 库类，它使得实现 `GetHashCode()` 更加简单。该源代码位于项目 `ServerSideSpreadsheet/Devspace.Trader.Common/Automators` 中。

下一步是创建两个独立的客户列表。在此示例中，两个列表包含相同值的客户。请注意，相同的客户不是同一个对象实例，但包含相同的值：

```csharp
List<Customer> customers1 =
    new List<Customer>() {
        new Customer {
            Identifier = "Person 1",
            Points = 0
        },
        new Customer {
            Identifier = "Person 2",
            Points = 10
        }
    };
List<Customer> customers2 =
    new List<Customer>() {
        new Customer {
            Identifier = "Person 3",
            Points = 20
        },
        new Customer {
```