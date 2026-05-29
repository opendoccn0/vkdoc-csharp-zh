# 2. C# 中的类型

C# 是一种强类型语言。它规定数据必须有一个定义其性质和行为的类型。类型有助于以更受管理的方式操作数据。我们将涵盖以下主要目标，这些目标有助于在 C# 中创建和使用类型。

1.  理解类型
2.  创建类型
3.  类型与内存管理
4.  C# 中的特殊类型
5.  类型转换

## 理解类型

类型是对象的声明，用于存储信息和操作，对象通过这些信息和操作来产生所需的结果。类型还存储以下信息：

- 对象占用的内存大小
- 对象在内存中的存储位置
- 它继承的基类型

这些信息帮助编译器确保一切都是类型安全的。在上一章中，我们学习了如何使用常见的内置类型（例如 `int`、`float` 和 `bool`）来创建变量。

代码片段

```
int age = 22;
string name = "Ali Asad";
```

清单 2-1. C# 中的内置类型

## 创建类型

C# 允许用户通过以下方式创建自己的类型：

1.  枚举
2.  结构体
3.  类

### 枚举

枚举，是一组已命名的整数常量。它用于对逻辑上相似的命名常量进行分组（例如，一周中的几天、彩虹的颜色等）。

语法

```
enum MyEnum
{
    // 命名常量列表
}
```

代码片段

- `Status player = Status.Alive;` 表示玩家处于存活状态。

```
enum Status
{
    Alive,
    Injured,
    Dead
}

class Program
{
    static void Main(string[] args)
    {
        Status player = Status.Alive;
        switch (player)
        {
            case Status.Alive:
                //执行存活代码
                break;
            case Status.Injured:
                //执行受伤代码
                break;
            case Status.Dead:
                //执行死亡代码
                break;
        }
    }
}
```

清单 2-2. 在 switch-case 结构中使用枚举

注意

在决策结构中，枚举通常与 `switch` 语句一起使用，该语句利用枚举的常量值快速跳转到特定的 `case` 代码块。

- 枚举可用于使用常量值。
- 枚举具有可读性，并且仅提供代码中所需的信息。
- 枚举是强类型的。因此，一种类型的枚举不能隐式赋值给另一种类型的枚举。

#### 枚举与整数

默认情况下，枚举命名常量的第一个值始终为 `0`，并且每个后续枚举数的值递增 `1`。

例如，在以下枚举常量中，`Alive` 的值为 `0`，`Injured` 的值为 `1`，`Dead` 的值为 `2`。

```
enum Status
{
    Alive, //0
    Injured, //1
    Dead //2
}

// 要获取每个常量的整数值，需要进行显式强制转换。
int valueOfAlive = (int)Status.Alive;
// valueOfAlive 将存储 '0'。
```

清单 2-3. 枚举常量的默认值

##### 覆盖常量值

使用初始化器来覆盖枚举常量的默认值。因此，后续常量会强制从覆盖值开始递增其值。在以下代码片段中，`Alive` 被初始化为值 `2`。因此，`Injured` 将为 `3`，`Dead` 将为 `4`。

```
enum Status
{
    Alive = 2,
    Injured, //3
    Dead //4
}
```

清单 2-4. 初始化枚举常量值

##### 支持的类型

枚举支持以下类型作为其常量的值：

- `byte`
- `sbyte`
- `short`
- `ushort`
- `int`
- `uint`
- `long`
- `ulong`

强制枚举以上述类型存储值。

```
enum Status : byte
{
    Alive = 1,
    Injured,
    Dead
}
```

清单 2-5. 将枚举的常量类型更改为 "byte"

`Alive` 的值类型将为 `byte`。这有助于最小化初始化枚举所需的内存存储。

### 结构体

结构体用于封装实体的属性和行为。它用于定义那些占用较小内存的对象。C# 中的大多数原始类型（`int`、`float`、`bool`）都是由结构体构成的。结构体不支持所有面向对象原则。

语法

- `struct` 是一个关键字，用于声明一个类型。

```
struct NameOfType
{
    //...
}
```

代码片段

- `Vector vector = new Vector();` 使用 `new` 关键字声明并初始化自定义类型 `Vector`。
- `vector.x = 5;` 将值 `5` 赋给其属性 `x`。

