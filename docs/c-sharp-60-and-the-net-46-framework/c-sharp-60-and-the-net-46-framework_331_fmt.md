# 排版后的文档

为了结束对.NET 事件架构的探讨，你将学习 C#的`lambda 表达式`。正如刚才所解释的，C#支持通过匿名方法将代码语句块直接“内联”分配给事件来处理事件，而不是构建一个独立的方法供底层委托调用。Lambda 表达式不过是一种编写匿名方法的简洁方式，并最终简化了你使用.NET 委托类型的方式。

### 准备工作

为了为学习 lambda 表达式做好准备，创建一个名为`SimpleLambdaExpressions`的新控制台应用程序项目。首先，考虑泛型`List<T>`类的`FindAll()`方法。当你需要从集合中提取一个子集项时，可以调用此方法，其原型如下：

```csharp
// Method of the System.Collections.Generic.List<T> class.
public List<T> FindAll(Predicate<T> match)
```

如你所见，此方法返回一个新的`List<T>`，代表数据的子集。还要注意，`FindAll()`的唯一参数是一个类型为`System.Predicate<T>`的泛型委托。此委托类型可以指向任何返回`bool`且接受单个类型参数作为唯一输入参数的方法。

```csharp
// This delegate is used by FindAll() method
// to extract out the subset.
public delegate bool Predicate<T>(T obj);
```

当你调用`FindAll()`时，`List<T>`中的每个项都会被传递给由`Predicate<T>`对象指向的方法。该方法的实现会执行一些计算，以查看传入的数据是否符合必要的条件，并返回`true`或`false`。如果此方法返回`true`，该项将被添加到代表子集的新`List<T>`中（明白了吗？）。

### 使用传统委托语法

