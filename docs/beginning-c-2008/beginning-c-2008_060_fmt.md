# 理念与接口

理念本身是解决特定问题或暗示如何解决特定问题的设计方案。当理念转化为源代码时，它就变成了强制实现采用特定形态的蓝图。经过编码的理念就是 `C#` 接口，它们本身无法执行。从编程角度来看，接口就像抽象基类——你可以引用接口，但不能实例化接口。要让理念发挥作用，你需要编写实现，或者说实现一个接口。

## 实现接口

以下是 C# 接口的一个示例：

```csharp
interface IExample { }
```

关键字 `interface` 与标识符 `IExample` 相关联，从语法角度看，其用法与 `class` 关键字类似。你可以将 `public` 作用域与接口关联。接口包含决定实现该接口的类行为的方法和属性。请考虑以下定义了一个包含单个方法和单个属性的接口的源代码：

```csharp
interface IExample {
    void Method();
    int Property { get; set; }
}
```

在标识符后的花括号之间，接口可以定义方法和属性。这些方法和属性在标识符后没有花括号，因为你只定义了将由类实现的方法或属性的签名。这就像定义抽象基类的抽象方法。

以下代码是对所定义接口的基本实现：

```csharp
class ExampleImplementation : IExample {
    public void Method() {
    }

    public int Property {
        get {
        }
        set {
        }
    }
}
```

`ExampleImplementation` 使用继承实现了 `IExample` 接口，就像上一章介绍的抽象基类示例一样。

> **注意**：C# 和 CLR 采用单继承模型，即一个类只能继承一个类。但一个 C# 类可以实现任意数量的接口。如果一个类同时继承另一个类和接口，则类名是冒号后的第一个标识符。使用其他形式将产生编译器错误。

实现接口时，接口的所有方法和属性都必须在类中实现。如果未全部实现，则在编译源代码时，编译器会报错缺少方法或属性，并认为实现不完整。

由于使用了继承，你可以将 `IExample` 视为一个没有实现的基类。以下代码说明了如何实例化实现并将实例分配给接口：

```csharp
IExample cls = new ExampleImplementation();
cls.Method();
```

## 理解向下转换

在示例中，类 `ExampleImplementation` 被实例化并分配给类型为 `IExample` 的变量 `cls`。这种实例化和赋值是从派生类到基类的*向下转换*，更准确地说，是到*基类型*的转换。向下转换是指将类型从继承链中的子类类型（例如 `ExampleImplementation`）转换为继承链中的基类（例如 `IExample`）。自动向下转换之所以有效，是因为 `ExampleImplementation` 可以表示为 `IExample` 类型。可以这样理解：“我正在实例化 `ExampleImplementation`，并将该实例分配给继承层次结构中的 `IExample` 类型。”当调用 `cls.Method()` 方法时，调用者实际上是在调用 `ExampleImplementation.Method()`，尽管调用者并不知道这一点，因为它使用的是基类型 `IExample`。

## 接口的用途

定义接口及其相关实现的机制很简单，但为什么要这样做呢？为了解释这一点，我将用一个现实生活中的类比来说明。

假设你和你的伴侣要去一家餐厅享受一顿精致的晚餐。你可以把服务员看作一个理念，但实现是一个真人。当你坐下时，服务员可能会介绍自己的名字，但你会用这个名字吗？大多数人不会。你真正关心的只是服务员能否完成其职责范围。你希望他态度友好，并且能及时、专业地完成工作。直白地说，你可能根本不在乎服务员的小狗是否被卡车撞了。

这正是接口和实现的意义所在。接口定义了一个角色，其中包含实现应该完成的任务。你不在乎实现是否能做更多事情，也不在乎实现是否“今天心情不好”。你只关心实现是否完成了接口规定它应该做的事情。

这样，你就实现了理念与接口的解耦，就像在餐厅里，你不在乎为你服务的是汤姆、迪克、玛丽还是简。这是接口和实现的一个重要方面——实现是可替换的，你希望能够用一种实现替换另一种实现。

