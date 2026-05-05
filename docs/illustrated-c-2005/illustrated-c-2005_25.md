# 第 4 章 ■ 类：基础知识

关键字 括号是必需的。

↓ ↓

`new` `TypeName` ()

↑

`Type`

- 如果分配的内存用于引用类型，对象创建表达式将返回对堆中该类型的已分配并初始化实例的引用。

这正是分配和初始化内存以容纳类实例数据所需的内容。使用`new`运算符创建对象创建表达式，并将其返回的值赋给类变量。示例如下：

```
Dealer TheDealer; // Declare variable for the reference.
TheDealer = new Dealer(); // Allocate memory for the class object.
```

↑

对象创建表达式

图 4-3 左侧的代码展示了使用`new`运算符分配内存并创建类`Dealer`的实例，然后将其赋值给类变量。右侧展示了内存结构。

**图 4-3.** *为类变量的数据分配内存*

#### 合并步骤

这两个步骤可以通过使用对象创建表达式*初始化*变量来合并。

声明变量

↓

```
Dealer TheDealer = new Dealer(); // Declare and initialize.
```

↑

使用对象创建表达式初始化

### 实例成员

类声明充当蓝图，你可以从中创建任意多个类的实例。

- *实例成员*：类的每个实例都是一个独立的实体，拥有自己的一套类成员，与同一类的其他实例不同。这些被称为*实例成员*，因为它们与类的实例相关联。
- *静态成员*：实例成员是默认的，但你也可以声明与类（而非实例）相关联的成员。这些被称为*静态成员*，将在第 6 章中介绍。

例如，下面的代码展示了扑克牌程序中的三个`Player`类实例。每个实例的`Name`字段值不同。图 4-4 展示了这段代码。

```
class Dealer { ... } // Declare class
class Player { // Declare class
    string Name; // Field
    ...
}

class Program {
    static void Main()
    {
        Dealer TheDealer = new Dealer();
        Player Player1 = new Player();
        Player Player2 = new Player();
        Player Player3 = new Player();
        ...
    }
}
```

**图 4-4.** *实例成员在类对象之间是不同的。*

### 访问修饰符

在类内部，任何函数成员只需使用该成员的名称就可以访问类的任何其他成员。

*访问修饰符*是成员声明中的一个可选部分，它指定程序的其他部分对该成员的访问权限。访问修饰符放在前面显示的简单声明形式之前。以下是字段和方法的语法：

字段

```
AccessModifier Type Identifier;
```

方法

```
AccessModifier ReturnType MethodName()
{
    ...
}
```

成员访问的五种类别如下。本章将介绍前两种，其余将在第 7 章中介绍。

- `private`
- `public`
- `protected`
- `internal`
- `protected internal`

### 私有和公共访问

私有成员只能在声明它们的类内部访问——其他类无法看到或访问它们。

- 私有访问是默认访问级别——因此，如果声明成员时没有访问修饰符，则它是一个`private`成员。
- 你也可以使用`private`访问修饰符显式地将成员声明为私有。
- 隐式声明私有成员与显式声明在语义上没有区别。它们的行为完全相同。

```markdown
# 第 4 章：类：基础知识

例如，以下两个声明都指定了私有的 `int` 成员：
`int MyInt1; // 隐式声明为 private`
`private int MyInt2; // 显式声明为 private`

↑

访问修饰符

