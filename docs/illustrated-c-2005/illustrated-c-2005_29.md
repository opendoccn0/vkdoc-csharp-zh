# 第 12 章 ■ 结构体

你也可以在不使用 `new` 运算符的情况下创建结构体的实例。但是，这样做会带来几个限制——你*不能*

- 在显式设置数据成员的值之前使用其值
- 在*所有*数据成员被赋值之前调用*任何*函数成员

例如，下面的代码展示了两个在不使用 `new` 运算符的情况下创建的结构体 `Simple` 的实例。当试图在未显式设置数据成员值的情况下访问 `s1` 时，编译器会产生一条错误消息。而在给成员赋值后读取 `s2` 则没有问题。

```csharp
struct Simple
{
    public int x;
    public int y;
}

class Program
{
    static void Main()
    {                                   // No constructor calls
        ↓
        Simple s1, s2;
        Console.WriteLine("{0},{1}", s1.x, s1.y);   // Compiler error
        ↑                              ↑
        Not yet assigned

        s2.x = 5;
        s2.y = 10;
        Console.WriteLine("{0},{1}", s2.x, s2.y);   // OK
    }
}
```

#### 静态构造函数

与类一样，结构体的静态构造函数用于创建和初始化静态数据成员，并且不能引用实例成员。结构体的静态构造函数遵循与类相同的规则。

静态构造函数在以下两种操作中的第一个发生之前被调用：

- 调用显式声明的构造函数
- 引用结构体的静态成员

## 构造函数和终结器摘要

表 12-1 总结了与结构体一起使用的构造函数和终结器。

| 类型 | 描述 |
|------|------|
| 实例构造函数（无参数） | 不能在程序中声明。系统为所有结构体提供一个隐式构造函数。程序不能删除或重新定义它。 |
| 实例构造函数（带参数） | 可以在程序中声明。 |
| 静态构造函数 | 可以在程序中声明。 |
| 终结器 | 不能在程序中声明。不允许使用终结器。 |

### 字段初始值设定项

结构体中不允许使用字段初始值设定项。

```csharp
struct Simple
{                              // Not allowed
    ↓
    public int x = 0;          // Compile error
    public int y = 10;         // Compile error
}                              ↑
                               // Not allowed
```

### 继承

结构体始终是隐式密封的，因此你不能从它们派生其他结构体。

由于结构体不支持继承，将某些类成员修饰符用于结构体成员是没有意义的；因此，它们不能在结构体成员的声明中使用。

不能用于结构体的修饰符如下：

- `protected`
- `internal`
- `abstract`
- `virtual`

结构体本身在底层派生自 `System.ValueType`，而 `System.ValueType` 派生自 `object`。

你可以与结构体成员一起使用的唯一与继承相关的关键字是 `new` 修饰符，用于覆盖基类 `System.ValueType` 中某个成员的实现。

### 装箱和拆箱

与其他值类型数据一样，如果你想将结构体实例用作引用类型对象，则必须创建一个装箱副本。装箱和拆箱将在第 18 章中详细介绍。

### 结构体作为返回值和参数

结构体可以用作返回值和参数。

- 返回值：当结构体作为返回值时，会创建一个副本并从函数成员中返回。
- 值参数：当结构体作为值参数使用时，会创建实际参数结构体的一个副本。该副本在方法执行期间被使用。


