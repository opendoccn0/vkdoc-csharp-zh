# `_calculatedTaxable` 的设计理念与 `CalculateTaxToPay()` 的声明

`_calculatedTaxable` 的设计理念与 `CalculateTaxToPay()` 的声明旨在提供一种机制，使派生类无需重复计算。考虑这样一个国家的例子：如果你的应税收入超过 400 货币单位，则需要计算 10 货币单位的附加税。在 `CalculateTaxToPay()` 函数执行之前，你并不知道自己的应税收入是多少，而该函数只返回应缴税款总额。那么，在这种情况下，你如何判断是否应该应用附加税呢？一种解决方案是反向计算应缴税款，但这会涉及相当多的额外步骤。一个更简单的解决方案是在基类方法 `CalculateTaxToPay()` 中编写一些代码，用于存储应税收入，以便子类可以访问它。

`CalculateTaxToPay()` 的原始实现并未考虑附加税，因此派生类必须包含该功能。由于可以在没有数据成员 `_calculatedTaxable` 的情况下重写 `CalculateTaxToPay()`，派生类需要实现基类中的功能来计算是否适用附加税。以下是针对这种情况的派生类税务计算引擎实现示例，存储在一个名为 `LibTax.Surtax` 的命名空间中，以区别于基类功能：

```csharp
namespace LibTax.Surtax
{
    internal class TaxEngine : BaseTaxEngine {
        public override double CalculateTaxToPay(ITaxAccount account) {
            double taxToPay = base.CalculateTaxToPay(account);
            if (_calculatedTaxable > 400) {
                taxToPay += 10;
            }
            return taxToPay;
        }

        public override ITaxAccount CreateTaxAccount() {
            throw new Exception("The method or operation is not implemented.");
        }
    }
}
```

在 `CalculateTaxToPay()` 的实现中，我们用 `override` 替换了 `virtual` 关键字，这意味着 `TaxEngine` 的功能将替换 `BaseTaxEngine` 的功能。

然而，如果调用了 `TaxEngine`，但 `TaxEngine.CalculateTaxToPay()` 的实现是空的，那么就不会计算税款。由于我们虚构的国家计算基本税款的方式与大多数国家类似，因此可以使用 `BaseTaxEngine.CalculateTaxToPay()` 的功能。因此，`TaxEngine.CalculateTaxToPay()` 的第一行是 `base.CalculateTaxToPay()`，这意味着调用了基类（`BaseTaxEngine`）的方法 `CalculateTaxToPay()`。

调用基类会计算出基本应缴税款。我们需要判断是否适用附加税，这就是受保护数据成员 `_calculatedTaxable` 发挥作用的地方。调用 `BaseTaxEngine.CalculateTaxToPay()` 后，数据成员 `_calculatedTaxable` 被赋值，其中包含被征税的金额。因此，`TaxEngine.CalculateTaxToPay()` 可以判断收入是否超过 400 货币单位。如果超过，则变量 `taxToPay` 会增加 10 货币单位。如果不存在 `_calculatedTaxable`，`TaxEngine.CalculateTaxToPay()` 将需要调用基类功能来获取基本税率，然后重新计算应税金额以判断是否适用附加税。

![图 41](img/index-188_1.png)

> **注意** 当你重写方法时，意味着你需要一些特殊处理。这并不意味着基类功能会被调用。它意味着你可能会调用基类功能并执行一些额外的操作。因此，在设计基类功能时，使用受保护的数据成员来跟踪计算或操作非常重要。这些数据成员可以避免派生类多次执行相同的操作，从而减慢应用程序速度并避免潜在错误。

## 使用命名空间

命名空间用于定义属于同一功能块的代码。在税务引擎的情况下，你需要使用命名空间，因为会有美国税务引擎、瑞士税务引擎等等，每个都应该有自己的命名空间。有时你甚至可能为每组接口实现创建一个自定义程序集，但你仍然需要创建一个命名空间。创建命名空间与是否创建单独的程序集无关。

在示例中，我使用了像 `LibTax.Surtax` 和 `LibTax.Canada` 这样的命名空间。这些命名空间通常是通过在 Visual Studio 的解决方案资源管理器中使用 `添加 ➤ 新建文件夹` 上下文菜单项添加文件夹来创建的。

源代码示例没有说明 `using` 关键字，并且假设你已在源代码开头创建了它们。你可以查看源代码并检查命名空间，以了解它们是如何使用的。

## 使用工厂抽象化实例化

