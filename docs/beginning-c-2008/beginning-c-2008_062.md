# 实现税务计算引擎和税务账户

实现加拿大税务引擎意味着从`BaseTaxEngine`派生一个类，并实现`CreateTaxAccount()`方法。加拿大税务引擎的实现需要创建一个新的命名空间。一个合适的名称是`LibTax.Canada`。代码不会显示命名空间细节，因为它们是隐含的。

实现如下：

```
internal class TaxEngine : BaseTaxEngine {
    public override ITaxAccount CreateTaxAccount() {
        return new TaxAccount();
    }
}
```

在`CreateTaxAccount()`方法的实现中，实例化了`TaxAccount`类。`TaxAccount`是一个派生自`BaseTaxAccount`的类，因此实现了`ITaxAccount`接口。`TaxAccount`的实现如下：

```
internal class TaxAccount : BaseTaxAccount {
    Province _province;
    int _year;

    public TaxAccount() {
    }

    public override double GetTaxRate(double income) {
        if (_year == 2007) {
            if (_province == Province.Ontario) {
                return OntarioTax2007.TaxRate(income);
            }
        }
        throw new NotSupportedException("Year " + _year + " Province " +
            _province + " not supported");
    }
}
```

`GetTaxRate()`方法的目的是返回给定金额的适用税率。在加拿大，税率取决于你居住的省份和年份。`GetTaxRate()`中的计算能够计算 2007 年安大略省的税款。

然而，存在一个问题——涉及数据成员`_province`和`_year`。这些数据成员在`GetTaxRate()`计算中被使用，但它们没有被赋值。

## 当接口无法赋值时进行状态赋值

加拿大税务账户的问题是一个常见问题，你会在许多情况下遇到。问题的本质是需要分配特定于实现的状态——而不违反通用接口的意图。

为了说明这个问题，假设`GetTaxRate()`方法将包含对省份和年份的引用。重写的`ITaxAccount`接口如下：

```
public interface ITaxAccount {
    void AddDeduction(ITaxDeduction deduction);
    void AddIncome(ITaxIncome income);
    double GetTaxRate(double income, Province province, int year);
    ITaxDeduction[] Deductions { get; }
    ITaxIncome[] Income { get; }
}
```

加粗的代码说明了用于计算加拿大税款的附加参数。但这是一个好的解决方案吗？不，这是一个特别糟糕的解决方案。这些参数特定于某个实现，特别是特定于加拿大实现。

参数`year`可能是合理的，因为大多数国家确实有依赖于年份的特定税率和实现。然而，参数`province`没有理由。想象一下尝试实现英国税务系统，却需要指定一个省份，而英国并不在地方层面征收所得税。

一个解决方案可能是重新定义接口如下：

```
public class Specifics {
    public Province CanadianProvince;
    public State AmericanState;
}

public interface ITaxAccount {
    void AddDeduction(ITaxDeduction deduction);
    void AddIncome(ITaxIncome income);
    double GetTaxRate(double income, int year, Specifics specifics);
    ITaxDeduction[] Deductions { get; }
    ITaxIncome[] Income { get; }
}
```

这个新实现有一个`specifics`参数，其类型为`Specifics`。`Specifics`的目的是定义一个类，该类包含确定正确税率所需的各种信息。然而，`Specifics`方法是错误的，原因如下：

- 它需要了解实现，这在接口的情况下是一个坏主意。这就像去餐馆说想要一个金发女服务员。



- 即使类型 `Specifics` 是可接受的，你也会根据已实现的税务系统数量来添加或删除数据成员。这是一个糟糕的想法，会引入维护问题。

- 提出的解决方案不可接受。此外，仍然存在一个问题——确定使用哪种税率。

## 用 `Specifics` 实现想法

为了实现一个解决方案，我们首先从修复 `TaxAccount` 类开始。修改后的版本将包含某种功能，其数据成员引用年份和省份。以下是 `TaxAccount` 修改后且正确的实现：

```csharp
internal class TaxAccount : BaseTaxAccount {
    Province _province;
    int _year;

    public TaxAccount(Province province, int year) {
        _province = province;
        _year = year;
    }

    public override double GetTaxRate(double income) {
        if (_year == 2007) {
            if (_province == Province.Ontario) {
                return OntarioTax2007.TaxRate(income);
            }
        }
        throw new NotSupportedException("Year " + _year + " Province " +
            _province + " not supported");
    }
}
```

