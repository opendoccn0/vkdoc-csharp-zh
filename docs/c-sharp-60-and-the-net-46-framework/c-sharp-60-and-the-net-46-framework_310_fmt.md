# C# 中的字符串插值与类型转换

## 字符串插值

本章中演示的花括号语法（`{0}`、`{1}` 等）自 .NET 平台 1.0 版本起就已存在。从当前版本开始，C# 程序员可以使用另一种语法来构建包含变量占位符的字符串字面量。这种语法正式名称为`字符串插值`。虽然该操作的输出结果与传统字符串格式化语法相同，但这种新方法允许你直接嵌入变量本身，而无需将它们作为逗号分隔的列表附加在末尾。

请考虑你的`Program`类中的以下附加方法（`StringInterpolation()`），该方法使用两种方式构建一个`string`变量：

```csharp
static void StringInterpolation()
{
    // 一些将插入到较大字符串中的局部变量
    int age = 4;
    string name = "Soren";

    // 使用花括号语法。
    string greeting = string.Format("Hello {0} you are {1} years old.", name, age);

    // 使用字符串插值
    string greeting2 = $"Hello {name} you are {age} years old.";
}
```

在`greeting2`变量中，请注意你正在构建的字符串以美元符号前缀（`$`）开头。接下来，请注意花括号仍然用于标记变量占位符；然而，你不再使用数字标签，而是可以直接将变量放入作用域中。其假设的优势在于，这种新的格式化语法在从左到右的线性阅读时稍微容易一些，因为你无需“跳转到末尾”去查看运行时需要插入的值列表。

这种新语法还有另一个有趣的方面：字符串插值中使用的花括号是一个有效的作用域。因此，你可以对变量使用点操作来改变它们的状态。请考虑对每个已构建的`string`变量进行的更新：

```csharp
string greeting = string.Format("Hello {0} you are {1} years old.", name.ToUpper(), age);
string greeting2 = $"Hello {name.ToUpper()} you are {age} years old.";
```

在这里，我通过调用`ToUpper()`将名称转换为大写。请注意，在字符串插值方法中，调用此方法时*不*添加分号终止符。鉴于此，你不能将花括号作用域用作包含多行可执行代码的完整方法作用域。相反，你可以使用点运算符调用对象上的单个成员，或者定义一个简单的通用表达式，例如`{age += 1}`。

同样值得注意的是，你仍然可以在这种新语法中的字符串字面量中使用转义字符。因此，如果你想插入一个制表符，可以像这样添加一个`\t`标记：

```csharp
string greeting = string.Format("\tHello {0} you are {1} years old.", name.ToUpper(), age);
string greeting2 = $"\tHello {name.ToUpper()} you are {age} years old.";
```

正如你所料，在动态构建`string`变量时，你可以自由使用任何一种方法。但请记住，如果你使用的是较早版本的 .NET 平台，字符串插值语法会导致编译器错误。因此，如果你需要确保 C# 代码能在多个编译器版本下编译，坚持使用传统的数字占位符方法会更安全。

![Image](img/image01664.jpeg) `源代码` `FunWithStrings`项目位于`Chapter 3`子目录中。

## 数据类型的收缩与扩展转换

