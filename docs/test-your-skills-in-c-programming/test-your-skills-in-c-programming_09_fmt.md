# 3. 枚举和结构类型

在前两章中，你了解了如何使用内置的简单类型以及其他类型（如字符串和数组）。现在的问题是：我们能否对这些类型进行分类？答案是肯定的。广义上讲，你可以将所有 C# 类型分为值类型和引用类型。你可以进一步将值类型分为以下类别：

- 结构类型
- 枚举类型

在 C# 中，所有简单类型都是值类型。但字符串和数组是引用类型。本书的第二部分重点介绍面向对象编程，而类和对象是其基础。类也是一种引用类型。在进入本书该部分之前，我们将在本章快速回顾一下值类型。

**要点提示**

在继续阅读之前，请注意以下几点：

- 我们通常将 `bool` 类型、`char` 类型、整型和浮点型数值类型称为简单类型。所有简单类型都是 C# 中的内置值类型。
- 在 C# 的统一类型系统中，所有预定义类型和用户定义类型都直接或间接继承自 `System.Object`。这适用于任何值类型或引用类型。`object` 类型是 `System.Object` 的别名。
- 微软表示，尽管 `string` 是引用类型，但相等运算符 `==` 和 `!=` 被定义为比较 `string` 对象的值，而不是引用。基于值的相等性使得字符串相等性测试更加直观。你可以参考在线文档 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types) 了解更多信息。

## 理论概念

本节包含关于继承的理论问题与答案。

### C# 中的枚举

**3.T1 什么是 C# 中的枚举类型？如何定义一个枚举类型？**

**答案：**

它是一种值类型。在 C# 中，`enum` 关键字用于枚举类型。它允许你指定一组命名的数值常量。要在 C# 中定义枚举类型，你需要使用 `enum` 关键字。以下是一个示例代码，用于定义一个名为 `ErrorTypes` 的枚举类型，它包含三个成员：`NetworkError`、`CodeError` 和 `DeviceError`：

```csharp
enum ErrorTypes
{
    NetworkError,
    CodeError,
    DeviceError,
};
```

**3.T2 所有枚举类型的基类是什么？**

**答案：**

`System.Enum`。在 Visual Studio 中，你可以看到它的如下定义：

```csharp
//
// 摘要:
//     为枚举提供基类。
public abstract class Enum : ValueType, IComparable, IConvertible, IFormattable
{
    // 其余代码已省略
}
```

该定义表明 `Enum` 是一个继承自 `ValueType` 的抽象类。进一步研究你会发现，`ValueType` 是一个定义在 `System` 命名空间中的抽象类。

**3.T3 枚举成员是如何组织的？**

**答案：**

默认情况下，枚举成员的关联常量值类型为 `int`；它们从零开始，并按照定义文本顺序逐一递增。但你可以指定任何其他整型数值类型作为基础类型。此外，如果需要，你也可以显式地为枚举分配特定值。示例如下：

```csharp
enum Values
{
    Val1 = 25,
    Val2 = 52,
    Val3 = 65,
    Val4
};
```

未赋值的枚举成员会从最后一个显式值开始继续递增。因此，上述代码段等同于以下代码：

```csharp
enum Values
{
    Val1 = 25,
    Val2 = 52,
    Val3 = 65,
    Val4 = 66
};
```

**注意**

*枚举*一词源于*列举*。字典中对列举的定义是“逐一数出”，这正是枚举的意图所在。

**3.T4 你认为枚举类型在 C# 编程中为什么有用？**

**答案：**

枚举类型之所以有用，有以下几个原因。

- 你可以创建自定义类型。
- 枚举强制你只使用特定的、命名的值。这使你的代码更不容易出错。
- 你在 3.T1 中看到了一个枚举声明。现在考虑当你读到类似这样的代码时：

  `int errorType=(int)ErrorTypes.NetworkError;`

  这非常清晰。但当你读到类似 `int errorType=0;` 这样的代码时，它就不那么清晰了。在这种情况下，你需要仔细阅读前面的代码。因此，枚举使你的代码更具可读性。