当你使用接口和实现接口的类型时，你就是在编写面向组件的软件。组件和继承是两种不同的面向对象技术。你使用继承来实现接口，但组件的目的是让理念成为现实。

## 理解继承与组件如何协同工作

继承是定义基类的行为，这些基类的功能可能被重写或重载，如前一章所述。组件则定义了像拼图碎片一样组合在一起的子系统。组件背后的理念是能够关联两个接口实例，使它们在不了解对方的情况下协同工作。

为了感受使用类的继承与使用接口和类的组件之间的区别，我们将看一个经典的继承示例，以及该示例如何转化为组件。

### 使用形状、矩形和正方形说明继承

最常用的继承示例之一涉及形状以及如何计算形状的面积。这种继承的起点是一个抽象基类，它包含一个属性和一个方法，用于表示单一维度及其相关面积。例如，以下是一个合适的抽象基类定义：

```csharp
abstract class Shape {
    public abstract double CalculateArea();
}
```

方法 `CalculateArea()` 用于计算形状的面积。它被声明为 `abstract`，必须由派生类实现。

首先，我们定义代表正方形形状的 `Square`：

```csharp
class Square : Shape {
    double _width;

    public double Width {
        get {
            return _width;
        }
        set {
            _width = value;
        }
    }

    public override double CalculateArea() {
        return Width * Width;
    }
}
```

正方形只有一个维度 `Width`，它代表特定形状的宽度。对于正方形来说，宽度指的是四条边中的一条。我们实现了 `CalculateArea()` 方法，该方法通过将 `Width` 属性自乘来计算正方形的表面积。

矩形是正方形的一种形式，因此 `Rectangle` 派生自 `Square`：

```csharp
class Rectangle : Square {
    double _length;

    public double Length {
        get {
            return _length;
        }
        set {
            _length = value;
        }
    }

    public new double CalculateArea() {
        return Width * _length;
    }
}
```

`Rectangle` 无法用单一维度来描述，因此我们需要添加属性 `Length`。在 `Rectangle.CalculateArea()` 方法的实现中，计算面积时用长度乘以宽度。

请仔细观察 `CalculateArea()` 的声明方式。在 `Rectangle` 的情况下，`CalculateArea()` 使用 `new` 关键字而不是 `override`，是因为你想要强制执行*计算一致性*。计算一致性是指，当你对某个类型执行特定计算时，始终得到该类型预期的结果，而不是其他类型的结果。

因此，假设你实例化 `Rectangle`，然后向下转型为 `Square`。当你调用 `CalculateArea` 时，你希望它像计算正方形一样计算，而不是像计算矩形一样。因此，通过在 `Rectangle.CalculateArea()` 方法中添加 `new` 关键字，正方形按正方形计算，矩形按矩形计算。

但这会带来一个后果。假设 `Rectangle` 被向下转型为 `Shape`。在调用 `CalculateArea` 时，继承关系被声明，因此计算的是正方形的面积，这是不正确的。

因此，看起来使用 `new` 是不正确的，应该使用 `override`。所以使用 `override` 解决了 `Shape.CalculateArea` 的问题，但当矩形被转换为正方形时，面积代表的是矩形而不是正方形。你陷入了一种无法两全的境地。

为了说明这些差异，假设使用 `new`，请看以下源代码，它计算 `Rectangle` 的面积：

```
Rectangle cls = new Rectangle();
cls.Width = 20;
cls.Length = 30;
double area = cls.CalculateArea();
```



# 继承与接口

在前一个例子中，`Rectangle`被实例化，属性`Width`和`Length`被赋值为20和30。当调用`CalculateArea()`方法时，面积被赋值给变量`area`。

这段源代码符合预期：它实例化了一个矩形，分配了尺寸，并计算了面积。但`Rectangle`类型也可以被视为`Square`类型。考虑以下修改后的代码，它将一个`Rectangle`创建为`Square`：

```csharp
Rectangle rectangle = new Rectangle();
rectangle.Width = 20;
rectangle.Length = 30;
Square square = rectangle;
double area = square.CalculateArea();
Console.WriteLine("Square Area is " + square.CalculateArea() +
" Rectangle Area is " + rectangle.CalculateArea());
```