现在你已经了解了如何使用 C# 内部数据类型，让我们来探讨相关的`数据类型转换`主题。假设你有一个名为`TypeConversions`的新控制台应用程序项目，其中定义了以下类：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with type conversions *****");

        // 将两个 short 相加并打印结果。
        short numb1 = 9, numb2 = 10;
        Console.WriteLine("{0} + {1} = {2}",
            numb1, numb2, Add(numb1, numb2));
        Console.ReadLine();
    }

    static int Add(int x, int y)
    {
        return x + y;
    }
}
```

请注意，`Add()`方法期望接收两个`int`参数。然而，`Main()`方法实际上传入的是两个`short`变量。虽然这看起来像是完全的数据类型不匹配，但程序编译并执行无误，返回了预期的结果 19。

编译器将此代码视为语法正确的原因是没有数据丢失的可能性。鉴于`short`的最大值（32,767）完全在`int`的最大范围（2,147,483,647）之内，编译器隐式地将每个`short`*扩展*为`int`。正式来说，`扩展`是用于定义不会导致数据丢失的隐式`向上转换`的术语。

![Image](img/image01664.jpeg) `注意` 如果你想查看每种 C# 数据类型允许的扩展（以及接下来讨论的收缩）转换，请在 .NET Framework 4.6 SDK 文档中查找“类型转换表”。

尽管这种隐式扩展在前面的例子中对你有帮助，但其他时候这种“特性”可能是编译时错误的来源。例如，假设你为`numb1`和`numb2`设置了值，这些值（相加后）溢出了`short`的最大值。同时，假设你将`Add()`方法的返回值存储在一个新的局部`short`变量中，而不是直接将结果打印到控制台。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with type conversions *****");

    // 下面的代码会报编译器错误！
    short numb1 = 30000, numb2 = 30000;
    short answer = Add(numb1, numb2);

    Console.WriteLine("{0} + {1} = {2}",
        numb1, numb2, answer);
    Console.ReadLine();
}
```

在这种情况下，编译器报告以下错误：

```
无法将类型“int”隐式转换为“short”。存在一个显式转换（是否缺少强制转换？）
```

问题在于，虽然`Add()`方法能够返回值为 60,000 的`int`（因为这适合`System.Int32`的范围），但该值无法存储在`short`中，因为它溢出了此数据类型的边界。正式来说，CLR 无法应用`收缩操作`。正如你所猜测的，收缩是扩展的逻辑对立面，即较大的值存储在较小的数据类型变量中。

需要指出的是，所有收缩转换都会导致编译器错误，即使你可以推断出收缩转换确实应该成功。例如，以下代码也会导致编译器错误：

```csharp
// 另一个编译器错误！
static void NarrowingAttempt()
{
    byte myByte = 0;
    int myInt = 200;
    myByte = myInt;

    Console.WriteLine("Value of myByte: {0}", myByte);
}
```

在这里，`int`变量（`myInt`）中包含的值安全地处于`byte`的范围内；因此，你期望收缩操作不会导致运行时错误。然而，鉴于 C# 是一种以类型安全为理念构建的语言，你确实会收到编译器错误。

当你想要告知编译器你愿意处理因收缩操作可能产生的数据丢失时，你必须使用 C# 的强制转换运算符`()`应用`显式强制转换`。请考虑对`Program`类型进行的以下更新：

```markdown
# C# 类型转换与溢出检查

## 显式强制转换与数据丢失

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with type conversions *****");
        short numb1 = 30000, numb2 = 30000;

        // 显式将 int 强制转换为 short（并允许数据丢失）。
        short answer = (short)Add(numb1, numb2);

        Console.WriteLine("{0} + {1} = {2}",
            numb1, numb2, answer);
        NarrowingAttempt();
        Console.ReadLine();
    }

    static int Add(int x, int y)
    {
        return x + y;
    }

    static void NarrowingAttempt()
    {
        byte myByte = 0;
        int myInt = 200;

        // 显式将 int 强制转换为 byte（无数据丢失）。
        myByte = (byte)myInt;
        Console.WriteLine("Value of myByte: {0}", myByte);
    }
}
```

此时，代码可以编译；然而，加法的结果完全错误。

```
***** Fun with type conversions *****
30000 + 30000 = -5536
Value of myByte: 200
```

正如你刚刚所见，显式强制转换允许你强制编译器应用窄化转换，即使这样做可能导致数据丢失。在`NarrowingAttempt()`方法中，这不是问题，因为值 200 可以完美地容纳在`byte`的范围内。然而，在`Main()`中将两个`short`相加的情况下，最终结果完全不可接受（30000 + 30000 = -5536？）。

如果你正在构建一个数据丢失始终不可接受的应用程序，C# 提供了`checked`和`unchecked`关键字来确保数据丢失不会被忽略。

### `checked`关键字

让我们从学习`checked`关键字的作用开始。假设你在`Program`中有一个新方法，尝试将两个`byte`相加，每个`byte`都被赋了一个安全低于最大值（255）的值。如果你将这些类型的值相加（将返回的`int`强制转换为`byte`），你会认为结果应该是每个成员的总和。