**3.T5 如何在枚举转换中应用强制转换？**

**答案：**

假设你有以下枚举类型：

```csharp
public enum Measurement : int
{
    Left,
    Middle,
    Right
}
public enum Alignment : uint
{
    TowardsLeft= 1,
    TowardsRight= 2,
}
```

在这种情况下，你可以将一个枚举类型显式转换为另一个枚举类型，如下所示：

```csharp
Measurement position = (Measurement)Alignment.TowardsLeft;
```

现在，以下代码段：

```csharp
Console.WriteLine($"当前的位置是 {position}");
Console.WriteLine($"它的整数值是 {(int)position}");
```

将产生以下输出：

```
当前的位置是 Middle
它的整数值是 1
```

### C# 中的结构体

**3.T6 什么是 C# 中的结构体类型？如何定义一个结构体？**

**答案：**

结构体类型是一种可以封装数据和相关功能的值类型。你使用 `struct` 关键字在 C# 中定义结构体。示例如下：

```csharp
struct Employee
{
    public int Id;
    public string Name;
    public Employee(int id, string name)
    {
        this.Id = id;
        this.Name = name;
    }
}
```

**要点记忆**

C# 中的结构体遵循值语义。这意味着对于结构体变量，会复制该类型的一个实例。请参阅 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct)。在这里你会发现微软通常建议你使用不可变的结构体类型。那么问题是如何使结构体不可变。一种可能的方案是正确使用 `readonly` 修饰符。从 C# 7.2 开始，这就可以实现。

但有些情况下你不能将整个结构体声明为 `readonly`。那该怎么办？你可以使用 `readonly` 修饰符来标记那些不应修改 `struct` 状态的实例成员。

**3.T7 看起来不可变性是编程中的一个重要概念。为什么它很重要？**

**答案：**

简单来说，不可变对象是在创建后不能被更改的对象。这些对象天生是线程安全的；因此，在多线程环境中，它们可以极大地帮助你。此外，这些对象有助于你避免竞态条件。

**3.T8 如何使结构体成为只读的？使结构体只读有什么好处？**

**答案：**

当你将 `readonly` 关键字标记到其数据成员（如字段和属性）上时，就可以使结构体成为只读的。这种做法保证了该结构体的任何成员都不能修改其状态。使用 `readonly` 修饰符也有助于编译器进行性能优化。

**3.T9 如何在 C# 中实例化一个结构体变量？**

**答案：**

你可以通过多种方式实现。以下是一些示例代码来演示这一点：

```csharp
Employee emp1 = new(1, "Sam");
Console.WriteLine($"姓名: {emp1.Name}, ID:{emp1.Id}");
Employee emp2 = new();
emp2.Name = "Jack";
emp2.Id = 2;
Console.WriteLine($"姓名: {emp2.Name}, ID:{emp2.Id}");
Employee emp3;
emp3.Name = "Kate";
emp3.Id = 3;
Console.WriteLine($"姓名: {emp3.Name}, ID:{emp3.Id}");
struct Employee
{
    public int Id;
    public string Name;
    public Employee(int id, string name)
    {
        this.Id = id;
        this.Name = name;
    }
}
```

一旦你编译并运行这个程序，你将看到以下输出：

```
姓名: Sam, ID:1
姓名: Jack, ID:2
姓名: Kate, ID:3
```

# 3.T10 你能指出 C# 中结构体和类的一些区别吗？什么时候应该优先使用结构体而不是类？

**答案：**

结构体是值类型，而类是引用类型。结构体类型不能继承自另一个类或结构体类型，也不能作为类的基类。此外，在 C# 10.0 之前，你不能为结构体定义默认构造函数（显式的无参构造函数）。

