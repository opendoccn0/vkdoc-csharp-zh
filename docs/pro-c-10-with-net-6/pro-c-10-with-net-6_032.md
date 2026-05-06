# 第 12 章 ■ 委托、事件与 Lambda 表达式

##### 理解 Lambda 表达式

在结束对.NET 事件架构的探讨之前，你将学习 C#的*lambda 表达式*。如前所述，C#支持通过匿名方法将代码语句块直接分配给事件来实现"内联"事件处理，而无需构建独立的方法供底层委托调用。Lambda 表达式本质上是一种编写匿名方法的简洁方式，最终简化了你使用.NET 委托类型的方式。

为后续学习 lambda 表达式做好准备，请创建一个名为`LambdaExpressions`的新控制台应用程序项目。首先，考虑泛型`List<T>`类的`FindAll()`方法。当你需要从集合中提取子集时，可以调用此方法，其原型如下：

```
// System.Collections.Generic.List<T> 的方法
public List<T> FindAll(Predicate<T> match)
```

如你所见，该方法返回一个新的`List<T>`，代表数据的子集。同时请注意，`FindAll()`的唯一参数是类型为`System.Predicate<T>`的泛型委托。此委托类型可以指向任何返回`bool`且仅接受一个类型参数作为输入参数的方法。

```
// 此委托由 FindAll() 方法用于提取子集。
public delegate bool Predicate<T>(T obj);
```

调用`FindAll()`时，`List<T>`中的每个元素都会被传递给`Predicate<T>`对象所指向的方法。该方法的实现会执行某些计算，以判断传入数据是否符合条件，并返回`true`或`false`。如果该方法返回`true`，则该元素将被添加到代表子集的新`List<T>`中（明白了吗？）。

在了解 lambda 表达式如何简化`FindAll()`的使用之前，让我们先用传统方式直接使用委托对象来解决这个问题。在`Program.cs`文件中添加一个方法（命名为`TraditionalDelegateSyntax()`），该方法与`System.Predicate<T>`类型交互，以找出整数`List<T>`中的偶数。

```
using LambdaExpressions;

Console.WriteLine("***** 玩转 Lambda *****\n");

TraditionalDelegateSyntax();

Console.ReadLine();

static void TraditionalDelegateSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

    // 使用传统委托语法调用 FindAll()。
    Predicate<int> callback = IsEvenNumber;
    List<int> evenNumbers = list.FindAll(callback);

    Console.WriteLine("以下是偶数：");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}

// Predicate<> 委托的目标方法。
static bool IsEvenNumber(int i)
{
    // 是偶数吗？
    return (i % 2) == 0;
}
```

这里，你有一个方法（`IsEvenNumber()`），它通过 C#取模运算符`%`来检查传入的整数参数是否为偶数。如果运行应用程序，你会发现数字 20、4、8 和 44 会打印到控制台。

虽然这种传统的委托使用方法符合预期，但`IsEvenNumber()`方法仅在有限的情况下被调用——具体来说就是调用`FindAll()`时，这导致你背负了一个完整方法定义的包袱。虽然你可以将其设为局部函数，但如果改用匿名方法，代码会简洁得多。请考虑`Program.cs`文件中的以下新方法：

```
static void AnonymousMethodSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

    // 现在，使用匿名方法。
    List<int> evenNumbers =
        list.FindAll(delegate(int i) { return (i % 2) == 0; } );

    Console.WriteLine("以下是偶数：");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```



在这种情况下，与其直接创建一个`Predicate<T>`委托对象然后编写一个独立的方法，你可以匿名地内联一个方法。虽然这朝着正确的方向迈进了一步，但你仍然需要使用`delegate`关键字（或强类型的`Predicate<T>`），并且必须确保参数列表完全匹配。

```csharp
List<int> evenNumbers = list.FindAll(
    delegate(int i)
    {
        return (i % 2) == 0;
    }
);
```

第 12 章 ■ 委托、事件和 Lambda 表达式

*Lambda 表达式*可以进一步简化对`FindAll()`的调用。当你使用 lambda 语法时，底层委托对象完全无迹可寻。考虑以下添加到`Program.cs`文件中的新方法：

```csharp
static void LambdaExpressionSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

    // 现在，使用 C# lambda 表达式。
    List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);

    Console.WriteLine("Here are your even numbers:");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```

在这个例子中，请注意传递给`FindAll()`方法的相当奇怪的语句，这实际上是一个 lambda 表达式。在这个迭代中，完全没有`Predicate<T>`委托（或`delegate`关键字）的踪迹。你只指定了 lambda 表达式。