在这个例子中，变量`rectangle`的类型是`Rectangle`。矩形的尺寸被赋值。然后矩形被转换为正方形，并赋值给变量`square`。

关键字`new`将面积定义为400，这是正确的——当我们询问正方形的尺寸时，我们得到宽度为20。

如果我们使用关键字`override`并将类型转换为`Square`呢？宽度仍然是20，但面积将是600。如果我们编写测试来测试正方形的面积计算，我们会得到失败的结果。

这个形状示例表明，即使你认为正方形类似于矩形，你也不能让一个从另一个派生而不遇到麻烦。`Shape`应该是一个接口，而不是一个基类。`Square`和`Rectangle`都应该实现`Shape`接口。这样，我们就能获得一致的行为。以下是解决方案：

```csharp
interface IShape {
    double CalculateArea();
}

class Square : IShape {
    double _width;
    public double Width {
        set {
            _width = value;
        }
        get {
            return _width;
        }
    }

    public double CalculateArea() {
        return _width * _width;
    }
}

class Rectangle : Square, IShape {
    double _height;
    public double Height {
        set {
            _height = value;
        }
        get {
            return _height;
        }
    }

    public new double CalculateArea() {
        return Width * _height;
    }
}
```

这种对继承的修改，同时使用了接口和类，将产生一致的`CalculateArea`行为，无论`Rectangle`的实例如何被转换。以下是我们可执行的代码，用于验证不存在一致性问题：

```csharp
Rectangle rectangle = new Rectangle();
rectangle.Height = 30;
rectangle.Width = 20;
Square square = rectangle;
IShape shapeCastFromRectangle = rectangle;
IShape shapeCastFromSquare = square;
Console.WriteLine("Area Rectangle (" + rectangle.CalculateArea() +
") Area Square (" + square.CalculateArea() +
") Area from Rectangle cast (" +
shapeCastFromRectangle.CalculateArea() +
") Area from Square cast (" +
shapeCastFromSquare.CalculateArea() + ")");
```

本章后续部分将解释本示例中使用的所有技术。

> **注意** 该示例说明，通过使用继承，你可以向下转换类型并获得相应的行为。但这只有在正确设计继承层次结构时才有效。你需要理解，行为取决于继承树中的具体类型。如果不小心，可能会产生一些奇怪的副作用。C#允许你显式定义每个方法的功能，这有助于仔细思考每个方法应该做什么。

# 使用组件

实现形状的另一种方法是使用组件。组件要求我们定义一个概念，然后定义该概念的实现。设计和实现组件与设计和实现继承树不同。使用继承时，你需要考虑类型转换、基类功能以及如何重写或重载方法或属性。（*类型转换*是指使用或不使用显式转换运算符将类型转换为特定类型。）使用组件时，你需要从概念的角度思考，以及如何将它们实现为接口。

在了解了`Shape`、`Rectangle`和`Square`的实现后，有人可能会定义如下接口（名为`IShape`）：

```csharp
interface IShape {
    double CalculateArea();
    double Width { get; set; }
}
```

对于`IShape`声明，开发者甚至可能添加一个`Length`属性，但`IShape`接口的整体概念是错误的。当你想到形状时，你会想到长度和宽度吗？可能不会。相反，你会想到面积、周长以及其他所有形状共有的特征。长度和宽度并非所有形状共有的。圆形有半径和直径；三角形有底边宽度、高度和顶点偏移。关键在于，形状的概念并非矩形或正方形的概念。

将概念正确定义为接口的方式如下：

```csharp
interface IShape {
    double CalculateArea();
}

interface ISquare : IShape {
    double Width { get; set; }
}

interface IRectangle : IShape {
    double Width { get; set; }
    double Length { get; set; }
}
```

这段代码包含三个接口：`IShape`（定义形状）、`IRectangle`（定义矩形）和`ISquare`（定义正方形）。`IRectangle`和`ISquare`接口继承自`IShape`接口，表明`IRectangle`和`ISquare`也是一种`IShape`。`ISquare`接口与`IRectangle`接口是分开的，因为正方形不是矩形，尽管它们看起来可能相似（正方形是矩形，但矩形不一定是正方形）。

