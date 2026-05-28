# 第 3 章 ■ C#核心编程结构（第一部分）

综上所述，关于 C#的`checked`和`unchecked`关键字，请记住：.NET Core 运行时的默认行为是忽略算术溢出/下溢。当你希望有选择地处理个别语句时，请使用`checked`关键字。若要在整个应用程序中捕获溢出错误，请启用`/checked`标志。最后，如果你有一段代码允许溢出发生（因此不应触发运行时异常），则可以使用`unchecked`关键字。

## 理解隐式类型局部变量

在本章之前的内容中，定义局部变量时，你都是`显式`指定每个被声明变量的底层数据类型。

```csharp
static void DeclareExplicitVars()
{
    // 显式类型局部变量
    // 声明方式如下：
    // 数据类型 变量名 = 初始值;
    int myInt = 0;
    bool myBool = true;
    string myString = "时间，永不停歇...";
}
```

尽管许多人认为显式指定每个变量的数据类型通常是一种良好实践，但 C#语言确实提供了使用`var`关键字进行`隐式类型`局部变量的功能。`var`关键字可用于替代指定具体数据类型（如`int`、`bool`或`string`）。当你这样做时，编译器会根据用于初始化局部数据点的初始值自动推断其底层数据类型。

为了说明隐式类型的作用，创建一个名为`ImplicitlyTypedLocalVars`的新控制台应用程序项目，并将其添加到你的解决方案中。将`Program.cs`中的代码更新为以下内容：

```csharp
Console.WriteLine("***** 隐式类型乐趣多 *****");
```

添加以下函数来演示隐式声明：

```csharp
static void DeclareImplicitVars()
{
    // 隐式类型局部变量
    // 声明方式如下：
    // var 变量名 = 初始值;
    var myInt = 0;
    var myBool = true;
    var myString = "时间，永不停歇...";
}
```

> `注意`：严格来说，`var`并非 C#关键字。你可以声明名为`var`的变量、参数和字段而不会产生编译时错误。然而，当`var`标记用作数据类型时，编译器会将其上下文视为关键字。