修复方法是添加一个以省份和年份为参数的构造函数。这种修复方式很常见，即不改变接口，而是改变实现的实例化方式。请记住，当你实例化一个特定的实现时，你知道需要什么功能，因此可以提供额外的参数。一旦你处于接口层面，就应该只使用通用概念。

现在需要修复 `TaxEngine` 类。`TaxEngine` 负责实例化 `TaxAccount`，因此要实例化一个加拿大 `TaxAccount`，`TaxEngine` 需要额外的参数，如下所示：

```csharp
internal class TaxEngine : BaseTaxEngine {
    public override ITaxAccount CreateTaxAccount() {
        return new TaxAccount(Province.Ontario, 2007);
    }
}
```

在 `CreateTaxAccount()` 的实现中，假设了省份为安大略省，年份为 2007 年。因此，每当实例化 `TaxEngine` 时，你需要确保该人员位于安大略省且为 2007 年纳税。这个实现没有解决任何问题，并且回避了如何处理在不列颠哥伦比亚省纳税且年份为 2008 年的人的问题。

如果你查看 `TaxEngine` 的实现，会发现它很短。一个显而易见的解决方案是为每个省份和每年创建一个 `TaxEngine` 类型。以下是两个示例：

```csharp
internal class Ontario2007TaxEngine : BaseTaxEngine {
    public override ITaxAccount CreateTaxAccount() {
        return new TaxAccount(Province.Ontario, 2007);
    }
}

internal class BritishColumbia2008TaxEngine : BaseTaxEngine {
    public override ITaxAccount CreateTaxAccount() {
        return new TaxAccount(Province.BritishColumbia, 2008);
    }
}
```

这个解决方案并不差。为了能够实例化正确的税务引擎，你只需要定义一个知道实例化哪个类的工厂。但对于当前的问题，这个解决方案极其繁琐，因为你最终可能会定义成百上千个 `TaxEngine` 定义。当变体少于十几个时，你可以使用这种特定实现的方法。

更好的方法是添加一个特定于加拿大税务系统的接口。可以这样想：当你实例化税务引擎时，你需要知道使用哪个税务系统。工厂保护了你无需知道实例化哪个类型，但提供一些工厂可能使用的额外信息并没有错。

因此，解决方案是定义一个名为 `ICanadaTaxEngine` 的新接口。`ICanadaTaxEngine` 的目的是添加工厂方法，用于实例化带有特定于实现的参数的类型。以下是 `ICanadaTaxEngine` 的定义：

```csharp
public enum Province {
    Alberta,
    BritishColumbia,
    Manitoba,
    NewBrunswick,
    NewfoundlandLabrador,
    NovaScotia,
    Nunavut,
    Ontario,
```



`PrinceEdwardIsland`,

`Quebec`,

`Saskatchewan`,

`Yukon`

}

```csharp
public interface ICanadaTaxEngine {
    ITaxAccount CreateTaxAccount(Province province, int year);
    ITaxIncome CreateCapitalGain(double amount);
}
```

`ICanadaTaxEngine`的定义包含两个额外的方法：

- `CreateTaxAccount()`用于实例化一个特定省份和年份的税务账户。
- `CreateCapitalGain()`用于使用加拿大资本利得计算来实例化一笔收入。

因此，`TaxEngine`的实现变为以下内容：

```csharp
internal class TaxEngine : BaseTaxEngine, ICanadaTaxEngine {
    public override ITaxAccount CreateTaxAccount() {
        return new TaxAccount(Province.Ontario, 2007);
    }

    public ITaxAccount CreateTaxAccount(Province province, int year) {
        return new TaxAccount(province, year);
    }

    public ITaxIncome CreateCapitalGain(double amount) {
        return new TaxIncome(amount, 0.50);
    }
}
```

在`TaxEngine`的修改实现中，该类仍然继承自`BaseTaxEngine`，满足作为通用税务计算引擎的要求。然而，为了满足加拿大税务系统的额外需求，我们实现了`ICanadaTaxEngine`接口。