```csharp
static void ProcessBytes()
{
  byte b1 = 100;
  byte b2 = 250;
  byte sum = (byte)Add(b1, b2);

// sum should hold the value 350. However, we find the value 94!
  Console.WriteLine("sum = {0}", sum);
}
```

如果你查看此应用程序的输出，你可能会惊讶地发现`sum`包含值 94（而不是预期的 350）。原因很简单。鉴于`System.Byte`只能保存 0 到 255 之间的值（包括 0 和 255，总共 256 个槽位），`sum`现在包含了溢出值（350 – 256 = 94）。默认情况下，如果你不采取任何纠正措施，溢出/下溢条件会在没有错误的情况下发生。

要处理应用程序中的溢出或下溢条件，你有两个选择。第一个选择是利用你的智慧和编程技能手动处理所有溢出/下溢条件。当然，这种技术的问题在于你只是人类，即使你尽了最大努力，也可能导致错误逃脱你的眼睛。

值得庆幸的是，C# 提供了`checked`关键字。当你将一条语句（或一个语句块）包装在`checked`关键字的作用域内时，C# 编译器会发出额外的 CIL 指令，用于测试在将两个数值数据类型相加、相乘、相减或相除时可能发生的溢出条件。

如果发生溢出，你将收到一个运行时异常：`System.OverflowException`。第 7 章将详细检查结构化异常处理以及`try`和`catch`关键字的使用。在此，先不要过于纠结于细节，观察以下更新：

```csharp
static void ProcessBytes()
{
  byte b1 = 100;
  byte b2 = 250;

// This time, tell the compiler to add CIL code
  // to throw an exception if overflow/underflow
  // takes place.
  try
  {
    byte sum = checked((byte)Add(b1, b2));
    Console.WriteLine("sum = {0}", sum);
  }
  catch (OverflowException ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

请注意，`Add()`的返回值已被包装在`checked`关键字的作用域内。因为总和大于`byte`，这会触发一个运行时异常。注意通过`Message`属性打印出的错误消息。

```
Arithmetic operation resulted in an overflow.
```

如果你想对一段代码语句强制进行溢出检查，可以通过定义一个“checked 作用域”来实现，如下所示：

```csharp
try
{
  checked
  {
    byte sum = (byte)Add(b1, b2);
    Console.WriteLine("sum = {0}", sum);
  }
}
catch (OverflowException ex)
{
  Console.WriteLine(ex.Message);
}
```

无论哪种情况，相关代码都会自动评估可能的溢出条件，如果遇到溢出，则会触发溢出异常。

### 设置项目级溢出检查

如果你正在创建一个绝不允许发生静默溢出的应用程序，你可能会发现自己处于一个恼人的境地，需要将大量代码行包装在`checked`关键字的作用域内。作为替代方案，C# 编译器支持`/checked`标志。启用后，你所有的算术运算都将被评估是否溢出，而无需使用 C# 的`checked`关键字。如果发现溢出，你仍然会收到一个运行时异常。

要使用 Visual Studio 启用此标志，请打开项目的属性页，并在“生成”选项卡上单击“高级”按钮。在出现的对话框中，选中“检查算术上溢/下溢”复选框（参见图 3-3）。

![9781484213339_Fig03-03.jpg](img/image01699.jpeg)

图 3-3. 启用项目级溢出/下溢数据检查

在创建调试版本时，启用此设置会很有帮助。在所有的溢出异常都从代码库中消除后，你可以自由地为后续版本禁用`/checked`标志（这可以提高应用程序的运行时性能）。

### `unchecked`关键字

现在，假设你已经启用了这个项目级设置，如果你有一段代码块，其中数据丢失*是*可以接受的，你该怎么办？鉴于`/checked`标志会评估所有算术逻辑，C# 提供了`unchecked`关键字来在个案基础上禁用抛出溢出异常。此关键字的用法与`checked`关键字相同，你可以指定单个语句或一个语句块。

```csharp
// Assuming /checked is enabled,
// this block will not trigger
// a runtime exception.
unchecked
{
  byte sum = (byte)(b1 + b2);
  Console.WriteLine("sum = {0} ", sum);
}
```

所以，总结一下 C# 的`checked`和`unchecked`关键字：请记住，.NET 运行时的默认行为是忽略算术溢出/下溢。当你想要有选择地处理离散语句时，请使用`checked`关键字。如果你想在整个应用程序中捕获溢出错误，请启用`/checked`标志。最后，如果你有一段代码块，其中溢出是可以接受的（因此不应触发运行时异常），则可以使用`unchecked`关键字。

![Image](img/image01664.jpeg) **源代码** `TypeConversions` 项目位于`Chapter 3`子目录中。

## 理解隐式类型局部变量

在本章中，到目前为止，当你定义局部变量时，你已经*显式*指定了每个被声明变量的底层数据类型。
```