在这种情况下，根据初始赋值，编译器能够推断出`myInt`实际上是`System.Int32`，`myBool`是`System.Boolean`，而`myString`确实是`System.String`类型。你可以通过`反射`打印类型名称来验证这一点。正如你将在第[17](https://doi.org/10.1007/978-1-4842-7869-7_17)章中更详细地了解到的，`反射`是在运行时确定类型构成的行为。例如，使用反射，你可以确定隐式类型局部变量的数据类型。用以下代码语句更新你的方法：

```csharp
static void DeclareImplicitVars()
{
    // 隐式类型局部变量。
    var myInt = 0;
    var myBool = true;
    var myString = "时间，永不停歇...";

    // 打印底层类型。
    Console.WriteLine("myInt 的类型是: {0}", myInt.GetType().Name);
    Console.WriteLine("myBool 的类型是: {0}", myBool.GetType().Name);
    Console.WriteLine("myString 的类型是: {0}", myString.GetType().Name);
}
```

> `注意`：请注意，你可以对任何类型使用这种隐式类型，包括数组、泛型类型（见第[10](https://doi.org/10.1007/978-1-4842-7869-7_10)章）以及你自己的自定义类型。在本书后续内容中，你还会看到其他隐式类型的示例。

如果你从顶层语句调用`DeclareImplicitVars()`方法，将会看到如下输出：

```
***** 隐式类型乐趣多 *****
myInt 的类型是: Int32
myBool 的类型是: Boolean
myString 的类型是: String
```

### 隐式声明数值类型

如前所述，整型数字默认为整数，浮点型数字默认为双精度浮点数。创建一个名为`DeclareImplicitNumerics`的新方法，并添加以下代码来演示数值的隐式声明：

```csharp
static void DeclareImplicitNumerics()
{
    // 隐式类型数值变量。
    var myUInt = 0u;
    var myInt = 0;
    var myLong = 0L;
    var myDouble = 0.5;
    var myFloat = 0.5F;
    var myDecimal = 0.5M;

    // 打印底层类型。
    Console.WriteLine("myUInt 的类型是: {0}", myUInt.GetType().Name);
    Console.WriteLine("myInt 的类型是: {0}", myInt.GetType().Name);
    Console.WriteLine("myLong 的类型是: {0}", myLong.GetType().Name);
    Console.WriteLine("myDouble 的类型是: {0}", myDouble.GetType().Name);
    Console.WriteLine("myFloat 的类型是: {0}", myFloat.GetType().Name);
    Console.WriteLine("myDecimal 的类型是: {0}", myDecimal.GetType().Name);
}
```

### 理解隐式类型变量的限制

使用 `var` 关键字存在各种限制。首先，隐式类型`仅`适用于方法或属性作用域内的局部变量。使用 `var` 关键字定义自定义类型的返回值、参数或字段数据是非法的。例如，以下类定义将导致各种编译时错误：

```csharp
class ThisWillNeverCompile
{
    // 错误！var 不能用作字段数据！
    private var myInt = 10;

    // 错误！var 不能用作返回值
    // 或参数类型！
    public var MyMethod(var x, var y){}
}
```

此外，使用 `var` 关键字声明的局部变量`必须`在声明时立即赋初始值，并且`不能`将初始值赋为 `null`。鉴于编译器无法仅基于 `null` 推断变量在内存中指向何种类型，这最后一条限制是合理的。

```csharp
// 错误！必须赋值！
var myData;

// 错误！必须在声明时立即赋值！
var myInt;
myInt = 0;

// 错误！不能将 null 作为初始值！
var myObj = null;
```

但是，在初始赋值之后，允许将推断出的局部变量赋值为 `null`（前提是它是一个引用类型）。

```csharp
// 可以，如果 SportsCar 是引用类型！
var myCar = new SportsCar();
myCar = null;
```

此外，允许将隐式类型局部变量的值赋给其他变量，无论这些变量是否是隐式类型的。

```csharp
// 同样可以！
var myInt = 0;
var anotherInt = myInt;
string myString = "Wake up!";
var myData = myString;
```

另外，只要方法的返回类型与 `var` 定义的数据点的底层类型相同，就允许将隐式类型的局部变量返回给调用者。

```csharp
static int GetAnInt()
{
    var retVal = 9;
    return retVal;
}
```

### 隐式类型数据是强类型数据

请注意，局部变量的隐式类型会产生`强类型数据`。因此，使用 `var` 关键字`并非`与脚本语言（如 JavaScript 或 Perl）或 COM 的 `Variant` 数据类型相同的技术，在那些技术中，变量在其程序生命周期内可以持有不同类型的值（通常称为`动态类型`）。

> `注意` C# 确实允许使用一个关键字（猜猜是什么——`dynamic`）进行动态类型化。你将在第 [17](https://doi.org/10.1007/978-1-4842-7869-7_17) 章中了解语言的这一方面。

相反，类型推断保留了 C# 语言的强类型特性，并且仅在编译时影响变量的声明。之后，该数据点将被视为使用该类型声明的；将不同类型的值赋给该变量将导致编译时错误。

```csharp
static void ImplicitTypingIsStrongTyping()
{
    // 编译器知道 "s" 是一个 System.String。
    var s = "这个变量只能持有字符串数据！";
    s = "这没问题...";

    // 可以调用底层类型的任何成员。
    string upper = s.ToUpper();

    // 错误！不能将数值数据赋给字符串！
    s = 44;
}
```

## 理解隐式类型局部变量的实用性

现在你已经看到了声明隐式类型局部变量的语法，我相信你想知道何时使用此构造。首先，仅仅为了使用`var`而使用它来声明局部变量几乎没有什么好处。这样做可能会让阅读你代码的人感到困惑，因为更难快速确定底层数据类型，从而更难理解变量的整体功能。所以，如果你知道需要一个`int`，就声明一个`int`！

然而，正如你将在[第 13 章](https://doi.org/10.1007/978-1-4842-7869-7_13)中看到的，LINQ 技术集使用了*查询表达式*，这些表达式可以根据查询本身的格式生成动态创建的结果集。在这些情况下，隐式类型非常有用，因为你不需要显式定义查询可能返回的类型，这在某些情况下实际上是不可能做到的。不要纠结于下面的 LINQ 示例代码，看看你是否能找出`subset`的底层数据类型：

```csharp
static void LinqQueryOverInts()
{
    int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };

    // LINQ query!
    var subset = from i in numbers where i < 10 select i;

    Console.Write("Values in subset: ");
    foreach (var i in subset)
    {
        Console.Write("{0} ", i);
    }
    Console.WriteLine();

    // Hmm...what type is subset?
    Console.WriteLine("subset is a: {0}", subset.GetType().Name);
    Console.WriteLine("subset is defined in: {0}", subset.GetType().Namespace);
}
```

你可能会认为`subset`的数据类型是一个整数数组。这似乎是这种情况，但实际上，它是一个底层的 LINQ 数据类型，除非你长期使用 LINQ，或者你在`ildasm.exe`中打开编译后的映像，否则你永远不会知道它。好消息是，当你使用 LINQ 时，你很少（如果有的话）关心查询返回值的底层类型；你只需将该值赋给一个隐式类型的局部变量。

事实上，可以说你*唯一*需要使用`var`关键字的时候是定义从 LINQ 查询返回的数据时。记住，如果你知道需要一个`int`，就声明一个`int`！大多数开发者认为，在生产代码中过度使用隐式类型（通过`var`关键字）是一种不良风格。

## 使用 C#迭代构造

所有编程语言都提供了重复执行代码块直到满足终止条件的方法。无论你过去使用过哪种语言，我想 C#的迭代语句不会让你感到太惊讶，也不需要太多解释。C#提供了以下四种迭代构造：

- `for`循环

- `foreach/in`循环

- `while`循环

- `do/while`循环

让我们依次快速检查每个循环构造，使用一个名为`IterationsAndDecisions`的新控制台应用程序项目。

> **注意**：我将保持本章这一部分简短而切题，因为我假设你在当前编程语言中有使用类似关键字（`if`、`for`、`switch`等）的经验。如果你需要更多信息，请查阅 C#文档中的“迭代语句（C#参考）”、“跳转语句（C#参考）”和“选择语句（C#参考）”主题。

### 使用`for`循环

当你需要固定次数地迭代一个代码块时，`for`语句提供了很大的灵活性。本质上，你可以指定代码块重复的次数以及终止条件。无需赘述，这里是一个语法示例：

```csharp
// A basic for loop.
static void ForLoopExample()
{
    // Note! "i" is only visible within the scope of the for loop.
    for(int i = 0; i < 4; i++)
    {
        Console.WriteLine("Number is: {0} ", i);
    }
    // "i" is not visible here.
}
```

你在 C、C++和 Java 中使用的所有技巧在构建 C#的`for`语句时仍然适用。你可以创建复杂的终止条件、构建无限循环、反向循环（通过`--`运算符），以及使用`goto`、`continue`和`break`跳转关键字。

### 使用`foreach`循环

C# 的 `foreach` 关键字允许你遍历容器中的所有项，而无需测试上限。然而，与 `for` 循环不同，`foreach` 循环只会以线性（n+1）方式遍历容器（因此，你无法反向遍历容器、跳过每隔一个元素或进行其他操作）。

不过，当你只需要逐项遍历集合时，`foreach` 循环是完美的选择。以下是两个使用 `foreach` 的示例——一个用于遍历字符串数组，另一个用于遍历整数数组。请注意，`in` 关键字前面的数据类型代表容器中数据的类型。

```csharp
// 使用 foreach 迭代数组项。
static void ForEachLoopExample()
{
  string[] carTypes = {"Ford", "BMW", "Yugo", "Honda" };
  foreach (string c in carTypes)
  {
    Console.WriteLine(c);
  }
  int[] myInts = { 10, 20, 30, 40 };
  foreach (int i in myInts)
  {
    Console.WriteLine(i);
  }
}
```

`in` 关键字后面的项可以是简单数组（如这里所示），或者更具体地说，可以是任何实现了 `IEnumerable` 接口的类。正如你将在第 [10](https://doi.org/10.1007/978-1-4842-7869-7_10) 章中看到的，.NET Core 基类库提供了许多集合，这些集合包含常见抽象数据类型（ADT）的实现。这些项中的任何一个（例如泛型 `List<T>`）都可以在 `foreach` 循环中使用。

#### 在 foreach 结构中使用隐式类型

在 `foreach` 循环结构中使用隐式类型也是可能的。正如你所料，编译器会正确推断出正确的“类型类型”。回想一下本章前面展示的 LINQ 示例方法。鉴于你不知道 `subset` 变量的确切底层数据类型，你可以使用隐式类型遍历结果集。

```csharp
static void LinqQueryOverInts()
{
  int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };
  // LINQ 查询！
  var subset = from i in numbers where i < 10 select i;
  Console.Write("Values in subset: ");
  foreach (var i in subset)
  {
    Console.Write("{0} ", i);
  }
}
```

#### 使用 while 和 do/while 循环结构

当你希望执行一组语句直到某个终止条件达成时，`while` 循环结构非常有用。在 `while` 循环的作用域内，你需要确保这个终止事件确实会发生；否则，你将陷入无限循环。在以下示例中，消息 `"In while loop"` 将持续打印，直到用户通过在命令提示符下输入 `yes` 来终止循环：

```csharp
static void WhileLoopExample()
{
  string userIsDone = "";
  // 测试字符串的小写副本。
  while(userIsDone.ToLower() != "yes")
  {
    Console.WriteLine("In while loop");
    Console.Write("Are you done? [yes] [no]: ");
    userIsDone = Console.ReadLine();
  }
}
```

与 `while` 循环密切相关的是 `do/while` 语句。与简单的 `while` 循环一样，`do/while` 用于需要执行某个操作但次数不确定的情况。区别在于，`do/while` 循环保证至少执行一次相应的代码块。相比之下，如果终止条件从一开始就为假，简单的 `while` 循环可能永远不会执行。

```csharp
static void DoWhileLoopExample()
{
  string userIsDone = "";
  do
  {
    Console.WriteLine("In do/while loop");
    Console.Write("Are you done? [yes] [no]: ");
    userIsDone = Console.ReadLine();
  }while(userIsDone.ToLower() != "yes"); // 注意分号！
}
```

## 关于作用域的简要讨论

与所有基于 C 的语言（C#、Java 等）一样，*作用域*是通过花括号创建的。到目前为止，你在许多示例中已经看到了这一点，包括命名空间、类和方法。迭代和决策结构也在作用域内运行，如下例所示：

```csharp
for(int i = 0; i < 4; i++)
{
  Console.WriteLine("Number is: {0} ", i);
}
```

对于这些构造（包括上一节和下一节中的构造），允许不使用花括号。换句话说，以下代码与前面的示例*完全*相同：

```csharp
for(int i = 0; i < 4; i++)
Console.WriteLine("Number is: {0} ", i);
```

虽然这是允许的，但通常不是一个好主意。问题不在于单行语句，而在于从一行扩展到多行的语句。如果没有花括号，在扩展迭代/决策构造中的代码时可能会出错。例如，以下两个示例***并不***相同：

```csharp
for(int i = 0; i < 4; i++)
{
    Console.WriteLine("Number is: {0} ", i);
    Console.WriteLine("Number plus 1 is: {0} ", i+1)
}
```

```csharp
for(int i = 0; i < 4; i++)
    Console.WriteLine("Number is: {0} ", i);
Console.WriteLine("Number plus 1 is: {0} ", i+1)
```

如果你幸运（就像这个例子一样），额外的代码行会生成编译错误，因为变量`i`仅在`for`循环的作用域内定义。如果你不幸运，你执行的代码不会触发编译器错误，但存在逻辑错误，这种错误更难发现和调试。

## 使用决策构造和关系/相等运算符

现在你可以迭代一组语句，下一个相关概念是如何控制程序执行的流程。C# 定义了两种简单的构造，用于根据各种条件改变程序流程：

*   `if/else`语句

*   `switch`语句

> **注意** C# 7 通过一种称为*模式匹配*的技术扩展了`is`表达式和`switch`语句。这些扩展如何影响`if/else`和`switch`语句的基础知识在此处完整展示。在阅读[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)（涵盖基类/派生类规则、强制转换和标准`is`运算符）后，这些扩展将更有意义。

### 使用`if/else`语句

首先是`if/else`语句。与 C 和 C++ 不同，C# 中的`if/else`语句仅对布尔表达式进行操作，而不是对诸如`-1`或`0`之类的临时值进行操作。

#### 使用相等和关系运算符

C# `if/else`语句通常涉及使用表 3-8 中所示的 C# 运算符来获取字面布尔值。

**表 3-8.** C# 关系和相等运算符

| C# 相等/关系运算符 | 示例用法 | 含义 |
| :--- | :--- | :--- |
| `==` | `if(age == 30)` | 仅当每个表达式相同时返回`true` |
| `!=` | `if("Foo" != myStr)` | 仅当每个表达式不同时返回`true` |
| `<` | `if(bonus < 2000)` | 如果表达式 A (`bonus`) 小于表达式 B (`2000`)，则返回`true` |
| `>` | `if(bonus > 2000)` | 如果表达式 A (`bonus`) 大于表达式 B (`2000`)，则返回`true` |
| `<=` | `if(bonus <= 2000)` | 如果表达式 A (`bonus`) 小于或等于表达式 B (`2000`)，则返回`true` |
| `>=` | `if(bonus >= 2000)` | 如果表达式 A (`bonus`) 大于或等于表达式 B (`2000`)，则返回`true` |

再次提醒，C 和 C++ 程序员需要注意，在 C# 中，测试条件值是否不等于零的老技巧将不起作用。假设你想检查正在处理的字符串长度是否大于零。你可能会倾向于这样写：

```csharp
static void IfElseExample()
{
    // 这是非法的，因为 Length 返回 int，而不是 bool。
    string stringData = "My textual data";
    if(stringData.Length)
    {
        Console.WriteLine("string is greater than 0 characters");
    }
    else
    {
        Console.WriteLine("string is not greater than 0 characters");
    }
    Console.WriteLine();
}
```

如果你想使用`String.Length`属性来确定真或假，你需要修改条件表达式以解析为布尔值。

```csharp
// 合法，因为这会解析为 true 或 false。
if (stringData.Length > 0)
{
    Console.WriteLine("string is greater than 0 characters");
}
```

### 将`if/else`与模式匹配一起使用（新特性 7.0）

#### C# 模式匹配与条件运算符

##### 模式匹配基础（C# 7.0 新特性）

C# 7.0 中新增了在 `if/else` 语句中使用*模式匹配*的功能。模式匹配允许代码检查对象的特定特征和属性，并根据这些属性和特征的（不）存在性做出决策。如果您是面向对象编程的新手，请不要担心；前面的句子将在后续章节中详细解释。目前只需知道：您可以使用 `is` 关键字检查对象的类型，如果模式匹配则将对象赋值给一个变量，然后使用该变量。

`IfElsePatternMatching` 方法检查两个对象变量，判断它们是 `string` 还是 `int`，然后将结果输出到控制台：

```csharp
static void IfElsePatternMatching()
{
    Console.WriteLine("===If Else Pattern Matching ===");
    object testItem1 = 123;
    object testItem2 = "Hello";

    if (testItem1 is string myStringValue1)
    {
        Console.WriteLine($"{myStringValue1} is a string");
    }

    if (testItem1 is int myValue1)
    {
        Console.WriteLine($"{myValue1} is an int");
    }

    if (testItem2 is string myStringValue2)
    {
        Console.WriteLine($"{myStringValue2} is a string");
    }

    if (testItem2 is int myValue2)
    {
        Console.WriteLine($"{myValue2} is an int");
    }

    Console.WriteLine();
}
```

##### 模式匹配改进（C# 9.0 新特性）

C# 9.0 引入了大量模式匹配的改进，如表 3-9 所示。

**表 3-9. 模式匹配改进**

| 模式 | 含义 |
|------|------|
| 类型模式 (`Type patterns`) | 检查变量是否为某种类型 |
| 括号模式 (`Parenthesized patterns`) | 强制或强调模式组合的优先级 |

| 合取模式 (`Conjuctive (and) patterns`) | 要求两个模式都匹配 |
| --- | --- |
| 析取模式 (`Disjunctive (or) patterns`) | 要求任一模式匹配 |
| 否定模式 (`Negated (not) patterns`) | 要求模式不匹配 |
| 关系模式 (`Relational patterns`) | 要求输入小于、小于等于、大于或大于等于 |
| 模式组合器 (`Pattern combinator`) | 允许多个模式一起使用 |

更新后的 `IfElsePatternMatchingUpdatedInCSharp9()` 方法展示了这些新模式的实际应用：

```csharp
static void IfElsePatternMatchingUpdatedInCSharp9()
{
    Console.WriteLine("======= C# 9 If Else Pattern Matching Improvements =======");
    object testItem1 = 123;
    Type t = typeof(string);
    char c = 'f';

    // 类型模式
    if (t is Type)
    {
        Console.WriteLine($"{t} is a Type");
    }

    // 关系模式、合取模式和析取模式
    if (c is >= 'a' and <= 'z' or >= 'A' and <= 'Z')
    {
        Console.WriteLine($"{c} is a character");
    };

    // 括号模式
    if (c is (>= 'a' and <= 'z') or (>= 'A' and <= 'Z') or '.' or ',')
    {
        Console.WriteLine($"{c} is a character or separator");
    };

    // 否定模式
    if (testItem1 is not string)
    {
        Console.WriteLine($"{testItem1} is not a string");
    }

    if (testItem1 is not null)
    {
        Console.WriteLine($"{testItem1} is not null");
    }

    Console.WriteLine();
}
```

### 使用条件运算符（更新于 C# 7.2、9.0）

条件运算符（`?:`），也称为*三元条件运算符*，是编写简单 `if/else` 语句的简写方法。其语法如下：

```csharp
condition ? first_expression : second_expression;
```

`condition` 是条件测试（`if/else` 语句中的 `if` 部分）。如果测试通过，则执行问号（`?`）后面的代码。如果测试结果不为 `true`，则执行冒号（`:`）后面的代码（`if/else` 语句中的 `else` 部分）。前面的代码示例可以使用条件运算符改写如下：

```csharp
static void ExecuteIfElseUsingConditionalOperator()
{
    string stringData = "My textual data";
    Console.WriteLine(stringData.Length > 0
        ? "string is greater than 0 characters"
        : "string is not greater than 0 characters");
    Console.WriteLine();
}
```

条件运算符有一些限制。首先，`first_expression` 和 `second_expression` 的类型必须能够相互隐式转换，或者（C# 9.0 新特性）每个类型都必须能够隐式转换为目标类型。其次，条件运算符只能用于...

在赋值语句中。以下代码会导致编译器错误“只有赋值、调用、递增、递减和新建对象表达式可以用作语句”：

```
stringData.Length > 0
? Console.WriteLine("string is greater than 0 characters")
: Console.WriteLine("string is not greater than 0 characters");
```

在 C# 7.2 中新增了功能，条件运算符可用于返回对条件结果的引用。

以下示例展示了通过引用使用条件运算符的两种形式：

```
static void ConditionalRefExample()
{
    var smallArray = new int[] { 1, 2, 3, 4, 5 };
    var largeArray = new int[] { 10, 20, 30, 40, 50 };
    int index = 7;
    ref int refValue = ref ((index < 5)
        ? ref smallArray[index]
        : ref largeArray[index - 5]);
    refValue = 0;
    index = 2;
    ((index < 5)
        ? ref smallArray[index]
        : ref largeArray[index - 5]) = 100;
    Console.WriteLine(string.Join(" ", smallArray));
    Console.WriteLine(string.Join(" ", largeArray));
}
```

如果你不熟悉`ref`关键字，目前不必过于担心，它将在下一章中深入介绍。总结来说，第一个示例返回一个指向根据条件检查的数组位置的*引用*，并将`refValue`变量赋值为该引用。可以将引用概念性地理解为指向数组中某个位置的指针，而不是该位置的实际值。这允许通过更改变量所赋的值来直接更改该位置的数组值。将`refValue`变量的值设置为零的结果是将第二个数组的值更改为`10, 20, 0, 40, 50`。

第二个示例将第一个数组的第二个值更新为`100`，结果为`1, 2, 100, 4, 5`。

### 使用逻辑运算符

`if`语句也可以由复杂表达式组成，并且可以包含`else`语句以执行更复杂的测试。其语法与 C（和 C++）以及 Java 相同。为了构建复杂表达式，C# 提供了一组预期的逻辑运算符，如表 3-10 所示。

**表 3-10.** C# 逻辑运算符

| **运算符** | **示例** | **含义** |
| --- | --- | --- |
| `&&` | `if(age == 30 && name == "Fred")` | AND 运算符。如果所有表达式都为真，则返回真。 |
| `\|\|` | `if(age == 30 \|\| name == "Fred")` | OR 运算符。如果至少一个表达式为真，则返回真。 |
| `!` | `if(!myBool)` | NOT 运算符。如果为真则返回假，如果为假则返回真。 |

■ **注意** `&&`和`||`运算符在必要时都会“短路”。这意味着，一旦确定复杂表达式为假，将不再检查剩余的子表达式。如果你需要无论如何都测试所有表达式，可以使用相关的`&`和`|`运算符。

### 使用 `switch` 语句

C# 提供的另一种简单选择结构是`switch`语句。与其他基于 C 的语言一样，`switch`语句允许你根据一组预定义的选择来处理程序流程。例如，以下逻辑根据两种可能的选择之一打印特定的字符串消息（`default`情况处理无效选择）：

```
## 执行 `switch` 语句模式匹配（新增于 7.0，更新于 9.0）

在 C# 7 之前，`switch` 语句中的匹配表达式仅限于将变量与常量值进行比较，有时称为*常量模式*。在 C# 7 中，`switch` 语句还可以使用*类型模式*，其中 `case` 语句可以评估被检查变量的*类型*，并且 `case` 表达式不再限于常量值。每个 `case` 语句必须用 `return` 或 `break` 终止的规则仍然适用；但是，使用类型模式时不支持 `goto` 语句。

### C# 核心编程结构，第一部分

**注意：** 如果你不熟悉面向对象编程，本节内容可能会让你有些困惑。当你重新学习 C# 7 在类和基类上下文中的新模式匹配特性时，一切都会在[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)中变得清晰。目前，只需理解有一种编写 `switch` 语句的强大新方法即可。

添加另一个名为 `ExecutePatternMatchingSwitch()` 的方法，并添加以下代码：

```csharp
// Switch on a numerical value.
static void SwitchExample()
{
    Console.WriteLine("1 [C#], 2 [VB]");
    Console.Write("Please pick your language preference: ");
    string langChoice = Console.ReadLine();
    int n = int.Parse(langChoice);
    switch (n)
    {
        case 1:
            Console.WriteLine("Good choice, C# is a fine language.");
            break;
        case 2:
            Console.WriteLine("VB: OOP, multithreading, and more!");
            break;
        default:
            Console.WriteLine("Well...good luck with that!");
            break;
    }
}
```

■ **注意** C# 要求每个包含可执行语句的 `case`（包括 `default`）都必须有一个终止的 `return`、`break` 或 `goto`，以避免落入下一个语句。

C# `switch` 语句的一个不错特性是，除了数值数据外，你还可以评估字符串数据。事实上，所有版本的 C# 都可以评估 `char`、`string`、`bool`、`int`、`long` 和 `enum` 数据类型。正如你将在下一节中看到的，C# 7 增加了额外的功能。以下是一个评估字符串变量的更新版 `switch` 语句：

```csharp
static void SwitchOnStringExample()
{
    Console.WriteLine("C# or VB");
    Console.Write("Please pick your language preference: ");
    string langChoice = Console.ReadLine();
    switch (langChoice.ToUpper())
    {
        case "C#":
            Console.WriteLine("Good choice, C# is a fine language.");
            break;
        case "VB":
            Console.WriteLine("VB: OOP, multithreading and more!");
            break;
        default:
            Console.WriteLine("Well...good luck with that!");
            break;
    }
}
```

也可以在枚举数据类型上进行切换。正如你将在第 4 章中看到的，C# `enum` 关键字允许你定义一组自定义的名称-值对。为了吊起你的胃口，请考虑以下最终的辅助函数，它对 `System.DayOfWeek` 枚举执行 `switch` 测试。你会注意到一些我尚未解释的语法，但请关注在枚举本身进行切换的问题；缺失的部分将在后续章节中补充。

```csharp
static void SwitchOnEnumExample()
{
    Console.Write("Enter your favorite day of the week: ");
    DayOfWeek favDay;
    try
    {
        favDay = (DayOfWeek) Enum.Parse(typeof(DayOfWeek), Console.ReadLine());
    }
    catch (Exception)
    {
        Console.WriteLine("Bad input!");
        return;
    }
    switch (favDay)
    {
        case DayOfWeek.Sunday:
            Console.WriteLine("Football!!");
            break;
        case DayOfWeek.Monday:
            Console.WriteLine("Another day, another dollar");
            break;
        case DayOfWeek.Tuesday:
            Console.WriteLine("At least it is not Monday");
            break;
        case DayOfWeek.Wednesday:
            Console.WriteLine("A fine day.");
            break;
        case DayOfWeek.Thursday:
            Console.WriteLine("Almost Friday...");
            break;
        case DayOfWeek.Friday:
            Console.WriteLine("Yes, Friday rules!");
            break;
        case DayOfWeek.Saturday:
            Console.WriteLine("Great day indeed.");
            break;
    }
    Console.WriteLine();
}
```

不允许从一个 `case` 语句落入到另一个 `case` 语句，但如果多个 `case` 语句应该产生相同的结果怎么办？幸运的是，它们可以合并，如下代码片段所示：

```csharp
case DayOfWeek.Saturday:
case DayOfWeek.Sunday:
    Console.WriteLine("It’s the weekend!");
    break;
```

如果在 `case` 语句之间包含任何代码，编译器将抛出错误。只要它们是连续的语句（如上所示），`case` 语句就可以合并以共享公共代码。

除了前面代码示例中展示的 `return` 和 `break` 语句外，`switch` 语句还支持使用 `goto` 来退出一个 `case` 条件并执行另一个 `case` 语句。虽然支持此功能，但它普遍被认为是一种反模式，通常不被使用。以下是在 `switch` 块中使用 `goto` 语句的示例：

```csharp
static void SwitchWithGoto()
{
    var foo = 5;
    switch (foo)
    {
        case 1:
            //do something
            goto case 2;
        case 2:
            //do something else
            break;
        case 3:
            //yet another action
            goto default;
        default:
            //default action
            break;
    }
}
```

# C# 核心编程结构

## C# 9.0 中的模式匹配改进

**注意：** 之前演示的所有 C# 9.0 模式匹配改进同样适用于 `switch` 语句。

## 使用 Switch 表达式（C# 8.0 新增）

C# 8 新增了 `switch` 表达式，允许在简洁的语句中为变量赋值。请看以下 C# 7 版本的方法，它接收一种颜色并返回该颜色名称对应的十六进制值：

```csharp
static string FromRainbowClassic(string colorBand)
{
    switch (colorBand)
    {
        case "Red":
            return "#FF0000";
        case "Orange":
            return "#FF7F00";
        case "Yellow":
            return "#FFFF00";
        case "Green":
            return "#00FF00";
        case "Blue":
            return "#0000FF";
        case "Indigo":
            return "#4B0082";
        case "Violet":
            return "#9400D3";
        default:
            return "#FFFFFF";
    };
}
```

使用 C# 8 中新的 `switch` 表达式，上述方法可以写成如下形式，更加简洁：

```csharp
static string FromRainbow(string colorBand)
{
    return colorBand switch
    {
        "Red" => "#FF0000",
        "Orange" => "#FF7F00",
        "Yellow" => "#FFFF00",
        "Green" => "#00FF00",
        "Blue" => "#0000FF",
        "Indigo" => "#4B0082",
        "Violet" => "#9400D3",
        _ => "#FFFFFF",
    };
}
```

第一个 `switch` 语句使用了标准的常量模式，仅用于设置这个（简单的）示例。在第二个 `switch` 语句中，变量被类型化为 `object`，并且根据用户的输入，可以解析为 `int`、`string` 或 `decimal` 数据类型。根据变量的类型，匹配不同的 `case` 语句。除了检查数据类型外，每个 `case` 语句（`default` 情况除外）中都分配了一个变量。将代码更新为以下内容，以使用这些变量中的值：

```csharp
//这是新的模式匹配 switch 语句
switch (choice)
{
    case int i:
        Console.WriteLine("您的选择是一个整数 {0}。", i);
        break;
    case string s:
        Console.WriteLine("您的选择是一个字符串。{0}", s);
        break;
    case decimal d:
        Console.WriteLine("您的选择是一个小数。{0}", d);
        break;
    default:
        Console.WriteLine("您的选择是其他类型。");
        break;
}
```

除了根据匹配表达式的类型进行评估外，还可以在 `case` 语句中添加 `when` 子句来评估变量的条件。在此示例中，除了检查类型外，还会检查转换后的值是否匹配：

```csharp
static void ExecutePatternMatchingSwitchWithWhen()
{
    Console.WriteLine("1 [C#], 2 [VB]");
    Console.Write("请选择您的语言偏好: ");
    object langChoice = Console.ReadLine();
    var choice = int.TryParse(langChoice.ToString(), out int c) ? c : langChoice;

    switch (choice)
    {
        case int i when i == 2:
        case string s when s.Equals("VB", StringComparison.OrdinalIgnoreCase):
            Console.WriteLine("VB：面向对象、多线程等等！");
            break;
        case int i when i == 1:
        case string s when s.Equals("C#", StringComparison.OrdinalIgnoreCase):
            Console.WriteLine("好选择，C# 是一门优秀的语言。");
            break;
        default:
            Console.WriteLine("嗯……祝你好运！");
            break;
    }
    Console.WriteLine();
}
```

这为 `switch` 语句增加了一个新的维度，因为 `case` 语句的顺序现在变得重要了。使用常量模式时，每个 `case` 语句必须是唯一的。使用类型模式时，情况不再如此。例如，以下代码将匹配第一个 `case` 语句中的每个整数，并且永远不会执行第二个或第三个（实际上，以下代码将无法编译）：

```csharp
switch (choice)
{
    case int i:
        //执行某些操作
        break;
    case int i when i == 0:
        //执行某些操作
        break;
    case int i when i == -1:
        //执行某些操作
        break;
}
```

在 C# 7 的初始版本中，模式匹配在使用泛型类型时存在一个小问题。该问题已在 C# 7.1 中解决。泛型类型将在[第 10 章](https://doi.org/10.1007/978-1-4842-7869-7_10)中介绍。

```csharp
static void ExecutePatternMatchingSwitch()
{
    Console.WriteLine("1 [整数 (5)], 2 [字符串 (\"Hi\")], 3 [小数 (2.5)]");
    Console.Write("请选择一个选项: ");
    string userChoice = Console.ReadLine();
    object choice;

    //这是一个标准的常量模式 switch 语句，用于设置示例
    switch (userChoice)
    {
        case "1":
            choice = 5;
            break;
        case "2":
            choice = "Hi";
            break;
        case "3":
            choice = 2.5M;
            break;
        default:
            choice = 5;
            break;
    }

    //这是新的模式匹配 switch 语句
    switch (choice)
    {
        case int i:
            Console.WriteLine("您的选择是一个整数。");
            break;
        case string s:
            Console.WriteLine("您的选择是一个字符串。");
            break;
        case decimal d:
            Console.WriteLine("您的选择是一个小数。");
            break;
        default:
            Console.WriteLine("您的选择是其他类型。");
            break;
    }
    Console.WriteLine();
}
```

这个例子中有很多值得探讨的地方，从 lambda 表达式（`=>`）到弃元（`_`）。这些内容以及这个示例都将在后续章节中详细讲解。

在结束 `switch` 表达式这个话题之前，还有一个涉及元组的例子。元组将在[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中详细介绍，现在你可以将元组视为一种简单的结构，它可以保存多个值，并用括号定义，如下所示，这个元组包含一个 `string` 和一个 `int`：

```csharp
(string, int)
```

在下面的示例中，传入 `RockPaperScissors` 方法的两个值被转换为一个元组，然后 `switch` 表达式在单个表达式中对这两个值进行求值。这种模式允许在 `switch` 语句中比较多个值。

```csharp
// 使用元组的 Switch 表达式
static string RockPaperScissors(string first, string second)
{
    return (first, second) switch
    {
        ("rock", "paper") => "Paper wins.",
        ("rock", "scissors") => "Rock wins.",
        ("paper", "rock") => "Paper wins.",
        ("paper", "scissors") => "Scissors wins.",
        ("scissors", "rock") => "Rock wins.",
        ("scissors", "paper") => "Scissors wins.",
        (_, _) => "Tie.",
    };
}
```

要调用此方法，请将以下代码行添加到顶级语句中：

```csharp
Console.WriteLine(RockPaperScissors("paper","rock"));
Console.WriteLine(RockPaperScissors("scissors","rock"));
```

这个示例将在介绍元组时，在[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中再次讨论。

注意：属性模式也是在 C# 8.0 中引入的，并在[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中进行了介绍。

## 总结

本章的目标是让你了解 C# 编程语言的众多核心方面。我们考察了你可能感兴趣构建的任何应用程序中常见的结构。在研究了应用程序对象的作用之后，你了解到每个 C# 可执行程序都必须有一个定义 `Main()` 方法的类型，无论是显式定义还是通过使用顶级语句。此方法充当程序的入口点。

接下来，你深入研究了 C# 内置数据类型的细节，并了解到每个数据类型关键字（例如 `int`）实际上是 `System` 命名空间中一个完整类型（此处为 `System.Int32`）的简写符号。因此，每个 C# 数据类型都有许多内置成员。同样，你还了解了*扩大转换*和*缩小转换*的作用，以及 `checked` 和 `unchecked` 关键字的作用。

本章最后介绍了使用 `var` 关键字进行隐式类型化的作用。正如所讨论的，隐式类型化最有用之处在于使用 LINQ 编程模型时。最后，你快速了解了 C# 支持的各种迭代和决策结构。

既然你已经了解了一些基本要点，下一章（[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)）将完成你对核心语言特性的考察。之后，你将做好充分准备，从[第 5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)开始学习 C# 的面向对象特性。

## 第 4 章：核心 C# 编程结构，第二部分

本章承接[第 3 章](https://doi.org/10.1007/978-1-4842-7869-7_3)的内容，完成你对 C# 编程语言核心方面的研究。你将首先研究使用 C# 语法操作数组的细节，并了解相关 `System.Array` 类类型中包含的功能。

接下来，你将研究有关构造 C# 方法的各种细节，探索 `out`、`ref` 和 `params` 关键字。在此过程中，你还会研究可选参数和命名参数的作用。我将通过探讨*方法重载*来结束关于方法的讨论。

然后，本章讨论枚举和结构类型的构造，包括对*值类型*和*引用类型*之间区别的详细考察。本章最后考察了*可为空*数据类型及相关运算符的作用。

完成本章后，你将处于一个绝佳的位置，可以从[第 5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)开始学习 C# 的面向对象能力。

### 理解 C# 数组

我想你已经知道，*数组*是一组数据项，通过数字索引进行访问。更具体地说，数组是一组相同类型的连续数据点（例如 `int` 数组、`string` 数组、`SportsCar` 数组等）。使用 C# 声明、填充和访问数组都非常简单。为了说明这一点，创建一个名为 `FunWithArrays` 的新控制台应用程序项目，其中包含一个名为 `SimpleArrays()` 的辅助方法，如下所示：

```csharp
Console.WriteLine("***** Fun with Arrays *****");
SimpleArrays();
Console.ReadLine();

static void SimpleArrays()
{
    Console.WriteLine("=> Simple Array Creation.");

    // 创建并填充一个包含 3 个整数的数组
    int[] myInts = new int[3];

    // 创建一个包含 100 个项目的字符串数组，索引为 0 - 99
    string[] booksOnDotNet = new string[100];

    Console.WriteLine();
}
```

© Andrew Troelsen, Phil Japikse 2022

A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_4`](https://doi.org/10.1007/978-1-4842-7869-7_4#DOI)

请仔细查看之前的代码注释。使用此语法声明 C# 数组时，数组声明中使用的数字表示项目的总数，而不是上限。还要注意，数组的下限始终从 0 开始。因此，当你编写 `int[] myInts = new int[3]` 时，你最终会得到一个包含三个元素的数组，索引位置分别为 0、1 和 2。

定义数组变量后，你就可以逐个索引地填充元素，如下面更新的 `SimpleArrays()` 方法所示：

```csharp
static void SimpleArrays()
{
    Console.WriteLine("=> Simple Array Creation.");

    // 创建并填充一个包含 3 个整数的数组
    int[] myInts = new int[3];
    myInts[0] = 100;
    myInts[1] = 200;
    myInts[2] = 300;

    // 现在打印每个值。
    foreach(int i in myInts)
    {
        Console.WriteLine(i);
    }

    Console.WriteLine();
}
```

注意：请注意，如果你声明了一个数组但没有显式填充每个索引，则每个项目都将被设置为该数据类型的默认值（例如，`bool` 数组将被设置为 `false`，`int` 数组将被设置为 0）。

#### 了解 C# 数组初始化语法

除了逐个填充数组元素外，你还可以使用 C# *数组* *初始化语法*来填充数组项。具体做法是在花括号（`{}`）范围内指定每个数组项。当你创建已知大小的数组并希望快速指定初始值时，这种语法会很有帮助。例如，请考虑以下替代数组声明：

### 数组初始化

```csharp
static void ArrayInitialization()
{
    Console.WriteLine("=> 数组初始化。");

    // 使用 new 关键字的数组初始化语法。
    string[] stringArray = new string[]
    { "one", "two", "three" };
    Console.WriteLine("stringArray 有 {0} 个元素", stringArray.Length);

    // 不使用 new 关键字的数组初始化语法。
    bool[] boolArray = { false, false, true };
    Console.WriteLine("boolArray 有 {0} 个元素", boolArray.Length);

    // 使用 new 关键字并指定大小的数组初始化。
    int[] intArray = new int[4] { 20, 22, 23, 0 };
    Console.WriteLine("intArray 有 {0} 个元素", intArray.Length);

    Console.WriteLine();
}
```

请注意，当你使用这种“花括号”语法时，无需指定数组的大小（如在构造 `stringArray` 变量时所看到的），因为大小将由花括号范围内的项数推断得出。同时还要注意，`new` 关键字的使用是可选的（如在构造 `boolArray` 类型时所展示的）。

在 `intArray` 声明的情况下，再次提醒，指定的数值表示数组中的元素个数，而不是上限值。如果声明的大小与初始化项的数量不匹配（无论是初始化项过多还是过少），都会引发编译时错误。示例如下：

```csharp
// 哎呀！大小与元素数量不匹配！
int[] intArray = new int[2] { 20, 22, 23, 0 };
```

### 理解隐式类型本地数组

在第 3 章中，你学习了隐式类型本地变量的主题。回顾一下，`var` 关键字允许你定义一个变量，其底层类型由编译器确定。类似地，`var` 关键字也可用于定义隐式类型本地数组。使用这种技术，你可以分配一个新的数组变量，而无需指定数组本身包含的类型（注意，使用这种方法时必须使用 `new` 关键字）。

```csharp
static void DeclareImplicitArrays()
{
    Console.WriteLine("=> 隐式数组初始化。");

    // a 实际上是 int[]。
    var a = new[] { 1, 10, 100, 1000 };
    Console.WriteLine("a 是: {0}", a.ToString());

    // b 实际上是 double[]。
    var b = new[] { 1, 1.5, 2, 2.5 };
    Console.WriteLine("b 是: {0}", b.ToString());

    // c 实际上是 string[]。
    var c = new[] { "hello", null, "world" };
    Console.WriteLine("c 是: {0}", c.ToString());

    Console.WriteLine();
}
```

当然，就像使用显式 C# 语法分配数组时一样，数组初始化列表中的项必须具有相同的底层类型（例如，全部是 `int`、全部是 `string` 或全部是 `SportsCar`）。与你可能预期的不同，隐式类型本地数组默认不是 `System.Object` 类型；因此，以下代码会生成编译时错误：

```csharp
// 错误！混合类型！
var d = new[] { 1, "one", 2, "two", false };
```

### 定义对象数组

在大多数情况下，定义数组时，你会指定数组变量中可以包含的项的显式类型。虽然这看起来相当直接，但有一个值得注意的变通情况。正如你将在第 6 章中了解到的，`System.Object` 是 .NET Core 类型系统中所有类型（包括基本数据类型）的最终基类。鉴于这一事实，如果你定义一个 `System.Object` 数据类型的数组，其子项可以是任何内容。请考虑以下 `ArrayOfObjects()` 方法：

```csharp
static void ArrayOfObjects()
{
    Console.WriteLine("=> 对象数组。");

    // 对象数组可以包含任何类型的内容。
    object[] myObjects = new object[4];
    myObjects[0] = 10;
    myObjects[1] = false;
    myObjects[2] = new DateTime(1969, 3, 24);
    myObjects[3] = "Form & Void";

    foreach (object obj in myObjects)
    {
        // 打印数组中每个项的类型和值。
        Console.WriteLine("Type: {0}, Value: {1}", obj.GetType(), obj);
    }
    Console.WriteLine();
}
```

在这里，当你遍历 `myObjects` 的内容时，你会使用 `System.Object` 的 `GetType()` 方法打印每个项的基础类型，以及当前项的值。在本文中，我们不会深入探讨 `System.Object.GetType()` 的细节，只需理解该方法可用于获取项的完全限定名称（第 17 章将详细讨论类型信息和反射服务）。以下输出展示了调用 `ArrayOfObjects()` 的结果：

```
=> Array of Objects.
Type: System.Int32, Value: 10
Type: System.Boolean, Value: False
Type: System.DateTime, Value: 3/24/1969 12:00:00 AM
Type: System.String, Value: Form & Void
```

### 使用多维数组

除了目前所见的一维数组，C# 还支持两种多维数组。第一种称为矩形数组，它只是一个多维数组，其中每一行的长度相同。声明和填充多维矩形数组的方法如下：

```csharp
static void RectMultidimensionalArray()
{
    Console.WriteLine("=> Rectangular multidimensional array.");
    // 一个矩形多维数组。
    int[,] myMatrix;
    myMatrix = new int[3,4];
    // 填充 (3 * 4) 数组。
    for(int i = 0; i < 3; i++)
    {
        for(int j = 0; j < 4; j++)
        {
            myMatrix[i, j] = i * j;
        }
    }
    // 打印 (3 * 4) 数组。
    for(int i = 0; i < 3; i++)
    {
        for(int j = 0; j < 4; j++)
        {
            Console.Write(myMatrix[i, j] + "\t");
        }
        Console.WriteLine();
    }
    Console.WriteLine();
}
```

第二种多维数组称为锯齿数组。顾名思义，锯齿数组包含若干内部数组，每个内部数组的上限可能不同。示例如下：

## 将数组用作参数或返回值

创建数组后，你可以自由地将其作为参数传递，或将其作为成员返回值接收。例如，下面的 `PrintArray()` 方法接收一个 `int` 类型的数组，并将每个成员打印到控制台，而 `GetStringArray()` 方法则填充一个字符串数组并将其返回给调用者：

```csharp
static void PrintArray(int[] myInts)
{
    for(int i = 0; i < myInts.Length; i++)
    {
        Console.WriteLine("Item {0} is {1}", i, myInts[i]);
    }
}

static string[] GetStringArray()
{
    string[] theStrings = {"Hello", "from", "GetStringArray"};
    return theStrings;
}
```

这些方法可以按预期方式调用。

```csharp
static void PassAndReceiveArrays()
{
    Console.WriteLine("=> Arrays as params and return values.");
    // 将数组作为参数传递。
    int[] ages = {20, 22, 23, 0} ;
    PrintArray(ages);
    // 将数组作为返回值获取。
    string[] strs = GetStringArray();
    foreach(string s in strs)
```

分别调用 `RectMultidimensionalArray()` 和 `JaggedMultidimensionalArray()` 方法的输出如下：

```
=> Rectangular multidimensional array:
0 0 0 0
0 1 2 3
0 2 4 6

=> Jagged multidimensional array:
0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0
```

```csharp
static void JaggedMultidimensionalArray()
{
    Console.WriteLine("=> Jagged multidimensional array.");
    // 一个锯齿多维数组（即数组的数组）。
    // 这里我们有一个包含 5 个不同数组的数组。
    int[][] myJagArray = new int[5][];
    // 创建锯齿数组。
    for (int i = 0; i < myJagArray.Length; i++)
    {
        myJagArray[i] = new int[i + 7];
    }
    // 打印每一行（记住，每个元素默认初始化为零！）。
    for(int i = 0; i < 5; i++)
    {
        for(int j = 0; j < myJagArray[i].Length; j++)
        {
            Console.Write(myJagArray[i][j] + " ");
        }
        Console.WriteLine();
    }
    Console.WriteLine();
}
```