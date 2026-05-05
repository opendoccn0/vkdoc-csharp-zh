# 第 8 章：表达式和运算符

#### 运算符重载示例

```csharp
class LimitedInt Return

{ Required type Keyword Operator

↓ ↓ ↓ ↓

public static LimitedInt operator +(LimitedInt x, double y)

{

LimitedInt li = new LimitedInt();

li.TheValue = x.TheValue + (int)y;

return li;

}

public static LimitedInt operator -(LimitedInt x)

{

// In this strange class, negating a value just sets its value to 0.

LimitedInt li = new LimitedInt();

li.TheValue = 0;

return li;

}
```

#### 运算符重载的限制

并非所有运算符都可以重载，而且可进行的重载类型也有限制。本节后面会描述关于运算符重载限制的重要事项。

只有以下运算符可以重载。该列表中明显缺少赋值运算符。

- **可重载的一元运算符**：`+` `-` `!` `~` `++` `--` `true` `false`
- **可重载的二元运算符**：`+` `-` `*` `/` `%` `&` `|` `^` `<<` `>>` `==` `!=` `>` `<` `>=` `<=`

增量和减量运算符是可重载的。但与预定义版本不同，重载运算符的前置和后置用法没有区别。

你**不能**对运算符重载执行以下操作：

- 创建新运算符
- 改变运算符的语法
- 重新定义运算符对预定义类型的工作方式
- 改变运算符的优先级或结合性

> **注意**：重载的运算符应符合运算符的直观含义。

#### 运算符重载示例

下面的例子展示了为 `LimitedInt` 类重载三个运算符：取负、减法和加法。

```csharp
class LimitedInt {
    const int MaxValue = 100;
    const int MinValue = 0;

    public static LimitedInt operator -(LimitedInt x)
    {
        // In this strange class, negating a value just sets its value to 0.
        LimitedInt li = new LimitedInt();
        li.TheValue = 0;
        return li;
    }

    public static LimitedInt operator -(LimitedInt x, LimitedInt y)
    {
        LimitedInt li = new LimitedInt();
        li.TheValue = x.TheValue - y.TheValue;
        return li;
    }

    public static LimitedInt operator +(LimitedInt x, double y)
    {
        LimitedInt li = new LimitedInt();
        li.TheValue = x.TheValue + (int)y;
        return li;
    }

    private int _TheValue = 0;
    public int TheValue
    {
        get { return _TheValue; }
        set
        {
            if (value < MinValue)
                _TheValue = 0;
            else
                _TheValue = value > MaxValue
                    ? MaxValue
                    : value;
        }
    }
}

class Program {
    static void Main() {
        LimitedInt li1 = new LimitedInt();
        LimitedInt li2 = new LimitedInt();
        LimitedInt li3 = new LimitedInt();

        li1.TheValue = 10; li2.TheValue = 26;
        Console.WriteLine(" li1: {0}, li2: {1}", li1.TheValue, li2.TheValue);
        li3 = -li1;
        Console.WriteLine("-{0} = {1}", li1.TheValue, li3.TheValue);
        li3 = li2 - li1;
        Console.WriteLine(" {0} - {1} = {2}",
            li2.TheValue, li1.TheValue, li3.TheValue);
        li3 = li1 - li2;
        Console.WriteLine(" {0} - {1} = {2}",
            li1.TheValue, li2.TheValue, li3.TheValue);
    }
}
```

这段代码产生以下输出：

```
li1: 10, li2: 26
-10 = 0
26 - 10 = 16
10 - 26 = 0
```

## `typeof` 运算符

`typeof` 运算符返回作为参数的任何类型的 `System.Type` 对象。通过该对象，你可以了解该类型的特征。（对于任何给定类型，只有一个 `System.Type` 对象。）该运算符的特性列在表 8-17 中。

`typeof` 运算符是一元运算符。

**表 8-17.** `typeof` 运算符

| 运算符   | 描述                                      |
|----------|-------------------------------------------|
| `typeof` | 返回给定类型的 `System.Type` 对象。 |

以下是 `typeof` 运算符的语法示例。`Type` 是 `System` 命名空间中的一个类。

```csharp
Type t = typeof(SomeClass)
```

你不能重载 `typeof` 运算符，因为这会破坏 .NET 的类型安全机制。
```


# 第 8 章 - 表达式和运算符

例如，以下代码使用`typeof`运算符获取名为`SomeClass`的类的信息，并打印其公共字段和方法名称。

```csharp
using System.Reflection;

class SomeClass
{
    public int Field1;
    public int Field2;
    public void Method1() { }
    public int Method2() { return 1; }
}

class Program
{
    static void Main()
    {
        Type t = typeof(SomeClass);
        FieldInfo[] fi = t.GetFields();
        MethodInfo[] mi = t.GetMethods();
        foreach (FieldInfo f in fi)
            Console.WriteLine("Field : {0}", f.Name);
        foreach (MethodInfo m in mi)
            Console.WriteLine("Method: {0}", m.Name);
    }
}
```

此代码的输出如下：

Field : Field1
Field : Field2
Method: Method1
Method: Method2
Method: GetType
Method: ToString
Method: Equals
Method: GetHashCode

`typeof`运算符也可通过`GetType`方法调用，该方法适用于每种类型的每个对象。例如，以下代码检索对象类型的名称：

```csharp
class SomeClass
{
    ...
}

class Program
{
    static void Main()
    {
        SomeClass s = new SomeClass();
        Console.WriteLine("Type s: {0}", s.GetType().Name);
    }
}
```

此代码生成以下输出：

Type s: SomeClass

# 第 9 章 - 语句

### 本章主题

- 什么是语句？
- 表达式语句
- 控制流语句
- if 语句
- if...else 语句
- switch 语句
- while 循环
- do 循环
- for 循环
- 跳转语句
- break 语句
- continue 语句
- 标记语句
- goto 语句
- using 语句
- 其他语句

## 什么是语句？

C#中的语句与 C 和 C++中的语句非常相似。本章将介绍 C#`statement`的特征，以及该语言提供的控制流语句。

- `statement`是一种源代码指令，用于描述类型或指示程序执行某个操作。
- 语句主要有三大类别，如下所示：
  - *声明语句*：声明类型或变量的语句
  - *标记语句*：控制可以跳转到的语句
  - *嵌入语句*：执行操作或管理控制流的语句

前面的章节已经介绍过多种声明语句，包括局部变量、类和类成员的声明。本章将介绍嵌入语句，它们不声明类型、变量或实例，而是使用表达式和控制流结构来处理声明语句所声明的对象和变量。

- `simple statement`由一个表达式后跟分号组成。
- `block`是由匹配的花括号括起来的一系列语句。括起来的语句可以包括以下内容：
  - 声明语句
  - 标记语句
  - 嵌入语句
  - 嵌套块

以下代码给出了每种情况的示例：

```csharp
int x = 10; // Simple declaration
int z;      // Simple declaration
{           // Block
    int y = 20; // Simple declaration
    z = x + y;  // Embedded statement
    top: y = 30; // Labeled statement
    ...
    { // Nested block
        ...
    }
}
```

> **注意：** 在语法上，块被视为单个嵌入语句。在任何语法上需要嵌入语句的地方，都可以使用块。

```markdown
空语句仅由一个分号构成。你可以在语言语法要求嵌入语句但程序逻辑无需任何操作的位置使用空语句。

例如，以下代码演示了空语句的用法：

- 代码中的第二行是一个空语句。它之所以必要，是因为在构造的 `if` 部分和 `else` 部分之间必须有一个嵌入语句。
- 第四行是一个简单语句，以分号结尾。

```
if( x < y )
    ; // 空语句
else
    z = a + b; // 简单语句
```

## 表达式语句

上一章探讨了表达式。表达式会返回值，但也可能产生副作用。

- 副作用是指影响程序状态的动作。
- 许多表达式仅为了其副作用而被求值。

你可以在表达式后放置语句终止符（分号），从而将其转换为语句。表达式返回的任何值都会被丢弃。例如，以下代码展示了一个表达式语句。它由赋值表达式（一个赋值运算符和两个操作数）后跟一个分号组成。这完成以下两件事：

- 表达式将运算符右侧的值赋给变量 `x` 引用的内存位置。实际上这很可能是该语句的主要目的，此操作被视为副作用。
- 设置 `x` 的值后，表达式返回 `x` 的新值。但由于没有任何地方接收这个返回值，因此它被忽略。

