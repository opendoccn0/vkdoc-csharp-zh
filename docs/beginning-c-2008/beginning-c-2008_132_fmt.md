# 柯里化（Currying）

简单来说，柯里化是一种定义函数的能力，这些函数包含状态，并用于帮助评估其他函数。为了帮助你理解柯里化，我们将通过两个示例来讲解：一个是学术性的，解释柯里化的细节；另一个是计算销售税的实际示例。

## 学术示例

在早期版本的`C#`中，柯里化函数是可能的，但实现它的代码相当复杂。随着`lambda`表达式的引入，编写柯里化函数变得相当容易。简而言之，柯里化函数在调用者不知情的情况下附加了额外的功能，这也被称为`装饰函数`。

设想一个场景：你想要生成一个被其他文本包围的缓冲区。

你不希望调用者知道装饰缓冲区的细节。你只希望它发生。你可以定义一个如下的`lambda`表达式：`(surrounding, core) => surrounding + "_" + core + "_" + surrounding`。假设该`lambda`表达式已被赋值给变量`expression`，调用者将使用类似于以下的代码：`expression("+++", "hello")`。

```
(surrounding, core) => surrounding + "_" + core + "_" + surrounding
```

`expression`的调用者不知道`expression`是如何构建字符串的，但它知道缓冲区的各个部分。但问题在于：这个表达式并不那么方便，因为你始终需要为`lambda`表达式提供所有参数。在程序运行过程中，第一个参数并不经常变化，因此非常适合将其转换为变量。

■**注意** `lambda`表达式的参数被认为是`硬编码`的，因为它们是字符串缓冲区而非变量。硬编码的参数也可以是数字或任何其他编译到源代码中的值。当同一个值在多个地方使用时，硬编码的参数可能会带来问题。

如果你想更改一个多次使用的值，你需要找到每一个出现的位置，然后修改文本。

你可以将第一个参数转换为一个可以在不同位置引用的变量，如下所示：

```csharp
string surrounding = "+++";
expression(surrounding, "hello");
```

使用参数编写代码并不是问题。然而，现在你需要拖着一个公共参数，这可能会变得非常不方便。你想要构建一个缓冲区，但不想被如何修改缓冲区的细节所困扰。这就是面向对象编程变得流行的原因。面向对象编程让你拖着一个简单的对象引用，该引用知道如何管理自己的细节。

在函数式编程中，方法是柯里化一个函数：你创建一个具有状态的函数，该函数将正确地调用你期望的方法。要创建一个柯里化函数，请使用以下`lambda`表达式：

```csharp
surrounding => core => surrounding + " " + core + " " + surrounding;
```

这个`lambda`表达式看起来有点吓人，但如果你看看它的匿名方法版本，就会发现它相当简单：

```csharp
delegate (string surrounding) {
    return delegate (string core) {
        return surrounding + " " + core + " " + surrounding;
    };
};
```

所以，你是在一个匿名方法内部创建另一个匿名方法，这创建了两层调用，或者说一个更高层次的函数，这正是函数式编程的特点。

当你处理返回`lambda`表达式的`lambda`表达式时，`lambda`表达式的定义可能会有点棘手。柯里化函数的完整声明如下所示：

```csharp
Func<string, Func<string, string>> curry =
    surrounding => core => surrounding + " " + core + " " + surrounding;
```

你传入一个字符串值，并接收一个接受字符串值并返回字符串值的`lambda`表达式。

你可以按如下方式调用柯里化函数：

```csharp
curry("+++")("hello");
```

这种调用柯里化表达式的方式与本节开头展示的 `lambda` 表达式类似，区别在于用一组括号代替了逗号。使用括号是因为你正在调用一个返回函数的函数，而该返回的函数可以再次被调用。

这种方法允许你创建一个可以赋值给变量并在稍后调用的 `lambda` 表达式。因此，你无需再携带第一个参数，因为它已嵌入到第一个方法调用中，如下所示：`Func<string, string> curriedFunction = curry("+++"); curriedFunction("hello");`

`curriedFunction`变量包含状态。当调用此变量时，该方法将生成一个缓冲区，就像本节开头展示的原始 `lambda` 表达式所做的那样。

## 实际示例：计算销售税

学术示例有助于你从技术层面理解某个功能的作用，但它们无法帮助你解决实际问题。因此，让我们来看一个实际问题：计算零售店客户购买的销售税和总金额。在传统方法中，我们首先将销售税的概念设计为一个接口，如下所示：

```csharp
interface ICalculate {
    double SalesTax { get; }
    double Calculate(double total);
}
```

该接口有一个名为`SalesTax`的属性，表示当前的销售税率，以及一个名为`Calculate()`的方法，用于计算将销售税加到购买金额后的总金额。`ICalculate`接口的一个实现可能如下所示：