在你看到 lambda 表达式如何简化与`FindAll()`的交互之前，让我们先用长格式符号直接使用委托对象来解决这个问题。在你的`Program`类型中添加一个方法（命名为`TraditionalDelegateSyntax()`），该方法与`System.Predicate<T>`类型交互，以找出整数`List<T>`中的偶数。

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Fun with Lambdas *****\n");
    TraditionalDelegateSyntax();
    Console.ReadLine();
  }

  static void TraditionalDelegateSyntax()
  {
    // Make a list of integers.
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

    // Call FindAll() using traditional delegate syntax.
    Predicate<int> callback = IsEvenNumber;
    List<int> evenNumbers = list.FindAll(callback);

    Console.WriteLine("Here are your even numbers:");
    foreach (int evenNumber in evenNumbers)
    {
      Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
  }

  // Target for the Predicate<> delegate.
  static bool IsEvenNumber(int i)
  {
    // Is it an even number?
    return (i % 2) == 0;
  }
}
```

在这里，你有一个方法（`IsEvenNumber()`）负责通过 C#取模运算符`%`测试传入的整数参数是否为偶数。如果你执行应用程序，你会发现数字 20、4、8 和 44 会打印到控制台。

虽然这种使用委托的传统方法按预期工作，但`IsEvenNumber()`方法仅在有限的情况下被调用——具体来说就是当你调用`FindAll()`时，这让你背负了一个完整方法定义的包袱。

### 使用匿名方法

如果你改用匿名方法，你的代码会大大简化。考虑`Program`类的以下新方法：

```csharp
static void AnonymousMethodSyntax()
{
  // Make a list of integers.
  List<int> list = new List<int>();
  list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

  // Now, use an anonymous method.
  List<int> evenNumbers = list.FindAll(delegate(int i)
    { return (i % 2) == 0; } );

  Console.WriteLine("Here are your even numbers:");
  foreach (int evenNumber in evenNumbers)
  {
    Console.Write("{0}\t", evenNumber);
  }
  Console.WriteLine();
}
```

在这种情况下，你不再直接创建一个`Predicate<T>`委托对象然后编写一个独立的方法，而是能够内联一个匿名方法。虽然这是朝着正确方向迈出的一步，但你仍然需要使用`delegate`关键字（或强类型的`Predicate<T>`），并且必须确保参数列表完全匹配。

```csharp
List<int> evenNumbers = list.FindAll(
  delegate(int i)
  {
    return (i % 2) == 0;
  }
);
```

### 使用 Lambda 表达式

`Lambda 表达式`可以进一步简化对`FindAll()`的调用。当你使用 lambda 语法时，完全没有底层委托对象的痕迹。考虑`Program`类的以下新方法：

```csharp
static void LambdaExpressionSyntax()
{
  // Make a list of integers.
  List<int> list = new List<int>();
  list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

  // Now, use a C# lambda expression.
  List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);

  Console.WriteLine("Here are your even numbers:");
  foreach (int evenNumber in evenNumbers)
  {
    Console.Write("{0}\t", evenNumber);
  }
  Console.WriteLine();
}
```

在这种情况下，请注意传入`FindAll()`方法的相当奇怪的代码语句，这实际上是一个 lambda 表达式。在这个示例的迭代中，完全没有`Predicate<T>`委托（或`delegate`关键字）的痕迹。你只指定了 lambda 表达式。

```csharp
i => (i % 2) == 0
```

在我分解这个语法之前，首先要理解 lambda 表达式可以用于任何你使用匿名方法或强类型委托的地方（通常按键次数少得多）。在底层，C#编译器会将表达式翻译成一个使用`Predicate<T>`委托类型的标准匿名方法（可以使用`ildasm.exe`或`reflector.exe`验证）。具体来说，以下代码语句：

```csharp
// This lambda expression...
List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);
```

被编译成以下近似的 C#代码：

```csharp
// ...becomes this anonymous method.
List<int> evenNumbers = list.FindAll(delegate (int i)
{
  return (i % 2) == 0;
});
```

## 剖析 Lambda 表达式

Lambda 表达式首先定义一个参数列表，后跟`=>`标记（C#中用于 lambda 运算符的标记，源自`lambda 演算`），再后跟一组将处理这些参数的语句（或单个语句）。从高层次来看，lambda 表达式可以理解如下：

```
ArgumentsToProcess => StatementsToProcessThem
```

# Lambda 表达式详解

在`LambdaExpressionSyntax()`方法中，分解如下：

```csharp
// "i" is our parameter list.
// "(i % 2) == 0" is our statement set to process "i".
List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);
```

Lambda 表达式的参数可以是显式类型或隐式类型。目前，表示`i`参数（一个整数）的底层数据类型是隐式确定的。编译器能够根据整个 lambda 表达式和底层委托的上下文推断出`i`是一个整数。然而，也可以通过将数据类型和变量名包裹在一对圆括号中，显式定义表达式中每个参数的类型，如下所示：

```csharp
// Now, explicitly state the parameter type.
List<int> evenNumbers = list.FindAll((int i) => (i % 2) == 0);
```

如你所见，如果 lambda 表达式有一个单一的隐式类型参数，参数列表中的圆括号可以省略。如果你想在 lambda 参数的使用上保持一致，你可以*始终*将参数列表包裹在圆括号内，得到如下表达式：

```csharp
List<int> evenNumbers = list.FindAll((i) => (i % 2) == 0);
```

最后，请注意，当前表达式尚未用括号括起来（当然，您已经将取模语句括起来以确保它在相等性测试之前执行）。Lambda 表达式确实允许将语句包裹如下：

```csharp
// 现在，也包裹表达式。
List<int> evenNumbers = list.FindAll((i) => ((i % 2) == 0));
```

现在您已经了解了构建 Lambda 表达式的各种方式，如何用人类友好的术语来解读这个 Lambda 语句呢？抛开原始的数学逻辑，以下解释更为贴切：

```csharp
// 我的参数列表（本例中是一个名为 i 的整数）
// 将由表达式 (i % 2) == 0 处理。
List<int> evenNumbers = list.FindAll((i) => ((i % 2) == 0));
```

## 在多条语句中处理参数

第一个 Lambda 表达式是一个最终求值为布尔值的单条语句。然而，如您所知，许多委托目标必须执行多条代码语句。为此，C# 允许您使用多语句块构建 Lambda 表达式。当您的表达式必须使用多行代码处理参数时，可以通过使用预期的花括号来为这些语句定义作用域。请考虑对 `LambdaExpressionSyntax()` 方法进行如下示例更新：

```csharp
static void LambdaExpressionSyntax()
{
  // 创建一个整数列表。
  List<int> list = new List<int>();
  list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

  // 现在在一组代码语句中处理每个参数。
  List<int> evenNumbers = list.FindAll((i) =>
  {
    Console.WriteLine("value of i is currently: {0}", i);
    bool isEven = ((i % 2) == 0);
    return isEven;
  });

  Console.WriteLine("Here are your even numbers:");
  foreach (int evenNumber in evenNumbers)
  {
    Console.Write("{0}\t", evenNumber);
  }
  Console.WriteLine();
}
```

在本例中，参数列表（同样是一个名为 `i` 的整数）由一组代码语句处理。除了对 `Console.WriteLine()` 的调用外，取模语句被拆分为两条代码语句以提高可读性。假设本节中您看到的每个方法都是从 `Main()` 中调用的：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Lambdas *****\n");
  TraditionalDelegateSyntax();
  AnonymousMethodSyntax();
  Console.WriteLine();
  LambdaExpressionSyntax();
  Console.ReadLine();
}
```