正方形和矩形接口的分离说明，在设计接口时，你需要关注接口的特定行为，而不是通用行为——通用行为在设计类时已经处理好了。你对现实生活经验的建模在实现中定义，如下例所示：

```csharp
class SquareImpl : ISquare, IRectangle { }
class RectangleImpl : IRectangle { }
```

`SquareImpl`类实现了`ISquare`和`IRectangle`的行为，并对现实生活进行建模，其中正方形也是矩形。而`RectangleImpl`仅实现`IRectangle`的行为，说明矩形只能是矩形，而不能是正方形。

现在，你无法编写导致实现产生不一致结果的代码。例如，以下代码是不可能的：

```csharp
IRectangle rectangle = new RectangleImpl();
ISquare square = (ISquare)rectangle;
```

但以下代码是可能的：

```csharp
IRectangle rectangle = new SquareImpl();
ISquare square = (ISquare)rectangle;
```

> **注意** 在定义概念时，最终得到的接口可被视为实现可能具备的行为特征。一个实现完全可能拥有多种行为特征。例如，一个实现可以同时既是正方形又是矩形。就餐厅而言，服务员是有爱好、情感和欲望的人，尽管你并不知道这些其他方面，因为你只看到他们在履行工作职责。

以下接口继承是一个可能的优化示例：

```csharp
interface ISquare : IShape {
    double Width { get; set; }
}

interface IRectangle : ISquare {
    double Length { get; set; }
}
```

或者，也可以将`ISquare`设计为`IRectangle`的派生接口，这取决于你对“正方形是矩形”这一概念的理解深度。



```
interface ISquare : IRectangle {
}

interface IRectangle : IShape {
    double Width { get; set; }
    double Length { get; set; }
}
```

然而，这并不是一个好主意，因为在接口层面，你暗示了正方形和矩形之间存在关联。它们在实现层面可能存在关联，但也可能不存在。例如，假设你正在创建一个兼具矩形和三角形特征的超级形状。在创建接口之间的关联时，你暗示了该超级形状（取决于所使用的接口继承方式）必须具有正方形的特征，即使它可能并不具备。因此，当你在接口中使用继承时，将 `IShape` 作为 `IRectangle` 和 `ISquare` 的基接口是可以接受的，但在 `IRectangle` 和 `ISquare` 之间建立关联则不可取。请记住，实现可以创建这种关联，而类型转换可以提取这种关联。

现在你已经了解了继承与组件之间的区别，我们可以开始着手开发税务应用程序了。在完成这个示例的过程中，你将学习实现接口的细节。

## 实现税务计算引擎

到目前为止，我们已经讨论了一些基本的税务概念、税务应用程序的功能，以及继承、接口和组件的理论。现在，我们准备实现税务计算引擎。首选的方法是先设计核心思想，然后再创建其他部分或依赖项。

### 定义接口

将所有内容整合起来，从税务计算引擎开始，我们可以创建以下接口结构：

```csharp
public interface ITaxEngine {
    double CalculateTaxToPay(ITaxAccount account);
    ITaxDeduction CreateDeduction(double amount);
    ITaxIncome CreateIncome(double amount);
    ITaxAccount CreateTaxAccount();
}

public interface ITaxAccount {
    void AddDeduction(ITaxDeduction deduction);
    void AddIncome(ITaxIncome income);
    double GetTaxRate(double income);
    ITaxDeduction[] Deductions { get; }
    ITaxIncome[] Income { get; }
}

public interface ITaxIncome {
    double RealAmount { get; }
    double TaxableAmount { get; }
}

public interface ITaxDeduction {
    double Amount { get; }
}
```

该结构包含四个接口：`ITaxIncome`、`ITaxDeduction`、`ITaxEngine` 和 `ITaxAccount`。`ITaxIncome` 和 `ITaxDeduction` 是纯行为型接口。纯行为型意味着该接口只做一件事，但它可能与其他接口结合实现。`ITaxEngine` 和 `ITaxAccount` 是行为功能型接口。行为功能型意味着这些接口通常单独实现，并且通常不与其他接口一起实现。