# C# 中的隐式类型变量

```csharp
static void DeclareExplicitVars()
{
  // Explicitly typed local variables
  // are declared as follows:
  // dataType variableName = initialValue;
  int myInt = 0;
  bool myBool = true;
  string myString = "Time, marches on...";
}
```

虽然许多人（包括作者本人）会认为始终显式指定每个变量的数据类型是一种好习惯，但 C# 语言确实提供了使用 `var` 关键字对局部变量进行*隐式类型化*。`var` 关键字可以用来代替指定特定的数据类型（如 `int`、`bool` 或 `string`）。当你这样做时，编译器将根据用于初始化局部数据点的初始值自动推断底层数据类型。

为了说明隐式类型化的作用，创建一个名为 `ImplicitlyTypedLocalVars` 的新控制台应用程序项目。请注意，先前方法中的局部变量现在可以如下声明：

```csharp
static void DeclareImplicitVars()
{
  // Implicitly typed local variables
  // are declared as follows:
  // var variableName = initialValue;
  var myInt = 0;
  var myBool = true;
  var myString = "Time, marches on...";
}
```

![Image](img/image01664.jpeg) **注意** 严格来说，`var` 并非 C# 关键字。允许声明名为 `var` 的变量、参数和字段，且不会产生编译时错误。然而，当 `var` 标记用作数据类型时，编译器会将其按上下文视为关键字。

在本例中，根据初始赋值，编译器能够推断出 `myInt` 实际上是 `System.Int32`，`myBool` 是 `System.Boolean`，而 `myString` 的类型确实是 `System.String`。你可以通过*反射*打印类型名称来验证这一点。你将在第 15 章中更详细地了解到，*反射*是在运行时确定类型构成的行为。例如，使用反射，你可以确定隐式类型局部变量的数据类型。用以下代码语句更新你的方法：

```csharp
static void DeclareImplicitVars()
{
  // 隐式类型局部变量。
  var myInt = 0;
  var myBool = true;
  var myString = "Time, marches on...";

  // 打印出底层类型。
  Console.WriteLine("myInt is a: {0}", myInt.GetType().Name);
  Console.WriteLine("myBool is a: {0}", myBool.GetType().Name);
  Console.WriteLine("myString is a: {0}", myString.GetType().Name);
}
```

![Image](img/image01664.jpeg) **注意** 请注意，你可以将这种隐式类型用于任何类型，包括数组、泛型类型（见第 9 章）以及你自己的自定义类型。在本书中，你还会看到隐式类型的其他示例。

如果你从 `Main()` 方法中调用 `DeclareImplicitVars()` 方法，将会看到如下输出：

```
***** Fun with Implicit Typing *****

myInt is a: Int32
myBool is a: Boolean
myString is a: String
```

## 隐式类型变量的限制

使用 `var` 关键字存在各种限制。首先，隐式类型*仅*适用于方法或属性作用域内的局部变量。使用 `var` 关键字定义自定义类型的返回值、参数或字段数据是非法的。例如，以下类定义将导致各种编译时错误：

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

此外，使用 `var` 关键字声明的局部变量*必须*在声明时立即赋初始值，并且*不能*将 `null` 作为初始值赋值。最后这个限制应该不难理解，因为编译器无法仅根据 `null` 推断出变量在内存中指向的类型。

