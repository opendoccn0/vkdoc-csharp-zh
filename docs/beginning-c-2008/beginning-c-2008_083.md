# 标识符和关键字并非必需；它们是隐含的，因为 lambda 表达式是一种匿名方法。圆括号（`()`）定义了一系列 lambda 参数，但这些参数没有类型。参数类型信息并非必需，因为它基于 `Iterate()` 方法的声明而隐含。我们知道参数 `value` 是 `int` 类型，否则 `Iterate()` 将无法编译。

字符 `=>` 用于分隔参数声明与方法实现。示例中使用了圆括号和花括号，但也可以声明不带括号的 lambda 表达式，此时 `=>` 字符表示其后跟随着一个表达式。花括号，如同 C# 源代码的其他部分一样，表示可执行代码。

让我们再看一下相同的匿名方法：

```
new ProcessValue(
    delegate(int value) {
        runningTotal += value;
    }
);
```

匿名方法——包含 `new`、`ProcessValue` 和 `delegate`——增加了不少语法，却没有带来任何实际价值。当我实现一个匿名方法时，我总在数括号以确保数量正确。相比之下，lambda 表达式则简洁且易于阅读。

## 理解 Lambda 表达式

Lambda 表达式并不会让你的编程生活更轻松，而且一开始肯定不容易理解。然而，一旦你理解了它们，lambda 表达式就能让某一类问题变得轻而易举。

Lambda 表达式关乎将执行推迟到稍后的时间。它们的意思是：“当你执行操作 *x* 时，同时也执行操作 *y*。”

上一节描述了一个你会使用 lambda 表达式的场景。

为了演示 lambda 表达式的另一种用途，让我们看一个不同的问题。考虑一个简单的电子表格，我们需要在不违反单元格状态的情况下计算单元格的值。电子表格的布局如图 9-1 所示。

![图 43](img/index-257_1.png)

**图 9-1.** *示例电子表格布局*

示例电子表格有九个单元格——其中三个有值。单元格 A2 和 B1 有值，它们在单元格 C3 中相加。然后，C3 的结果乘以 2 并插入到单元格 C2 中。

这是一个标准的电子表格操作。现在想象一下实现计算电子表格的源代码。在继续阅读之前，你可能想花点时间思考一下。

## 创建算法

图 9-1 中的问题在于，你不能从一个角处理到另一个角。想象一下，单元格由以下包含一个名为 `Execute()` 的单一方法的接口表示：

```
interface ICell {
    void Execute();
}
```

单一方法 `Execute()` 很神奇，它知道在单元格内部该做什么。电子表格可以表示为以下集合：

```
IList<IList<ICell>> spreadsheet;
```

集合中的集合声明创建了一个二维的单元格列表。该声明也说明了一个具有灵活尺寸的电子表格。考虑以下使用固定长度/宽度数组的声明：

```
ICell[,] spreadsheet;
```

如你所见，有多种声明电子表格的方式。对于这个例子，我们将使用集合中的集合声明。

为了处理电子表格，我们创建一个 `foreach` 循环并执行 `ICell.Execute()` 方法。

```
foreach(IList<ICell> rows in spreadsheet) {
    foreach(ICell cell in rows) {
        cell.Execute();
    }
}
```

该算法遍历集合并执行单元格。但这不是正确的方法，因为单元格 C2 会在 C3 之前被执行。电子表格的语义是相反的，即 C3 必须在 C2 之前执行。这个算法不起作用的原因在于它是一个自上而下的执行模型。

为了使电子表格算法正常工作，需要重新组织单元格结构，以便 C3 在 C2 之前执行。我们需要创建另一个包含执行层次结构的结构。

## 使用 Lambda 表达式实现算法

一种方法是使用 lambda 表达式。考虑以下电子表格的声明：

```
class Spreadsheet {
    public Func<object>[,] Cells;
    public object[,] State;

    public Spreadsheet() {
        Cells = new Func<object>[10, 10];
        State = new object[10, 10];
    }

    public void Execute() {
        for (int col = 0; col < Cells.GetLength(1); col++) {
            for (int row = 0; row < Cells.GetLength(0); row++) {
                if (Cells[col, row] != null) {
                    State[col, row] = Cells[col, row]();
                }
            }
        }
    }
}
```

电子表格有两个数据成员：`Cells` 和 `State`。数据成员 `Cells` 是一个返回 `object` 的 lambda 表达式的二维数组。每个 lambda 表达式将包含一些要执行的代码。数据成员 `State` 包含执行结果，并呈现给用户。以下代码用于分配单元格：

```
static class CellFactories {
    public static Func<object> DoAdd(Func<object> cell1, Func<object> cell2) {
        return () => (double)cell1() + (double)cell2();
    }

    public static Func<object> DoMultiply(Func<object> cell1, Func<object> cell2) {
        return () => (double)cell1() * (double)cell2();
    }

    public static Func<object> Static(object value) {
        return () => value;
    }
}
```

`CellFactories` 类有三个方法：`DoAdd()`、`DoMultiply()` 和 `Static()`，它们分别用于在特定单元格中执行加法、乘法和计算静态值。看看 `DoAdd()` 是如何实现的。lambda 表达式执行另外两个 lambda 表达式来获取用于生成加法结果的值。

lambda 表达式的结构方式形成了一个执行链。因此，如果首先请求 C2 的结果，则会引用并执行 C3，从而从单元格 A2 和 B1 中检索值。单元格永远不会被错误地计算。执行图 9-1 所示电子表格的代码如下所示：

```
Spreadsheet spreadsheet = new Spreadsheet();
spreadsheet.Cells[1, 0] = CellFactories.Static(10.0);
spreadsheet.Cells[0, 1] = CellFactories.Static(10.0);
spreadsheet.Cells[1, 2] =
    CellFactories.DoAdd(spreadsheet.Cells[1, 0], spreadsheet.Cells[0, 1]);
spreadsheet.Cells[2, 2] =
    CellFactories.DoMultiply(spreadsheet.Cells[1, 2], CellFactories.Static(2.0));
spreadsheet.Execute();
```

在这段代码中，工厂方法用于初始化两个基值 `10.0`。注意使用的是 `10.0` 而不是 `10`：省略小数点和零会导致强制转换错误。然后，在分配 `Cell[1,2]` 时，调用了 `DoAdd()` 方法，参数为 `Cells[1,0]` 和 `Cells[0,1]`。

## 关于集合类型的更多信息

在本章开头附近，我提到了不同的集合类型，但没有解释如何使用它们。我将在以下章节中进行说明。

### 使用普通列表

普通列表包含特定类型，例如 `int`、`double` 或其他对象类型。我们按如下方式实例化列表：

```
IList<MyType> lst = new List<MyType>();
```

默认类型 `List` 适用于大多数编码场景，但如果你频繁添加和删除元素，以下代码会更好：

```
IList<MyType> lst = new LinkedList<MyType>();
```

`LinkedList` 类型实现了前一章中介绍的逻辑，而 `List` 则操作一个固定长度的数组。不过，`LinkedList` 有一个缺点：它不支持 `IList` 接口，因此示例代码将无法编译。因此，为了使代码工作，我们需要使用 `ICollection`：

```
ICollection<MyType> lst = new LinkedList<MyType>();
```

然后我们按如下方式向 `IList` 添加元素：

```
lst.Add(new MyType());
```



