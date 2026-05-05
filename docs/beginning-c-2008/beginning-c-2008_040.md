# 解析中的数字 `" (10) "`

此示例中的数字 `" (10) "` 较为复杂，因为它包含空格和括号。尝试使用 `Parse()` 方法而不使用任何 `NumberStyles` 枚举值来解析该数字是行不通的。枚举 `AllowParentheses` 处理括号，`AllowLeadingWhite` 忽略前导空格，`AllowTrailingWhite` 忽略尾随空格。然后，当缓冲区处理完毕后，变量 `value` 中将存储值 `-10`。

其他 `NumberStyles` 枚举值允许您处理小数部分的数字、正数或负数等。这进而引出了处理 `int` 之外的其他数字类型的话题。每个基本数据类型，例如 `boolean`、`byte` 和 `double`，都有相关联的 `Parse()` 和 `TryParse()` 方法。此外，`TryParse()` 方法可以使用 `NumberStyles` 枚举。（有关 `NumberStyles` 枚举值的详细信息，请参阅 MSDN 文档。）

解析整数值在任何国家/地区都是相同的。但解析 `double` 值或日期则不尽相同。请考虑以下示例，该示例尝试解析包含十进制值的缓冲区：

```csharp
public void TestDoubleValue() {
    double value = double.Parse("1234.56");
    value = double.Parse("1,234.56");
}
```

在此示例中，`Parse()` 方法的两次调用都处理了数字 `1234.56`。第一个 `Parse()` 方法是简单的解析，因为它只包含一个分隔整数部分和小数部分的小数点。第二个 `Parse()` 方法更复杂，因为整数部分中使用了逗号来分隔千位。在这两种情况下，`Parse()` 例程都没有失败。

如果您测试此代码，可能会生成异常。在这种情况下，问题出在应用程序的区域性上。示例中给出的数字使用 `en-CA`（即加拿大英语表示法）进行编码。

## 处理区域性

在 .NET 中，区域性信息由两个标识符组成：语言和专长。正如我之前提到的，在瑞士有四种口语，这也意味着有四种不同的方式来表达日期、时间和货币。这并不意味着德语使用者与法语使用者的日期格式不同。日期格式是相同的，但单词（例如三月的 *Maerz* 或 *Mars*）会有所不同。表示日期的单词在奥地利、瑞士和德国是相同的，但格式并不相同。这意味着像加拿大（法语和英语）和卢森堡（法语和德语）这样的多语言国家需要能够处理多种编码，因此需要这两个标识符。

要检索当前区域性，请使用以下代码：

```csharp
CultureInfo info = Thread.CurrentThread.CurrentCulture;
Console.WriteLine("Culture (" + info.EnglishName + ")");
```

方法 `Thread.CurrentThread.CurrentCulture()` 检索与当前正在执行的线程关联的区域性信息。顺便提一下，可以将不同的线程与不同的区域性信息关联起来。属性 `EnglishName` 生成区域性信息的英文版本，其显示效果类似于：`Culture (English (Canada))`。

考虑以下数字：`1,234`。在美式或加拿大式区域性中，这个数字是一千二百三十四，但在德式区域性中，它是一点二三四（在德式数字格式中，逗号用作小数分隔符，句点用作千位分隔符）。更改区域性的一种方法是使用前面图 3-12 中显示的对话框。第二种方法是在程序级别更改区域性，如下代码所示：

```csharp
Thread.CurrentThread.CurrentCulture = new CultureInfo("en-CA");
```

在此示例中，使用区域性信息 `en-CA` 实例化了一个新的 `CultureInfo` 实例。

接下来是一个处理使用德式格式规则编码的 `double` 数字的示例：

```csharp
public void TestGermanParseNumber() {
    Thread.CurrentThread.CurrentCulture = new CultureInfo("de-DE");
    double value = Double.Parse("1,234");
}
```

此示例将 `de-DE` 区域性信息分配给当前正在执行的线程。然后，每当使用任何解析例程时，都会以德国德语作为格式规则的基础。更改区域性信息不会影响编程语言的格式规则。

也可以使用 `Parse()` 和 `TryParse()` 例程来解析日期和时间，如下面的示例所示：

```csharp
public void TestGermanParseDate() {
    DateTime datetime = DateTime.Parse("May 10, 2005");
    Assert.AreEqual(5, datetime.Month);

    Thread.CurrentThread.CurrentCulture = new CultureInfo("de-DE");
    datetime = DateTime.Parse("10 Mai, 2005");
    Assert.AreEqual(5, datetime.Month);
}
```

请注意，第一个 `DateTime.Parse()` 如何处理加拿大英语格式的文本，并知道标识符 `May` 对应一年中的第五个月。对于第二个 `DateTime.Parse()` 方法调用，区域性已更改为德语，因此能够处理 `10 Mai, 2005`。在这两种情况下，只要您知道缓冲区是德式或加拿大英语式日期，处理缓冲区就不会有太大问题。当您有一个德式日期但使用英语区域性时，事情就可能出错。

在 .NET 2.0 中，将数据类型转换为缓冲区相对容易，因为 `ToString()` 方法已被实现以生成所需的输出。请考虑以下示例，该示例从整数值生成缓冲区：

```csharp
public void TestGenerateString() {
    String buffer = 123.ToString();
    Assert.AreEqual("123", buffer);
}
```

在此示例中，值 `123` 已被隐式转换为一个变量，实际上并不代表变量 `123`。然后可以调用值 `123` 的 `ToString()` 方法，该方法会生成包含 `"123"` 的缓冲区。对 `double` 数字也可以执行相同的操作，如下例所示：

```csharp
double number = 123.5678;
String buffer = number.ToString("0.00");
```

这里，数字 `123.5678` 使用 `ToString()` 方法转换为缓冲区，但 `ToString()` 方法有一个参数，这是一个格式指令，指示应如何将 `double` 数字生成为缓冲区。期望的结果是一个小数点后最多有两位数字的缓冲区。由于小数点后第三位是 7，因此该值被向上舍入，得到缓冲区 `123.57`。

让我们看一个区域性信息也适用于生成缓冲区的示例。在这里，`double` 值以该区域性的格式生成：

```csharp
public void TestGenerateGermanNumber() {
    double number = 123.5678;
    Thread.CurrentThread.CurrentCulture = new CultureInfo("de-DE");
    String buffer = number.ToString("0.00");
    Assert.AreEqual("123,57", buffer);
}
```

与前面的示例一样，`CurrentCulture` 属性被分配了所需的区域性。然后，当调用 `double` 变量 `number` 的 `ToString()` 方法时，会生成缓冲区 `"123,57"`。

## 需要记住的重点

在本章中，您学习了字符串和编写代码。以下是需要记住的关键点：

-   编写测试是良好开发实践的重要组成部分。测试不仅是捕获错误的机制，也是理解代码动态行为的机制。
-   `string` 类型是一种特殊的引用类型，具有许多方法和属性。建议您查看 MSDN 文档以了解 `string` 可以做什么。
-   当您想了解特定方法、属性或类型时，IntelliSense 和 MSDN 文档是您的最佳选择。书籍和诸如 Code Project 之类的网站是帮助您理解概念的良好资源。
-   所有变量和类型都基于 `object` 类型。