`i => (i % 2) == 0`

在我分解这个语法之前，首先要理解 lambda 表达式可以用于任何你原本会使用匿名方法或强类型委托的地方（通常按键次数少得多）。在底层，C#编译器会将表达式翻译成一个标准的匿名方法，该方法使用`Predicate<T>`委托类型（可以使用`ildasm.exe`或`reflector.exe`验证）。具体来说，以下代码语句：

```csharp
// 这个 lambda 表达式...
List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);
```

被编译成以下近似的 C#代码：

```csharp
// ...变成了这个匿名方法。
List<int> evenNumbers = list.FindAll(delegate (int i)
{
    return (i % 2) == 0;
});
```

**剖析 Lambda 表达式**

Lambda 表达式通过首先定义一个参数列表，后跟`=>`标记（C#中用于*lambda 演算*中 lambda 运算符的标记），再跟一组将处理这些参数的语句（或单个语句）来编写。从高层次来看，lambda 表达式可以理解如下：

`ArgumentsToProcess => StatementsToProcessThem`

第 12 章 ■ 委托、事件和 Lambda 表达式

在`LambdaExpressionSyntax()`方法中，分解如下：

```csharp
// "i" 是我们的参数列表。
// "(i % 2) == 0" 是处理 "i" 的语句集。
List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);
```

Lambda 表达式的参数可以是显式类型或隐式类型。目前，表示参数`i`（一个整数）的底层数据类型是隐式确定的。编译器可以根据整个 lambda 表达式的上下文和底层委托推断出`i`是一个整数。然而，也可以通过将数据类型和变量名包裹在一对括号中，显式定义表达式中每个参数的类型，如下所示：

```csharp
// 现在，显式声明参数类型。
List<int> evenNumbers = list.FindAll((int i) => (i % 2) == 0);
```

如你所见，如果 lambda 表达式只有一个隐式类型的参数，则可以从参数列表中省略括号。如果你想在 lambda 参数的使用上保持一致，你可以*始终*将参数列表包裹在括号内，得到如下表达式：

```csharp
List<int> evenNumbers = list.FindAll((i) => (i % 2) == 0);
```

最后，请注意当前表达式没有被包裹在括号中（你当然已经包裹了取模语句以确保它在相等性测试之前执行）。Lambda 表达式确实允许将语句包裹如下：



```csharp
// 现在，将表达式也包装起来。
List<int> evenNumbers = list.FindAll((i) => ((i % 2) == 0));
```

既然你已经了解了构建 Lambda 表达式的多种方式，那么如何用更人性化的语言来解读这个 Lambda 语句呢？抛开原始的数学逻辑，下面的解释更为贴切：

```csharp
// 我的参数列表（本例中是一个名为 i 的整数）
// 将由表达式 (i % 2) == 0 进行处理。
List<int> evenNumbers = list.FindAll((i) => ((i % 2) == 0));
```

###### 在多个语句中处理参数

第一个 Lambda 表达式是一个最终求值为布尔值的单条语句。然而，正如你所知，许多委托目标需要执行多条代码语句。因此，C# 允许你通过使用标准花括号指定一个代码块，来构建包含多条语句的 Lambda 表达式。请参考对 `LambdaExpressionSyntax()` 方法进行如下更新的示例：

```csharp
static void LambdaExpressionSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

    // 现在在一组代码语句中处理每个参数。
    List<int> evenNumbers = list.FindAll((i) =>
    {
        Console.WriteLine("i 的当前值为: {0}", i);
        bool isEven = ((i % 2) == 0);
        return isEven;
    });

    Console.WriteLine("以下是你的偶数：");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```

在这个例子中，参数列表（同样是一个名为 `i` 的整数）由一组代码语句进行处理。除了对 `Console.WriteLine()` 的调用外，取模语句被拆分为两条代码语句，以提高可读性。假设你在顶级语句中调用了本节中介绍的所有方法：

```csharp
Console.WriteLine("***** 玩转 Lambda *****\n");
TraditionalDelegateSyntax();
AnonymousMethodSyntax();
Console.WriteLine();
LambdaExpressionSyntax();
Console.ReadLine();
```

你将看到以下输出：

```
***** 玩转 Lambda *****
以下是你的偶数：
20 4 8 44
以下是你的偶数：
20 4 8 44
i 的当前值为: 20
i 的当前值为: 1
i 的当前值为: 4
i 的当前值为: 8
i 的当前值为: 9
i 的当前值为: 44
以下是你的偶数：
20 4 8 44
```

