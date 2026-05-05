# 第 18 章

## 转换

### 什么是转换？

考虑一个简单情形：声明两个不同类型的变量，然后将其中一个变量（源）的值赋给另一个变量（目标）。在赋值之前，源值必须转换为目标类型的值。图 18-1 展示了类型转换。

- **转换** 是获取一个类型的值，并将其**用作**另一个类型的等效值的过程。
- 转换后得到的值应与源值相同——只是类型变成了目标类型。

**图 18-1.** *类型转换*

例如，图 18-2 中的代码声明了两个不同类型的变量。

- `Var1` 的类型是 `short`，一个 16 位有符号整数，初始化为 5。`Var2` 的类型是 `sbyte`，一个 8 位有符号整数，初始化为 10。
- 代码的第三行将 `Var1` 的值赋给 `Var2`。由于这是两个不同的类型，`Var1` 的值必须先转换为与 `Var2` 相同的类型，然后才能执行赋值。这一步通过**强制转换表达式**完成，稍后你就会看到。
- 另外注意，`Var1` 的值和类型保持不变。虽然称为**转换**，但这仅仅意味着源值**被用作**目标类型。

**图 18-2.** *从 short 转换为 sbyte*

### 隐式转换

对于某些类型的转换，不存在数据或精度丢失的可能。例如，将一个 8 位值塞进一个 16 位类型很容易，不会丢失数据。

- 语言会自动为你执行这些转换，这称为**隐式转换**。
- 当从位数较少的源类型转换为位数较多的目标类型时，目标中多出来的位需要用 0 或 1 填充。
- 当从较小的无符号类型转换为较大的无符号类型时，目标类型中多出来的最高有效位用 0 填充。这称为**零扩展**。

图 18-3 展示了一个零扩展的例子：将 8 位的值 10 转换为 16 位的值 10。

**图 18-3.** *无符号转换中的零扩展*

对于有符号类型之间的转换，多出来的最高有效位用源表达式的符号位填充。

- 这样可以保持转换后值的正确符号和大小。
- 这称为**符号扩展**，如图 18-4 所示，分别展示了 10 和 -10 的转换过程。

**图 18-4.** *有符号转换中的符号扩展*
```

## 第 18 章：转换

### 显式转换与强制转换

当从较短的类型转换为较长的类型时，较长的类型很容易容纳较短类型的所有位。然而，在其他情况下，目标类型可能无法在不丢失数据的情况下容纳源值。

例如，假设你想将一个 `ushort` 值转换为 `byte`。

- `ushort` 可以保存 0 到 65,535 之间的任意值。
- `byte` 只能保存 0 到 255 之间的值。
- 只要你想转换的 `ushort` 值小于 256，就不会有任何数据丢失。但如果它大于 255，则会丢失最高有效位。

例如，图 18-5 展示了一次将值为 1,365 的 `ushort` 转换为 `byte` 的尝试，结果导致了数据丢失。

**图 18-5.** *尝试将 ushort 转换为 byte*

显然，在所有无符号 16 位 `ushort` 值中，只有相对较小的比例（0.4%）能够在不丢失数据的情况下安全地转换为无符号 8 位 `byte` 类型。其余情况都会导致数据*溢出*，产生一个不同的值。

### 强制转换

对于预定义类型，C# 会自动将一种数据类型转换为另一种——但仅限于源类型与目标类型之间不可能发生数据丢失的那些类型。也就是说，如果源类型的*任何*值在转换为目标类型时可能丢失数据，该语言就不会提供这两种类型之间的自动转换。如果你想要进行此类转换，必须使用*强制转换表达式*进行*显式转换*。

以下代码展示了一个强制转换表达式的示例。它将 `Var1` 的值转换为 `sbyte` 类型。一个强制转换表达式包含：

- 一对匹配的圆括号，其中包含目标类型的名称
- 源表达式，位于圆括号之后

目标类型  
↓  
`(sbyte)Var1;`  
↑  
源表达式

使用强制转换表达式，意味着你明确承担了执行可能丢失数据的操作的责任。本质上，你是在说：“尽管可能丢失数据，但我知道自己在做什么，所以无论如何都要进行此转换。”（不过，请确保你*确实*知道自己在做什么。）

例如，图 18-6 展示了将两个 `ushort` 类型的值强制转换为 `byte` 类型的表达式。第一种情况没有数据丢失。第二种情况丢失了最高有效位，得到值 85 —— 这显然与源值 1,365 不相等。

**图 18-6.** *将 ushort 强制转换为 byte*

图中代码的输出如下：

```
sb: 10 = 0xA
sb: 85 = 0x55
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 转换的类型

数值类型和引用类型有许多标准的预定义转换。其类别如图 18-7 所示。

- 除了标准转换，你还可以为用户自定义类型定义隐式转换和显式转换。
- 还有一种称为*装箱*的预定义转换类型，它将任意值类型转换为：
  - `object` 类型
  - `System.ValueType` 类型
- *拆箱*将装箱后的值转换回其原始类型。

**图 18-7.** *转换的类型*

### 数值转换

任何数值类型都可以转换为其他任何数值类型，如图 18-8 所示。其中一些是隐式转换，另一些是显式转换。

**图 18-8.** *数值转换*

### 隐式数值转换

隐式数值转换如图 18-9 所示。


# 转换

- 如果从源类型到目标类型存在一条沿着箭头的路径，则存在从源类型到目标类型的*隐式转换*。
- 任何从源类型到目标类型没有沿着箭头的路径进行的数值转换都必须是*显式转换*。

该图表明，正如您所期望的那样，占用较少位数的数值类型到占用较多位数的数值类型之间存在隐式转换。

**图 18-9.** *数值隐式转换*

## 溢出检查上下文

您已经看到，显式转换可能会丢失数据，并且无法在目标类型中等效地表示源值。C# 允许您选择在进行这类转换时，运行时是否应检查结果是否溢出。它通过 `checked` 运算符和语句来实现。

- 一段代码是否进行溢出检查称为其*溢出检查上下文*。
  - 如果将表达式或代码段指定为 `checked`，则如果转换产生溢出，CLR 将引发 `OverflowException` 异常。
  - 如果代码未指定为 `checked`，则无论是否溢出，转换都将继续进行。
- 默认的溢出检查上下文是*不检查*。

### checked 和 unchecked 运算符

`checked` 和 `unchecked` 运算符用于控制表达式的溢出检查上下文，该表达式放在一对括号之间。语法如下：

`checked (表达式)`

`unchecked (表达式)`

例如，以下代码执行相同的转换——首先在 `checked` 运算符中，然后在 `unchecked` 运算符中。

- 在 `unchecked` 上下文中，溢出被忽略，得到值 208。
- 在 `checked` 上下文中，会引发 `OverflowException` 异常。

```csharp
ushort sh = 2000;
byte sb;
sb = unchecked((byte)sh); // 丢失高位
Console.WriteLine("sb: {0}", sb);
sb = checked((byte)sh); // 引发 OverflowException
Console.WriteLine("sb: {0}", sb);
```

此代码产生以下输出：

```
sb: 208
Unhandled Exception: System.OverflowException: Arithmetic operation resulted in an overflow.
   at Test1.Test.Main() in C:\Programs\Test1\Program.cs:line 21
```

### checked 和 unchecked 语句

上一节中介绍的 `checked` 和 `unchecked` *运算符*作用于括号内的单个表达式。而 `checked` 和 `unchecked` *语句*执行相同的功能，但控制代码块中的所有转换，而不是单个表达式。

`checked` 和 `unchecked` 语句可以嵌套到任意级别。

例如，以下代码使用 `checked` 和 `unchecked` 语句，并产生与上一示例（使用 `checked` 和 `unchecked` 表达式）相同的结果。但在此例中，受到影响的是代码块，而不仅仅是表达式。

```csharp
byte sb;
ushort sh = 2000;
unchecked // 设置为 unchecked
{
    sb = (byte)sh;
    Console.WriteLine("sb: {0}", sb);
}
checked // 设置为 checked
{
    sb = (byte)sh;
    Console.WriteLine("sb: {0}", sh);
}
```

## 显式数值转换

您已经看到，由于不可能丢失数据，隐式转换会自动将源表达式转换为目标类型。然而，对于显式转换，存在丢失数据的可能性——因此，作为程序员，了解转换在发生数据丢失时如何处理非常重要。

在本节中，您将了解各种类型的显式数值转换。


图 18-10 展示了图 18-8 所示显式转换的子集。

**图 18-10.** *显式数值转换* 整数到整数

图 18-11 展示了整数到整数显式转换的行为。在检查上下文（checked）中，若转换导致数据丢失，操作会引发`OverflowException`异常。在未检查上下文（unchecked）中，任何丢失的位都不会被报告。

**图 18-11.** *整数类型到整数类型的显式转换*

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 407 页 2006 年 11 月 20 日 星期一 下午 3:29

第 18 章 转换

**407**

float 或 double 到整数类型

当将浮点类型转换为整数类型时，值将向零舍入为最接近的整数。图 18-12 说明了转换条件。如果舍入后的值不在目标类型的范围内，则：

- 若溢出检查上下文为 checked，CLR 会引发 `OverflowException` 异常。
- 若上下文为 unchecked，C# 未定义其值应为多少。

**图 18-12.** *将 float 或 double 转换为整数类型* decimal 到整数类型

从 `decimal` 转换为整数类型时，如果结果值不在目标类型范围内，CLR 会引发 `OverflowException` 异常。图 18-13 说明了转换条件。

**图 18-13.** *将 decimal 转换为整数类型*

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 408 页 2006 年 11 月 20 日 星期一 下午 3:29

**408**

第 18 章 转换

double 到 float

`float` 类型值占用 32 位，`double` 类型值占用 64 位。`double` 类型值将舍入为最接近的 `float` 类型值。图 18-14 说明了转换条件。

- 如果值太小而无法用 `float` 表示，则值设置为正零或负零。
- 如果值太大而无法用 `float` 表示，则值设置为正无穷大或负无穷大。

**图 18-14.** *将 double 转换为 float*

float 或 double 到 decimal

图 18-15 显示了从浮点类型转换为 `decimal` 的转换条件。

- 如果值太小而无法用 `decimal` 类型表示，则结果设置为 0。
- 如果值太大，CLR 会引发 `OverflowException` 异常。

**图 18-15.** *将 float 或 double 转换为 decimal*

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 409 页 2006 年 11 月 20 日 星期一 下午 3:29

第 18 章 转换

**409**

decimal 到 float 或 double

从 `decimal` 到浮点类型的转换总是成功，但可能会损失精度。图 18-16 显示了转换条件。

**图 18-16.** *将 decimal 转换为 float 或 double*

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 410 页 2006 年 11 月 20 日 星期一 下午 3:29

**410**

第 18 章 转换

**引用转换**

现在你已经很清楚，引用类型对象在内存中由两部分组成：引用和数据。

- 引用携带的部分信息是*它所指向数据的类型*。
- 引用转换接受一个源引用，并返回一个指向堆中同一位置的引用，但将其“标记”为不同的类型。

例如，下面的代码展示了两个引用变量 `MyVar1` 和 `MyVar2`，它们指向内存中的同一个对象。该代码如图 18-17 所示。

- 对 `MyVar1` 而言，它引用的对象看起来像类型 `B` 的对象——事实也确实如此。
- 对 `MyVar2` 而言，同一个对象看起来像类型 `A` 的对象。
  – 尽管它实际指向的是一个类型 `B` 的对象，但它无法看到 `B` 中扩展 `A` 的那部分成员，因此无法看到 `Field2`。
  – 因此，第二个 `WriteLine` 语句会导致编译错误。

