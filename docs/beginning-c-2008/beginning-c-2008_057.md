# 应用本章所学

要应用本章所学内容，你可以执行以下操作：

**1.** `HotelCurrencyTrader.ConvertTo()`和`HotelCurrencyTrader.ConvertFrom()`的代码包含一个潜在的重大错误。识别该错误并修复它。（你可以在 Apress 网站上的本书源代码下载中找到答案，网址为`http://www.apress.com`。）

**2.** 在示例中，汇率由`HotelCurrencyTrader`和`ActiveCurrencyTrader`的调用者分配。实现功能，使汇率可以动态检索。提示：考虑将`ExchangeRate`转换为一个属性，该属性引用一个抽象基类，该基类可用作查找汇率对的目录。

**3.** 货币`ExchangeRate`属性是一个`double`类型。使用`decimal`类型实现`ExchangeRate`。

**4.** 为`ActiveCurrencyTrader`和`HotelCurrencyTrader`编写测试代码。

