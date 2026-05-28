# 列表筛选与操作方法

这些方法用于筛选或操作集合，其具体细节由 lambda 表达式提供。表 15-1 简要介绍了一些可用于筛选和操作列表的实用方法。了解所有这些方法的最佳方式是使用 `Visual C# Express`，声明一个列表，然后借助 `IntelliSense` 来探索可用的不同方法。

此外，请参阅 [`msdn2.microsoft.com/en-us/vcsharp/aa336746.aspx`](http://msdn2.microsoft.com/en-us/vcsharp/aa336746.aspx) 获取大量演示各种列表操作方法的示例。

**表 15-1.** *部分列表筛选与操作方法*

| 方法 | 描述 |
|--------|-------------|
| `Aggregate()` | 返回关于列表的一个事实。事实可以是偶数的个数，或某个特定数字出现的频率。列表中的所有元素都会被迭代，并以单个事实（而非列表）的形式返回。 |
| `All()` | 迭代列表中的所有元素，并根据 lambda 表达式进行测试，返回 `true` 或 `false`。例如，测试可以是检查所有对象的值是否都大于 10。该测试只需为每个对象返回 `true` 或 `false` 值，而 `All()` 方法会关联这些结果，并以 `true` 或 `false` 的形式返回对问题的判定。 |
| `Any()` | 与 `All()` 类似，区别在于问题变为测试是否有任何对象的值大于 10。如果是，则返回 `true`；否则返回 `false`。 |
| `Average()` | 计算值序列的平均值。返回的平均值是数值型的 `double` 值。这个方法有点特殊，因为要计算平均值，你需要数值，尽管 lambda 表达式也可以计算对象的平均值。 |
| `Cast()` | 返回一个列表，其中每个元素都从列表类型转换为另一种类型。当你需要对列表中的实例类型进行批量转换时，这是一个好方法。 |
| `Concat()` | 将一个列表连接到当前列表上。 |
| `Contains()` | 验证某个元素是否存在于列表中。该方法使用 lambda 表达式验证每个元素，并返回 `true` 或 `false` 来指示是否找到了该数据。 |
| `ConvertAll()` | 返回一个列表，其中每个元素都从列表类型转换为另一种类型。当你需要对列表中的实例类型进行批量转换时，这是一个好方法。 |
| `Distinct()` | 移除列表中的所有重复项。默认情况下，`Distinct()` 的实现会先调用 `GetHashCode()` 检查相等性，必要时再调用 `Equals()`。`Distinct()` 方法的一个变体是提供一个 `IEqualityComparer` 接口实例，用于判断两个类型是否相等。不过，更好的方法是实现 `GetHashCode()` 和 `Equals()`。 |
| `Except()` | 获取当前列表和一个传入的列表，计算两个集合的差集，并将结果作为新数据集返回给调用方。相等性测试与 `Distinct()` 相同。 |
| `Find()` | 查找特定列表中的某个元素。请注意，当找到元素时，你使用的 lambda 表达式会导致 `Find()` 方法停止处理列表，并返回你标记为已找到的内容。 |
| `FindAll()` | 与 `Find()` 类似，区别在于你可以查找列表中的多个元素。这类似于 `Where()` 方法。 |
| `FindLast()` | 与 `Find()` 类似，区别在于搜索从列表末尾开始。 |
| `ForEach()` | 一个迭代器，使用 lambda 表达式处理每个元素。`ForEach()` 方法是对第 9 章中所示代码的简化。 |
| `GroupBy()` | 获取一个列表，并根据提供的 lambda 表达式将其拆分为特定的组。例如，你可以使用 `GroupBy()` 将个人的收入按等级分组。 |
| `Intersect()` | 获取当前列表和一个提供的列表，确定两个列表共有的元素。使用与 `Distinct()` 相同的相等性测试。 |
| `Max()` | 查找列表中的最大值。 |
| `Min()` | 查找列表中的最小值。 |
| `Reverse()` | 反转列表的顺序。 |
| `Select()` | 从正在执行的迭代中选择单个元素。 |
| `SelectMany()` | 从列表中选择多个元素，这些选中的元素构成另一个列表。 |
| `Sum()` | 计算列表的总和。 |
| `Union()` | 获取当前列表和传入的列表，计算两个列表的并集。使用 `Distinct()` 方法中定义的相等性测试。 |

> **注意：** 在 C# 3.0 中，列表及其操作方法发生了显著改进。总体结构是定义一些方法，允许开发者指定一个 lambda 表达式，然后将其与其他方法链接起来。花些时间了解所有可能性是个好主意。

作为各种方法强大功能的一个示例，请考虑以下代码，它将频率计算代码压缩为几行源代码：

```csharp
int FrequencyOfANumberFunc(int numberToSearch) {
    return _tickets.SelectMany(
        (ticket) => ticket.Numbers
    ).Where((num) => num == numberToSearch).Count();
}
```

在这里，通过调用 `SelectMany()` 方法迭代每个票证。该方法返回一个数字数组，代表已抽取的数字。`SelectMany()` 的目的是将各个数字数组合并成一个大的数字数组。然后代码调用 `Where()` 来筛选出仅等于要搜索数字的那些数字，最后调用 `Count()` 方法返回找到的值的数量。

以下各节将介绍在 LINQ 中使用扩展方法的示例。这些示例位于 `LINQExamples` 项目中，这是一个控制台应用程序。

> **注意：** 在所有示例中，为了简单起见，我采取了一些捷径，因此你会看到一些不推荐的编码实践，例如创建公共数据成员而不使用属性。

## 选择与修改数据

当我们运行 LINQ 查询时，我们筛选和操作的数据不必保持其原始形式。假设我们有一个客户列表，并且识别出了一组应该获得更多忠诚度积分的客户。我们想要选择这些客户，增加他们的积分，然后返回修改后的客户列表。为此，我们可以将 LINQ 与扩展方法结合使用。

考虑以下简化的客户声明：

```csharp
class Customer {
    public string Identifier;
    public int Points;

    public override string ToString() {
        return "Identifier (" + Identifier + ") Points (" + Points + ")";
    }
}
```

将创建一个包含两个客户的列表，其中一个客户没有积分，另一个有一些积分。以下是创建该列表的源代码：

```csharp
List<Customer> customers =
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
```

选择积分足够的客户，并奖励额外积分。为此，我们使用以下 LINQ 语句：

```csharp
var points = (from customer in customers
              where customer.Points > 5
              select customer).Select(
    (pCustomer, index) => {
        pCustomer.Points += 5;
        return pCustomer;
    });
```

LINQ 查询与修改操作相结合。使用 `from`、`where` 和 `select` 的 LINQ 语句并不新鲜。然而，括住 LINQ 语句的括号是新的。通过使用一组括号，我们将 LINQ 语句标识为一个引用结果集的对象。

在示例中，`Select()` 方法由 LINQ 语句调用。通过 `Select()` 方法，结果集中的每个项都会被迭代，并作为参数传递给 lambda 表达式（`pCustomer`）。与项一起传递的还有该项在列表中的索引。lambda 表达式的作用是对项执行某些操作，并返回作为另一个列表基础的内容。在示例中，传入的是 `Customer` 类型的实例，传出的是 `Customer` 类型的实例。但在实例返回之前，会对其进行操作以额外增加五个奖励积分。

你可能担心的是，没有测试来检查客户是否确实应获得五个奖励积分。如果我们没有使用负责过滤出应获得额外奖励积分的客户的 LINQ 表达式，这确实会是一个问题。因此，当调用 `Select()` 方法时，我们可以确信只有应获得奖励积分的客户才会实际获得积分。你可以将此视为构建一个操作管道。

## 使用匿名类型进行选择

`Select()` 方法和语句用于在找到特定元素后生成结果数据集。正如我们在上一节中演示的，`select` 语句用于生成新的数据集。假设我们想找到满足特定条件的所有客户，但不想复制所有关联数据？例如，我们可能只需要客户标识符和累计积分。为此，我们可以修改 LINQ 语句中的 `Select()` 部分，以返回一个动态声明的新类型。以下是使用匿名类型重写的上一个示例：

```csharp
var points = (from customer in customers
              where customer.Points > 5
              select customer).Select(
    (customer, index) => {
        customer.Points += 5;
        return new {
            identifier = customer.Identifier,
            points = customer.Points
        };
    });
```

在示例中，`return` 语句使用了不带标识符的关键字 `new`，但采用了对象初始化器的语法。我们这样做是为了定义一个*匿名类型*，即一个没有标识符的对象实例。匿名类型具有属性，但没有方法。

匿名类型仅在其声明所在的方法上下文中才有用。

例如，变量 `var` 是一个无类型类型，可以分配一个匿名类型。

然而，如果我们尝试传递匿名类型的无类型类型实例，我们将无法获得任何语法支持。

以下代码是非法的：

```csharp
void ExampleFunction(var obj) { }
```

但让我们专注于示例代码。以下是合法编写方式：

```csharp
foreach(var customer in points) {
    Console.WriteLine("Customer (" +
        customer.identifier + ")(" +
        customer.points + ")");
}
```

编译 LINQ 表达式的编译器知道最终结果集包含具有 `identifier` 和 `points` 属性的匿名类型。这一切都是在编译器处理 C# 代码时确定的。

但是，如果我们想操作匿名类型呢？所有匿名类型都是对象，因此如果我们将方法参数或属性声明为 `object` 类型，就可以引用匿名类型。然而，我们无法调用 `identifier` 和 `points` 属性，因为没有类型信息。我们可以使用动态调用来引用属性，但这种方法复杂且往往速度较慢。因此，简而言之，在使用匿名类型时，请记住它们仅应在方法上下文中使用。

## 处理多个数据流

到目前为止，在所有 LINQ 示例中，都是对单个数据集进行操作、处理和过滤。

我们可以尝试同时处理多个数据流，但如果这样做，我们将得到组合类型的结果。

例如，假设我们有如下 LINQ：

```csharp
int[] set1 = { 1, 2, 3, 4, 5 };
int[] set2 = { 1, 2, 3, 4, 5 };
int[] set3 = { 1, 2, 3, 4, 5 };
var triples =
    from a in set1
    from b in set2
    from c in set3
```