请注意，这里的“转换”并不会改变 `MyVar1`。

```
class A { public int Field1; }

class B: A { public int Field2; }

class Program {

static void Main( )
{
    B MyVar1 = new B();
```

将 `MyVar1` 的引用作为类 `A` 的引用返回。

```
↓

A MyVar2 = (A) MyVar1;

Console.WriteLine("{0}", MyVar2.Field1); // Fine
Console.WriteLine("{0}", MyVar2.Field2); // Compile error!

} ↑

} MyVar2 can’t see Field2.
```

## 第 18 章 —— 转换

**图 18-17.** *引用转换返回与对象关联的不同类型。*

### 隐式引用转换

正如语言会自动为你执行隐式数值转换一样，也存在隐式引用转换。图 18-18 展示了这些转换。

- 所有引用类型都可以隐式转换为 `object` 类型。
- 任何接口都可以隐式转换为它所派生的接口。
- 一个类可以隐式转换为
  - 其派生链中的任何类
  - 它所实现的任何接口

**图 18-18.** *类和接口的隐式转换*

委托可以隐式转换为图 18-19 中所示的 .NET BCL 类和接口。

一个元素类型为 `Ts` 的数组 `ArrayS` 可以隐式转换为
- 图 18-19 中所示的 .NET BCL 类和接口。
- 另一个元素类型为 `Tt` 的数组 `ArrayT`，前提是*所有*以下条件都成立：
  - 两个数组具有相同的维数。
  - 元素类型 `Ts` 和 `Tt` 是引用类型——*不是*值类型。
  - 类型 `Ts` 和 `Tt` 之间存在*隐式*转换。

**图 18-19.** *委托和数组的隐式转换*

### 显式引用转换

显式引用转换是从通用类型到更具体类型的引用转换。

- 显式转换包括
  - 从 `object` 到任何引用类型的转换
  - 从基类到其派生类的转换
- 显式引用转换可通过反转图 18-18 和图 18-19 中的每一个箭头来说明。

如果允许这种类型的转换而不加限制，你很容易尝试引用内存中并不实际存在的类的成员。不过，编译器*确实*允许这些类型的转换。然而，在运行时遇到它们时，系统会引发异常。

例如，图 18-20 中的代码将基类 `A` 的引用转换为其派生类 `B`，并将其赋值给变量 `MyVar2`。

- 如果 `MyVar2` 试图访问 `Field2`，它将试图访问对象中“B 部分”的一个字段，而该部分并不在内存中——从而导致内存错误。
- 运行时将捕获此不当转换并引发 `InvalidCastException` 异常。但请注意，它并*不会*导致编译错误。

**图 18-20.** *无效转换引发运行时异常。*

### 有效的显式引用转换

有三种情况下显式引用转换会在运行时成功——即不会引发 `InvalidCastException` 异常。

第一种情况是显式转换是多余的——即语言无论如何都会为你执行隐式转换。例如，在下面的代码中，显式转换是多余的，因为总是存在从派生类到其某个基类的隐式转换。

```
class A { }
class B: A { }
...
B MyVar1 = new B();
A MyVar2 = (A) MyVar1; // Cast is unnecessary; A is the base class of B.
```


# 转换

第二种情况是源引用为 `null`。例如，在下面的代码中，尽管将基类引用转换为派生类引用通常是不安全的，但由于源引用的值为 `null`，因此允许进行此转换。

```
class A { }

class B: A { }

...

A MyVar1 = null;
B MyVar2 = (B) MyVar1; // Allowed because MyVar1 is null
```

第三种情况是源引用所指向的*实际数据*可以安全地隐式转换。下面的代码展示了一个示例，图 18-21 对该代码进行了说明。

- 第二行中的隐式转换使得 `MyVar2` “认为”它指向的是类型 `A` 的数据，而实际上它指向的是类型 `B` 的数据对象。
- 第三行中的显式转换是将基类引用强制转换为某个派生类的引用。通常情况下这会引发异常。然而，在此示例中，被指向的对象实际上是一个*类型为* `B` *的数据项*。

```
B MyVar1 = new B();
A MyVar2 = MyVar1; // Implicitly cast MyVar1 to type A.
B MyVar3 = (B)MyVar2; // This cast is fine because the data is of type B.
```

*图 18-21. 强制转换为安全类型*

## 装箱转换

所有 C# 类型（包括值类型）都派生自 `object` 类型。然而，值类型是高效、轻量级的类型，默认情况下不包含其在堆中的对象组件。但是当需要对象组件时，你可以使用*装箱（boxing）*，这是一种隐式转换，它接受一个值类型值，在堆中从中创建一个完整的引用类型对象，并返回对该对象的引用。

例如，图 18-22 展示三行代码。

- 前两行代码声明并初始化值类型变量 `i` 和引用类型变量 `oi`。
- 在第三行代码中，你想要将变量 `i` 的值赋给 `oi`。但 `oi` 是一个引用类型变量，必须被赋值为堆中某个对象的引用。而变量 `i` 是值类型，并*没有*指向堆中对象的引用。
- 因此，系统通过以下步骤对 `i` 的值进行*装箱*：
  - 在堆中创建一个 `int` 类型的对象
  - 将 `i` 的值复制到该 `int` 对象
  - 将该 `int` 对象的引用返回给 `oi`，以存储为其引用

*图 18-22. 装箱从值类型创建一个完整的引用类型对象*

### 装箱会创建一个副本

关于装箱的一个常见误解是认为它会对被装箱的项进行某种操作。实际上并非如此。它返回该值的一个引用类型*副本*。装箱过程之后，该值存在两个副本——原始值类型副本和引用类型副本——每个副本都可以被独立操作。

例如，下面的代码展示了如何独立操作每个值副本。图 18-23 对该代码进行了说明。

- 第一行定义了值类型变量 `i` 并初始化为 `10`。
- 第二行创建引用类型变量 `oi`，并用变量 `i` 的装箱副本对其初始化。
- 最后三行代码展示了 `i` 和 `oi` 被独立操作。

```
int i = 10; // Create and initialize value type Box i and return the reference to oi.

↓

object oi = i; // Create and initialize reference type
Console.WriteLine("i: {0}, io: {1}", i, oi);

i = 12;
oi = 15;
Console.WriteLine("i: {0}, io: {1}", i, oi);
```

此代码产生以下输出：

```
i: 10, io: 10
i: 12, io: 15
```

*图 18-23. 装箱创建一个可被独立操作的副本*


# 第 18 章：转换

## 装箱转换

图 18-24 展示了装箱转换。任何值类型 `ValueTypeS` 都可以隐式转换为 `object`、`System.ValueType` 或 `InterfaceT` 中的任意类型——只要 `ValueTypeS` 实现了 `InterfaceT`。

图 18-24. 装箱是值类型的隐式转换

## 拆箱转换

*拆箱*是将装箱对象转换回其值类型的过程。

- 拆箱是显式转换。
- 系统在将值拆箱为 `ValueTypeT` 时执行以下步骤：
  - 检查正在拆箱的对象是否确实是类型 `ValueTypeT` 的装箱值。
  - 将对象的值复制到变量中。

例如，以下代码演示了拆箱值的示例。

- 值类型变量 `i` 被装箱并赋给引用类型变量 `oi`。
- 然后变量 `oi` 被拆箱，其值赋给值类型变量 `j`。

```
static void Main()
{
    int i = 10;
    // Box i and assign its reference to oi.
    object oi = i;
    // Unbox oi and assign its value to j.
    int j = (int) oi;
    Console.WriteLine("i: {0}, oi: {1}, j: {2}", i, oi, j);
}
```

此代码产生以下输出：

```
i: 10, oi: 10, j: 10
```

尝试将值拆箱为原始类型之外的其他类型会引发 `InvalidCastException` 异常。

## 拆箱转换

图 18-25 展示了拆箱转换。

## 用户定义转换

除了标准转换之外，您还可以为自己的类和结构定义隐式和显式转换。

用户定义转换的语法如下所示。

- 隐式和显式转换声明的语法相同，只是关键字 `implicit` 或 `explicit` 不同。
- 修饰符 `public` 和 `static` 是必需的。

```
public static implicit operator TargetType ( SourceType Identifier )
{
    ...
    return ObjectOfTargetType;
}
```

例如，下面展示了一个转换方法的语法示例，该方法将 `Person` 类型的对象转换为 `int`。

```
public static implicit operator int(Person p)
{
    return p.Age;
}
```

### 用户定义转换的约束

用户定义转换有一些重要的约束。最重要的如下：

- 只能为类和结构定义用户定义转换。
- 不能重新定义标准的隐式或显式转换。
- 对于源类型 `S` 和目标类型 `T`，以下条件成立：
  - `S` 和 `T` 必须是不同的类型。
  - `S` 和 `T` 不能通过继承相关联。也就是说，`S` 不能派生自 `T`，`T` 也不能派生自 `S`。
  - `S` 和 `T` 都不能是接口类型或 `object` 类型。
  - 转换运算符必须是 `S` 或 `T` 的成员。
- 不能为相同的源类型和目标类型声明两个转换（一个隐式，一个显式）。

### 用户定义转换示例

以下代码定义了一个名为 `Person` 的类，其中包含一个人的姓名和年龄（以年为单位）。该类还定义了两个隐式转换。第一个将 `Person` 对象转换为 `int` 值。目标 `int` 值是该人的年龄。第二个将 `int` 转换为 `Person` 对象。

```
class Person
{
    public string Name;
    public int Age;

    public Person(string name, int age) {
        Name = name;
        Age = age;
    }

    public static implicit operator int(Person p) { // Convert Person to int
        return p.Age;
    }

    public static implicit operator Person(int i) { // Convert int to Person
        return new Person("Nemo", i);
    }
}

class Program {
    static void Main( )
    {
```

## 第 18 章 ■ 转换

```
Person Bill = new Person( "Bill", 25);
```

将 `Person` 对象转换为 `int`。

↓

```
int age = Bill;
Console.WriteLine("Person Info: {0}, {1}", Bill.Name, age);
```

将 `int` 转换为 `Person` 对象。

↓

```
Person Anon = 35;
Console.WriteLine("Person Info: {0}, {1}", Anon.Name, Anon.Age);
}
}
```

这段代码产生以下输出：

```
Person Info: Bill, 25
Person Info: Nemo, 35
```

如果你将同样的转换运算符定义为 `explicit` 而非 `implicit`，那么就需要使用强制转换表达式来执行转换，如下所示：

... ↓

```
public static explicit operator int( Person p ) {
    return p.Age;
}
```

...

```
static void Main( )
{
    ... 需要强制转换表达式
    ↓
    int age = (int) Bill;
    ...
```

### 评估用户定义的转换

到目前为止讨论的用户定义转换都是直接将源类型转换为目标类型的对象，一步完成，如图 18-26 所示。

**图 18-26.** *单步用户定义转换*

但用户定义转换在完整转换过程中最多可以包含三个步骤。图 18-27 展示了这些阶段，包括：

- 前置标准转换
- 用户定义转换
- 后续标准转换

链条中*永远*不会出现多个用户定义转换。

**图 18-27.** *多步用户定义转换*

### 多步用户定义转换示例

以下代码声明了类 `Employee`，它派生自类 `Person`。

- 由于存在从类 `Person` 到 `int` 的用户定义转换，那么如果存在从 `Employee` 到 `Person` 的标准转换以及从 `int` 到 `float` 的标准转换，就可以将 `Employee` 转换为 `float`。
  - 存在从 `Employee` 到 `Person` 的标准转换，因为 `Employee` 派生自 `Person`。
  - 存在从 `int` 到 `float` 的标准转换，因为这是一次隐式数值转换。
