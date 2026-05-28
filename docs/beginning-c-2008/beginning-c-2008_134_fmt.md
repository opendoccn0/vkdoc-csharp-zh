# 排版后的文档

- 它需要更改基础类型，如果你已经发布了生产版本，这意味着要更改类型。然而，由于类型是不可变的，旧逻辑保持不变。
- 它稍微有些不安全，因为正如你在第 8 章中看到的，与类型关联的方法可以修改同一类型另一个实例的私有数据成员。在`SalesTax`示例中，这不是问题，因为我们使用了`readonly`关键字——如果我们没有使用，它可能会成为问题。

通过`外部表达式`进行修改和操作，意味着使用另一个类型上的方法或 lambda 表达式。以下 lambda 表达式可用于将两个销售税相加：

```csharp
(salesTax, percentage) => new SalesTax(percentage + salesTax.Percentage)
```

使用`外部表达式`来操作不可变对象是最简单且侵入性最小的方法。你不需要更改基础类型。然而，使用`外部表达式`也是最笨拙的方法，因为它要求你了解`外部表达式`。如果你不了解，那么你很可能会重复造轮子。

使用`扩展方法`来操作不可变对象是我最喜欢的方法，因为它结合了在类型上定义的方法的优点和`外部表达式`的非侵入性，并且没有其他方法的任何缺点。在这种上下文中，通过使用`扩展方法`，你可以以一种创建新不可变对象的方式来操作不可变对象。

通过使用`扩展方法`，我们可以定义一个`外部表达式`，但由于`扩展方法`的声明，它使得我们声明的方法看起来像是在类型上定义的。

对于`SalesTax`，`扩展方法`将声明如下：

```csharp
static class ClassExtension {
    public static SalesTax AddPercentage(this SalesTax cls, double percentage) {
        return new SalesTax(cls.Percentage + percentage);
    }
}
```

实现代码看起来像 lambda 表达式，但方法签名看起来像类型方法。

一般来说，当你使用不可变类型创建纯函数时，最好使用`扩展方法`。

## 函数求值

不可变对象和纯函数很有用，但它们要求你以某种特定方式编程。在某些情况下，你可能无法编写不可变对象。那么你可能会编写带有副作用的代码，并希望一切顺利。但还有另一种方法，它涉及函数求值的方式。

无需深入探讨函数求值的详细理论。基本上，你只是想创建一种情况，无论你如何求值一个表达式，你总是得到相同的答案。在命令式语言中实现这一点并不容易，除非该命令式语言内置了辅助技术。例如，命令式语言可以内置的一种技术是函数柯里化。

首先，让我们看一些带有副作用的代码：

```csharp
class ClassWithSideEffects {
    public ClassWithSideEffects() {
        _isInitialized = false;
    }

    bool _isInitialized;
    string _value;

    public void Initialize(string value) {
        _isInitialized = true;
        _value = value;
    }

    public string GetMeAValue() {
        if (_isInitialized) {
            return _value;
        }
        throw new NullReferenceException("Not initialized");
    }
}
```

加粗的代码需要修复。我将演示的方法是使用柯里化函数进行`惰性求值`。`惰性求值`是指结果在你需要时才计算，并且在结果计算之前，调用的状态被存储起来。以下是完整的解决方案：

```csharp
delegate void LazyInitialization();

class ClassWithoutSideEffects {
    string _value;

    public ClassWithoutSideEffects(Func<string> remoteInitialize) {
        Initialize = delegate() {
            this._value = remoteInitialize();
            Initialize = delegate() { };
        };
    }

    protected LazyInitialization Initialize;

    public string GetMeAValue() {
        Initialize();
        return _value;
    }
}
```

首先，注意`Initialize`的声明：

```csharp
protected LazyInitialization Initialize;
```

`Initialize`的声明很巧妙，它看起来和感觉上都像原始方法`Initialize()`，尽管没有参数。`Initialize`的声明就像一个数据成员。巧妙之处在于这个数据成员是一个委托的声明，因此它的行为就像实际声明的`Initialize()`方法。

`惰性`声明`Initialize`背后的思想是只在需要时才调用它，并且绝不提前调用。这意味着我们不需要提前声明`_value`应该是什么，但我们需要能够在需要时检索该值。

这种方法类似于技术支持人员对用户说：“按照说明操作，如果遇到问题，给我打电话。”“给我打电话”是一种`惰性求值`，它在需要时要求进一步的信息检索。

在这种情况下，“进一步的信息检索”是一个柯里化函数，它在稍后的某个时间被调用。初始化状态应该只执行一次，而不是之后再次执行。因此，`惰性求值`必须能够在稍后时间更新自身。这种求值方法通过`ClassWithoutSideEffects`构造函数中的匿名方法声明来实现：

```csharp
public ClassWithoutSideEffects(Func<string> remoteInitialize) {
    Initialize = delegate() {
        this._value = remoteInitialize();
        Initialize = delegate() { };
    };
}
```

这段代码将柯里化函数`remoteInitialize`传递给构造函数。柯里化函数是匿名方法的一部分，当调用时，它会调用柯里化函数并检索初始化状态。当状态被检索后，它被赋值给`_value`，并且数据成员`Initialize`被重新赋值为一个什么都不做的匿名方法。