```markdown
# 枚举

枚举（enum）是一种程序员定义的类型，类似于类或结构。

- 与结构类似，枚举是值类型，因此它们直接存储数据，而不是通过引用和数据分开存储。
- 枚举只有一种成员类型：命名常量。

例如，以下代码展示了一个名为 `TrafficLight` 的新枚举类型的声明，该枚举包含三个成员。注意，成员声明列表是一个逗号分隔的列表；枚举声明中没有分号。

```
enum TrafficLight
{
    Green,
    Yellow,
    Red
}
```

以下代码声明了三个枚举类型 `TrafficLight` 的变量，该类型在前面的代码中刚刚定义。注意，你可以将成员字面量赋值给变量，也可以从同类型的另一个变量复制值。

```
class Program {
    static void Main()
    {
        TrafficLight t1 = TrafficLight.Red;    // 从成员赋值
        TrafficLight t2 = TrafficLight.Green;  // 从成员赋值
        TrafficLight t3 = t2;                  // 从变量赋值
        Console.WriteLine(t1);
        Console.WriteLine(t2);
        Console.WriteLine(t3);
    }
}
```

这段代码产生以下输出。注意，成员名称作为字符串被打印出来。

```
Red
Green
Green
```

### 基础类型与值

每个枚举类型都有一个基础整型。默认情况下，基础类型是 `int`。

- 每个枚举成员都被赋予一个基础类型的常量值。
- 除非成员在声明时被显式初始化，否则编译器会为每个成员赋值，从 0 开始，每次递增 1。

例如，在之前声明的枚举类型 `TrafficLight` 中，编译器执行了默认操作，包括将基础类型设置为 `int`，并为成员 `Green`、`Yellow` 和 `Red` 分别赋予 `int` 值 0、1 和 2。在以下代码的输出中，通过将成员强制转换为 `int` 类型，可以看到它们的基础值。它们在栈上的布局如图 13-1 所示。

```
TrafficLight t1 = TrafficLight.Green;
TrafficLight t2 = TrafficLight.Yellow;
TrafficLight t3 = TrafficLight.Red;
Console.WriteLine("{0},\t{1}", t1, (int)t1);
Console.WriteLine("{0},\t{1}", t2, (int)t2);
Console.WriteLine("{0},\t{1}\n", t3, (int)t3);
```

这段代码产生以下输出：

```
Green, 0
Yellow, 1
Red, 2
```

**图 13-1.** *枚举的成员常量由基础整数值表示。*

### 位标志

## 关于枚举的更多内容

## 设置基础类型

---

**关于结构的附加信息**

- `ref` 和 `out` 参数：如果将结构用作 `ref` 或 `out` 参数，则传递的是对该结构的引用。

分配结构比创建类的实例所需开销更少，因此使用结构代替类有时可以提高性能——但要注意装箱和拆箱的成本。

最后，关于结构你还需要了解以下几点：

- 预定义简单类型（`int`、`short`、`long` 等）虽然在 .NET 和 C# 中被视为基元类型，但实际上在 .NET 中都是作为结构实现的。
- 结构与类一样，可以实现接口。
```


```markdown
要显式设置与`enum`关联的类型，请在`enum`名称后放置冒号和类型名称。该类型可以是除`char`之外的任何整型。所有成员常量的类型均为枚举的底层类型。

```
Colon
↓
enum TrafficLight : ulong
{
    ↑
    ... Underlying type
}
```

## 为成员显式设置值

成员常量的值可以是底层类型的任何值。要显式设置成员的值，请在`enum`声明中的成员名称后使用初始化器。可以有重复的值，但不能有重复的名称，如下所示：

```
enum TrafficLight
{
    Green = 10,
    Yellow = 15, // Duplicate values
    Red = 15     // Duplicate values
}
```

例如，在前面的代码中声明`enum TrafficLight`时，编译器接受了底层类型和成员编号的默认设置。现在你已经知道如何设置这些因素，就可以创建一个显式设置这两个特征的声明。图 13-2 展示了这些声明。

- 左侧的代码接受默认类型和编号。
- 右侧的代码将底层类型显式设置为`int`，并将成员设置为与默认值对应的值。

*图 13-2. 等效的枚举声明*

## 隐式成员编号

你可以显式为任何成员常量赋值。如果未初始化成员常量，编译器会隐式为其赋值。编译器为这些成员赋值的规则如下：

- 如果第一个成员没有显式值，编译器会为其赋值 0。
- 对于其他没有初始化器的成员，编译器会为其赋值为前一个成员的值加 1。
- 与成员名称关联的值不必是唯一的。

例如，以下代码声明了两个枚举。`CardSuit`接受成员的隐式编号，如右列所示。`FaceCards`显式设置了一些成员，并接受其他成员的隐式编号。

```
enum CardSuit
{
    Hearts,   // 0--since this is first
    Clubs,    // 1--one more than the previous one
    Diamonds, // 2--one more than the previous one
    Spades,   // 3--one more than the previous one
    MaxSuits  // 4--this is a common way to assign a constant
              // to the count of the listed items.
}