对于轻量级对象，你应该优先使用结构体。微软的在线文档 ([`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct)) 建议如下：

> 通常，你使用结构体类型来设计提供很少或没有行为的小型数据密集型类型。例如，.NET 使用结构体类型来表示数字（包括整数和实数）、布尔值、Unicode 字符、时间实例。如果你关注类型的行为，请考虑定义类。类类型具有引用语义。也就是说，类类型的变量包含对类型实例的引用，而不是实例本身。

# 3.T11 填空：在 C# 中，结构体继承自 ______________。

**答案：**

`System.ValueType`。要验证这一点，可以查看结构体的 IL 代码。例如，在 3.T9 中，你看到了以下结构体：

```csharp
struct Employee
{
    public int Id;
    public string Name;
    public Employee(int id, string name)
    {
        this.Id = id;
        this.Name = name;
    }
}
```

让我分解这段 IL 代码。图 3-1 显示了一个部分快照（请跟随箭头）。

![img/527480_1_En_3_Fig1_HTML.jpg](img/527480_1_En_3_Fig1_HTML.jpg)

一个 13 行的代码。从 `employee` 的下拉菜单中，`extends [System.Runtime]System.ValueType` 被箭头高亮显示。

**图 3-1** Employee 结构体的 IL 代码

记住微软对此的说法也很重要（参见 [`https://docs.microsoft.com/en-us/dotnet/api/system.valuetype?view=net-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype%253Fview%253Dnet-6.0)）：

> 尽管 `ValueType` 是值类型的隐式基类，但你不能创建直接继承自 `ValueType` 的类。

**注意**

C# 中的结构体并不是继承的强力支持者。你将了解到，结构类型不能继承自另一个类或结构类型，也不能作为类的基类。但是，结构类型可以实现接口。但从图 3-1 中，你可以看到它们隐式地派生自 `System.ValueType`。我希望你注意这个事实。我将在第 5 章详细讨论继承。

## 使用结构体的限制

### 3.T12 你能列举一些使用结构体的限制吗？

**答案：**

你将在接下来的“编程技能”部分看到其中许多限制。目前，这里有一些限制：

*   在 C# 10.0 之前，你不能为结构体声明无参构造函数。参见 3.P17 和 3.P18 的示例。此外，3.P18 显示，为了避免编译时错误 CS8958，在 C# 10.0 中，无参结构体构造函数必须是 `public` 的。每个结构类型都有一个隐式的无参构造函数，它会产生该类型的默认值。

*   在 C# 10.0 之前，你不能在其声明中初始化实例字段（或属性）。参见 P3.16 的示例。

*   结构类型的构造函数必须初始化该类型的所有实例字段。参见 3.P21 的示例。

*   结构类型不能继承自另一个类或结构类型，也不能作为类的基类。但是，结构类型可以实现接口。参见 3.P15 的示例。

*   C# 中的结构体不支持继承。因此，结构体中受保护成员的概念没有意义。

*   你不能在结构类型中声明终结器。

    **注意** 我故意减少了本章中面向对象特性（如类、继承和封装（使用属性））的使用，因为本书的第二部分将详细讨论它们。在某些地方，为了本章的完整性，我需要提及它们。事实上，这个注释适用于本书的前三章。

# 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，你可以假定程序的所有部分都属于同一个命名空间。

## 枚举类型基础

### 3.P1 预测以下代码段的输出：

```csharp
Console.WriteLine($"Type1= {(int)Codes.Type1}");
Console.WriteLine($"Type2= {Codes.Type2}");
Console.WriteLine($"Type3= {(int)Codes.Type3}");
enum Codes
{
    Type1,
    Type2,
    Type3,
};
```

**答案：**

这段代码可以编译并成功运行。你将得到以下输出：

```
Type1= 0
Type2= Type2
Type3= 2
```

**解释：**

微软（[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum)）指出：

> 默认情况下，枚举成员的关联常量值是 `int` 类型；它们从零开始，并按照定义文本顺序递增 1。你可以显式指定任何其他整型数值类型作为枚举类型的底层类型。你也可以显式指定关联的常量值。

文档还指出：

> 对于任何枚举类型，枚举类型与其底层整型类型之间存在显式转换。如果将枚举值强制转换为其底层类型，结果将是枚举成员的关联整数值。

在将第二个成员打印到控制台之前，我没有对其应用强制转换；因此它如上所示。

### 3.P2 预测以下代码段的输出：

```csharp
Console.WriteLine($"Val4={(int)Values.Val4}");
enum Values
{
    Val1 = 25,
    Val2 = 52,
    Val3 = 65,
    Val4
};
```

**答案：**

你将得到以下输出：

```
Val4=66
```

**解释：**

前一个常量值是 65，因此下一个成员的值增加了 1。

### 3.P3 预测以下代码段的输出：

```csharp
TrafficLight light0 = TrafficLight.Red;
Console.WriteLine($"The integral value of {light0} is
{(int)light0}");
var light1 = (TrafficLight)1;
Console.WriteLine($"The light1 is {light1}");
var light2 = (TrafficLight)2;
Console.WriteLine($"The light2 is {light2}");
var light3 = (TrafficLight)3;
Console.WriteLine($"The light3 is {light3}");
var light75 = (TrafficLight)75;
Console.WriteLine($"The light75 is {light75}");
enum TrafficLight : byte
{
    Red,
    Green,
    Yellow
};
```

**答案：**

你将得到以下输出：

```
The integral value of Red is 0
The light1 is Green
The light2 is Yellow
The light3 is 3
The light75 is 75
```

**解释：**

参见 3.P1 的解释。你也可以看到为什么 `TrafficLight.Green` 的整数值是 1，`TrafficLight.Yellow` 是 2。因此，对于常量 0、1 和 2，你有对应的枚举成员。但对于其他常量，你没有这样的成员。

### 3.P4 你能编译以下代码吗？

```csharp
Console.WriteLine($"Val2= {(byte)Values.Val2}");
enum Values : byte
{
    Val1,
    Val2,
    Val3
};
```

**答案：**

这段代码可以编译并成功运行。你将得到以下输出：

```
Val2= 1
```

**解释：**

3.P1 的代码解释表明，微软允许你在此处使用任何整型类型，例如 `byte`。

### 3.P5 你能编译以下代码吗？

```csharp
enum Colors : string
{
    Red,
    Green,
    Blue
};
```

**答案：**

不能。你将收到以下编译时错误：

```
CS1008   Type byte, sbyte, short, ushort, int, uint, long, or ulong expected
```

## 3.P6 预测以下代码段的输出：

```csharp
Console.WriteLine($"The members of BigNumbers are:
{Enum.GetUnderlyingType(typeof(BigNumbers))}");
Console.WriteLine($"The members of Numbers are:
{Enum.GetUnderlyingType(typeof(SmallNumbers))}");
enum BigNumbers
{
Num1=1001,
Num2 = 7005,
Num3 = 3005
};
enum SmallNumbers:short
{
Num1 = 10,
Num2 = 7,
Num3 = 21
};
```

**答案：**

你将得到以下输出：

```
The 'BigNumbers' members are System.Int32
The 'SmallNumbers' members are System.Int16
```

**解释：**

`System.Int16` 是 `short` 类型的别名。这个示例向你展示了如何检索枚举的底层类型。

## 3.P7 预测以下代码段的输出：

```csharp
foreach (Numbers num in Enum.GetValues(typeof(Numbers)))
{
Console.WriteLine($"{num} has stored {(int)num}");
}
enum Numbers
{
Num1 = 75,
Num2 = -17,
Num3,
Num4=0,
Num5=95
};
```

**答案：**

你将得到以下输出：

```
Num4 has stored 0
Num1 has stored 75
Num5 has stored 95
Num2 has stored -17
Num3 has stored -16
```

**解释：**

抽象类 `Enum` 中的 `GetValues` 方法返回一个数组，其中包含枚举类型中常量的值。但你注意到顺序了吗？微软文档在 [`https://docs.microsoft.com/en-us/dotnet/api/system.enum.getvalues?view=net-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.enum.getvalues%253Fview%253Dnet-6.0) 中这样描述：

> *数组的元素按枚举常量的二进制值（即按其无符号大小）排序。*

例如，考虑值 -1、0 和 1。根据此文档，这些值将按 0、1 和 -1 的顺序排序。此外，你可能已经注意到了 `Num3` 的值。你可以看到它比前一个值增加了 1。

## 3.P8 预测以下代码段的输出：

```csharp
foreach (Numbers num in Enum.GetValues(typeof(Numbers)))
{
Console.WriteLine($"{num} is storing {(int)num}");
}
enum TrafficLight : byte
{
Red,
Green = (byte)Numbers.Num3,
Yellow
};
enum Numbers
{
Num1 = -12,
Num2 = TrafficLight.Red,
Num3,
Num4 = 100
};
```

**答案：**

这段代码可以成功编译和运行。你将得到以下输出：

```
Num2 is storing 0
Num3 is storing 1
Num4 is storing 100
Num1 is storing -12
```

**解释：**

输出结果很直接。这种输出顺序在前面的解释中已有描述（参见 3.P7）。

## 3.P9 预测以下代码段的输出：

```csharp
foreach (Numbers num in Enum.GetValues(typeof(Numbers)))
{
Console.WriteLine($"{num} is storing {(int)num}");
}
enum TrafficLight : byte
{
Red,
Green = (byte)Numbers.Num3,
Yellow
};
enum Numbers
{
Num1 = -12,
Num2 = TrafficLight.Green,
Num3,
Num4 = 100
};
```

**答案：**

你将收到以下编译时错误：

```
CS0110   'TrafficLight.Green' 的常量值计算涉及循环定义
```

**解释：**

循环定义的原因如下：`Num2` 从 `TrafficLight.Green` 获取值。因此，你可以理解 `Num3` 依赖于该值（因为它将增加 1）。但反过来，`TrafficLight.Green` 又依赖于 `Num3`。

## 3.P10 预测以下代码段的输出：

```csharp
class Test
{
int flag = 2;
enum Codes
{
Code1 = 1,
Code2 = flag,
Code3 = 3
};
}
```

**答案：**

不行。你将收到以下编译时错误：

```
CS0120   非静态字段、方法或属性 'Test.flag' 需要对象引用
```

**附加说明：**

枚举成员必须是常量。如果你将 `flag` 变量设为 `static readonly` 并使用以下代码：

```csharp
class Test
{
static readonly int flag = 2;
enum Codes
{
Code1 = 1,
Code2 = flag, // 错误：CS0133
Code3 = 3
};
}
```

你将再次收到以下编译时错误：

```
CS0133   分配给 'Test.Codes.Code2' 的表达式必须是常量
```

一个可能的修复方法如下：

```csharp
class Test
{
const int flag = 2;
enum Codes
{
Code1 = 1,
Code2 = flag, // 现在没问题了
Code3 = 3
};
}
```

## 3.P11 以下代码能编译吗？

```csharp
Console.WriteLine($"Type0=
{(int)Sample.ErrorTypes.NetworkError}");
Console.WriteLine($"Type2= {(Sample.ErrorTypes)2}");
class Sample
{
public enum ErrorTypes
{
NetworkError,
CodeError,
DeviceError,
}
}
```

**答案：**

可以，这段代码可以成功编译和运行。你将得到以下输出：

```
Type0= 0
Type2= DeviceError
```

**附加说明：**

这段代码表明你可以在类内部定义枚举类型。

## 3.P12 以下代码能编译吗？

```csharp
Sample sample = new Sample();
Console.WriteLine($"Type0=
{(int)sample.ErrorTypes.NetworkError}");
class Sample
{
public enum ErrorTypes
{
NetworkError,
CodeError,
DeviceError,
}
}
```

**答案：**

不行。你将收到以下编译时错误：

```
CS0572   'ErrorTypes': 无法通过表达式引用类型；请改用 'Sample.ErrorTypes'
```

**附加说明：**

如果你使用嵌套类而不是嵌套枚举，你将收到类似的编译时错误。

## 回顾标志枚举

### 3.P13 预测以下代码的输出：

```csharp
Console.WriteLine(ErrorTypes.NetworkError &
ErrorTypes.CodeError);
Console.WriteLine(ErrorTypes.DeviceError |
ErrorTypes.CodeError |
ErrorTypes.NetworkError);
[Flags]
public enum ErrorTypes
{
NoError = 0,
NetworkError = 1,
CodeError = 2,
DeviceError = 4,
}
```

**答案：**

你将得到以下输出：

```
NoError
NetworkError, CodeError, DeviceError
```

**解释：**

你已经看到了一个标志枚举用法的示例（注意类定义前的属性 `[Flags]`）。它对于组合枚举成员非常有用。微软是这样说的（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum)）：

> *如果你希望枚举类型表示选择的组合，请为这些选择定义枚举成员，使得每个单独的选择都是一个位字段。也就是说，这些枚举成员的关联值应该是 2 的幂。然后，你可以使用按位逻辑运算符 `|` 或 `&` 来分别组合选择或求选择组合的交集。为了指示枚举类型声明了位字段，请对其应用 `Flags` 属性。*

如果你从这段代码中移除 `[Flags]` 属性，你将得到以下输出：

```
NoError
```

你能告诉我原因吗？请看以下表达式的结果：

`1&2=0`

`4|2|1=7`

现在请注意，为数字 0 定义了一个命名的枚举成员，但数字 7 没有这样的命名成员。因此，你在此输出中看到了 `NoError` 和 `7`。

### 结构体类型基础

**3.P14 以下代码能否编译？**

```
Employee emp1= new Employee();
emp1.Name = "Jack";
Console.WriteLine($"{emp1.Name} is a {emp1.Occupation()}");
interface IPerson
{
string Occupation();
}
struct Employee : IPerson
{
public string Name;
public string Occupation()
{
return "salaried person.";
}
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
Jack is a salaried person.
```

**补充说明：**

你可以使用简化的 `new` 语句（`Employee emp1 = new ();`）来获得相同的输出。

**3.P15 以下代码能否编译？**

```
Employee emp1 = new();
emp1.Name = "Jack";
Console.WriteLine($"{emp1.Name} is a {emp1.Occupation()}");
struct Person
{
string Occupation()
{
return String.Empty;
}
}
struct Employee : Person
{
public string Name;
public string Occupation()
{
return "salaried person.";
}
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0527   Type 'Person' in interface list is not an interface.
```

**解释：**

微软官方文档（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct)）指出：

> *结构类型不能从其他类或结构类型继承，也不能作为类的基类。但是，结构类型可以实现接口。*

这就是为什么以下代码也会出现相同错误的原因：

```
class Person
{
// 一些代码
}
struct Employee : Person //错误 CS0527
{
// 一些代码
}
```

**3.P16 以下代码能否编译？**

```
struct Codes
{
int _error1 = 1;
}
```

**答案：**

这段代码很有意思。在 C# 10.0 之前，你会收到一个编译时错误。例如，如果你在 C# 9.0 中使用这段代码，你会看到以下错误：

```
CS8773   Feature 'struct field initializers' is not available in C# 9.0. Please use language version 10.0 or greater.
```

当我记录这个问答时，这段代码在 C# 10 中运行良好。但在我将 Visual Studio 更新到 17.2.3 版本后，我看到了以下编译时错误：

```
CS8983   A 'struct' with field initializers must include an explicitly declared constructor.
```

因此，我提交了一个问题工单：[`https://github.com/dotnet/docs/issues/29930`](https://github.com/dotnet/docs/issues/29930)。我了解到这里记录的重大变更：[`https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%207#6`](https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/breaking-changes/compiler%2520breaking%2520changes%2520-%2520dotnet%25207%25236)。以下是关键要点：

> *我们在 C# 10 中为结构体添加了字段初始值设定项。字段初始值设定项仅在显式声明的构造函数运行时执行。重要的是，当你使用默认值或创建任何结构体类型的数组时，它们不会执行。*

> *在 17.0 版本中，如果存在字段初始值设定项但没有声明的构造函数，则会合成一个运行字段初始值设定项的无参数构造函数。然而，这意味着添加或删除构造函数声明可能会影响是否合成无参数构造函数，从而可能改变 `new()` 的行为。*

> *为了解决这个问题，在 .NET SDK 6.0.200 (VS 17.1) 中，编译器不再合成无参数构造函数。如果结构体包含字段初始值设定项但没有显式构造函数，编译器会生成一个错误。如果结构体有字段初始值设定项，它必须声明一个构造函数，否则字段初始值设定项永远不会被执行。*

**3.P17 以下代码能否编译？**

```
struct Codes
{
public Codes()
{
// 一些代码
}
}
```

**答案：**

从 C# 10 开始，你不会看到任何编译时错误。但在 C# 10 之前，你会收到一个编译时错误。例如，如果你在 C# 9.0 中使用这段代码，你会看到以下错误：

```
CS8773   Feature 'parameterless struct constructors' is not available in C# 9.0. Please use language version 10.0 or greater.
```

**3.P18 以下代码能否编译？**

```
struct Codes
{
Codes()
{
// 一些代码
}
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS8958   The parameterless struct constructor must be 'public'.
```

**解释：**

请参阅在线文档 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-10.0/parameterless-struct-constructors`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-10.0/parameterless-struct-constructors)。它通过以下说明确认了此行为：

> *无参数实例结构体构造函数必须声明为 public。*

作为快速参考，你可以参考以下带有注释的代码：

```
struct S1 { }                   // OK
struct S2 { public S2() { } }   // OK
struct S3 { internal S3() { } } // 错误 CS8958
```

**3.P19 以下代码能否编译？**

```
struct Codes3
{
protected int _error;
}
```

**答案：**

不能。你将收到以下编译时错误：

```
Error    CS0666   'Codes3._error': new protected member declared in struct
```

**解释：**

微软官方文档（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/misc/cs0666?f1url=%3FappId%3Droslyn%26k%3Dk`](https://docs.microsoft.com/en-us/dotnet/csharp/misc/cs0666%253Ff1url%253D%253FappId%253Droslyn%2526k%2526k) (`CS0666`)）通过以下说明确认了此行为：

> *结构体不能是抽象的，并且始终是隐式密封的。由于结构体不支持继承，因此在结构体中受保护成员的概念是没有意义的。*

**补充说明：**

出于同样的原因，你不能在结构体中使用虚拟成员。以下代码：

```
struct Codes3
{
    public virtual void SomeMethod() { }
}
```

将引发编译时错误：

```
Error    CS0106    The modifier 'virtual' is not valid for this item
```

现在，很容易猜到，如果你尝试在结构体内部使用 `abstract` 方法，你也会看到编译时错误。例如，以下代码：

```
struct Codes3
{
    public abstract void SomeMethod(); // 错误 CS8958
}
```

将引发以下编译时错误：

```
Error   CS0106    The modifier 'abstract' is not valid for this item
```

**3.P20 以下代码能否编译？**

```
struct Employee
{
    public string Name;
    public int Id;
    public Employee(string name, int id)
    {
        Name = name;
    }
    public override string ToString()
    {
        string emp = Name + " has ID " + Id;
        return emp;
    }
}
```

**答案：**

你将看到以下输出：

```
Error   CS0171   Field 'Employee.Id' must be fully assigned before control is returned to the caller
```

**解释：**

这是预期的行为。微软（[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct)）通过以下说明确认了这一点：

> *结构类型的构造函数必须初始化该类型的所有实例字段。*

### 测试默认值表达式

**3.P21 以下代码能否编译通过？**

```
Point point1 = new Point();
Console.WriteLine($"Point_1: {point1}");
Point point2 = default (Point);
Console.WriteLine($"Point_2: {point2}");
struct Point
{
    int _xCoordinate = 1;
    int _yCoordinate;
    public Point()
    {
        _yCoordinate = 2;
    }
    public override string ToString()
    {
        string temp= "(" + _xCoordinate + "," + _yCoordinate +
        ")";
        return temp;
    }
}
```

**答案：**

你将收到以下编译时错误：

```
Point_1: (1,2)
Point_2: (0,0)
```

**解释：**

在 3.P17 中，你了解到 C# 10 允许放置公共无参构造函数。因此，这也不会导致任何编译时错误。在 3.P16 中，你了解到 C# 10 允许在结构体内部进行字段初始化，但在这种情况下，你必须有一个显式定义的构造函数。此示例中也满足此条件。因此，当你初始化 `x` 坐标时，不会出现编译时错误。

现在，结构体的所有实例字段都已赋值。因此，这段代码没有编译时错误。

所以，输出的第一行是预期的。这没什么神奇的。但输出的第二行让程序变得有趣。因为你看到的是 `int` 的默认值作为坐标值。这怎么可能？要理解这一点，你必须阅读在线文档（[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct)），其中说明如下：

> *默认值表达式会忽略无参构造函数，并生成结构类型的默认值，该值是通过将所有值类型字段设置为其默认值（0 位模式）并将所有引用类型字段设置为 null 而产生的值。结构类型数组实例化也会忽略无参构造函数，并生成一个填充了结构类型默认值的数组。*

**补充说明：**

你可以在此处使用简化表达式。例如：

- 你可以将 `Point point1 = new Point();` 这行替换为 `Point point1 = new ();`

- 同样，你可以使用简化的默认表达式 `Point point2 = default;`

- 最后，`ToString` 方法也可以写成如下形式：

```
public override string ToString() =>
    "(" + _xCoordinate + ","+ _yCoordinate + ")";
```

注意

在接下来的章节中，你会看到我大量使用简化表达式。

### 关于 C# 11 特性的讨论

请参考 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct)，微软在此说明如下：

> *从 C# 11 开始，如果你没有在结构体中初始化所有字段，编译器会向构造函数添加代码，将这些字段初始化为默认值。*

但是，在 3P.16 中，你了解到了重大变更，这是一个重要的点。你将在第 15 章中看到关于自动默认结构体的讨论。

### 测试非破坏性变更

**3.P22 以下代码能否编译通过？**

```
Employee emp1 = new Employee("Sam",1);
Console.WriteLine(emp1);
Employee emp2 = emp1 with { Id=2};
Console.WriteLine(emp2);
Employee emp3 = emp1 with { Name = "Kate", Id = 2 };
Console.WriteLine(emp3);
struct Employee
{
    public string Name;
    public int Id;
    public Employee( string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString()
    {
        string emp= Name+ " has ID " +Id;
        return emp;
    }
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
Sam has ID 1
Sam has ID 2
Kate has ID 2
```

**解释：**

你看到了一个使用 `with` 表达式的示例。它帮助你生成一个结构类型实例的副本，并修改了指定的属性和字段。你可以使用对象初始化器语法，用新值修改成员。整个过程也称为*非破坏性变更*。当你需要复制一个实例并进行一些修改时，可以使用此技术。

**补充说明：**

`with` 表达式可以生成其操作数的副本，并修改指定的属性和字段。此特性自 C# 9.0 起可用。但从 C# 10 开始，你可以将此特性应用于结构实例。