```
x = 10;
```

求值该表达式的全部原因就是为了实现副作用。

## 控制流语句

`C#` 提供了现代编程语言通用的控制流构造。

- **条件执行** 根据条件决定执行或跳过某段代码。条件执行语句包括：
  - `if`
  - `if...else`
  - `switch`
- **循环构造** 重复执行某段代码多次，重复次数取决于程序的动态状态。循环语句包括：
  - `while`
  - `do`
  - `for`
  - `foreach`
- **跳转语句** 将控制流从一段代码转移到另一段代码中的特定语句。跳转语句包括：
  - `break`
  - `continue`
  - `return`
  - `goto`
  - `throw`

条件执行和循环构造（除了 `foreach`）需要一个测试表达式（或称条件）来确定程序应继续执行的位置。

> **注意：** 与 C 和 C++ 不同，测试表达式必须返回 `bool` 类型的值。在 `C#` 中，数字不具有布尔解释。

### if 语句

`if` 语句实现条件执行。`if` 语句的语法如下所示，并如图 9-1 所示。

- 如果 `TestExpr` 求值为 true，则执行 `Statement`。
- 如果求值为 false，则跳过 `Statement`。
- `TestExpr` 必须求值为 `bool` 类型的值。

```
if( TestExpr )
    Statement
```

**图 9-1.** *if 语句*

以下代码展示了 `if` 语句的示例：

```
// 简单语句
if( x <= 10 )
    z = x - 1; // 单条语句，无需花括号

// 使用代码块
if( x >= 20 )
{
    x = x - 5; // 代码块——需要花括号
    y = x + z;
}

int x = 5;
if( x ) // 错误：测试表达式必须是 bool 类型，不能是 int
{
    ...
}
```

### if...else 语句

`if...else` 语句实现双向分支。`if...else` 语句的语法如下所示，并如图 9-2 所示。

- 如果 `TestExpr` 求值为 true，则执行 `Statement1`。
```


# 第 9 章 ■ 语句

## if...else 语句

• 若计算结果为 false，则执行 `Statement2`。

```
if( *测试表达式* )
    *语句 1*
else
    *语句 2*
```

**图 9-2.** *if...else 语句*

下面是 if...else 语句的一个示例：

```
if( x <= 10 )
    z = x – 1; // 单条语句——无需大括号