定义一个暗示特定实现的接口是可以的，因为该特定接口并不绑定于某个具体实现。理解这种实现技术的更好方式是将特定接口视为实现能够支持的一种特性。回想一下形状的例子，其中正方形可以同时支持`ISquare`和`IRectangle`接口。

## 使用税务计算引擎

最后一步是让税务计算引擎工作起来。以下是计算 2007 年安大略省税款的示例：

```csharp
ITaxEngine engine = EngineCreator.CreateCanadianTaxEngine();
ICanadaTaxEngine canadaEngine = engine as ICanadaTaxEngine;
ITaxAccount account = canadaEngine.CreateTaxAccount(Province.Ontario, 2007);
ITaxIncome income = engine.CreateIncome(100);
ITaxIncome capitalGain = canadaEngine.CreateCapitalGain(100);
account.AddIncome(income);
account.AddIncome(capitalGain);
ITaxDeduction deduction = engine.CreateDeduction(20);
account.AddDeduction(deduction);
double taxToPay = engine.CalculateTaxToPay(account);
Console.WriteLine("Tax to pay (" + taxToPay + ")");
```

注意变量`engine`和`canadaEngine`的定义。这是可以的，因为我们通过接口选择了一个可以动态查询的特性。

## 关于继承和类型转换的更多内容

本章介绍了接口和组件，并深入探讨了继承。这里，我将提供更多关于继承和类型转换的细节。

### 更多继承细节

在本节中，我将清晰地阐述继承在 C#中是如何工作的。我将通过七个场景的使用示例来展示。每个示例后面都附有解释关键点的列表。我的目标是说明所有可能的场景，以便你有一个关于继承如何工作的参考。

> **注意** 所有示例都演示了方法的使用，但通过属性的使用也可以应用相同的继承技术。

**场景 1：重载基类功能**

```csharp
class Base {
    public void Method() {
        Console.WriteLine("Base.Method");
    }
}

class Derived : Base {
    public new void Method() {
        Console.WriteLine("Derived.Method");
    }
}

class Test {
    public static void Run() {
        Derived derivedCls = new Derived();
        Base baseCls = derivedCls;
        // 调用 Derived.Method
        derivedCls.Method();
        // 调用 Base.Method
        baseCls.Method();
    }
}
```

- 派生类中的关键字`new`表示该方法正在被重载。
- 重载方法会改变派生类中该方法的功能。



• 继承中调用哪个方法取决于调用该方法的对象类型。因此，如果变量类型为 `Base`，则调用 `Base.Method()`；如果变量类型为 `Derived`，则调用 `Derived.Method()`。

**场景 2：** *重写基类功能*

```
class Base {
    public virtual void Method() {
        Console.WriteLine("Base.Method");
    }
}

class Derived : Base {
    public override void Method() {
        Console.WriteLine("Derived.Method");
    }
}
```

**186**  
第 7 章 ■ 组件与对象层次结构

```
class Test {
    public static void Run() {
        Derived derivedCls = new Derived();
        Base baseCls = derivedCls;
        // 调用 Derived.Method
        derivedCls.Method();
        // 调用 Derived.Method
        baseCls.Method();
    }
}
```

• 基类中的关键字 `virtual` 表示该方法的行为可以在派生类中更改。`override` 用于派生类，以指示具有新行为的方法。多级继承需要多次使用 `override`。

• 重写方法会将基类中该方法的行为更改为派生类的行为。如果发生多级继承，则使用的功能是实例化类型。

• 你也可以使用 `abstract` 关键字定义虚拟基类方法。`virtual` 和 `abstract` 的区别在于，`virtual` 具有方法或属性实现，而 `abstract` 没有实现。

**场景 3：** *实现接口*

```
interface IInterface {
    void Method();
}

class Implementation : IInterface {
    public void Method() {
        Console.WriteLine("Implementation.Method");
    }
}

class Test {
    public static void Run() {
        Implementation implementation = new Implementation();
        IInterface inst = implementation;
        // 调用 Implementation.Method
        implementation.Method();
        // 调用 Implementation.Method
        inst.Method();
    }
}
```

第 7 章 ■ 组件与对象层次结构  
**187**

• 不使用任何关键字。

