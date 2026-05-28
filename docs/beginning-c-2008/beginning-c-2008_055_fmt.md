# 155

## 重构 CurrencyTrader 抽象类

在`HotelCurrencyTrader`和`ActiveCurrencyTrader`的实现中，定义了两个方法：`ConvertTo()`和`ConvertFrom()`。开发者可能会认为这两个方法是两个类共有的，因此可以在基类`CurrencyTrader`中定义。这个想法不错。让我们重新审视`CurrencyTrader`类，看看如何将这两个方法作为抽象方法添加到`CurrencyTrader`中：

```java
public abstract class CurrencyTrader {
    private double _exchangeRate;

    protected double ExchangeRate {
        get {
            return _exchangeRate;
        }
        set {
            _exchangeRate = value;
        }
    }

    protected double ConvertValue(double input) {
        return _exchangeRate * input;
    }

    protected double ConvertValueInverse(double input) {
        return input / _exchangeRate;
    }

    public abstract double ConvertTo(double value);
    public abstract double ConvertFrom(double value);
}
```

### 理解抽象方法

抽象方法在声明时没有实现，并且要求声明该方法的类必须被声明为`abstract`。

任何继承`CurrencyTrader`的子类都必须实现`ConvertTo()`和`ConvertFrom()`。对于`HotelCurrencyTrader`和`ActiveCurrencyTrader`来说，这不成问题，因为这些方法已经实现了。但是，这些方法需要稍作修改，如下所示：

```java
public override double ConvertTo(double value) {
    // ...
}

public override double ConvertFrom(double value) {
    // ...
}
```

### 应用方法覆盖

这个微小的改动是添加了关键字`override`，以表明`HotelCurrencyTrader`和`ActiveCurrencyTrader`中的`ConvertTo()`和`ConvertFrom()`方法覆盖了`CurrencyTrader`中的功能。