- 由于链条的三个部分都存在，因此可以将 `Employee` 转换为 `float`。

```
class Employee : Person { }

class Person
{
    public string Name;
    public int Age;

    // Convert a Person object to an int
    public static implicit operator int(Person p) {
        return p.Age;
    }
}

class Program
{
    static void Main( )
    {
        Employee Bill = new Employee();
        Bill.Name = "William"; Bill.Age = 25;

        // Convert an Employee to a float.
        ↓
        float FVar1 = Bill;
        Console.WriteLine("Person Info: {0}, {1}", Bill.Name, FVar1);
    }
}
```

图 18-28 演示了该转换。

**图 18-28.** *将 `Employee` 转换为 `float`*

### `is` 运算符

如前所述，某些转换尝试会失败，并在运行时引发 `InvalidCastException` 异常。与其盲目尝试转换，不如使用 `is` 运算符检查转换是否能成功完成。

`is` 运算符的语法如下，其中 *Expr* 是源表达式：

返回 `bool`

↓

`Expr is TargetType`

如果 `Expr` 能够通过以下任一方式成功转换为目标类型，则运算符返回 `true`：

- 引用转换
- 装箱转换
- 拆箱转换

例如，在下面的代码中，使用 `is` 运算符检查类型为 `Employee` 的变量 `Bill` 是否可以转换为类型 `Person`，然后采取相应操作。

```
class Employee : Person { }

class Person {
    public string Name = "Anonymous";
    public int Age = 25;
}

class Program {
    static void Main()
    {
        Employee Bill = new Employee();
        Person p;

        // Check if variable Bill can be converted to type Person
        if( Bill is Person ) {
            p = Bill;
```


```csharp
Console.WriteLine("Person Info: {0}, {1}", p.Name, p.Age);

}
}
}
```

`is` 运算符只能用于引用转换、装箱和拆箱转换，不能用于用户定义的转换。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 18 章：转换

### as 运算符

`as` 运算符类似于强制转换运算符，区别在于它不会引发异常。如果转换失败，它不是引发异常，而是将目标引用设置为 `null`。

`as` 运算符的语法如下，其中：

- `Expr` 是源表达式。
- `TargetType` 是目标类型，必须是引用类型。

返回一个引用

↓

`Expr as TargetType`

由于 `as` 运算符返回一个引用表达式，因此它可以用作赋值操作的源。

例如，将 `Employee` 类型的变量 `Bill` 使用 `as` 运算符转换为 `Person` 类型，并赋给 `Person` 类型的变量 `p`。然后在使用前检查 `p` 是否为 `null`。

```csharp
class Employee : Person { }

class Person {
    public string Name = "Anonymous";
    public int Age = 25;
}

class Program {
    static void Main()
    {
        Employee Bill = new Employee();
        Person p;
        p = Bill as Person;
        if( p != null )
        {
            Console.WriteLine("Person Info: {0}, {1}", p.Name, p.Age);
        }
    }
}
```

`as` 运算符只能用于引用转换和装箱转换，不能用于用户定义的转换或转换为值类型。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 19 章：泛型

泛型

什么是泛型？

C# 中的泛型

泛型类

声明泛型类

创建构造类型

创建变量和实例

类型参数的约束

泛型结构

泛型接口

泛型委托

泛型方法

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 什么是泛型？

借助目前所学的语言构造，您可以构建许多不同类型的强大对象。这主要是通过声明封装所需行为的类，然后创建这些类的实例来实现的。

到目前为止，类声明中使用的所有类型都是具体类型——要么是程序员定义的，要么是语言或 BCL 提供的。然而，有时如果能够“提炼”或“重构”类的行为，并将其不仅应用于已编码的数据类型，还能应用于其他类型，那么该类将更加有用。

泛型正是为此而生。您可以重构代码并增加一层抽象，使得针对某些类型的代码，数据类型不再是硬编码的。这特别适用于有多段代码执行相同指令但操作不同数据类型的情况。

这听起来可能相当抽象，因此我们将从一个例子入手，让概念更清晰。

### 一个栈的示例

假设您首先编写了以下代码，声明了一个名为 `MyIntStack` 的类，它实现了一个 `int` 类型的栈。您可以向栈中压入 `int` 值，也可以弹出它们。

