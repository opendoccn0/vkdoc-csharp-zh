# 排版后的内容

`int unknown1 = 0;`

`int known1 = 10;`

`int result1 = unknown1 + known1;`

`ExampleStructure? unknown2 = new ExampleStructure( 0);`

`ExampleStructure known2 = new ExampleStructure( 10);`

`int result2 = unknown2.value + known2.value;`

在示例中，整型变量 `unknown1` 表示一个未知值，`ExampleStructure` 变量 `unknown2` 表示一个未知的结构体值。未知变量意味着这些变量的值无法确定。但即使值未知，也必须为其分配某个已知值。在整型变量的示例中，这意味着使用值 0。对于 `ExampleStructure`，则意味着分配一个 `ExampleStructure` 的实例。当值被分配后，加法运算就可以毫无问题地执行。

**462**

第 17 章 ■ C# 杂项

这种方法的问题在于它是错误的。任何涉及已知值和未知值的运算都必须产生一个未知值。对未知值进行运算的问题可以通过使用可空类型来解决，如下所示：

```
int? unknown1 = null;
int known1 = 10;
int result1 = (int)unknown1 + known1;

ExampleStructure? unknown2 = null;
ExampleStructure known2 = new ExampleStructure( 10);
int result2 = ((ExampleStructure)unknown2).value + known2.value;
```

在这个修改后的示例中，`unknown1` 和 `unknown2` 是可空类型，并被赋值为 `null` 以表示未知状态。为了执行加法运算，我们需要对加法进行一点修改：对类型进行类型转换。使用可空类型的代码在功能上与仅使用值类型的代码相同。区别在于，如果尝试进行加法运算，会生成一个 `System.InvalidOperation` 异常，表明值不一致，因此无法执行运算。这是正确的行为，并清楚地说明了可空类型的必要性。

> **注意** 可空类型不应用于引用类型。可空类型是为值类型设计的。没有其他神秘或神奇的理由需要使用可空类型。

## 分部类和方法

默认情况下，每当你创建一个类型时，必须在一个文件中将完整的类型声明为一个整体。例如，以下类需要在单个文件的上下文中声明：

```
class Example {
    const int BaseValue = 10;
    public void AddNumbers(int value1, int value2, ref int response) {
        response = BaseValue + value1 + value2;
    }
}
```

`Example` 类有一个方法 `AddNumbers`，该方法实现将两个数字加到一个基值（`BaseValue`）上。所有内容都在一个文件中。但假设我们想要自动生成 `Example`，并让它生成数据成员 `BaseValue`，但不生成方法 `AddNumbers`。为此，我们需要将类拆分成两个独立的类，其中一个类继承另一个类。

```
class BaseGenerated {
    protected const int BaseValue = 10;
}

class Example : BaseGenerated {
    public void AddNumbers(int value1, int value2, ref int response) {
        response = BaseValue + value1 + value2;
    }
}
```

让一个类继承另一个类是可以的，并且能正常工作。`BaseGenerated` 类将存储在一个文件中，而 `Example` 存储在另一个文件中。但这种方法可能有点问题，因为它暗示了一种特定的架构——即一个类继承另一个类。

另一种方法是在类的上下文中使用 `partial` 关键字，如下所示：

```
partial class BaseGenerated {
    const int BaseValue = 10;
}

partial class Example {
    public void AddNumbers(int value1, int value2, ref int response) {
        response = BaseValue + value1 + value2;
    }
}
```

当你使用 `partial` 关键字时，你就是在定义一个分部类。完整的类是多个源代码文件的总和。因此，类的一部分可以是自动生成的，另一部分则是手动编写的。

分部类的一个要求是它们必须完全定义在一个程序集中。分部类仅与 C# 编译器相关——与 .NET 语言无关。

使用 `partial` 关键字的另一种方式是在一个地方定义方法，但在另一个地方实现它。可以将分部方法视为定义一个抽象类方法并在同一个类中实现它。以下是分部方法的一个示例：

```
partial class Example {
    partial void AddNumbers( int value1, int value2, ref int response);
    public void Method() {
        int response = 0;
        AddNumbers(1, 2, ref response);
        Console.WriteLine("Added numbers (" + response + ")");
    }
}

partial class Example {
    partial void AddNumbers(int value1, int value2, ref int response) {
        response = value1 + value2;
    }
}
```

分部方法是在分部类的上下文中定义的。在类的一部分中，你需要在方法前加上 `partial` 标识符并定义方法的声明。在类的另一部分中，你需要实现该方法。

**464**

第 17 章 ■ C# 杂项

分部方法，如同分部类一样，有一些限制和特定特性。

- 它们必须声明返回 `void`。
- 它们必须声明为 `private`。
- 方法可以是 `static` 并使用扩展方法。
- 方法不能使用 `out` 参数标识符。

分部方法和类不应作为通用的编程实践来使用，因为它们旨在用于自动生成代码的上下文中。当在该上下文中使用时，分部方法和类是一个极好的解决方案。

## 需要记住的重点

在本章中，你学习了一些在特定情况下有用的 C# 技术。以下是需要记住的要点：

- 你将需要使用算术运算符。有些是显而易见的；有些则不是。无论如何，你应该花些时间熟悉它们。
- 当你需要定义自定义类型并希望它们支持基本运算符（如加法和减法）时，重载运算符是有意义的。当你实现运算符时，请确保你的实现在逻辑上是正确的。
- .NET 泛型参数上的方法或属性需要进行约束。约束是表明 .NET 泛型类型所拥有功能的有效方式。即使你可以通过使用接口达到相同的结果，但那种方法不够优雅。
- C# 添加了 `goto` 关键字，尽管有些人认为使用 `goto` 是不良编程习惯。C# 的创建者已经认识到这种语句的必要性，并确保你不会轻易地使用 `goto` 搬起石头砸自己的脚。
- 可空类型用于指示值类型是否已被赋值。当你与数据库类型交互时，会用到这种类型。
- 分部方法和类在自动生成的源代码上下文中很有用。它们使得将自动生成的功能和手动编写的部分分开，并将这两部分存储在不同的文件中变得更加容易。

## 供你练习的内容

本书的最终练习如下：

1.  构建一个支持 `+` 和 `-` 运算符的二维矩阵类。
2.  给作者写一个问题，请他解决你遇到的两个问题。将电子邮件发送至 christianhgross@gmail.com。

索引

■**数字**

通过工厂抽象实例化，