> **注意** 一般来说，用于定义类型的命名约定是不言自明的。在定义类时，我使用像 `TaxEngine` 和 `BaseTaxEngine` 这样的名称。但在定义接口时，我使用以大写字母 I 为前缀的标识符，例如 `ICanadaEngine` 和 `ITaxEngine`。大写字母 I 是用于标识接口的常见约定。你应该使用这种表示法，以便与其他 .NET 代码保持一致。

例如，你可能实现一个瑞士税务系统，其中包含两个类，定义如下：

```csharp
class SwissTaxEngine : ITaxEngine { }
class SwissTaxAccount : ITaxAccount { }
```

如果你希望实现一个美国税务系统，这两个类将定义如下：

```csharp
class AmericanTaxEngine : ITaxEngine { }
class AmericanTaxAccount : ITaxAccount { }
```

无论是美国税务系统还是瑞士税务系统的用户，都不会知道这些税务系统的具体细节。最初，用户需要确定他们希望使用哪个税务系统。这个决定是通过一种称为工厂的东西做出的，这将在接下来的“使用工厂抽象化实例化”部分中解释。

### 实现基类税务计算引擎

当你定义接口时，还需要实现它们。在大多数情况下，你将创建一个提供一定默认功能的抽象基类。抽象基类的作用与前一章中提到的相同：提供一定量的基本功能。

就税务计算引擎而言，我们需要实现 `ITaxEngine` 接口，并为某些方法提供默认实现，并为派生类需要在其他方法中实现的某些抽象方法提供定义。以下是完整的基类实现：

```csharp
public abstract class BaseTaxEngine : ITaxEngine {
    protected double _calculatedTaxable;

    public BaseTaxEngine() { }

    public virtual double CalculateTaxToPay(ITaxAccount account) {
        _calculatedTaxable = 0.0;
        foreach (ITaxIncome income in account.Income) {
            if (income != null) {
                _calculatedTaxable += income.TaxableAmount;
            }
        }
        foreach (ITaxDeduction deduction in account.Deductions) {
            if (deduction != null) {
                _calculatedTaxable -= deduction.Amount;
            }
        }
        return account.GetTaxRate(_calculatedTaxable) * _calculatedTaxable;
    }

    public virtual ITaxDeduction CreateDeduction(double amount) {
        return new TaxDeduction(amount);
    }

    public virtual ITaxIncome CreateIncome(double amount) {
        return new TaxIncome(amount, 1.0);
    }

    public abstract ITaxAccount CreateTaxAccount();
}
```

基类必须实现所有接口方法，无论该方法是否有实现。`CalculateTaxToPay()`、`CreateDeduction()` 和 `CreateIncome()` 方法有实现。`CreateTaxAccount()` 方法没有实现，并被声明为 `abstract`。有实现的方法都关联了 `virtual` 关键字，这表明任何从 `BaseTaxEngine` 派生的类，如果不喜欢默认功能，都可以重写该功能。

在 `CalculateTaxToPay()` 的实现中，收入（`account.Income`）金额被相加，并从收入中减去扣除额（`account.Deductions`）。得到的总额被用作查询金额（`account.GetTaxRate()`），以检索用于计算应付税款的实际税率。

> **注意** `CalculateTaxToPay()` 的实现是一个共享功能，这意味着没有任何代码可以特定于某个派生类型。所有计算和数据操作都是针对接口执行的，这使得泛化操作成为可能。每当你实现基类方法或共享代码片段时，应尽量保持源代码与派生类无关。

#### 重写以实现专用功能

在基类实现中，数据成员 `_calculatedTaxable` 被声明为 `protected`。正如你在前一章中学到的，这意味着 `_calculatedTaxable` 可以在派生类中进行操作。但是，如果你查看该数据成员的使用方式，会发现只有 `CalculateTaxToPay()` 会为其赋值。该数据成员的用途是在不提供操作确切细节的情况下，提供关于 `CalculateTaxToPay()` 操作的信息。
```