• 实现接口的类具有行为，就像类拥有子类并实现抽象方法时一样。

• 无论你持有的是接口实例的引用还是类本身的引用，都会调用 `Implementation.Method()` 方法。

**场景 4：** *实现两个具有相同方法/属性名称的接口*

```
interface IInterface1 {
    void Method();
}

interface IInterface2 {
    void Method();
}

class Implementation : IInterface1, IInterface2 {
    void IInterface1.Method() {
        Console.WriteLine("Implementation.IInterface1.Method");
    }
    void IInterface2.Method() {
        Console.WriteLine("Implementation.IInterface1.Method");
    }
}

class Test {
    public static void Run() {
        Implementation implementation = new Implementation();
        IInterface1 inst1 = implementation;
        IInterface1 inst2 = implementation;
        // 无法调用
        //implementation.IInterface1.Method();
        // 调用 Implementation.IInterface1.Method
        inst1.Method();
        // 调用 Implementation.IInterface2.Method
        inst2.Method();
    }
}
```

• 关键字包括用于实现特定接口方法的特殊表示法（例如，`IInterface1.Method()` 和 `IInterface2.Method()`）。

• 特殊表示法涉及在方法名称前指定接口的标识符。该方法不得以作用域标识符作为前缀，因为该方法必须对类来说是私有的。

**188**  
第 7 章 ■ 组件与对象层次结构

• 这些方法无法使用标准的类方法调用进行调用。只能通过将类型转换为相应的接口来调用各个方法。下一节将更详细地讨论类型转换。

• 在实现两个具有相同方法或属性名称的接口时，不必使用此表示法。你可以使用 `Method()` 声明，正如我在前面的示例中所示，只不过在这种情况下，每个接口都会调用相同的方法或属性。

**场景 5：** *在派生类中实现接口*

```
interface IInterface {
    void Method();
}

class BaseImplementation {
    public void Method() {
        Console.WriteLine("Implementation.Method");
    }
}
```



```csharp
class ImplementationDerived : BaseImplementation, IInterface {

}

class Test {

public static void Run() {

ImplementationDerived implementation = new ImplementationDerived(); IInterface inst = implementation;

// 调用 Implementation.Method

implementation.Method();

// 调用 Implementation.Method

inst.Method();

}

}
```

- 未使用任何关键字。
- 实现接口时，基类无需继承该接口。你可以定义一个具有适当方法和属性签名的基类。在派生类中，当 C# 编译器搜索合适的接口方法和属性时，会搜索完整的继承树。
- 如果在定义方法的重写和重载时不够谨慎，这种技术可能会产生奇怪的副作用。

## 场景 6：实现允许重写的接口

```csharp
interface IInterface {

void Method();

}

class Implementation : IInterface {

public virtual void Method() {

Console.WriteLine("Implementation.Method");

}

}

class ImplementationDerived : Implementation {

public override void Method() {

Console.WriteLine("ImplementationDerived.Method");

}

}

class Test {

public static void Run() {

ImplementationDerived implementation = new ImplementationDerived(); IInterface inst = implementation;

// 调用 ImplementationDerived.Method

implementation.Method();

// 调用 ImplementationDerived.Method

inst.Method();

}

}
```

- 使用了关键字 `virtual` 和 `override`。
- 默认情况下，在实现接口时如果不使用 `virtual` 关键字，则意味着派生类只能重载该方法。当你想要重写该方法时，就需要使用 `virtual` 和 `override` 关键字，这种方法更为合适。
- 这是一个常见问题，大多数初学 C# 的程序员都会对重载行为感到困惑。

## 场景 7：同时进行重写和重载的继承树

```csharp
class Base {

public virtual void Method() {

Console.WriteLine("Base.Method");

}

}

class Derived1 : Base {

public override void Method() {

Console.WriteLine("Derived1.Method");

}

}

class Derived2 : Derived1 {

public new virtual void Method() {

Console.WriteLine("Derived2.Method");

}

}

class Derived3 : Derived2 {

public new virtual void Method() {

Console.WriteLine("Derived3.Method");

}

}

class Test {

public static void Run() {

Derived3 derivedCls = new Derived3();

Base baseCls = derivedCls;

Derived2 derived2cls = derivedCls;

// 调用 Derived3.Method

derivedCls.Method();

// 调用 Derived.Method

baseCls.Method();

// 调用 Derived3.Method

derived2cls.Method();

}

}
```