```csharp
class MyIntStack // Stack for ints
{
    int StackPointer = 0;
    int[] StackArray;               // Array of int
    public void Push( int x )       // Input type: int
    {
        ...
    }
    public int Pop()                // Return type: int
    {
        ...
    }
    ...
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

现在假设您希望对 `float` 类型的值实现相同的功能。有几种方法可以做到这一点。一种方法是执行以下步骤生成后续代码：

- 复制并粘贴 `MyIntStack` 类的代码。
- 将类名改为 `MyFloatStack`。
- 在类声明中将所有适当的 `int` 声明改为 `float` 声明。

```csharp
class MyFloatStack // Stack for floats
{
    int StackPointer = 0;
```



# C# 中的泛型

随着 C# 2.0 的发布，微软引入了*泛型*特性，它提供了一种更优雅的方式，让同一套代码能够适用于多种类型。泛型允许你声明*类型参数化*的代码，之后可以用不同的类型来实例化它。这意味着你可以编写带有“类型占位符”的代码，然后在创建类的实例时提供*实际*类型。

至此，你应该已经很熟悉“类型不是对象，而是对象的模板”这一概念。同理，泛型类型也不是类型，而是类型的模板。图 19-1 展示了这一点。

**图 19-1.** *泛型类型是类型的模板。*

C# 提供了五种泛型：类、结构、接口、委托和方法。

注意，前四种是类型，而方法是成员。

图 19-2 展示了泛型类型与其他已介绍的类型之间的关系。

**图 19-2.** *泛型与用户定义类型*

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 430 页 2006 年 11 月 20 日 星期一 下午 3:29

**430**

第 19 章 ■ 泛 型

---

## 继续示例

在刚才展示的栈示例中，`MyIntStack` 和 `MyFloatStack` 这两个类，除了处理栈所保存值类型的位置之外，类的声明主体完全相同。

- 在 `MyIntStack` 中，这些位置由 `int` 类型占据。
- 在 `MyFloatStack` 中，这些位置由 `float` 类型占据。

你可以通过以下步骤，从 `MyIntStack` 创建一个泛型类：

- 取 `MyIntStack` 类的声明，不把 `float` 替换成 `int`，而是替换成占位符 `T`。
- 将类名改为 `MyStack`。
- 在类名后面加上字符串 `<T>`。

结果得到以下泛型类声明。尖括号加上 `T` 组成的字符串表示 `T` 是类型的占位符（不一定非得是字母 `T`，可以是任何标识符）。在类声明主体中凡是出现 `T` 的地方，编译器都需要用一个实际的类型来替换。

```csharp
class MyStack<T>
{
    int StackPointer = 0;
    T[] StackArray;
    public void Push(T x) {...}
    public T Pop() {...}
    ...
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 432 页 2006 年 11 月 20 日 星期一 下午 3:29

**432**

第 19 章 ■ 泛 型

## 泛型类

既然已经看过一个泛型类的例子，现在让我们更详细地了解泛型类，看看它们是如何创建和使用的。

当你创建和使用自己的普通非泛型类时，过程包含两个步骤：声明类和创建类的实例。但泛型类是类的模板，而不是实际的类——因此你必须先从它们构造出实际的类类型。然后，你可以从这些构造的类类型创建引用和实例。

图 19-3 从高层次说明了这一过程。如果现在还不是很清楚，别担心——后续各节会逐一讲解。

**1.** 声明一个类，为其中某些类型使用占位符。


## 2. 提供*实际*类型来替换占位符。这样你就得到了一个实际的类定义，所有“空白”都被填补好了。

## 3. 从“填补好的”类定义创建实例。

**图 19‑3.** *从泛型类型创建实例*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 声明泛型类

声明一个简单的泛型类很像声明一个普通类，区别如下：

- 在类名后面放置一对尖括号。
- 在尖括号之间，放置一个逗号分隔的占位符列表，这些占位符代表类型，可按需提供。这些被称为*类型参数*。
- 在泛型类声明的整个主体中使用这些类型参数，来表示应该被替换进来的类型。

例如，下面的代码声明了一个名为 `SomeClass` 的泛型类。类型参数列在尖括号之间，然后在声明的整个主体中使用，就好像它们是真实的类型一样。

```
类型参数
↓
class SomeClass < T1, T2 >
{
    // 通常，这些位置会使用类型。
    ↓               ↓
    public T1 SomeVar = new T1();
    public T2 OtherVar = new T2();
} ↑               ↑
// 通常，这些位置会使用类型。
```

没有特殊关键字来标记泛型类声明。类型参数列表的存在将泛型类声明与普通类声明区分开来。

## 创建构造类型

不能直接从泛型类创建类对象。首先，你需要告诉编译器应该用哪些*实际*类型来替换占位符（类型参数）。编译器接收这些实际类型并创建一个模板，然后从这个模板创建实际的类对象。

要从泛型类构造一个类类型，列出类名并在尖括号中提供真实类型，以替换类型参数。这些用于替换类型参数的真实类型被称为*类型实参*。

```
类型实参
↓
SomeClass< short, int >
```

编译器接收类型实参，并将它们替换到泛型类主体中对应的类型参数位置，从而生成*构造类型*——然后从该构造类型创建实际的类实例。

**图 19‑4.** *为泛型类的所有类型参数提供类型实参，将生成一个构造类，从中可以创建实际的类对象。*

**图 19‑5** 说明了*类型参数*和*类型实参*之间的区别。

- 泛型类声明拥有类型参数。
- 类型实参是你在创建构造类型时提供的实际类型。

**图 19‑5.** *类型参数与类型实参的对比*

## 创建变量和实例

构造类类型在创建引用和实例时与普通类型的用法完全相同。

例如，下面的代码展示了两个类对象的创建。

- 第一行展示了从一个普通的、非泛型类创建对象。你现在应该对这种形式非常熟悉。
- 第二行展示了从泛型类 `SomeClass` 创建对象，使用类型 `short` 和 `int` 进行实例化。其形式与上一行完全类似，只是用构造类形式替代了普通类名。

```
MyNonGenClass MyNGC = new MyNonGenClass();
SomeClass<short, int> MySc = new SomeClass<short, int>();
```

根据您提供的上下文，以下是给定英文文本的中文翻译，严格遵循了注意事项中的格式要求（保留粗体、斜体、代码、链接、列表、表格、代码块等）。

---

与非泛型类一样，引用和实例可以分开创建，如图 19-6 所示。该图还显示，内存中的情况与非泛型类完全相同。

-   泛型类声明下方的第一行为变量 `MyClass` 在栈上分配了一个引用，其值为 `null`。
-   第二行在堆上分配了一个实例，并将其引用赋值给该变量。

**图 19-6.** *使用构造类型创建引用和实例*

同一个泛型类可以构造出许多不同的类类型。每一个都是独立的类类型，就像它们各自有独立的非泛型类声明一样。

例如，以下代码展示了从泛型类 `SomeClass` 创建两个类型的过程。代码如图 19-7 所示。

-   一个类型使用 `short` 和 `int` 类型构造。
-   另一个类型使用 `int` 和 `long` 类型构造。

```csharp
class SomeClass<T1, T2> // 泛型类
{
    ...
}

class Program // 程序
{
    static void Main() // Main 方法
    {
        SomeClass<short, int> First =   // 构造类型
            new SomeClass<short, int>();
        SomeClass<int, long> Second =   // 构造类型
            new SomeClass<int, long>();
        ...
    }
}
```

**图 19-7.** *从泛型类创建的两个构造类*

## 使用泛型的栈示例

以下代码展示了使用泛型实现的栈示例。`Main` 方法定义了两个变量：`StackInt` 和 `StackString`。这两个构造类型分别使用 `int` 和 `string` 作为类型实参创建。

```csharp
class MyStack<T>
{
    T[] StackArray;
    int StackPointer = 0;

    public void Push(T x)
    {
        if (!IsStackFull)
            StackArray[StackPointer++] = x;
    }

    public T Pop()
    {
        return (!IsStackEmpty)
            ? StackArray[--StackPointer]
            : StackArray[0];
    }

    const int MaxStack = 10;
    bool IsStackFull { get { return StackPointer >= MaxStack; } }
    bool IsStackEmpty { get { return StackPointer <= 0; } }

    public MyStack()
    {
        StackArray = new T[MaxStack];
    }

    public void Print()
    {
        for (int i = StackPointer - 1; i >= 0; i--)
            Console.WriteLine(" Value: {0}", StackArray[i]);
    }
}

class Program
{
    static void Main()
    {
        MyStack<int> StackInt = new MyStack<int>();
        MyStack<string> StackString = new MyStack<string>();
        StackInt.Push(3);
        StackInt.Push(5);
        StackInt.Push(7);
        StackInt.Print();
        StackString.Push("This is fun");
        StackString.Push("Hi there! ");
        StackString.Print();
    }
}
```

该代码产生以下输出：

```plain
Value: 7
Value: 5
Value: 3
Value: Hi there!
Value: This is fun
```

## 比较泛型栈与非泛型栈

表 19-1 总结了最初的栈（非泛型版本）与最终的栈（泛型版本）之间的一些差异。图 19-8 展示了其中部分差异。

**表 19-1.** *非泛型栈与泛型栈的差异*

| | 非泛型 | 泛型 |
| - | - | - |
| 源代码大小 | 更大：需要为每种类型编写新的实现。 | 更小：无论有多少构造类型，只需一个实现。 |
| 可执行文件大小 | 每个栈的编译版本都会存在，无论是否使用。 | 可执行文件中只存在那些有构造类型的类型。 |
| 编写难易度 | 更容易编写。 | 较难编写。 |
| 维护难度 | 维护时更容易出错，因为所有更改都需要应用到每个适用的类型。 | 维护更容易，因为只需修改一处。 |

**图 19-8.** *非泛型栈与泛型栈的对比*

[www.it-ebooks.info](http://www.it-ebooks.info/)


# 类型参数的约束

在泛型栈示例中，栈除了存储和弹出包含的项之外，不对这些项做任何操作。它不会尝试添加、比较或执行任何需要使用项自身操作的操作。这是有充分理由的。

由于泛型栈不知道它将存储的项的类型，因此它无法知道该类型实现了哪些成员。

然而，所有 C# 对象最终都派生自 `object` 类，因此栈对其存储的项唯一能确定的是它们实现了 `object` 类的成员。这些成员包括 `ToString()`、`Equals()` 和 `GetType()` 方法。除此之外，它无法知道还有哪些成员可用。

只要你的代码不访问它所处理的类型的对象（或者只要它坚持使用 `object` 类型的成员），你的泛型类就可以处理*任何*类型。满足此约束的类型参数称为*无界类型参数*。但是，如果你的代码尝试使用任何其他成员，编译器将产生错误消息。

例如，以下代码声明了一个名为 `Simple` 的类，其中包含一个名为 `LessThan()` 的方法，该方法接受两个泛型类型变量。`LessThan()` 尝试返回使用小于运算符的结果。但并非所有类都实现小于运算符，因此编译器会产生错误消息。

```
class Simple<T>
{
    static public bool LessThan(T i1, T i2)
    {
        return i1 < i2; // 错误
    }
    ...
}
```

为了使泛型更有用，你需要能够向编译器提供关于哪些类型可作为类型实参接受的附加信息。这些附加信息称为*约束*。只有满足约束的实参才能替换类型形参。

## where 子句

约束以 `where` 子句的形式列出。

- 每个具有约束的类型形参都有自己的 `where` 子句。
- 如果一个类型形参有多个约束，它们将在 `where` 子句中列出，用逗号分隔。

`where` 子句的语法如下：

`where 类型形参 : 约束, 约束, ...`

关于 `where` 子句的要点如下：

- 它们列在类型形参列表的右尖括号之后。
- 它们之间不用逗号或任何其他标记分隔。
- 它们可以按任意顺序列出。
- 标记 `where` 不是关键字，因此你可以在其他上下文中使用它。

例如，以下泛型类具有三个类型形参。`T1` 是无界的。对于 `T2`，只有 `Customer` 类型或从 `Customer` 派生的类才能用作类型实参。对于 `T3`，只有实现 `IComparable` 接口的类才能用作类型实参。

```
class MyClass<T1, T2, T3>
    where T2 : Customer    // T2 的约束
    where T3 : IComparable // T3 的约束
{
    ...
}
```

## 约束类型和顺序

共有五种类型的约束。下表列出了它们。

| 约束类型 | 描述 |
|----------------|-------------|
| `ClassName` | 只有此类型的类或从其派生的类才能用作类型实参。 |
| `class` | 任何引用类型（包括类、数组、委托和接口）都可以用作类型实参。 |
| `struct` | 任何值类型都可以用作类型实参。 |
| `InterfaceName` | 只有此接口或实现此接口的类型才能用作类型实参。 |
| `new()` | 任何具有公共无参数构造函数的类型都可以用作类型实参。这称为构造函数约束。 |


## 泛型结构

`where` 子句可按任意顺序列出。但 `where` 子句中的约束必须按特定顺序排列，如图 19-9 所示。

- 最多只能有一个主约束，如果有，必须放在第一位。
- 可以有任意数量的 `接口名` 约束。
- 如果存在构造函数约束，则必须放在最后。

**图 19-9.** *如果类型参数有多个约束，它们必须按此顺序排列。*

以下声明展示了 `where` 子句的示例：

```
class SortedList<S>
where S: IComparable<S> { ... }
```

```
class LinkedList<M,N>
where M : IComparable<M>
where N : ICloneable { ... }
```

```
class MyDictionary<KeyType, ValueType>
where KeyType : IEnumerable,
new() { ... }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

与泛型类一样，泛型结构也可以有类型参数和约束。泛型结构的规则和条件与泛型类相同。

例如，以下代码声明了一个名为 `PieceOfData` 的泛型结构，它存储和检索一段数据，其类型在构造类型时确定。

`Main` 方法创建了两个构造类型的对象——一个使用 `int`，另一个使用 `string`。

```
struct PieceOfData<T> // 泛型结构
{
    public PieceOfData(T value) { _Data = value; }
    private T _Data;
    public T Data
    {
        get { return _Data; }
        set { _Data = value; }
    }
}

class Program
{
    static void Main()
    { ↓
        PieceOfData<int> IntData = new PieceOfData<int>(10);
        PieceOfData<string> StringData = new PieceOfData<string>("Hi there.");
        ↑
        构造类型
        Console.WriteLine("IntData = {0}", IntData.Data);
        Console.WriteLine("StringData = {0}", StringData.Data);
    }
}
```

该代码生成以下输出：

```
IntData = 10
StringData = Hi there.
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 泛型接口

泛型接口允许你编写这样的接口：其成员的参数和返回类型是泛型类型参数。泛型接口的声明与非泛型接口声明类似，只是在接口名称后的尖括号中增加了类型参数列表。

例如，以下代码声明了一个名为 `IMyIfc` 的泛型接口，该接口声明了一个方法。

- 泛型类 `Trivial` 实现了这个泛型接口。
- `Main` 方法实例化了两个泛型类的对象：一个使用 `int` 类型，另一个使用 `string` 类型。

类型参数

↓

```
interface IMyIfc<T> // 泛型接口
{
    T ReturnIt(T inValue);
}
```

类型参数     泛型接口

↓                 ↓

```
class Trivial<S> : IMyIfc<S> // 泛型类
{
    public S ReturnIt(S inValue) // 实现接口
    {
        return inValue;
    }
}

class Program
{
    static void Main()
    {
        Trivial<int> TrivInt = new Trivial<int>();
        Trivial<string> TrivString = new Trivial<string>();
        Console.WriteLine("{0}", TrivInt.ReturnIt(5));
        Console.WriteLine("{0}", TrivString.ReturnIt("Hi there."));
    }
}
```

该代码的输出如下：

```
Hi there.
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 使用泛型接口的示例

以下示例展示了泛型接口的另外两个能力：

- 与其他泛型一样，用不同类型参数实例化的同一泛型接口的不同实例是不同的接口。
- 你可以在*非泛型类型*中实现泛型接口。

例如，以下代码与上一个示例类似，但此处的 `Trivial` 是一个*非泛型*类，它实现了一个泛型接口。实际上，它实现了 `IMyIfc` 的两个实例：一个用 `int` 类型实例化，另一个用 `string` 类型实例化。

```
interface IMyIfc<T> // 泛型接口
{
    T ReturnIt(T inValue);
}
```

来自同一泛型接口的两个不同接口

↓                 ↓

```csharp
class Trivial : IMyIfc<int>, IMyIfc<string> // 非泛型类
{
    public int ReturnIt(int inValue) // 实现 int 接口
    {
        return inValue;
    }
    public string ReturnIt(string inValue) // 实现 string 接口
    {
        return inValue;
    }
}

class Program
{
    static void Main()
    {
        Trivial TrivInt = new Trivial();
        Trivial TrivString = new Trivial();
        Console.WriteLine("{0}", TrivInt.ReturnIt(5));
        Console.WriteLine("{0}", TrivString.ReturnIt("Hi there."));
    }
}
```

此代码生成以下输出：

Hi there.

## 泛型接口实现必须保持唯一

在泛型类型中实现接口时，不能出现任何类型实参的组合导致类型中产生重复接口的情况。

例如，在下面的代码中，类 `Trivial` 使用了接口 `IMyIfc` 的两个实例化。

- 第一个是构造类型，用类型 `int` 实例化。
- 第二个使用的是类型参数而不是实参。

这会造成冲突，因为一个类必须实现其声明的所有接口。但如果将 `int` 作为类型实参来替换第二个接口中的 `S`，那么 `Trivial` 将拥有两个相同类型的接口——这是不允许的。

```csharp
interface IMyIfc<T>
{
    T ReturnIt(T inValue);
}

两个接口
   ↓      ↓
class Trivial<S> : IMyIfc<int>, IMyIfc<S> // 错误！
{
    public int ReturnIt(int inValue) // 实现第一个接口
    {
        return inValue;
    }
    public S ReturnIt(S inValue) // 实现第二个接口，
    {                            // 但如果它是 int，就会
        return inValue;          // 与上面的接口相同。
    }
}
```

## 泛型委托

泛型委托与非泛型委托非常相似，不同之处在于类型参数决定了可接受方法的特点。

- 要声明泛型委托，请将类型参数列表放在委托名称后面的尖括号中，并放在委托参数列表之前。

```
类型参数
   ↓
delegate S MyDelegate<S, T>( T value );
         ↑                  ↑
    返回类型          委托参数
```

- 请注意有两个参数列表：委托参数列表和类型参数列表。
- 类型参数的作用域包括：
  - 返回类型
  - 形参列表
  - 约束子句

以下代码演示了一个泛型委托的示例。在 `Main` 中，泛型委托 `MyDelegate` 使用 `string` 类型的实参进行实例化，并使用 `PrintString` 方法进行初始化。

```csharp
delegate void MyDelegate<T>(T value); // 泛型委托

class Trivial
{
    static public void PrintString(string s) // 方法与委托匹配
    {
        Console.WriteLine(s);
    }
    static public void PrintUpperString(string s) // 方法与委托匹配
    {
        Console.WriteLine("{0}", s.ToUpper());
    }
}

class Program
{
    static void Main()
    {
        MyDelegate<string> MyDel =          // 创建委托实例
            new MyDelegate<string>(Trivial.PrintString);
        MyDel += Trivial.PrintUpperString;  // 添加一个方法。
        MyDel("Hi There.");                 // 调用委托
    }
}
```

此代码生成以下输出：

Hi There.
HI THERE.

## 泛型方法

与其他泛型不同，方法是成员，而不是类型。

泛型方法可以在泛型类、非泛型类、结构和接口中声明，如图 19-10 所示。

**图 19-10.** *泛型方法可以在泛型类型和非泛型类型中声明。*

### 声明泛型方法

与其他泛型一样，泛型方法具有类型参数列表和可选的约束。

- 泛型方法与泛型委托类似，有两个参数列表，如下所示：
  - *方法参数列表*，括在圆括号中。

```markdown

## 第 19 章 - 泛型

-   *类型形参列表*，置于尖括号中。

-   声明泛型方法需执行以下操作：

    -   将类型形参列表紧放在方法名之后、方法形参列表之前。
    -   将可选的约束子句放在方法形参列表之后。

```
类型形参列表         约束子句
        ↓                   ↓
public void PrintData<S, T>(S p) where S : Person
{
    ↑
    ... 方法形参列表
}
```

**注意**：请牢记，类型形参列表位于方法名*之后*、方法形参列表*之前*。

## 调用泛型方法

调用泛型方法时，需在方法调用时提供类型实参，如下所示。

```
类型实参
     ↓
MyMethod<short, int>();
MyMethod<int, long>();
```

图 19-11 展示了一个名为 `DoStuff` 的泛型方法声明，它接受两个类型形参。图下方是该方法的两次调用，分别使用了不同的类型实参集。如图所示，每次调用都会生成该方法的不同版本（见图右侧）。

**图 19-11.** *带有两个实例化的泛型方法*

## 类型推断

如果向方法传递参数，编译器有时可以根据*方法形参*的类型推断出应作为泛型方法*类型形参*的类型。这可以使方法调用更简洁、更易读。

例如，下面的代码声明了 `MyMethod`，它接受一个与方法形参类型相同的类型形参。

```
public void MyMethod<T>(T myVal) { ... }
     ↑              ↑
两者均为类型 T
```

如果使用 `int` 类型的变量调用 `MyMethod`，如下面代码所示，则方法调用中的类型实参信息是多余的，因为编译器可以从方法形参看出它是 `int` 类型。

```
int MyInt = 5;
MyMethod<int>(MyInt);
     ↑        ↑
两者均为 int
```

由于编译器可以从方法形参推断出类型实参，因此可以在调用中省略类型实参（及其尖括号），如下所示：`MyMethod(MyInt);`

## 泛型方法示例

下面的代码在一个名为 `Trivial` 的非泛型类中声明了一个名为 `ReverseAndPrint` 的泛型方法。该方法接受任意类型的数组作为参数。`Main` 方法声明了三种不同的数组类型。然后对每个数组调用该方法两次。第一次调用时显式使用了类型实参，第二次则进行了类型推断。

```csharp
class Trivial               // Non-generic class
{
    static public void ReverseAndPrint<T>(T[] arr)   // Generic method
    {
        Array.Reverse(arr);
        foreach (T item in arr)      // Use type argument T.
            Console.Write("{0}, ", item.ToString());
        Console.WriteLine("");
    }
}

class Program
{
    static void Main()
    {
        // Create arrays of various types.
        int[] IntArray = new int[] { 3, 5, 7, 9, 11 };
        string[] StringArray = new string[] { "first", "second", "third" };
        double[] DoubleArray = new double[] { 3.567, 7.891, 2.345 };

        Trivial.ReverseAndPrint<int>(IntArray);     // Invoke method
        Trivial.ReverseAndPrint(IntArray);          // Infer type and invoke

        Trivial.ReverseAndPrint<string>(StringArray); // Invoke method
        Trivial.ReverseAndPrint(StringArray);         // Infer type and invoke

        Trivial.ReverseAndPrint<double>(DoubleArray); // Invoke method
        Trivial.ReverseAndPrint(DoubleArray);         // Infer type and invoke
    }
}
```

该代码生成以下输出：

```
11, 9, 7, 5, 3,
3, 5, 7, 9, 11,
third, second, first,
first, second, third,
2.345, 7.891, 3.567,
3.567, 7.891, 2.345,
```

```

# 第 20 章：枚举器和迭代器

## 枚举器与可枚举类型

在第 14 章中，你了解了可以使用 `foreach` 语句循环遍历数组中的元素。在本章中，你将更深入地研究数组，并了解为何它们能够被 `foreach` 语句处理。你还将学习如何为你自己的用户定义类添加这一能力。之后，我会讨论迭代器的使用。

### 使用 `foreach` 语句

当你对数组使用 `foreach` 语句时，该语句会逐个呈现数组中的每个元素，允许你读取其值。

例如，下面的代码声明了一个包含四个元素的数组，然后使用 `foreach` 循环打印出各项的值。

```
int[] Arr1 = { 10, 11, 12, 13 }; // 定义数组

foreach (int item in Arr1) // 枚举元素
    Console.WriteLine("Item value: {0}", item);
```

这段代码将产生以下输出：

```
Item value: 10
Item value: 11
Item value: 12
Item value: 13
```

为什么数组能够看似魔术般地实现这一点？原因是，数组在收到请求时可以生成一个称为枚举器的对象。枚举器可以按顺序逐个返回数组中的元素。枚举器“知道”元素的顺序，并跟踪自己在序列中的位置。当收到请求时，它会返回当前项。

对于拥有枚举器的类型，必须有某种方法来获取它们。在.NET 中，获取对象枚举器的标准方法是调用该对象的 `GetEnumerator` 方法。

实现了 `GetEnumerator` 方法的类型称为可枚举类型，或简称为可枚举类型。数组就是可枚举类型。

图 20-1 展示了可枚举类型与枚举器之间的关系。

**图 20-1.** 枚举器与可枚举类型概述

`foreach` 构造被设计用于处理可枚举类型。只要交给它迭代的对象是可枚举类型（例如数组），它就会执行以下操作：

- 通过调用 `GetEnumerator` 方法获取对象的枚举器
- 从枚举器中请求每一项，并将其作为迭代变量提供给代码，你的代码可以读取但不能修改该变量

必须为可枚举类型

↓

```
foreach( Type VarName in EnumerableObject )
{
    ...
}
```

### 枚举器的类型

枚举器有三种变体。它们的工作原理基本相同，仅有细微差别。我将讨论所有三种类型。你可以通过以下方式实现枚举器：

- 使用 `IEnumerator` / `IEnumerable` 接口——称为非泛型接口形式
- 使用 `IEnumerator<T>` / `IEnumerable<T>` 接口——称为泛型接口形式
- 不使用任何接口

#### 使用 `IEnumerator` 接口

本节将首先探讨上面列表中的第一种：非泛型接口形式。这种形式的枚举器是一个实现了 `IEnumerator` 接口的类。它被称为非泛型，是因为它不使用 C#泛型。

# `IEnumerator` 接口

`IEnumerator` 接口包含三个函数成员：`Current`、`MoveNext` 和 `Reset`。

- `Current` 是一个属性，返回序列中当前位置的项。
  - 它是一个只读属性。
  - 它返回 `object` 类型的对象，因此可以返回任何类型的对象。
- `MoveNext` 是一个方法，将枚举器的位置前进到集合中的下一项。它还返回一个 `bool` 值，指示新位置是有效位置还是已超出序列的末尾。
  - 如果新位置有效，该方法返回 `true`。
  - 如果新位置无效（即位于末尾），该方法返回 `false`。
  - 枚举器的初始位置位于序列中第一项*之前*。  
    在首次访问 `Current` *之前*，必须先调用 `MoveNext`。
- `Reset` 是一个方法，将位置重置为初始状态。

图 20-2 展示了一个包含三个项的集合（位于图左侧）及其枚举器（位于图右侧）。在图中，枚举器是名为 `ArrEnumerator` 的类的一个实例。

**图 20-2.** *小型集合的枚举器*

[www.it-ebooks.info](http://www.it-ebooks.info/)

枚举器类通常声明为为其所属类的嵌套类。*嵌套类* 是在另一个类的声明内部声明的类。

枚举器跟踪序列中当前项的方式完全取决于实现。它可以实现为对象的引用、索引值或其他形式。对于数组，它只是项的索引。

图 20-3 展示了一个包含三个项的集合的枚举器的状态。

- 注意枚举器的初始位置是 `-1`（即在集合的第一个元素之前）。
- 状态之间的每次转换都由调用 `MoveNext` 引起，该方法将位置在序列中向前移动。在状态 1 到 4 之间，每次调用 `MoveNext` 都返回 `true`。然而，在状态 4 到状态 5 的转换中，位置最终超出了集合中的最后一项，因此该方法返回 `false`。
- 在最终状态下，对 `MoveNext` 的任何进一步调用都返回 `false`。

**图 20-3.** *枚举器的状态*

[www.it-ebooks.info](http://www.it-ebooks.info/)

给定一个集合的枚举器，你应该能够使用 `MoveNext` 和 `Current` 成员循环遍历集合中的项来模拟 `foreach` 循环。例如，你知道数组是可枚举的，因此以下代码*手动*执行了 `foreach` 语句*自动*完成的操作。输出结果与在 `foreach` 循环中相同。

```csharp
static void Main()
{
    int[] MyArray = { 10, 11, 12, 13 };           // 创建一个数组。
    IEnumerator ie = MyArray.GetEnumerator();     // 获取其枚举器。
    while (ie.MoveNext() == true)                 // 移动到下一项。
    {
        int i = (int)ie.Current;                  // 获取当前项。
        Console.WriteLine("{0}", i);              // 输出它。
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 声明 `IEnumerator` 枚举器

若要创建一个非泛型接口枚举器类，必须声明一个实现 `IEnumerator` 接口的类。`IEnumerator` 接口

- 是 `System.Collections` 命名空间的成员
- 包含三个成员：`Current`、`MoveNext` 和 `Reset`

以下代码展示了一个非泛型枚举器类的框架。它没有展示位置是如何维护的。注意 `Current` 返回一个对象的引用。

```csharp
using System.Collections;   // 包含命名空间。

class MyEnumerator : IEnumerator
{
```

# 第 20 章 枚举器和迭代器

```csharp
public object Current { get; } // Current
public bool MoveNext() { ... } // MoveNext
public void Reset() { ... } // Reset

...

}
```

例如，下面的代码实现了一个枚举器类，用于列出颜色名称数组：

```csharp
using System.Collections;

class ColorEnumerator: IEnumerator
{
    string[] Colors;
    int Position = -1;

    public object Current   // Current
    {
        get { return Colors[Position]; }
    }

    public bool MoveNext()  // MoveNext
    {
        if (Position < Colors.Length - 1)
        { Position++; return true; }
        else
            return false;
    }

    public void Reset()     // Reset
    {
        Position = -1;
    }

    public ColorEnumerator(string[] theColors)   // Constructor
    {
        Colors = new string[theColors.Length];
        for (int i = 0; i < theColors.Length; i++)
            Colors[i] = theColors[i];
    }
}
```

## IEnumerable 接口

`IEnumerable` 接口只有一个成员，即 `GetEnumerator` 方法，它返回对象的枚举器。

图 20-4 展示了 `MyClass` 类，该类有三个要枚举的项，并通过实现 `GetEnumerator` 方法来实现 `IEnumerable` 接口。

**图 20-4.** *`GetEnumerator` 方法返回类的枚举器对象。*

下面的代码展示了可枚举类的声明形式。

```csharp
using System.Collections;

class MyClass : IEnumerable   // Implements the IEnumerable interface
{
    public IEnumerator GetEnumerator { ... }   // Returns an object of type IEnumerator
    ...
}
```

下面的代码给出了一个可枚举类的示例，该类使用了前面示例中的枚举器类 `ColorEnumerator`。请记住，`ColorEnumerator` 派生自 `IEnumerator`。

```csharp
using System.Collections;

class MyColors: IEnumerable
{
    string[] Colors = { "Red", "Yellow", "Blue" };
    public IEnumerator GetEnumerator()
    {
        return new ColorEnumerator(Colors);
    }
}
```

## 使用 `IEnumerable` 和 `IEnumerator` 的示例

将 `MyColors` 和 `ColorEnumerator` 示例放在一起，你可以添加一个名为 `Program` 的类，其中包含 `Main` 方法，该方法创建 `MyColors` 的实例并在 `foreach` 循环中使用它。

```csharp
using System;
using System.Collections;

namespace ColorCollectionEnumerator
{
    class ColorEnumerator: IEnumerator
    {
        string[] Colors;
        int Position = -1;

        public ColorEnumerator(string[] theColors)   // Constructor
        {
            Colors = new string[theColors.Length];
            for (int i = 0; i < theColors.Length; i++)
                Colors[i] = theColors[i];
        }

        public object Current   // Current
        {
            get { return Colors[Position]; }
        }

        public bool MoveNext()  // MoveNext
        {
            if (Position < Colors.Length - 1)
            { Position++; return true; }
            else
                return false;
        }

        public void Reset()     // Reset
        {
            Position = -1;
        }
    }

    class MyColors: IEnumerable
    {
        string[] Colors = { "Red", "Yellow", "Blue" };
        public IEnumerator GetEnumerator()
        {
            return new ColorEnumerator(Colors);
        }
    }

    class Program
    {
        static void Main()
        {
            MyColors mc = new MyColors();
            foreach (string color in mc)
                Console.Write("{0} ", color);
            Console.WriteLine("");
        }
    }
}
```

此代码产生以下输出：

```
Red Yellow Blue
```

## 非接口枚举器

您刚刚学习了如何使用 `IEnumerable` 和 `IEnumerator` 接口来创建有用的可枚举类型和枚举器。但这种方法存在一些缺点。

首先，请记住 `Current` 返回的对象类型是 `object`。这对于引用类型没有问题，但对于值类型而言，这意味着在它们被 `Current` 返回之前，必须先装箱为对象，然后在从 `Current` 接收后再拆箱。如果需要对大量数据执行此操作，会造成显著的性能损耗。

非泛型接口方法的另一个缺点是丢失了类型安全。被枚举的值作为对象处理，因此可以是任意类型。这消除了编译时类型检查的安全性。

你可以通过对枚举器/可枚举类声明进行以下更改来解决这些问题。

- 对于枚举器类
  - *不要*从 `IEnumerator` 派生类。
  - 像之前一样实现 `MoveNext`。
  - 像之前一样实现 `Current`，但将其返回类型设为被枚举项的类型。
  - 不必实现 `Reset`。
- 对于可枚举类
  - 不从 `IEnumerable` 派生类。
  - 像之前一样实现 `GetEnumerator`，但将其返回类型设为枚举器类的类型。

**图 20-5.** *比较基于接口的枚举器与非基于接口的枚举器*

非接口枚举器实现的一个潜在问题是，来自其他程序集的类型可能期望枚举是使用接口方法实现的。如果这些对象尝试使用接口约定获取类对象的枚举，它们将无法找到。

要解决此问题，你可以在同一个类中实现两种形式。也就是说，你可以在类级别为 `Current`、`MoveNext`、`Reset` 和 `GetEnumerator` 创建实现，同时也为它们创建*显式*接口实现。有了这两套实现，`foreach` 以及其他能使用非接口实现的结构将调用类型安全、更高效的实现，而其他结构则会调用显式接口实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 泛型枚举接口

第三种形式的枚举器使用泛型接口 `IEnumerable<T>` 和 `IEnumerator<T>`。它们之所以被称为泛型，是因为使用了 C# 泛型。其使用方式与非泛型形式非常相似。两者的主要区别如下：

- 使用非泛型接口形式
  - `IEnumerable` 接口的 `GetEnumerator` 方法返回一个实现 `IEnumerator` 的枚举器类实例。
  - 实现 `IEnumerator` 的类实现属性 `Current`，返回 `object`。
- 使用泛型接口形式
  - `IEnumerable<T>` 接口的 `GetEnumerator` 方法返回一个实现 `IEnumerator<T>` 的枚举器类实例。
  - 实现 `IEnumerator<T>` 的类实现属性 `Current`，返回一个派生类型。

注意，使用*泛型接口*时，从枚举中获取的项是特定的派生类型，而使用非泛型接口时，从枚举中获取的是更“泛型”的 `object`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## IEnumerator\<T\> 接口

`IEnumerator<T>` 接口使用泛型返回实际的派生类型，而不是 `object` 类型的对象。

您提供的文本已经是中文，但其中包含两处英文图片标题（Figure 20-6 和 Figure 20-7）需要翻译。根据翻译注意事项，我将保留粗体、斜体及代码块，仅翻译标题内容。以下为修正后的完整中文译文：


`IEnumerator<T>`接口派生自另外两个接口：非泛型`IEnumerator`接口和`IDisposable`接口，因此它必须实现这两个接口的成员。

*   你已经了解非泛型`IEnumerator`接口及其三个成员。
*   `IDisposable`接口包含一个名为`Dispose`的无参数、返回`void`的方法，可用于释放类持有的非托管资源。
*   `IEnumerator<T>`接口本身只有一个方法`Current`，它返回派生类型的项——而不是`object`类型的项。
*   由于`IEnumerator<T>`和`IEnumerator`都有一个名为`Current`的成员，你应该显式实现`IEnumerator`版本的`Current`，而将泛型版本的`Current`实现在类本身中，如图 20-6 所示。

图 20-6 演示了该接口的实现。

**图 20-6.** *实现 `IEnumerator<T>` 接口*  
实现该接口的类的声明应类似于以下代码中的模式，其中`T`是枚举器返回的类型。

```csharp
using System.Collections;
using System.Collections.Generic;

class MyGenEnumerator: IEnumerator<T>
{
    public T Current { get; }               // IEnumerator<T>--Current
    object IEnumerator.Current { get { ... } } // IEnumerator--Current (显式实现)
    public bool MoveNext() { ... }          // IEnumerator--MoveNext
    public void Reset() { ... }             // IEnumerator--Reset
    public void Dispose() { ... }           // IDisposable--Dispose
    ...
}
```

例如，下面的代码使用泛型枚举器接口实现了`ColorEnumerator`示例：

```csharp
using System.Collections;
using System.Collections.Generic;

class ColorEnumerator : IEnumerator<string>
{
    string[] Colors;
    int Position = -1;

    public string Current          // Current--泛型版本
    {
        get { return Colors[Position]; }
    }

    object IEnumerator.Current     // Current--非泛型版本（显式实现）
    {
        get { return Colors[Position]; }
    }

    public bool MoveNext()         // MoveNext
    {
        if (Position < Colors.Length - 1)
        {
            Position++;
            return true;
        }
        else
            return false;
    }

    public void Reset()            // Reset
    {
        Position = -1;
    }

    public void Dispose() { }

    public ColorEnumerator(string[] colors)   // 构造函数
    {
        Colors = new string[colors.Length];
        for (int i = 0; i < colors.Length; i++)
            Colors[i] = colors[i];
    }
}
```

### `IEnumerable<T>`接口

泛型`IEnumerable<T>`接口与非泛型版本`IEnumerable`非常相似。泛型版本派生自`IEnumerable`，因此它也必须实现`IEnumerable`接口。

*   与`IEnumerable`类似，泛型版本也包含一个名为`GetEnumerator`的成员。但此版本的`GetEnumerator`返回一个实现泛型`IEnumerator<T>`接口的类对象。
*   由于类必须实现两个`GetEnumerator`方法，你应该显式实现非泛型版本，而将泛型版本实现在类本身中，如图 20-7 所示。

图 20-7 演示了该接口的实现。

**图 20-7.** *实现 `IEnumerable<T>` 接口*

下面的代码展示了实现泛型接口的模式。其中`T`是枚举器返回的类型。

```csharp
using System.Collections;
using System.Collections.Generic;

class MyGenEnumerable: IEnumerable<T>
{
    // 类实现细节...
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)


# 枚举器和迭代器

```
public IEnumerator<T> GetEnumerator() { ... } // IEnumerable<T> version Explicit implementation
```

↓

```
IEnumerator IEnumerable.GetEnumerator() { ... } // IEnumerable version
```

...

}

例如，下面的代码演示了泛型可枚举接口的使用：

```
using System.Collections;
using System.Collections.Generic;
```

用实际类型替换 `T`

↓

```
class MyColors : IEnumerable<string>
{
    string[] Colors = { "Red", "Yellow", "Blue" };
```

用实际类型替换 `T`

↓

```
    public IEnumerator<string> GetEnumerator() // IEnumerable<T> version
    {
        return new ColorEnumerator(Colors);
    }
```

显式实现

↓

```
    IEnumerator IEnumerable.GetEnumerator() // IEnumerable version
    {
        return new ColorEnumerator(Colors);
    }
}
```

## 迭代器

可枚举类和枚举器在 .NET 集合类中广泛使用，因此了解它们的工作原理非常重要。但现在你已经知道如何创建自己的可枚举类和枚举器，或许你会很高兴地了解到，从 C# 2.0 开始，该语言提供了一种更简单的创建枚举器的方式。实际上，编译器会为你创建它们。产生这一功能的构造被称为 *迭代器*。

在我解释细节之前，先来看两个例子。下面的方法声明实现了一个迭代器。

- 该迭代器返回一个泛型枚举器，其中包含三个类型为 `string` 的项。
- `yield return` 语句声明 *这是枚举中的下一个项*。

返回一个泛型枚举器。

↓

```
IEnumerator<string> BlackAndWhite() // Version 1
{
    yield return "black"; // yield return yield return "gray"; // yield return yield return "white"; // yield return
}
```

下面的方法声明是另一个版本，产生相同的最终结果：

返回一个泛型枚举器。

↓

```
IEnumerator<string> BlackAndWhite() // Version 2
{
    string[] TheColors = { "black", "gray", "white" };
    for (int i = 0; i < TheColors.Length; i++)
        yield return TheColors[i]; // yield return
}
```

我还没有解释 `yield return` 语句，但在检查这些代码片段时，你可能会感觉这段代码有些不同。它看起来不太对劲。`yield return` 语句到底是做什么的？

例如，在第一个版本中，如果方法在第一个 `yield return` 语句处返回，那么最后两条语句将永远无法执行到。如果它不在第一条语句处返回，而是继续执行到方法末尾，那么这些值会怎样？在第二个版本中，如果循环体内的 `yield return` 语句在第一次迭代时就返回，那么循环将 *永远* 无法进行后续迭代。

除此之外，枚举器并不是一次性返回所有元素——它每次访问 `Current` 属性时返回一个新值。那么这如何为你提供枚举器呢？显然，这段代码与之前展示的任何代码都不同。

## 迭代器块

包含一个或多个 `yield` 语句的代码块称为 *迭代器块*。以下三种类型的代码块都可以是迭代器块：

- 方法体
- 访问器体
- 运算符体

迭代器块的处理方式与其他块不同。其他块包含的是按 *命令式* 处理的语句序列。也就是说，块中的第一条语句被执行，然后是后续语句，最终控制权离开该块。

而迭代器块则不是一次性执行的命令式命令序列。相反，它描述了你希望编译器为你构建的枚举器类的行为。迭代器块中的代码描述了如何枚举元素。

迭代器块有两个特殊语句：


# `yield return` 语句指定序列中要返回的下一个项。

# `yield break` 语句指定序列中没有更多的项。

编译器使用这段关于如何枚举项的描述来构建枚举器类，包括所有必需的方法和属性实现。生成的类嵌套在声明迭代器的类内部。图 20-8 左侧显示代码，右侧显示生成的对象。请注意，编译器自动为您构建了多少内容。

**图 20-8.** *生成枚举器的迭代器*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 关于迭代器的更多内容

关于迭代器，其他一些重要事项如下：

- 迭代器需要 `System.Collections.Generic` 命名空间，因此应使用 using 指令引入它。
- 在编译器生成的枚举器中，不支持 `Reset` 方法。由于接口要求，该方法被实现，但如果调用它，实现会抛出 `System.NotSupportedException` 异常。注意，在图 20-8 中，`Reset` 方法显示为灰色。

在底层，编译器生成的枚举器类是一个具有四种状态的状态机：

*之前*：首次调用 `MoveNext` 之前的初始状态。

*运行中*：调用 `MoveNext` 时进入的状态。在此状态下，枚举器确定并设置下一个项的位置。当遇到 `yield return`、`yield break` 或迭代器主体结束时，它退出该状态。

*挂起*：状态机等待下一次调用 `MoveNext` 的状态。

*之后*：没有更多项可枚举的状态。

如果状态机处于*之前*或*挂起*状态，并且调用了 `MoveNext` 方法，则它会进入*运行中*状态。在运行中状态下，它确定集合中的下一个项并设置位置。

如果还有更多项，状态机进入*挂起*状态。如果没有更多项，则进入*之后*状态并保持在该状态。图 20-9 展示了该状态机。

**图 20-9.** *迭代器状态机*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 生成可枚举类型和枚举器

前面的示例使用了返回类型 `IEnumerator<string>`，这导致编译器使用泛型生成枚举器类。但你也可以指定其他返回类型。

你可以指定的返回类型如下：

- `IEnumerator` (非泛型)
- `IEnumerator<T>` (泛型——用实际类型替换 `T`)
- `IEnumerable` (非泛型)
- `IEnumerable<T>` (泛型——用实际类型替换 `T`)

对于枚举器类型，编译器生成一个嵌套类，其中包含非泛型或泛型枚举器的实现，其行为由迭代器块指定。它还会生成返回该枚举器的方法。

对于可枚举类型，它做得更多。它生成一个既是可枚举类型又是枚举器的嵌套类。因此，该类实现了 `GetEnumerator` 方法。注意，该方法是作为*嵌套*类的一部分实现的——而*不是*作为*外部*类的一部分。

图 20-10 展示了由可枚举迭代器生成的泛型可枚举类型。

- 图左侧显示了迭代器的代码，显示其返回类型为 `IEnumerable<string>`。
- 图右侧的示意图显示，嵌套类同时实现了 `IEnumerator<string>` 和 `IEnumerable<string>`。

**图 20-10.** *编译器生成一个既是可枚举类型又是枚举器的类。*

*它还会生成返回该类对象的方法。*

[www.it-ebooks.info](http://www.it-ebooks.info/)



# 第 20 章 枚举器和迭代器

## 使用迭代器生成可枚举对象

你可以在任何手动编码的枚举器或可枚举对象的地方，使用由迭代器生成的可枚举对象和枚举器。

在下面的示例中，使用迭代器生成了一个可枚举类。`ColorCollection` 类有两个可枚举的迭代器——一个按正序枚举元素，另一个按逆序枚举。

```csharp
using System;
using System.Collections.Generic;

namespace ColorCollectionIterator {
    class ColorCollection {
        string[] Colors = { "Red", "Orange", "Yellow", "Green", "Blue", "Purple" };
        public IEnumerable<string> Forward() {
            // 向 foreach 语句返回可枚举对象 ↓
            for (int i = 0; i < Colors.Length; i++)
                yield return Colors[i];
        }
        public IEnumerable<string> Reverse() {
            // 向 foreach 语句返回可枚举对象 ↓
            for (int i = Colors.Length - 1; i >= 0; i--)
                yield return Colors[i];
        }
    }
    class Program {
        static void Main() {
            ColorCollection cc = new ColorCollection();
            foreach (string color in cc.Forward())
                Console.Write("{0} ", color);
            Console.WriteLine("");
            foreach (string color in cc.Reverse())
                Console.Write("{0} ", color);
            Console.WriteLine("");
            // 跳过 foreach，手动使用可枚举对象和枚举器
            IEnumerable<string> ieable = cc.Reverse();
            IEnumerator<string> ieator = ieable.GetEnumerator();
            while (ieator.MoveNext())
                Console.Write("{0} ", ieator.Current);
            Console.WriteLine("");
        }
    }
}
```

## 使用迭代器生成枚举器

在前面的示例中，使用迭代器生成了一个可枚举类。本示例中，使用迭代器生成了一个枚举器类。此外，它还演示了将迭代器实现为返回枚举器的*属性*，而不是方法。

代码声明了两个属性，定义了两种不同的枚举器。`GetEnumerator` 方法根据布尔变量 `ColorFlag` 的值返回两个枚举器之一。如果 `ColorFlag` 为 `true`，则返回 `Colors` 枚举器；否则返回 `BlackAndWhite` 枚举器。

```csharp
class MyClass : IEnumerable<string> {
    bool ColorFlag = true;
    public MyClass(bool flag) {
        ColorFlag = flag;
    }
    IEnumerator<string> BlackAndWhite {
        get {
            yield return "black";
            yield return "gray";
            yield return "white";
        }
    }
    IEnumerator<string> Colors {
        get {
            string[] TheColors = { "blue", "red", "yellow" };
            for (int i = 0; i < TheColors.Length; i++)
                yield return TheColors[i];
        }
    }
    public IEnumerator<string> GetEnumerator() {
        return ColorFlag ? Colors : BlackAndWhite;
    }
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() {
        return ColorFlag ? Colors : BlackAndWhite;
    }
}
class Program {
    static void Main() {
        MyClass mc1 = new MyClass(true);
        foreach (string s in mc1)
            Console.Write("{0} ", s);
        Console.WriteLine("");
        MyClass mc2 = new MyClass(false);
        foreach (string s in mc2)
            Console.Write("{0} ", s);
        Console.WriteLine("");
    }
}
```

该代码生成以下输出：

```
blue red yellow
black gray white
```

# 第 21 章 特性

## 什么是特性？

## 应用特性

## 使用自定义特性

## 访问特性

## 使用预定义特性

[www.it-ebooks.info](http://www.it-ebooks.info/)



# 什么是特性？

C# 是一种*命令式语言*，大致意味着你编写的指令告诉程序要做什么以及如何做。但它也具有*声明式编程*的某些方面，这意味着你*声明*一个组件的特性，而不是生成一个详细的算法来实现这些特性。

该语言声明式方面的一个很好的例子是成员访问修饰符。你可以在成员上应用 public、private、protected 等修饰符来*声明*其访问级别。编译器将此信息存储在程序集中，并由编译器和 CLR 处理细节。

除了语言本身的这些声明式方面之外，C# 还允许你将关于程序源代码构造的用户定义声明信息存储在程序集中。你可以通过使用*特性*来做到这一点。存储的信息不是程序*使用*的数据——而是关于程序的数据，称为*元数据*。

*特性*是一种特殊类型的类，专门设计用于存储关于程序构造的信息。你可以将特性应用于程序源代码的构造，以声明有关该构造的某些信息。

- 应用特性的程序构造称为其*目标*。
- 设计用于检索和使用元数据的程序称为特性的*消费者*。

图 21-1 概述了使用特性所涉及的组件，并说明了关于特性的以下几点：

- 你在源代码中将特性*应用于*程序构造。
- 编译器获取源代码，从特性生成元数据，并将该元数据放入程序集中。
- 其他称为*消费者*的程序可以访问特性的元数据以及程序其余组件的元数据。注意，编译器既生成程序集，也是特性的消费者。

**图 21-1.** *创建和使用特性所涉及的组件*

www.it-ebooks.info

## 快速预览

作为特性的快速预览，请看以下代码。在类 `Program` 中，一个名为 `Obsolete` 的预定义特性被应用于方法 `PrintOut`。该特性声明该方法已过时，并给出了应该使用什么方法来替代它的信息。

```csharp
using System;
using System.Diagnostics;

namespace AttrObs
{
    class Program
    {
        [Obsolete("Use method SuperPrintOut")] // 将特性应用于方法。
        static void PrintOut(string str)
        {
            Console.WriteLine(str);
        }

        static void Main(string[] args)
        {
            PrintOut("Start of Main"); // 调用过时的方法。
        }
    }
}
```

注意，方法 `Main` 调用了 `PrintOut`，尽管它被标记为过时。尽管如此，代码仍能编译并正常运行，并在执行时产生以下输出。

```
Start of Main
```

但在编译期间，编译器会产生以下警告信息，通知你正在使用过时的构造。

`AttrObs.Program.PrintOut(string)` 已过时：'请使用方法 SuperPrintOut'

## 特性的阶段

使用特性的过程包括三个阶段——声明特性、应用特性和使用特性。图 21-2 说明了这些阶段。

1. 在可以使用特性之前，必须声明它。
   - *预定义特性*在 .NET Framework 中声明。
   - *自定义特性*是用户定义的特性。
2. 下一步是将特性*应用*到目标构造上。通过将特性放在源代码中目标构造的上方来实现。


**3.** 最后一步是 *使用*（或消耗）特性。这一步由运行中的程序完成，它访问特性存储的元数据。

**图 21-2.** *特性的各个阶段*

在你刚才查看的预览程序中，使用 `Obsolete` 特性的三个阶段如下：

- *声明特性*：`Obsolete` 特性已在 .NET Framework 中预定义，因此这一步无需进行。
- *应用特性*：该特性通过方括号构造应用于 `PrintOut` 方法，紧接在方法声明之前。
- *使用特性*：在此例中，编译器是使用该特性的使用者，并采取行动生成警告消息。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 应用特性

特性的目的是告诉编译器将关于程序构造的特定元数据集发射到程序集中。通过将特性*应用*到构造上来实现这一点。

- 通过在构造之前紧接放置一个*特性节*来应用特性。
- *特性节*由方括号括起来的特性名称组成，有时还包含参数列表。

例如，以下代码展示两个类的标题。前几行代码显示了一个名为 `Serializable` 的特性应用于名为 `MyClass` 的类。注意 `Serializable` 没有参数列表。第二个类声明有一个名为 `MyAttribute` 的特性，它带有一个包含两个字符串参数的参数列表。

```
[ Serializable ] // 特性
public class MyClass
{
    ...
}

[ MyAttribute("Simple class", "Version 3.57") ] // 带参数的特性
public class MyOtherClass
{
    ...
}
```

关于特性需要了解的一些重要事项如下：

- 大多数特性仅适用于紧跟在特性节后面的构造。
- 应用了特性的构造有时被称为被该特性*修饰*或*装点*。这两种说法都很常见。

## 多个特性

你可以将多个特性应用于单个构造。

- 多个特性可以以下列任一格式列出：
  - 相互堆叠的单独特性节
  - 单个特性节，特性之间用逗号分隔
- 可以按任意顺序列出特性。

例如，以下两段代码展示了应用多个特性的两种方式。这两段代码是等价的。

```
[ Serializable ] // 堆叠
[ MyAttribute("Simple class", "Version 3.57") ]
```

```
[ MyAttribute("Simple class", "Version 3.57"), Serializable ] // 逗号分隔
       ↑                               ↑
       特性                           特性
```

## 其他目标

除了类，你还可以将特性应用于其他程序构造，如字段和属性。以下声明展示了应用于字段的特性以及应用于方法的多个特性。

```
[MyAttribute("Holds a value", "Version 3.2")] // 应用于字段
public int MyField;

[Obsolete] // 应用于方法
[MyAttribute("Prints out a message.", "Version 3.6")]
public void PrintOut()
{
    ...
}
```

你还可以显式标记特性以应用于特定构造。要使用显式目标，请在特性节的开头放置目标类型，后跟冒号。例如，以下代码用特性修饰了*方法*，并将一个特性应用于*返回值*。

显式目标
↓

```
[method: MyAttribute("Prints out a message.", "Version 3.6")]
[return: MyAttribute("This value represents ...", "Version 2.3")]
public long ReturnSetting()
{
    ...
}
```

C# 语言定义了 10 个标准化的特性目标，列于表 21-1 中。

# 大多数目标名称都是不言自明的，但 `type` 涵盖了类、结构、委托、枚举和接口。`typevar` 目标名称指定了使用泛型的构造的类型参数。

**表 21-1.** *属性目标*

| 目标 |
|------|
| `event` |
| `field` |
| `method` |
| `param` |
| `property` |
| `return` |
| `type` |
| `typevar` |
| `assembly` |
| `module` |

## 全局属性

你还可以使用显式目标，通过 `assembly` 和 `module` 目标名称在程序集和模块级别设置属性。关于程序集级别属性的一些要点如下：

- 程序集级别属性必须放置在任何命名空间范围之外，通常放在 `AssemblyInfo.cs` 文件中。
- `AssemblyInfo.cs` 文件通常包含关于公司、产品和版权信息的元数据。

以下是来自 `AssemblyInfo.cs` 文件的行。

```
[assembly: AssemblyTitle("SuperWidget")]
[assembly: AssemblyDescription("Implements the SuperWidget product.")]
[assembly: AssemblyConfiguration("")]
[assembly: AssemblyCompany("McArthur Widgets, Inc.")]
[assembly: AssemblyProduct("Super Widget Deluxe")]
[assembly: AssemblyCopyright("Copyright © McArthur Widgets 2006")]
[assembly: AssemblyTrademark("")]
[assembly: AssemblyCulture("")]
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 488 Monday, November 20, 2006 3:29 PM

**488**

第 21 章 ■ 特性

## 预定义特性

.NET 框架预定义了许多编译器与 CLR 能够理解和解释的特性。表 21-2 列出了其中一些特性。

**表 21-2.** *.NET 中定义的重要特性*

| 特性 | 描述 |
|------|------|
| `CLSCompliant` | 声明编译器应检查公开成员的 CLS 合规性。合规的程序集可被任何符合 .NET 的语言使用。 |
| `Serializable` | 声明该构造可被序列化。 |
| `NonSerialized` | 声明该构造不可被序列化。 |
| `Obsolete` | 声明该构造不应再使用。如果使用了该构造，编译器还会产生编译时警告或错误消息。 |
| `DLLImport` | 声明该实现为非托管代码。 |
| `WebMethod` | 声明该方法应作为 XML Web 服务的一部分公开。 |
| `AttributeUsage` | 声明该特性可以应用于哪些类型的程序构造。此特性应用于特性声明。 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 489 Monday, November 20, 2006 3:29 PM

第 21 章 ■ 特性

**489**

## 使用自定义特性

既然你已经了解了特性的应用方式，你可能已经注意到其语法与你之前所见过的任何语法都大不相同。由此，你可能会觉得特性是一种完全不同的构造类型。并非如此——它们只是特殊种类的类。

关于特性类的一些要点如下：

- 用户定义的特性类称为*自定义特性*。
- 特性类派生自 `System.Attribute` 类。

按照惯例，特性名称采用帕斯卡命名法，并以 `Attribute` 后缀结尾。当将特性应用于目标时，可以省略后缀。例如，如果你查看之前示例中使用的特性 `Serializable` 和 `MyAttribute` 的声明，你会发现它们实际上分别名为 `SerializableAttribute` 和 `MyAttributeAttribute`。

### 声明自定义特性

声明特性类在很大程度上与声明任何其他类相同。不过，有几点需要注意。

- 要声明自定义特性，请执行以下操作：
  - 声明一个派生自 `System.Attribute` 的类。
  - 为其命名，以 `Attribute` 后缀结尾。
- 出于安全考虑，通常建议将特性类声明为 `sealed`。

例如，以下代码展示了特性 `MyAttributeAttribute` 声明的开头部分。

```
Attribute name
    ↓
public sealed class MyAttributeAttribute : System.Attribute
{   ↑   ↑
```


## Suffix 基类

由于特性保存着关于目标的信息，特性类的公共成员通常只包含以下内容：

- 字段
- 属性
- 构造函数

## 使用特性构造函数

特性与其他类一样，拥有构造函数。每个特性必须至少有一个公共构造函数。

- 与其他类一样，如果你没有声明构造函数，编译器会为你生成一个隐式的、公共的、无参数的构造函数。
- 特性构造函数与其他构造函数一样，可以重载。
- 声明构造函数时，必须使用完整的类名（包括后缀）。

只有在*应用*特性时，你才能使用缩写名称。

例如，对于以下代码，如果构造函数名不包含后缀，编译器将产生错误消息。

后缀  
↓  
```
public MyAttributeAttribute(string desc, string ver)
{
    Description = desc;
    VersionNumber = ver;
}
```

### 指定构造函数

当你将特性应用于目标时，实际上是在指定应该使用哪个特性构造函数来创建该特性的实例。在特性应用代码中列出的参数，就是传递给构造函数的实际参数。

例如，在下面的代码中，`MyAttribute` 被应用到一个字段和一个方法上。对于字段，声明指定了一个具有单个 `string` 参数的构造函数；对于方法，声明指定了一个具有两个 `string` 参数的构造函数。

```
[MyAttribute("Holds a value")]   // 带一个字符串的构造函数
public int MyField;

[MyAttribute("Version 1.3", "Sal Martin")]   // 带两个字符串的构造函数
public void MyMethod() { ... }
```

关于特性构造函数，其他重要事项如下：

- 应用特性时，构造函数的实际参数必须是常量表达式，其值能够在编译时确定。
- 如果应用的是无参数的特性构造函数，可以省略括号。例如，下面代码中的两个类都使用了特性 `MyAttr` 的无参数构造函数。两种形式的含义相同。

```
[MyAttr]
class SomeClass ...

[MyAttr()]
class OtherClass ...
```

### 使用构造函数

与其他类一样，你不能显式调用特性构造函数。只有当特性消费者访问特性时，才会创建特性实例并调用构造函数。

这与其他类非常不同——其他类是在你使用对象创建表达式的位置被创建的。应用特性是一种声明性语句，它并不决定特性类的对象应该在何时被构造。

图 21-3 比较了普通类构造函数的使用与特性构造函数的使用。

- 命令式语句实际上表示“在这里创建一个新的类对象”。
- 声明性语句表示“此特性与此目标相关联，如果该特性需要被构造——请使用此构造函数”。

**图 21-3.** *比较构造函数的使用*

### 构造函数中的位置参数和命名参数

到目前为止，你看到的特性构造函数的参数与普通类构造函数的参数类似。与普通构造函数一样，特性构造函数的实际参数必须按正确顺序放置，以匹配类声明中的形式参数。这些被称为*位置参数*，因为编译器是根据参数在参数列表中的*位置*来确定哪个实际参数对应哪个形式参数的。


# 特性

但特性构造器还可以有另一种类型的实际参数，称为**命名参数**。

- 命名参数由字段或属性的名称、等号和一个初始化值组成。
- 命名参数用于设置特性字段或属性的值。

命名参数属于`actual`（实际）参数。构造器的形参声明没有任何区别。唯一的不同在于应用特性时所提供的实际参数列表。

以下代码演示了使用一个位置参数和两个命名参数来应用特性。

位置参数       等号   等号  
↓            ↓     ↓  
`[MyAttribute("An excellent class", Reviewer="Amy McArthur", Ver="0.7.15.33")]`  
↑            ↑  
命名参数     命名参数

[www.it-ebooks.info](http://www.it-ebooks.info/)

以下代码展示了特性类的声明，以及它在类 `MyClass` 上的应用。请注意，构造器的*声明*只列出了一个形参。然而通过使用命名参数，你可以向构造器提供三个实际参数。这两个命名参数分别设置了字段 `Ver` 和 `Reviewer` 的值。

```
public sealed class MyAttributeAttribute : System.Attribute
{
    public string Description;
    public string Ver;
    public string Reviewer;
    public MyAttributeAttribute(string desc) // 单个形参
    { Description = desc; }
}

// 三个实际参数
[MyAttribute("An excellent class", Reviewer="Amy McArthur", Ver="7.15.33")]
class MyClass
{ ... }
```

> **注意**：如果构造器需要任何位置参数，它们必须放在所有命名参数之前。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 限制特性的使用

你已经看到可以将特性应用到类上。但特性*本身*也是类，有一个重要的预定义特性是你经常希望应用到自定义特性上的，它就是 `AttributeUsage` 特性。你可以用它来将特性的使用限制在特定的目标类型集合上。

例如，如果你希望自定义特性 `MyAttribute` 只能应用到方法上，可以使用下面这种形式的 `AttributeUsage`。

仅限于方法  
↓  
`[AttributeUsage(AttributeTarget.Method)]`  
`public sealed class MyAttributeAttribute : System.Attribute`  
`{ ... }`

`AttributeUsage` 有三个重要的公共属性，列于表 21-3 中。该表展示了属性的名称、含义以及最后两个属性的默认值。

**表 21-3.** *AttributeUsage 的公共属性*

| 名称            | 含义                                                                                   | 默认值    |
|----------------|---------------------------------------------------------------------------------------|----------|
| `ValidOn`       | 存储可应用该特性的目标类型列表。构造器的第一个参数必须是 `AttributeTarget` 的枚举值。       | （无）    |
| `Inherited`     | 布尔值，指定该特性是否可被所修饰类型的派生类继承。                                          | `true`   |
| `AllowMultiple` | 布尔值，指定目标是否可以应用该特性的多个实例。                                              | `false`  |

[www.it-ebooks.info](http://www.it-ebooks.info/)

### AttributeUsage 的构造器

`AttributeUsage` 的构造器接受一个位置参数，该参数指定允许该特性应用于哪些目标类型。它使用这个参数来设置 `ValidOn` 属性。可接受的目标类型是 `AttributeTarget` 枚举的成员。`AttributeTarget` 枚举的完整成员集如表 21-4 所示。

你可以使用按位 OR 运算符（`|`）来组合使用类型。例如，下面代码中声明的特性只能应用于方法和构造器。

目标  
↓

```markdown
