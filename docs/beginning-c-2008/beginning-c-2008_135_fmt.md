# 第 17 章 C# 杂项

**本**最后一章旨在解决一些遗留问题。本章讨论的技术并非总是必需的，但在特定情况下你会用到它们。本章涵盖以下主题：

- 如何使用算术运算符处理数字
- 如何重载运算符
- 何时可能使用 `goto` 语句
- 如何使用 .NET 泛型约束
- 如何使用可为 null 的类型
- 如何使用分部类和方法

## 运算符

你在本书中已经见过多个运算符的使用，例如赋值运算符（`a = 3;`）和逻辑运算符（`if(a == b)`）。C# 还有更多可用于处理类型的算术运算符。你也可以定义自定义运算符。

### 使用算术运算符

减法（`-`）、乘法（`*`）和除法（`/`）运算符通常仅适用于数值类型。这些运算符与你小学时学到的数学运算符直接对应。让我们看看其他算术运算符的作用。

虽然其中一些信息可能看起来相当基础，但正确使用运算符对于你流畅使用 C# 至关重要。

#### 加法

加法（`+`）运算符用于表示两个值相加，如下所示：`a = c + 1;`

加法语句由等号（`=`）分隔为左侧和右侧。在右侧，变量 `c` 与 `1` 相加，并赋值给变量 `a`。

当你考虑以下代码时，将左侧和右侧视为两个独立部分的概念非常重要：

`a = a + 1;`

在此示例中，值 `1` 被加到变量 `a` 上，并赋值给变量 `a`。这些操作并非同时发生，而是按顺序执行。首先执行右侧，然后执行左侧。通过执行左侧，变量 `a` 的现有值被覆盖。

以下是另一个体现顺序行为的示例：

`b = a = a + 1;`

在此示例中，`b` 等于 `a` 的值，而 `a` 的值等于 `a` 加上 `1` 后的值。

加法符号并非对所有类型都表示加法。对于 `string` 类型，它执行字符串拼接：

`string a = b + c;`

### 位运算符

*按位求补*运算符（`~`）生成一个数的逆码。一个数的逆码需要仔细考虑，因为结果并不总是显而易见的。考虑以下示例：

`a = ~8;`

答案是 `–9`。乍一看，你可能会认为求逆的算法是将数字加 `1` 并改变符号。这种方法在这个例子中可能有效，但它并不能准确解释实际发生的情况。实际上，逆码是在二进制位上计算的，而不是十进制数字。数字 `8` 的二进制形式如下：`1000`

如果数字 `8` 是 `short` 类型，那么 `8` 的准确表示应为 `0000000000001000`

取其逆码，我们得到以下值：

`1111111111110111`

由于该值是 `short` 类型，第一位是符号指示符，其余部分表示数字，即 `–9`。

按位求补运算符仅在你将数字用作存储标志的方式时才有用。

让我们看一个示例。假设你经营一家西部服饰店，并希望更准确地了解你的客户群体。因此，为了帮助你验证某个看似奇怪的销售趋势，你想创建一个程序来判断一个人是否身材高大、戴帽子以及跑步缓慢。使用布尔数据成员，你可以编写以下代码：

```csharp
class PersonWithAttributes {
    public bool IsPersonTall;
    public bool WearsHats;
    public bool RunsSlowly;
}
```

在此定义中，`PersonWithAttributes` 的每个属性都是其独立的数据成员。另一种实现相同效果的方法是将每个属性视为编码到 `PersonWithAttributes` 中的独立二进制标志。该类可以重写如下：

```csharp
class PersonWithAttributes {
    public int Attributes;
}
```

在重写的示例中，布尔属性通过位运算符编码到数据成员 `Attributes` 中。

要将标志编码到数字中，我们需要调整数字的各个二进制位。要访问各个位，我们需要创建值为 2 的幂的常量。我们采用 2 的幂约定，因为二进制是一种基于 2 的幂的计数系统。因此，三个布尔数据成员被转换为常量。

```csharp
const int isTall = 1;
const int wearsHats = 2;
const int runsSlow = 4;
```

现在我们可以像这样定义一个又高又跑得慢的人：`PersonWithAttributes person = new PersonWithAttributes(); person.Attributes = isTall | runsSlow;`

变量 `person.Attributes` 被赋值为 `isTall` 和 `runsSlow` 的运算结果。因此，如果 `isTall` 是 `0001`，而 `runsSlow` 是 `0010`，对这两个值进行按位或（`|`）运算的结果就是 `0011`。

通过按位或运算，我们比较两个值，如果其中任何一个值非零，那么结果就非零。如果我们将这个二进制数转换为十进制数，会得到值 3。但这个值无关紧要，因为我们执行的是按位运算。

我们可以通过这种方式验证一个人是否高大：

```csharp
if ((person.Attributes & isTall) != 0) {
    Console.WriteLine("Person is tall");
}
else {
    Console.WriteLine("Person is not tall");
}
```

加粗的代码是按位与（`&`）运算，其中 `isTall` 值的位与 `person` 的位进行比较。按位与运算是比较两个值，两者都必须非零，结果才非零。如果找到匹配项，返回的值将不等于零。在这个例子中，会与 `isTall` 匹配，而 `person` 恰好符合这种情况。

假设我们像这样应用按位取反运算符：`person.Attributes = ~person.Attributes;`

在这种情况下，`isTall` 的判断结果将为零，而 `wearsHat` 将非零。这是取反运算的结果，原本为零的变为非零，原本非零的变为零。

按位移位将位向左或向右移动由移位量指定的位数。以下代码演示了如何将位向左移动两位（`<<`）：`int shifted = 8; shifted = shifted << 2;`