[www.it-ebooks.info](http://www.it-ebooks.info/)

公共成员可以被程序中的所有其他对象访问。使用 `public` 访问修饰符来指定公共访问。

访问修饰符

↓

`public int MyInt;`

## 描绘私有和公共访问

本书中的图示将类表示为带标签的框，如图 4-5 所示。

-   类成员表示为类框内部较小的带标签框。
-   私有成员被完全包含在其类框内。
-   公共成员部分伸出其类框。

**图 4-5.** *表示类和成员*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 成员访问示例

类 `C1` 同时声明了公共和私有的字段与方法。图 4-6 展示了类 `C1` 的成员可见性。

```csharp
class C1
{
    int F1;          // 隐式私有字段
    private int F2;  // 显式私有字段
    public int F3;   // 公共字段

    void DoCalc()    // 隐式私有方法
    {
        ...
    }

    public int GetVal()   // 公共方法
    {
        ...
    }
}
```

**图 4-6.** *私有和公共类成员*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 从类的内部访问成员

如前所述，类的成员只需使用其名称就可以访问其他类成员。

例如，下面的类声明展示了该类的方法如何访问字段和其他方法。即使字段和两个方法被声明为 `private`，类的所有成员仍然可以被该类的任何方法（或任何函数成员）访问。代码如图 4-7 所示。

```csharp
class DaysTemp
{
    // 字段
    private int High = 75;
    private int Low = 45;

    // 方法
    private int GetHigh()
    {
        return High;   // 访问私有字段
    }

    private int GetLow()
    {
        return Low;    // 访问私有字段
    }

    public float Average()
    {
        return (GetHigh() + GetLow()) / 2;   // 访问私有方法
    }
}
```

**图 4-7.** *类内部的成员可以自由相互访问。*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 从类的外部访问成员

要从类的外部访问公共实例成员，必须包含变量名和成员名，中间用句点（点号）分隔。这称为*点语法表示法*；稍后将更详细地讨论。

例如，以下代码的第二行展示了从类的外部访问方法的示例：

```csharp
DaysTemp MyDt = new DaysTemp();   // 创建该类的一个对象。
float FValue = MyDt.Average();    // 从外部访问它。
```

作为示例，以下代码声明了两个类：`DaysTemp` 和 `Program`。

-   `DaysTemp` 中的两个字段被声明为 `public`，因此可以从类的外部访问它们。
-   方法 `Main` 是类 `Program` 的成员。它创建了类 `DaysTemp` 的一个变量和对象，并向对象的字段赋值。然后它读取字段的值并将其打印出来。

```csharp
class DaysTemp   // 声明类 DaysTemp
{
    public int High = 75;
    public int Low = 45;
}

class Program    // 声明类 Program
{
    static void Main()
    {
        DaysTemp Temp = new DaysTemp();   // 创建对象。

        Temp.High = 85;   // 给字段赋值。
        Temp.Low = 60;

        Console.WriteLine("High: {0}", Temp.High);   // 从字段读取值。
        Console.WriteLine("Low: {0}", Temp.Low);
    }
}
```

这段代码产生以下输出：

```
High: 85
```


# 低级：60

[IT 电子书网](http://www.it-ebooks.info/)

# 第 4 章：类：基础

## 综合示例

以下代码创建了两个实例，并将其引用存储到名为 `T1` 和 `T2` 的变量中。图 4-8 展示了 `T1` 和 `T2` 在内存中的布局。该代码演示了目前为止在使用类时讨论的三个操作：

- 声明一个类
- 创建类的实例
- 访问类成员（即写入字段和读取字段）

```csharp
class DaysTemp                 // 声明类。
{
    public int High, Low;      // 声明实例字段。
    public int Avg()           // 声明实例方法。
    {
        return (High + Low) / 2;
    }
}

class Class1
{
    static void Main()
    {
        DaysTemp T1 = new DaysTemp();   // 创建两个 DaysTemp 实例。
        DaysTemp T2 = new DaysTemp();

        // 写入每个实例的字段。
        T1.High = 76; T1.Low = 57;
        T2.High = 75; T2.Low = 53;

        // 读取每个实例的字段，并调用每个实例的方法。
        Console.WriteLine("T1: {0}, {1}, {2}", T1.High, T1.Low, T1.Avg());
        Console.WriteLine("T2: {0}, {1}, {2}", T2.High, T2.Low, T2.Avg());
    }   // ↑          ↑          ↑
}       // 字段      字段       方法
```

该代码产生以下输出：

T1: 76, 57, 66  
T2: 75, 53, 64

**图 4-8.** *实例 T1 和 T2 的内存布局*

[IT 电子书网](http://www.it-ebooks.info/)

[IT 电子书网](http://www.it-ebooks.info/)

## 第 5 章：方法

- 方法的结构
- 局部变量
- 方法调用
- 返回值
- 参数
  - 值参数
  - 引用参数
  - 输出参数
  - 参数数组
- 参数类型总结
- 栈帧
- 递归
- 方法重载

### 方法的结构

本质上，*方法* 是一段带有名称的代码块。你可以通过方法的名称来执行这段代码。你可以向方法中传递数据，也可以从方法中接收输出数据。

正如前一章所见，方法是类的函数成员。方法包含两个主要部分，如图 5-1 所示——方法头和方法体：

- *方法头* 指定方法的特性，包括：
  - 方法是否返回数据
  - 方法的名称
  - 可以向方法传递哪些类型的输入
- *方法体* 包含可执行代码语句的序列。执行从方法体的第一条语句开始，并按顺序继续执行整个方法。

**图 5-1.** *方法的结构*

下面的示例展示了方法头的形式。后续章节将逐部分详细介绍。

`int MyMethod ( int intpar1, string strpar1 )`
↑          ↑                ↑
返回类型   方法名称          参数列表

方法也可以是另一种用户定义类型（称为结构体，将在第 12 章介绍）的函数成员。本章关于类方法的大部分内容同样适用于结构体方法。

例如，以下代码展示了一个名为 `MyMethod` 的简单方法，该方法内部多次调用了 `WriteLine` 方法：

```csharp
void MyMethod()
{
    Console.WriteLine("First");
    Console.WriteLine("Last");
}
```

#### 方法体中的代码执行

方法体是一个*块*（如第 2 章所述，即花括号之间的语句序列）。一个块通常包含以下内容：

- 局部变量
- 控制流结构
- 方法调用
- 嵌套在其中的块

图 5-2 展示了一个方法体及其部分组成部分的示例。

**图 5-2.** *方法体示例*

[IT 电子书网](http://www.it-ebooks.info/)



# 第 5 章 ■ 方法

### 局部变量

与字段类似，局部变量也用于存储数据。字段通常存储对象状态相关的数据，而局部变量则通常用于存储局部或临时计算的数据。

表 5-1 对局部变量和实例字段进行了比较。

以下代码行展示了局部变量声明的语法。可选的初始化器由等号及其后的初始化值组成。

变量名

↓

`类型` `标识符` = `值`;

↑

可选的初始化器

- 局部变量的存在范围仅限于其被创建的那个代码块。
  - 它在声明的位置开始存在。
  - 当代码块执行完毕时，它便消亡。
- 你可以在方法体中的任意位置声明局部变量。

下面的示例演示了三个 `int` 类型局部变量的声明和使用。

```csharp
static void Main()
{
    int FirstInt = 15;
    int SecondInt = 13;
    int Total = FirstInt + SecondInt;
    ...
}
```

**表 5-1.** *实例字段与局部变量对比*

| 方面 | 实例字段 | 局部变量 |
|------|----------|----------|
| 生命周期 | 从实例创建时开始，到实例不再可访问时结束。 | 从代码块中声明的位置开始，到代码块执行完毕时结束。 |
| 隐式初始化 | 初始化为类型的默认值。 | 没有隐式初始化。在显式赋值之前，其值保持未定义状态。 |
| 存储区域 | 类的所有字段都存储在堆上，无论它们是值类型还是引用类型。 | 值类型：存储在栈上。引用类型：引用存储在栈上，数据存储在堆上。 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 嵌套代码块中的局部变量

方法体内可以嵌套其他代码块。

- 可以有任意数量的代码块，它们可以是顺序排列或进一步嵌套的。代码块可以嵌套到任意层级。
- 局部变量可以在嵌套代码块内部声明，并且与所有局部变量一样，它们的生命周期仅限于声明它们的那个代码块。

图 5-3 展示了两个局部变量的生命周期，同时给出了代码和栈的状态。

- 变量 `var1` 在方法体中、嵌套代码块之前被声明。
- 变量 `var2` 在嵌套代码块内部被声明。它从声明那一刻起存在，直到其所在代码块结束为止。
- 当控制流离开嵌套代码块时，其中的局部变量会从栈中弹出。

**图 5-3.** *局部变量的生命周期*

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### 控制流

方法包含了构成程序行为的大部分代码。其余代码位于其他函数成员（如属性和运算符）中——但方法体占据了主要部分。

术语“控制流”指的是程序执行的流程。默认情况下，程序执行按顺序从一个语句移动到下一个语句。控制语句允许你修改执行的顺序。

在本节中，我将简要介绍一些你可以在代码中使用的控制语句。第 9 章会详细讲解它们。

- *选择语句：* 这些语句允许你选择要执行哪个语句或语句块。
  - `if`：有条件地执行一个语句。
  - `if...else`：有条件地执行两个语句中的一个。
  - `switch`：从一组语句中有条件地执行一个语句。
- *迭代语句：* 这些语句允许你循环或重复执行一个语句块。
  - `for`：循环——在顶部进行测试。
  - `while`：循环——在顶部进行测试。
  - `do`：循环——在底部进行测试。
  - `foreach`：针对集合中的每个成员执行一次。


### 跳转语句

这些语句允许你从块或方法中的一个位置跳转到另一个位置。

- `break`：退出当前循环。
- `continue`：跳转到当前循环的底部。
- `goto`：跳转到带标签的语句。
- `return`：将执行权返回给调用方法。

例如，下面的方法演示了几种控制流语句。不必纠结于细节。

```csharp
void SomeMethod()
{
    int IntVal = 3;
    相等比较运算符
    ↓
    if (IntVal == 3) // if 语句
        Console.WriteLine("Value is 3.");
    for (int i = 0; i < 5; i++) // for 语句
        Console.WriteLine("Value of i: {0}", i);
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### 方法调用

你可以在方法体内部调用其他方法。

- *调用方法*（call a method）和*调用方法*（invoke a method）这两个短语是同义的。
- 调用方法时需要使用方法名以及参数列表（稍后会讨论）。

例如，下面的类声明了一个名为 `PrintDateAndTime()` 的方法，该方法在 `Main()` 方法内部被调用。

```csharp
class MyClass
{
    void PrintDateAndTime() // 声明方法。
    {
        DateTime dt = DateTime.Now; // 获取当前日期和时间。
        Console.WriteLine("{0}", dt); // 输出日期和时间。
    }

    static void Main() // 声明方法。
    {
        MyClass mc = new MyClass();
        mc.PrintDateAndTime(); // 调用方法。
    }
}
```

图 5-4 展示了调用方法时的动作序列：

1. 当前方法的执行在调用点暂停。
2. 控制权转移到被调用方法的开头。
3. 被调用方法执行直至完成。
4. 控制权返回给调用方法。

**图 5-4.** *调用方法时的控制流*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 返回值

方法可以向调用代码返回一个值。返回值被插入到调用代码中发生调用的表达式位置。

- 要返回值，方法必须在方法名前声明一个*返回类型*。
- 如果方法不返回值，则必须声明返回类型为 `void`。

下面的代码展示了两条方法声明。第一个返回 `int` 类型的值。第二个不返回值。

```csharp
int GetHour() { ... }
void DisplayHour() { ... }
```

声明了返回类型的方法必须使用以下形式的 `return` 语句从方法中返回值，该形式在关键字 `return` 后跟一个表达式。方法的每条执行路径都必须以这种形式的 `return` 语句结束。

`return Expression;` // 返回值。

例如，下面的代码展示了一个名为 `GetHour()` 的方法，它返回一个 `int` 类型的值。

```csharp
int GetHour()
{
    DateTime dt = DateTime.Now; // 获取当前日期和时间。
    int hour = dt.Hour; // 获取小时数。
    return hour; // 返回一个 int 值。
}
```

你也可以返回用户定义类型的对象。例如，下面的代码返回一个 `MyClass` 类型的对象。

```csharp
MyClass method3()
{
    MyClass mc = new MyClass();
    ...
    return mc; // 返回一个 MyClass 对象。
}
```

再举一个例子，在下面的代码中，方法 `GetHour()` 在 `Main()` 的 `WriteLine` 语句中被调用，并将一个 `int` 值返回到 `WriteLine` 语句中的那个位置。

```csharp
class MyClass
{
    public int GetHour()
    {
        DateTime dt = DateTime.Now; // 获取当前日期和时间。
        int hour = dt.Hour; // 获取小时数。
        return hour; // 返回一个 int 值。
    }
}

class Program
{
    static void Main()
    {
        MyClass mc = new MyClass();
        Console.WriteLine("Hour: {0}", mc.GetHour());
    }
}
```

# 第 5 章 ■ 方法

## return 语句与 void 方法

在前一节中，你看到返回值的方法必须包含 return 语句。`void`方法不需要 return 语句。当控制流到达方法体的右花括号时，控制权返回给调用代码。没有值被插回调用代码中。

然而，通常情况下，当某些条件满足时，你可以通过提前退出方法来简化程序逻辑。

- 你可以随时使用以下形式的`return`语句从方法中退出，不带参数：`return;`
- 这种形式的`return`语句只能用于声明为`void`的方法。

例如，以下代码展示了一个名为`SomeMethod`的`void`方法的声明，它有三个可能返回调用代码的位置。前两个位置位于称为`if`语句的分支中，这将在第 9 章中介绍。最后一个位置是方法体的末尾。

```
void SomeMethod()
{
...
if( SomeCondition ) // 如果……
return; // 返回调用代码。
...
if( OtherCondition ) // 如果……
return; // 返回调用代码。
...
} // 返回调用代码。
```

以下代码展示了一个带有`return`语句的`void`方法的示例。该方法仅在时间过了中午后输出一条消息。该过程如图 5-5 所示，步骤如下：

- 首先，方法获取当前日期和时间。（现在不必担心理解这个细节。）
- 如果小时数小于 12（即中午之前），则执行`return`语句，控制立即返回调用方法。
- 如果小时数大于等于 12，则跳过`return`语句，并执行`WriteLine`语句。

```
class MyClass {
    void TimeUpdate() {
        DateTime dt = DateTime.Now; // 获取当前日期和时间。
        if (dt.Hour < 12) // 如果小时小于 12，
            return; // 则返回。
        Console.WriteLine("It's afternoon!"); // 否则，打印消息。
    }
    static void Main() {
        MyClass mc = new MyClass(); // 创建类的实例。
        mc.TimeUpdate(); // 调用方法。
    }
}
```

**图 5-5.** *使用带有 void 返回类型的 return 语句*

### 参数

到目前为止，你已经看到方法是命名的代码单元，可以从程序中的许多地方调用，并且可以向调用代码返回单个值。返回单个值当然很有用，但如果你需要返回多个值呢？另外，能够在方法开始执行时将数据传递给方法也很有用。参数是允许你完成这两件事的特殊变量。

#### 形参

形参是在方法的参数列表中声明的局部变量，而不是在方法体中声明的。

以下方法头展示了参数声明的语法。它声明了两个形参——一个是`int`类型，另一个是`float`类型。

```
public void PrintSum( int x, float y )
{ ... }
```

- 因为形参是变量，它们有数据类型和名称，并且可以被写入和读取。
- 与方法中的其他局部变量不同，形参是在方法体外部定义的，并在方法启动前被初始化，除了一种情况（我稍后会介绍）。
- 参数列表可以包含任意数量的形参声明，声明之间必须用逗号分隔。


## 第 5 章：方法

在整个方法体中，形式参数的使用方式与其他局部变量基本相同。例如，下面声明的 `PrintSum` 方法使用了两个形式参数 `x` 和 `y`，以及一个局部变量 `Sum`，它们均为 `int` 类型。

```
public void PrintSum( int x, int y )
{
    int Sum = x + y;
    Console.WriteLine("Newsflash: {0} + {1} is {2}", x, y, Sum);
}
```

## 实际参数

当代码调用方法时，形式参数的值必须在方法体开始执行之前完成初始化。

* 用于初始化形式参数的表达式或变量称为**实际参数**。
* 实际参数放在方法调用的参数列表中。

例如，下面的代码展示了调用 `PrintSum` 方法，该方法有两个 `int` 类型的实际参数。

```
PrintSum( 5, SomeInt );
  ↑         ↑
表达式       int 类型的变量
```

调用方法时，每个实际参数的值用于初始化对应的形式参数，然后执行方法体。图 5-6 展示了实际参数与形式参数之间的关系。

**图 5-6.** *实际参数初始化对应的形式参数*

调用方法时必须满足以下条件：

* 实际参数的数量必须与形式参数的数量相同（有一个例外，稍后会讨论）。
* 每个实际参数的类型必须与对应形式参数的类型匹配。

## 带输入参数的方法示例

在下面的代码中，`MyClass` 类声明了两个方法：一个接收两个整数并返回它们的和，另一个接收两个浮点数并返回它们的平均值。

```
class MyClass                 形式参数
{                                    ↓
    public int Sum(int x, int y)   // 声明方法。
    {
        return x + y;              // 返回和。
    }                      形式参数
                                    ↓
    public float Avg(float Input1, float Input2) // 声明方法。
    {
        return (Input1 + Input2) / 2.0F;          // 返回平均值。
    }
}

class Class1
{
    static void Main()
    {
        MyClass MyT = new MyClass();
        int SomeInt = 6;
        Console.WriteLine
            ("Newsflash: Sum: {0} and {1} is {2}",
             5, SomeInt, MyT.Sum( 5, SomeInt )); // 调用方法。
                                                   ↑
        Console.WriteLine                         实际参数
            ("Newsflash: Avg: {0} and {1} is {2}",
             5, SomeInt, MyT.Avg( 5, SomeInt )); // 调用方法。
    }                                                      ↑
}                                                  实际参数
```

这段代码产生以下输出：

```
Newsflash: Sum: 5 and 6 is 11
Newsflash: Avg: 5 and 6 is 5.5
```

### 值参数

参数有几种类型，它们以略微不同的方式在方法之间传递数据。到目前为止你看到的类型是默认类型，称为**值参数**。

使用值参数时，数据通过将实际参数的值复制到形式参数来传递。调用方法时，系统会执行以下操作：

* 在栈上为形式参数分配空间
* 将实际参数复制到形式参数

值参数的实际参数不一定非得是变量，它可以是任何能计算出匹配类型的表达式。例如，下面的代码展示了两次方法调用。第一次，实际参数是一个 `float` 类型的变量；第二次，它是一个计算结果为 `float` 类型的表达式。

```
float func1( float Val ) // 声明方法。
{ ... }                     ↑
                        float 数据类型

{
    float j = 2.6F;
    float k = 5.1F;        float 变量
                                ↓
    float fValue1 = func1( k );               // 方法调用
    float fValue2 = func1( (k + j) / 3 );     // 方法调用
    ...                                           ↑
}                                     计算结果为 float 的表达式
```

变量在用作实际参数之前必须先被赋值（输出参数除外，稍后会介绍）。对于引用类型，变量可以赋值为一个引用或 `null`。

第 3 章介绍了**值类型**。还记得吗，值类型是包含自身数据的类型。不要与现在讲的**值参数**混淆，它们完全不同。请记住：**值参数**是指将实际参数的值复制给形式参数的参数类型。

例如，下面的代码展示了一个名为 `MyMethod` 的方法，它接受两个参数：一个 `MyClass` 类型的变量和一个 `int` 类型的变量。

* 该方法将类中的字段和 `int` 变量分别增加 5。
* 你可能还会注意到 `MyMethod` 使用了修饰符 `static`，这是之前没见过的。现在可以先忽略它，我将在第 6 章讨论静态方法。

```
class MyClass
{ public int Val = 20; } // 将字段初始化为 20。

class Program             形式参数
{                                ↓
    static void MyMethod( MyClass f1, int f2 )
    {
        f1.Val = f1.Val + 5;   // 给 f1 参数的字段加 5。
        f2 = f2 + 5;           // 给第二个参数加 5。
    }

    static void Main( )
    {
        MyClass A1 = new MyClass();
        int A2 = 10;
        MyMethod( A1, A2 );    // 调用方法。
    }                              ↑
}                           实际参数
```

图 5-7 展示了方法执行不同阶段中实际参数和形式参数的值：

* 方法调用前，将用作实际参数的变量 `A1` 和 `A2` 已经在栈上。
* 在方法开始时，系统已在栈上为形式参数分配了空间，并将实际参数的值复制过去。
  – 由于 `A1` 是引用类型，复制的是**引用**，导致实际参数和形式参数都指向堆中的同一个对象。
  – 由于 `A2` 是值类型，复制的是**值**，产生了一个独立的数据项。
* 方法结束时，`f2` 和对象 `f1` 的字段都增加了 5。
* 方法执行完毕后，形式参数从栈中弹出。
  – 值类型的 `A2` 的**值不受**方法内操作的影响。
  – 而引用类型的 `A1` 的**值则被**方法内的操作改变了。

**图 5-7.** *值参数*

### 引用参数

第二种参数类型称为**引用参数**。

* 使用引用参数时，必须在方法声明和方法调用中同时使用 `ref` 修饰符。
* 实际参数**必须**是变量，且在使用前必须先赋值。如果是引用类型变量，可以赋值为一个引用或 `null`。

例如，下面的代码展示了声明和调用的语法。

```
包含 ref 修饰符。
         ↓
void MyMethod( ref int val )   // 方法声明
{ ... }

int y = 1;                     // 实际参数的变量
MyMethod ( ref y );            // 方法调用
            ↑
包含 ref 修饰符。

MyMethod ( ref 3+5 );          // 错误！
            ↑
必须使用变量。
```

请记住，值参数会在栈上为形式参数分配内存。相比之下，引用参数具有以下特点：

* 不会在栈上为形式参数分配新内存。
* 形式参数名成为实际参数变量的别名，指向同一块内存位置。



因为形参名和实参名引用同一内存位置，所以在方法执行期间对形参所做的任何更改，在方法完成后通过实参变量都是可见的。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章：方法

例如，下面的代码再次展示了方法`MyMethod()`，不过这次参数是引用参数而不是值参数。

```
class MyClass
{ public int Val = 20; } // Initialize field to 20.

class Program ref modifier ref modifier
{ ↓ ↓
static void MyMethod(ref MyClass f1, ref int f2)
{
    f1.Val = f1.Val + 5; // Add 5 to field of f1 param.
    f2 = f2 + 5; // Add 5 to second param.
}
static void Main()
{
    MyClass A1 = new MyClass();
    int A2 = 10;
    MyMethod(ref A1, ref A2); // Call the method.
} ↑ ↑
} ref modifiers
```

图 5-8 说明了在方法执行的不同阶段实参和形参值的以下几点：

- 在方法调用之前，将用作实参的变量`A1`和`A2`已经在栈上。
- 在方法开始时，形参的名称已被设置为实参的别名。变量`A1`和`f1`引用同一内存位置，`A2`和`f2`引用同一内存位置。
- 在方法结束时，`f2`和`f1`对象的字段都已增加 5。
- 方法执行之后，形参的名称超出作用域，但引用类型的`A1`和值类型的`A2`的值都已通过方法内的操作发生了更改。

**图 5-8.** *引用参数*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 输出参数

*输出参数*用于将方法内部的数据传递回调用代码。它们与引用参数非常相似。与引用参数一样，输出参数具有以下要求：

- 你必须在方法声明和调用中都使用修饰符。对于输出参数，修饰符是`out`而不是`ref`。
- 实参*必须*是一个变量——不能是其他类型的表达式。

例如，下面的代码声明了一个名为`MyMethod()`的方法，它接受一个输出参数。

```
out modifier
↓
void MyMethod( out int val ) // Method declaration
{ ... }
...
int y = 1; // Variable for the actual parameter
MyMethod ( out y ); // Method call
↑
out modifier
```

与引用参数一样，形参充当实参的别名。形参和实参都是同一内存位置的名称。显然，方法中对形参所做的任何更改，在方法之后通过实参变量都是可见的。

与引用参数不同，输出参数需要满足以下条件：

- 在方法调用之前，你不需要初始化或赋值给实参变量。实参的初始值无关紧要。
- 在方法内部，输出参数必须先被赋值，然后才能被读取。
- 在方法退出之前，*必须*为每个输出参数赋值。

由于方法内部的代码在读取输出变量之前必须先写入它，因此不可能通过使用输出参数将数据*传入*方法。事实上，如果方法中存在任何执行路径，在方法给输出参数赋值之前尝试读取它的值，编译器将产生错误消息。

```
↓ ↓
public void Add2( out int InRef )
{
```


# 第 5 章 ■ 方法

图 5-9 说明了方法执行过程中各阶段实参和形参值的以下情况：

- 在方法调用之前，将用作实参的变量 `A1` 和 `A2` 已在栈上。
- 在方法开始时，形参的名称被设置为实参的别名。变量 `A1` 和 `f1` 引用同一内存位置，`A2` 和 `f2` 引用同一内存位置。*名称* `A1` 和 `A2` 超出作用域，无法在方法内部访问。
- 在方法内部，代码创建了一个 `MyClass` 类型的对象并将其赋给 `f1`。然后它给 `f1` 的字段赋值，同时也给 `f2` 赋值。对 `f1` 和 `f2` 的赋值都是必需的，因为它们是输出参数。
- 方法执行之后，形参的名称超出作用域，但 `A1`（引用类型）和 `A2`（值类型）的值都已通过方法内的活动被改变。

**图 5-9.** *输出参数*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 参数数组

在我介绍过的参数类型中，每个形参必须恰好对应一个实参。*参数数组*则不同，它允许某个特定形参对应*零个或多个*实参。

参数列表中只能有一个参数数组。如果有的话，它必须是列表中的最后一个参数。要声明参数数组，请执行以下操作：

- 在数据类型前使用 `params` 修饰符。
- 在数据类型后放置一组空方括号。

下面的方法头展示了声明 `int` 类型参数数组的语法。在此示例中，形参 `InputList` 可以表示零个或多个实际的 `int` 参数。

```
Array of ints
↓
void ListInts( params int[] InputList )
{ ... ↑ ↑
Modifier Parameter name
```

类型名称后的空方括号表示该参数将是一个 `int` 的*数组*。你暂时无需担心数组的细节，第 14 章会详细介绍。不过，就我们目前的目的而言，你只需要知道数组是：

- 同一类型数据项的有序集合
- 通过数值索引访问
- 一种引用类型，因此其所有数据项都存储在堆中

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### 方法调用

你可以通过两种方式提供实参。可使用的形式如下：

- 数据类型元素的逗号分隔列表

  ```csharp
  ListInts( 10, 20, 30 ); // Three ints
  ```

- 数据类型元素的一维数组

  ```csharp
  int[] IntArray = {1, 2, 3};
  ListInts( IntArray ); // An array variable
  ```

注意在这些示例中，你在调用时没有使用 `params` 修饰符。参数数组中使用修饰符的方式与其他参数类型的模式不一致。

- 其他参数类型是一致的，它们要么使用修饰符，要么不使用修饰符。
  – 值参数在*声明*和*调用*中*均不*使用修饰符。

## 扩展形式

首先，你将检查调用中使用单独实际参数的形式。这有时称为*扩展形式*。

例如，下面代码中方法 `ListInts` 的声明与其后的所有方法调用匹配，尽管它们具有不同数量的实际参数。

```
void ListInts( params int[] InputList ) { ... } // 方法声明

...

ListInts( ); // 0 个实际参数
ListInts( 1, 2, 3 ); // 3 个实际参数
ListInts( 4, 5, 6, 7 ); // 4 个实际参数
ListInts( 8, 9, 10, 11, 12 ); // 5 个实际参数
```

当对参数数组使用带有单独实际参数的调用时，编译器会执行以下操作：

-   获取实际参数列表，并用它们在堆上创建并初始化一个数组。
-   将对数组的引用存储到栈上的形式参数中。
-   如果形式参数数组对应的位置没有实际参数，编译器会创建一个包含 0 个元素的数组并使用它。

例如，下面的代码声明了一个名为 `ListInts` 的方法，它接受一个参数数组。`Main` 声明了三个 `int` 并将它们传递给该数组。

```csharp
class MyClass 参数数组
{ ↓
public void ListInts( params int[] inVals )
{
    if (inVals != null)
        for (int i = 0; i < inVals.Length; i++) // 处理数组。
        {
            inVals[i] = inVals[i] * 10;
            Console.WriteLine("{0} ", inVals[i]); // 显示新值。
        }
}
}

class Program
{
    static void Main()
    {
        int first = 5, second = 6, third = 7; // 声明三个 int。
        MyClass mc = new MyClass();
        mc.ListInts( first, second, third ); // 调用方法。
        ↑
        实际参数
        Console.WriteLine("{0}, {1}, {2}", first, second, third);
    }
}
```

此代码产生以下输出：

```
5, 6, 7
```

图 5-10 说明了在方法执行的各个阶段，关于实际参数和形式参数值的以下几点：

-   调用方法之前，三个实际参数已经在栈上。
-   方法开始时，三个实际参数已用于在堆上初始化一个数组，并且对该数组的引用已赋给形式参数 `InputList`。
-   在方法内部，代码首先检查数组引用不是 `null`，然后通过将数组中的每个元素乘以 10 并存储回去来处理数组。
-   方法执行后，形式参数 `InputList` 超出作用域。

**图 5-10.** *参数数组*

关于参数数组需要记住的重要一点是，当数组在堆上创建时，实际参数的值被*复制*到数组中。由此，它们类似于值参数：

-   如果数组参数是值类型，则复制*值*，并且实际参数在方法内部*不受影响*。
-   如果数组参数是引用类型，则复制*引用*，并且实际参数所引用的对象在方法内部*可能受影响*。

## 数组作为实际参数

你也可以在调用方法之前创建并填充一个数组，然后将单个数组变量作为实际参数传递。在这种情况下，编译器使用*你提供的*数组，而不是创建一个新数组。

例如，下面代码使用了上一个示例中声明的方法 `ListInts`。在此代码中，`Main` 创建了一个数组，并使用该数组变量作为实际参数，而不是使用单独的整数。

```csharp
static void Main()
{
```


```csharp
int[] MyArr = new int[] { 5, 6, 7 }; // Create and initialize array.

MyClass mc = new MyClass();

mc.ListInts(MyArr); // Call method.

foreach (int x in MyArr)
    Console.WriteLine("{0}", x); // Print out each element.
}
```

此代码产生以下输出：

## 参数类型摘要

由于有四种参数类型，有时很难记住它们各自的特点。表 5-2 总结了它们，便于比较和对照。

**表 5-2. 参数类型语法用法摘要**

| 参数类型 | 修饰符 | 声明时使用？ | 调用时使用？ | 实现 |
|----------|--------|--------------|----------------|------|
| 值 | 无 | | | 系统将实参复制给形参。 |
| 引用 | `ref` | 是 | 是 | 形参是实参的别名。 |
| 输出 | `out` | 是 | 是 | 形参是实参的别名。 |
| 数组 | `params` | 是 | 否 | 这允许向方法传递可变数量的实参。 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章：方法

## 堆栈帧

到目前为止，你知道局部变量和参数都保存在堆栈上。让我们更深入地看看这种组织方式。

当调用一个方法时，会在堆栈顶部分配内存，用于保存与该方法相关的若干数据项。这块内存被称为该方法的*堆栈帧*。

- 堆栈帧包含用于保存以下内容的内存：
  - 返回地址——即方法退出时恢复执行的位置
  - 那些分配内存的参数，即方法的值参数，以及参数数组（如果有）
  - 与方法调用相关的各种其他管理数据项
- 当调用方法时，其整个堆栈帧被压入堆栈。
- 当方法退出时，其整个堆栈帧从堆栈中弹出。弹出堆栈帧有时称为*展开*堆栈。

例如，以下代码声明了三个方法。`Main`调用`MethodA`，`MethodA`调用`MethodB`，从而创建了三个堆栈帧。当方法退出时，堆栈展开。

```csharp
class Program
{
    static void MethodA(int par1, int par2)
    {
        Console.WriteLine("Enter MethodA: {0}, {1}", par1, par2);
        MethodB(11, 18); // Call MethodB.
        Console.WriteLine("Exit MethodA");
    }

    static void MethodB(int par1, int par2)
    {
        Console.WriteLine("Enter MethodB: {0}, {1}", par1, par2);
        Console.WriteLine("Exit MethodB");
    }

    static void Main()
    {
        Console.WriteLine("Enter Main");
        MethodA(15, 30); // Call MethodA.
        Console.WriteLine("Exit Main");
    }
}
```

此代码产生以下输出：

```text
Enter Main
Enter MethodA: 15, 30
Enter MethodB: 11, 18
Exit MethodB
Exit MethodA
Exit Main
```

图 5-11 显示了每个方法的堆栈帧在方法调用时如何放置在堆栈上，以及方法完成时堆栈如何展开。

**图 5-11.** *简单程序中的堆栈帧*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 递归

除了调用其他方法，方法也可以调用自身。这被称为*递归*。

递归可以产生非常优雅的代码，例如以下计算数字阶乘的方法。注意在方法内部，该方法使用比输入参数小 1 的实参调用自身。

```csharp
int Factorial(int InValue)
{
    if (InValue <= 1)
        return InValue;
    else
        return InValue * Factorial(InValue - 1); // Call Factorial again.
}  // Calls itself
```

方法调用自身的机制与调用另一个不同方法完全相同。每次调用该方法时，都会在堆栈上压入一个新的堆栈帧。

例如，在以下代码中，方法`Count`使用比输入参数小 1 的值调用自身，然后打印其输入参数。随着递归加深，堆栈变得越来越大。


```csharp
class Program
{
    public void Count(int InVal)
    {
        if (InVal == 0)
            return;
        Count(InVal - 1); // Invoke this method again.
        ↑
        Calls itself
        Console.WriteLine("{0} ", InVal);
    }

    static void Main()
    {
        Program pr = new Program();
        pr.Count(3);
    }
}
```

这段代码产生以下输出：

图 5-12 演示了这段代码。注意当输入值为 3 时，方法 `Count` 共有四个不同且独立的栈帧，每个栈帧都有自己的输入参数 `InVal` 值。

**图 5-12.** *递归示例*

### 方法重载

一个类中可以包含多个同名方法，这称为*方法重载*。每个同名方法必须具有与其他方法不同的*签名*。

- 方法的签名由方法声明的方法头中的以下信息组成：
  - 方法的名称
  - 参数的数量
  - 参数的数据类型和顺序
  - 参数修饰符
- 返回类型*不属于*签名的一部分——尽管人们常误以为它是。
- 形式参数的*名称*也不属于签名。

```
不属于签名
↓
long AddValues( int a, out int b) { ... }
↑
签名
```

例如，以下四个方法是方法名 `AddValues` 的重载。

```csharp
class A
{
    long AddValues( int a, int b) { return a + b; }
    long AddValues( int a, int b, int c) { return a + b + c; }
    long AddValues( float a, float b) { return a + b; }
    long AddValues( long a, long b) { return a + b; }
}
```

以下代码展示了对方法名 `AddValues` 进行非法重载的尝试。这两个方法在返回类型和形式参数名称上有所不同，但它们的签名相同，因为它们具有相同的方法名，且参数的数量、类型和顺序也相同。编译器会为此代码产生错误消息。

```csharp
class B                 签名
{                       ↓
    long AddValues( long a, long b) { return a+b; }
    int  AddValues( long c, long d) { return a+b; }
}                       ↑
                        签名
```

### 类成员

前两章介绍了九种成员类型中的两种：字段和方法。本章我将介绍更多类成员类型，并讨论类成员的生命周期。

表 6-1 列出了类成员的类型。已经介绍过的用菱形标记，本章将要介绍的用对勾标记，后面章节中会介绍的用空心方框标记。

**表 6-1.** *类成员类型*

**数据成员**          **函数成员**

**(存储数据)**          **(执行代码)**

✦ 字段                 ✦ 方法

✓ 运算符              ✓ 常量

✓ 属性               ✓ 索引器

✓ 构造函数

❏ 事件

✓ 终结器

## 成员修饰符的顺序

之前你已经看到，字段和方法的声明中可以包含 `public` 和 `private` 等修饰符。本章我将讨论一些额外的修饰符。由于其中许多修饰符可以一起使用，那么问题来了：它们应该按什么顺序排列？

# 第 6 章：深入类的探讨

类成员声明语句由以下部分组成：核心声明、一组可选的 `modifiers`（修饰符）以及一组可选的 `attributes`（属性）。用于描述该结构的语法如下：

`[ attributes ] [ modifiers ] CoreDeclaration`

- 修饰符（如果有）必须放在核心声明之前。
- 属性（如果有）必须放在修饰符和核心声明之前。
- 方括号表示其中的组件集是可选的。

当一个声明包含多个修饰符时，它们可以按任意顺序放在核心声明之前。到目前为止，我只讨论过两个修饰符：`public` 和 `private`。当有多个属性时，它们可以按任意顺序放在修饰符之前。我将在第 21 章讨论属性。

例如，`public` 和 `static` 都是修饰符，可以一起用于修改某些声明。由于它们都是修饰符，因此可以按任意顺序放置。以下两行是等价的：

```
public static int MaxVal;
static public int MaxVal;
```

图 6-1 展示了这些组件在到目前为止介绍过的成员类型（字段和方法）上的应用顺序。注意，字段的类型和方法的返回类型不是修饰符——它们是核心声明的一部分。

**图 6-1.** *属性、修饰符和核心声明*

## 实例类成员

类成员可以与实例相关联，也可以与类本身相关联。默认情况下，成员与实例相关联。你可以把类的每个实例看作拥有自己的类成员副本。这些成员被称为*实例成员*。

更改一个实例字段的值不会影响任何其他实例中成员的值。到目前为止，你看到的字段和方法都是实例字段和实例方法。

例如，下面的代码声明了一个类 `D`，其中包含一个整数字段 `Mem1`。`Main` 创建了两个类的实例。每个实例都有自己的 `Mem1` 字段副本。更改一个实例的字段副本值不会影响其他实例的副本值。

图 6-2 展示了类 `D` 的两个实例。

```csharp
class D
{
    public int Mem1;
}

class Program
{
    static void Main()
    {
        D d1 = new D();
        D d2 = new D();
        d1.Mem1 = 10;
        d2.Mem1 = 28;
        Console.WriteLine("d1 = {0}, d2 = {1}", d1.Mem1, d2.Mem1);
    }
}
```

该代码产生以下输出：

```
d1 = 10, d2 = 28
```

**图 6-2.** *两个带有实例数据成员的实例*

## 静态字段

除了实例字段，类还可以有*静态字段*。

- 静态字段由类的*所有*实例*共享*。
  - 对于静态字段，所有实例访问同一个内存位置。
  - 如果一个实例更改了该内存位置的值，则更改对所有实例可见。
- 使用 `static` 修饰符将字段声明为静态，如下所示：

```csharp
class D
{
    int Mem1;        // 实例字段
    static int Mem2; // 静态字段
    ↑
    关键字
}
```

例如，图 6-3 中的代码声明了类 `D`，包含静态字段 `Mem2` 和实例字段 `Mem1`。`Main` 定义了两个类 `D` 的实例。

- 因为 `Mem2` 是静态的，所以类 `D` 的两个实例共享同一个 `Mem2` 字段。
- 如果在一个实例中更改了 `Mem2`，另一个实例中的 `Mem2` 也会被更改。
- 成员 `Mem1` 未声明为静态，因此每个实例都有自己的副本。

**图 6-3.** *静态和非静态数据成员*

# 从类外部访问静态成员

在上一章中，你看到了点语法符号用于从类外部访问实例成员。点语法符号由实例名称后跟一个点，再后跟成员名称组成。

静态成员与实例成员类似，也可以从类外部使用点语法符号来访问。但不同的是，必须使用*类名*而不是*实例名*，如下所示：

```
Class name
    ↓
D.Mem2 = 5; // Accessing the static class member
    ↑
Member name
```

## 静态字段示例

下面的代码扩展了前面的类 `D`，添加了两个方法：
- 一个方法设置两个数据成员的值。
- 另一个方法显示两个数据成员的值。

```csharp
class D {
    int Mem1;
    static int Mem2;

    public void SetVars(int v1, int v2) // Set the values
    { Mem1 = v1; Mem2 = v2; }
        ↑ Access as if it were an instance field

    public void Display( string str )
    { Console.WriteLine("{0}: Mem1= {1}, Mem2= {2}", str, Mem1, Mem2); }
}   ↑ Access as if it were an instance field

class Program {
    static void Main()
    {
        D d1 = new D(), d2 = new D(); // Create two instances.
        d1.SetVars(2, 4);            // Set d1's values.
        d1.Display("d1");
        d2.SetVars(15, 17);          // Set d2's values.
        d2.Display("d2");
        d1.Display("d1");            // Display d1 again and notice that the
    }                                // value of static member Mem2 has changed!
}
```

前面的代码产生以下输出：

```
d1: Mem1= 2, Mem2= 4
d2: Mem1= 15, Mem2= 17
d1: Mem1= 2, Mem2= 17
```

## 静态成员的生命周期

实例成员在实例创建时产生，在实例销毁时消亡。而静态成员即使在没有类的*任何实例*的情况下也存在并可访问。

图 6-4 展示了一个具有静态字段 `Mem2` 的类 `D`。尽管 `Main` 没有定义该类的任何实例，但它将值 `5` 赋给静态字段并将其打印出来。

**图 6-4.** *没有类实例的静态字段*

图 6-4 中的代码产生以下输出：

```
Mem2 = 5
```

> **注意** 即使没有类的实例，静态成员也存在。

## 静态函数成员

除了静态字段，还有静态函数成员。

- 静态函数成员与静态字段类似，独立于任何类实例。即使没有类的实例，也可以调用静态方法。
- 静态函数成员不能访问实例成员，但可以访问其他静态成员。

例如，下面的类包含一个静态字段和一个静态方法。注意，该静态方法的方法体访问了静态字段。

```csharp
class X
{
    static public int A;              // Static field
    static public void PrintValA()    // Static method
    {
        Console.WriteLine("Value of A: {0}", A);
    }        ↑
}     Accessing the static field
```

下面的代码使用了前面定义的类 `X`。图 6-5 说明了该代码。

```csharp
class Program
{
    static void Main()
    {
        X.A = 10;        // Use dot-syntax notation
        X.PrintValA();   // Use dot-syntax notation
    }        ↑
}     Class name
```

这段代码产生以下输出：

```
Value of A: 10
```

**图 6-5.** *即使没有类的实例，也可以调用类的静态方法。*

## 其他静态类成员类型

可以声明为静态的类成员类型在表 6-2 中用对勾标出。其他成员类型不能声明为静态。

**表 6-2.** *可声明为静态的类成员类型*

| 数据成员（存储数据） | 函数成员（执行代码） |
|---------------------|---------------------|
| ✓ 字段              | ✓ 方法              |
|                     | ✓ 运算符            |
| 常量                | ✓ 属性              |
| 索引器              | ✓ 构造函数          |
|                     | ✓ 事件              |
| 终结器              |                     |


# 第 6 章 ■ 深入类

## 常量

在九种类成员类型中，有两种是*数据*成员类型。第一种是字段，我们已经讨论过。第二种是*常量*。你可以把常量看作一种值不能改变的“变量”。

- 常量*必须在声明时初始化*。
- 常量在声明后*不能更改*。
- 有两种常量：
  - 成员常量，类似于字段——但不可变
  - 局部常量，类似于局部变量——但不可变

常量的核心声明如下所示。请注意，其语法与字段或变量的声明相同，但有以下区别：

- 在前面加上关键字 `const`
- 必须包含初始化器

> **注意** 关键字 `const` 不是修饰符，而是核心声明的一部分。它必须紧挨着类型之前放置。

关键字
↓
`const` *类型* *标识符* `=` *值*;
↑
需要初始化器

> **注意** 与 C 和 C++ 不同，C# 中没有全局常量。每个常量都必须在类型内部声明。

与字段类似，常量成员在类声明中声明，如下所示：

```csharp
class MyClass
{
    const int IntVal = 100;   // 定义一个名为 IntVal 的 int 类型常量
    ↑                         // 并将其值初始化为 100
}   类型 初始化器

const double PI = 3.1416;     // 错误：不能在类型声明外部声明
```

用于初始化常量的值必须在编译时可计算。

```csharp
class MyClass
{
    const int IntVal1 = 100;
    const int IntVal2 = 2 * IntVal1;   // 没问题，IntVal1 的值在上一行已设置
}
```

声明后不能再对常量进行赋值。

```csharp
class MyClass
{
    const int IntVal;     // 错误：需要初始化
    IntVal = 100;         // 错误：不允许赋值
}
```

### 常量类似于静态成员

常量成员的行为类似于静态值。它们对类的每个实例“可见”，并且即使没有类的任何实例，它们也是可用的。

例如，下面的代码声明了类 `X`，其中包含常量字段 `PI`。`Main` 没有创建任何 `X` 的实例，但仍然可以使用字段 `PI` 并打印其值。

```csharp
class X
{
    public const double PI = 3.1416;
}

class Program
{
    static void Main()
    {
        Console.WriteLine("pi = {0}", X.PI);   // 使用静态字段 PI
    }
}
```

这段代码产生以下输出：

```
pi = 3.1416
```

然而，与真正的静态成员不同，常量没有自己的存储位置，而是在编译时由编译器进行替换，方式类似于 C 和 C++ 中的 `#define` 值。如图 6-6 所示，该图展示了前面的代码。因此，尽管常量成员的行为类似静态成员，但不能将常量声明为 `static`。

```csharp
static const double PI = 3.14;
↑
错误：不能将常量声明为 static
```

**图 6-6.** *常量字段的行为类似静态字段，但在内存中没有存储位置。*

### 局部常量

局部常量类似于局部变量，在方法体或代码块中声明，并在其声明的块结束时超出作用域。例如，在下面的代码中，局部常量 `PI` 在 `Main` 结束时超出作用域。

```csharp
static void Main()
{
    const double PI = 3.1416;          // 局部常量
    for (int radius = 1; radius <= 5; radius++)
    {
        double area = radius * radius * PI;   // 读取局部常量
        Console.WriteLine("Radius: {0}, Area: {1}", radius, area);
    }
}
```

## 属性



## 属性基础

属性是表示类实例或类中数据项的一种成员。

使用属性看起来非常类似于对字段进行写入或读取，语法也相同。例如，以下代码演示了名为 `MyClass` 的类的使用，该类同时包含公共字段和公共属性。从使用方式上，你无法区分它们。

```
MyClass mc = new MyClass();

mc.MyField = 5; // 对字段赋值
mc.MyProperty = 10; // 对属性赋值
WriteLine("{0} {1}", mc.MyField, mc.MyProperty); // 读取字段和属性
```

与字段一样，属性具有以下特征：

- 它是一个命名的类成员。
- 它有一个类型。
- 它可以被赋值和读取。

然而，与字段不同的是，属性是一个*函数成员*。

- 它不会为数据存储分配内存！
- 它会执行代码。

**属性**是一对匹配的方法的命名集合，这些方法称为**访问器**。

- `set` 访问器用于给属性赋值。
- `get` 访问器用于从属性获取值。

图 6-7 展示了属性的表示形式。左侧代码显示了声明一个名为 `MyValue`、类型为 `int` 的属性的语法。右侧图展示了本文中如何用图形表示属性。访问器被描绘成从后部伸出，因为正如你马上会看到的，它们不能被直接调用。

**图 6-7.** *一个名为 MyValue 的 int 类型属性示例*

## 属性声明和访问器

属性访问器具有预定义的名称和语义，即 `set` 访问器和 `get` 访问器。你可以把 `set` 访问器看作一个带有单个参数的方法，用于“设置”属性的值。`get` 访问器没有参数，并从属性返回一个值。

- `set` 访问器始终具有以下特征：
  - 一个隐式的值参数，名为 `value`，类型与属性相同
  - 返回类型为 `void`
- `get` 访问器始终具有以下特征：
  - 没有参数
  - 返回类型与属性的类型相同

属性声明的结构如图 6-8 所示。注意图中两个访问器声明都没有*显式*的参数或返回类型声明。它们不需要，因为这些是隐含在属性类型中的。

**图 6-8.** *属性声明的语法和结构*

`set` 访问器中的隐式参数 `value` 是一个普通的值参数。像其他值参数一样，你可以用它向方法体（这里指访问器块）发送数据。一旦进入块内，你就可以像普通变量一样使用 `value`，包括给它赋值。

关于访问器的其他要点如下：

- `get` 访问器实现中的所有路径*必须*包含一个 `return` 语句，该语句返回一个属性类型的值。
- `set` 和 `get` 访问器可以按任意顺序声明，并且除了访问器之外，属性中不允许有其他方法。

## 属性示例

下面的代码展示了一个名为 `C1` 的类的声明示例，该类包含一个名为 `MyValue` 的属性。

- 注意属性本身并没有任何存储空间。相反，访问器决定了如何处理传入的数据，以及应传出哪些数据。在本例中，该属性使用一个名为 `TheRealValue` 的字段作为存储。
- `set` 访问器接收其输入参数 `value`，并将该值赋给字段 `TheRealValue`。
- `get` 访问器仅返回字段 `TheRealValue` 的值。

图 6-9 展示了这段代码。

```
class C1
{
    private int TheRealValue;   // 字段：已分配内存
    public int MyValue          // 属性：未分配内存
    {
        set
        {
            TheRealValue = value;
        }
        get
        {
            return TheRealValue;
        }
    }
}
```


# 第 6 章：深入认识类

**图 6-9.** *属性访问器通常使用字段进行存储*

## 使用属性

读写属性的方式与访问字段相同。访问器会被隐式调用。

- 若要写入属性，请将属性名放在赋值语句的左侧。
- 若要读取属性，请在表达式中使用属性名。

例如，下面的代码包含一个名为 `MyValue` 的属性的声明框架。读写该属性时只需使用属性名，就像使用字段名一样。

```
int MyValue // 属性声明
{
    set { ... }
    get { ... }
}

...

MyValue = 5; // 赋值：隐式调用 set 方法
z = MyValue; // 表达式：隐式调用 get 方法
```

根据你是要写入还是要读取属性，系统会隐式调用对应的访问器。你不能显式调用访问器，否则会产生编译错误。

```
y = MyValue.get(); // 错误！不能显式调用 get 访问器。
MyValue.set(5);    // 错误！不能显式调用 set 访问器。
```

## 属性与关联字段

属性通常与字段相关联。一种常见的做法是将类中的字段声明为私有，再声明一个公有属性，以便从类外部对字段进行受控访问。

例如，下面的代码使用公有属性 `MyValue` 来对私有字段 `TheRealValue` 进行受控访问。

```
class C1
{
    private int TheRealValue = 10; // 字段：已分配内存
    public int MyValue            // 属性：未分配内存
    {
        set { TheRealValue = value; } // 设置字段 TheRealValue 的值
        get { return TheRealValue; }  // 获取字段的值
    }
}

class Program
{
    static void Main()
    {
        C1 c = new C1();
        Console.WriteLine("MyValue: {0}", c.MyValue);
        c.MyValue = 20;
        Console.WriteLine("MyValue: {0}", c.MyValue);
    }
}
```

为属性及其关联字段命名有几种约定。一种约定是使用相同的字符串，但字段使用驼峰式大小写（首字母小写），属性使用帕斯卡式大小写。这违反了“仅大小写不同的标识符是不好的做法”这一通用规则，但它的好处是可以有意义地将两个标识符关联在一起。

另一种约定是属性使用帕斯卡式大小写，而字段在相同标识符前加下划线。

下面的代码展示了这两种约定：

```
private int firstField;   // 驼峰式大小写
public int FirstField     // 帕斯卡式大小写
{
    get { return firstField; }
    set { firstField = value; }
}

private int _SecondField; // 下划线前缀
public int SecondField
{
    get { return _SecondField; }
    set { _SecondField = value; }
}
```

## 执行其他计算

属性访问器不仅限于在关联字段中来回传递值——`get` 和 `set` 访问器可以执行任何计算（也可以不执行任何计算）。唯一*必要*的要求是 `get` 访问器必须返回一个属性类型的值。

例如，下面的示例展示了一个有效的（但可能没什么用的）属性，当它的 `get` 访问器被调用时，它只返回值 `5`。当 `set` 访问器被调用时，它什么也不做，隐式参数 `value` 的值被忽略。

```csharp
public int Useless
{
    set{ /* 我什么也不设置。 */ }
    get{ /* 我只是返回值 5。 */
        return 5;
    }
}
```

以下代码展示了一个更实用、更现实的属性，其中 `set` 访问器在设置关联字段之前会执行筛选。`set` 访问器将字段 `TheRealValue` 设置为输入值——除非输入值大于 100。如果大于 100，则将 `TheRealValue` 设置为 100。

```csharp
int TheRealValue = 10; // 字段
int MyValue // 属性
{
    set { // 设置字段的值
        TheRealValue = value > 100 // 但确保它不超过 100
            ? 100
            : value;
    }
    get { // 获取字段的值
        return TheRealValue;
    }
}
```

**注意** 在上述代码示例中，等号与语句结尾之间的语法可能看起来有些奇怪。该表达式使用了**条件运算符**，第 8 章会更详细地介绍它。

条件运算符是一个三元运算符，它会计算问号（`?`）之前的表达式。如果该表达式的计算结果为 true，则返回问号之后的第一个表达式；否则返回冒号（`:`）之后的表达式。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 关于类的更多内容

### 只读与只写属性

你可以通过省略声明来省略属性中的某一个访问器。

- 仅包含 `get` 访问器的属性称为*只读*属性。只读属性是一种安全的方式，可以在不允许过多访问的前提下，从类或类实例中传递数据。
- 仅包含 `set` 访问器的属性称为*只写*属性。只写属性是一种安全的方式，可以在不允许过多访问的前提下，从类外部向类内部传递数据。
- 两个访问器中至少必须定义一个，否则编译器将产生错误信息。

图 6-10 说明了只读属性和只写属性。

**图 6-10.** *属性可以省略其中一个访问器。*

### 计算得到的只读属性示例

到目前为止的大多数示例中，属性都与一个字段关联，并且 `get` 和 `set` 访问器都引用该字段。然而，属性不一定非要与字段关联。在以下示例中，`get` 访问器*计算*返回值。

在下面的示例代码中，类 `RightTriangle` 顾名思义表示直角三角形。

- 它有两个公共字段，表示三角形两条直角边的长度。这些字段可写可读。
- 第三条边由属性 `Hypotenuse` 表示，这是一个只读属性，其返回值基于其他两条边的长度。它不存储在字段中，而是按需根据 `A` 和 `B` 的当前值计算出正确的值。

图 6-11 说明了只读属性 `Hypotenuse`。

```csharp
class RightTriangle
{
    public double A = 3;
    public double B = 4;
    public double Hypotenuse // 只读属性
    {
        get{ return Math.Sqrt((A*A)+(B*B)); } // 计算返回值
    }
}

class Program
{
    static void Main()
    {
        RightTriangle c = new RightTriangle();
        Console.WriteLine("Hypotenuse: {0}", c.Hypotenuse);
    }
}
```

**图 6-11.** *只读属性 Hypotenuse*

### 属性与数据库的示例

另一个属性不与字段关联的例子是，属性与数据库中的某个值相关联。在这种情况下，`get` 访问器会进行适当的数据库调用以从数据库中获取该值。`set` 访问器则进行相应的数据库调用，将新值设置到数据库中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 静态属性

属性也可以声明为静态的。静态属性的访问器与所有静态成员一样：

- 不能访问类的实例成员——尽管实例成员可以访问它们
- 无论类是否有实例都存在
- 从类外部访问时，必须通过类名而不是实例名来引用

例如，下面的代码展示了一个类，其中包含一个名为 `MyValue` 的静态属性，该属性与一个名为 `myValue` 的静态字段相关联。在 `Main` 的前三行中，即使没有类的实例，也访问了该属性。`Main` 的最后一行调用了一个实例方法，该方法从类*内部*访问该属性。

```csharp
class Trivial
{
    static int myValue;

    public static int MyValue
    {
        set { myValue = value; }
        get { return myValue; }
    }

    public void PrintValue() // Accessed from inside the class
    {
        Console.WriteLine("Value from inside: {0}", MyValue);
    }
}

class Program
{
    static void Main()
    {
        // Accessed from outside the class
        Console.WriteLine("Init Value: {0}", Trivial.MyValue);
        Trivial.MyValue = 10; // Accessed from outside the class
        Console.WriteLine("New Value : {0}", Trivial.MyValue);
        Trivial tr = new Trivial();
        tr.PrintValue();
    }
}
```

```
Init Value: 0
New Value : 10
Value from inside: 10
```

#### 实例构造函数

实例构造函数是一种特殊的方法，每当创建类的新实例时都会执行。

- 构造函数用于初始化类实例的状态。
- 如果你希望能够在类外部创建类的实例，则需要将构造函数声明为 public。

图 6-12 展示了构造函数的语法。构造函数看起来与类声明中的其他方法类似，但有以下区别：

- 构造函数的名称与类的名称相同。
- 构造函数不能返回值。

例如，下面的类使用其构造函数来初始化字段。在这个例子中，它有一个名为 `TimeOfInstantiation` 的字段，该字段使用当前日期和时间进行初始化。

```csharp
class MyClass
{
    DateTime TimeOfInstantiation; // Field
    ...
    public MyClass() // Constructor
    {
        TimeOfInstantiation = DateTime.Now; // Initialize field
    }
    ...
}
```

**注意：** 完成了静态属性部分后，请仔细查看初始化 `TimeOfInstantiation` 的那一行。`DateTime` 类来自 `BCL`，而 `Now` 是 `DateTime` 类的*静态属性*。`Now` 属性会创建一个新的 `DateTime` 类实例，用系统时钟的当前日期和时间对其进行初始化，并返回对新 `DateTime` 实例的引用。

## 带参数的构造函数

与其他方法一样，构造函数：

- 可以有参数。参数的语法与其他方法完全相同。
- 可以重载。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 当使用 `new` 运算符创建类的实例时，你需要将类名以及构造函数的实际参数作为 `new` 运算符的操作数，以此告知要使用哪个构造函数。

例如，在下面的代码中，`Class1` 有三个构造函数：一个无参数，一个接受 `int` 参数，另一个接受 `string` 参数。`Main` 方法分别使用每个构造函数创建了一个实例。

```csharp
class Class1
{
    int MyNumber;
    string MyName;

    public Class1() { MyNumber = 28; MyName = "Nemo"; }       // Constructor 0
    public Class1(int Value) { MyNumber = Value; MyName = "Nemo"; }  // Constructor 1
    public Class1(String Name) { MyName = Name; }             // Constructor 2

    public void SoundOff()
    {
        Console.WriteLine("MyName {0}, MyNumber {1}", MyName, MyNumber);
    }
}

class Program
{
    static void Main()
    {
        Class1 a = new Class1(),      // Call constructor 0.
               b = new Class1(7),     // Call constructor 1.
               c = new Class1("Bill");// Call constructor 2.
        a.SoundOff();
        b.SoundOff();
        c.SoundOff();
    }
}
```

这段代码将产生以下输出：

```
MyName Nemo, MyNumber 28
MyName Nemo, MyNumber 7
MyName Bill, MyNumber 0
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 默认构造函数

如果在类声明中没有显式提供实例构造函数，则编译器会提供一个隐式的默认构造函数，该构造函数具有：
- 无参数
- 空主体

如果程序员定义了任何构造函数，则编译器不会再为类定义任何默认构造函数。

例如，`Class2` 声明了两个构造函数。

- 因为至少有一个显式定义的构造函数，所以编译器不会创建任何额外的构造函数。
- 在 `Main` 方法中，尝试使用无参数构造函数创建一个新实例。由于 *没有* 零参数构造函数，编译器将产生错误消息。

```csharp
class Class2
{
    public Class2(int Value) { ... }   // Constructor 0
    public Class2(String Value) { ... }// Constructor 1
}

class Program
{
    static void Main()
    {
        Class2 a = new Class2(); // Error! No constructor with 0 parameters
        ...
    }
}
```

#### 静态构造函数

构造函数也可以声明为 `static`。实例构造函数初始化类的每个新实例，而静态构造函数则初始化类级别的项。通常，静态构造函数用于初始化类的静态字段。

- 类级别的项需要初始化  
  – 在引用任何静态成员之前  
  – 在创建类的任何实例之前
- 与实例构造函数类似  
  – 静态构造函数的名称必须与类名相同。  
  – 构造函数不能返回值。
- 与实例构造函数不同  
  – 静态构造函数在声明中使用 `static` 关键字。  
  – 一个类只能有一个静态构造函数，且不能有参数。  
  – 静态构造函数不能具有可访问性修饰符。

下面是一个静态构造函数的示例。注意，其形式与实例构造函数相同，只是多了 `static` 关键字。

```csharp
class Class1
{
    static Class1()
    {
        ... // Do all the static initializations.
    }
    ...
}
```

关于静态构造函数，你还需要了解以下重要事项：

- 一个类可以同时具有静态构造函数和实例构造函数。
- 与静态方法类似，静态构造函数不能访问其类的非静态成员，因此不能使用 `this` 访问器。
- 静态构造函数不能由程序调用。它们由系统自动调用  
  – 在创建类的任何实例之前  
  – 在引用类的任何静态成员之前

## 静态构造函数示例


## 构造函数的可访问性

访问修饰符可以像应用于其他成员一样应用于构造函数。请注意，在示例中，构造函数被声明为`public`，以便你可以从类外部创建实例。

你也可以创建`private`构造函数，它们不能从类外部调用，但可以在类内部使用，正如你将在下一章（关于继承）中看到的那样。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 123 页 星期一，2006 年 11 月 20 日 下午 3:53

第 6 章 ■ 关于类的更多内容

**123**

## 终结器

终结器执行在类实例被销毁前清理或释放非托管资源所需的操作。关于终结器，需要了解的重要事项如下：

- 每个类只能有一个终结器。
- 终结器不能有参数。
- 终结器不能有可访问性修饰符。
- 终结器与类同名，但前面带有波浪号字符（发音为 *“蒂尔达”*）。
- 终结器仅作用于类的实例。因此，没有静态终结器。
- 终结器不能由你的代码显式调用。它会在垃圾回收过程中被调用，此时你的类已不再可访问。

例如，以下代码演示了名为 `Class1` 的类的终结器语法：

```csharp
Class1
{
    ~Class1() // The finalizer
    {
        *CleanupCode*
    }
    ...
}
```

使用终结器的一些重要指导原则如下：

- 如果不需要，不要实现终结器。它们可能会带来性能开销。
- 终结器应仅释放对象自身拥有的外部资源。它不应访问其他对象。
- 由于终结器不能显式调用，因此不要用 `public` 访问性声明它，以降低其可见性。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 124 页 星期一，2006 年 11 月 20 日 下午 3:53

第 6 章 ■ 关于类的更多内容

**124**

## 调用终结器

与 C++ 析构函数不同，C# 终结器不会在实例超出范围时立即被调用。事实上，无法知道终结器何时会被调用。此外，如前所述，你无法显式调用终结器。如果你的代码需要一个终结器，你只需为系统提供它，系统将在对象销毁前的某个时刻调用它。

如果你的代码包含需要及时释放的非托管资源，你不应将其留给终结器处理，因为无法保证终结器会很快运行。相反，你应该采用惯例，将这些资源的清理代码封装在一个 `void`、无参数的方法中。按照惯例，你应该将其命名为 `Dispose`。

当你用完资源并希望释放它们时，请调用 `Dispose`。请注意，*你*需要主动调用 `Dispose`——它不是终结器，系统不会自动为你调用它。

关于你的 `Dispose` 方法的一些指导原则如下：

- 实现 `Dispose` 中的代码时，要确保即使该方法被多次调用也没有问题。它不应引发异常，也不应在后续调用中执行任何额外工作。


## 第 6 章：深入类

• 不要假定 `Dispose` 一定会被调用。如果由于某种原因 `Dispose` 未被调用，请确保终结器会释放资源。

## 构造函数与终结器对比

表 6-3 总结了构造函数和终结器的调用时机。

**表 6-3：构造函数与终结器**

| | 调用时机与频次 |
| --- | --- |
| 实例构造函数 | 在类的每个新实例创建时调用一次。 |
| 实例终结器 | 在程序流程无法再访问该实例之后的某个时刻，为类的每个实例调用一次。 |
| 静态构造函数 | 仅调用一次——要么在类的任何静态成员首次被访问之前，要么在任何类的实例被创建之前，以先发生的为准。 |
| 静态终结器 | 不存在——终结器仅作用于实例。 |

## `readonly` 修饰符

字段可以用 `readonly` 修饰符声明。其效果类似于将字段声明为 `const`，即值一旦设置便不能更改。

• `const` 字段只能在字段声明语句中初始化，而 `readonly` 字段可以在以下任一位置设置其值：
  – 字段声明语句中——类似于 `const`。
  – 类的任何构造函数中。如果是静态字段，则必须在静态构造函数中完成。

• `const` 字段的值必须在编译时确定，而 `readonly` 字段的值可以在运行时确定。这种额外的灵活性允许你在不同的构造函数中设置不同的值！

• 与始终表现为静态的 `const` 不同，`readonly` 字段具有以下特点：
  – 它可以是实例字段或静态字段。
  – 它在内存中有存储位置。

例如，以下代码声明了一个名为 `Shape` 的类，包含两个 `readonly` 字段。

• 字段 `PI` 在其声明中初始化。
• 字段 `NumberOfSides` 根据调用的是哪个构造函数，被设置为 3 或 4。

```csharp
class Shape
{
    readonly double PI = 3.1416;
    readonly int NumberOfSides;

    public Shape(double side1, double side2)   // 构造函数
    {
        // 形状为矩形
        NumberOfSides = 4;
        ...
    }

    public Shape(double side1, double side2, double side3)   // 构造函数
    {
        // 形状为三角形
        NumberOfSides = 3;
        ...
    }
}
```

## `this` 关键字

在类中使用的 `this` 关键字是对当前实例的引用。它只能用于以下类成员的*块*中：

• 实例构造函数
• 实例方法
• 属性和索引器的实例访问器

显然，由于静态成员不属于实例，你不能在任何静态函数成员的代码中使用 `this` 关键字。相反，它用于以下目的：

• 区分类成员与局部变量或参数
• 在调用方法时作为实际参数

例如，以下代码声明了一个名为 `MyClass` 的类，包含一个 `int` 字段和一个接受单个 `int` 参数的方法。该方法比较参数和字段的值，并返回较大的值。唯一的复杂之处在于字段和形参的名称相同：`Var1`。在方法内部，通过使用 `this` 访问关键字来引用字段，从而区分这两个同名标识符。

```csharp
class MyClass
{
    int Var1 = 10;

    public int ReturnMaxSum(int Var1)
    {
        return Var1 > this.Var1
            ? Var1        // 参数
            : this.Var1;  // 字段
    }
}

class Program
{
    static void Main()
    {
        MyClass mc = new MyClass();
        Console.WriteLine("最大值: {0}", mc.ReturnMaxSum(30));
        Console.WriteLine("最大值: {0}", mc.ReturnMaxSum(5));
    }
}
```

## 索引器

如果你定义一个包含三个 `string` 类型字段的 `Employee` 类（如图 6-13 所示），你可以使用字段名来访问它们，就像 `Main` 中的代码那样。

**图 6-13.** *没有索引器的简单类*

然而，有时能够像使用索引一样访问它们（如同实例是一个字段数组）会非常方便。这正是*索引器*所允许的。

如果你为 `Employee` 类编写一个索引器，那么 `Main` 方法可能如图 6-14 中的代码所示。注意，索引器使用的是*索引表示法*（由方括号中的索引组成），而不是点语法表示法。

**图 6-14.** *使用带索引的字段*

### 什么是索引器？

索引器是一组 `get` 和 `set` 访问器，类似于属性的访问器。图 6-15 展示了一个类的索引器表示，该索引器可以获取和设置 `string` 类型的值。

**图 6-15.** *索引器的表示*

### 索引器与属性

索引器和属性在许多方面相似。

• 与属性类似，索引器不分配内存用于存储。
• 索引器和属性都主要用于提供对与之关联的*其他*数据成员的访问，并为这些数据成员提供 `set` 和 `get` 访问。

  – 属性通常与*单个*数据成员相关联。
  – 索引器通常与*多个*数据成员相关联。

> **注意：** 你可以将*索引器*视为一个*属性*，它为类的*多个数据成员*提供 `get` 和 `set` 访问。通过提供一个索引（索引本身可以是任何类型，而不仅仅是数值）来选择多个可能的数据成员中的哪一个。

使用索引器时还需注意以下几点：

• 索引器可以包含两个访问器之一，也可以同时包含两者。
• 索引器始终是实例成员。因此，索引器不能声明为 `static`。
• 与属性类似，实现 `get` 和 `set` 访问器的代码不必与任何字段或属性关联。只要 `get` 访问器返回指定类型的某个值，代码可以执行任何操作，也可以什么都不做。

### 声明索引器

声明索引器的语法如下所示。注意关于索引器的以下几点：

• 索引器*没有名称*。使用关键字 `this` 代替名称。
• 参数列表位于*方括号*之间。
• 参数列表中必须至少有一个参数声明。

```csharp
ReturnType this [ Type param1, ... ]
{
    get
    {
        ...
    }
    set
    {
        ...
    }
}
```

声明索引器类似于声明属性。图 6-16 显示了语法上的异同。

**图 6-16.** *索引器声明与属性声明的比较*

### `set` 访问器

当索引器作为赋值的目标时，会调用 `set` 访问器，并接收两项数据，如下所示：

• 一个名为 `value` 的隐式参数，其中 `value` 保存要存储的数据
• 一个或多个索引参数，表示数据应该存储的位置

`emp[0] = "Doe";`

你的 `set` 访问器中的代码必须检查索引参数，确定数据应存储的位置，然后存储它。

`set` 访问器的语法和含义如图 6-17 所示。图左侧展示了访问器声明的实际语法，右侧展示了若使用普通方法语法编写时该访问器的语义。右侧图示表明 `set` 访问器具有以下语义：

• 返回类型为 `void`。
• 使用与索引器声明中相同的参数列表。
• 包含一个隐式的 `value` 参数，名为 `value`，类型与索引器相同。

**图 6-17.** *`set` 访问器声明的语法与含义*

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 131 Monday, November 20, 2006 3:53 PM

# 第 6 章 ■ 深入类

**131**

### get 访问器

当使用索引器检索值时，会调用带有一个或多个索引参数的 `get` 访问器。索引参数表示要检索哪个值。

```
string s = emp[0];
```

↑ 索引参数

`get` 访问器体中的代码必须检查索引参数，确定它们代表哪个字段，并返回该字段的值。

`get` 访问器的语法和含义如图 6-18 所示。图左侧展示了访问器声明的实际语法，右侧展示了若使用普通方法语法编写时该访问器的语义。`get` 访问器的语义如下：

• 使用与索引器声明中相同的参数列表。
• 返回与索引器相同类型的值。

**图 6-18.** *`get` 访问器声明的语法与含义*

### 关于索引器的更多内容

与属性类似，`get` 和 `set` 访问器不能显式调用。相反，当索引器在表达式中用于获取值时，会自动调用 `get` 访问器；当通过赋值语句为索引器赋值时，会自动调用 `set` 访问器。

当“调用”索引器时，参数在方括号之间提供。

索引值  
↓ ↓  
```
emp1[0] = "Doe";   // 调用 set 访问器
string NewName = emp[0]; // 调用 get 访问器
```  
↑  
索引

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 132 Monday, November 20, 2006 3:53 PM

**132**

### 为 Employee 示例声明索引器

了解了索引器之后，我们为之前的示例——`Employee` 类声明一个索引器。

• 索引器必须读写 `string` 类型的值——因此将索引器的类型声明为 `string`。
• 我们任意地将三个字段索引为整数 0 到 2，所以方括号之间的形参类型为 `int`，并命名为 `index`。
• 将索引器声明为 `public`，以便轻松访问。
• 在 `set` 访问器的体中，确定索引对应的字段，将 `value` 赋值给它，然后返回。
• 在 `get` 访问器的体中，确定索引对应的字段，并返回该字段的值。

```
class Employee
{
    public string LastName;   // 称此字段为 0。
    public string FirstName;  // 称此字段为 1。
    public string CityOfBirth;// 称此字段为 2。

    public string this[int index]   // 索引器声明
    {
        set   // set 访问器声明
        {
            switch (index)
            {
                case 0: LastName = value;
                    break;
                case 1: FirstName = value;
                    break;
                case 2: CityOfBirth = value;
                    break;
            }
        }
        get   // get 访问器声明
        {
            switch (index)
            {
                case 0: return LastName;
                case 1: return FirstName;
                case 2: return CityOfBirth;
                default:
                    return "";
            }
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 133 Monday, November 20, 2006 3:53 PM

**133**

### 另一个索引器示例

以下是一个额外的示例——对 `Class1` 类的两个 `int` 字段进行索引。

```
class Class1
{
    int Temp0;   // 私有字段
    int Temp1;   // 私有字段

    public int this [ int index ]   // 索引器
    {
        get
        {
            return ( 0 == index )   // 返回 Temp0 或 Temp1 的值
                ? Temp0
                : Temp1;
        }
        set
        {
            if( 0 == index )
```

```csharp
Temp0 = value; // 注意隐式变量 "value"

else

Temp1 = value; // 注意隐式变量 "value"

}

}

}

class Example
{
    static void Main()
    {
        Class1 a = new Class1();
        Console.WriteLine("Values -- T0: {0}, T1: {1}", a[0], a[1]); a[0] = 15;
        a[1] = 20;
        Console.WriteLine("Values -- T0: {0}, T1: {1}", a[0], a[1]);
    }
}
```

```
Values -- T0: 0, T1: 0
Values -- T0: 15, T1: 20
```

# 第 6 章 ■ 关于类的更多内容

## 索引器重载

一个类可以有多个索引器，只要参数列表不同即可。仅索引器的 `type` 不同是不够的。这称为*索引器重载*，因为所有索引器都具有相同的“名称”——`this` 访问引用。

例如，下面的类有三个索引器：两个 `string` 类型，一个 `int` 类型。在两个 `string` 类型的索引器中，一个带有单个 `int` 参数，另一个带有两个 `int` 参数。

```csharp
class MyClass
{   ↓ ↓
    public string this [ int index ]
    {
        get { ... }
        set { ... }
    }
                         ↓ ↓
    public string this [ int index1, int index2 ]
    {
        get { ... }
        set { ... }
    }
                         ↓ ↓
    public int this [ float index1 ]
    {
        get { ... }
        set { ... }
    }
    ...
}
```

**注意：** 请记住，重要的是类中每个重载索引器的参数列表必须不同。

## 访问器上的访问修饰符

在本章中，你已经了解了两种具有 `get` 和 `set` 访问器的函数成员：属性和索引器。默认情况下，成员的两个访问器都具有与该成员本身相同的访问级别。也就是说，如果属性的访问级别是 `public`，那么它的两个访问器也都具有该访问级别。索引器也是如此。

从 C# 2.0 开始，在一定条件下，成员的访问器可以具有不同的访问级别。例如，在下面的代码中，属性 `Name` 的访问级别是 `public`，但 `set` 访问器的访问级别是 `protected`。

```csharp
class MyClass
{
    private string _Name = "John Doe";
    public string Name
    {
        get { return _Name; }
        protected set { _Name = value; }
    }
}
```

访问器的访问修饰符有几个限制。其中最重要的如下：

- 仅当成员（属性或索引器）同时具有 `get` 访问器和 `set` 访问器时，访问器才能具有访问修饰符。
- 虽然两个访问器都必须存在，但只能有一个具有访问修饰符。
- 访问器的访问修饰符必须*比成员的访问级别更严格*。

图 6-19 展示了访问级别的层次结构。访问器的访问级别在图中必须严格低于成员的访问级别。

例如，如果属性的访问级别是 `public`，你可以将图中较低的四个访问级别中的任意一个赋予其中一个访问器。但如果属性的访问级别是 `protected`，则只能使用 `private` 作为其中一个访问器的访问修饰符。

## 分部类

一个类的声明可以划分为多个分部类声明。

- 每个分部类声明包含该类部分成员的声明。
- 一个类的分部类声明可以在同一个文件中，也可以在不同的文件中。

每个分部声明必须标记为 `partial class`，与单独的 `class` 关键字不同。除了添加了类型修饰符 `partial` 之外，分部类的声明看起来与普通类的声明相同。

```csharp
partial class MyPartClass   // 与后续的类名相同
{
    member1 declaration
    member2 declaration
    ...
}
```

```markdown
## 第 6 章：深入类

## 分部类型

```
类型修饰符
↓
partial class MyPartClass // 与前面的类名相同
{
    member3 声明
    member4 声明
    ...
}
```

**注意：** 类型修饰符 `partial` 并非关键字，因此在其他上下文中，它可以作为程序员定义的标识符使用。但若出现在关键字 `class`、`struct` 或 `interface` 之前，则表示使用分部类型。

例如，图 6-20 左侧的方框代表一个包含类声明的文件。图中右侧的方框则表示同一个类声明被拆分到了两个文件中。

**图 6-20.** *使用分部类型拆分类*

构成一个类的所有 `partial` 类声明必须一同编译。使用 `partial` 类声明的类，其含义与将所有类成员都声明在单个类声明体内的类完全相同。

除了类之外，还可以为结构和接口创建 `partial` 类型，我将在第 12 章和第 17 章中分别介绍这些类型。

## 第 7 章：类与继承

### 本章主题

- 类继承
- 访问继承的成员
- 隐藏基类成员
- 基类访问
- 使用基类引用
- 构造函数执行
- 程序集之间的继承
- 成员访问修饰符
- 抽象成员
- 抽象类
- 密封类
- 外部方法

### 类继承

继承允许你定义一个新类，该类包含并扩展现有已声明的类。

- 你可以使用一个已存在的类（称为*基类*）作为新类（称为*派生类*）的基础。派生类的成员包括以下部分：
  - 自身声明中的成员
  - 基类的成员
- 要声明派生类，需要在类名后添加一个`基类规范`。`基类规范`由一个冒号后跟作为基类的类名组成。派生类称为*直接继承*自列出的基类。
- 派生类称为*扩展*其基类，因为它包含基类的成员以及自身声明中提供的任何额外功能。
- 派生类*不能删除*它继承的任何成员。

例如，下面展示了一个名为 `OtherClass` 的类的声明，该类派生自名为 `SomeClass` 的类。

```
基类规范
↓
class OtherClass : SomeClass
{   ↑   ↑
    ... 冒号 基类
}
```

图 7-1 展示了每个类的一个实例。左侧的 `SomeClass` 类有一个字段和一个方法。右侧的 `OtherClass` 类派生自 `SomeClass`，并包含一个额外的字段和一个额外的方法。

**图 7-1.** *基类和派生类*

### 访问继承的成员

继承的成员可以像直接在派生类自身中声明一样被访问。例如，下面的代码声明了图 7-1 中所示的 `SomeClass` 和 `OtherClass` 类。代码表明，`OtherClass` 的所有四个成员都可以无缝访问，无论它们是在基类还是派生类中声明的。

- `Main` 创建了派生类 `OtherClass` 的一个对象。
- `Main` 中的接下来两行调用*基类*中的 `Method1`（使用基类中的 `Field1`），然后使用派生类中的 `Field2`。
- `Main` 中的随后两行调用*派生类*中的 `Method2`，再次使用 `Field1`。
```

```markdown
从基类继承，然后从派生类继承 `Field2`。

```
class SomeClass   // 基类
{
    public string Field1 = "base class field";
    public void Method1( string value )
    {
        Console.WriteLine("Base class -- Method1: {0}", value);
    }
}

class OtherClass: SomeClass   // 派生类
{
    public string Field2 = "derived class field";
    public void Method2( string value )
    {
        Console.WriteLine("Derived class -- Method2: {0}", value);
    }
}

class Program
{
    static void Main()
    {
        OtherClass oc = new OtherClass();
        oc.Method1( oc.Field1 );   // 使用基类字段的基类方法
        oc.Method1( oc.Field2 );   // 使用派生类字段的基类方法
        oc.Method2( oc.Field1 );   // 使用基类字段的派生类方法
        oc.Method2( oc.Field2 );   // 使用派生类字段的派生类方法
    }
}
```

该代码生成以下输出：

```
Base class -- Method1: base class field
Base class -- Method1: derived class field
Derived class -- Method2: base class field
Derived class -- Method2: derived class field
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 所有类都派生自 object 类

*所有*类，除了特殊的 `object` 类，都是派生类，即使它们没有类基规范。`object` 类是唯一非派生的类，因为它是继承层次结构的基类。

没有类基规范的类隐式地直接派生自 `object` 类。

省略类基规范只是指定 `object` 为基类的简写形式。这两种形式完全等价。

图 7-2 展示了同一个类的两种声明形式。

**图 7-2.** *直接继承自 object*

关于类派生的其他重要事实如下：

- 一个类的类基规范中只能列出一个类。这称为*单继承*。
- 虽然一个类只能直接继承自一个基类，但派生*层级*没有限制。也就是说，作为基类的类可能派生自另一个类，而后者又派生自另一个类，依此类推，直到最终到达 `object`。

*基类*和*派生类*是相对术语。所有类都是派生类，要么派生自 `object`，要么派生自其他类——因此通常当我们称一个类为派生类时，意思是它直接派生自某个非 `object` 的类。图 7-3 展示了一个简单的类层次结构。在此之后，图中将不再显示 `object`，因为所有类最终都派生自它。

**图 7-3.** *类层次结构*

### 隐藏基类的成员

虽然派生类不能删除它继承的任何成员，但可以隐藏它们。

- 你可以通过声明一个具有相同签名的新函数成员来*隐藏*或*遮蔽*继承的函数成员。记住，*签名*由名称和参数列表组成，但不包括返回类型。
- 要隐藏继承的数据成员，需声明一个具有相同类型和相同*名称*的新成员。
- 为了让编译器知道你是故意隐藏继承的成员，请使用 `new` 修饰符。如果没有它，程序仍会成功编译，但编译器会警告你正在隐藏一个继承的成员。

以下代码声明了一个基类和一个派生类，每个类都有一个名为 `Field1` 的字符串成员。关键字 `new` 用于明确告知编译器要遮蔽基类成员。图 7-4 展示了每个类的一个实例。

```
class SomeClass          // 基类
{
    string Field1;
    ...
}

class OtherClass : SomeClass   // 派生类
{
    new string Field1;   // 遮蔽同名的基类成员。
    ↑
    关键字
```

**图 7-4.** *隐藏基类的成员*

[www.it-ebooks.info](http://www.it-ebooks.info/)
```


# 第 7 章 类与继承

在以下代码中，`OtherClass` 派生自 `SomeClass`，但隐藏了其所有继承成员。注意 `new` 修饰符的使用。代码如图 7-5 所示。

```csharp
class SomeClass // 基类
{
    public string Field1 = "SomeClass Field1";
    public void Method1(string value)
    { Console.WriteLine("SomeClass.Method1: {0}", value); }
}

class OtherClass : SomeClass // 派生类
{ 关键字
  ↓
  new public string Field1 = "OtherClass Field1"; // 隐藏基类成员。
  new public void Method1(string value) // 隐藏基类成员。
  ↑ { Console.WriteLine("OtherClass.Method1: {0}", value); }
} 关键字

class Program
{
    static void Main()
    {
        OtherClass oc = new OtherClass(); // 使用隐藏成员。
        oc.Method1(oc.Field1);            // 使用隐藏成员。
    }
}
```

**图 7-5.** *隐藏基类的字段和方法*

### 基类访问

有时，你的派生类可能需要访问被隐藏的继承成员。你可以通过*基类访问*表达式来访问被隐藏的基类成员。该表达式由关键字 `base` 后紧跟一个点号和成员名称组成，如下所示。

`Console.WriteLine("{0}", base.Field1);`

例如，在下面的代码中，派生类 `OtherClass` 隐藏了其基类中的 `Field1`，但通过基类访问表达式来访问它。

```csharp
class SomeClass
{   // 基类
    public string Field1 = "Field1 -- 在基类中";
}

class OtherClass : SomeClass
{   // 派生类
    new public string Field1 = "Field1 -- 在派生类中";
                            // 隐藏基类中的字段
    public void PrintField1()
    {
        Console.WriteLine("{0}", Field1);      // 访问派生类。
        Console.WriteLine("{0}", base.Field1); // 访问基类。
    }                       
}                           // 基类访问

class Program
{
    static void Main()
    {
        OtherClass oc = new OtherClass();
        oc.PrintField1();
    }
}
```

这段代码将产生以下输出：

```
Field1 -- 在派生类中
Field1 -- 在基类中
```

### 使用基类引用

派生类的实例包含一个基类实例，外加派生类的额外成员。指向派生类的引用指向整个类对象，包括基类部分。

你可以通过将对象引用强制转换为基类类型来获得对象基类部分的引用。在接下来的几节中，你将学习如何使用对象基类部分的引用来访问对象。

例如，在下面这行代码中，变量 `derived` 包含一个对 `MyDerivedClass` 类型对象的引用。图 7-6 展示了不同变量所看到的对象部分。

- 将 `derived` 中的引用强制转换为基类类型，即可获得对象基类部分的引用。
- 对基类部分的引用存储在赋值运算符左侧的变量 `mybc` 中。
- 基类部分的引用无法“看到”派生类对象的其余部分。

`MyBaseClass mybc = (MyBaseClass) derived;`

**图 7-6.** *通过派生类引用和基类引用看到的同一对象的不同视图*

例如，下面的代码展示了这两个类的声明和使用。图 7-7 展示了内存中的对象和引用。

`Main` 创建了一个 `MyDerivedClass` 类型的对象，并将其引用存储在变量 `derived` 中。



# 第 7 章 ■ 类与继承

### 虚方法和重写方法

`Main()` 还创建了一个 `MyBaseClass` 类型的变量，并用它存储对象基类部分的引用。当对每个引用调用 `Print()` 方法时，该调用会执行该引用所能看到的方法实现，从而产生不同的输出字符串。

```
class MyBaseClass {
    public void Print() {
        Console.WriteLine("This is the base class.");
    }
}

class MyDerivedClass : MyBaseClass {
    new public void Print() {
        Console.WriteLine("This is the derived class.");
    }
}

class Program {
    static void Main() {
        MyDerivedClass derived = new MyDerivedClass();
        MyBaseClass mybc = (MyBaseClass)derived;
        // ↑ Cast to base class
        derived.Print(); // Call Print from derived portion.
        mybc.Print(); // Call Print from base portion.
    }
}
```

这段代码产生以下输出：

```
This is the derived class.
This is the base class.
```

**图 7-7.** *指向派生类和基类的引用*

[www.it-ebooks.info](http://www.it-ebooks.info/)

在上一节中，你看到当使用基类的引用来访问派生类的对象时，你得到的是基类的成员。*虚方法*允许基类的引用“向上”访问派生类。

如果满足以下条件，你可以使用基类的引用来调用*派生类*中的方法：

- 派生类中的方法与基类中的方法具有相同的签名和返回类型。
- 基类中的方法标记为 `virtual`。
- 派生类中的方法标记为 `override`。

例如，下面的代码展示了基类和派生类中方法上的 `virtual` 和 `override` 修饰符。

```
class MyBaseClass   // Base class
{
    virtual public void Print()
    // ↑
    ...
}

class MyDerivedClass : MyBaseClass   // Derived class
{
    override public void Print()
    // ↑
}
```

**图 7-8.** *虚方法和重写方法*

[www.it-ebooks.info](http://www.it-ebooks.info/)

下面的代码与上一节中的代码相同，但这一次，方法被标记为 `virtual` 和 `override`。这产生的结果与前一示例截然不同。在这个版本中，通过基类调用方法会调用派生类中的方法。

```
class MyBaseClass {
    virtual public void Print()
    {
        Console.WriteLine("This is the base class.");
    }
}

class MyDerivedClass : MyBaseClass {
    override public void Print()
    {
        Console.WriteLine("This is the derived class.");
    }
}

class Program {
    static void Main()
    {
        MyDerivedClass derived = new MyDerivedClass();
        MyBaseClass mybc = (MyBaseClass)derived;
        // ↑ Cast to base class
        derived.Print();
        mybc.Print();
    }
}
```

这段代码产生以下输出：

```
This is the derived class.
This is the derived class.
```

关于 `virtual` 和 `override` 修饰符的其他重要信息如下：

- 重写方法和被重写方法必须具有相同的可访问性。换句话说，被重写的方法不能是 `private` 而重写方法是 `public`。
- 你不能重写一个 `static` 方法或非虚方法。


## 第 7 章：类与继承

### 重写标记为 `override` 的方法

重写方法可以发生在继承层次的任何级别之间。

- 当你使用指向对象基类部分的引用来调用重写方法时，该方法调用会沿着派生层次向上传递，直到执行到继承链上标记为 `override` 的*最派生*版本的方法。
- 如果在更高派生层次上还有该方法的其他声明，且未标记为 `override`——它们不会被调用。

例如，以下代码展示了三个类构成的继承层次：`MyBaseClass`、`MyDerivedClass` 和 `SecondDerived`。这三个类都包含一个名为 `Print` 且签名相同的方法。在 `MyBaseClass` 中，`Print` 被标记为 `virtual`。在 `MyDerivedClass` 中，它被标记为 `override`。在类 `SecondDerived` 中，你可以使用 `override` 或 `new` 声明 `Print` 方法。我们来看看每种情况下的结果。

```csharp
class MyBaseClass                 // 基类
{
    virtual public void Print()
    { Console.WriteLine("This is the base class."); }
}

class MyDerivedClass : MyBaseClass   // 派生类
{
    override public void Print()
    { Console.WriteLine("This is the derived class."); }
}

class SecondDerived : MyDerivedClass   // 最派生类
{
    ...   // 在后续页面给出
}
```

#### 情况 1 — 使用 `override` 声明 `Print`

如果在 `SecondDerived` 中将 `Print` 方法声明为 `override`，那么它将重写*两个派生程度较低的版本*，如图 7-9 所示。如果使用指向基类的引用来调用 `Print`，调用会一直向上传递到类 `SecondDerived` 中的实现。

以下代码实现了这种情况。注意 `Main` 方法中最后两行的代码。

- 第一行语句通过指向最派生类 `SecondDerived` 的引用来调用 `Print` 方法。这不是通过基类部分的引用调用，因此它会调用 `SecondDerived` 中实现的方法。
- 第二行语句则通过指向基类 `MyBaseClass` 的引用来调用 `Print` 方法。

```csharp
class SecondDerived : MyDerivedClass
{
    override public void Print()
    {
        Console.WriteLine("This is the second derived class.");
    }
}

class Program
{
    static void Main()
    {
        SecondDerived derived = new SecondDerived();   // 使用 SecondDerived
        MyBaseClass mybc = (MyBaseClass)derived;       // 使用 MyBaseClass
        derived.Print();
        mybc.Print();
    }
}
```

结果是，无论通过派生类还是基类调用 `Print`，都会调用最派生类中的方法。当通过基类调用时，调用会沿着继承层次向上传递。这段代码产生以下输出：

```
This is the second derived class.
This is the second derived class.
```

**图 7-9.** *执行被传递到多重 `override` 链的顶端。*

#### 情况 2 — 使用 `new` 声明 `Print`

如果在 `SecondDerived` 中将 `Print` 方法声明为 `new`，结果如图 7-10 所示。`Main` 方法与上一种情况相同。

```csharp
class SecondDerived : MyDerivedClass
{
    new public void Print()
    {
        Console.WriteLine("This is the second derived class.");
    }
}

class Program
{
    static void Main()   // Main
    {
        SecondDerived derived = new SecondDerived();   // 使用 SecondDerived
        MyBaseClass mybc = (MyBaseClass)derived;       // 使用 MyBaseClass
        derived.Print();
        mybc.Print();
    }
}
```

# 第 7 章：类和继承

结果是，当通过 `SecondDerived` 的引用调用 `Print` 方法时，会执行 `SecondDerived` 中的方法，正如您所期望的那样。然而，当通过 `MyBaseClass` 的引用调用该方法时，方法调用仅向上传递一层，到达 `MyDerived` 类并在此执行。这两种情况之间的唯一区别在于 `SecondDerived` 中的方法是使用修饰符 `override` 还是 `new` 声明的。

这段代码产生以下输出：

```
This is the second derived class.
This is the derived class.
```

图 7-10. 隐藏被重写的方法

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 构造函数执行

在前一章中，您看到构造函数执行准备类以供使用的代码。这包括初始化类的静态成员和实例成员。在本章中，您看到派生类对象的一部分是基类的对象。

- 要创建对象的基类部分，需要在创建实例的过程中调用基类的构造函数。
- 继承层次链中的每个类在执行自己的构造函数体之前，都会先执行其基类的构造函数。

例如，下面的代码展示了类 `MyDerivedClass` 及其构造函数的声明。当调用构造函数时，它先调用无参构造函数 `MyBaseClass()`，然后才执行自己的构造函数体。

```csharp
class MyDerivedClass : MyBaseClass
{
    MyDerivedClass() // 构造函数使用基构造函数 MyBaseClass()。
    {
        ...
    }
}
```

构造顺序如图 7-11 所示。当创建实例时，首先要做的事情之一是初始化对象的所有实例成员。之后，调用基类构造函数。只有到这时，才会执行类自身的构造函数体。

图 7-11. 对象构造顺序

[www.it-ebooks.info](http://www.it-ebooks.info/)

例如，在下面的代码中，`MyField1` 和 `MyField2` 的值将在调用基类构造函数之前分别设置为 5 和 0。

```csharp
class MyDerivedClass : MyBaseClass
{
    int MyField1 = 5; // 1. 成员初始化。
    int MyField2;     // 成员初始化。

    public MyDerivedClass() // 3. 执行构造函数体。
    {
        ...
    }
}

class MyBaseClass
{
    public MyBaseClass() // 2. 调用基类构造函数。
    {
        ...
    }
}
```

> **警告** *强烈建议不要*在构造函数中调用虚方法。基类中的虚方法会在基类构造函数执行期间调用派生类中的重写方法。但此时派生类的构造函数体尚未执行。因此，这会在派生类完全初始化之前向上调用到派生类中。

### 构造函数初始化器

默认情况下，构造对象时会调用基类的无参构造函数。但是构造函数可以被重载，因此基类可能有多个构造函数。如果您希望派生类使用特定的基类构造函数（而非无参构造函数），则必须在*构造函数初始化器*中指定它。

构造函数初始化器有两种形式：

- 第一种形式使用关键字 `base`，并指定要使用哪个基类构造函数。
- 第二种形式使用关键字 `this`，并指定应使用*本*类中的哪个其他构造函数。

基类构造函数初始化器放置在类构造函数声明中参数列表之后的冒号后面。构造函数初始化器由关键字 `base` 和要调用的基类构造函数的参数列表组成。

例如，下面的代码展示了类 `MyDerivedClass` 的一个构造函数。

- 构造函数初始化器指定要使用的基类构造函数是具有两个参数的构造函数：第一个参数是 `string`，第二个参数是 `int`。
- 基类参数列表中的参数必须在类型和顺序上与目标构造函数的参数列表匹配。

```csharp
public MyDerivedClass(int x, string s) : base(s, x)
{
    ...
}
```

当您声明一个没有构造函数初始化器的构造函数时，它实际上是带有 `base()` 构造函数初始化器形式的简写，如图 7-12 所示。这两种形式在语义上是等价的。

图 7-12. 构造函数的等价形式

另一种构造函数初始化器指示构造函数使用同一个类中的不同构造函数。例如，下面展示了类 `MyClass` 的一个构造函数，它使用了同一个类中带有两个参数的构造函数，并为第二个参数提供了一个默认参数。

```csharp
public MyClass(int x) : this(x, "Using Default String")
{
    ...
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 类访问修饰符

一个类可以被系统中的其他类看到和访问。本节介绍类的可访问性。虽然我将使用类进行解释和示例（因为您目前在文本中对此已经熟悉），但可访问性规则同样适用于我稍后将介绍的其他类型。

术语*可见*有时用于表示*可访问*。它们可以互换使用。类可访问性有两个级别——公共（public）和内部（internal）。

- 标记为 `public` 的类可以被系统中任何程序集中的代码访问。要使类对其他程序集可见，请使用 `public` 访问修饰符，如下所示。

```csharp
public class MyBaseClass
{
    ...
}
```

- 标记为 `internal` 的类只能被其自身程序集中的类看到。
  - 这是默认的可访问性级别，因此除非您在类声明中显式指定 `public` 修饰符，否则程序集外部的代码无法访问该类。
  - 您可以使用 `internal` 访问修饰符显式将类声明为 `internal`。

```csharp
internal class MyBaseClass
{
    ...
}
```

图 7-13 说明了 `internal` 和 `public` 类从程序集外部的可访问性。类 `MyClass` 对左侧程序集中的类不可见，因为它被标记为 `internal`。然而，类 `OtherClass` 对左侧的类可见，因为它被标记为 `public`。

图 7-13. 其他程序集中的类可以访问 public 类，但不能访问 internal 类。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 程序集之间的继承

到目前为止，我一直在声明派生类的同一程序集中声明基类。但是 C# 也允许您从不同程序集中定义的基类派生一个类。为此，必须满足以下条件：

- 基类必须声明为 `public`，以便可以从其程序集外部访问。
- 您必须在 Visual Studio 项目中添加对包含基类的程序集的引用。

为了更方便地引用其他程序集中的类和类型，而不使用它们的完全限定名称，请在源文件顶部放置一个 `using` 指令，其中包含要访问的类或类型所在的命名空间。

> **注意** 添加对另一个程序集的引用和添加 `using` 指令是两件不同的事情。

[www.it-ebooks.info](http://www.it-ebooks.info/)


# 类与继承

添加对另一个程序集的引用可以告诉编译器所需类型定义的位置。添加 `using` 指令后，无需使用完全限定名即可引用其他类。

第 10 章将详细介绍此内容。

例如，以下两个来自不同程序集的代码片段展示了从一个程序集继承类的简便性。第一个代码清单创建了一个包含名为 `MyBaseClass` 的类声明的程序集，该类具有以下特征：

* 它声明在源文件 `BaseClass.cs` 中，位于命名为 `BaseClassNS` 的命名空间内。
* 它被声明为 `public`，以便可以从其他程序集访问。
* 它包含一个成员，即名为 `PrintMe()` 的方法，该方法会输出一条简单的消息来标识该类。

```
// 源文件名 BaseClass.cs

using System;

包含基类声明的命名空间

↓

namespace BaseClassNS
{
    将类声明为 public，以便在程序集外部可见。

    ↓

    public class MyBaseClass {
        public void PrintMe() {
            Console.WriteLine("I am MyBaseClass");
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第二个程序集包含名为 `DerivedClass` 的类声明，它继承自第一个程序集中声明的 `MyBaseClass`。源文件名为 `Program.cs`。图 7-14 展示了这两个程序集。

* `DerivedClass` 有一个空的主体，但继承了 `MyBaseClass` 中的 `PrintMe()` 方法。
* `Main` 创建了一个 `DerivedClass` 类型的对象，并调用其继承而来的 `PrintMe()` 方法。

```
// 源文件名 Program.cs

using System;
using BaseClassNS;

↑
包含基类声明的命名空间

namespace UsesBaseClass
{
    其他程序集中的基类

    ↓

    class DerivedClass: MyBaseClass {
        // 空主体
    }

    class Program {
        static void Main() {
            DerivedClass mdc = new DerivedClass();
            mdc.PrintMe();
        }
    }
}
```

该代码将产生以下输出：

```
I am MyBaseClass
```

**图 7-14.** *跨程序集继承*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 成员访问修饰符

本章前面已介绍了类的可访问性。对于类的可访问性，只有两个修饰符——`internal` 和 `public`。本节将介绍*成员可访问性*。类的可访问性描述类的可见性；成员可访问性描述类成员的可见性。

类中声明的每个成员对系统的不同部分是否可见，取决于该类声明中分配给它的访问修饰符。你已经了解到，`private` 成员仅对同一类的其他成员可见，而 `public` 成员对程序集外部的类也可见。在本节中，你将重新审视 `public` 和 `private` 访问级别，以及其他三个可访问性级别。

在具体介绍成员可访问性之前，首先需要了解一些通用事项：

* 类的声明中显式声明的所有成员彼此之间都是可见的，无论它们自身的可访问性说明如何。
* 继承而来的成员不是显式声明在类的声明中的，因此，正如你将看到的，继承而来的成员对于派生类的成员可能可见，也可能不可见。
* 有五种成员访问级别：
  * `public`
  * `private`
  * `protected`
  * `internal`
  * `protected internal`
* 必须为每个成员分别指定访问级别。如果未为成员指定访问级别，其隐式访问级别为 `private`。
* 成员的可访问性不能高于其所属类的可访问性。也就是说，如果一个类的可访问级别将其限制在程序集内，那么该类的各个成员无论其自身的访问修饰符如何，都无法在程序集外部被看见。

[www.it-ebooks.info](http://www.it-ebooks.info/)


# 第 7 章 类和继承

## 访问成员的区域

类声明中的成员访问修饰符指定了其他类型哪些可以、哪些不可以访问该类的哪些成员。例如，下面的声明展示了使用五种访问级别声明的成员。

```csharp
public class MyClass
{
    public int MyMember1;
    private int MyMember2;
    protected int MyMember3;
    internal int MyMember4;
    protected internal int MyMember5;
    ...
```

这些访问级别基于所声明类的两个特征：

- 该类是否*派生自*所声明的类
- 该类是否与所声明的类*位于同一程序集*

如图 7-15 所示，这两个特征产生了四组关系。相对于所声明的类而言，另一个类可以是以下任意一种：

- 位于同一程序集且派生自该类（右下）
- 位于同一程序集但不派生自该类（左下）
- 位于不同程序集且派生自该类（右上）
- 位于不同程序集且不派生自该类（左上）

这些特征用于定义五种访问级别。

**图 7-15.** *可访问性区域*

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### 公共成员可访问性

`public` 访问级别限制性最低。程序集内部和外部的所有类都可以自由访问该成员。图 7-16 展示了 `MyClass` 的 `public` 类成员的可访问性。

要声明一个 `public` 成员，请使用 `public` 访问修饰符，如下所示。

关键字

↓

`public int MyMember1;`

**图 7-16.** *公共成员可访问性*

#### 私有成员可访问性

`private` 访问级别限制性最强。

- `private` 类成员只能被其自身类的成员访问。它不能被其他类访问，包括派生自它的类。
- 然而，`private` 成员可以被嵌套在它的类中的成员访问。

*嵌套类* 将在第 23 章中介绍。

图 7-17 展示了 `private` 成员的可访问性。

**图 7-17.** *私有成员可访问性*

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### 受保护成员可访问性

`protected` 访问级别与 `private` 访问级别类似，不同之处在于它允许派生自该类的类访问成员。图 7-18 展示了 `protected` 可访问性。请注意，即使是程序集外部派生自该类的类也可以访问该成员。

**图 7-18.** *受保护成员可访问性*

#### 内部成员可访问性

标记为 `internal` 的成员对程序集中的所有类可见，但对程序集外部的类不可见，如图 7-19 所示。

**图 7-19.** *内部成员可访问性*

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### 受保护的内部成员可访问性

标记为 `protected internal` 的成员对所有继承该类的类可见，同时也对程序集中的所有类可见，如图 7-20 所示。请注意，允许访问的类的集合是 `protected` 修饰符允许的类集合与 `internal` 修饰符允许的类集合的并集。

**图 7-20.** *受保护的内部成员可见性*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 成员访问修饰符总结

以下两个表格总结了五种成员访问级别的特征。

表 7-1 列出了修饰符，并给出了修饰符效果的直观总结。

**表 7-1.** *成员访问修饰符*

**修饰符**


# 含义

- `private` – 仅可在类内部访问
- `internal` – 可在同一程序集内的所有类中访问
- `protected` – 可从此类派生的所有类中访问
- `protected internal` – 可在从此类派生的类或同一程序集内声明的类中访问
- `public` – 可被任何类访问

表 7-2 左侧列出了访问修饰符，顶部列出了类的类别。*派生类*指从声明成员的类派生的类。*非派生类*指不是从声明成员的类派生的类。单元格中的勾表示该类别可以访问具有对应修饰符的成员。

**表 7-2.** *成员可访问性摘要*

| 修饰符               | 同一程序集非派生类 | 同一程序集派生类 | 不同程序集非派生类 | 不同程序集派生类 |
|----------------------|-------------------|-----------------|-------------------|-----------------|
| `private`            |                   |                 |                   |                 |
| `internal`           | ✓                 | ✓               |                   |                 |
| `protected`          |                   | ✓               |                   | ✓               |
| `protected internal` | ✓                 | ✓               |                   | ✓               |
| `public`             | ✓                 | ✓               | ✓                 | ✓               |

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 抽象成员

*抽象成员* 是设计为被重写的函数成员。抽象成员具有以下特征：

- 使用 `abstract` 修饰符标记。
- 没有实现代码块。抽象成员的代码块被分号替换。

例如，以下类声明中的代码声明了两个抽象成员——一个名为 `PrintStuff` 的抽象方法和一个名为 `MyProperty` 的抽象属性。注意实现块的位置是分号。

```csharp
abstract public void PrintStuff(string s);
abstract public int MyProperty
{
    get;
    set;
}
```

关于抽象成员的其他重要事实如下：

- 抽象方法虽然必须由派生类中的对应方法重写，但不能在 `abstract` 修饰符之外再使用 `virtual` 修饰符。
- 与虚方法一样，派生类中实现抽象方法时必须指定 `override` 修饰符。
- 抽象成员只能在*抽象类*中声明，下一节将讨论抽象类。

表 7-3 比较了虚成员和抽象成员。

**表 7-3.** *虚成员与抽象成员对比*

|                     | 虚成员                               | 抽象成员                               |
|---------------------|--------------------------------------|----------------------------------------|
| 关键字               | `virtual`                            | `abstract`                             |
| 实现体               | 有实现体                             | 无实现体——使用分号替代                 |
| 在派生类中重写       | 可以重写——使用 `override`            | 必须重写——使用 `override`              |
| 成员类型             | 方法、属性、事件、索引器             | 方法、属性、事件、索引器               |

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 抽象类

*抽象类* 只能用作另一个类的基类。抽象类设计用于被继承。

- 不能定义抽象类的变量或创建其实例。
- 使用 `abstract` 修饰符声明抽象类。

```csharp
abstract class MyClass
{
    ...
}
```

- 抽象类可以包含抽象成员，但不是必须的。抽象类的成员可以是抽象成员和带有实现的普通成员的任意组合。
- 抽象类本身也可以从另一个抽象类派生。例如，以下代码展示了一个派生自另一个抽象类的抽象类。

```csharp
abstract class AbClass   // 抽象类
{
    ...
}

abstract class MyAbClass : AbClass   // 派生自抽象类的抽象类
{
    ...
}
```

- 从抽象类派生的任何类都必须使用 `override` 关键字实现该类的所有抽象成员，除非派生类本身也是抽象类。

[www.it-ebooks.info](http://www.it-ebooks.info/)


# 第 7 章 ■ 类与继承

## 抽象类与抽象方法示例

以下代码展示了一个名为 `AbClass` 的抽象类，其中包含两个方法。  
第一个方法是普通方法，包含输出类名的实现。第二个方法是抽象方法，必须在派生类中实现。`DerivedClass` 类继承自 `AbClass`，并实现和重写了该抽象方法。`Main` 方法创建了 `DerivedClass` 的对象，并调用其两个方法。

```
abstract class AbClass          // 抽象类
{
    public void IdentifyBase()  // 普通方法
    { Console.WriteLine("I am AbClass"); }

    abstract public void IdentifyDerived();   // 抽象方法
}

class DerivedClass : AbClass    // 派生类
{
    override public void IdentifyDerived()   // 抽象方法的实现
    { Console.WriteLine("I am DerivedClass"); }
}

class Example
{
    static void Main()
    {
        // AbClass a = new AbClass();   // 错误。无法实例化抽象类
        // a.IdentifyDerived();

        DerivedClass b = new DerivedClass();   // 实例化派生类
        b.IdentifyBase();   // 调用继承的方法
        b.IdentifyDerived();   // 调用“抽象”方法
    }
}
```

该代码产生以下输出：

```
I am AbClass
I am DerivedClass
```

### 密封类

在前一节中，你了解到抽象类必须用作基类——它不能作为独立类被实例化。而*密封类*则正好相反。

- 密封类只能作为独立类使用——它不能用作基类。
- 密封类使用 `sealed` 修饰符标记。

例如，下面的类是一个密封类。任何将其用作其他类基类的尝试都将导致编译错误。

```
sealed class MyClass
{
    ...
}
```

### 外部方法

*外部方法*是指在声明中没有实现的方法。通常其实现使用 C# 以外的语言编写。

- 外部方法使用 `extern` 修饰符标记，并且在类声明中没有实现，实现被分号替代。
- 声明与实现的连接方式取决于具体实现，但通常使用 `DLLImport` 特性。特性将在第 21 章详细讲解。

例如，下面的代码使用了一个外部方法 `GetCurrentDirectory`，其实现是 Win32 系统调用，用于获取包含当前目录的字符串。

```
using System;
using System.Text;
using System.Runtime.InteropServices;

namespace ExternalMethod
{
    class MyClass
    {
        [DllImport("kernel32", SetLastError=true)]
        public static extern int GetCurrentDirectory(int a, StringBuilder b);
    }

    class Program
    {
        static void Main()
        {
            const int MaxDirLength = 250;
            StringBuilder sb = new StringBuilder();
            sb.Length = MaxDirLength;
            MyClass.GetCurrentDirectory(MaxDirLength, sb);
            Console.WriteLine(sb);
        }
    }
}
```

该代码产生以下输出：

```
C:\BookPrograms\ExternalMethod\ExternalMethod\bin\Debug
```

# 第 8 章 ■ 表达式与运算符

### 表达式

### 字面量

### 求值顺序

### 简单算术运算符

### 取余运算符

## 关系比较运算符与相等比较运算符

### 自增和自减运算符

### 条件逻辑运算符

### 逻辑运算符

### 移位运算符

### 赋值运算符

### 条件运算符

### 一元算术运算符

### 用户定义的类型转换


# 第 8 章 —— 表达式与运算符

### 表达式

本章将定义表达式，并介绍 C# 提供的运算符。同时还将探讨如何定义 C# 运算符，使其能够作用于用户自定义的类。

**表达式**是由运算符和操作数构成的序列。可以用作操作数的结构包括：

- 字面量
- 常量
- 变量
- 方法调用
- 元素访问器（如数组访问器和索引器）
- 其他表达式

C# 运算符可接受一个、两个或三个操作数。一个运算符：

- 将操作数作为输入
- 执行某个操作
- 根据操作返回一个值

可以使用运算符将表达式组合起来，形成新的表达式，如下图所示：

**求值**是指按照正确的顺序将每个运算符应用于其操作数，从而产生一个值的过程。

- 该值被返回到表达式被求值的位置，在那里它又可能成为外层表达式的一个操作数。
- 除了返回值之外，某些表达式还会产生副作用，例如在内存中设置一个值。

### 字面量

**字面量**是直接写在源代码中的数字或字符串，表示某个特定类型的固定值。

例如，以下代码展示了六种类型的字面量。注意 `double` 字面量与 `float` 字面量之间的区别。

```csharp
static void Main() Literals
{ ↓
    Console.WriteLine("{0}", 1024);      // int 字面量
    Console.WriteLine("{0}", 3.1416);    // double 字面量
    Console.WriteLine("{0}", 3.1416F);   // float 字面量
    Console.WriteLine("{0}", true);      // bool 字面量
    Console.WriteLine("{0}", 'x');       // 字符字面量
    Console.WriteLine("{0}", "Hi there"); // 字符串字面量
}
```

该代码的输出如下：

```
1024
3.1416
3.1416
True
x
Hi there
```

由于字面量是直接写在源代码中的，因此它们的值必须在编译时就能确定。

几种预定义类型拥有各自形式的字面量：

- `bool` 类型有两个字面量：`true` 和 `false`。
- 对于引用类型变量，字面量 `null` 表示该变量未指向内存中的任何引用。

#### 整数字面量

**整数字面量**是所有字面量中最常用的一种。整数字面量写作一串十进制数字，并且：

- 没有小数点
- 可以带一个可选后缀，用于指定整数的类型

例如，以下代码行展示了整数 236 的四种字面量。根据后缀的不同，编译器会将它们解释为不同类型的整数。

```
236    // int
236L   // long
236U   // unsigned
236UL  // unsigned long
```

整数字面量也可以写成十六进制形式。其数字必须是十六进制数字（0 到 F），并且字符串必须以 `0x` 或 `0X`（数字 `0` 和字母 `x`）开头。

整数字面量的格式如图 8-1 所示。方括号中的名称表示可选部分。

**图 8-1.** *整数字面量的格式*

整数字面量的后缀列于表 8-1 中。对于给定的后缀，编译器会将数字串解释为能够在不丢失数据的前提下表示该值的最小对应整数类型。



#### 整数字面量

例如，考虑字面量 `236` 和 `5000000000`，它们都没有后缀。由于 `236` 可以用 32 位表示，编译器会将其解释为 `int`。而较大的数字无法放入 32 位，因此被解释为 `long`。

**表 8-1. 整数字面量后缀**

| 后缀 | 整数类型 | 备注 |
|------|----------|------|
| 无 | `int`、`uint`、`long`、`ulong` | |
| `U`、`u` | `uint`、`ulong` | |
| `L`、`l` | `long`、`ulong` | 不建议使用小写字母 `l`，因为它容易与数字 `1` 混淆。 |
| `ul`、`uL`、`Ul`、`UL` | `ulong` | 不建议使用小写字母 `l`，因为它容易与数字 `1` 混淆。 |

#### 实数字面量

实数的字面量由以下部分组成：

- 十进制数字
- 可选的小数点
- 可选的指数部分
- 可选的后缀

例如，以下代码展示了实数类型字面量的各种格式：

```
float f1 = 236F;
double d1 = 236.714;
double d2 = .35192;
double d3 = 6.338e-26;
```

实数字面量的有效格式如图 8-2 所示。名称放在方括号中的组件是可选的。实数后缀及其含义如表 8-2 所示。

**表 8-2. 实数字面量后缀**

| 后缀 | 实数类型 |
|------|----------|
| 无 | `double` |
| `F`、`f` | `float` |
| `D`、`d` | `double` |
| `M`、`m` | `decimal` |

**注意：** 不带后缀的实数字面量是 `double` 类型，而不是 `float`！

#### 字符字面量

*字符字面量*由两个单引号之间的字符表示组成。字符表示可以是以下任意一种：单个字符、简单转义序列、十六进制转义序列或 Unicode 转义序列。

- 字符字面量的类型是 `char`。
- *简单转义序列*是一个反斜杠后跟一个字符。
- 十六进制转义序列是一个反斜杠，后跟大写或小写 `x`，再后跟最多四个十六进制数字。
- Unicode 转义序列是一个反斜杠，后跟大写或小写 `u`，再后跟最多四个十六进制数字。

例如，以下代码展示了字符字面量的各种格式：

```
char c1 = 'd';          // 单个字符
char c2 = '\n';         // 简单转义序列
char c3 = '\x0061';     // 十六进制转义序列
char c4 = '\u005a';     // Unicode 转义序列
```

表 8-3 展示了一些重要的特殊字符及其编码。

**表 8-3. 重要特殊字符**

| 名称 | 转义序列 | 十六进制编码 |
|------|----------|--------------|
| 空字符 | `\0` | `0x0000` |
| 警报 | `\a` | `0x0007` |
| 退格 | `\b` | `0x0008` |
| 水平制表符 | `\t` | `0x0009` |
| 换行 | `\n` | `0x000A` |
| 垂直制表符 | `\b` | `0x000B` |
| 换页符 | `\f` | `0x000C` |
| 回车符 | `\r` | `0x000D` |
| 双引号 | `\"` | `0x0022` |
| 单引号 | `\'` | `0x0027` |
| 反斜杠 | `\\` | `0x005C` |

#### 字符串字面量

*字符串字面量*使用双引号而不是字符字面量中的单引号。有两种类型的字符串字面量：

- 常规字符串字面量
- 逐字字符串字面量

常规字符串字面量由一组双引号之间的字符序列组成。常规字符串字面量可以包含以下内容：

- 字符
- 简单转义序列
- 十六进制和 Unicode 转义序列

示例如下：

```
string st1 = "Hi there!";
string st2 = "Val1\t5, Val2\t10";
string st3 = "Add\x000ASome\u0007Interest";
```

逐字字符串字面量与常规字符串字面量的不同之处在于转义序列不会被求值。

- 逐字字符串字面量的写法与常规字符串字面量类似，但前面带有 `@` 字符。
- 双引号之间的所有内容（包括通常被视为转义序列的字符）都会按字符串中列出的原样输出。
- 唯一的例外是连续的双引号组，它们会被解释为*一个*双引号字符。

例如，以下代码比较了一些常规字符串字面量和逐字字符串字面量：

```
string rst1 = "Hi there!";
string vst1 = @"Hi there!";

string rst2 = "It started, \"Four score and seven...\"";
string vst2 = @"It started, ""Four score and seven...""";

string rst3 = "Value 1 \t 5, Val2 \t 10";   // 解释制表符转义序列
string vst3 = @"Value 1 \t 5, Val2 \t 10"; // 不解释制表符

string rst4 = "C:\\Program Files\\Microsoft\\";
string vst4 = @"C:\Program Files\Microsoft\";

string rst5 = " Print \x000A Multiple \u000A Lines";
string vst5 = @" Print
Multiple
Lines";
```

打印这些字符串会产生以下输出：

```
Hi there!
Hi there!
It started, "Four score and seven..."
It started, "Four score and seven..."
Value 1    5, Val2   10
Value 1 \t 5, Val2 \t 10
C:\Program Files\Microsoft\
C:\Program Files\Microsoft\
Print
Multiple
Lines
Print
Multiple
Lines
```

**注意：** 编译器通过让相同的字符串字面量共享堆中的同一内存位置来节省内存。

### 求值顺序

一个表达式可以由许多嵌套的子表达式组成。子表达式的求值顺序可能会影响表达式的最终值。

例如，对于表达式 `3 * 5 + 2`，根据子表达式的求值顺序，有两种可能的结果，如图 8-3 所示。

- 如果先执行乘法，结果是 `17`。
- 如果先将 `5` 和 `2` 相加，结果是 `21`。

#### 优先级

从小学你就知道，在前面的示例中，必须先执行乘法再执行加法，因为乘法的*优先级*高于加法。但与小学时只有四个运算符和两个优先级级别不同，C# 的情况要复杂一些，它有超过 45 个运算符和 14 个优先级级别。

运算符及其优先级的完整列表如表 8-4 所示。该表在顶部列出优先级最高的运算符，向下一直到底部优先级最低的运算符。

**表 8-4. 运算符优先级：从高到低**

| 类别 | 运算符 |
|------|--------|
| 基本 | `a.x` `f(x)` `a[x]` `x++` `x--` `new` `typeof` `checked` `unchecked` |
| 一元 | `+` `-` `!` `~` `++x` `--x` `(T)x` |
| 乘法 | `*` `/` `%` |
| 加法 | `+` `-` |
| 移位 | `<<` `>>` |
| 关系和类型 | `<` `>` `<=` `>=` `is` `as` |
| 相等 | `==` `!=` |
| 逻辑与 | `&` |
| 逻辑异或 | `^` |
| 逻辑或 | `\|` |
| 条件与 | `&&` |
| 条件或 | `\|\|` |
| 条件 | `?:` |
| 赋值 | `=` `*=` `/=` `%=` `+=` `-=` `<<=` `>>=` `&=` `^=` `\|=` |

#### 结合性

如果表达式中的所有运算符具有不同的优先级级别，则从最高级别开始，沿优先级级别向下求值每个子表达式。

但是，如果两个连续的运算符具有相同的优先级呢？例如，对于表达式 `2 / 6 * 4`，有两种可能的求值顺序：

```
(2 / 6) * 4 = 4/3
```

或

```
2 / (6 * 4) = 1/12
```



当同级优先级的连续运算符出现时，计算的顺序由**运算符结合性**决定。也就是说，对于两个同级的运算符，根据它们的结合性，其中一个会优先计算。运算符结合性的几个重要特点如下，并总结于表 8-5 中：

- **左结合**运算符从左到右计算。
- **右结合**运算符从右到左计算。
- 除赋值运算符外，二元运算符均为左结合。
- 赋值运算符和条件运算符为右结合。

因此，根据这些规则，前面示例表达式应按从左到右分组，得到 `(2 / 6 ) * 4`，结果为 `4/3`。

**表 8-5.** *运算符结合性总结*

| 运算符类型 | 结合性 |
|-----------|--------|
| 赋值运算符 | 右结合 |
| 其他二元运算符 | 左结合 |
| 条件运算符 | 右结合 |

## 带括号的表达式

你可以使用括号显式指定表达式中子表达式的计算顺序。带括号的子表达式

- 会覆盖优先级和结合性规则
- 按从最内层嵌套到最外层的顺序计算

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 简单算术运算符

简单算术运算符执行四种基本算术运算，列于表 8-6 中。这些运算符是二元且左结合的。

**表 8-6.** *简单算术运算符*

| 运算符 | 名称 | 描述 |
|--------|------|------|
| `+` | 加法 | 将两个操作数相加。 |
| `-` | 减法 | 从第一个操作数中减去第二个操作数。 |
| `*` | 乘法 | 将两个操作数相乘。 |
| `/` | 除法 | 第一个操作数除以第二个操作数。整数除法会将结果向零舍入为最接近的整数。 |

算术运算符对所有预定义的简单算术类型执行标准算术运算。

以下是简单算术运算符的示例：

```csharp
int x1 = 5 + 6; double d1 = 5.0 + 6.0;
int x2 = 12 - 3; double d2 = 12.0 - 3.0;
int x3 = 3 * 4; double d3 = 3.0 * 4.0;
int x4 = 10 / 3; double d4 = 10.0 / 3.0;
byte b1 = 5 + 6;
sbyte sb1 = 6 * 5;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 取余运算符

取余运算符（`%`）将第一个操作数除以第二个操作数，忽略商，返回余数。其描述见表 8-7。

取余运算符是二元且左结合的。

**表 8-7.** *取余运算符*

| 运算符 | 名称 | 描述 |
|--------|------|------|
| `%` | 取余 | 将第一个操作数除以第二个操作数，返回余数 |

以下各行展示了*整数取余运算符*的示例：

- `0 % 3 = 0`，因为 0 除以 3 得 0，余数为 0。
- `1 % 3 = 1`，因为 1 除以 3 得 0，余数为 1。
- `2 % 3 = 2`，因为 2 除以 3 得 0，余数为 2。
- `3 % 3 = 0`，因为 3 除以 3 得 1，余数为 0。
- `4 % 3 = 1`，因为 4 除以 3 得 1，余数为 1。

取余运算符也可用于实数，得到*实数余数*。

```csharp
Console.WriteLine("0.0f % 1.5f is {0}", 0.0f % 1.5f);
Console.WriteLine("0.5f % 1.5f is {0}", 0.5f % 1.5f);
Console.WriteLine("1.0f % 1.5f is {0}", 1.0f % 1.5f);
Console.WriteLine("1.5f % 1.5f is {0}", 1.5f % 1.5f);
Console.WriteLine("2.0f % 1.5f is {0}", 2.0f % 1.5f);
Console.WriteLine("2.5f % 1.5f is {0}", 2.5f % 1.5f);
```

这段代码产生以下输出：

```
0.0f % 1.5f is 0 // 0.0 / 1.5 = 0 余数 0
0.5f % 1.5f is 0.5 // 0.5 / 1.5 = 0 余数 .5
1.0f % 1.5f is 1 // 1.0 / 1.5 = 0 余数 1
1.5f % 1.5f is 0 // 1.5 / 1.5 = 1 余数 0
2.0f % 1.5f is 0.5 // 2.0 / 1.5 = 1 余数 .5
```


## 第 8 章：表达式与运算符

## 关系运算符与相等比较运算符

关系运算符和相等比较运算符是二元运算符，用于比较操作数并返回 `bool` 类型的值。表 8-8 列出了这些运算符。

关系运算符和相等运算符都是二元运算符，并且具有左结合性。

| 运算符 | 名称 | 描述 |
| --- | --- | --- |
| `<` | 小于 | 如果第一个操作数小于第二个操作数，则为 `true`；否则为 `false` |
| `>` | 大于 | 如果第一个操作数大于第二个操作数，则为 `true`；否则为 `false` |
| `<=` | 小于或等于 | 如果第一个操作数小于或等于第二个操作数，则为 `true`；否则为 `false` |
| `>=` | 大于或等于 | 如果第一个操作数大于或等于第二个操作数，则为 `true`；否则为 `false` |
| `==` | 等于 | 如果第一个操作数等于第二个操作数，则为 `true`；否则为 `false` |
| `!=` | 不等于 | 如果第一个操作数不等于第二个操作数，则为 `true`；否则为 `false` |

包含关系或相等运算符的二元表达式的计算结果为 `bool` 类型。

> **注意** 与 C 和 C++ 不同，C# 中的数字没有布尔解释。

```csharp
int x = 5;
if (x) // 错误：x 是 int 类型，不是布尔类型
    // ...
if (x == 5) // 正确：因为表达式返回布尔类型的值
    // ...
```

打印时，布尔值 `true` 和 `false` 由字符串输出值 `True` 和 `False` 表示。

```csharp
int x = 5, y = 4;
Console.WriteLine("x == x is {0}", x == x);
Console.WriteLine("x == y is {0}", x == y);
```

这段代码的输出如下：

```
x == x is True
x == y is False
```

## 比较运算与相等运算

比较大多数引用类型的相等性时，仅比较**引用**本身。

- 如果引用指向内存中的同一个对象，则相等性比较结果为 `true`；否则为 `false`。即使内存中的两个独立对象在其他所有方面都*完全等效*，也是如此。
- 这称为*浅层比较*。

图 8-4 展示了引用类型的比较。

- 在图左侧，`a` 和 `b` 的引用相同，因此比较结果返回 `true`。
- 在图右侧，引用不同，因此即使两个 `AClass` 对象的内容完全相同，比较结果也会返回 `false`。

**图 8-4.** *比较引用类型的相等性*

`string` 类型的对象也是引用类型，但它们的比较方式不同。比较字符串相等性时，会比较长度和内容，并且区分大小写。

- 如果两个字符串具有相同的长度和相同的大小写敏感内容，则相等性比较返回 `true`，即使它们占用不同的内存区域。
- 这称为*深层比较*。

委托也是引用类型，同样使用深层比较。比较委托相等性时，如果两个委托均为 `null`，或者两者的调用列表具有相同数量的成员且调用列表匹配，则比较返回 `true`。

比较数值表达式时，会比较类型和值。

比较枚举类型时，比较是在操作数的底层值上进行的。

## 递增运算符与递减运算符

递增运算符给操作数加 1。递减运算符给操作数减 1。表 8-9 列出了这些运算符及其描述。

这些运算符是一元运算符，有两种形式：*前置*形式和*后置*形式，它们的行为不同。

# 递增和递减运算符

在前置形式中，运算符位于操作数之前；例如：`++x` 和 `--y`。

在后置形式中，运算符位于操作数之后；例如：`x++` 和 `y--`。

**表 8-9.** *递增和递减运算符*

| 运算符 | 名称 | 描述 |
|--------|------|------|
| `++` | 前置递增 | 将变量的值增加 1 并保存。返回变量的新值（`++Var`）。 |
| `Var++` | 后置递增 | 将变量的值增加 1 并保存。返回变量增加之前的旧值（`Var++`）。 |
| `--` | 前置递减 | 将变量的值减少 1 并保存。返回变量的新值（`--Var`）。 |
| `Var--` | 后置递减 | 将变量的值减少 1 并保存。返回变量减少之前的旧值（`Var--`）。 |

比较运算符的前置和后置形式：

- 无论使用运算符的前置形式还是后置形式，语句执行后操作数变量保存的值都是相同的。
- 唯一的区别是运算符*返回*给表达式的值不同。

表 8-10 中展示了一个总结其行为的例子。

**表 8-10.** *前置和后置递增与递减运算符的行为*

| 表达式 | 返回给表达式的值 | 求值后变量的值 |
|--------|------------------|----------------|
| `x = 10` | | |
| 前置递增 `++x` | | |
| 后置递增 `x++` | | |
| 前置递减 `--x` | | |
| 后置递减 `x--` | | |

例如，下面是对四种不同形式运算符的简单演示。为了展示在相同输入上的不同结果，每个赋值语句之前都将操作数 `x` 的值重置为 `5`。

```csharp
int x = 5, y;

y = x++; // 结果: y: 5, x: 6
Console.WriteLine("y: {0}, x: {1}", y, x);

x = 5;
y = ++x; // 结果: y: 6, x: 6
Console.WriteLine("y: {0}, x: {1}", y, x);

x = 5;
y = x--; // 结果: y: 5, x: 4
Console.WriteLine("y: {0}, x: {1}", y, x);

x = 5;
y = --x; // 结果: y: 4, x: 4
Console.WriteLine("y: {0}, x: {1}", y, x);
```

这段代码将产生以下输出：

```text
y: 5, x: 6
y: 6, x: 6
y: 5, x: 4
y: 4, x: 4
```

### 条件逻辑运算符

逻辑运算符用于比较或取反操作数的逻辑值，并返回结果逻辑值。运算符列于表 8-11 中。

逻辑 AND 和逻辑 OR 运算符是二元运算符，具有左结合性。逻辑 NOT 是一元运算符。

**表 8-11.** *条件逻辑运算符*

| 运算符 | 名称 | 描述 |
|--------|------|------|
| `&&` | 逻辑 AND | 如果两个操作数都为 `true`，则为 `true`；否则为 `false` |
| `||` | 逻辑 OR | 如果至少一个操作数为 `true`，则为 `true`；否则为 `false` |
| `!` | 逻辑 NOT | 如果操作数为 `false`，则为 `true`；否则为 `false` |

这些运算符的语法如下，其中 `expr1` 和 `expr2` 求值结果为布尔值。

```text
expr1 && expr2
expr1 || expr2
!expr
```

以下是一些示例：

```csharp
bool bVal;

bVal = (1 == 1) && (2 == 2); // True，两个操作数表达式都为真
bVal = (1 == 1) && (1 == 2); // False，第二个操作数表达式为假
bVal = (1 == 1) || (2 == 2); // True，两个操作数表达式都为真
bVal = (1 == 1) || (1 == 2); // True，第一个操作数表达式为真
bVal = (1 == 2) || (2 == 3); // False，两个操作数表达式都为假
bVal = true; // 将 bVal 设为 true。
bVal = !bVal; // bVal 现在为 false。
```

条件逻辑运算符采用“短路”模式，即：如果在求值 `expr1` 后结果已经可以确定，则会跳过对 `expr2` 的求值。

# 第 8 章 ■ 表达式与运算符

以下代码演示了在计算第一个操作数后即可确定值的表达式示例：

`bool bVal;`

`bVal = (1 == 2) && (2 == 2);` // 假，在计算第一个表达式之后
`bVal = (1 == 1) || (1 == 2);` // 真，在计算第一个表达式之后

由于短路行为，不要将带有副作用（例如改变值）的表达式放在 `Expr2` 中，因为它们可能不会被计算。在以下代码中，变量 `iVal` 的后自增操作不会被执行。

`bool bVal; int iVal = 10;`

`bVal = (1 == 2) && (9 == iVal++);` // 结果：`bVal = False`，`iVal = 10`

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 逻辑运算符

按位逻辑运算符常用于为方法的参数设置位模式。表 8-12 列出了这些运算符。

除按位取反运算符外，这些运算符都是二元运算符且具有左结合性。按位取反运算符是一元运算符。

**表 8-12.** *逻辑运算符*

| 运算符 | 名称 | 描述 |
|--------|------|------|
| `&` | 按位与 | 生成两个操作数的按位与。仅当两个操作数位都为 1 时，结果位才为 1。 |
| `|` | 按位或 | 生成两个操作数的按位或。如果任一操作数位为 1，则结果位为 1。 |
| `^` | 按位异或 | 生成两个操作数的按位异或。仅当两个操作数位中恰好一个为 1 时，结果位才为 1。 |
| `~` | 按位取反 | 将操作数的每一位取反。这产生操作数的反码。 |

二元按位运算符比较两个操作数中每个位置的对应位，并根据逻辑运算设置返回值中的位。

**图 8-5.** *按位逻辑运算符示例*

以下代码实现了前面的示例：

```
const byte x = 12, y = 10;
sbyte a;
a = x & y; // a = 8
a = x | y; // a = 14
a = x ^ y; // a = 6
a = ~x; // a = -13
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 移位运算符

按位移位运算符将位模式向右或向左移动指定的位数，空出的位用 0 填充。表 8-13 列出了移位运算符。

移位运算符是二元运算符且具有左结合性。按位移位运算符的语法如下所示。要移动的位数由 *Count* 给出。

`Operand << Count` // 左移
`Operand >> Count` // 右移

**表 8-13.** *移位运算符*

| 运算符 | 名称 | 描述 |
|--------|------|------|
| `<<` | 左移 | 将位模式向左移动给定的位数。左端移出的位丢失。右端空出的位用 0 填充。 |
| `>>` | 右移 | 将位模式向右移动给定的位数。右端移出的位丢失。如果操作数的最左位为 1，则左端空出的位用 1 填充；否则用 0 填充。 |

图 8-6 演示了表达式 `14 << 3` 在字节中的求值过程。此操作产生以下结果：

- 操作数 (`14`) 的每一位向左移动三位。
- 右端空出的三个位用 0 填充。
- 结果为 `112`。

**图 8-6.** *三位左移示例*

图 8-7 演示了按位移位操作。

**图 8-7.** *按位移位*

以下代码实现了前面的示例：

```
int a, b, x = 14;
```

## 第 8 章：表达式与运算符

```
a = x << 3; // 左移
b = x >> 3; // 右移
Console.WriteLine("{0} << 3 = {1}", x, a);
Console.WriteLine("{0} >> 3 = {1}", x, b);
```

上述代码产生以下输出：

```
14 << 3 = 112
14 >> 3 = 1
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 赋值运算符

赋值运算符会计算运算符右侧的表达式的值，并用该值来设置运算符左侧“变量型”表达式的值。与 C 和 C++ 中一样，如果使用的是复合赋值运算符，则左侧赋的值可以被修改。表 8-14 列出了赋值运算符。

赋值运算符是二元运算符，并且是左结合。

**表 8-14.** *赋值运算符*

| 运算符 | 描述 |
|--------|------|
| `=` | 简单赋值；计算右侧表达式，并将返回的值赋给左侧的变量或表达式。 |
| `*=` | 复合赋值；`var *= expr` 等价于 `var = var * (expr)`。 |
| `/=` | 复合赋值；`var /= expr` 等价于 `var = var / (expr)`。 |
| `%=` | 复合赋值；`var %= expr` 等价于 `var = var % (expr)`。 |
| `+=` | 复合赋值；`var += expr` 等价于 `var = var + (expr)`。 |
| `-=` | 复合赋值；`var -= expr` 等价于 `var = var - (expr)`。 |
| `<<=` | 复合赋值；`var <<= expr` 等价于 `var = var << (expr)`。 |
| `>>=` | 复合赋值；`var >>= expr` 等价于 `var = var >> (expr)`。 |
| `&=` | 复合赋值；`var &= expr` 等价于 `var = var & (expr)`。 |
| `^=` | 复合赋值；`var ^= expr` 等价于 `var = var ^ (expr)`。 |
| `|=` | 复合赋值；`var |= expr` 等价于 `var = var | (expr)`。 |

语法如下：

`VariableExpression Operator Expression`

对于简单赋值，运算符右侧的表达式会被求值，其值赋给左侧的变量。

```csharp
int x;
x = 5;
x = y * z;
```

可以放在赋值运算符左侧的对象类型包括以下几种。这些类型将在正文后续部分讨论。

- 变量（局部变量、字段、参数）
- 属性
- 索引器
- 事件

#### 复合赋值

通常，你会希望计算一个表达式并将其结果加到变量的当前值上，如下所示：

`x = x + expr;`

复合赋值运算符提供了一种简写方式，在某些常见情况下可以避免在右侧重复左侧的变量。例如，以下两个语句在语义上完全等价，但第二个更简短且同样易于理解。

`x = x + (y - z);`

`x += y - z;`

其他复合赋值语句类似：

注意括号。

```
x *= y - z; // 等价于 x = x * (y - z)
x /= y - z; // 等价于 x = x / (y - z)
...
```

### 条件运算符

条件运算符是一种强大而简洁的方式，可根据条件的结果返回两个值之一。该运算符见表 8-15。

条件运算符是三元运算符。

**表 8-15.** *条件运算符*

| 运算符 | 名称 | 描述 |
|--------|------|------|
| `?:` | 条件运算符 | 计算一个表达式，并根据该表达式返回 true 还是 false 来返回两个值之一。 |

条件运算符的语法如下所示。它包含一个测试表达式和两个结果表达式。

- 如果*条件*求值为 true，则计算并返回*表达式 1*；否则计算并返回*表达式 2*。
- 表达式*条件*必须返回 `bool` 类型的值。

`条件 ? 表达式 1 : 表达式 2`


条件运算符可以与 `if...else` 构造进行比较。例如，下面的 `if...else` 构造检查一个条件，如果条件为真，则将 `5` 赋给变量 `IntVar`，否则将其赋值为 `10`。

```
if( x < y ) // if...else IntVar = 5;
else
    IntVar = 10;
```

条件运算符可以用更简洁的形式执行相同的操作，如下语句所示：

```
IntVar = x < y ? 5 : 10; // 条件运算符
```

## 第 8 章：表达式与运算符

图 8-8 比较了示例中所示的两种形式。

*图 8-8. 条件运算符与 if...else 的对比* 例如，下面的代码使用了三次条件运算符——在每个 `WriteLine` 语句中各一次。在第一个实例中，它返回 `x` 的值或 `y` 的值。在后面的两个实例中，它返回空字符串或字符串 " not"。

```csharp
int x = 10, y = 9;
int HighVal = (x > y) // 条件
    ? x // 表达式 1
    : y; // 表达式 2

Console.WriteLine("HighVal: {0}\n", HighVal);

Console.WriteLine("x is{0} greater than y",
    x > y // 条件
    ? "" // 表达式 1
    : " not"); // 表达式 2

y = 11;
Console.WriteLine("x is{0} greater than y",
    x > y // 条件
    ? "" // 表达式 1
    : " not"); // 表达式 2
```

该代码产生以下输出：

```
HighVal: 10
x is greater than y
x is not greater than y
```

> **注意：** `if...else` 语句是一个流程控制*语句*。它应用于*执行*两个操作之一。条件表达式是一个*表达式*。它应用于*返回*两个值之一。

### 一元算术运算符

一元运算符用于设置数值的符号。它们列于表 8-16 中。

- 一元正号运算符（`+`）仅返回操作数的值。
- 一元负号运算符（`-`）返回从 `0` 中减去操作数的结果。

| 运算符 | 名称 | 描述 |
|--------|------|------|
| `+` | 正号 | 返回操作数的数值 |
| `-` | 负号 | 返回从 `0` 中减去操作数的结果 |

例如，下面的代码展示了这些运算符的使用和结果：

```csharp
int x = 10; // x = 10
int y = -x; // y = -10
int z = -y; // z = 10
```

### 用户定义的类型转换

用户定义的转换将在第 18 章中详细讨论，但我也在这里提及它们，因为它们也是运算符。

- 您可以为自己的类和结构定义隐式转换和显式转换。这允许您将用户定义类型的对象转换为其他类型，反之亦然。
- C# 提供了隐式转换和显式转换。
  - 使用*隐式转换*，编译器在解析特定上下文中应使用哪种类型时，会在必要时自动进行转换。
  - 使用*显式转换*，仅当使用显式强制转换运算符时，编译器才会进行转换。

声明隐式转换的语法如下。显式转换的语法相同，只是将 `explicit` 替换为 `implicit`。

所有用户定义的转换都需要修饰符 `public` 和 `static`。

```
public static implicit operator TargetType (SourceType Identifier)
{
    ...
    return ObjectOfTargetType;
}
```

下面的代码展示了一个转换运算符声明的示例，该运算符将 `LimitedInt` 类型的对象转换为 `int` 类型，反之亦然。

```csharp
class LimitedInt Target Source
{ ↓ ↓
    public static implicit operator int (LimitedInt li)
    {
        return li.TheValue;
    } Target Source
    ↓ ↓
```



# 第 8 章 ■ 表达式与运算符

例如，下面的代码重复使用了先前定义的两个类型转换运算符。在`Main`方法中，一个`int`字面量被转换为`LimitedInt`对象，而在下一行，一个`LimitedInt`对象被转换为`int`。

```csharp
class LimitedInt
{
    const int MaxValue = 100;
    const int MinValue = 0;

    public static implicit operator int(LimitedInt li) // Convert type
    {
        return li.TheValue;
    }

    public static implicit operator LimitedInt(int x) // Convert type
    {
        LimitedInt li = new LimitedInt();
        li.TheValue = x;
        return li;
    }

    private int _TheValue = 0;

    public int TheValue // Property
    {
        get { return _TheValue; }
        set
        {
            if (value < MinValue)
                _TheValue = 0;
            else
                _TheValue = value > MaxValue ? MaxValue : value;
        }
    }
}

class Program
{
    static void Main() // Main
    {
        LimitedInt li = 5;      // Convert 5 to LimitedInt
        int Five = li;          // Convert LimitedInt to int
        Console.WriteLine("li: {0}, Five: {1}", li.TheValue, Five);
    }
}
```

#### 显式转换和强制转换运算符

前面的示例代码展示了将`int`隐式转换为`LimitedInt`类型，以及将`LimitedInt`类型隐式转换为`int`。然而，如果你将这两个转换运算符声明为`explicit`，则在转换时必须显式使用强制转换运算符。

*强制转换运算符*由你想要将表达式转换成的类型的名称组成，并放在一对圆括号中。例如，下面的代码将值`5`强制转换为`LimitedInt`对象。

```csharp
LimitedInt li = (LimitedInt)5;
```

例如，下面是与原代码相关的部分，并标注了改动：

```csharp
public static explicit operator int(LimitedInt li)
{
    return li.TheValue;
}

public static explicit operator LimitedInt(int x)
{
    LimitedInt li = new LimitedInt();
    li.TheValue = x;
    return li;
}

static void Main()
{
    LimitedInt li = (LimitedInt)5;
    int Five = (int)li;
    Console.WriteLine("li: {0}, Five: {1}", li.TheValue, Five);
}
```

在这两个版本的代码中，输出结果如下：

```
li: 5, Five: 5
```

### 运算符重载

如你所见，C#运算符被定义为使用预定义类型作为操作数。当遇到用户定义的类型时，运算符根本不知道如何处理它。运算符重载允许你定义 C#运算符应如何作用于你自定义类型的操作数。

- 运算符重载仅适用于类（class）和结构体（struct）。
- 你可以通过声明一个名为`operator x`的方法来重载运算符*x*，使其可用于你的类或结构体，该方法实现相应的行为（例如`operator +`、`operator -`等）。
  - 一元运算符的重载方法接受一个类或结构体类型的参数。
  - 二元运算符的重载方法接受两个参数，其中至少有一个必须是类或结构体类型。

```csharp
public static LimitedInt operator -(LimitedInt x)        // Unary
public static LimitedInt operator +(LimitedInt x, double y) // Binary
```

运算符重载方法必须声明为：

- 同时为`static`和`public`
- 是它作为操作数所属的类或结构体的成员

例如，下面的代码展示了名为`LimitedInt`的类中的两个重载运算符：加法运算符和取反运算符。你可以看出这是取反而不是减法，因为该运算符重载方法只有一个参数，因此是一元运算符；而减法运算符是二元运算符。



```markdown