```
struct Vector
{
    public int x;
    public int y;
}

class Program
{
    static void Main(string[] args)
    {
        Vector vector = new Vector();
        vector.x = 5;
        vector.y = 10;
        Console.WriteLine("x = {0}", vector.x);
        Console.WriteLine("y = {0}", vector.y);
    }
}
```

清单 2-6. 使用结构体定义和使用自定义类型 "Vector"

结构体封装的数据是其数据成员。变量称为字段，其中包含的函数称为成员函数。

结构体不仅限于字段，它还可以包含函数、构造函数、索引器、事件、嵌套类型以及实现的接口。

#### 结构体中的构造函数

构造函数是一种方法，在其类型的实例在内存中创建后，由运行时首先调用和执行。它没有返回类型。它用于初始化数据成员，以保护应用程序免受任何垃圾计算错误的影响。

- 结构体中不允许使用默认构造函数（无参数）。
- 结构体中的构造函数是可选的，但如果包含，则不能是无参数的。
- 构造函数可以重载，但每个重载的构造函数必须初始化所有数据成员。
- 不能在结构体主体中初始化数据成员或字段。使用构造函数来初始化它们。
- 创建对象（不使用 `new` 关键字）不会导致构造函数被调用，即使存在构造函数。

语法

```
struct TypeName
{
    public TypeName(parameterlist)
    {
        //初始化字段
    }
    //声明字段
}
```

代码片段

- `new Vector(5, 10);` 将值 `5`、`10` 传递给其构造函数。因此，它可以初始化其字段。

```
struct Vector
{
    //构造函数
    public Vector(int a, int b)
    {
        //初始化字段
        x = a;
        y = b;
    }
    //字段
    public int x;
    public int y;
}

class Program
{
    static void Main(string[] args)
    {
        //初始化 Vector，将值 5,10 传递给其构造函数
        Vector vector = new Vector(5, 10);
        Console.WriteLine("x = {0}", vector.x);
        Console.WriteLine("y = {0}", vector.y);
    }
}
```

清单 2-7. 在结构体中定义带参数的构造函数

注意

不要使用结构体来定义复杂类型。

#### `this` 关键字

`this` 关键字表示当前实例。它是一个特殊的引用类型变量，用于在非静态方法定义内部调用实例的成员。

`this` 关键字有多种用途：

- 将对象本身作为参数传递给其他方法。
- 从方法中返回对象本身。
- 声明扩展方法。
- 消除参数变量名和实例字段名之间的命名冲突。

代码片段

- `this.x` 引用了实例变量 `x`（`public int x`）。
- `this.x = x;` 这里的 `x` 是一个局部（方法参数）变量，它将值存储在实例变量 `x`（`public int x`）中。

```
struct Vector
{
    //构造函数
    public Vector(int x, int y)
    {
        //初始化字段
        this.x = x;
        this.y = y;
    }
    //字段
    public int x;
    public int y;
}
```

清单 2-8. 使用 "this" 运算符访问 Vector 类型的实例成员

### 类

`Class` 用于封装实体的属性和行为。它支持面向对象原则，因此有助于定义复杂类型。

语法

```
class
{
    // 字段
    // 属性
    // 构造函数
    // 方法
    // 事件
    // 委托
    // 嵌套类
}
```

代码片段

```
class Person
{
    public string name;
    public int age;
    public void Display()
    {
        Console.WriteLine("Name = {0} Age = {1}", name, age);
    }
}
class Program
{
    static void Main(string[] args)
    {
        Person person = new Person();
        person.name = "Hamza Ali";
        person.age = 20;
        person.Display();
    }
}
// 清单 2-9. 使用“class”定义和使用自定义类型
```

#### 类中的构造函数

构造函数是一种方法，在其类型的实例在内存中创建后，由运行时立即调用并执行。它没有返回类型，用于初始化数据成员，从而保护应用程序免受垃圾计算错误的影响。

**语法**

```
class TypeName
{
    public TypeName()
    {
        // 初始化数据成员
    }
    // 声明数据成员
}
```

**代码片段**

*   默认构造函数没有参数。

*   类也可以有带参数的构造函数。

```
class Person
{
    public string name;
    public int age;
    // 默认构造函数
    public Person()
    {
        name = "NILL";
        age = -1;
    }
}
// 清单 2-10. 在类中定义默认构造函数
```

#### 基类构造函数