您将看到以下输出：

```
***** Fun with Lambdas *****
Here are your even numbers:
20      4       8       44
Here are your even numbers:
20      4       8       44
value of i is currently: 20
value of i is currently: 1
value of i is currently: 4
value of i is currently: 8
value of i is currently: 9
value of i is currently: 44
Here are your even numbers:
20      4       8       44
```

![Image](img/image01664.jpeg) **源代码**  `SimpleLambdaExpressions` 项目位于 `第 10 章` 子目录中。

## 具有多个（或零个）参数的 Lambda 表达式

您在此处看到的 Lambda 表达式处理的是单个参数。然而，这并不是必须的，Lambda 表达式可以处理多个参数（或不处理任何参数）。为了说明第一种情况，创建一个名为 `LambdaExpressionsMultipleParams` 的控制台应用程序项目。接下来，假设 `SimpleMath` 类型具有以下形式：

```csharp
public class SimpleMath
{
  public delegate void MathMessage(string msg, int result);
  private MathMessage mmDelegate;

  public void SetMathHandler(MathMessage target)
  { mmDelegate = target; }

  public void Add(int x, int y)
  {
    mmDelegate?.Invoke("Adding has completed!", x + y);
  }
}
```

请注意，`MathMessage` 委托类型期望两个参数。为了将它们表示为 Lambda 表达式，`Main()` 方法可以编写如下：

```csharp
static void Main(string[] args)
{
  // 使用 Lambda 表达式注册委托。
  SimpleMath m = new SimpleMath();
  m.SetMathHandler((msg, result) =>
    { Console.WriteLine("Message: {0}, Result: {1}", msg, result); });

  // 这将执行 Lambda 表达式。
  m.Add(10, 10);
  Console.ReadLine();
}
```

这里，您利用了类型推断，为简单起见，两个参数没有进行强类型化。但是，您可以像下面这样调用 `SetMathHandler()`：

```csharp
m.SetMathHandler((string msg, int result) =>
  { Console.WriteLine("Message: {0}, Result: {1}", msg, result); });
```

最后，如果您使用 Lambda 表达式与不接受任何参数的委托进行交互，可以通过提供一对空括号作为参数来实现。因此，假设您定义了以下委托类型：

```csharp
public delegate string VerySimpleDelegate();
```

您可以像下面这样处理调用的结果：

```csharp
// 向控制台输出 "Enjoy your string!"。
VerySimpleDelegate d = new VerySimpleDelegate( () => { return "Enjoy your string!"; } );
Console.WriteLine(d());
```

![Image](img/image01664.jpeg) **源代码**  `LambdaExpressionsMultipleParams` 项目位于 `第 10 章` 子目录中。

## 使用 Lambda 表达式改造 CarEvents 示例

# Lambda 表达式与事件处理

