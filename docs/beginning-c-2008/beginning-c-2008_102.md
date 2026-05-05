# 我们想要检查第一个单元格行和列项是否已被赋值为 10。要检查状态，我们需要编译源代码，并在`AssignCellState()`调用之后立即设置一个断点。然后在 IDE 中，查看“局部变量”窗口并检查`sheet`的状态，如图 11-3 所示。

![图 51](img/index-330_1.png)

**图 11-3.** *使用`ToString()`功能的局部变量窗口* 在“局部变量”窗口中，`sheet`旁边的第一个数字是 10，后面跟着一系列零。

这个值是由`ToString()`生成的缓冲区，它提供了一种用户友好的方式来检查变量的内容。

> **注意** `ToString()`方法仅在调试或尝试在不实际调试程序的情况下分析对象状态时有用。因此，为了改进调试或运行时分析，请始终实现`ToString()`。

## 使用枚举器迭代数据

在第 9 章的示例中，我们使用了关键字`yield`与一个没有泛型参数的枚举器。你也可以将`yield`与使用.NET 泛型的`IEnumerable`接口一起使用，但你需要实现两个独立的接口。

问题在于`IEnumerable<>`和`IEnumerable`接口是如何声明的。以下是这两个接口的声明：

```csharp
public interface IEnumerable {
    IEnumerator GetEnumerator();
}

public interface IEnumerable<T> : IEnumerable {
    IEnumerator<T> GetEnumerator();
}
```

要实现`IEnumerable<>`接口，你首先需要实现`IEnumerable`接口。这两个接口都有一个方法，两者之间的唯一区别是返回类型，而问题就出在这里。

像 C#这样的编程语言不允许重载仅返回类型不同的方法。例如，以下类声明是非法的：

```csharp
class Example {
    public int Count() { return 0; }
    public string Count() { return "0"; }
}
```

这个类有两个`Count()`的实现，唯一的区别是返回类型。这段代码是非法的，因为编译器无法识别将调用哪个方法。下面这行代码说明了这个决策问题：

```csharp
new Example().Count();
```

当我们实现`IEnumerable<>`接口时，需要识别实现的是哪个接口方法。而让事情变得复杂的是：这两个方法做的是同一件事。因此，我们需要实现`GetEnumerator()`的一个变体，然后让另一个实现调用实际的实现！以下是完整的`IEnumerable<>()`实现：

```csharp
IEnumerator<string> IEnumerable<string>.GetEnumerator() {
    foreach (string identifier in _worksheets.Keys) {
        yield return identifier;
    }
}

IEnumerator IEnumerable.GetEnumerator() {
    return (((IEnumerable<string>)this) as IEnumerable).GetEnumerator();
}
```

每个实现方法前面都有接口标识符，这是必要的，以便编译器能够识别引用的是哪个接口方法。这里，实现了`IEnumerable<>.GetEnumerator()`方法，因为`IEnumerable<>`是`IEnumerator`的子类，这使得向下转换为`IEnumerator`成为可能。类型转换有点复杂，因为`IEnumerable<>()`方法只能通过类型转换获得，然后我们需要在调用`GetEnumerator()`方法之前向下转换为`IEnumerable`。

所有这些看起来可能有点复杂，但它说明了当你使用基于.NET 泛型的代码与不使用.NET 泛型的代码集成时可能遇到的各种问题。

## 使用电子表格

现在我们已经完成了接口和实现，可以使用电子表格了。我们的示例电子表格应用程序计算一组数字的平均值，然后计算每个数字与平均值的差值。

### 计算平均值

电子表格首先计算一组数字的平均值，然后从每个数字中减去平均值。该示例演示了如何读取整个电子表格以获取一个数字，以及如何读取单个元素来执行计算。

让我们使用以下数字来计算平均值：

```csharp
double[] items = new double[] { 1.0, 2.0, 3.0 };
```

平均数是 2.0，如果你从每个数字中减去平均值，你将得到序列 –1, 0, 1。

为了使其适用于电子表格，我们首先必须声明并填充一个`IWorksheet<>`实例。要实例化一个`IWorksheet<>`实例，我们使用一个工厂来实例化`Worksheet<>`类。代码如下所示：

```csharp
IWorksheet<double> sheetAverage =
    SpreadsheetManager.CreateEmptyWorksheet<double>(""); 
double[] items = new double[] { 1.0, 2.0, 3.0 };

sheetAverage.Dimension(items.Length + 10, 3);

for (int row = 0; row < items.Length; row++) {
    sheetAverage.SetCellState(row, 0, items[row]);
}
```

工作表被声明为`double`（`IWorksheet<double>`）类型，允许我们管理一个`double`值。为了填充`sheetAverage`，我们在一个`for`循环中遍历这些数字，并使用`SetCellState()`方法将它们分配给工作表。我们需要使用`Dimension()`方法来创建一个固定长度的工作表。

当工作表被填充后，我们可以调用`ToString()`方法来检查一切是否符合预期。

下一步是分配将用于计算平均值以及随后计算与平均值之差的 lambda 表达式。当我们向工作表分配计算时，我们需要知道 lambda 表达式是有状态的还是无状态的。请记住，lambda 表达式有一些状态。问题只在于我们想要一个共享状态的 lambda 表达式还是一个独立状态的 lambda 表达式。对于计算平均值的 lambda 表达式，共享状态是可以接受的。

为了计算平均值，我们使用一种技术，其中平均值计算是数组计算序列中的最后一个元素。因此，当调用平均值计算代码时，它通过检查存储平均值计算的行号来知道有多少个元素：

```csharp
sheetAverage.AssignCellCalculation(items.Length, 0,
    (IWorksheet<double> worksheet, int cellRow, int cellCol) => {
        double runningTotal = 0.0;
        for (int row = 0; row < cellRow; row++) {
            runningTotal += worksheet.GetCellState(row, 0);
        }
        return runningTotal / cellRow;
    });
```

在示例中，我们通过使用变量`cellRow`作为最大行来计算平均值。`cellRow`之前的每个单元格（`GetCellState()`）都被添加到一个运行总计（`runningTotal`）中，然后最终通过将`runningTotal`除以`cellRow`返回平均值。

计算出平均值后，下一步是计算平均值与各个项之间的差值。结果将存储在项单元格状态右侧的一列中。我们通过从项值中减去平均值计算单元格状态来执行此计算。

```csharp
for (int row = 0; row < items.Length; row++) {
    sheetAverage.AssignCellCalculation(row, 1,
        (worksheet, cellRow, cellCol) => {
            return worksheet.GetCellState(cellRow, 0) -
                worksheet.Calculate(items.Length, 0);
        }
    );
}
```

单元格状态计算的数量取决于`items`中数字的个数。我们为每个单元格计算分配一个本地声明的 lambda 表达式，这意味着所有单元格状态的 lambda 表达式将是相同的并共享相同的状态。唯一共享的变量是`items.Length`。所有 lambda 表达式都期望相同的长度，因此共享此变量是可以接受的。通过计算平均值，然后从位于第零列的工作表单元格项值中减去它，即可得到平均差值。