一个类可以有多个派生类。派生类继承其基类的属性和方法。如果基类有带参数的构造函数，其派生类必须传递值来初始化基类的构造函数。

**语法**

*   `base(..)` 调用并向 `BaseClass` 的带参数构造函数传递值。

*   派生类构造函数至少具有与 `BaseClass` 构造函数相同的参数，以便能够向其基类构造函数传递值。

```
class DerivedClass : BaseClass
{
    public DerivedClass(type x) : base(x)
    {
    }
}
```

**代码片段**

*   `Employee emp = new Employee("Hamza", 20);` 调用并向 `BaseClass` 的带参数构造函数传递值。

```
class Person
{
    protected string name;
    protected int age;
    public Person(string name, int age)
    {
        this.name = name;
        this.age = age;
    }
}
class Employee : Person
{
    public Employee(string n, int a) : base(n, a)
    {
        //...
    }
}
class Program
{
    static void Main(string[] args)
    {
        Employee emp = new Employee("Hamza", 20);
    }
}
// 清单 2-11. 向父类构造函数传递值
```

## 类型与内存管理

在上述主题中，我们学习了如何使用 `enum`、`struct` 和 `class` 创建类型。C# 有一个概念将这些术语定义为：值类型和引用类型。

### 值类型

由 `struct` 或 `enum` 定义的类型称为值类型。它在自己的内存分配中保存数据。

### 引用类型

由 `class`、`interface` 或 `delegate` 定义的类型称为引用类型。它持有一个指向包含数据的内存位置的指针，该位置称为引用类型。

在 .NET 框架中，CLR 在三个内存位置上管理值类型和引用类型的实例：

1.  堆

2.  栈

3.  寄存器

### 堆

堆是存储引用类型实例的内存位置。在以下情况下，值类型的实例也可以存储在堆上：

*   值类型是类的一部分；

*   值类型被装箱；

*   值类型是数组；

*   值类型是静态变量；

*   值类型在异步或迭代器块中使用；

*   值类型是 lambda 或匿名方法的闭包局部变量。

只有当上述任一情况成立时，值类型的实例才会存活更长时间。堆是生命周期较长的实例的理想位置。

例如，在以下代码片段中，查看 CLR 如何管理内存分配。

```
string address = "Sialkot, Punjab";
```

下图 2-1 显示了托管内存堆。

![A430224_1_En_2_Fig1_HTML.jpg](img/A430224_1_En_2_Fig1_HTML.jpg)

图 2-1. 托管内存堆

**注意**：堆的内存大小大于栈和寄存器的大小。

### 栈

栈是存储短期临时值类型实例和对象内存地址的内存位置。栈可以存储的临时短期变量包括：

*   在方法体内部或参数列表内声明的值类型；

*   引用类型实例的内存地址。

它使用 LIFO（后进先出）算法来管理栈中每个变量的生命周期。其内存大小相对小于堆，如图 2-2 所示。

![A430224_1_En_2_Fig2_HTML.jpg](img/A430224_1_En_2_Fig2_HTML.jpg)

图 2-2. 栈

例如，在以下代码片段中，查看 CLR 如何管理内存分配。

```
int age = 22;
```

### 寄存器

寄存器是存储短期临时值类型实例或算术运算计算值的内存位置。其内存大小相对远小于栈。由 CLR 决定哪些短期内存实例存储在栈上或寄存器上。

## C# 中的特殊类型

C# 提供了对用户而言是语法糖的特殊类型。这些类型通过在内部编写辅助代码，帮助用户最大化生产力。这些特殊类型如下所示。

*   `System.Object` 类型

*   匿名类型

*   `dynamic` 类型

*   可空类型

*   静态类型

### `System.Object` 类型

所有值类型和引用类型都派生自 `System.Object` 类型。在 .NET 中，`object` 是所有类型层次结构的基类。下图 2-3 显示了 `System.Object` 的类型层次结构。

![A430224_1_En_2_Fig3_HTML.jpg](img/A430224_1_En_2_Fig3_HTML.jpg)

图 2-3. `System.Object` 的类型层次结构

由于 .NET 中的所有类型都派生自 `System.Object`，因此它可以处理所有类型的值。例如，在以下代码片段中，`object` 存储了 `string` 和 `int` 两种类型的值。

```
object name = "Ali";
object age = 22;
// 清单 2-12. 在 System.Object 类型中存储任何类型的数据
```

