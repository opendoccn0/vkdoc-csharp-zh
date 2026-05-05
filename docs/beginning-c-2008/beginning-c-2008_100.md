# 类 `TraderBaseClass`

`TraderBaseClass` 类是算法交易环境的通用 `Object`。

默认情况下，所有类型都继承自 `Object`，这是隐式的。在大多数应用中，大多数类都需要一些功能。这些通用功能我称之为领域特定基类。对于 `TraderBaseClass` 而言，它实现了 `IDebug` 接口。

关于 `IWorksheetSerialize` 的解释更为复杂，它涉及在未知类型的情况下加载 `IWorksheet` 的问题。假设我们正在保存一个包含多个 `IWorksheet` 实例的 `IWorkbook`。每个 `IWorksheet` 实例都是特定的类型。当我们想要加载一个 `IWorkbook` 时，加载器如何知道存在哪些类型？答案是加载器不知道，因此必须首先加载一个通用类型，然后进行特定的类型转换。请查看 `Devspace.Trader.Common` 项目和 `Devspace.Trader.Common.ServerSpreadsheet.SerializerImpls` 命名空间中的序列化源代码。

## 在电子表格中使用 Lambda 表达式

`Worksheet<>` 的数据成员与之前定义的电子表格类类似，不同之处在于声明是 *lambda-ready* 的，这意味着每当我们要声明一个引用 lambda 表达式的变量时，我们使用 `Func<>` 类型。以下三个数据成员用于存储单元格的状态、将计算单元格状态的单元格计算以及计算整列单元格状态的单元格计算：

```
BaseType[,] CellState;
Func<IWorksheet<BaseType>, int, int, BaseType>[,] Cells;
Func<IWorksheet<BaseType>, int, int, BaseType>[] ColCells;
```

数据成员 `CellState` 包含工作表单元格的状态。`CellState` 的类型是 `BaseType`，这意味着工作表单元格的类型就是 `BaseType` 所声明的类型。数据成员 `Cells` 和 `ColCells` 被声明为 lambda 表达式引用，它们有三个参数和一个返回值。

在继续解释 lambda 表达式之前，我想先转移一下焦点，说明一个问题：匿名方法如何给你一种东西，但行为却是另一种。考虑以下委托（我们使用委托，因为 lambda 表达式本质上就是委托，尽管语法更简洁）：

```
delegate string WhatAmI();
```

我们将玩一个“我是什么动物？”的游戏。我们将使用匿名方法实现来显示动物类型。当我们使用匿名方法时，调用者无需关心动物的类型。重要的是，当委托被调用时，正确的动物名称会被显示出来。

```
WhatAmI[] animals = new WhatAmI[2];
string animal;

animal = "cow";
animals[0] = delegate() {
    return animal;
};

animal = "horse";
animals[1] = delegate() {
    animal = "(" + animal + ")";
    return animal;
};

Console.WriteLine("Animal 1(" + animals[0]() + ") 2(" + animals[1]() + ")");
```

该示例包含一个 `WhatAmI` 委托数组，每个委托都将被分配一个匿名方法。在第一种情况下，一个方法返回变量 `animal` 的值。第二种情况使用了一个缓冲区，其中变量 `animal` 的值被括号括起来。在每次赋值中，我们都在分配匿名方法的一个新实例。

假设我们运行代码，`Console.WriteLine()` 生成其输出。你认为动物 1 和动物 2 会是什么？你期望分别是 `cow` 和 `horse` 吗？以下是输出：

```
Animal 1(horse) 2((horse))
```

生成的输出并非我们所期望的，这表明匿名方法或 lambda 表达式是*无状态的*。这是一种期望的行为，因为当程序执行数组项 `animals[0]` 和 `animals[1]` 时，它们将引用变量 `animal` 的最后一个版本。

如果某个匿名方法恰好修改了一个未在其方法作用域内声明的变量，事情就会变得非常棘手。为了证明委托确实是完全无状态的，让我们修改 `Console.WriteLine()` 以先执行 `animals[1]`，这恰好会修改 `animal` 的状态，然后查看生成的输出。

```
Animal 2((horse)) 1((horse))
```

输出显示，由于 `animal` 被操作了，第一个匿名方法实现看到的是被操作后的版本。

如果我们说匿名委托和 lambda 表达式是完全无状态的，那也不完全正确，因为有一种方法可以创建有状态的匿名委托或 lambda 表达式。考虑以下 `WhatAmI` 匿名委托的实现，它被封装在一个工厂的上下文中：

```
static class Builder {
    public static WhatAmI BuildWhatAmI(string animal) {
        return delegate() {
            return animal;
        };
    }
}
```

这一次，匿名委托是在方法 `BuildWhatAmI()` 的上下文中创建的，其中动物类型作为参数传入。修改数组代码以使用该工厂，结果如下：

```
WhatAmI[] animals = new WhatAmI[2];
string animal;

animal = "cow";
animals[0] = Builder.BuildWhatAmI(animal);

animal = "horse";
animals[1] = Builder.BuildWhatAmI(animal);

Console.WriteLine("Animal 2(" + animals[1]() + ") 1(" + animals[0]() + ")");
```

除了调用 `Builder` 类之外，代码与之前的版本相同。我们不想让你悬念，所以这是输出：

```
Animal 2(horse) 1(cow)
```

你可以看到，当匿名委托或 lambda 表达式在另一个方法的上下文中使用并返回给调用者时，匿名委托或 lambda 表达式就变成了有状态的。即使调用代码相似，也会产生两种不同的行为。

这种行为可能看起来是错误的，但从函数式编程的角度来看是正确的。在第 16 章中，你将看到这种行为如何被很好地利用。

让我们回到电子表格的例子。由于刚才描述的行为，某些代码将无法工作。具体来说，以下源代码将无法工作：

```
for (int row = 0; row < items.Length; row++) {
    AssignCellCalculation(row, 1,
        (worksheet, cellRow, cellCol) => {
            return worksheet.GetCellState(row, 0) -
                worksheet.Calculate(items.Length, 0);
        }
    );
}
```

然而，以下代码可以工作：

```
static class Builder {
    static Func<IWorksheet<double>, int, int, double> BuildSubtractFromAverage(int row, double[] items) {
        return (worksheet, cellRow, cellCol) => {
            return worksheet.GetCellState(row, 0) -
                worksheet.Calculate(items.Length, 0);
        };
    }
}

for (int row = 0; row < items.Length; row++) {
    AssignCellCalculation(row, 1,
        Builder.BuildSubtractFromAverage(row, items));
}
```

这两段代码的主要区别在于：在第二段代码中，我们在方法的上下文中声明了 lambda 表达式，而在第一段代码中没有这样做。然而，真正的区别在于 lambda 表达式或匿名委托的实现方式。正如第 9 章所解释的，在 C# 的早期，你需要一个类方法。嗯，这个要求实际上并没有被移除。在这种情况下，C# 为你创建了一个类，该类恰好包含了委托方法。在 `WhatAmI` 匿名方法示例中，实际生成的代码如下：

```
[CompilerGenerated]
private sealed class <>c__DisplayClass2
{
    // 字段
    public string animal;

    // 方法
    public <>c__DisplayClass2();
    public string <Variation1>b__0();
    public string <Variation1>b__1();
}
```

生成的类有一个数据成员 `animal`，它实际上是方法上下文中声明的变量。而方法 `b__0()` 和 `b__1()` 恰好就是匿名方法。