## 具有多个（或零个）参数的 Lambda 表达式

到目前为止，本章中看到的 Lambda 表达式都只处理单个参数。但这并非强制要求，Lambda 表达式也可以处理多个参数（或零个参数）。为了说明多个参数的第一种情况，请添加 `SimpleMath` 类型的以下实现：

```csharp
public class SimpleMath
{
    public delegate void MathMessage(string msg, int result);
    private MathMessage _mmDelegate;

    public void SetMathHandler(MathMessage target)
    {
        _mmDelegate = target;
    }

    public void Add(int x, int y)
    {
        _mmDelegate?.Invoke("加法已完成！", x + y);
    }
}
```

请注意，`MathMessage` 委托类型期望接收两个参数。要将其表示为 Lambda 表达式，代码可以编写如下：

```csharp
// 以 Lambda 表达式形式注册委托。
SimpleMath m = new SimpleMath();
m.SetMathHandler((msg, result) =>
{ Console.WriteLine("消息: {0}, 结果: {1}", msg, result); });

// 这将执行 Lambda 表达式。
m.Add(10, 10);
Console.ReadLine();
```

这里，你利用了类型推断，为简单起见，这两个参数并未进行强类型指定。不过，你也可以像下面这样调用 `SetMathHandler()`：

```csharp
m.SetMathHandler((string msg, int result) =>
{ Console.WriteLine("消息: {0}, 结果: {1}", msg, result); });
```

最后，如果你使用 Lambda 表达式与一个不接受任何参数的委托进行交互，可以通过提供一对空括号作为参数来实现。因此，假设你定义了以下委托类型：

```csharp
public delegate string VerySimpleDelegate();
```



```markdown
你可以像这样处理调用的结果：

```csharp
// 将“Enjoy your string!”打印到控制台。
VerySimpleDelegate d = new VerySimpleDelegate( () => {return "Enjoy your string!";} );
Console.WriteLine(d());
```

使用新的表达式语法，上一行可以写成这样：

```csharp
VerySimpleDelegate d2 = new VerySimpleDelegate(() => "Enjoy your string!");
```

也可以简化为：

```csharp
VerySimpleDelegate d3 = () => "Enjoy your string!";
```

## 在 Lambda 表达式中使用 `static`（C# 9.0 新特性）

由于 Lambda 表达式是委托的简写形式，因此 Lambda 也支持 `static` 关键字（自 C# 9.0 起）以及弃元（将在下一节介绍）。将以下代码添加到你的顶级语句中：

```csharp
var outerVariable = 0;
Func<int, int, bool> DoWork = (x,y) =>
{
    outerVariable++;
    return true;
};
DoWork(3,4);
Console.WriteLine("Outer variable now = {0}", outerVariable);
```

执行此代码时，它会输出以下内容：

```
***** Fun with Lambdas *****
Outer variable now = 1
```

如果你将 Lambda 更新为 `static`，则会收到编译错误，因为该表达式试图更新在外部作用域中声明的变量。

```csharp
var outerVariable = 0;
Func<int, int, bool> DoWork = static (x,y) =>
{
    // 编译错误，因为它访问了外部变量
    // outerVariable++;
    return true;
};
```

## 在 Lambda 表达式中使用弃元（C# 9.0 新特性）

与委托（以及 C# 9.0）一样，如果不需要 Lambda 表达式的输入变量，可以用弃元替换它们。与委托一样，也适用相同的注意事项。由于下划线（`_`）在 C# 的早期版本中是合法的变量标识符，因此必须与 Lambda 表达式一起使用两个或更多弃元。

```csharp
var outerVariable = 0;
Func<int, int, bool> DoWork = (x,y) =>
{
    outerVariable++;
    return true;
};
DoWork(_,_);
Console.WriteLine("Outer variable now = {0}", outerVariable);
```

## 使用 Lambda 表达式改造 `CarEvents` 示例

鉴于 Lambda 表达式的全部意义在于提供一种清晰、简洁的方式来定义匿名方法（从而间接简化委托的使用），让我们改造本章前面创建的 `CarEventArgs` 项目。以下是该项目 `Program.cs` 文件的简化版本，它使用 Lambda 表达式语法（而不是原始委托）来挂接从 `Car` 对象发送的每个事件：

```csharp
using CarEventsWithLambdas;

Console.WriteLine("***** More Fun with Lambdas *****\n");