.NET 中的每个类型都继承自 `System.Object` 类型的方法，并且可以重写这些方法。这些方法包括：

*   `Equals` 用于比较两个对象。

*   `Finalize` 用于在对象销毁前执行清理操作。

*   `GetHashCode` 用于从 `HashTable` 获取对象的哈希值。

*   `ToString` 用于以文本形式获取对象的信息。

### 匿名类型

没有名称的类型称为匿名类型。它们用于将临时数据分组到只读属性中。与 `class` 不同，匿名类型没有用于定义属性类型的蓝图。因此，每个属性必须有数据来确定其属性类型。

匿名类型通过使用 `new` 运算符和对象初始化器创建。隐式类型变量 `var` 用于保存匿名类型的引用。

**语法**

```
var variableName = new {/* 对象初始化器 */};
```

**代码片段**

```
var person = new { Name = "Ali", Age = 22 };
Console.WriteLine("Name = {0}", person.Name);
Console.WriteLine("Age = {0}", person.Age);
// 输出
// Ali
// 22
// 清单 2-13. 在 C# 中定义和使用匿名类型
```

**备注**

*   在匿名类型中，属性值不能为 `null`。

*   匿名类型没有方法定义。

*   匿名类型是类类型。

*   匿名类型不能用作方法的参数或返回类型。

*   匿名类型对于存储来自集合的查询结果非常有用。

### 动态类型

`Dynamic` 类型用于存储和操作任何其类型定义和操作错误在运行时才确定的数据。它会忽略编译时检查。因此，使用 `dynamic` 类型可以轻松访问 COM 和 DOM API。

它通过使用 `dynamic` 关键字来定义。

**语法**

```
dynamic variableName = data;
```

**代码片段**

```
dynamic price = 20;
Console.WriteLine(price.GetType());
dynamic name = "Ali";
Console.WriteLine(name.GetType());
//输出
System.Int32
System.String
列表 2-14.
使用动态类型
```

与隐式类型（`var` 关键字）不同，`dynamic` 类型可以使用同一个 `dynamic` 变量存储不同类型的值。因此，`dynamic` 变量可以在运行时更改其类型。

```
dynamic i = "Ali";
Console.WriteLine(i.GetType());
i = 22;
Console.WriteLine(i.GetType());
//输出
System.String
System.Int32
列表 2-15.
在运行时更改动态变量的类型
```

**备注**

- `Dynamic` 类型可用于字段、属性、索引器、方法参数和返回类型。

- 如果数据类型或成员名称不兼容，则会在运行时抛出异常。

### 可空类型

通常，值类型不能被赋予 `null` 值。但使用可空类型，值类型可以被赋予 `null` 值。

通过使用 `?`，值类型可以成为可空类型。

**语法**

```
valueType? variableName = null;
```

**代码片段**

```
bool? isMarried = null;
isMarried = true;
列表 2-16.
布尔类型的可空类型
```

#### ?? 运算符

将 null 合并运算符 `??` 与可空类型一起使用，以转换为非可空类型。

```
bool? isMarried = null;
bool married = isMarried ?? false;
列表 2-17.
将 null 合并运算符与可空类型一起使用
```

**重要点**

- `Nullable<T>` 是 `?` 运算符的替代方案。上面的例子可以写成 `Nullable<bool> isMarried = null;`

- 值类型在变为可空类型时会被装箱。

### 静态类型

与普通类不同，静态类不能被实例化。它们对于定义辅助静态方法很有用。静态类没有任何实例成员。在静态类中，所有成员都必须是静态的。因此，静态类的成员可以通过使用类名本身来访问。

静态类通过在类定义之前编写 `static` 关键字来定义。

**语法**

```
static class MyStaticClass
{
//定义静态成员
}
```

**代码片段**

```
static class Helper
{
public static void MyMethod()
{
//...
}
}
列表 2-18.
在静态类内部定义静态方法
```

```
要访问 MyMethod()，请使用以下代码：
Helper.MyMethod();
列表 2-19.
访问静态方法
```

#### 静态构造函数

与普通类不同，静态类不包含公共实例构造函数。它包含一个私有静态构造函数来初始化静态成员。它会在创建第一个实例或引用任何静态成员之前自动调用。

**代码片段**

```
static class Helper
{
public static int age;
static Helper()
{
age = 22;
}
}
列表 2-20.
定义静态构造函数
```

