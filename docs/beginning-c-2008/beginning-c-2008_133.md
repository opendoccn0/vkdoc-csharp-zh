# 排版后的内容

此类不具有随机行为，因此可以认为其在逻辑上是正确的。但请不要将逻辑正确且无副作用的行为与没有错误混为一谈。`GetMeAValue()` 的返回值可能仍然是错误的，但至少你可以确定错误不在于此类，而在于实例化该类的代码。使用不可变对象编写代码需要一些时间来适应，因为这是一种不同的编程方式。

让我们看看如何在前一个计算销售税的示例中使用不可变类型。

以下示例演示了如何将命令式编程技术与函数式编程技术相结合，以获得一个一致、无副作用且无并发问题的类型。以下是销售税类型的实现：

```csharp
class SalesTax {
    private readonly double _percentage;

    public SalesTax(double percentage) {
        _percentage = percentage;
    }

    public double Percentage {
        get {
            return _percentage;
        }
    }

    public double CalculateGrandTotal(double itemTotal) {
        return itemTotal + itemTotal * _percentage;
    }
}
```

`SalesTax` 类有一个数据成员 `_percentage`，它是应用于所购商品总价的税率。该数据成员被声明为 `readonly`，从而确保它只能在构造函数中被赋值，且永远不会被修改。该百分比通过 `Percentage` 属性读取。

包含销售税的总价通过 `CalculateGrandTotal()` 计算，这是一个纯函数，因为无论何时调用它，都只会产生一个结果。由于 `_percentage` 是 `readonly` 的，当你执行到 `CalculateGrandTotal()` 时，该数据成员已被赋予一个永不改变的值。

## 操作不可变类型

当你需要进行更改时，该如何处理不可变类型呢？例如，在许多国家，酒店费用包含旅游税和销售税。如果你需要合并两个税率值，这意味着你需要保留旧的方法，同时创建一个新的方法。

当你拥有一个不可变对象并希望使用纯函数方法对其进行操作时，可以从三种技术中选择：类型方法、外部表达式和扩展方法。这三种技术各有优缺点。

使用*类型方法*操作不可变对象，意味着编写一个方法，该方法实例化并返回类型的新实例，且该方法在类型本身中声明。`string` 类型就使用了这种方法。对于 `SalesTax`，我们需要像这样重新定义该类型：

```csharp
class SalesTaxWithMethod {
    private readonly double _percentage;

    public SalesTaxWithMethod(double percentage) {
        _percentage = percentage;
    }

    public double Percentage {
        get {
            return _percentage;
        }
    }

    public double CalculateGrandTotal(double itemTotal) {
        return itemTotal + itemTotal * _percentage;
    }

    public SalesTaxWithMethod AddPercentage(double percentage) {
        return new SalesTaxWithMethod(percentage + _percentage);
    }
}
```

加粗的代码演示了如何将本地的百分比值与作为 `AddPercentage()` 参数指定的销售税百分比值相加。新值作为构造函数参数传递给新实例，然后该实例被返回给 `AddPercentage()` 的调用者。这是一个常规操作，但它被视为纯函数，因为没有任何内容被改变，并且返回了新的状态。

> **注意** 如果你从一个纯函数开始，那么编写依赖该纯函数的其他纯函数会更容易。如果你从一开始就走对了方向，并且不试图强行改变任何东西，函数式编程会更容易。

关于使用类型方法操作不可变对象，请注意以下几点：

- 它很简单，不需要学习任何新的 C# 编程结构。