```csharp
class LocalSalesTax : ICalculate {
    double _salesTax;
    public LocalSalesTax(double amount) {
        _salesTax = amount;
    }
    public double SalesTax {
        get { return _salesTax; }
    }
    public double Calculate(double total) {
        return total + total * SalesTax;
    }
}
```

`LocalSalesTax`的实现有一个构造函数参数，用于定义销售税率。让我们计算一个税率为 16.5% 的国家的销售税：

```csharp
ICalculate country = new LocalSalesTax(0.165);
double amount = 100.0;
Console.WriteLine("I bought (" + amount +
    ") and with tax that is (" + country.Calculate(amount) + ")");
```

这个接口、实现和用法展示了如何使用命令式编程方法编写销售税计算器。

现在，看看使用函数式编程方法执行相同任务的完整实现：

```csharp
Func<double, Func<double, double>> salesTax =
    localSalesTax => totalBought => totalBought + totalBought * localSalesTax;
Func<double, double> country = salesTax(0.165);
double amount = 100.0;
Console.WriteLine("I bought (" + amount +
    ") and with tax that is (" + country(amount) + ")");
```

首先，请注意代码变得多么紧凑。我们从 21 行代码减少到了 8 行代码。函数式代码更紧凑，因为你只解决了任务本身，没有多余的内容。

`salesTax`变量是一个柯里化函数，它根据你传递给内嵌函数的金额来计算销售税。然后，一个名为`country`的变量代表该国家销售税的计算结果。

## 纯函数

支持纯函数的语言允许你定义一个函数，该函数接收所有必要的数据，然后将答案返回给调用者。如前所述，纯函数可以实现无副作用编程。

同样，面向对象编程技术会产生带有副作用的代码。这是必然的，因为在面向对象编程中，你应该隐藏实现细节，不暴露对象的状态。

副作用会使你的代码表现出`随机行为`，这意味着你面对相同的情况，却可能得到多种不同的未来结果。通常，随机行为是不好的，因为它会导致不准确性。

考虑以下基本的加法运算：

`2 + 2 = 4`

这不是随机的。无论何时将 2 与另一个 2 相加，你都会得到 4。你永远不可能得到其他答案。你输入数据，转动曲柄，就会得到一个可预测的答案。想象一下，如果明天 2 加 2 等于 20，将会造成怎样的混乱。

以下代码就是这种混乱的一个例子，因为`GetMeAValue()`的调用者不知道会发生什么：


```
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

`GetMeAValue()` 的调用者面临一个问题，因为它会输出两种不同的答案，或者说两种不同的未来。第一种未来是一个有效答案，但第二种未来是一个异常。调用者无法控制得到哪种未来，因此代码表现出随机行为。这是一个副作用编码的例子，因为要使代码工作，必须提前调用 `Initialize()` 方法。然而，`GetMeAValue()` 的调用者并不知道要调用 `Initialize()`，因为没有强制要求这样做的指令。

简单来说，无副作用代码是一个通过一组参数获取所有数据，并将修改结果返回给调用者的函数。该函数本身不存储任何修改。例如，考虑以下代码：

```
(val1, val2) => val1 + val2
```

这段代码是无副作用且非随机的，因为返回的状态仅取决于传递给它的参数。如果参数相同，结果也相同。

现在考虑这个例子：

```
(val) => { val.DoSomething(); return val.GetMeAValue(); }
```

这不是一个纯函数，因为它调用了 `DoSomething()`，这可能会改变外部函数的状态，从而可能造成某些操作具有多种未来结果的情况。`DoSomething()` 在 lambda 表达式的上下文中可能不会表现出随机行为，但它可能会间接地这样做。

## 使用不可变类型

要编写无副作用的命令式代码，你可以使用`不可变对象`。事实上，你在本书中已经使用过一种不可变类型：`string`。`string` 是不可变的，因为一旦赋值，你就无法更改它。使用不可变类型可以解决许多问题，包括并发、一致性需求和副作用。然而，不可变对象也有缺点，它们确实需要更多资源，并且根据代码的不同，可能会降低整体性能。

以下代码是 `ClassWithSideEffects` 的重写形式，使其变为不可变：

```
class ClassWithNoSideEffects {
    private readonly string _value;
    public ClassWithNoSideEffects(string value) {
        _value = value;
    }
    public string GetMeAValue() {
        return _value;
    }
}
```

你之前还没有遇到过这个加粗的关键字 `readonly`。当 `readonly` 应用于类中的变量时，意味着该变量只能在变量初始化器或构造函数中被赋值。但从那以后，它就永远不能被修改了。以下代码将 `readonly` 字段初始化为变量初始化器：

```
class MyClass {
    readonly int value = 10;
}
```

`ClassWithNoSideEffects` 没有副作用，因为 `GetMeAValue()` 返回的答案始终相同：即构造类时赋予该类的值。不需要初始化，因为实例化类就初始化了对象。将初始化与实例化结合起来意味着，每当你需要一个对象实例时，你就同时对其进行了初始化。