鉴于 Lambda 表达式的全部意义在于提供一种干净、简洁的方式来定义匿名方法（从而间接简化与委托的工作），让我们改造本章前面创建的 `CarEventArgs` 项目。以下是该项目 `Program` 类的简化版本，它使用 Lambda 表达式语法（而不是原始委托）来挂钩从 `Car` 对象发送的每个事件：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** More Fun with Lambdas *****\n");

  // 像往常一样制造一辆汽车。
  Car c1 = new Car("SlugBug", 100, 10);

  // 使用 Lambda 挂钩事件！
  c1.AboutToBlow += (sender, e) => { Console.WriteLine(e.msg); };
  c1.Exploded += (sender, e) => { Console.WriteLine(e.msg); };

  // 加速（这将生成事件）。
  Console.WriteLine("\n***** Speeding up *****");
  for (int i = 0; i < 6; i++)
    c1.Accelerate(20);

  Console.ReadLine();
}
```

## Lambda 与单语句成员实现

关于 C# Lambda 运算符的最后一点是，从 .NET 4.6 开始，现在允许使用 `=>` 运算符来简化某些（但不是全部）成员实现。具体来说，如果您有一个方法或属性（以及自定义运算符或转换例程；请参阅第 11 章），其实现恰好由单行代码组成，则无需通过花括号定义作用域。您可以改用 Lambda 运算符。

考虑前面的代码示例，您在其中编写了代码来处理 `AboutToBlow` 和 `Exploded` 事件。请注意，您定义了一个花括号作用域来包含 `Console.WriteLine()` 方法调用。如果您愿意，现在可以简单地编写如下代码：

```csharp
c1.AboutToBlow += (sender, e) => Console.WriteLine(e.msg);
c1.Exploded += (sender, e) => Console.WriteLine(e.msg);
```

但请注意，这种新的简化语法可以在任何地方使用，即使您的代码与委托或事件完全无关。例如，如果您要构建一个简单的类来将两个数相加，您可以编写如下代码：

```csharp
class SimpleMath
{
  public int Add(int x, int y)
  {
    return x + y;
  }

  public void PrintSum(int x, int y)
  {
    Console.WriteLine(x + y);
  }
}
```

或者，您现在可以编写如下代码：

```csharp
class SimpleMath
{
  public int Add(int x, int y) => x + y;
  public void PrintSum(int x, int y) => Console.WriteLine(x + y);
}
```

理想情况下，此时你应该已经看到了 Lambda 表达式的整体作用，并理解了它们如何提供一种“函数式方式”来处理匿名方法和委托类型。虽然 Lambda 运算符（`=>`）可能需要一些时间来适应，但请始终记住，Lambda 表达式可以分解为以下简单的等式：

```
ArgumentsToProcess => StatementsToProcessThem
```

或者，如果使用 `=>` 运算符来实现单行类型成员，则如下所示：

```
TypeMember => SingleCodeStatement
```

值得指出的是，LINQ 编程模型也大量使用 Lambda 表达式来简化编码工作。你将从第 12 章开始学习 LINQ。

![Image](img/image01664.jpeg) **源代码** `CarEventsWithLambdas` 项目位于第 10 章子目录中。

## 总结

在本章中，你研究了多个对象参与双向对话的多种方式。首先，你了解了 C# `delegate` 关键字，它用于间接构造派生自 `System.MulticastDelegate` 的类。如你所见，委托对象维护一个方法列表，当被告知时调用这些方法。这些调用可以同步（使用 `Invoke()` 方法）或异步（通过 `BeginInvoke()` 和 `EndInvoke()` 方法）进行。同样，.NET 委托类型的异步特性将在第 19 章中讨论。

然后，你研究了 C# `event` 关键字，当与委托类型结合使用时，它可以简化将事件通知发送给等待调用方的过程。如生成的 CIL 所示，.NET 事件模型映射到 `System.Delegate`/`System.MulticastDelegate` 类型上的隐藏调用。从这个角度来看，C# `event` 关键字完全是可选的，因为它只是节省了你一些打字时间。此外，你还看到 C# 6.0 的空条件运算符简化了如何安全地向任何感兴趣方触发事件。

本章还探讨了一种称为*匿名方法*的 C# 语言特性。使用这种语法结构，你可以将代码语句块直接关联到给定事件。如你所见，匿名方法可以自由忽略事件发送的参数，并且可以访问定义方法的“外部变量”。你还研究了一种使用*方法组转换*注册事件的简化方法。

最后，你通过研究 C# *Lambda 运算符* `=>` 结束了本章。如所示，这种语法是编写匿名方法的一种很好的简写符号，其中可以将一组参数传递给一组语句进行处理。.NET 平台中任何接受委托对象作为参数的方法都可以替换为相关的 Lambda 表达式，这通常会大大简化你的代码库。