- 使用了关键字 `virtual`、`override` 和 `new`。
- 这种继承层次结构会让大多数 C# 程序员感到困惑，需要仔细留意。
- 该继承层次结构表明：`Derived1.Method()` 重写了 `Base.Method()` 的行为；`Derived2.Method()` 重载了 `Derived1.Method()` 的行为，同时建立了一个新的重写基方法；`Derived3.Method()` 重写了 `Derived2.Method()` 的行为，但并未重写 `Base.Method()`（这一点非常重要）。
- 当面对如场景 7 所示的复杂继承层次结构时，务必从基类开始，沿着继承层次结构向上分析。

## 更多类型转换细节

本章展示了一些类型转换示例。在 C# 中，有两种类型转换方式：

- 强制类型转换，也可用于值类型
- 查询类型转换是否可行的类型转换

考虑以下层次结构：

```csharp
class Base {

public void Method() {

Console.WriteLine("Base.Method");

}

}

class Derived : Base {

public new void Method() {

Console.WriteLine("Derived.Method");

}

}
```

下一步是实例化类型 `Derived`，并将该实例转换为基类型：

```csharp
Derived derivedCls = new Derived();
Base baseCls = derivedCls;
```



当从派生类型转换为基类类型时，无需进行类型转换，可以假定它是隐式进行的。

当你希望将基类实例转换为派生类实例时，则必须进行类型转换。以下是强制类型转换的源代码，假设继承层次结构与之前的转换相同：

`DerivedClass backToDerived = (DerivedClass)baseCls;`

强制转换位于等号右侧。转换操作是将所需类型括在圆括号中。之所以称为强制转换，是因为无论转换是否实际可行，都会尝试转换为目标类型。如果转换不可行，则会抛出转换异常。

另一种执行类型转换的方法是使用*查询转换*，如下代码所示（同样假设本节中的继承层次结构）：`DerivedClass backToDerived = baseCls as DerivedClass;`

在这段代码中，转换涉及使用关键字 `as` 以及要转换的目标类型。这种转换被称为查询转换，因为系统会尝试进行转换。如果转换成功，则会将目标类型的实例赋值给变量 `backToDerived`。如果转换不可行，则 `backToDerived` 会被赋值为 `null` 值。不会抛出任何异常。这种转换技术仅适用于引用类型。

## 需要记住的重点

在本章中，你学习了接口和实现。请牢记以下几点：

-   使用接口与使用继承并不相同。它们是两种独立的设计，即使接口可能使用了继承。
-   在抽象或概念层面，接口描述了你希望应用程序如何工作。
-   当想法被实现为接口时，它们应该是通用的，并且适用于该领域的多个应用程序实现。
-   想法通过 C# 接口来实现。接口通过类或结构体来实现。但请注意，接口是引用类型。接口和实现是组件。
-   工厂用于实例化实现并返回接口实例。当你使用工厂时，接口的使用者无需知道要实例化哪个实现。
-   接口可以被视为针对实现特定特征的属性。然而，如前一章所述，接口不会暴露实现的内部状态或内部工作机制。
-   组件是开发代码的基本方式。在本书的剩余部分，将尽可能使用接口。

## 供你练习的内容

如果你想练习本章学到的概念，可以尝试以下一个或多个练习。

**1.** 使用预定义的基类实现你自己的税务系统。

> **注意** 由于可能的税务系统数量众多，我不会为练习 1 提供解决方案。如果你希望我审阅你的解决方案，请将其发送至 christianhgross@gmail.com。

**2.** *装箱* 指的是将值类型转换为引用类型时隐式发生的过程。创建一个发生装箱的示例。（本章未解释装箱，但将在第 9 章中讨论，你也可以轻松地在互联网上研究该主题。）

**3.** 为税务计算引擎的基类添加功能，使其实现最低免税额的行为。换句话说，如果一个人的收入未超过最低免税额，他或她就不需要纳税。

**4.** 使用接口为四种形状实现形状系统：正方形、矩形、圆形和三角形。