#### 扩展方法

扩展方法是特殊的静态方法。它们无需更改、派生或重新编译原始类型即可注入附加方法。它们总是像实例方法一样被调用。

- 扩展方法总是在静态类内部定义。

- 扩展方法的第一个参数必须具有 `this` 运算符，它指明此扩展方法应允许访问哪个实例。

- 扩展方法应定义在使用它的同一个命名空间中，或者导入定义该扩展方法的命名空间。

**语法**

```
public static class ExtensionClass
{
public static void ExtensionMethod(this int origin)
{
//...
}
}
```

**代码片段**

```
namespace Extension
{
public static class ExtensionClass
{
public static bool isLessThan(this int origin, int compareValue)
{
//如果原始值较小则返回 true
if (origin < compareValue)
return true;
else
return false;
}
}
class Program
{
static void Main(string[] args)
{
int age = 22;
bool check = age.isLessThan(30);
Console.WriteLine(check);
}
}
}
//输出
True
列表 2-21.
定义和使用扩展方法
```

`age` 是一个整数变量；它调用了 `isLessThan` 扩展方法。请记住，`isLessThan` 并非由 .NET 框架为整数定义。其功能是通过使用扩展方法添加的。

值 `30` 作为 `compareValue` 传递给 `isLessThan` 参数，而 `this int origin` 则引用变量 `age` 本身。

## 类型转换

将一种类型转换为另一种类型称为类型转换。类型转换有三种形式：

1.  隐式类型转换

2.  显式类型转换

3.  用户定义的类型转换

### 隐式类型转换

如果一种类型自动转换为另一种类型，则称为隐式类型转换。这是由编译器自动完成的。一个常见的例子是将派生类转换为基类。

```
class A {...}
class B : A {...}
A a = new B();
```

### 显式类型转换

如果一种类型需要特殊语法才能转换为另一种类型，则称为显式类型转换。这是由用户完成的。一个常见的例子是将基类转换为派生类。

显式类型转换通过两种方式完成：

1.  `as` 关键字

2.  `(type)value` 与 `is` 关键字

#### as 运算符

`as` 是一个用于显式地将一种类型转换为另一种类型的关键字。如果类型转换成功，它将返回该类型的值。如果类型转换不成功，它将返回 `null` 值。

```
class A {...}
class B : A {...}
A a = new B();
//从类型 A 显式转换为 B
B b = a as B;
列表 2-22.
使用“as”关键字进行显式类型转换
```

#### is 运算符

这是一个用于匹配类型的关键字。如果类型匹配，则返回 `true`；否则返回 `false`。`is` 关键字的一个常见用法是与 `(type)` 显式类型转换一起使用。

`(type)value` 用于显式地转换类型。如果类型转换成功，它将返回该类型的值。如果类型转换不成功，它将抛出异常。为了避免此异常，通常会在 `is` 运算符的沙箱内检查类型。

```
class A {...}
class B : A {...}
A a = new B();
if(a is B)
{
//从类型 A 显式转换为 B
B b = (B)a;
}
列表 2-23.
使用 is 关键字将一个类型与另一个类型匹配
```

**注意**

为了防止任何转换异常，我们使用 `is` 关键字来检查一个类型是否可转换。

### 用户定义的类型转换

C# 允许用户为其自定义类型提供转换定义。其定义方式与运算符重载的定义类似。

用户定义的转换分为两种：

1.  隐式用户定义转换

2.  显式用户定义转换

#### 隐式用户定义转换

用户可以在类型中定义一个隐式转换定义，帮助将其转换为另一种类型。隐式转换会自动发生。

对于隐式转换，需要在类型定义中使用 `implicit` 和 `operator` 关键字定义一个特殊的静态方法。

**语法**

- `returnType` 表示隐式转换将返回哪种数据类型。

- `type t` 表示哪种类型将被隐式转换。

```
class MyClass
{
    public static implicit operator returnType(type t)
    {
        //...
    }
}
```

**代码片段**

```
class Byte
{
    public int bits = 8;
    public static implicit operator int(Byte b)
    {
        return b.bits;
    }
}

class Program
{
    static void Main(string[] args)
    {
        Byte b = new Byte();
        int totalBits = b;
        Console.WriteLine(totalBits);
    }
}
// 输出
```

清单 2-24. 定义隐式类型转换定义

