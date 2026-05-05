# 排版后的内容

尽管你已经了解了所有技术细节，但更大的问题是：为什么要这样做？让我们回到 `ActiveCurrencyTrader` 的实现，它没有任何抽象方法的实现。要使用该类及其 `ConvertTo()` 方法，你需要编写以下代码：

```
ActiveCurrencyTrader cls = new ActiveCurrencyTrader();
double converted = cls.ConvertTo(100.0);
```

设想一个场景：待转换的数值是文本形式。为了保持通用性，你可以编写以下代码：

```
public double ConvertToTextField(ActiveCurrencyTrader cls) {
    return cls.ConvertTo(int.Parse(text1.Text));
}
```

`ConvertToTextField()` 的实现犯了一个重大错误——它假设你总是使用 `ActiveCurrencyTrader` 实现来转换货币。如果你想使用 `HotelCurrencyTrader` 类，就需要再实现一个参数类型为 `HotelCurrencyTrader` 的方法。

这是经典的*多态*问题，通过使用抽象方法即可解决。

请考虑以下重写的 `ConvertToTextField()` 方法：

```
public double ConvertToTextField(CurrencyTrader cls) {
    return cls.ConvertTo(int.Parse(text1.Text));
}
```

这个 `ConvertToTextField()` 的实现使用了 `CurrencyTrader` 基类，由于 `ConvertTo()` 和 `ConvertFrom()` 已被声明，因此它们可以被引用。

如何调用 `ConvertToTextField()` 以及如何实例化 `HotelCurrencyTrader` 或 `ActiveCurrencyTrader` 将不在本章讨论，因为多态是下一章的主题。在阅读第 7 章时，请牢记你学到的关于 `abstract` 关键字的知识，因为 `abstract` 在那章也会很有用。

## 需要记住的重要内容

在本章中，你学习了面向对象编程的一些基础知识。以下是需要记住的关键点：

- 你的代码将由结构或基类功能，以及架构性、业务相关的功能组成。
- 基类功能专注于特定问题，该问题可能以通用方式解决，但仅解决该特定问题。基类功能需要对该领域有具体了解。可以将其视为实现一个计算器，你的主要关注点是确保计算正确。
- 更高层次的架构性、业务相关功能需要通用的业务知识。其思路是获取基类或与基类相关的类，并用它们来解决业务问题。可以将其视为使用计算器，你的主要关注点是获取计算结果。
- 应使用属性，而不是公开暴露数据成员。
- 许多经验丰富的开发者不喜欢属性，因为它们可能助长不良编程实践。但属性有其适用的时机和场合——尤其是在帮助确保可靠性方面。
- 类通常不应暴露其状态。为避免暴露状态，应创建实现该类总体意图的方法。
- 继承是 C# 的基础部分，你需要知道如何使用它。实现继承的一种方式是通过 `abstract` 关键字。
- 重写是指保持接口不变但改变行为。
- 重载是指当你派生一个类并定义一个恰好与某个基类标识符相同的标识符时。重载的标识符可能会改变行为和使用方式。
- 当你希望在某些配置中包含代码时，条件编译语句非常有效。
- 当你希望分离服务于特定目的的功能时，分部类非常有用。在本章的主应用程序中，其目的是在不违反暴露状态规则的前提下添加测试代码。

## 一些供你实践的内容