enum FaceCards
{
    // Member              // Value assigned
    Jack = 11,             // 11--explicitly set
    Queen,                 // 12--one more than the previous one
    King,                  // 13--one more than the previous one
    Ace,                   // 14--one more than the previous one
    NumberOfFaceCards = 4, // 4--explicitly set
    SomeOtherValue,        // 5--one more than the previous one
    HighestFaceCard = Ace  // 14--Ace is defined above
}
```

### 位标志

程序员长期以来一直使用单个字中的不同位作为一种紧凑的方式来表示选项的一组开/关标志。枚举为实现这一目的提供了一种便捷的方式。

一般步骤如下：

1. 确定你需要多少位标志，并选择一个有足够位数的无符号整型来容纳它们。
2. 确定每一位代表什么，并声明一个所选整型的`enum`，其中的成员代表每一位。
3. 使用按位或运算符（`|`）在保存位标志的字中设置适当的位。
4. 使用按位与运算符（`&`）解包位标志。

例如，以下代码展示了表示纸牌游戏中一副牌选项的`enum`声明。底层类型`uint`足以容纳所需的四个位标志。请注意以下关于代码的事项：

- 成员具有代表选项的名称，并被设置为表示特定位的值。
```



*用 `Flags` 特性修饰枚举其实并非必需，但它会带来一些额外的便利，我稍后会讨论。*

```csharp
[Flags]
enum CardDeckSettings : uint
{
    SingleDeck = 0x01,   // Bit 0
    LargePictures = 0x02, // Bit 1
    FancyNumbers = 0x04,  // Bit 2
    Animation = 0x08      // Bit 3
}
```

**注意：** 在处理位时，通常使用十六进制表示法，因为与十进制表示法相比，数字的十六进制表示与其位模式之间存在更直接的对应关系。

要创建具有合适位标志的字，请声明一个枚举类型的变量，并使用按位或运算符设置所需的位。例如，以下代码设置了四个选项中的三个：

```csharp
CardDeckSettings ops = CardDeckSettings.SingleDeck
    | CardDeckSettings.FancyNumbers
    | CardDeckSettings.Animation;
```

要确定是否设置了某个特定位，请对标志字和位标志使用按位与运算符。例如，以下代码检查是否设置了 `SingleDeck` 位标志。执行 AND 操作，然后将结果与 `SingleDeck` 位标志的值进行比较。

```csharp
UseSingleDeck = (ops & CardDeckSettings.SingleDeck) == CardDeckSettings.SingleDeck;
```

### Flags 特性

我将在第 21 章中介绍特性，但这里值得一提 `Flags` 特性。该特性根本不会改变计算，但它确实提供了几个便利功能。

首先，它告诉查看代码的对象浏览器，该枚举的成员旨在作为位标志进行组合，而不仅仅是作为单独的值使用。这使浏览器能够更恰当地解释枚举类型的变量。

其次，它允许枚举的 `ToString` 方法为位标志的值提供更合适的格式。`ToString` 方法接收一个枚举值，并将其与枚举的常量成员的值进行比较。如果匹配其中一个成员，`ToString` 将返回该成员的字符串名称。

例如，假设你使用了前面代码中给出的 `CardDeckSettings` 枚举声明，并且*没有*使用 `Flags` 特性。以下代码的第一行创建了一个枚举类型的变量（名为 `ops`），并设置了一个标志位的值。第二行使用 `ToString` 获取该值所代表的成员的字符串名称。