```csharp
// 错误！必须赋值！
var myData;

// 错误！必须在声明时立即赋值！
var myInt;
myInt = 0;

// 错误！不能将 null 作为初始值赋值！
var myObj = null;
```

但是，允许在初始赋值后将推断出的局部变量赋值为 `null`（前提是它是一个引用类型）。

```csharp
// 正确，如果 SportsCar 是引用类型！
var myCar = new SportsCar();
myCar = null;
```

此外，允许将隐式类型局部变量的值赋给其他变量，无论这些变量是否是隐式类型的。

```csharp
// 同样正确！
var myInt = 0;
var anotherInt = myInt;

string myString = "Wake up!";
var myData = myString;
```

同时，允许将隐式类型局部变量返回给调用者，前提是方法的返回类型与 `var` 定义的数据点的底层类型相同。

```csharp
static int GetAnInt()
{
  var retVal = 9;
  return retVal;
}
```

## 隐式类型数据是强类型数据

请注意，局部变量的隐式类型会产生*强类型数据*。因此，使用 `var` 关键字*并非*与脚本语言（如 JavaScript 或 Perl）或 COM `Variant` 数据类型所使用的技术相同，在那些语言或类型中，变量在其程序生命周期内可以保存不同类型的值（通常称为*动态类型*）。

![Image](img/image01664.jpeg) **注意** C# 确实允许使用一个名为——你猜对了——`dynamic` 的关键字来实现动态类型。你将在第 16 章中了解语言的这一方面。

相反，类型推断保留了 C# 语言的强类型特性，并且仅在编译时影响变量的声明。之后，该数据点将被视为使用该类型声明的；将不同类型的值赋给该变量将导致编译时错误。

```csharp
static void ImplicitTypingIsStrongTyping()
{
  // 编译器知道 "s" 是一个 System.String。
  var s = "This variable can only hold string data!";
  s = "This is fine...";

  // 可以调用底层类型的任何成员。
  string upper = s.ToUpper();

  // 错误！不能将数值数据赋给字符串！
  s = 44;
}
```

## 隐式类型局部变量的实用性

现在你已经了解了声明隐式类型局部变量的语法，我相信你一定想知道何时使用这种结构。首先，仅仅为了使用 `var` 而用它来声明局部变量，几乎没有什么好处。这样做可能会让阅读你代码的人感到困惑，因为更难快速确定底层数据类型，从而更难理解变量的整体功能。所以，如果你知道自己需要一个 `int`，那就声明一个 `int`！

然而，正如你将在第 12 章中开始看到的，LINQ 技术集使用了*查询表达式*，这些表达式可以根据查询本身的格式生成动态创建的结果集。在这些情况下，隐式类型非常有用，因为你不需要显式定义查询可能返回的类型，在某些情况下，这实际上是不可能做到的。先不要纠结于下面的 LINQ 示例代码，看看你是否能找出 `subset` 的底层数据类型：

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
  Console.WriteLine();

  // 嗯...subset 是什么类型？
  Console.WriteLine("subset is a: {0}", subset.GetType().Name);
  Console.WriteLine("subset is defined in: {0}", subset.GetType().Namespace);
}
```

你可能会认为 `subset` 的数据类型是一个整数数组。看起来确实如此，但实际上，它是一个底层的 LINQ 数据类型，除非你长期使用 LINQ，或者你在 `ildasm.exe` 中打开编译后的映像，否则你永远不会知道。好消息是，当你使用 LINQ 时，你很少（如果有的话）关心查询返回值的底层类型；你只需将该值赋给一个隐式类型局部变量。

事实上，可以说你*唯一*需要使用 `var` 关键字的时候，就是定义从 LINQ 查询返回的数据时。记住，如果你知道自己需要一个 `int`，那就直接声明一个 `int`！大多数开发者认为，在生产代码中过度使用隐式类型（通过 `var` 关键字）是一种不良风格。

![Image](img/image01664.jpeg) **源代码** `ImplicitlyTypedLocalVars` 项目可以在第 3 章子目录中找到。