巧妙之处在于重新赋值`Initialize`。这样做允许我们随意调用`Initialize`，尽管状态只会被初始化一次。因此，在方法`GetMeAValue()`中，决策被替换为对`Initialize`的调用，如下所示：

```csharp
public string GetMeAValue() {
    Initialize();
    return _value;
}
```

在`GetMeAValue()`的新实现中，`Initialize`总是被调用，并且总是返回一个值。由于我们需要在实例化类型时定义一个`惰性`初始化函数，因此我们拥有了尽可能无副作用的代码。

为了完成这个解决方案，我们使用以下代码来创建新定义的无副作用类：

```csharp
Func<string, Func<string>> lazyString = (stringToRetrieve) => () => {
    return stringToRetrieve;
};

ClassWithoutSideEffects cls = new ClassWithoutSideEffects(lazyString("hello"));
Console.WriteLine("Value (" + cls.GetMeAValue() + ")");
```

`lazyString`的声明是柯里化函数。该函数用于临时存储对字符串缓冲区的引用。然而，柯里化函数不必仅用于此目的。例如，柯里化函数可以包含对需要创建的数据库连接的引用。

无论如何，柯里化函数被传递给`ClassWithoutSideEffects`的构造函数，然后调用`GetMeAValue()`将调用`惰性`实例化并返回初始化状态。

## 递归

你已经看到了如何使用`foreach`关键字来迭代集合。函数式语言不进行迭代，而是使用`递归`来实现此目的。

假设我们要从零计数到某个特定数字。实现此目的的 lambda 表达式如下：

```markdown
delegate void Counter(int iterations);

Counter RecursiveCount = (iterations) => {
    if (iterations > 0) {
        RecursiveCount(iterations - 1);
    }
    Console.WriteLine("Curr count( " + iterations + ")");
};

RecursiveCount(10);
```

在源代码中，我们定义了一个委托，该委托声明了`Counter()`方法，而该方法又有一个名为`iterations`的单一参数。使用`iterations`参数，我们计算递归必须发生的次数。在 `lambda` 表达式的实现中，调用了变量`RecursiveCount`（即被赋值的 `lambda` 表达式）来发起递归。然而，这种递归解决方案无法编译，也无法运行。但期望这种方法能够工作是有道理的。那么问题出在哪里呢？

为了让递归在 `lambda` 表达式中工作，代码变得复杂得多。这种方法在两篇博客文章中讨论过：Wesner Moise 的文章位于`http://wesnerm.blogs.com/net_undocumented/2007/03/anonymous_recur.html`，以及 MSDN 文章位于`http://blogs.msdn.com/madst/archive/2007/05/11/recursive-lambda-expressions.aspx`。如果你花点时间阅读其中任何一篇文章，你会很快意识到，让递归在 `lambda` 表达式中工作是极其复杂的。那么为什么要这样做呢？令人惊讶的答案是，你不应该这样做，因为它需要对 `lambda` 表达式的细节有太多了解。

以下是一个使用匿名委托实现递归的更简单方法的示例，尽管它不是一个优雅的方法：

```
delegate void Counter(Counter counter, int value);

class Program {

    static void Main( string[] args) {

        Counter counter = delegate(Counter paramCounter, int iterations) {

            if (iterations > 0) {

                paramCounter(paramCounter, iterations - 1);

            }

            Console.WriteLine("Curr count( " + iterations + ")");

        };

        counter(counter, 10);

    }

}
```

在调用委托时，你需要传入将被递归调用的委托（`counter(counter...)`）。这个双重步骤可能会引入错误和不规则性。

## 需要记住的重要内容

在本章中，你学习了函数式编程的基本知识。以下是需要记住的关键点：

- 学习函数式编程并不比第一次学习面向对象编程更复杂。

- 函数式编程解决了编写无副作用代码的问题，并且可以在多线程上下文中高效使用。

- 函数式语言的四个特性是`高阶函数`、`纯函数`、`递归`和`函数求值`。

- 当你实现高阶函数时，你可以柯里化一个函数。柯里化是函数返回函数的能力。使用柯里化，你可以定义实现惰性求值的函数，因为它们持有将在稍后求值的状态。

- 纯函数注意不改变状态，从而避免产生副作用。副作用使得随机行为可能存在于方法或状态中，从而可能引入错误。

- 递归是不使用`for`循环进行迭代的能力。对于 C# 3.0，递归和 `lambda` 表达式过于复杂，应避免使用。

- 函数求值是在稍后时间对状态进行求值，用于惰性求值。惰性求值让你专注于逻辑，而不必担心是否已分配所有状态。

## 一些供你练习的内容

如果你想尝试函数式编程，请完成以下两个练习：

1. 重写“函数求值”部分中介绍的`ClassWithoutSideEffects`类，以使用现成的基础设施。你应该让`ClassWithoutSideEffects`继承另一个提供初始化功能的类。

2. 编写一个柯里化的销售税函数，该函数能够添加多个销售税值。