```csharp
CardDeckSettings ops = CardDeckSettings.SingleDeck; // Set the bit flag.
Console.WriteLine(ops.ToString()); // Print its name.
```

这段代码产生以下输出：

```
SingleDeck
```

然而，假设你设置了两个位标志而不是一个，如下代码所示：

```csharp
// Set two bit flags.
ops = CardDeckSettings.SingleDeck | CardDeckSettings.Animation;
Console.WriteLine(ops.ToString()); // Print what?
```

得到的 `ops` 值是 9，其中 1 来自 `SingleDeck` 标志，8 来自 `Animation` 标志。在第二行中，当 `ToString` 尝试在枚举成员列表中查找该值时，它发现没有值为 9 的成员，因此它只返回表示 9 的字符串。输出结果如下：

```
9
```

然而，如果在枚举声明之前使用了 `Flags` 特性，则通知 `ToString` 方法这些位可以分别考虑。在查找该值时，它会发现 9 对应两个位标志成员 `SingleDeck` 和 `Animation`。然后它将返回包含它们名称的字符串，以逗号和空格分隔，如下所示：

```
SingleDeck, Animation
```


### 使用位标志的示例

以下代码整合了使用位标志的所有部分：

```csharp
[Flags]
enum CardDeckSettings : uint {
    SingleDeck = 0x01,   // Bit 0
    LargePictures = 0x02, // Bit 1
    FancyNumbers = 0x04,  // Bit 2
    Animation = 0x08      // Bit 3
}

class MyClass {
    bool UseSingleDeck = false, UseBigPics = false,
         UseFancyNums = false, UseAnimation = false;

    public void SetOptions2(CardDeckSettings ops) {
        UseSingleDeck = (ops & CardDeckSettings.SingleDeck)
                      == CardDeckSettings.SingleDeck;
        UseBigPics = (ops & CardDeckSettings.LargePictures)
                   == CardDeckSettings.LargePictures;
        UseFancyNums = (ops & CardDeckSettings.FancyNumbers)
                     == CardDeckSettings.FancyNumbers;
        UseAnimation = (ops & CardDeckSettings.Animation)
                     == CardDeckSettings.Animation;
    }

    public void PrintOptions() {
        Console.WriteLine("Option settings:");
        Console.WriteLine("  Use Single Deck - {0}", UseSingleDeck);
        Console.WriteLine("  Use Large Pictures - {0}", UseBigPics);
        Console.WriteLine("  Use Fancy Numbers - {0}", UseFancyNums);
        Console.WriteLine("  Show Animation - {0}", UseAnimation);
    }
}

class Program {
    static void Main() {
        MyClass mc = new MyClass();
        CardDeckSettings ops = CardDeckSettings.SingleDeck
                             | CardDeckSettings.FancyNumbers
                             | CardDeckSettings.Animation;
        mc.SetOptions2(ops);
        mc.PrintOptions();
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 304 Monday, November 20, 2006 11:04 AM

**304**

第 13 章 ■ 枚举

这段代码产生以下输出：

```
Option settings:
  Use Single Deck - True
  Use Large Pictures - False
  Use Fancy Numbers - True
  Show Animation - True
```

### 更多关于枚举

枚举只有一种成员类型：声明的成员常量。

- 成员不能使用任何修饰符。它们隐式地具有与 `enum` 相同的可访问性。
- 由于成员是常量，即使没有枚举类型的变量，它们也是可访问的。使用枚举类型名称，后跟一个点号和成员名称。

例如，以下代码没有创建任何 `TrafficLight` 枚举类型的变量，但成员是可访问的，并且可以使用 `WriteLine` 打印出来。

```csharp
static void Main()
{
    Console.WriteLine("{0}", TrafficLight.Green);
    Console.WriteLine("{0}", TrafficLight.Yellow);
    Console.WriteLine("{0}", TrafficLight.Red);
}   ↑                     ↑
    Enum name          Member name