仔细查看前面显示的税务计算引擎的作用域声明，并将其与 `ITaxEngine` 接口的作用域声明进行比较。你会注意到 `ITaxEngine` 被声明为 `public` 作用域，`BaseTaxEngine` 也是如此，而 `TaxEngine` 被声明为 `internal`。回到我们的项目结构，这种作用域声明意味着任何对 `LibTax` 的引用都将看到接口 `ITaxEngine` 和 `BaseTaxEngine`，但看不到 `TaxEngine`。例如，以下测试代码将无法工作：

```csharp
ITaxEngine taxengine = new LibTax.Surtax.TaxEngine();
```

该测试代码无法工作，因为任何未使用 `public` 作用域声明的类型对于包含该声明的解决方案来说都是私有的。你可能会想：“太好了——你声明了一个无法实例化的类型。那么，我该如何使用该类型呢？”

这些作用域声明并非错误；它们说明了一种称为*工厂*的设计模式。工厂是一种将实例化过程从调用者那里抽象出来的方式，这样接口就可以与其实现分离。用我们餐厅的类比来说，这意味着当你想要一个服务员时，你不需要知道他的名字。你更希望有一个通用的机制，让餐厅把你介绍给服务员。否则，要在餐厅吃饭，你需要先知道服务员的名字才能点餐。那样效率很低。

定义工厂的正确方式如下：

```csharp
namespace LibTax {
    public static class EngineCreator {
        public static ITaxEngine CreateSurtaxTaxEngine() {
            return new LibTax.Surtax.TaxEngine();
        }
    }
}
```

工厂通常被声明为类上的一个静态方法（`CreateSurtaxTaxEngine()`）。为了确保工厂永远不会被实例化，你在类声明的前面添加了 `static` 声明。在 `CreateSurtaxTaxEngine()` 的实现中，实例化了 `LibTax.Surtax.TaxEngine` 类型，并将该实例向下转换为接口类型 `ITaxEngine`。

> **注意** 在类前面添加 `static` 声明是确保类型不会被意外实例化的好方法。从设计角度来看，`static` 类似于 `abstract`，因为它们都强制了特定的用法。

`EngineCreator` 类被声明为 `public` 作用域，这意味着任何引用该程序集的代码都可以看到这个类。因此，测试代码可以重写如下：

```csharp
ITaxEngine taxengine = EngineCreator.CreateSurtaxTaxEngine();
```

调用 `EngineCreator.CreateSurtaxTaxEngine()` 后，测试代码获得了一个有效的 `ITaxEngine` 实例。非常重要的一点是，测试代码完全不知道是哪个类型实现了该接口。这允许程序集更改 `CreateSurtaxTaxEngine()` 实现中引用的类型，而无需通知方法的调用者。

将这一概念放到餐厅的背景下，这意味着服务员可以被替换。因此，如果你经常光顾一家餐厅，并认识一位名叫约翰的服务员，但有一天约翰生病了没来上班，你仍然可以从名叫玛丽的服务员那里点餐并收到食物。一家餐厅如果依赖某个特定的服务员来服务特定的客人，那将是一个糟糕的主意。

## 使用默认实现

在某些情况下，基类并非必要。有时，你可以创建一个跨越多个子系统的默认实现。以税务引擎为例，在加拿大、美国和德国，收入就是收入。不同的是，在计算税款时，每个国家如何处理这笔收入。另一个跨国家的一致性在于，如果某笔收入是资本利得，那么这笔收入可能应纳税，也可能不纳税。

对于收入，你可以创建一个在不同税务引擎中完全相同的实现，如下所示：

```csharp
sealed class TaxIncome : ITaxIncome {
    double _amount;
    double _taxableRate;

    public TaxIncome(double amount, double taxableRate) {
        _amount = amount;
        _taxableRate = taxableRate;
    }

    public double RealAmount {
        get {
            return _amount;
        }
    }

    public double TaxableAmount {
        get {
            return _amount * _taxableRate;
        }
    }
}
```

`ITaxIncome` 接口有两个在 `TaxIncome` 中实现的属性：`RealAmount` 和 `TaxableAmount`。这两个属性的值被视为只读，并由 `TaxIncome` 的构造函数定义。构造函数的目的是分配两个值，然后将对象视为不可变的。如果你想更改 `ITaxIncome` 接口的值，你需要实例化一个新的 `TaxIncome` 实例。虽然每当你想更改 `RealAmount` 和 `TaxableAmount` 属性的值时都需要实例化一个新实例听起来很麻烦，但这种方法在性能和资源管理方面有一些优势。

在示例代码中，`TaxableAmount` 属性是数据成员 `_amount` 和 `_taxableRate` 相乘的结果。例如，在计算加拿大的资本利得应税收入时，你将总金额乘以 50%。因此，数据成员的值将为 `0.50`。