else
{ // 多条语句——使用代码块
    x = x – 5;
    y = x + z;
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 215 Monday, November 20, 2006 11:04 AM

**215**

## switch 语句

switch 语句实现多路分支。switch 语句的语法和结构如图 9-3 所示。

• switch 语句包含零个或多个 *switch 节*。
• 每个 *switch 节* 以一个或多个 *switch 标签* 开头。

**图 9-3.** *switch 语句的结构*

switch 标签的形式如下：

```
case *常量表达式* :
```

↑      ↑  
关键字   switch 标签终止符

图 9-3 中的控制流如下：

• 在结构的顶部计算测试表达式 `TestExpr`。
• 如果 `TestExpr` 的值等于第一个 switch 标签中的常量表达式 `ConstExpr1`，则执行该 switch 标签后面的 *语句列表*，直到遇到 break 语句。
• 每个 switch 节必须以 break 语句（或 goto 语句，后文讨论）结束。
• break 语句将执行分支跳转到 switch 语句的末尾。
• default 分支是可选的。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 216 Monday, November 20, 2006 11:04 AM

**216**

图 9-4 展示了 switch 语句的一般控制流。你可以使用 goto 语句或 return 语句修改 switch 语句的控制流。

**图 9-4.** *switch 语句的控制流*

> **注意** 与 C 和 C++ 不同，C# 中每个 switch 节必须以 break 或 return 语句结束。C# 中不允许从一个 switch 节 *贯穿* 到下一个 switch 节。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 217 Monday, November 20, 2006 11:04 AM

**217**

## switch 示例

以下代码执行 switch 语句五次，`x` 的值从 1 到 5。从输出可以看出每次循环执行了哪个 case 节。

```
for( int x=1; x<6; x++ )
{
    switch( x ) // 计算变量 x 的值。
    {
        case 2: // 如果 x 等于 2
            Console.WriteLine("x is {0} -- In Case 2", x);
            break; // 跳转到 switch 末尾。
        case 5: // 如果 x 等于 5
            Console.WriteLine("x is {0} -- In Case 5", x);
            break; // 跳转到 switch 末尾。
        default:
            // 如果 x 既不是 2 也不是 5
            Console.WriteLine("x is {0} -- In Default case", x);
            break;
            // 跳转到 switch 末尾。
    }
}
```

上述代码的输出如下：

```
x is 1 -- In Default case
x is 2 -- In Case 2
x is 3 -- In Default case
x is 4 -- In Default case
x is 5 -- In Case 5
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 218 Monday, November 20, 2006 11:04 AM

**218**

## 关于 switch 语句的更多内容

switch 语句可以有任意数量的 switch 节，包括零个。default 节不是必需的，如下例所示。不过，通常认为包含 default 节是好的实践，因为它可以捕获潜在错误。

例如，下面代码中的 switch 语句没有 default 分支。switch 语句位于 for 循环内，循环执行该语句五次，`x` 的值从 1 开始到 5 结束。

```
for( int x=1; x<6; x++ )
{
    switch( x )
    {
        case 5:
            Console.WriteLine("x is {0} -- In Case 5", x);
            break;
    }
}
```

这段代码的输出如下：

```
x is 5 -- In Case 5
```

以下代码 *仅* 包含 default 分支：

```
for( int x=1; x<4; x++ )
{
    switch( x )
    {
        default:
            Console.WriteLine("x is {0} -- In Default case", x);
            break;
    }
}
```

这段代码产生以下输出：

```
x is 1 -- In Default case
x is 2 -- In Default case
```


# 第 9 章 语句

## switch 标签

在 switch 标签中，关键字 `case` 后面的表达式：

- 必须是常量表达式，因此必须能够在*编译*时由编译器完全求值。
- 必须与测试表达式的类型相同。

例如，图 9-5 展示了三个示例 switch 语句。

**图 9-5.** *包含不同类型 switch 标签的 switch 语句*

尽管 C# 不允许从一个 switch 段直通到另一个 switch 段，但：

- 可以为任意 switch 段附加多个 switch 标签。
- 在与某个 `case` 关联的语句列表之后，且在下一条 switch 标签之前，必须有一个 `break` 或 `goto` 语句，除非这些 switch 标签之间*没有任何可执行语句*。

例如，在下面的代码中，前三个 switch 标签之间没有可执行语句，因此它们依次放置是完全没有问题的。然而，在 case 5 和 case 6 之间有一条可执行语句，因此它们之间必须有一个 `break` 或 `goto` 语句。

```csharp
switch( x )
{
    case 1:  // 可以
    case 2:
    case 3:
        ... // 如果 x 等于 1、2 或 3，则执行此代码
        break;
    case 5:
        y = x + 1;
    case 6:  // 不可以，因为没有 break
        ...
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### while 循环

`while` 循环是一种简单的循环结构，其测试表达式在循环顶部执行。`while` 循环的语法如下所示，并在图 9-6 中说明。

- 首先，计算 `TestExpr`。
- 如果 `TestExpr` 计算结果为 false，则继续执行 `while` 循环之后的代码。
- 否则，当 `TestExpr` 计算结果为 true 时，执行 `Statement`，然后再次计算 `TestExpr`。每次 `TestExpr` 计算结果为 true，就会再次执行 `Statement`。当 `TestExpr` 计算结果为 false 时，循环结束。

```
while( TestExpr )
    Statement
```

**图 9-6.** *while 循环*

下面的代码展示了一个 `while` 循环的示例，其中测试表达式变量的初始值为 3，每次迭代递减。当变量值变为 0 时，循环退出。

```csharp
int x = 3;
while( x > 0 )
{
    Console.WriteLine("x: {0}", x);
    x--;
}
Console.WriteLine("Out of loop");
```

该代码的输出如下：

```
x: 3
x: 2
x: 1
Out of loop
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### do 循环

`do` 循环是一种简单的循环结构，其测试表达式在循环底部执行。`do` 循环的语法如下所示，并在图 9-7 中说明。

- 首先，执行 `Statement`。
- 然后计算 `TestExpr`。
- 如果 `TestExpr` 返回 true，则再次执行 `Statement`。
- 每次 `TestExpr` 返回 true，就会再次执行 `Statement`。
- 当 `TestExpr` 返回 false 时，控制权转移到循环结构结束之后的语句。

```
do
    Statement
while( TestExpr );  // do 循环结束
```

**图 9-7.** *do 循环*

`do` 循环具有几个区别于其他控制流结构的特性，如下：

- 循环体 `Statement` 至少会执行一次，即使 `TestExpr` 最初为 false。
- 测试表达式的右括号后面必须加分号。

下面的代码展示了一个 `do` 循环的示例：

```csharp
int x = 0;
do
    Console.WriteLine("x is {0}", x++);
while (x < 3);   // 必需的分号
```

该代码产生以下输出：

```
x is 0
x is 1
x is 2
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### for 循环

# `for` 循环

`for` 循环结构会在每次循环顶部的测试表达式求值为 `true` 时执行循环体。`for` 循环的语法如下所示，并在图 9-8 中加以说明。

- 在 `for` 循环开始时，`Initializer`（初始化表达式）执行一次。
- 然后对 `TestExpr`（测试表达式）求值。
- 如果返回 `true`，则执行 `Statement`（语句），随后执行 `Iterator`（迭代表达式）。
- 之后控制权返回循环顶部，再次对 `TestExpr` 求值。
- 只要 `TestExpr` 返回 `true`，就会重复执行 `Statement` 及其后的 `Iterator`。
- 一旦 `TestExpr` 返回 `false`，则继续执行 `Statement` 之后的语句。

以分号分隔

↓ ↓

`for( Initializer ; TestExpr ; Iterator ) Statement`

`Initializer`、`TestExpr` 和 `Iterator` 都是可选的，它们的位置可以留空。

- 分号是必需的。
- 如果 `TestExpr` 的位置留空，则测试*被假定为返回* `true`。因此，若要避免程序进入无限循环，必须通过其他方式退出语句。

**图 9-8.** *`for` 循环*

图 9-8 展示了 `for` 语句中的控制流。关于其组成部分，你还应了解以下内容：

- `Initializer` 仅在 `for` 构造的任何其他部分之前执行一次，通常用于声明并初始化循环中使用的局部值。
- `TestExpr` 用于判断应执行还是跳过 `Statement`，其求值结果必须为 `bool` 类型。
- `Iterator` 在 `Statement` 执行后立即执行，然后才返回循环顶部对 `TestExpr` 求值。

例如，在下面的代码中：

- 首先，初始化器（`int i = 0`）定义了一个名为 `i` 的变量，并将其初始值设为 `0`。
- 然后对条件（`i < 3`）求值。如果为 `true`，则执行循环体。
- 在循环底部，所有循环语句执行完毕后，执行迭代器语句——本例中是递增 `i` 的值。

```csharp
// 此 for 循环的循环体将执行三次。
for (int i = 0; i < 3; i++)
    Console.WriteLine("Inside loop. i: {0}", i);
Console.WriteLine("Out of Loop");
```

这段代码的输出如下：

```
Inside loop. i: 0
Inside loop. i: 1
Inside loop. i: 2
Out of Loop
```

### `for` 语句中变量的作用域

在初始化器中声明的任何变量*仅在 `for` 语句内部可见*。

- 这与 C 和 C++ 不同。
- 以下示例说明了这一点：

```
声明时需要指定类型
↓
for (int i = 0; i < 10; i++)   // 变量 i 在此处及语句内部可见
    Statement;                  // 在语句内部也可见
// 在语句之后，i 不再存在

因为之前的变量已失效，需要再次指定类型
↓
for (int i = 0; i < 10; i++)   // 此处需要定义一个新的变量 i
    Statement;                  // 因为之前的 i 已经失效
```

在循环体内声明的局部变量仅在循环内部可见。

> **注意：** 与 C 和 C++ 不同，在初始化器中声明的变量的作用域仅限于循环本身的生命周期。

### 初始化器和迭代器中的多个表达式

初始化器和迭代器都可以包含多个表达式，只要它们之间用逗号分隔即可。

例如，以下代码在初始化器中包含两个变量声明，在迭代器中包含两个表达式：

```csharp
static void Main()
{
    const int MaxI = 5;
    for (int i = 0, j = 10; i < MaxI; i++, j += 10)
    {
        Console.WriteLine("{0}, {1}", i, j);
    }
}
```


# 第 9 章 ■ 语句

### 跳转语句

当控制流到达 *跳转语句* 时，程序执行会无条件转移到程序的另一部分。跳转语句包括以下几种：

- `break`
- `continue`
- `return`
- `goto`
- `throw`

本章介绍前四种语句。`throw` 语句将在第 11 章中讨论。

#### break 语句

你在本章前面已经见过 `break` 语句——在 `switch` 语句中使用。但它也可以用在以下语句类型中：

- `for`
- `foreach`
- `while`
- `do`
- `switch`

在这些语句之一的正文中，`break` 会导致执行退出 *最内层的封闭语句*。

例如，下面的 `while` 循环如果仅依赖其测试表达式（始终为 true）的话，将是一个无限循环。但实际上，循环执行三次后，会遇到 `break` 语句并退出循环。

```csharp
int x = 0;

while( true )
{
    x++;
    if( x >= 3 )
        break;
}
```

#### continue 语句

`continue` 语句使程序执行转到以下类型的 *最内层封闭循环* 的 *顶部*：

- `while`
- `do`
- `for`
- `foreach`

例如，下面的 `for` 循环会执行五次。在前三次迭代中，它会遇到 `continue` 语句，并直接回到循环顶部，跳过了循环底部的 `WriteLine` 语句。只有在最后两次迭代中，执行才会到达 `WriteLine` 语句。

```csharp
for( int x=0; x<5; x++ ) // 执行循环五次
{
    if( x < 3 ) // 前三次
        continue; // 直接回到循环顶部。

    // 只有当 x 为 3 或更大时，才会执行到这一行。
    Console.WriteLine("Value of x is {0}", x);
}
```

这段代码的输出如下：

```
Value of x is 3
Value of x is 4
```

以下代码展示了 `while` 循环中 `continue` 语句的示例。这段代码的输出与前面 `for` 循环示例相同。

```csharp
int x = 0;

while( x < 5 )
{
    if( x < 3 )
    {
        x++;
        continue; // 回到循环顶部
    }

    // 只有当 x 为 3 或更大时，才会执行到这一行。
    Console.WriteLine("Value of x is {0}", x);
    x++;
}
```

#### 标记语句

*标记语句* 由一个标识符、后跟一个冒号、再后跟一条语句组成。其形式如下：

`标识符`：`语句`

标记语句的执行与没有标签、只有 `语句` 部分时完全相同。

- 为语句添加标签，允许从代码的其他部分将控制权转移到该语句。
- 标记语句只允许出现在块内部。

## 标签

标签拥有自己的声明空间，因此标记语句中的标识符可以是任何有效的标识符——包括那些可能在重叠作用域中声明的标识符，例如局部变量或参数名。

例如，以下代码展示了使用与局部变量同名的标签的有效用法：

```csharp
{
    int xyz = 0; // 变量 xyz
    ...
    xyz: Console.WriteLine("No problem."); // 标签 xyz
}
```

但也有一些限制。标识符不能是：

- 与另一个重叠作用域中的标签标识符相同
- 关键字

## 标记语句的作用域

标记语句无法从声明它们的块 *外部* 被看到（或访问）。

标记语句的作用域是：

- 声明它的块
- 嵌套在该块内部的任何块



例如，图 9-9 左侧的代码包含几个嵌套块，其作用域已标记。程序的作用域 B 中声明了两个带标签的语句：`increment` 和 `end`。

- 图右侧的阴影部分展示了这些带标签语句的作用域所覆盖的代码区域。
- 作用域 B 及其内部所有嵌套块中的代码，都能看到并访问这些带标签的语句。
- 任何内部作用域中的代码都可以*向外*跳转到这些带标签的语句。
- 外部的代码（此处为作用域 A）*不能跳入*带有标签语句的块。

**图 9-9.** *标签的作用域包含嵌套块。*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## `goto` 语句

`goto` 语句无条件地将控制权转移给一个*带标签的语句*。其一般形式如下，其中 *Identifier* 是带标签语句的标识符：

`goto Identifier ;`

例如，下面的代码展示了 `goto` 语句的简单用法：

```
bool ThingsAreFine;
while (true)
{
    ThingsAreFine = MonitorNuclearReactor();
    if (ThingsAreFine)
        Console.WriteLine("Things are fine.");
    else
        goto NotSoGood;
}
NotSoGood: Console.WriteLine("We have a problem.");
```

`goto` 语句必须*位于*带标签语句的作用域之内。

- `goto` 语句可以跳转到其自身块内的任何带标签语句，或者*向外*跳转到包含它的任何块。
- `goto` 语句不能*跳入*其自身块内部的任何嵌套块。

> **警告** 强烈不建议使用 `goto` 语句，因为它可能导致代码结构混乱、难以调试和维护。Edsger Dijkstra 于 1968 年写给《ACM 通讯》的题为“Go To Statement Considered Harmful”的信件，是计算机科学史上的一个重要节点；这是最早公开发表描述 `goto` 语句弊端的文章之一。

### `switch` 语句中的 `goto` 语句

还有另外两种形式的 `goto` 语句，用于 `switch` 语句内部。这些 `goto` 语句将控制权转移到 `switch` 语句中对应名称的开关标签。

`goto case ConstantExpression;`

`goto default;`

## `using` 语句

某些类型的对象必须能够清理并释放它们所持有的非托管资源，这一点至关重要。`using` 语句用于简化这一过程，并确保这些资源被正确释放。

*资源* 是实现了 `System.IDisposable` 接口的类或结构体。接口将在第 17 章详细讲解——简而言之，接口是一组未实现的函数成员，类和结构体可以选择实现它们。`IDisposable` 接口包含一个名为 `Dispose` 的单一方法。

使用资源的阶段如图 9-10 所示，包括以下步骤：

- 分配资源
- 使用资源
- 释放资源

如果在使用资源的代码部分发生意外的运行时错误，那么释放资源的代码可能不会被执行。

**图 9-10.** *使用资源的组成部分*

> **注意** `using` 语句与 `using` 指令不同。`using` 指令将在第 10 章讲解。

### 打包资源的使用

`using` 语句通过整洁地打包资源的使用，有助于减少意外运行时错误的潜在问题。

`using` 语句有两种形式。第一种形式如下，如图 9-11 所示。

- 括号之间的代码用于分配资源。
- *语句* 是使用资源的代码。

[www.it-ebooks.info](http://www.it-ebooks.info/)


# 第 9 章：语句

`using` 语句*隐式生成*用于释放资源的代码。

```
using ( 资源类型 标识符 = 表达式 ) 语句
```

↑ ↑

分配资源 使用资源

意外的运行时错误称为*异常*，将在第 11 章中介绍。处理异常可能性的标准方法是将可能引发异常的代码放在 `try` 块中，而将无论是否发生异常都*必须*执行的代码放在 `finally` 块中。

这种形式的 `using` 语句正是这样做的。它执行以下操作：

- 分配资源
- 将`语句`放入 `try` 块
- 创建对资源 `Dispose` 方法的调用，并将其放入 `finally` 块。

**图 9-11.** *`using` 语句的效果*

## `using` 语句示例

以下代码两次使用了 `using` 语句——一次用于名为 `TextWriter` 的类，另一次用于名为 `TextReader` 的类，两者均来自 `System.IO` 命名空间。这两个类都实现了 `IDisposable` 接口，这是 `using` 语句所要求的。

- `TextWriter` 资源打开一个文本文件用于写入，并向文件写入一行。
- `TextReader` 资源随后打开同一个文本文件，逐行读取并显示内容。
- 在这两种情况下，`using` 语句都确保调用了对象的 `Dispose` 方法。
- 另请注意 `Main` 中的 using 语句与前两行中的 using 指令之间的区别。

```csharp
using System; // using 指令；不是 using 语句
using System.IO; // using 指令；不是 using 语句
namespace UsingStatement
{
    class Program
    {
        static void Main()
        {
            // using 语句
            using (TextWriter tw = File.CreateText("Lincoln.txt"))
            {
                tw.WriteLine("Four score and seven years ago, ...");
            }
            // using 语句
            using (TextReader tr = File.OpenText("Lincoln.txt"))
            {
                string InputString;
                while (null != (InputString = tr.ReadLine()))
                    Console.WriteLine(InputString);
            }
        }
    }
}
```

此代码产生以下输出：

```
Four score and seven years ago, ...
```

## 多个资源与嵌套

`using` 语句还可以用于多个相同类型的资源，资源声明之间用逗号分隔。语法如下：

只有一种类型

↓ ↓ ↓

```
using ( 资源类型 Id1 = 表达式 1, Id2 = 表达式 2, ... ) 嵌入语句
```

例如，在以下代码中，每个 `using` 语句分配并使用了两个资源。

```csharp
static void Main()
{
    using (TextWriter tw1 = File.CreateText("Lincoln.txt"), tw2 = File.CreateText("Franklin.txt"))
    {
        tw1.WriteLine("Four score and seven years ago, ...");
        tw2.WriteLine("Early to bed; Early to rise ...");
    }
    using (TextReader tr1 = File.OpenText("Lincoln.txt"), tr2 = File.OpenText("Franklin.txt"))
    {
        string InputString;
        while (null != (InputString = tr1.ReadLine()))
            Console.WriteLine(InputString);
        while (null != (InputString = tr2.ReadLine()))
            Console.WriteLine(InputString);
    }
}
```

`using` 语句的另一个特性是它们可以嵌套。例如，在以下代码中，有两处需要注意——除了 `using` 语句的嵌套之外，还要注意第二个 `using` 语句不必使用代码块，因为它仅包含一条简单的语句。

```csharp
using (TextWriter tw1 = File.CreateText("Lincoln.txt"))
{
    tw1.WriteLine("Four score and seven years ago, ...");
    using (TextWriter tw2 = File.CreateText("Franklin.txt")) // 嵌套
        tw2.WriteLine("Early to bed; Early to rise ..."); // 单条语句
}
```

## `using` 语句的另一种形式

`using` 语句的另一种形式如下：

关键字 资源 使用资源

↓ ↓ ↓


# 第 9 章 ■ 语句

`using ( Expression ) EmbeddedStatement`

在这种形式中，资源在 using 语句之前声明。

```
TextWriter tw = File.CreateText("Lincoln.txt"); // Resource declared using ( tw ) // using statement tw.WriteLine("Four score and seven years ago, ...");
```

虽然这种形式仍能确保在使用资源后始终调用 `Dispose` 方法，但它无法防止你在 `using` 语句已释放资源后尝试使用该资源。因此，它提供的保护较少，不推荐使用。图 9-12 展示了这种形式。

**图 9-12.** 资源在 using 语句之前声明

## 其他语句

还有其他语句与语言的特定功能相关。这些语句将在介绍这些功能的章节中讨论。表 9-1 列出了其他章节中介绍的语句。

**表 9-1.** 其他章节中介绍的语句

| 语句 | 描述 | 相关章节 |
|-----------|-------------|------------------|
| `checked`, `unchecked` | 这些语句控制溢出检查上下文。 | 第 18 章 |
| `foreach` | 该语句遍历集合中的每个成员。 | 第 20 章 |
| `try`, `throw` | 这些语句与异常相关。 | 第 11 章 |
| `return` | 该语句将控制权返回给调用函数成员，并且可以返回值。 | 第 5 章 |
| `yield` | 该语句与迭代器一起使用。 | 第 20 章 |

# 第 10 章 ■ 命名空间和程序集

### 引用其他程序集

在第 1 章中，你从高层视角了解了编译过程。你看到编译器接受源代码文件并生成一个名为*程序集*的输出文件。在本章中，你将更深入地了解程序集及其生成和部署方式。你还将了解命名空间如何帮助组织类型。

到目前为止，你所看到的所有程序大多声明并使用了它们自己的类。然而，在许多项目中，你需要使用其他程序集中的类或类型。

这些其他程序集可能来自 BCL、第三方供应商，或者是你自己创建的。它们被称为*类库*，其程序集文件的名称通常以.dll 扩展名结尾，而不是.exe。

例如，假设你想创建一个包含可供其他程序集使用的类和类型的类库。下面示例显示了一个简单库的源代码，它包含在一个名为`SuperLib.cs`的文件中。该库包含一个名为`SquareWidget`的公共类。图 10-1 演示了 DLL 的生成过程。

```csharp
public class SquareWidget
{
    public double SideLength = 0;
    public double Area
    {
        get { return SideLength * SideLength; }
    }
}
```

**图 10-1.** SuperLib 源代码及生成的程序集

再假设你正在编写一个名为`MyWidgets`的程序，并且你想使用`SquareWidget`类。该程序的代码位于一个名为`MyWidgets.cs`的文件中，如下示例所示。该代码简单地创建了一个`SquareWidget`类型的对象，并使用了该对象的成员。

```csharp
using System;
```


## 第 10 章：命名空间与程序集

```csharp
class WidgetsProgram
{
    static void Main( )
    {
        SquareWidget sq = new SquareWidget(); // 来自类库。
        ↑
        未在此程序集中声明
        sq.SideLength = 5.0; // 设置边长。
        Console.WriteLine(sq.Area); // 输出面积。
    } ↑
} 未在此程序集中声明
```

请注意，代码中并未声明 `SquareWidget` 类，而是使用了 `SuperLib` 中定义的类。然而，在编译 `MyWidgets` 程序时，编译器必须知晓代码引用了 `SuperLib` 程序集，这样才能获取 `SquareWidget` 类的相关信息。

为此，你需要通过提供程序集的名称和位置来向编译器添加对该程序集的*引用*。

在 Visual Studio 中，可以通过以下方式向项目添加引用：

• 打开解决方案资源管理器，找到项目名称下的“引用”文件夹。该文件夹包含项目所用程序集的列表。
• 右键单击“引用”文件夹，选择“添加引用”。此时会出现五个选项卡页面，供你以不同方式查找类库。
• 对于我们的程序，选择“浏览”选项卡，浏览到 DLL 文件并选中它。
• 单击“确定”按钮，引用即被添加到项目中。

添加引用后，就可以编译 `MyWidgets` 了。完整的编译过程如图 10-2 所示。

**图 10-2.** *引用另一个程序集*

### mscorlib 库

到目前为止，本书几乎每个示例中都用到了一个类库，它包含了 `Console` 类。`Console` 类定义在名为 `mscorlib` 的程序集中，对应的文件是 `mscorlib.dll`。然而，你不会在“引用”文件夹中找到这个程序集。`mscorlib` 程序集包含了 C# 类型以及大多数 .NET 语言的基本类型定义。编译任何 C# 程序时都必须引用它，因此 Visual Studio 不会在“引用”文件夹中显示它。

考虑到 `mscorlib` 后，`MyWidgets` 的编译过程更接近于图 10-3 所示的表示。之后，我将默认使用 `mscorlib` 程序集，不再重复表示。

**图 10-3.** *引用类库*

现在假设你的程序一直正常使用 `SquareWidget` 类，但你想扩展它的功能，以便使用定义在另一个名为 `UltraLib` 的程序集中的 `CircleWidget` 类。`MyWidgets` 的源代码现在如下所示。它创建了一个定义在 `SuperLib` 中的 `SquareWidget` 对象，以及一个定义在 `UltraLib` 中的 `CircleWidget` 对象。

```csharp
class WidgetsProgram
{
    static void Main( )
    {
        SquareWidget sq = new SquareWidget(); // 来自 SuperLib
        ...
        CircleWidget circle = new CircleWidget(); // 来自 UltraLib
        ...
    }
}
```

类库 `UltraLib` 的源代码如以下示例所示。请注意，除了 `CircleWidget` 类，和 `SuperLib` 库一样，它也声明了一个名为 `SquareWidget` 的类。你可以将 `UltraLib` 编译成 DLL，并将其添加到 `MyWidgets` 项目的引用列表中。

```csharp
public class SquareWidget
{
    ...
}
public class CircleWidget
{
    public double Radius = 0;
    public double Area
    {
        get { ... }
    }
}
```

然而，当你尝试编译 `MyWidgets` 程序时，编译器会产生一条错误消息，因为它不知道要实例化哪个版本的 `SquareWidget` 类。这种*名称冲突*如图 10-4 所示。

**图 10-4.** *由于程序集 SuperLib 和 UltraLib 都包含名为 SquareWidget 的类的声明，编译器不知道要实例化哪一个。*

### 命名空间

在 `MyWidgets` 示例中，由于你拥有源代码，只需更改 `SuperLib` 源代码或 `UltraLib` 源代码中 `SquareWidget` 类的名称即可解决名称冲突。但是，如果这些库是由不同的公司开发的，而你却没有源代码，该怎么办？假设 `SuperLib` 是由一家名为 MyCorp 的公司生产的，而 `UltraLib` 是由 ABCCorp 公司生产的。在这种情况下，如果存在任何冲突的类或类型，你将无法同时使用它们。

可以想见，当你的开发机器中包含来自数十家不同公司的程序集时，类名很可能会有一定程度的重复。如果仅仅因为两个程序集恰好有共同的类型名，你就不能在同一个程序中使用它们，那将是非常遗憾的。*命名空间*功能可以帮助你避免这个问题。

命名空间将一组类型聚集在一起，并为它们指定一个名称，称为*命名空间名称*。命名空间名称应能描述其内容，并且与其他命名空间名称有所区别。

下面展示了声明命名空间的语法。在大括号之间声明的所有类和其他类型的名称都是该命名空间的*成员*。

```csharp
namespace SimpleNamespace
{
    TypeDeclarations
}
```

现在假设 MyCorp 的程序员修改了源代码，如下例所示。现在，它包含了一个包围类声明的命名空间。请注意命名空间名称的两个有趣之处：

• 公司名称位于命名空间名称的开头。
• 命名空间可以包含句点。

```csharp
namespace MyCorp.SuperLib
{
    public class SquareWidget
    {
        public double SideLength = 0;
        public double Area
        {
            get { return SideLength * SideLength; }
        }
    }
}
```

当 MyCorp 公司向你提供新的更新程序集时，你可以像下面这样修改 `MyWidgets` 程序来使用它。请注意，不再仅仅使用类名（因为它在两个类库之间会产生歧义），而是在类名前加上命名空间名称，并用句点分隔两者。这个包含命名空间名称和类名的完整字符串称为*完全限定名*。

```csharp
class WidgetsProgram {
    static void Main( )
    {
        MyCorp.SuperLib.SquareWidget sq = new MyCorp.SuperLib.SquareWidget();
        CircleWidget circle = new CircleWidget();
        ...
    }
}
```

现在，你已在代码中明确指定了 `SquareWidget` 的 `SuperLib` 版本，编译器将不再无法区分这两个类。完全限定名输入起来有点长，但至少你现在可以同时使用两个库了。本章稍后，你将使用 `using 别名` 指令来解决重复输入完全限定名的麻烦。

如果 `UltraLib` 程序集也被其生产公司 ABCCorp 更新，加上了命名空间，那么编译过程将如图 10-5 所示。

**图 10-5.** *带有命名空间的类库*

### 命名空间名称


如你所见，命名空间的名称可以包含创建该程序集的公司名称。该名称还有助于让程序员快速了解命名空间中定义的类型种类。

关于命名空间名称的一些要点如下：

- 命名空间名称可以是任何有效的标识符。
- 命名空间名称可以包含句点字符，用于将类型组织成层次结构。

例如，以下是一些 .NET BCL 命名空间的名称：

- `System`
- `System.IO`
- `System.Data`
- `Microsoft.CSharp`
- `System.Drawing`
- `Microsoft.VisualBasic`
- `System.Drawing.Drawing2D`
- `Microsoft.VisualBasic.IO`

### 命名空间命名指南建议：

- 命名空间名称以公司名称开头。
- 公司名称后跟技术名称。
- 不要使用与类或类型相同的名称来命名命名空间。

例如，Acme Widget 公司的软件开发部门在以下三个命名空间中开发软件，如下代码所示：

- `AcmeWidgets.SuperWidget`
- `AcmeWidgets.Media`
- `AcmeWidgets.Games`

```
namespace AcmeWidgets.SuperWidget.SPDComponent
{
    class SPDBase ...
    ...
}
```

## 更多关于命名空间的内容

关于命名空间，还有几个重要的点你需要了解：

- 命名空间中的每个类型名称必须与其他所有类型名称不同。
- 命名空间中的类型称为该命名空间的*成员*。
- 一个源文件可以包含任意数量的命名空间声明，可以是顺序的或嵌套的。

图 10-6 左侧显示了一个源文件，它顺序声明了两个命名空间，每个命名空间中包含多个类型。请注意，尽管这些命名空间中包含几个共同的类名，但它们通过命名空间名称来区分，如图右侧的程序集所示。

**图 10-6.** *源文件中的多个命名空间*

.NET Framework BCL 提供了数千个已定义的类和类型，供你在构建程序时选择使用。为了帮助组织这些可用的功能数组，相关功能的类型被声明在同一个命名空间中。BCL 使用 100 多个命名空间来组织其类型。

### 跨文件的命名空间

命名空间不是封闭的。这意味着你可以通过在源文件后面或另一个源文件中再次声明它，来向其添加更多类型声明。

例如，图 10-7 显示了三个类的声明，它们都在同一个命名空间中，但声明在不同的源文件中。这些源文件可以编译成一个程序集（如图 10-7 所示），也可以编译成单独的程序集（如图 10-8 所示）。

**图 10-7.** *命名空间可以跨源文件分布并编译到单个程序集中。*

**图 10-8.** *命名空间可以跨源文件分布并编译到单独的程序集中。*

### 嵌套命名空间

一个命名空间可以是另一个命名空间的成员。该成员称为*嵌套命名空间*。嵌套命名空间允许你创建类型的概念层次结构。

嵌套命名空间是外部命名空间的成员。但是，嵌套命名空间的成员不是外部命名空间的成员。也就是说，外部命名空间的成员不能自动“看到”嵌套命名空间的成员。

声明嵌套命名空间有两种方式：

- *文本嵌套*：你可以将嵌套命名空间的声明放在外部命名空间的声明体内来创建嵌套命名空间。这如图 10-9 左侧所示。


## 第 10 章：命名空间和程序集

在本示例中，命名空间 `OtherNS` 嵌套在命名空间 `MyNamespace` 中。

- *分开声明*：你也可以为嵌套命名空间创建单独的声明，但必须在声明中使用其完全限定名称。图 10-9 右侧演示了这一点。注意，在嵌套命名空间 `OtherNS` 的声明中，使用了完全限定名称 `MyNamespace.OtherNS`。

**图 10-9.** *声明嵌套命名空间的两种形式是等效的。*

图 10-9 所示的两种嵌套命名空间声明形式会生成相同的程序集，如图 10-10 所示。该图显示了在文件 `SomeLib.cs` 中声明的两个类及其完全限定名称。

**图 10-10.** *嵌套命名空间结构*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### using 指令

完全限定名称可能很长，在代码中随处使用会变得相当繁琐。不过，有两个编译器指令可以让你避免使用完全限定名称——*using namespace 指令*和*using alias 指令*。

关于 using 指令有两个重要要点：

- 必须将它们放在源文件的顶部，*在任何类型声明之前*。
- 它们适用于当前源文件中的所有命名空间。

#### using namespace 指令

在前面的 `MyWidgets` 示例中，你看到可以通过完全限定名称来指定一个类。通过在源文件顶部放置 *using namespace* 指令，可以避免使用长名称。

`using namespace` 指令指示编译器你将使用来自某些特定命名空间的类。然后你就可以使用简单的类名，而无需使用完全限定名称。

当编译器遇到一个不在当前命名空间中的名称时，它会检查 `using namespace` 指令中给出的命名空间列表，并将未知名称附加到列表中的第一个命名空间后面。如果生成的完全限定名称与该程序集或引用程序集中的某个类匹配，编译器就使用该类。如果不匹配，则尝试列表中的下一个命名空间。

`using namespace` 指令由关键字 `using` 后跟一个命名空间标识符组成。

```
using System ;
```

我在书中一直使用的一个方法是 `WriteLine` 方法，它是 `System` 命名空间中 `Console` 类的一个成员。通过在代码顶部使用 `using namespace` 指令，我略微简化了工作，而不是在代码中到处使用其完全限定名称。

例如，下面的代码在第一行使用 `using namespace` 指令声明代码使用了 `System` 命名空间中的类或其他类型。

```
using System; // using namespace 指令

...

System.Console.WriteLine("This is text 1"); // 使用完全限定名称。
Console.WriteLine("This is text 2");       // 使用指令。
```

#### using alias 指令

*using alias 指令*允许你为以下任意一项指定别名：

- 一个命名空间
- 命名空间中的某个类型

例如，下面的代码演示了两个 `using alias` 指令的使用。第一个指令指示编译器标识符 `Syst` 是命名空间 `System` 的别名。第二个指令指出标识符 `SC` 是类 `System.Console` 的别名。

```
using Syst = System;
using SC = System.Console;
```

下面的代码使用了这些别名。`Main` 中的所有三行代码都调用了 `System.Console.WriteLine` 方法。

- `Main` 中的第一个语句使用了*命名空间* `System` 的别名。
- 第二个语句使用了方法的*完全限定名称*。
- 第三个语句使用了类 `Console` 的别名。

```
using Syst = System;      // using alias 指令
using SC = System.Console; // using alias 指令

namespace MyNamespace
{
    class SomeClass
    {
        static void Main()
        {
            Syst.Console.WriteLine("使用命名空间别名。");
            System.Console.WriteLine("使用完全限定名称。");
            SC.WriteLine("使用类型别名");
        }
    }
}
```

### 程序集的结构

如第 1 章所述，程序集不包含本机机器码，而是包含公共中间语言（CIL）代码。它还包含了即时（JIT）编译器在运行时将 CIL 转换为本机代码所需的一切，包括它所引用的其他程序集的引用。程序集的文件扩展名通常是 `.exe` 或 `.dll`。

大多数程序集由单个文件组成。图 10-11 展示了程序集的四个主要部分。

- 程序集*清单*包含以下内容：
  - 程序集名称的组成部分
  - 组成程序集的文件列表
  - 程序集中内容位置的映射
  - 关于所引用的其他程序集的信息
- *类型元数据*部分包含程序集中定义的所有类型的信息。这些信息包含了关于每个类型需要知道的一切。
- *CIL* 部分包含程序集的所有中间代码。
- *资源*部分是可选的，可包含图形或语言资源。

**图 10-11.** *单文件程序集的结构*

[www.it-ebooks.info](http://www.it-ebooks.info/)

尽管大多数程序集由单个文件组成，但有些包含更多文件。对于具有多个模块的程序集，其中一个文件是*主模块*，其余是*辅助模块*。

- 主模块包含程序集的清单以及对辅助模块的引用。
- 辅助模块的文件名以 `.netmodule` 扩展名结尾。
- 多文件程序集被视为一个单元。它们一起部署、一起进行版本控制。

图 10-12 展示了一个带有辅助模块的多文件程序集。

**图 10-12.** *多文件程序集*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 程序集的标识

在.NET Framework 中，程序集的文件名不如在其他操作系统和环境中那么重要。更重要的是程序集的*标识*。

程序集的标识包含四个组成部分，这些部分共同应能唯一标识它。这四个组成部分如下：

- *简单名称*：这仅仅是不带文件扩展名的文件名。每个程序集都有一个简单名称。它也被称为*程序集名称*或*友好名称*。
- *版本号*：由四个以句点分隔的整数组成的字符串，形式为 `主版本.次版本.生成号.修订号`。例如：`2.0.35.9`。
- *区域性信息*：一个由 2 到 5 个字符组成的字符串，表示一种语言，或者一种语言与国家/地区。例如，美国使用的英语的区域性名称为 `en-US`。德国使用的德语为 `de-DE`。
- *公钥*：这个 128 字节的字符串对于生产该程序集的公司应该是唯一的。


公钥是公钥/私钥对的一部分，这一对密钥由两个非常大的、经过特殊选定的数字组成，可用于创建安全的数字签名。顾名思义，公钥可以公开。私钥必须由所有者妥善保管。公钥是程序集标识的一部分。本章稍后将介绍私钥的用法。

程序集名称的各个组成部分嵌入在程序集的清单中。图 10-13 展示了清单的这一部分。

**图 10-13.** *清单中程序集标识的组成部分*  
图 10-14 展示了.NET 文档和文献中关于程序集标识的一些术语。

**图 10-14.** *程序集标识术语*

### 强名称程序集

*强名称*程序集是附加了唯一数字签名的程序集。强名称程序集比没有强名称的程序集安全得多，原因如下：

- 程序集的唯一性。其他人无法创建具有相同强名称的程序集，因此用户可以确信程序集来自所声称的来源。
- 强名称程序集的内容在不被 CLR 安全组件检测到修改的情况下是无法更改的。

*弱名称*程序集是指不具备强名称的程序集。由于弱名称程序集没有数字签名，它在本质上是不安全的。因为链条的强度取决于最薄弱的一环，所以强名称程序集只能访问其他强名称程序集。

程序员不负责生成强名称。编译器通过获取程序集的相关信息并进行哈希运算，生成一个唯一的数字签名附加到程序集上。哈希过程中使用的信息组成部分如下：

- 构成程序集的字节序列
- 简单名称
- 版本号
- 区域文化信息
- 公钥/私钥对

### 创建强名称程序集

要使用 Visual Studio 2005 为程序集赋予强名称，你必须拥有一份公钥/私钥对文件。如果没有密钥文件，可以让 Visual Studio 为你生成一个。然后你可以执行以下操作：

- 打开项目的“属性”。
- 选择“签名”选项卡。
- 选中“为程序集签名”复选框，并输入密钥文件的位置。

编译时，编译器将生成一个强名称程序集。编译器的输入和输出如图 10-15 所示。

**图 10-15.** *创建强名称程序集*

### 程序集的私有部署

将程序部署到目标计算机上，简单到只需在计算机上创建一个目录并将应用程序复制到其中即可。如果应用程序不需要任何其他程序集（如 DLL），或者所需的 DLL 位于同一目录中，那么程序就能正常运行。以这种方式部署的程序称为*私有程序集*，这种部署方法称为 `xcopy` 部署。

私有程序集几乎可以放在任何目录中，只要其所依赖的所有文件都位于同一目录或其子目录中，它们就能自给自足。事实上，你可以在文件系统的不同位置创建多个目录，每个目录都包含完全相同的一组程序集，它们都能在其各自的位置正常工作。

关于私有程序集部署，需要了解的一些重要事项如下：

- 放置私有程序集的目录称为*应用程序目录*。
- 私有程序集可以是强名称的，也可以是弱名称的。
- 无需在注册表中注册组件。
- 要卸载私有程序集，只需将其从文件系统中删除即可。

### 共享程序集和全局程序集缓存

私有程序集非常有用，但有时你可能希望将 DLL 放在一个中心位置，以便系统上的其他程序集可以共享同一副本。.NET 提供了这样一个存储库，称为*全局程序集缓存*（GAC）。放置在 GAC 中的程序集称为*共享程序集*。

关于 GAC 的一些重要事实如下：

- 只有强名称程序集才能添加到 GAC 中。
- 虽然早期版本的 GAC 只接受扩展名为 `.dll` 的文件，但现在你也可以添加扩展名为 `.exe` 的程序集。
- GAC 位于 Windows 系统目录下一个名为 `Assembly` 的子目录中。

### 将程序集安装到 GAC 中

当你尝试将程序集安装到 GAC 中时，CLR 的安全组件必须首先验证程序集上的数字签名是否有效。如果没有数字签名，或者签名无效，系统将不会将该程序集安装到 GAC 中。

不过这只是一次性检查。程序集进入 GAC 后，当正在运行的程序引用它时，无需再进行进一步的检查。

`gacutil.exe` 命令行实用工具允许你向 GAC 添加和删除程序集，以及列出 GAC 中包含的程序集。三个最常用的标志如下：

- `/i`：将程序集插入 GAC
- `/u`：从 GAC 中卸载程序集
- `/l`：列出 GAC 中的程序集

### GAC 中的并行执行

程序集部署到 GAC 后，就可以被系统中的其他程序集使用。但请记住，程序集的标识由完全限定名称的所有四个部分组成。因此，如果库的版本号发生变化，或者具有不同的公钥，这些差异就标明了不同的程序集。

其结果是，GAC 中可以存在许多具有相同文件名但不同的程序集。虽然它们文件名相同，但*它们是不同的程序集*，并且在 GAC 中可以完美共存。这使得不同的应用程序可以同时使用同一 DLL 的不同版本，因为它们具有不同标识的不同程序集。这称为*并行执行*。

图 10-16 展示了 GAC 中的四个不同 DLL，它们都具有相同的文件名 `MyLibrary.dll`。观察该图，可以看到前三个来自同一家公司，因为它们具有相同的公钥，而第四个来自不同的来源，因为它具有不同的公钥。这些版本的区别如下：

- 来自 A 公司的英文版本 1.0.0.0
- 来自 A 公司的英文版本 2.0.0.0
- 来自 A 公司的德文版本 1.0.0.0
- 来自 B 公司的英文版本 1.0.0.0

**图 10-16.** *GAC 中四个不同的并行 DLL*



# 第 10 章 ■ 命名空间和程序集

## 配置文件

配置文件包含有关应用程序的信息，供 CLR 在运行时使用。

它们可以指示 CLR 执行诸如使用不同版本的 DLL，或在搜索程序引用的 DLL 时查找其他目录等操作。

配置文件由 XML 代码组成，不包含 C#代码。编写 XML 代码的细节超出了本文的范围，但你应该了解配置文件的目的及其使用方法。其中一种用法是更新应用程序程序集以使用新版本的 DLL。

例如，假设你有一个引用 GAC 中某个 DLL 的应用程序。应用程序清单中引用的标识必须与 GAC 中 DLL 程序集的标识完全匹配。如果发布了该 DLL 的新版本，可以将其添加到 GAC 中，与旧版本愉快地共存。

然而，应用程序的清单中仍然嵌入了 DLL 旧版本的标识。除非你重新编译应用程序并让它引用新版本的 DLL，否则它将继续使用旧版本。如果这正是你想要的，那没问题。

然而，如果你不想重新编译应用程序，而是希望它使用新的 DLL，那么你可以创建一个配置文件，告知 CLR 使用新版本而不是旧版本。该配置文件放置在应用程序目录中。

**图 10-17.** *使用配置文件绑定到新版本*

请注意，配置文件的名称由可执行文件的完整名称（包括扩展名）加上额外的扩展名.config 组成。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 263 Monday, November 20, 2006 10:31 AM

263

## 延迟签名

公司务必谨慎保管其官方公钥/私钥对中的私钥。否则，如果不值得信任的人获取了它，他们可能会发布伪装成公司代码的代码。为了避免这种情况，公司显然不能允许随意访问包含其公钥/私钥对的文件。在大公司中，程序集的最终强命名通常由拥有密钥对访问权限的特殊小组在开发流程的最后阶段执行。

然而，这可能会在开发和测试过程中引发一些问题，原因有几个。首先，由于公钥是程序集标识的四个组成部分之一，在提供公钥之前无法设置。此外，弱命名程序集无法部署到 GAC。开发人员和测试人员都需要能够按照发布时的部署方式（包括其在 GAC 中的标识和位置）来编译和测试代码。

为了解决这个问题，有一种分配强名称的修改形式，称为*延迟签名*或*部分签名*，它可以克服这些问题，同时不释放对私钥的访问权限。

在延迟签名中，编译器仅使用公钥/私钥对中的公钥。

然后可以将公钥放入清单中以完成程序集的标识。延迟签名还使用一个零块来为数字签名预留空间。

要创建延迟签名的程序集，你必须做两件事。首先，创建一份仅包含公钥而不包含公钥/私钥对的密钥文件副本。其次，在源代码的程序集范围内添加一个名为`DelaySignAttribute`的附加属性，并将其值设置为 true。

[www.it-ebooks.info](http://www.it-ebooks.info/)


## 第 10 章：命名空间和程序集

图 10-18 展示了生成延迟签名程序集的输入和输出。请注意图中的以下内容：

- 输入中，`DelaySignAttribute`位于源文件中，而密钥文件仅包含公钥。
- 输出中，程序集底部为数字签名预留了空间。

**图 10-18.** *创建延迟签名的程序集*

如果尝试将延迟签名的程序集部署到 GAC，CLR 将不允许这样做，因为它没有强名称。你必须首先在命令行执行一条命令，在该计算机上（仅针对此程序集）禁用 GAC 的签名验证，从而允许将其安装到 GAC 中。为此，请在 Visual Studio 命令提示符中执行以下命令。

`sn –vr MyAssembly.dll`

至此，你已经了解了未签名程序集、延迟签名程序集和强名称程序集。图 10-19 总结了它们结构上的差异。

**图 10-19.** *不同程序集签名阶段的结构*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 11 章：异常

- 什么是异常？
- `try`语句
- 异常类
- `catch`子句
- 使用特定`catch`子句的示例
- `catch`子句节
- `finally`块
- 为异常寻找处理程序
- 进一步搜索
- 引发异常
- 不带异常对象引发

### 什么是异常？

**异常**是程序中违反系统或应用程序约束的运行时错误，或者是在正常操作期间不应发生的状况。例如，程序尝试除以零或尝试写入只读文件。当这些情况发生时，系统会捕获错误并**引发**异常。

如果程序没有提供处理异常的代码，系统将终止该程序。

例如，以下代码在尝试除以零时会引发异常：

```
static void Main()
{
    int x = 10, y = 0;
    x /= y; // 尝试除以零——引发异常
}
```

运行此代码时，系统会显示以下错误信息：

```
Unhandled Exception: System.DivideByZeroException: Attempted to divide by zero.
   at Exceptions_1.Program.Main() in C:\Progs\Exceptions\Program.cs:line 12
```

### `try`语句

`try`语句允许你指定要监视异常的代码块，并提供处理这些异常的代码。`try`语句包含三个部分，如图 11-1 所示。

- `try`**块**包含受异常监视的代码。
- `catch`**子句节**包含一个或多个`catch`子句。这些是处理异常的代码块，也称为**异常处理程序**。
- `finally`**块**包含无论是否引发异常都要执行的代码。

**图 11-1.** *`try`语句的结构*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 处理异常

前面的示例表明，尝试除以零会引发异常。你可以修改程序，将代码放在`try`块中并提供一个简单的`catch`子句来处理该异常。当异常引发时，它会在`catch`块中被捕获并处理。

```
static void Main()
{
    int x = 10;
    try
    {
        int y = 0;
        x /= y; // 引发异常
    }
    catch
    {
        ... // 处理异常的代码
        Console.WriteLine("Handling all exceptions - Keep on Running");
    }
}
```

# 第 11 章：异常

此代码产生以下消息。请注意，除了输出消息之外，没有任何迹象表明发生了异常。

处理所有异常——继续运行

### 异常类

程序可能发生多种不同类型的异常。BCL 定义了许多异常类，每个类代表一种特定类型的异常。当异常发生时，CLR：

- 为发生的异常类型创建一个异常对象
- 寻找合适的 `catch` 子句来处理异常

所有异常类最终都派生自 `System.Exception` 类。图 11-2 显示了异常继承层次结构的一部分。

**图 11-2.** 异常层次结构

异常对象包含只读属性，这些属性带有关于导致该异常的信息。表 11-1 显示了其中一些属性。

**表 11-1.** 异常对象的选定属性

| 属性 | 类型 | 描述 |
|------|------|------|
| `Message` | `string` | 此属性包含解释异常原因的错误消息。 |
| `StackTrace` | `string` | 此属性包含描述异常发生位置的信息。 |
| `InnerException` | `Exception` | 如果当前异常是由另一个异常引发的，则此属性包含对先前异常的引用。 |
| `HelpLink` | `string` | 应用程序定义的异常可以设置此属性，以提供有关异常原因信息的 URN 或 URL。 |
| `Source` | `string` | 如果未由应用程序定义的异常设置，则此属性包含异常起源的程序集名称。 |

## `catch` 子句

`catch` 子句用于处理异常。`catch` 子句有三种形式，允许不同级别的处理。这些形式如图 11-3 所示。

**图 11-3.** `catch` 子句的三种形式

*一般* `catch` 子句可以接受任何异常，但无法确定引发它的异常类型。这允许对可能发生的任何异常进行常规处理和清理。

*特定* `catch` 子句形式以异常类的名称作为参数。它匹配指定类或从其派生的异常类的异常。

带标识符的 *特定* `catch` 子句形式提供了关于异常的最多信息。它匹配指定类或从其派生的异常类的异常。它还为你提供了一个异常实例标识符，称为 *异常变量*，它是 CLR 创建的异常对象的引用。你可以在 `catch` 子句的块内访问异常变量的属性，以获取有关所引发异常的特定信息。

例如，以下代码处理类型为 `IndexOutOfRangeException` 的异常。当发生此类异常时，对实际异常对象的引用会以参数名 `e` 传递到代码中。三个 `WriteLine` 语句各自从异常对象中读取一个字符串字段。

```
catch (IndexOutOfRangeException e)
{
    Console.WriteLine("Message: {0}", e.Message);
    Console.WriteLine("Source: {0}", e.Source);
    Console.WriteLine("Stack: {0}", e.StackTrace);
}
```

## 使用特定 `catch` 子句的示例

在以下代码中，先前示例中的 `catch` 子句已被修改为专门处理 `DivideByZeroException` 类的异常。而在另一个示例中，`catch` 子句会处理 `try` 块中引发的任何异常，而当前示例仅处理 `DivideByZeroException` 类的异常。

```
int x = 10;
```

```csharp
try
{
    int y = 0;
    x /= y; // 引发异常
}
```
异常类型
↓
```csharp
catch (DivideByZeroException)
{
    ...
    Console.WriteLine("Handling an exception.");
}
```

例如，你可以进一步修改 catch 子句以使用异常变量。这允许你在 catch 块内部访问异常对象。

```csharp
int x = 10;
try
{
    int y = 0;
    x /= y; // 引发异常
}
```
异常类型       异常变量
↓              ↓
```csharp
catch (DivideByZeroException e)
{
    // 访问异常变量
    Console.WriteLine("Message: {0}", e.Message);
    Console.WriteLine("Source: {0}", e.Source);
    Console.WriteLine("Stack: {0}", e.StackTrace);
}
```

上述代码产生以下输出：

```
Message: Attempted to divide by zero.
Source: Exceptions 1
Stack: at Exceptions_1.Program.Main() in C:\Progs\Exceptions 1\Exceptions 1\ Program.cs:line 14
```

## catch 子句节

catch 子句节可以包含多个 catch 子句。图 11-4 展示了 catch 子句节的概要。

**图 11-4.** *try 语句的 catch 子句节的结构*

当引发异常时，会按顺序搜索 catch 子句列表，并且执行第一个与异常对象类型匹配的 catch 子句。因此，在排列 catch 子句时有两条重要规则。规则如下：

- 具体的 catch 子句必须按最具体的异常类型在前、最通用的异常类型在后的顺序排列。例如，如果你声明了一个派生自 `NullReferenceException` 的异常类，那么针对派生异常类型的 catch 子句应列在针对 `NullReferenceException` 的 catch 子句之前。
- 如果存在通用 catch 子句，它必须是最后一个子句——位于所有具体 catch 子句之后。

### finally 块

如果程序的控制流进入一个带有 `finally` 块的 `try` 语句，那么 `finally` 块*总是*会执行。控制流如图 11-5 所示。

- 如果 `try` 块内没有发生异常，则在 `try` 块结束时，控制权会转到 `finally` 块——跳过所有 `catch` 子句。
- 如果 `try` 块内发生了异常，则会执行 catch 子句节中任何适当的 `catch` 子句，然后执行 `finally` 块。

**图 11-5.** *finally 块的执行*

即使 `try` 块中包含 `return` 语句，`finally` 块仍然会在返回到调用代码之前始终执行。例如，在以下代码中，`try` 块的中间有一个 `return` 语句，它在特定条件下执行。这并不能让它绕过 `finally` 语句。

```csharp
try
{
    if (inVal < 10)
    {
        Console.Write("First Branch - ");
        return;
    }
    else
        Console.Write("Second Branch - ");
}
finally
{
    Console.WriteLine("In finally statement");
}
```

当变量 `inVal` 的值为 5 时，上述代码产生以下输出。

```
First Branch - In finally statement
```

### 为异常查找处理程序

当程序引发异常时，系统会检查程序是否为其提供了异常处理程序。控制流如图 11-6 所示。

- 如果异常发生在 `try` 块内部，系统将检查是否有任何 `catch` 子句可以处理该异常。
- 如果找到适当的 `catch` 子句
  - 执行该 `catch` 子句。
  - 如果存在 `finally` 块，则执行它。
  - 执行在 `try` 语句结束后继续（即在 `finally` 块之后，或者如果没有 `finally` 块，则在最后一个 `catch` 子句之后）。

**图 11-6.** *在当前 try 语句中具有处理程序的异常*
```