```

枚举是一种独特的类型。比较不同枚举类型的枚举成员会导致编译时错误。例如，以下代码声明了两个枚举类型。

- 第一个 `if` 语句没问题，因为它比较了同一枚举类型的不同成员。
- 第二个 `if` 语句产生错误，因为它比较了不同枚举类型的成员。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 305 Monday, November 20, 2006 11:04 AM

第 13 章 ■ 枚举

**305**

```csharp
enum ET1   // First enum type
{
    mem1,
    mem2
}

enum ET2   // Second enum type
{
    mem1,
    mem2
}

class Program
{
    static void Main()
    {
        if (ET1.mem1 < ET1.mem2)   // OK--comparing members of same enum type
            Console.WriteLine("True");

        if (ET1.mem1 < ET2.mem1)   // Error--different enum types
            Console.WriteLine("True");
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 306 Monday, November 20, 2006 11:04 AM

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 307 Monday, November 20, 2006 11:04 AM

第 14 章 ■ ■ ■

数组

## 数组

数组的类型

数组作为对象

一维数组和矩形数组

实例化一维数组或矩形数组

访问数组元素

初始化数组

交错数组

比较矩形数组和交错数组

`foreach` 语句

数组协变性

有用的继承数组成员

比较数组类型

**307**

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 308 Monday, November 20, 2006 11:04 AM

**308**

第 14 章 ■ 数组

**数组**

数组是一组统一的数据元素，由单个变量名表示。使用变量名和方括号中的一个或多个索引来访问各个元素，如下所示：

```
数组名   索引
   ↓      ↓
 MyArray[4]
```


### 定义

我们先来了解一些与 C# 数组相关的重要定义。

*元素*：数组中独立的数据项称为*元素*。数组中的所有元素必须是同一类型。

*秩/维度*：数组可以有任意正数的*维度*。数组所具有的维度数称为它的*秩*。

*维度长度*：数组的每个维度都有一个*长度*，*即该方向上的位置数量*。

**数组长度**：数组中*所有*维度包含的元素总数称为数组的*长度*。

### 重要细节

除了上述定义之外，在开始讨论数组之前，还有几点关于 C# 数组的高层事实需要提及。

• 数组一旦创建，其大小就固定了。C# 不支持动态数组。

• 数组索引是*从 0 开始*的。也就是说，如果某个维度的长度是 *n*，那么索引值的范围是从 0 到 *n* - 1。例如，图 14-1 展示了两个示例数组的维度和长度。注意，对于每个维度，索引范围都是从 0 到 *长度* - 1。

**图 14-1.** *维度和大小*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 数组的类型

C# 提供了两种类型的数组：

• 一维数组可以看作是元素组成的一条直线，或者说*向量*。

• 多维数组的构成方式是：主向量中的每个位置本身又是一个数组，称为*子数组*。子数组向量中的位置本身也可以是子数组。

此外，多维数组又分为两种类型：矩形数组和交错数组，它们具有以下特点：

• 矩形数组

  – 是一种多维数组，其中特定维度上的所有子数组都具有相同的长度

  – 无论有多少个维度，始终使用一组方括号 `int x = myArray2[4, 6, 1] // 一组方括号`

• 交错数组

  – 是一种多维数组，其中每个子数组都是一个独立的数组

  – 可以包含*不同*长度的子数组

  – 为数组的每个维度使用一组单独的方括号 `jagArray1[2][7][4] // 三组方括号`

图 14-2 展示了 C# 中可用的数组类型。

**图 14-2.** *一维数组、矩形数组和交错数组*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 数组作为对象

数组实例是一个对象，其类型派生自 `System.Array` 类。由于数组派生自这个 BCL 基类，因此它们从该类继承了许多有用的成员，例如：

• `Rank`：属性，返回数组的维度数

• `Length`：属性，返回数组的长度（数组中元素的总数）

数组是引用类型，并且与所有引用类型一样，同时包含对数据的引用以及数据对象本身。引用位于栈或堆中，而数据对象本身始终位于堆中。图 14-3 展示了数组的内存配置和组成部分。

**图 14-3.** *数组的结构*

虽然数组始终是引用类型，但数组的元素可以是值类型，也可以是引用类型。

• 如果存储的元素是值类型，则数组称为*值类型数组*。

• 如果数组中存储的元素是引用类型对象的*引用*，则数组称为*引用类型数组*。

图 14-4 展示了一个值类型数组和一个引用类型数组。

**图 14-4.** *元素可以是值或引用。*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 一维数组与矩形数组



语法上，一维数组和矩形数组非常相似，因此将一起处理。交错数组将单独处理。

#### 声明一维数组或矩形数组

要声明一维数组或矩形数组，请在类型和变量名之间使用一组方括号。

*秩说明符* 是括号之间的逗号。它们指定数组将具有的维度数。秩是逗号数加一。例如，没有逗号表示一维数组，一个逗号表示二维数组，依此类推。

基本类型连同秩说明符构成了数组的*类型*。例如，以下代码行声明了一个长整型一维数组。该数组的类型为 `long[]`，读作“一个长整型数组”。

秩说明符 = 1

↓

`long[ ] secondArray;`

↑

数组类型

以下代码显示了矩形数组声明的示例。请注意：

- 可以根据需要添加任意数量的秩说明符。
- 不能在数组类型部分中放置数组维度长度。秩是数组类型的一部分，但维度的长度*不是*类型的一部分。
- 声明数组时，维度的*数量*是固定的。但维度的*长度*直到数组实例化时才确定。

秩说明符

↓

```
int[,,] firstArray;    // 数组类型：三维整型数组
int[,] arr1;           // 数组类型：二维整型数组
long[,,] arr3;         // 数组类型：三维长整型数组
```

↑

数组类型

`long[3,2,6] SecondArray;` // 错误！编译错误

↑

不允许维度长度！

> **注意：** 与 C/C++ 不同，方括号跟随基本类型，而不是变量名。

#### 实例化一维数组或矩形数组

要实例化数组，需要使用*数组创建表达式*。数组创建表达式由 `new` 运算符后跟基本类型，再后跟一对方括号组成。每个维度的长度放在方括号之间的逗号分隔列表中。

以下是一维数组声明的示例：

- 数组 `arr2` 是一个包含四个 `int` 元素的一维数组。
- 数组 `mcArr` 是一个包含四个 `MyClass` 引用的一维数组。
- 它们在内存中的布局如图 14-5 所示。

四个元素

↓

```
int[] arr2 = new int[4];
MyClass[] mcArr = new MyClass[4];
```

↑

数组创建表达式

以下是一个矩形数组的示例。数组 `arr3` 是一个三维数组。

- 数组的长度为 3 * 6 * 2 = 36。
- 它在内存中的布局如图 14-5 所示。

维度长度

↓

`int[,,] arr3 = new int[3,6,2];`

在实例化时，每个元素会自动初始化为该元素类型的默认初始化值。

**图 14-5.** *声明和实例化数组*

> **注意：** 数组创建表达式不包含括号——即使是引用类型数组也是如此。

#### 访问数组元素

使用整数值作为数组的索引来访问数组元素。

- 每个维度都使用从零开始的索引。
- 索引放在数组名称后面的方括号中。

以下代码展示了声明、写入和读取一维和二维数组的示例：

```
int[] intArr1 = new int[15];   // 一维示例
intArr1[2] = 10;               // 写入数组的第 2 个元素。
int var1 = intArr1[2];         // 读取数组的第 2 个元素。

int[,] intArr2 = new int[5,10]; // 二维示例
intArr2[2,3] = 7;              // 写入数组。
int var2 = intArr2[2,3];       // 读取数组。
```

以下代码展示了创建和访问一维数组的完整过程：

```
int[] myIntArray;      // 声明数组。
myIntArray = new int[4]; // 实例化数组。
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



