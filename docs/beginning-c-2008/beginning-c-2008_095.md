# 粗体代码与 .NET 泛型

粗体代码是新增的 `if` 块，用于测试容器是否引用了 `MyType` 类型。到目前为止，我们尚未展示当 `Managed` 属性不是 `MyType` 时，代码应执行什么操作。我们需要验证容器引用了正确的类型。如果类型不正确，还需要设计替代方案。这些新增内容会显著增加代码量。

这就像关于鸭子的单词串——没错，你大致能理解它在说什么，但如果没有完整的句子结构，你能百分之百确定其含义吗？

现在来看以下代码，它使用 .NET 泛型实现了一个容器：

```
public class GenericsContainer<ManagedType> {
    ManagedType _managed;
    public GenericsContainer(ManagedType toManage) {
        _managed = toManage;
    }
    public ManagedType Managed {
        get {
            return _managed;
        }
    }
}
```

你可以编写使用 .NET 泛型的代码，也可以编写基于 .NET 泛型提供类型的代码。`GenericsContainer` 的定义演示了基于 .NET 泛型提供类型的代码。接下来你将看到使用 .NET 泛型的代码。

.NET 泛型参数与类型（如类和接口）或方法相关联。在 `GenericsContainer` 中，.NET 泛型参数 `ManagedType` 就是一个类型。

> **注意** 通常，开发者使用单个字母符号来定义 .NET 泛型参数。我不喜欢这种符号，因为它无法提供任何信息，尤其是在有多个参数的情况下。我建议使用描述参数作用的标识符，并附加 `Type` 一词，以表明你在定义 .NET 泛型参数。

在 `GenericsContainer` 中，`ManagedType` 被用作标识符，替代了 `Container` 类型中的标识符 `object`。这是一条经验法则：每当你发现自己泛泛地使用 `object` 来定义类型时，很可能可以使用 .NET 泛型。将 .NET 泛型类型视为通用的事物。

以下代码演示了如何将 `GenericsContainer` 与 `MyType` 一起使用：

```
GenericsContainer<MyType> container =
    new GenericsContainer<MyType>(new MyType());
container.Managed.Method();
```

当我们实例化 `GenericsContainer` 时，请注意必须将 `ManagedType` 标识符替换为代表现有类型的标识符。这种标识符替换被称为 .NET 泛型类型的*具体化*，并会生成一个新的、唯一的类型。.NET 泛型的优势在于，当你提供具体类型时，无需检查一切是否正确。

.NET 运行时将生成一个意图与以下代码类似的类型：

```
public class GenericsContainerMyType {
    MyType _managed;
    public GenericsContainer(MyType toManage) {
        _managed = toManage;
    }
    public MyType Managed {
        get {
            return _managed;
        }
    }
}
```

C# 将 .NET 泛型类型编译为不完整的类型。当不完整的类型被具体化时，.NET 会创建一个新类型，并且无需开发者执行任何特殊操作。因此，如果你将 `GenericsContainer` 与 15 种不同的类型一起使用，.NET 将在程序执行时生成 15 个 `GenericsContainer` 的定义。

## 抽象与 .NET 泛型

借助 .NET 泛型，你可以验证并确保一切表述正确，代价是复杂性增加。

考虑那个清晰描述鸭子的句子。要写出它，我们需要使用基本单词串中未使用的额外语法规则。使用 .NET 泛型时，你需要掌握创建抽象的规则。

.NET 泛型是一种抽象。正如接口是类的抽象，.NET 泛型是接口之上的抽象。接口定义了意图，而 .NET 泛型定义了意图的抽象实现。

.NET 泛型的挑战在于将你的思路整合成一个抽象的意图实现。这就像写文档——你写一遍，通读一遍，重写一遍，再通读一遍，然后再重写一遍。

使用 .NET 泛型时，你是在将思路整合成一个通用的行动方案。这就是为什么有些人完全困惑，不理解 .NET 泛型。编写自己的 .NET 泛型代码需要一些预先思考。

## 服务端电子表格的理论

本章的示例是一个面向证券交易员的电子表格。当你交易证券时——无论是股票、债券、期权还是期货——你都会面临信息过载。你可能见过交易员办公桌上摆着七八台显示器，显示着不同信息。交易是一个非常专业的领域，需要其独特的信息处理方式。为交易员编写应用程序的一个难点在于，数据的性质不断变化，而类型往往帮倒忙。因此，交易员非常喜欢电子表格。

电子表格之所以有用，是因为它们能够以相对临时（按需）的方式处理大量信息。然而，电子表格的一个缺点是，由于数据不断被推入和拉出电子表格，处理时间可能会急剧增加。为了加快处理速度，我们将定义并实现一个兼具传统客户端电子表格优势的电子表格。

> **注意** 这里提出的理论和解决方案特定于交易领域，在该领域中，硬件成本与正确交易的能力相比完全值得。因此，具体的设计方面假设你拥有最新、最强大的硬件。

在第 9 章中，我们初步尝试了一个电子表格，如下所示：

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

示例电子表格使用数据成员 `Cells` 和 `State` 定义。这两个数据成员都是二维数组。第一维表示行，第二维表示列。你可以根据需要定义任意数量的维度，但就服务端电子表格的范围而言，我们将采用二维方法。

`Execute()` 方法遍历 `Cells` 数据成员的各个行和列，计算单元格的状态，并将状态赋值给 `State` 数据成员。数据成员 `Cells` 表示一个函数，该函数被执行以生成分配给 `State` 数据成员的特定单元格的结果。这两个数据成员都存储和操作对象，这使得电子表格非常灵活。然而，一方面有所得，另一方面就有所失；在这种情况下，损失在于性能。但性能是算法交易软件不能牺牲的，因此原生类型是最佳选择。

为了使电子表格尽可能快地运行，我们需要使用固定维度的数组。然而，使用固定维度数组，我们就偏离了传统的面向对象方法。你可能会争辩说，电子表格根本不是面向对象的，并且在可编程性方面存在问题。我同意这种说法，但电子表格非常优雅地解决了一类问题。在金融交易软件中，它们解决了高效管理大量数据的问题。

> **注意** 面向对象的代码具有可维护性和可扩展性。然而，面向对象的代码可能运行缓慢。