这里，`Byte` `b` 通过返回一个字节中的总位数，隐式转换为 `int`。

#### 显式用户定义转换

用户可以在类型中定义一个显式转换定义，帮助将其转换为另一种类型。将一个类型转换为另一个类型需要强制转换。在显式转换中可能会丢失数据。

对于显式转换，需要在类型定义中使用 `explicit` 和 `operator` 关键字定义一个特殊的静态方法。

**语法**

- `returnType` 表示显式转换将返回哪种数据类型。

- `type t` 表示哪种类型将被显式转换。

```
class MyClass
{
    public static explicit operator returnType(type t)
    {
        //...
    }
}
```

清单 2-25. 定义显式类型转换定义

**代码片段**

```
class Person
{
    public int Age { get; set; }
    public string Name { get; set; }
    public static explicit operator string(Person per)
    {
        return per.Name;
    }
}

class Program
{
    static void Main(string[] args)
    {
        Person per = new Person { Age = 22, Name = "Ali" };
        string name = (string)per;
        Console.WriteLine(name);
    }
}
// 输出
Ali
```

其中 `(string)per;` 通过返回人的 `Name`，将人的数据显式转换为 `string`。

## 总结

- 枚举常量的值可以用整数值覆盖。

- 结构体构造函数必须初始化所有数据成员。

- 引用类型的默认值始终是 `Null`。

- 使用 `struct` 和 `enum` 定义的类型是值类型的例子。

- 使用 `class`、`interface` 和委托定义的类型是引用类型的例子。

- `System.Object` 类型是 C# 层次结构中所有类型的基类。

- 匿名类型必须具有一个或多个只读属性。

- 动态类型对于与 COM、DOM 和动态 API 交互非常有用。

- 当值类型声明为可为空 `?` 时，它可以存储 null。

- 静态类型不能被实例化。

- 静态类型只有静态成员。

- 扩展方法只能定义在静态类内部，用于扩展实例类型的功能。

- 显式类型转换需要特殊的强制转换。

- `as` 运算符用于将一种类型转换为另一种类型。

- 用户可以通过使用 `implicit` 和 `explicit` 关键字配合特殊的静态方法来编写自己的类型转换定义。

## 代码挑战

### 开发温度转换器应用程序

应用程序有两个类：`FahrenheitTemperature` 和 `CelsiusTemperature`。`FahrenheitTemperature` 以华氏度存储温度，`CelsiusTemperature` 以摄氏度存储温度。你需要在两个类中定义转换方法，以隐式地将华氏度转换为摄氏度，反之亦然。

## 练习考试题

### 问题 1

假设你正在开发一个将年龄值保存为整数的应用程序。

```
int age = 22;
```

要求你为 `age` 选择正确的扩展方法定义代码片段。

```
A)
class Extension
{
    public static void ExtensionMethod(int i)
    {
        //...
    }
}
B)
static class Extension
{
    public static void ExtensionMethod(int i)
    {
        //...
    }
}
C)
static class Extension
{
    public static void ExtensionMethod(this int i)
    {
        //...
    }
}
D)
static class Extension
{
    public static void ExtensionMethod(int i)
    {
        //...
    }
}
```

### 问题 2

哪个运算符用于比较类型？

1. `as`

2. `is`

3. `this`

4. `?`

### 问题 3

为 `Person` 类选择定义隐式类型转换的正确代码段。

```
A)
class Person
{
    public string name;
    public int age;
    public static implicit operator this[int i]
    {
        this.age = i;
        return this;
    }
}
B)
class Person
{
    public string name;
    public int age;
    public static implicit operator Person(string n)
    {
        Person person = new Person { age = 0, name = n };
        return person;
    }
}
C)
class Person
{
    public string name;
    public int age;
    public static implicit Person(string n)
    {
        Person person = new Person { age = 0, name = n };
        return person;
    }
}
D)
class Person
{
    public string name;
    public int age;
    public static implicit operator Person(this string n)
    {
        Person person = new Person { age = 0, name = n };
        return person;
    }
}
```

### 问题 4

哪个运算符用于在类型定义内部获取实例数据？

1. `as`

2. `is`

3. `this`

4. `?`

### 问题 5

哪种类型不能被实例化？

1. 枚举类型

2. 静态类型

3. 类类型

4. `System.Object` 类型

### 答案

1. C

2. B

3. B

4. C

5. B