另一点需要注意的是，`TaxIncome` 的声明缺少 `public` 作用域，但在标识符前加上了 `sealed` 关键字。当一个类以 `sealed` 为前缀时，意味着该类不能被继承。从设计角度来看，代码表明 `TaxIncome` 是一个共享类，不应被子类化，以免影响共享行为。

`sealed` 关键字也可以应用于方法，这意味着该方法不能被重载或重写。当你不想让派生类改变方法的行为时，可以在方法上使用 `sealed`。

`ITaxDeduction` 的实现与 `ITaxIncome` 类似：

```csharp
sealed class TaxDeduction : ITaxDeduction {
    double _amount;

    public TaxDeduction(double amount) {
        _amount = amount;
    }

    public double Amount {
        get {
            return _amount;
        }
    }
}
```

`TaxIncome` 和 `TaxDeduction` 是密封类，因为其功能将在实现之间共享。但是，暴露接口而不是类本身是否明智呢？

接口用于将实现与概念分离。接口变化很小，而实现则会更频繁地变化。但如果一个实现在更改接口签名方面表现得像接口一样，为什么不直接暴露类本身呢？答案是，有时你会暴露类，有时你会暴露接口。

对于税务引擎，暴露密封类 `TaxIncome` 和 `TaxDeduction` 可能也没问题。经验法则是，只有当你确定方法和属性的接口签名不会频繁更改时，才暴露类。

## 实现基础税务账户

`ITaxAccount` 接口也是基类功能的候选者。该接口的实现如下所示：

```csharp
abstract class BaseTaxAccount : ITaxAccount {
    ITaxDeduction[] _deductions;
    ITaxIncome[] _incomes;

    public BaseTaxAccount() {
        _deductions = new ITaxDeduction[100];
        _incomes = new ITaxIncome[100];
    }

    public void AddDeduction(ITaxDeduction deduction) {
        for (int c1 = 0; c1 < 100; c1++) {
            if (_deductions[c1] == null) {
                _deductions[c1] = deduction;
                break;
            }
        }
    }

    public void AddIncome(ITaxIncome income) {
        for (int c1 = 0; c1 < 100; c1++) {
            if (_incomes[c1] == null) {
                _incomes[c1] = income;
                break;
            }
        }
    }

    public ITaxDeduction[] Deductions {
        get {
            return _deductions;
        }
    }

    public ITaxIncome[] Income {
        get {
            return _incomes;
        }
    }

    public abstract double GetTaxRate(double income);
}
```

让我们评估一下已经完成的工作，并决定从基础功能的角度来看，税款计算引擎是否完整。

-   已经为一个完整的税款计算引擎定义了概念。

-   一些接口已经以基类的形式实现。

-   一些接口已经作为密封的默认实现实现。

税款计算引擎可以被认为是完整的，因为从基础功能的角度来看，所有接口都已被定义并作为基类或默认实现得到了处理。这并不意味着接口总是会被实现。有时，一些接口不会有基础功能或基类。

在定义基础功能时，重要的是确保所有接口都有其用途。不要将接口定义为潜在未来功能的占位符。当看到一个接口时，用户期望它能服务于某种目的。

> **注意** 关于接口的经验法则是，一旦它们被定义并投入生产，就不会再更改。这条经验法则几乎是铁律。你永远不要在接口投入生产后更改它们，因为这样做会造成严重破坏——所有使用该接口的代码都需要更新。通常，如果你觉得需要更改一个接口，那就创建一个新的。

基础功能完成后，我们就可以为特定国家实现税务系统了。

## 使用税款计算引擎的基础功能

我们将使用税款计算引擎的基础功能来计算加拿大税款。我选择加拿大税务系统是因为我了解并理解它，并且网上有大量关于如何计算税款的文件。

### 关于加拿大税款的一些背景信息

关于加拿大税款，我想说的第一点是加拿大人付得太多——实在是太多了。第二点是加拿大税款很简单，因为它们不允许你扣除很多项目（例如，你房子的利息支付），这又回到了第一点，即加拿大人付得太多。

加拿大税款基于在联邦层面和省级层面计算税率。因此，要计算你的税款，你需要知道你纳税的省份和年份。加拿大税款根据年份的不同变化很大。从实现的角度来看，这意味着税务引擎必须了解省级税款、联邦税款以及是哪一年。

加拿大的资本利得按 50%的基数计算。所以，如果我获得了 200 加元的资本利得，那么只有 100 加元会被申报为应税收入。