// 像往常一样制造一辆汽车。
Car c1 = new Car("SlugBug", 100, 10);

// 使用 Lambda 挂接事件！
c1.AboutToBlow += (sender, e) => { Console.WriteLine(e.msg);};
c1.Exploded += (sender, e) => { Console.WriteLine(e.msg); };

// 加速（这将生成事件）。
Console.WriteLine("\n***** Speeding up *****");
for (int i = 0; i < 6; i++)
{
    c1.Accelerate(20);
}
Console.ReadLine();
```

## Lambda 和表达式体成员（C# 7.0 更新）

既然你已经理解了 Lambda 表达式及其工作原理，那么表达式体成员在底层是如何工作的就应该更清楚了。正如第 4 章所述，从 C# 6 开始，允许使用 `=>` 运算符来简化成员实现。具体来说，如果你有一个方法或属性（以及自定义运算符或转换例程；参见第 11 章），其实现恰好由一行代码组成，则无需通过花括号定义作用域。你可以利用 Lambda 运算符编写一个表达式体成员。在 C# 7 中，你还可以对类构造函数、终结器（参见第 9 章）以及属性成员的 `get` 和 `set` 访问器使用此语法。

请注意，这种新的简化语法可以在任何地方使用，即使你的代码与委托或事件完全无关。例如，如果你要构建一个简单的类来将两个数相加，你可能会这样写：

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

或者，你现在可以编写如下代码：

```csharp
class SimpleMath
{
    public int Add(int x, int y) => x + y;
    public void PrintSum(int x, int y) => Console.WriteLine(x + y);
}
```

理想情况下，此时你应该能够看到 Lambda 表达式的整体作用，并理解它们如何提供一种“函数式的方式”来处理匿名方法和委托类型。虽然 Lambda 运算符（`=>`）可能需要一点时间来适应，但请始终记住，Lambda 表达式可以分解为以下简单的等式：

```
ArgumentsToProcess =>
{
    // StatementsToProcessThem
}
```

或者，如果使用 `=>` 运算符来实现单行类型成员，则如下所示：

```
TypeMember => SingleCodeStatement
```

值得指出的是，LINQ 编程模型也大量使用 Lambda 表达式来帮助简化编码工作。你将从第 13 章开始研究 LINQ。

#### 总结

在本章中，你研究了几种多个对象可以参与双向对话的方式。首先，你了解了 C# 的 `delegate` 关键字，它用于间接构造一个派生自 `System.MulticastDelegate` 的类。正如你所看到的，委托对象维护了在被告知时要调用的方法。

然后，你研究了 C# 的 `event` 关键字，当它与委托类型结合使用时，可以简化将事件通知发送给等待的调用者的过程。正如通过生成的 CIL 所示，.NET 事件模型映射到对 `System.Delegate`/`System.MulticastDelegate` 类型的隐藏调用。从这个角度来看，C# 的 `event` 关键字完全是可选的，因为它只是为你节省了一些打字时间。此外，你还看到 C# 6.0 的空条件运算符简化了如何安全地向任何感兴趣的方触发事件。

本章还探讨了一个 C# 语言特性，称为*匿名方法*。使用这种语法结构，你可以将代码语句块直接关联到给定的事件。正如你所看到的，匿名方法可以自由地忽略事件发送的参数，并且可以访问定义方法的“外部变量”。你还研究了一种使用*方法组转换*来注册事件的简化方法。

最后，你通过研究 C# 的 *Lambda 运算符* `=>` 来结束本章。如所示，这种语法是编写匿名方法的一种很好的简写形式，其中可以将一组参数传递给一组语句进行处理。.NET 平台中任何接受委托对象作为参数的方法都可以替换为相关的 Lambda 表达式，这通常会大大简化你的代码库。

# 第 13 章
## LINQ to Objects

无论你使用 .NET 平台创建哪种类型的应用程序，你的程序在执行时肯定需要访问某种形式的数据。可以肯定的是，数据可以在许多位置找到，包括 XML 文件、关系数据库、内存中的集合和原始数组。从历史上看，根据所述数据的位置，程序员需要使用不同且不相关的 API。语言集成查询（LINQ）技术集最初在 .NET 3.5 中引入，提供了一种简洁、对称且强类型的方式来访问各种数据存储。在本章中，你将通过关注 LINQ to Objects 来开始研究 LINQ。

在深入探讨 LINQ to Objects 之前，本章的第一部分将快速回顾关键的 C#
```