当代码执行时，`shifted` 中保存的值为 32。值 8 的二进制表示为 `1000`。向左移动两位后是 32，其二进制表示为 `100000`。

以下是向右移位（`>>`）的示例：

```csharp
int shifted = 8;
shifted = shifted >> 2;
```

结果是 2，其二进制值为 `10`。

在大多数情况下，你可能不会使用二进制移位运算符。除非你处理的是与硬件相关的编程（例如 GUI 交互），否则使用按位标志能实现的功能，都可以通过布尔类型和结构体的组合来复制。不过，当你确实遇到按位运算符时，至少现在你能识别出它们的作用了。

### 取模

*取模*运算符（`%`）在你需要执行除法运算并想知道余数时非常有用。例如，以下计算得出的值为 2：`int a = 12 / 5;`

但由于这是整数除法，你无法知道该值是否能被 2 整除。以下计算可以让你得出除法的余数：`int remainder = 12 % 5;`

### 自增与自减

*自增*（`++`）和*自减*（`--`）运算符可以替代加法和减法运算符使用。不过，你需要理解它们的优先级。

假设你执行以下代码：

```csharp
int a = 2;
a++;
```

默认情况下，变量 `a` 的值将为 3。

现在假设你运行这段代码：

```csharp
class Program
{
    static int Loop(int counter) {
        return (counter++);
    }

    static void Main(string[] args)
    {
        int count = 0;
        for (int c1 = 0; c1 < 10; c1++) {
            count = Loop(count);
            Console.WriteLine("Value (" + count + ")");
        }
    }
}
```

你可能会认为变量 `count` 会递增，因为方法中的 `Loop` 进行了自增操作。然而，你得到的结果如下：

```
Value (0)
Value (0)
Value (0)
Value (0)
Value (0)
Value (0)
Value (0)
Value (0)
Value (0)
Value (0)
```

如你所见，`count` 变量并未递增。这要追溯到最初的 C 语言编程时代。最初的 C 语言定义了运算符优先级。实际情况是：`return` 关键字在 `++` 运算符之前执行。

> **注意** C 语言诞生于 20 世纪 70 年代。如今，C 语言通常仅用于编写设备驱动程序和其他实用程序。大多数开发者不会用 C 语言编写完整的应用程序。

为了让程序按预期工作，你需要修改 `Loop` 方法。

## 运算符重载

如你所见，`+` 运算符在 `string` 和 `int` 类型上的表现截然不同。那么 `string` 类型是如何改变 `+` 运算符行为的呢？改变这种行为的一种方法是在自定义类型中实现 `+` 运算符。

举个例子，我们来逐步实现复数类型的 `+` 运算符。复数包含两部分：实部和虚部。例如，`a + b` 是一个复数，其中 `a` 是实部，`b` 是虚部。要计算复数加法，你需要将实部相加，再将虚部相加，从而得到新的复数。以下是复数类型的声明：

```csharp
public sealed class ComplexType {
    readonly double _real;
    readonly double _imaginary;

    public ComplexType(double real, double imaginary) {
        _real = real;
        _imaginary = imaginary;
    }

    public double Real {
        get {
            return _real;
        }
    }

    public double Imaginary {
        get {
            return _imaginary;
        }
    }
}
```

`ComplexType` 是一个不可变类型，包含两个数据成员，分别表示实部和虚部。

目标是定义 `+` 运算符，使得以下代码能够编译通过：

```csharp
ComplexType a = new ComplexType(1.0, 10.0);
ComplexType b = new ComplexType(2.0, 20.0);
ComplexType c = a + b;
```

通过重载 `+` 运算符，我们添加了一个具有特殊表示形式的方法。以下是修改后并实现了重载运算符的 `ComplexType` 类型：

```csharp
public sealed class ComplexType {
    readonly double _real;
    readonly double _imaginary;

    public ComplexType(double real, double imaginary) {
        _real = real;
        _imaginary = imaginary;
    }

    public double Real {
        get {
            return _real;
        }
    }

    public double Imaginary {
        get {
            return _imaginary;
        }
    }

    public static ComplexType operator +(ComplexType a, ComplexType b) {
        return new ComplexType(a.Real + b.Real, a.Imaginary + b.Imaginary);
    }
}
```

重载运算符的声明涉及一个特殊定义的函数，该函数遵循以下规则：

- 该方法在类型的上下文中始终声明为 `static`。

- 该方法有一个返回类型，该类型应为你要构造的类型。在大多数情况下，该方法的返回类型就是声明所在的类型。

- 方法标识符以 `operator` 开头，后跟一个空格，然后是正在重载的运算符（`+`、`-`、`++` 等）。

- 方法的参数取决于正在重载的运算符。例如，重载 `++` 意味着该方法只有一个参数。

运算符重载存在一些陷阱。为了理解这些陷阱，让我们仔细看看递增运算符的两个示例实现。假设 `ComplexType` 不是不可变的。

```csharp
public static ComplexType operator ++(ComplexType a) {
    a.Real++;
    return a;
}
```

```csharp
public static ComplexType operator ++(ComplexType a) {
    return new ComplexType( a.Real + 1, a.Imaginary);
}
```

递增运算符是一个就地操作运算符。那么，你应该进行就地操作，还是创建一个新实例呢？这个问题并不容易回答。如果实例化了一个新的 `ComplexType` 实例，那么参数 `a` 的完整状态必须转移到新实例中。

> 递增运算符被放在变量标识符前面，因此它会在 `return` 关键字之前执行。

```csharp
static int Loop(int counter) {
    return (++counter);
}
```