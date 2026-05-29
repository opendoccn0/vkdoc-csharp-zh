# 16. 动态类型和动态语言运行时

.NET 4.0 为 C#语言引入了一个新关键字，即`dynamic`。这个关键字允许你将类似脚本的行为融入到强类型的类型安全、分号和花括号的世界中。使用这种松散类型，你可以大大简化一些复杂的编码任务，并且还能获得与许多.NET 动态语言互操作的能力。

在本章中，你将了解 C# `dynamic`关键字，并理解如何使用动态语言运行时（DLR）将松散类型的调用映射到正确的内存对象。在了解了 DLR 提供的服务之后，你将看到使用动态类型来简化执行后期绑定方法调用（通过反射服务）以及与遗留 COM 库轻松通信的示例。

> **注意**
> 不要将 C# `dynamic`关键字与动态程序集的概念混淆（参见第 18 章）。虽然你可以在构建动态程序集时使用`dynamic`关键字，但这两个概念最终是独立的。

## C# `dynamic`关键字的作用

在第 3 章中，你了解了`var`关键字，它允许你以这样一种方式定义局部变量：底层数据类型在编译时根据初始赋值确定（回想一下，这称为隐式类型）。一旦完成了这个初始赋值，你就有了一个强类型变量，任何尝试分配不兼容的值都会导致编译器错误。

要开始研究 C# `dynamic`关键字，请创建一个名为`DynamicKeyword`的新控制台应用程序项目。现在，在你的`Program`类中编写以下方法，并验证如果取消注释，最后的代码语句确实会触发编译时错误：

```csharp
static void ImplicitlyTypedVariable()
{
    // a 是 List<int> 类型。
    var a = new List<int> { 90 };
    // 这会导致编译时错误！
    // a = "Hello";
}
```

仅仅为了使用隐式类型而使用它，有些人认为这是一种不好的风格（如果你知道你需要一个`List<int>`，就直接声明一个`List<int>`）。然而，正如你在第 12 章中看到的，隐式类型在 LINQ 中很有用，因为许多 LINQ 查询会返回匿名类的枚举（通过投影），你无法直接在 C#代码中声明这些匿名类。但是，即使在这种情况下，隐式类型的变量实际上仍然是强类型的。

与此相关的是，正如你在第 6 章中学到的，`System.Object`是.NET Framework 中最顶层的父类，可以表示任何东西。同样，如果你声明一个`object`类型的变量，你拥有一个强类型的数据；然而，它在内存中指向的内容可以根据你对引用的赋值而不同。要访问对象引用在内存中指向的成员，你需要执行显式转换。

假设你有一个简单的类名为`Person`，它定义了两个自动属性（`FirstName`和`LastName`），这两个属性都封装了一个`string`。现在，观察以下代码：

```csharp
static void UseObjectVarible()
{
    // Assume we have a class named Person.
    object o = new Person() { FirstName = "Mike", LastName = "Larson" };
    // Must cast object as Person to gain access
    // to the Person properties.
    Console.WriteLine("Person's first name is {0}", ((Person)o).FirstName);
}
```

自.NET 4.0 发布以来，C#语言引入了一个名为`dynamic`的关键字。从高层次来看，你可以将`dynamic`关键字视为`System.Object`的一种特殊形式，因为任何值都可以赋值给动态数据类型。乍一看，这可能会让人感到非常困惑，因为现在似乎有三种方式来定义其底层类型未在代码库中直接指示的数据。例如，以下方法：

```csharp
static void PrintThreeStrings()
{
    var s1 = "Greetings";
    object s2 = "From";
    dynamic s3 = "Minneapolis";
    Console.WriteLine("s1 is of type: {0}", s1.GetType());
    Console.WriteLine("s2 is of type: {0}", s2.GetType());
    Console.WriteLine("s3 is of type: {0}", s3.GetType());
}
```

如果从`Main()`中调用，将打印出以下内容：

```
s1 is of type: System.String
s2 is of type: System.String
s3 is of type: System.String
```

动态变量与通过隐式声明或`System.Object`引用声明的变量相比，其最大（非常）不同之处在于它不是强类型的。换句话说，动态数据不是静态类型的。就 C#编译器而言，使用`dynamic`关键字声明的数据点可以初始赋值为任何值，并且在其生命周期内可以重新赋值为任何新的（可能不相关的）值。考虑以下方法及其输出结果：

```csharp
static void ChangeDynamicDataType()
{
    // Declare a single dynamic data point
    // named "t".
    dynamic t = "Hello!";
    Console.WriteLine("t is of type: {0}", t.GetType());
    t = false;
    Console.WriteLine("t is of type: {0}", t.GetType());
    t = new List<int>();
    Console.WriteLine("t is of type: {0}", t.GetType());
}
```

```
t is of type: System.String
t is of type: System.Boolean
t is of type: System.Collections.Generic.List`1[System.Int32]
```

在目前的研究阶段，请注意，如果你将变量`t`声明为`System.Object`，上述代码也会以完全相同的方式编译和执行。然而，你很快就会看到，`dynamic`关键字提供了许多额外的功能。

## 调用动态声明数据的成员

鉴于动态变量可以随时呈现任何类型的身份（就像`System.Object`类型的变量一样），你接下来可能会想到的问题是：如何调用动态变量上的成员（属性、方法、索引器、注册事件等）。从语法上讲，这看起来并没有什么不同。只需对动态数据变量应用点运算符，指定一个公共成员，并提供任何参数（如果需要）。

但是（这是一个非常重大的“但是”），你指定的成员的有效性不会被编译器检查！请记住，与定义为`System.Object`的变量不同，动态数据不是静态类型的。直到运行时，你才会知道所调用的动态数据是否支持指定的成员、是否传递了正确的参数、成员名称是否拼写正确等等。因此，尽管看起来很奇怪，但以下方法可以完美编译：

```csharp
static void InvokeMembersOnDynamicData()
{
    dynamic textData1 = "Hello";
    Console.WriteLine(textData1.ToUpper());
    // You would expect compiler errors here!
    // But they compile just fine.
    Console.WriteLine(textData1.toupper());
    Console.WriteLine(textData1.Foo(10, "ee", DateTime.Now));
}
```

注意对`WriteLine()`的第二次调用，它试图在动态数据点上调用一个名为`toupper()`的方法（注意大小写错误——应该是`ToUpper()`）。如你所见，`textData1`是`string`类型，因此，你知道它没有这个全小写字母的方法名。此外，`string`当然也没有一个名为`Foo()`的方法，该方法接受`int`、`string`和`DataTime`对象！

尽管如此，C#编译器是满意的。但是，如果你从`Main()`中调用此方法，你将得到类似于以下输出的运行时错误：

```
Unhandled Exception: Microsoft.CSharp.RuntimeBinder.RuntimeBinderException:
'string' does not contain a definition for 'toupper'
```

调用动态数据成员与强类型数据成员的另一个明显区别是，当你对动态数据应用点运算符时，你不会看到预期的 Visual Studio IntelliSense。IDE 将允许你输入任何你能想到的成员名称。

# C#中的动态数据与dynamic关键字

动态数据无法使用 IntelliSense 是合理的。但是，请记住，这意味着你在这些数据点上输入 C#代码时需要格外小心。任何拼写错误或成员大小写不正确都会引发运行时错误，具体来说是`RuntimeBinderException`类的实例。

### Microsoft.CSharp.dll 程序集的作用

当你创建一个新的 Visual Studio C#项目时，你会自动获得一个对名为`Microsoft.CSharp.dll`的程序集的引用（你可以通过查看解决方案资源管理器的“引用”文件夹来亲自确认）。这个库很小，只定义了一个命名空间（`Microsoft.CSharp.RuntimeBinder`），其中包含两个类（见图 16-1）。

![A340876_8_En_16_Fig1_HTML.jpg](img/A340876_8_En_16_Fig1_HTML.jpg)

图 16-1. `Microsoft.CSharp.dll`程序集

从它们的名称可以看出，这两个类都是强类型异常。最常见的类`RuntimeBinderException`表示当你尝试调用动态数据类型上实际不存在的成员时（如`toupper()`和`Foo()`方法的情况）会抛出的错误。如果你为确实存在的成员指定了错误的参数数据，也会引发同样的错误。

由于动态数据非常不稳定，每当你调用使用 C# `dynamic`关键字声明的变量上的成员时，你可以将这些调用包装在适当的`try`/`catch`块中，并以优雅的方式处理错误，如下所示：

```csharp
static void InvokeMembersOnDynamicData()
{
    dynamic textData1 = "Hello";
    try
    {
        Console.WriteLine(textData1.ToUpper());
        Console.WriteLine(textData1.toupper());
        Console.WriteLine(textData1.Foo(10, "ee", DateTime.Now));
    }
    catch (Microsoft.CSharp.RuntimeBinder.RuntimeBinderException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

如果你再次调用此方法，你会发现对`ToUpper()`（注意大写的 T 和 U）的调用可以正常工作；但是，随后你会看到错误数据显示在控制台上。

```
HELLO
'string' does not contain a definition for 'toupper'
```

当然，将所有动态方法调用包装在`try`/`catch`块中的过程相当繁琐。只要你注意拼写和参数传递，这并非必需。但是，当你可能事先不知道目标类型上是否存在某个成员时，捕获异常会非常方便。

### `dynamic`关键字的范围

回想一下，隐式类型数据（使用`var`关键字声明）仅适用于成员作用域内的局部变量。`var`关键字永远不能用作返回值、参数或类/结构的成员。然而，`dynamic`关键字并非如此。考虑以下类定义：

```csharp
class VeryDynamicClass
{
    // 一个动态字段。
    private static dynamic myDynamicField;
    // 一个动态属性。
    public dynamic DynamicProperty { get; set; }
    // 动态返回类型和动态参数类型。
    public dynamic DynamicMethod(dynamic dynamicParam)
    {
        // 一个动态局部变量。
        dynamic dynamicLocalVar = "Local variable";
        int myInt = 10;
        if (dynamicParam is int)
        {
            return dynamicLocalVar;
        }
        else
        {
            return myInt;
        }
    }
}
```

现在你可以像预期那样调用这些公共成员了；然而，由于你操作的是动态方法和属性，你无法完全确定数据类型会是什么！可以肯定的是，`VeryDynamicClass` 的定义在实际应用中可能没什么用，但它确实说明了你可以应用这个 C# 关键字的范围。

### `dynamic` 关键字的限制

虽然可以使用 `dynamic` 关键字定义很多东西，但其用法也存在一些限制。虽然这些限制并非致命问题，但要知道，动态数据项在调用方法时不能使用 lambda 表达式或 C# 匿名方法。例如，即使目标方法确实接受一个以 `string` 值为参数并返回 `void` 的委托参数，以下代码也总会导致错误：

```csharp
dynamic a = GetDynamicObject();
// 错误！动态数据上的方法不能使用 lambda！
a.Method(arg => Console.WriteLine(arg));
```

要规避这个限制，你需要直接使用底层委托，采用第 10 章中描述的技术。另一个限制是动态数据点无法理解任何扩展方法（参见第 11 章）。不幸的是，这也包括来自 LINQ API 的任何扩展方法。因此，用 `dynamic` 关键字声明的变量在 LINQ to Objects 和其他 LINQ 技术中的用途有限。

```csharp
dynamic a = GetDynamicObject();
// 错误！动态数据找不到 Select() 扩展方法！
var data = from d in a select d;
```

### `dynamic` 关键字的实际用途

鉴于动态数据不是强类型的，在编译时不会被检查，无法触发 IntelliSense，也不能成为 LINQ 查询的目标，你完全有理由认为仅仅为了使用而使用 `dynamic` 关键字是一种糟糕的编程实践。

然而，在某些情况下，`dynamic` 关键字可以大幅减少你需要手动编写的代码量。具体来说，如果你正在构建一个大量使用后期绑定（通过反射）的 .NET 应用程序，`dynamic` 关键字可以节省你的编码时间。同样，如果你正在构建一个需要与旧版 COM 库（例如 Microsoft Office 产品）通信的 .NET 应用程序，你可以通过 `dynamic` 关键字大大简化代码库。最后举个例子，使用 MVC 设计模式构建的网站经常使用 `ViewBag` 类型，也可以通过 `dynamic` 关键字以简化的方式访问它。

像任何“捷径”一样，你需要权衡利弊。使用 `dynamic` 关键字是在代码简洁性和类型安全性之间的一种权衡。虽然 C# 本质上是一种强类型语言，但你可以在逐个调用的基础上选择启用（或禁用）动态行为。始终记住，你永远不需要使用 `dynamic` 关键字。你总是可以通过手动编写替代代码（通常代码量会多得多）来达到相同的最终结果。

#### 源代码

你可以在第 `16` 章的子目录中找到 `DynamicKeyword` 项目。

### 动态语言运行时的作用

既然你已经更好地理解了“动态数据”的含义，让我们来了解它是如何被处理的。自 .NET 4.0 发布以来，公共语言运行时 (CLR) 得到了一个名为动态语言运行时 (DLR) 的补充运行时环境的支持。“动态运行时”的概念当然并不新鲜。事实上，许多编程语言，如 JavaScript、LISP、Ruby 和 Python，已经使用它多年了。简而言之，动态运行时允许动态语言完全在运行时发现类型，而无需编译时检查。

如果你有强类型语言（包括没有动态类型的 C#）的背景，这种运行时的概念可能看起来不太理想。毕竟，你通常希望尽可能收到编译时错误，而不是运行时错误。尽管如此，动态语言/运行时确实提供了一些有趣的功能，包括以下内容：

- 极其灵活的代码库。你可以在不大量更改数据类型的情况下重构代码。

- 一种与在不同平台和编程语言中构建的多种对象类型进行互操作的简单方法。

- 一种在运行时在内存中向类型添加或删除成员的方法。

DLR 的一个作用是使各种动态语言能够在 .NET 运行时上运行，并让它们能够与其他 .NET 代码进行互操作。这些语言存在于一个动态世界中，类型完全在运行时发现。然而，这些语言可以访问丰富的 .NET 基类库。更棒的是，由于包含了 `dynamic` 关键字，它们的代码库可以与 C# 互操作（反之亦然）。

> **注意**
>
> 本章不会讨论如何使用 DLR 与动态语言集成。

### 表达式树的作用

DLR 利用表达式树以中立的方式捕获动态调用的含义。例如，当 DLR 遇到一些 C# 代码，如下所示：

```csharp
dynamic d = GetSomeData();
d.SuperMethod(12);
```

它会自动构建一个表达式树，其效果相当于：“在对象 `d` 上调用名为 `SuperMethod` 的方法，并传入数字 `12` 作为参数。” 这些信息（正式称为有效负载）随后被传递给正确的运行时绑定器，该绑定器可能是 C# 动态绑定器、IronPython 动态绑定器，甚至（稍后会解释）是旧的 COM 对象。

从这里开始，请求被映射到目标对象所需的调用结构中。这些表达式树的好处（除了你不需要手动创建它们之外）在于，这允许你编写固定的 C# 代码语句，而无需担心底层目标实际上是什么（COM 对象、IronPython、IronRuby 代码库等）。图 16-2 从高层次说明了表达式树的概念。

![A340876_8_En_16_Fig2_HTML.jpg](img/A340876_8_En_16_Fig2_HTML.jpg)

**图 16-2.** 表达式树以中立术语捕获动态调用，并由绑定器处理

### `System.Dynamic` 命名空间的作用

`System.Core.dll` 程序集包含一个名为 `System.Dynamic` 的命名空间。说实话，你很可能永远不需要使用这里面的类型。然而，如果你是一个语言供应商，想要让你的动态语言与 DLR 交互，你可以利用 `System.Dynamic` 命名空间来构建自定义的运行时绑定器。

再次强调，在本书中你不需要直接深入研究 `System.Dynamic` 的类型；不过，如果你感兴趣，可以随时使用 .NET Framework 4.7 SDK 文档来查阅它。出于实用目的，只需知道这个命名空间提供了必要的基础设施，使动态语言能够“感知 .NET”。

### 表达式树的动态运行时查找

如前所述，DLR 会将表达式树传递给目标对象；不过，这种调度会受到几个因素的影响。如果动态数据类型在内存中指向一个 COM 对象，表达式树会被发送到一个名为 `IDispatch` 的低级 COM 接口。你可能知道，这个接口是 COM 实现其自身动态服务集的方式。然而，COM 对象可以在不使用 DLR 或 C# `dynamic` 关键字的情况下在 .NET 应用程序中使用。但这样做（正如你将看到的）往往会导致 C# 编码更加复杂。

如果动态数据不指向 COM 对象，表达式树可能会被传递给一个实现了 `IDynamicObject` 接口的对象。该接口在幕后被用来允许某种语言（例如 IronRuby）获取 DLR 表达式树并将其映射到 Ruby 特定的内容。

最后，如果动态数据指向的对象既不是 COM 对象，也没有实现 `IDynamicObject`，那么该对象就是一个普通的、日常的 .NET 对象。在这种情况下，表达式树会被分派给 C# 运行时绑定器进行处理。将表达式树映射到 .NET 特定内容的过程涉及反射服务。

在表达式树被给定的绑定器处理之后，动态数据将被解析为真实的内存中数据类型，然后使用任何必要的参数调用正确的方法。现在，让我们看看 DLR 的一些实际用途，从简化后期绑定的 .NET 调用开始。

### 使用动态类型简化后期绑定调用

你可能决定使用 `dynamic` 关键字的一个场景是当你使用反射服务时，特别是在进行后期绑定方法调用时。在第 15 章中，你看到了几个这种类型的方法调用何时有用的例子，最常见的是在构建某种可扩展应用程序时。那时，你学习了如何使用 `Activator.CreateInstance()` 方法创建一个 `object`，对于这个对象，你在编译时一无所知（除了它的显示名称）。然后你可以利用 `System.Reflection` 命名空间中的类型通过后期绑定来调用成员。回顾第 15 章中的以下示例：

```
static void CreateUsingLateBinding(Assembly asm)
{
try
{
// 获取 Minivan 类型的元数据。
Type miniVan = asm.GetType("CarLibrary.MiniVan");
// 动态创建 Minivan。
object obj = Activator.CreateInstance(miniVan);
// 获取 TurboBoost 的信息。
MethodInfo mi = miniVan.GetMethod("TurboBoost");
// 调用方法（"null" 表示无参数）。
mi.Invoke(obj, null);
}
catch (Exception ex)
{
Console.WriteLine(ex.Message);
}
}
```

虽然这段代码按预期工作，但你可能会同意它有点笨拙。在这里，你必须手动使用 `MethodInfo` 类，手动查询元数据等等。以下是同一方法的另一个版本，现在使用 C# `dynamic` 关键字和 DLR：

```
static void InvokeMethodWithDynamicKeyword(Assembly asm)
{
try
{
// 获取 Minivan 类型的元数据。
Type miniVan = asm.GetType("CarLibrary.MiniVan");
// 动态创建 Minivan 并调用方法！
dynamic obj = Activator.CreateInstance(miniVan);
obj.TurboBoost();
}
catch (Exception ex)
{
Console.WriteLine(ex.Message);
}
}
```

通过使用 `dynamic` 关键字声明 `obj` 变量，反射的重活都由 DLR 代劳了。

### 利用 dynamic 关键字传递参数

当你需要对带参数的方法进行后期绑定调用时，DLR 的实用性变得更加明显。当你使用“长格式”反射调用时，参数需要被打包成一个 `objects` 数组，然后传递给 `MethodInfo` 的 `Invoke()` 方法。

为了用一个新示例来说明，首先创建一个名为 `LateBindingWithDynamic` 的新 C# 控制台应用程序项目。接下来，向当前解决方案添加一个类库项目（使用“文件” ➤ “添加” ➤ “新建项目”菜单选项），命名为 `MathLibrary`（确保 `LateBindingWithDynamic` 仍然是启动项目）。将 `MathLibrary` 项目中初始的 `Class1.cs` 文件重命名为 `SimpleMath.cs`，并按如下方式实现该类：

```
public class SimpleMath
{
public int Add(int x, int y)
{
return x + y;
}
}
```

编译完 `MathLibrary.dll` 程序集后，将该库的副本放置在 `LateBindingWithDynamic` 项目的 `\bin\Debug` 文件夹中。（如果你点击解决方案资源管理器中每个项目的“显示所有文件”按钮，你可以简单地在项目之间拖放文件。）此时，你的解决方案资源管理器应该类似于图 16-3。

![A340876_8_En_16_Fig3_HTML.jpg](img/A340876_8_En_16_Fig3_HTML.jpg)

**图 16-3.** `LateBindingWithDynamic` 项目拥有 `MathLibrary.dll` 的私有副本

**注意**

请记住，后期绑定的全部意义在于允许应用程序创建一个在其清单中没有记录的对象。这就是为什么你手动将 `MathLibrary.dll` 复制到 C# 控制台应用程序的输出文件夹中，而不是使用 Visual Studio 引用该项目。

现在，将 `System.Reflection` 命名空间导入到控制台应用程序项目的 `Program.cs` 文件中。接下来，向 `Program` 类添加以下方法，该方法使用典型的反射 API 调用 `Add()` 方法：

```
private static void AddWithReflection()
{
Assembly asm = Assembly.Load("MathLibrary");
try
{
// 获取 SimpleMath 类型的元数据。
Type math = asm.GetType("MathLibrary.SimpleMath");
// 动态创建 SimpleMath。
object obj = Activator.CreateInstance(math);
// 获取 Add 的信息。
MethodInfo mi = math.GetMethod("Add");
// 调用方法（带参数）。
object[] args = { 10, 70 };
Console.WriteLine("Result is: {0}", mi.Invoke(obj, args));
}
catch (Exception ex)
{
Console.WriteLine(ex.Message);
}
}
```

现在，考虑通过以下新方法使用 `dynamic` 关键字简化之前的逻辑：

# 使用动态数据简化 COM 互操作

## COM 互操作性与 `dynamic` 关键字

接下来，我们来看一个在 COM 互操作性项目中使用 `dynamic` 关键字的实用案例。如果你对 COM 开发不太熟悉，请注意：在接下来的示例中，编译后的 COM 库与 .NET 库一样包含元数据；然而，两者的格式完全不同。因此，如果 .NET 程序需要与 COM 对象通信，首要任务是生成所谓的**互操作程序集**（下文将介绍）。这一过程相当直接。首先，创建一个名为 `ExportDataToOfficeApp` 的新控制台应用程序，打开“添加引用”对话框，选择 COM 选项卡，然后找到你想要使用的 COM 库（见图 16-4）。

![A340876_8_En_16_Fig4_HTML.jpg](img/A340876_8_En_16_Fig4_HTML.jpg)

**图 16-4.** “添加引用”对话框中的 COM 选项卡会显示你机器上所有已注册的 COM 库

> **注意：** 请注意，几个重要的 Microsoft 对象模型（包括 Office 产品）目前只能通过 COM 互操作性进行访问。因此，即使你没有直接构建 COM 应用程序的经验，也可能需要从 .NET 程序中使用它们。

一旦你选择了某个 COM 库，IDE 就会生成一个新的程序集，其中包含 COM 元数据的 .NET 描述。正式来说，这些被称为**互操作性程序集**（或简称为**互操作程序集**）。互操作程序集不包含任何实现代码，除了少量用于帮助将 COM 事件转换为 .NET 事件的代码。然而，这些互操作程序集非常有用，因为它们能保护你的 .NET 代码库免受 COM 内部复杂底层细节的影响。

在你的 C# 代码中，你可以直接针对互操作程序集进行编程，让 CLR（以及如果你使用 `dynamic` 关键字，则还有 DLR）自动将 .NET 数据类型映射为 COM 类型，反之亦然。在幕后，数据通过**运行时可调用包装器 (RCW)** 在 .NET 和 COM 应用程序之间进行封送处理，RCW 本质上是一个动态生成的代理。这个 RCW 代理会将 .NET 数据类型封送并转换为 COM 类型，并将任何 COM 返回值映射为 .NET 等效类型。

图 16-5 展示了 .NET 到 COM 互操作性的整体架构。

![A340876_8_En_16_Fig5_HTML.jpg](img/A340876_8_En_16_Fig5_HTML.jpg)

**图 16-5.** .NET 程序通过名为 RCW 的代理与 COM 对象通信

### 主互操作程序集的作用

许多由 COM 库供应商（例如允许访问 Microsoft Office 产品对象模型的 Microsoft COM 库）创建的 COM 库都提供了一个“官方”的互操作程序集，称为**主互操作程序集 (PIA)**。PIA 是经过优化的互操作程序集，它们清理了（并可能扩展了）通常在使用“添加引用”对话框引用 COM 库时生成的代码。

PIA 通常列在“添加引用”对话框的“程序集”部分（位于“扩展”子区域下）。事实上，如果你从“添加引用”对话框的 COM 选项卡引用一个 COM 库，Visual Studio 不会像通常那样生成一个新的互操作库，而是会使用提供的 PIA。图 16-6 显示了 Microsoft Office Excel 对象模型的 PIA，你将在下一个示例中使用它。

![A340876_8_En_16_Fig6_HTML.jpg](img/A340876_8_En_16_Fig6_HTML.jpg)

**图 16-6.** PIA 列在“添加引用”对话框的 .NET 选项卡中

> **注意：** 如果你没有安装 Visual Studio Tools For Office (VSTO) 独立组件或“Office/SharePoint 开发”工作负载，则需要安装才能完成本节内容。你可以重新运行安装程序以选择缺失的组件，或者使用 Visual Studio 快速启动 (`Ctrl+Q`)。在快速启动中键入 `Visual Studio Tools for Office`，然后选择“安装”选项。

### 嵌入互操作元数据

在 .NET 4.0 发布之前，当 C# 应用程序使用 COM 库（无论是否为 PIA）时，你需要确保客户端计算机上有一份互操作程序集的副本。这不仅增加了应用程序安装包的大小，而且安装脚本还必须检查 PIA 程序集是否确实存在，如果不存在，则需在 GAC 中安装一份副本。

然而，从 .NET 4.0 及更高版本开始，你现在可以选择将互操作性数据直接嵌入到编译后的 .NET 应用程序中。这样做之后，你就不再需要随 .NET 应用程序一起分发互操作程序集的副本，因为必要的互操作性元数据已经硬编码在 .NET 程序中。

默认情况下，当你使用“添加引用”对话框选择 COM 库（无论是否为 PIA）时，IDE 会自动将该库的 `嵌入互操作类型` 属性设置为 `True`。你可以通过选择解决方案资源管理器“引用”文件夹中的引用互操作库，然后查看“属性”窗口来直接看到此设置（见图 16-7）。

![A340876_8_En_16_Fig7_HTML.jpg](img/A340876_8_En_16_Fig7_HTML.jpg)

**图 16-7.** 互操作程序集逻辑可以直接嵌入到你的 .NET 应用程序中

C# 编译器将只包含你实际使用的互操作库部分。因此，如果真正的互操作库包含数百个 COM 对象的 .NET 描述，你只会引入你在 C# 代码中实际使用的子集的定义。除了减少需要分发给客户端的应用程序大小之外，你还可以获得更简单的安装路径，因为你无需在目标机器上安装任何缺失的 PIA。

### 常见的 COM 互操作痛点

在下一个示例之前，我们再介绍一个预备主题。在 DLR 发布之前，当你编写使用 COM 库（通过互操作程序集）的 C# 代码时，你肯定会面临一些挑战。例如，许多 COM 库定义的方法接受可选参数，而 C# 直到 .NET 3.5 才支持此功能。这要求你为每个出现的可选参数指定值 `Type.Missing`。例如，如果一个 COM 方法接受五个参数，且所有参数都是可选的，你需要编写以下 C# 代码来接受默认值：

```
myComObj.SomeMethod(Type.Missing, Type.Missing, Type.Missing, Type.Missing, Type.Missing);
```

值得庆幸的是，现在你可以编写以下简化代码，因为如果你不指定特定值，`Type.Missing` 值将在编译时插入：

```
myComObj.SomeMethod();
```

与此相关的是，许多 COM 方法支持命名参数，正如你在第 4 章中回忆的那样，这允许你以任意顺序向成员传递值。鉴于 C# 支持相同的功能，你可以轻松地“跳过”一组你不关心的可选参数，只设置你关心的少数几个。

另一个常见的 COM 互操作痛点与许多 COM 方法被设计为接受和返回一种特定数据类型有关，这种类型称为 `Variant`。与 C# 的 `dynamic` 关键字非常相似，`Variant` 数据类型可以动态地分配给任何类型的 COM 数据（字符串、接口引用、数值等）。在你拥有 `dynamic` 关键字之前，传递或接收 `Variant` 数据点需要一些额外的操作，通常是通过大量的强制转换操作。

# 源代码

你可以在第 `16` 章的子目录中找到 `LateBindingWithDynamic` 解决方案。

相当不错！如果你从 `Main()` 方法中调用这两个方法，你会看到相同的输出。然而，使用 `dynamic` 关键字时，你为自己节省了不少工作。使用动态定义的数据，你不再需要手动将参数打包成对象数组、查询程序集元数据或其他此类细节。如果你正在构建一个大量使用动态加载/后期绑定的应用程序，我相信你能看到这些代码节省量会随着时间的推移而累积。

```csharp
private static void AddWithDynamic()
{
    Assembly asm = Assembly.Load("MathLibrary");
    try
    {
        // 获取 SimpleMath 类型的元数据。
        Type math = asm.GetType("MathLibrary.SimpleMath");
        // 动态创建 SimpleMath。
        dynamic obj = Activator.CreateInstance(math);
        // 注意我们现在调用 Add() 是多么容易。
        Console.WriteLine("Result is: {0}", obj.Add(10, 70));
    }
    catch (Microsoft.CSharp.RuntimeBinder.RuntimeBinderException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

# C# COM互操作中的动态数据与可选参数

当你将`嵌入互操作类型`属性设置为`True`时，所有COM `Variant`类型都会自动映射为动态数据。这不仅会减少在处理底层COM `Variant`数据类型时进行额外强制转换操作的需要，还会进一步隐藏一些COM复杂性，例如处理COM索引器。

## C# 可选参数、命名参数与 `dynamic` 关键字在 COM 互操作中的应用

为了展示C#可选参数、命名参数和`dynamic`关键字如何协同工作以简化COM互操作，您将构建一个使用Microsoft Office对象模型的应用程序。在完成此示例的过程中，您将有机会使用这些新特性，以及不使用它们，然后对比两者的工作量。

### 使用 C# 动态数据的 COM 互操作

现在，回到创建应用程序。添加一个名为`Car.cs`的新类，其中包含以下代码：

```csharp
namespace ExportDataToOfficeApp
{
    public class Car
    {
        public string Make { get; set; }
        public string Color { get; set; }
        public string PetName { get; set; }
    }
}
```

接下来，在`Program.cs`的`Main()`方法中创建一个`Car`记录列表，如下所示：

```csharp
List<Car> carsInStock = new List<Car>
{
    new Car {Color="Green", Make="VW", PetName="Mary"},
    new Car {Color="Red", Make="Saab", PetName="Mel"},
    new Car {Color="Black", Make="Ford", PetName="Hank"},
    new Car {Color="Yellow", Make="BMW", PetName="Davie"}
};
```

将以下命名空间别名添加到表单的主代码文件中。请注意，在与COM库交互时，定义别名并非强制要求。但这样做可以为所有导入的COM对象提供一个方便的限定符，这在某些COM对象名称与.NET类型冲突时非常有用。

```csharp
// Create an alias to the Excel object model.
using Excel = Microsoft.Office.Interop.Excel;
```

由于您使用Visual Studio导入了COM库，PIA已自动配置，以便将使用的元数据嵌入到.NET应用程序中（回顾“嵌入互操作类型”属性的作用）。因此，所有COM `Variant`数据类型都被实现为`dynamic`数据类型。此外，您还可以使用C#可选参数和命名参数。鉴于此，请考虑以下`ExportToExcel()`的实现：

```csharp
static void ExportToExcel(List<Car> carsInStock)
{
    // Load up Excel, then make a new empty workbook.
    Excel.Application excelApp = new Excel.Application();
    excelApp.Workbooks.Add();
    // This example uses a single workSheet.
    Excel._Worksheet workSheet = excelApp.ActiveSheet;
    // Establish column headings in cells.
    workSheet.Cells[1, "A"] = "Make";
    workSheet.Cells[1, "B"] = "Color";
    workSheet.Cells[1, "C"] = "Pet Name";
    // Now, map all data in List to the cells of the spreadsheet.
    int row = 1;
    foreach (Car c in carsInStock)
    {
        row++;
        workSheet.Cells[row, "A"] = c.Make;
        workSheet.Cells[row, "B"] = c.Color;
        workSheet.Cells[row, "C"] = c.PetName;
    }
    // Give our table data a nice look and feel.
    workSheet.Range["A1"].AutoFormat(Excel.XlRangeAutoFormat.xlRangeAutoFormatClassic2);
    // Save the file, quit Excel, and display message to user.
    workSheet.SaveAs($@"{Environment.CurrentDirectory}\Inventory.xlsx");
    excelApp.Quit();
    Console.WriteLine("The Inventory.xslx file has been saved to your app folder");
}
```

此方法首先将Excel加载到内存中；但是，您不会在计算机桌面上看到它。对于此应用程序，您只对使用内部Excel对象模型感兴趣。但是，如果您确实想显示Excel的UI，请使用以下附加代码行更新您的方法：

```csharp
static void ExportToExcel(List<Car> carsInStock)
{
    // Load up Excel, then make a new empty workbook.
    Excel.Application excelApp = new Excel.Application();
    // Go ahead and make Excel visible on the computer.
    excelApp.Visible = true;
    // ... rest of the method
}
```

创建空工作表后，您添加三个列，其名称与`Car`类的属性类似。然后，用`List<Car>`的数据填充单元格，并将文件保存为（硬编码的）名称`Inventory.xlsx`。

此时，如果您运行应用程序，添加一些新记录，并将数据导出到Excel，您将能够打开`Inventory.xlsx`文件，该文件将保存到Windows窗体应用程序的`\bin\Debug`文件夹中。图16-8显示了一个可能的导出结果。

![A340876_8_En_16_Fig8_HTML.jpg](img/A340876_8_En_16_Fig8_HTML.jpg)

**图 16-8.** 将数据导出到Excel文件

### 不使用 C# 动态数据的 COM 互操作

现在，如果您选择`Microsoft.Office.Interop.Excel.dll`程序集（在解决方案资源管理器中）并将其“嵌入互操作类型”属性设置为`False`，您将遇到新的编译器错误，因为COM `Variant`数据不再被实现为动态数据，而是作为`System.Object`变量。这将要求您使用大量显式强制转换操作来更新`ExportToExcel()`。

此外，如果此项目是在.NET 3.5或更早版本下编译的，您将不再拥有可选/命名参数的优势，并且必须显式标记所有缺失的参数。以下是在早期C#版本中所需的`ExportToExcel()`方法版本（请注意代码复杂度的增加）：

```markdown
## 17. 进程、应用程序域和对象上下文

在第 14 章和第 15 章中，你了解了 CLR 解析引用的外部程序集位置所采取的步骤，以及.NET 元数据的作用。在本章中，你将更深入地探讨程序集如何由 CLR 承载的细节，并理解进程、应用程序域和对象上下文之间的关系。

简而言之，应用程序域（或简称为 `AppDomain`）是给定进程内的逻辑子划分，用于承载一组相关的.NET 程序集。你将看到，`AppDomain` 进一步细分为上下文边界，用于对具有相似特性的.NET 对象进行分组。利用上下文的概念，CLR 能够确保具有特殊运行时需求的对象得到适当处理。

虽然你日常的许多编程任务可能不直接涉及进程、`AppDomain` 或对象上下文，但在使用众多.NET API（包括 Windows Communication Foundation (WCF)、多线程和并行处理以及对象序列化）时，理解这些主题非常重要。

### Windows 进程的作用

“进程”的概念在.NET 平台发布之前就已存在于基于 Windows 的操作系统中。简单来说，进程就是一个正在运行的程序。但从正式角度讲，进程是一个操作系统级别的概念，用于描述一组资源（如外部代码库和主线程）以及运行应用程序所使用的必要内存分配。对于每个加载到内存中的`*.exe`，操作系统都会为其生命周期创建一个独立且隔离的进程。

使用这种应用程序隔离方法，结果是一个更加健壮和稳定的运行时环境，因为一个进程的失败不会影响另一个进程的功能。此外，除非你使用分布式计算编程 API（如 Windows Communication Foundation），否则一个进程中的数据不能被另一个进程直接访问。基于这些要点，你可以将进程视为运行应用程序的一个固定、安全的边界。

现在，每个 Windows 进程都被分配了一个唯一的进程标识符（PID），并且可以由操作系统根据需要（以及通过编程方式）独立加载和卸载。你可能知道，Windows 任务管理器实用工具的“进程”选项卡（通过`Ctrl+Shift+Esc`组合键激活）允许你查看给定机器上运行的进程的各种统计信息。“详细信息”选项卡允许你查看分配的 PID 和映像名称（见图 17-1）。

![A340876_8_En_17_Fig1_HTML.jpg](img/A340876_8_En_17_Fig1_HTML.jpg)

**图 17-1.** Windows 任务管理器

### 线程的作用

每个 Windows 进程都包含一个初始“线程”，它作为应用程序的入口点。第 19 章将详细探讨在.NET 平台下构建多线程应用程序的细节；然而，为了便于理解此处介绍的主题，你需要一些基本定义。首先，线程是进程内的一条执行路径。正式来说，由进程入口点创建的第一个线程称为主线程。任何.NET 可执行程序（控制台应用程序、Windows 服务、WPF 应用程序等）都使用`Main()`方法标记其入口点。当调用此方法时，主线程会自动创建。

包含单个主执行线程的进程本质上是线程安全的，因为在任何给定时间只有一个线程可以访问应用程序中的数据。然而，单线程进程（尤其是基于 GUI 的进程）如果这个单线程正在执行复杂操作（例如打印长文本文件、执行密集的数学计算或尝试连接到数千英里外的远程服务器），通常会对用户显得有点反应迟钝。

鉴于单线程应用程序的这个潜在缺点，Windows API（以及.NET 平台）使得主线程可以使用少量 Windows API 函数（如`CreateThread()`）来生成额外的辅助线程（也称为工作线程）。每个线程（主线程或辅助线程）都成为进程中的一条独特执行路径，并且可以并发访问进程内的所有共享数据点。

### 源代码

您可以在 `Chapter 16` 子目录中找到 `ExportDataToOfficeApp` 项目。

### 总结

C# 4.0 中引入的 `dynamic` 关键字允许您定义其真实身份在运行时才可知的数据。当由新的动态语言运行时处理时，自动创建的“表达式树”将被传递给正确的动态语言绑定器，在该绑定器中，有效负载将被解包并发送到正确的对象成员。

利用动态数据和 DLR，许多复杂的 C#编程任务可以大幅简化，尤其是将 COM 库集成到.NET 应用程序中的工作。如本章所见，.NET 4.0 及更高版本为 COM 互操作提供了许多进一步的简化（这些与动态数据无关），例如将 COM 互操作数据嵌入应用程序、可选参数和命名参数。

虽然这些特性确实可以简化代码，但请始终记住，动态数据会使 C#代码的类型安全性大大降低，并容易引发运行时错误。请务必在 C#项目中权衡使用动态数据的利弊，并进行相应的测试！

虽然运行此程序的最终结果相同，但我相信您会同意，此版本的方法更加冗长。至此，我们对 C# `dynamic` 关键字和 DLR 的探讨就结束了。希望您能看到这些特性如何简化复杂的编程任务，并且（也许更重要的是）理解其中的权衡。当您选择使用动态数据时，您确实会失去一定程度的类型安全，并且您的代码库更容易出现更多的运行时错误。

虽然关于 DLR 还有很多内容可以讨论，但本章试图聚焦于在日常编程中实用且有用的主题。如果您想了解更多关于动态语言运行时的高级特性，例如与脚本语言的集成，请务必查阅 .NET Framework 4.7 SDK 文档（从主题“Dynamic Language Runtime Overview”开始）。

```csharp
static void ExportToExcelManual(List<Car> carsInStock)
{
    Excel.Application excelApp = new Excel.Application();
    // Must mark missing params!
    excelApp.Workbooks.Add(Type.Missing);
    // Must cast Object as _Worksheet!
    Excel._Worksheet workSheet = (Excel._Worksheet)excelApp.ActiveSheet;
    // Must cast each Object as Range object then call low-level Value2 property!
    ((Excel.Range)excelApp.Cells[1, "A"]).Value2 = "Make";
    ((Excel.Range)excelApp.Cells[1, "B"]).Value2 = "Color";
    ((Excel.Range)excelApp.Cells[1, "C"]).Value2 = "Pet Name";
    int row = 1;
    foreach (Car c in carsInStock)
    {
        row++;
        // Must cast each Object as Range and call low-level Value2 prop!
        ((Excel.Range)workSheet.Cells[row, "A"]).Value2 = c.Make;
        ((Excel.Range)workSheet.Cells[row, "B"]).Value2 = c.Color;
        ((Excel.Range)workSheet.Cells[row, "C"]).Value2 = c.PetName;
    }
    // Must call get_Range method and then specify all missing args!
    excelApp.get_Range("A1", Type.Missing).AutoFormat(
        Excel.XlRangeAutoFormat.xlRangeAutoFormatClassic2,
        Type.Missing, Type.Missing, Type.Missing,
        Type.Missing, Type.Missing, Type.Missing);
    // Must specify all missing optional args!
    workSheet.SaveAs($@"{Environment.CurrentDirectory}\InventoryManual.xlsx",
        Type.Missing, Type.Missing, Type.Missing, Type.Missing, Type.Missing, Type.Missing,
        Type.Missing, Type.Missing, Type.Missing);
    excelApp.Quit();
    Console.WriteLine("The InventoryManual.xslx file has been saved to your app folder");
}
```

你可能已经猜到，开发人员通常会创建额外的线程来帮助提高程序的整体响应能力。多线程进程提供了多个活动大致同时发生的假象。例如，一个应用程序可能会生成一个工作线程来执行劳动密集型工作单元（再次强调，例如打印大型文本文件）。当这个辅助线程忙碌工作时，主线程仍然对用户输入保持响应，这使整个进程有可能提供更高的性能。然而，实际情况可能并非如此：在单个进程中使用过多线程实际上会降低性能，因为 CPU 必须在进程中的活动线程之间切换（这需要时间）。

在某些机器上，多线程通常只是操作系统提供的一种假象。拥有单个（非超线程）CPU 的机器无法真正同时处理多个线程。相反，单个 CPU 会基于线程的优先级等因素，在一个时间单位（称为时间片）内执行一个线程。当一个线程的时间片用完时，现有线程被挂起，以允许另一个线程执行其任务。为了让线程记住在被踢出之前发生了什么，每个线程都被赋予写入线程本地存储（TLS）的能力，并提供一个单独的调用堆栈，如图 17-2 所示。

![A340876_8_En_17_Fig2_HTML.jpg](img/A340876_8_En_17_Fig2_HTML.jpg)

**图 17-2.** Windows 进程/线程关系

如果你对线程的主题不熟悉，不必纠结于细节。此时，只需记住线程是 Windows 进程内的一条独特执行路径。每个进程都有一个主线程（通过可执行文件的入口点创建），并且可能包含通过编程方式创建的其他线程。

### 在.NET 平台下与进程交互

#### 进程与线程

虽然进程和线程并非新概念，但在.NET 平台下与这些原语交互的方式已经发生了相当大的变化（变得更好）。为了铺平理解构建多线程程序集的道路（参见第 19 章），让我们首先了解如何使用.NET 基类库与进程进行交互。

`System.Diagnostics`命名空间定义了许多类型，允许您以编程方式与进程以及各种诊断相关类型（如系统事件日志和性能计数器）进行交互。在本章中，我们只关注表 17-1 中定义的进程中心类型。

**表 17-1. `System.Diagnostics`命名空间的选择成员**

| 进程中心类型 | 含义 |
| --- | --- |
| `Process` | `Process`类提供对本地和远程进程的访问，还允许您以编程方式启动和停止进程。 |
| `ProcessModule` | 此类型表示加载到特定进程中的模块（`*.dll`或`*.exe`）。请注意，`ProcessModule`类型可以表示任何模块——基于 COM 的、基于.NET 的或传统的基于 C 的二进制文件。 |
| `ProcessModuleCollection` | 这提供了`ProcessModule`对象的强类型集合。 |
| `ProcessStartInfo` | 这指定了通过`Process.Start()`方法启动进程时使用的一组值。 |
| `ProcessThread` | 此类型表示给定进程中的线程。请注意，`ProcessThread`是用于诊断进程线程集的类型，而不是用于在进程中生成新执行线程的类型。 |
| `ProcessThreadCollection` | 这提供了`ProcessThread`对象的强类型集合。 |

`System.Diagnostics.Process`类允许您分析给定机器（本地或远程）上运行的进程。`Process`类还提供了允许您以编程方式启动和终止进程、查看（或修改）进程的优先级级别以及获取给定进程中活动线程和/或已加载模块列表的成员。表 17-2 列出了`System.Diagnostics.Process`的一些关键属性。

**表 17-2. `Process`类型的选择属性**

| 属性 | 含义 |
| --- | --- |
| `ExitTime` | 此属性获取与已终止进程关联的时间戳（以`DateTime`类型表示）。 |
| `Handle` | 此属性返回操作系统分配给该进程的句柄（由`IntPtr`表示）。这在构建需要与非托管代码通信的.NET 应用程序时很有用。 |
| `Id` | 此属性获取关联进程的 PID。 |
| `MachineName` | 此属性获取关联进程正在其上运行的计算机名称。 |
| `MainWindowTitle` | `MainWindowTitle`获取进程主窗口的标题（如果进程没有主窗口，您将收到一个空的`string`）。 |
| `Modules` | 此属性提供对强类型`ProcessModuleCollection`类型的访问，该类型表示当前进程中加载的模块集（`*.dll`或`*.exe`）。 |
| `ProcessName` | 此属性获取进程的名称（正如您所料，即应用程序本身的名称）。 |
| `Responding` | 此属性获取一个值，指示进程的用户界面是否正在响应用户输入（或当前是否“挂起”）。 |
| `StartTime` | 此属性获取关联进程启动的时间（通过`DateTime`类型）。 |
| `Threads` | 此属性获取关联进程中正在运行的线程集（通过`ProcessThread`对象的集合表示）。 |

除了刚刚检查的属性之外，`System.Diagnostics.Process`还定义了一些有用的方法（参见表 17-3）。

**表 17-3. `Process`类型的选择方法**

| 方法 | 含义 |
| --- | --- |
| `CloseMainWindow()` | 此方法通过向具有用户界面的进程的主窗口发送关闭消息来关闭该进程。 |
| `GetCurrentProcess()` | 此静态方法返回一个新的`Process`对象，该对象表示当前活动的进程。 |
| `GetProcesses()` | 此静态方法返回在给定机器上运行的新`Process`对象数组。 |
| `Kill()` | 此方法立即停止关联进程。 |
| `Start()` | 此方法启动一个进程。 |

#### 枚举正在运行的进程

为了说明操作`Process`对象的过程，创建一个名为`ProcessManipulator`的 C#控制台应用程序项目，并在`Program`类中定义以下静态辅助方法（确保在代码文件中导入`System.Diagnostics`命名空间）：

```csharp
static void ListAllRunningProcesses()
{
    // Get all the processes on the local machine, ordered by
    // PID.
    var runningProcs = from proc in Process.GetProcesses(".") orderby proc.Id select proc;
    // Print out PID and name of each process.
    foreach(var p in runningProcs)
    {
        string info = $"-> PID: {p.Id}\tName: {p.ProcessName}";
        Console.WriteLine(info);
    }
    Console.WriteLine("************************************\n");
}
```

静态方法`Process.GetProcesses()`返回一个`Process`对象数组，这些对象表示目标机器上正在运行的进程（此处显示的点表示本地计算机）。获得`Process`对象数组后，您可以调用表 17-2 和 17-3 中列出的任何成员。在这里，我们只是按 PID 排序显示每个进程的 PID 和名称。假设`Main()`方法已更新为调用`ListAllRunningProcesses()`，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Processes *****\n");
    ListAllRunningProcesses();
    Console.ReadLine();
}
```

您将看到本地计算机上所有进程的名称和 PID。以下是我当前机器上的一些部分输出（您的输出很可能不同）：

# Fun with Processes

```
-> PID: 0       Name: Idle
-> PID: 4       Name: System
-> PID: 108     Name: iexplore
-> PID: 268     Name: smss
-> PID: 432     Name: csrss
-> PID: 448     Name: svchost
-> PID: 472     Name: wininit
-> PID: 504     Name: csrss
-> PID: 536     Name: winlogon
-> PID: 560     Name: services
-> PID: 584     Name: lsass
-> PID: 592     Name: lsm
-> PID: 660     Name: devenv
-> PID: 684     Name: svchost
-> PID: 760     Name: svchost
-> PID: 832     Name: svchost
-> PID: 844     Name: svchost
-> PID: 856     Name: svchost
-> PID: 900     Name: svchost
-> PID: 924     Name: svchost
-> PID: 956     Name: VMwareService
-> PID: 1116    Name: spoolsv
-> PID: 1136    Name: ProcessManipulator.vshost
```

## 调查特定进程

除了获取给定机器上所有正在运行的进程的完整列表之外，静态方法`Process.GetProcessById()`还允许您通过关联的 PID 获取单个`Process`对象。如果您请求访问一个不存在的 PID，则会抛出`ArgumentException`异常。例如，如果您有兴趣获取一个表示 PID 为 987 的进程的`Process`对象，可以编写以下代码：

```csharp
// If there is no process with the PID of 987, a runtime exception will be thrown.
static void GetSpecificProcess()
{
    Process theProc = null;
    try
    {
        theProc = Process.GetProcessById(987);
    }
    catch(ArgumentException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

至此，您已经学会了如何获取所有进程的列表，以及如何通过 PID 查找特定进程。虽然发现 PID 和进程名称有一定用处，但 `Process` 类还允许您发现给定进程内使用的当前线程和库的集合。让我们看看如何做到这一点。

## 调查进程的线程集

线程集由强类型的 `ProcessThreadCollection` 集合表示，其中包含若干独立的 `ProcessThread` 对象。为了说明这一点，假设已将以下额外的静态辅助函数添加到当前应用程序中：

```csharp
static void EnumThreadsForPid(int pID)
{
    Process theProc = null;
    try
    {
        theProc = Process.GetProcessById(pID);
    }
    catch(ArgumentException ex)
    {
        Console.WriteLine(ex.Message);
        return;
    }
    // 列出指定进程中每个线程的统计信息。
    Console.WriteLine("Here are the threads used by: {0}", theProc.ProcessName);
    ProcessThreadCollection theThreads = theProc.Threads;
    foreach(ProcessThread pt in theThreads)
    {
        string info =
            $"-> Thread ID: {pt.Id}\tStart Time: {pt.StartTime.ToShortTimeString()}\tPriority: {pt.PriorityLevel}";
        Console.WriteLine(info);
    }
    Console.WriteLine("************************************\n");
}
```

如您所见，`System.Diagnostics.Process` 类型的 `Threads` 属性提供了对 `ProcessThreadCollection` 类的访问。在这里，您将打印客户端指定进程中每个线程的分配线程 ID、开始时间和优先级级别。现在，更新程序的 `Main()` 方法以提示用户输入要调查的 PID，如下所示：

```csharp
static void Main(string[] args)
{
    ...
    // 提示用户输入 PID 并打印出活动线程集。
    Console.WriteLine("***** Enter PID of process to investigate *****");
    Console.Write("PID: ");
    string pID = Console.ReadLine();
    int theProcID = int.Parse(pID);
    EnumThreadsForPid(theProcID);
    Console.ReadLine();
}
```

运行程序时，您现在可以输入机器上任何进程的 PID，并查看该进程中使用的线程。以下输出显示了我机器上 PID 为 22952 的进程（恰好是 Firefox）所使用的线程：

```
***** Enter PID of process to investigate *****
PID: 22952
Here are the threads used by: firefox
-> Thread ID: 680       Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2040      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 880       Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3380      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3376      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3448      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3476      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2264      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2380      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2384      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2308      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3096      Start Time: 9:07 AM      Priority: Highest
-> Thread ID: 3600      Start Time: 9:45 AM      Priority: Normal
-> Thread ID: 1412      Start Time: 10:02 AM     Priority: Normal
```

`ProcessThread` 类型除了 `Id`、`StartTime` 和 `PriorityLevel` 之外，还有其他感兴趣的成员。表 17-4 记录了一些感兴趣的成员。

**表 17-4. `ProcessThread` 类型的选定成员**

| 成员 | 含义 |
| :--- | :--- |

| `CurrentPriority` | 获取线程的当前优先级 |
| `Id` | 获取线程的唯一标识符 |
| `IdealProcessor` | 设置此线程运行的首选处理器 |
| `PriorityLevel` | 获取或设置线程的优先级级别 |
| `ProcessorAffinity` | 设置关联线程可以运行的处理器 |
| `StartAddress` | 获取操作系统调用以启动此线程的函数的内存地址 |
| `StartTime` | 获取操作系统启动线程的时间 |
| `ThreadState` | 获取此线程的当前状态 |
| `TotalProcessorTime` | 获取此线程使用处理器的总时间 |
| `WaitReason` | 获取线程等待的原因 |

在进一步阅读之前，请注意 `ProcessThread` 类型并非用于在 .NET 平台下创建、挂起或终止线程的实体。相反，`ProcessThread` 是用于获取正在运行的进程中活动 Windows 线程的诊断信息的工具。同样，您将在第 19 章中研究如何使用 `System.Threading` 命名空间构建多线程应用程序。

### 调查进程的模块集

接下来，让我们看看如何遍历给定进程中托管的已加载模块数量。在谈论进程时，模块是一个通用术语，用于描述由特定进程托管的给定 `*.dll`（或 `*.exe` 本身）。当您通过 `Process.Modules` 属性访问 `ProcessModuleCollection` 时，您能够枚举进程中托管的所有模块：基于 .NET、基于 COM 或传统的基于 C 的库。思考以下额外的辅助函数，它将根据 PID 枚举特定进程中的模块：

```csharp
static void EnumModsForPid(int pID)
{
    Process theProc = null;
    try
    {
        theProc = Process.GetProcessById(pID);
    }
    catch(ArgumentException ex)
    {
        Console.WriteLine(ex.Message);
        return;
    }
    Console.WriteLine("Here are the loaded modules for: {0}", theProc.ProcessName);
    ProcessModuleCollection theMods = theProc.Modules;
    foreach(ProcessModule pm in theMods)
    {
        string info = $"-> Mod Name: {pm.ModuleName}";
        Console.WriteLine(info);
    }
    Console.WriteLine("************************************\n");
}
```

为了查看一些可能的输出，让我们检查托管当前示例程序 (`ProcessManipulator`) 的进程的已加载模块。为此，请运行应用程序，通过任务管理器识别分配给 `ProcessManipulator.exe` 的 PID，并将此值传递给 `EnumModsForPid()` 方法（请确保相应地更新您的 `Main()` 方法）。完成后，您可能会惊讶地看到一个简单的控制台应用程序项目所使用的 `*.dll` 列表（例如 `GDI32.dll`、`USER32.dll`、`ole32.dll` 等）。请考虑以下输出：

```
Here are the loaded modules for: ProcessManipulator
-> Mod Name: ProcessManipulator.exe
-> Mod Name: ntdll.dll
-> Mod Name: MSCOREE.DLL
-> Mod Name: KERNEL32.dll
-> Mod Name: KERNELBASE.dll
-> Mod Name: ADVAPI32.dll
-> Mod Name: msvcrt.dll
-> Mod Name: sechost.dll
-> Mod Name: RPCRT4.dll
-> Mod Name: SspiCli.dll
-> Mod Name: CRYPTBASE.dll
-> Mod Name: mscoreei.dll
-> Mod Name: SHLWAPI.dll
-> Mod Name: GDI32.dll
-> Mod Name: USER32.dll
-> Mod Name: LPK.dll
-> Mod Name: USP10.dll
-> Mod Name: IMM32.DLL
-> Mod Name: MSCTF.dll
-> Mod Name: clr.dll
-> Mod Name: MSVCR100_CLR0400.dll
-> Mod Name: mscorlib.ni.dll
-> Mod Name: nlssorting.dll
-> Mod Name: ole32.dll
-> Mod Name: clrjit.dll
-> Mod Name: System.ni.dll
-> Mod Name: System.Core.ni.dll
-> Mod Name: psapi.dll
-> Mod Name: shfolder.dll
-> Mod Name: SHELL32.dll
************************************
```

### 以编程方式启动和停止进程

这里研究的 `System.Diagnostics.Process` 类的最后方面是 `Start()` 和 `Kill()` 方法。正如您从其名称中可以推断出的，这些成员分别提供了一种以编程方式启动和终止进程的方法。例如，请考虑以下静态 `StartAndKillProcess()` 辅助方法：

> **注意**
> 您必须以管理员权限运行 Visual Studio 才能启动新进程。如果不是这种情况，您将收到运行时错误。

```csharp
static void StartAndKillProcess()
{
    Process ffProc = null;
    // 启动 Firefox，并访问 Facebook！
    try
    {
        ffProc = Process.Start("FireFox.exe", "www.facebook.com");
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }
    Console.Write("--> 按回车键终止 {0}...", ffProc.ProcessName);
    Console.ReadLine();
    // 终止 iexplore.exe 进程。
    try
    {
        ffProc.Kill();
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

静态方法 `Process.Start()` 已被重载多次。至少，你需要指定要启动的进程的友好名称（例如 Microsoft Internet Explorer，`iexplore.exe`）。此示例使用了 `Start()` 方法的一个变体，它允许你指定要传递给程序入口点（即 `Main()` 方法）的任何附加参数。

调用 `Start()` 方法后，你将获得一个指向新激活进程的引用。当你想终止该进程时，只需调用实例级别的 `Kill()` 方法即可。此处，我们将对 `Start()` 和 `Kill()` 的调用包装在 `try`/`catch` 块中，并处理任何 `InvalidOperationException` 错误。这在调用 `Kill()` 方法时尤其重要，因为如果在调用 `Kill()` 之前进程已被终止，则会引发此错误。

### 使用 `ProcessStartInfo` 类控制进程启动

`Start()` 方法还允许你传入一个 `System.Diagnostics.ProcessStartInfo` 类型，以指定关于给定进程应如何启动的额外信息。以下是 `ProcessStartInfo` 的部分定义（完整详情请参阅 .NET Framework 4.5 SDK 文档）：

```csharp
public sealed class ProcessStartInfo : object
{
    public ProcessStartInfo();
    public ProcessStartInfo(string fileName);
    public ProcessStartInfo(string fileName, string arguments);
    public string Arguments { get; set; }
    public bool CreateNoWindow { get; set; }
    public StringDictionary EnvironmentVariables { get; }
    public bool ErrorDialog { get; set; }
    public IntPtr ErrorDialogParentHandle { get; set; }
    public string FileName { get; set; }
    public bool LoadUserProfile { get; set; }
    public SecureString Password { get; set; }
    public bool RedirectStandardError { get; set; }
    public bool RedirectStandardInput { get; set; }
    public bool RedirectStandardOutput { get; set; }
    public Encoding StandardErrorEncoding { get; set; }
    public Encoding StandardOutputEncoding { get; set; }
    public bool UseShellExecute { get; set; }
    public string Verb { get; set; }
    public string[] Verbs { get; }
    public ProcessWindowStyle WindowStyle { get; set; }
    public string WorkingDirectory { get; set; }
}
```

为了说明如何微调进程启动，以下是 `StartAndKillProcess()` 的修改版本，它将加载 Firefox，导航到 `www.facebook.com`，并以最大化状态显示窗口：

```csharp
static void StartAndKillProcess()
{
    Process ffProc = null;
    // 启动 Firefox，访问 Facebook，窗口最大化。
    try
    {
        ProcessStartInfo startInfo = new
            ProcessStartInfo("FireFox.exe", "www.facebook.com");
        startInfo.WindowStyle = ProcessWindowStyle.Maximized;
        ffProc = Process.Start(startInfo);
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }
    ...
}
```

很好！现在你已经了解了 Windows 进程的作用以及如何从 C# 代码与之交互，接下来可以研究 .NET 应用程序域的概念了。

### 源代码

你可以在 `Chapter 17` 子目录中找到 `ProcessManipulator` 项目。

## 理解 .NET 应用程序域

在 .NET 平台上，可执行文件并不像传统的非托管应用程序那样直接托管在 Windows 进程中。相反，.NET 可执行文件由进程内一个称为应用程序域的逻辑分区托管。正如你将看到的，单个进程可以包含多个应用程序域，每个域都托管着一个 .NET 可执行文件。这种对传统 Windows 进程的额外细分提供了几个好处，其中包括：

- `AppDomain` 是 .NET 平台与操作系统无关特性的一个关键方面，因为这种逻辑划分抽象了底层操作系统表示已加载可执行文件方式的差异。

- 在处理能力和内存方面，`AppDomain` 的开销远低于一个完整的进程。因此，CLR 加载和卸载应用程序域的速度比正式进程快得多，并能显著提高服务器应用程序的可扩展性。

- `AppDomain` 为托管已加载的应用程序提供了更深层次的隔离。如果进程中的一个 `AppDomain` 发生故障，其余 `AppDomain` 仍能正常运行。

如前所述，单个进程可以托管任意数量的 `AppDomain`，每个 `AppDomain` 与此进程（或任何其他进程）中的其他 `AppDomain` 完全隔离。鉴于此，请注意，在一个 `AppDomain` 中运行的应用程序无法获取另一个 `AppDomain` 中的任何类型的数据（全局变量或静态字段），除非它们使用分布式编程协议（例如 Windows Communication Foundation）。

虽然单个进程可以托管多个 `AppDomain`，但通常情况并非如此。至少，一个操作系统进程会托管所谓的默认应用程序域。这个特定的应用程序域由 CLR 在进程启动时自动创建。此后，CLR 会根据需要创建额外的应用程序域。

### `System.AppDomain` 类

.NET 平台允许你使用 `mscorlib.dll` 的 `System` 命名空间中的 `AppDomain` 类，以编程方式监控 `AppDomain`、在运行时创建新的 `AppDomain`（或卸载它们）、将程序集加载到 `AppDomain` 中，以及执行大量其他任务。表 17-5 记录了 `AppDomain` 类的一些有用方法（完整详情请参阅 .NET Framework 4.7 SDK 文档）。

**表 17-5.** `AppDomain` 的选定方法

| 方法 | 含义 |
| --- | --- |
| `CreateDomain()` | 此静态方法允许你在当前进程中创建一个新的 `AppDomain`。 |
| `CreateInstance()` | 此方法在将外部程序集加载到调用应用程序域后，在该程序集中创建一个类型的实例。 |
| `ExecuteAssembly()` | 此方法根据文件名在应用程序域中执行一个 `*.exe` 程序集。 |
| `GetAssemblies()` | 此方法获取已加载到此应用程序域中的 .NET 程序集集合（基于 COM 或 C 的二进制文件将被忽略）。 |
| `GetCurrentThreadId()` | 此静态方法返回当前应用程序域中活动线程的 ID。 |
| `Load()` | 此方法用于将程序集动态加载到当前应用程序域中。 |
| `Unload()` | 这是另一个静态方法，允许你卸载给定进程中的指定 `AppDomain`。 |

**注意**

.NET 平台不允许你从内存中卸载特定的程序集。以编程方式卸载库的唯一方法是通过 `Unload()` 方法拆除托管应用程序域。

此外，`AppDomain` 类定义了一组属性，当你想要监控给定应用程序域的活动时，这些属性会很有用。表 17-6 记录了一些核心属性。

**表 17-6.** `AppDomain` 的选定属性

| 属性 | 含义 |
| --- | --- |
| `BaseDirectory` | 该属性获取程序集解析器用于探测程序集的目录路径。 |
| `CurrentDomain` | 此静态属性获取当前执行线程的应用程序域。 |
| `FriendlyName` | 该属性获取当前应用程序域的友好名称。 |
| `MonitoringIsEnabled` | 该属性获取或设置一个值，指示是否对当前进程中的应用程序域启用 CPU 和内存监控。一旦为进程启用了监控，便无法禁用它。 |
| `SetupInformation` | 该属性获取给定应用程序域的配置详细信息，由 `AppDomainSetup` 对象表示。 |

最后但同样重要的是，`AppDomain` 类支持一组事件，这些事件对应于应用程序域生命周期的各个方面。表 17-7 展示了一些你可以挂钩的更有用的事件。

**表 17-7. `AppDomain` 类型的选择性事件**

| 事件 | 含义 |
| --- | --- |
| `AssemblyLoad` | 当程序集被加载到内存中时发生。 |
| `AssemblyResolve` | 当程序集解析器无法找到所需程序集的位置时触发此事件。 |
| `DomainUnload` | 当 `AppDomain` 即将从宿主进程中卸载时发生。 |
| `FirstChanceException` | 此事件允许你在 CLR 开始查找合适的 `catch` 语句之前，收到应用程序域中已引发异常的通知。 |
| `ProcessExit` | 当默认应用程序域的父进程退出时，在默认应用程序域上发生此事件。 |
| `UnhandledException` | 当异常未被异常处理程序捕获时发生。 |

### 与默认应用程序域交互

回想一下，当 .NET 可执行文件启动时，CLR 会自动将其放入宿主进程的默认`AppDomain`中。这是自动且透明地完成的，你无需编写任何特定代码。但是，你的应用程序可以使用静态的`AppDomain.CurrentDomain`属性来访问此默认应用程序域。获得此访问点后，你可以挂钩任何感兴趣的事件，或使用`AppDomain`的方法和属性来执行一些运行时诊断。

要了解如何与默认应用程序域交互，请先创建一个名为`DefaultAppDomainApp`的新控制台应用程序项目。然后，用以下逻辑更新你的`Program`类，该类将使用`AppDomain`类的一些成员来显示有关默认应用程序域的一些详细信息：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with the default AppDomain *****\n");
        DisplayDADStats();
        Console.ReadLine();
    }

    private static void DisplayDADStats()
    {
        // Get access to the AppDomain for the current thread.
        AppDomain defaultAD = AppDomain.CurrentDomain;

        // Print out various stats about this domain.
        Console.WriteLine("Name of this domain: {0}", defaultAD.FriendlyName);
        Console.WriteLine("ID of domain in this process: {0}", defaultAD.Id);
        Console.WriteLine("Is this the default domain?: {0}", defaultAD.IsDefaultAppDomain());
        Console.WriteLine("Base directory of this domain: {0}", defaultAD.BaseDirectory);
    }
}
```

此示例的输出如下所示：

```
***** Fun with the default AppDomain *****
Name of this domain: DefaultAppDomainApp.exe
ID of domain in this process: 1
Is this the default domain?: True
Base directory of this domain: E:\MyCode\DefaultAppDomainApp\bin\Debug\
```

请注意，默认应用程序域的名称将与其中包含的可执行文件的名称相同（在此示例中为`DefaultAppDomainApp.exe`）。另请注意，基目录值（将用于探测外部所需的私有程序集）映射到已部署可执行文件的当前位置。

## 枚举已加载的程序集

还可以使用实例级方法`GetAssemblies()`来发现给定应用程序域中所有已加载的 .NET 程序集。该方法会返回一个`Assembly`对象数组，正如你在第 15 章中回忆的那样，它是`System.Reflection`命名空间的成员（因此别忘了在 C# 代码文件中导入此命名空间）。

为了说明这一点，在`Program`类中定义一个名为`ListAllAssembliesInAppDomain()`的新方法。这个辅助方法将获取所有已加载的程序集，并打印每个程序集的友好名称和版本。

```csharp
static void ListAllAssembliesInAppDomain()
{
    // 获取当前线程的 AppDomain。
    AppDomain defaultAD = AppDomain.CurrentDomain;
    // 现在获取默认 AppDomain 中所有已加载的程序集。
    Assembly[] loadedAssemblies = defaultAD.GetAssemblies();
    Console.WriteLine("***** 以下是 {0} 中加载的程序集 *****\n",
        defaultAD.FriendlyName);
    foreach(Assembly a in loadedAssemblies)
    {
        Console.WriteLine("-> 名称: {0}", a.GetName().Name);
        Console.WriteLine("-> 版本: {0}\n", a.GetName().Version);
    }
}
```

假设你已经更新了`Main()`方法来调用这个新成员，你会看到托管可执行文件的应用程序域当前正在使用以下 .NET 库：

```
***** 以下是 DefaultAppDomainApp.exe 中加载的程序集 *****
-> 名称: mscorlib
-> 版本: 4.0.0.0
-> 名称: DefaultAppDomainApp
-> 版本: 1.0.0.0
```

现在要明白，随着你编写新的 C# 代码，已加载程序集的列表随时可能发生变化。例如，假设你已经更新了`ListAllAssembliesInAppDomain()`方法，使其使用 LINQ 查询，按名称对已加载的程序集进行排序，如下所示：

```csharp
static void ListAllAssembliesInAppDomain()
{
    // 获取当前线程的 AppDomain。
    AppDomain defaultAD = AppDomain.CurrentDomain;
    // 现在获取默认 AppDomain 中所有已加载的程序集。
    var loadedAssemblies = from a in defaultAD.GetAssemblies()
                           orderby a.GetName().Name select a;
    Console.WriteLine("***** 以下是 {0} 中加载的程序集 *****\n",
        defaultAD.FriendlyName);
    foreach (var a in loadedAssemblies)
    {
        Console.WriteLine("-> 名称: {0}", a.GetName().Name);
        Console.WriteLine("-> 版本: {0}\n", a.GetName().Version);
    }
}
```

如果你再次运行该程序，你会看到`System.Core.dll`和`System.dll`也已加载到内存中，因为 LINQ to Objects API 需要它们。

```
***** 以下是 DefaultAppDomainApp.exe 中加载的程序集 *****
-> 名称: DefaultAppDomainApp
-> 版本: 1.0.0.0
-> 名称: mscorlib
-> 版本: 4.0.0.0
-> 名称: System
-> 版本: 4.0.0.0
-> 名称: System.Core
-> 版本: 4.0.0.0
```

### 接收程序集加载通知

如果你希望在 CLR 将新程序集加载到给定应用程序域时得到通知，可以处理`AssemblyLoad`事件。该事件使用`AssemblyLoadEventHandler`委托进行类型化，该委托可以指向任何以`System.Object`作为第一个参数、以`AssemblyLoadEventArgs`作为第二个参数的方法。

让我们在当前`Program`类中添加最后一个方法，名为`InitDAD()`。顾名思义，该方法将初始化默认应用程序域，具体方式是通过合适的 lambda 表达式处理`AssemblyLoad`事件。

```csharp
private static void InitDAD()
{
    // 此逻辑将在程序集创建后，
    // 打印加载到应用程序域中的任何程序集的名称。
    AppDomain defaultAD = AppDomain.CurrentDomain;
    defaultAD.AssemblyLoad += (o, s) =>
    {
        Console.WriteLine("{0} 已加载！", s.LoadedAssembly.GetName().Name);
    };
}
```

正如你所料，当你运行修改后的应用程序时，会在新程序集加载时收到通知。这里，我们只是使用传入的`AssemblyLoadedEventArgs`参数的`LoadedAssembly`属性来打印程序集的友好名称。

#### 源代码

你可以在第`17`章的子目录中找到`DefaultAppDomainApp`项目。

### 创建新的应用程序域

# 动态创建和管理AppDomain

回想一下，单个进程能够通过静态方法 `AppDomain.CreateDomain()` 托管多个应用程序域。虽然对于大多数 .NET 应用程序来说，动态创建新的 `AppDomain` 是一项相当不常见的任务，但理解其基本操作仍然很重要。例如，正如你将在本书后面看到的，当你构建动态程序集时（参见第 18 章），你需要将它们安装到自定义的 `AppDomain` 中。同样，一些 .NET 安全 API 要求你了解如何构造新的 `AppDomain`，以便根据提供的安全凭据隔离程序集。

为了研究如何动态创建新的应用程序域（以及如何将新程序集加载到这些自定义宿主中），创建一个名为 `CustomAppDomains` 的新控制台应用程序项目。`AppDomain.CreateDomain()` 方法已被多次重载。至少，你需要指定要构造的新应用程序域的友好名称。用以下代码更新你的 `Program` 类。这里，你利用了前面示例中的 `ListAllAssembliesInAppDomain()` 方法；不过，这次你将 `AppDomain` 对象作为传入参数传递进去进行分析。

## 示例：创建自定义AppDomain

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 自定义 AppDomain 的乐趣 *****\n");
        // 显示默认 AppDomain 中所有已加载的程序集。
        AppDomain defaultAD = AppDomain.CurrentDomain;
        ListAllAssembliesInAppDomain(defaultAD);
        // 创建一个新的 AppDomain。
        MakeNewAppDomain();
        Console.ReadLine();
    }

    private static void MakeNewAppDomain()
    {
        // 在当前进程中创建一个新的 AppDomain 并
        // 列出已加载的程序集。
        AppDomain newAD = AppDomain.CreateDomain("SecondAppDomain");
        ListAllAssembliesInAppDomain(newAD);
    }

    static void ListAllAssembliesInAppDomain(AppDomain ad)
    {
        // 现在获取默认 AppDomain 中所有已加载的程序集。
        var loadedAssemblies = from a in ad.GetAssemblies()
                               orderby a.GetName().Name select a;
        Console.WriteLine("***** 以下是 {0} 中加载的程序集 *****\n",
            ad.FriendlyName);
        foreach (var a in loadedAssemblies)
        {
            Console.WriteLine("-> 名称: {0}", a.GetName().Name);
            Console.WriteLine("-> 版本: {0}\n", a.GetName().Version);
        }
    }
}
```

如果你运行当前示例，你会看到默认应用程序域（`CustomAppDomains.exe`）已加载了 `mscorlib.dll`、`System.dll`、`System.Core.dll` 和 `CustomAppDomains.exe`，这是由当前项目的 C# 代码库决定的。然而，新的应用程序域只包含 `mscorlib.dll`，正如你所记得的，这是 CLR 为每个应用程序域始终加载的一个 .NET 程序集。

```
***** 自定义 AppDomain 的乐趣 *****
***** 以下是 CustomAppDomains.exe 中加载的程序集 *****
-> 名称: CustomAppDomains
-> 版本: 1.0.0.0
-> 名称: mscorlib
-> 版本: 4.0.0.0
-> 名称: System
-> 版本: 4.0.0.0
-> 名称: System.Core
-> 版本: 4.0.0.0
***** 以下是 SecondAppDomain 中加载的程序集 *****
-> 名称: mscorlib
-> 版本: 4.0.0.0
```

**注意**

如果你调试此项目（通过 F5），你会发现每个 `AppDomain` 中加载了许多额外的程序集，这些程序集由 Visual Studio 调试进程使用。直接运行此项目（通过 Ctrl+F5）将只显示每个 `AppDomain` 直接包含的程序集。

如果你有传统 Windows 背景，这可能会显得违反直觉。（你可能认为，两个应用程序域都可以访问相同的程序集集合。）但请记住，程序集是加载到应用程序域中，而不是直接加载到进程本身。

### 将程序集加载到自定义应用程序域中

CLR 总是会在需要时将程序集加载到默认应用程序域中。然而，如果你手动创建新的 `AppDomain`，你可以使用 `AppDomain.Load()` 方法将程序集加载到该 `AppDomain` 中。另外，请注意，可以调用 `AppDomain.ExecuteAssembly()` 方法来加载 `*.exe` 程序集并执行其 `Main()` 方法。

假设你想将 `CarLibrary.dll` 加载到新的辅助 `AppDomain` 中。如果你已将此库复制到当前应用程序的 `\bin\Debug` 文件夹中，你可以按如下方式更新 `MakeNewAppDomain()` 方法（请确保导入 `System.IO` 命名空间以访问 `FileNotFoundException` 类）：

```csharp
private static void MakeNewAppDomain()
{
    // Make a new AppDomain in the current process.
    AppDomain newAD = AppDomain.CreateDomain("SecondAppDomain");
    try
    {
        // Now load CarLibrary.dll into this new domain.
        newAD.Load("CarLibrary");
    }
    catch (FileNotFoundException ex)
    {
        Console.WriteLine(ex.Message);
    }
    // List all assemblies.
    ListAllAssembliesInAppDomain(newAD);
}
```

这次，程序的输出将如下所示（注意 `CarLibrary.dll` 的存在）：

```
***** Fun with Custom AppDomains *****
***** Here are the assemblies loaded in CustomAppDomains.exe *****
-> Name: CustomAppDomains
-> Version: 1.0.0.0
-> Name: mscorlib
-> Version: 4.0.0.0
-> Name: System
-> Version: 4.0.0.0
-> Name: System.Core
-> Version: 4.0.0.0
***** Here are the assemblies loaded in SecondAppDomain *****
-> Name: CarLibrary
-> Version: 2.0.0.0
-> Name: mscorlib
-> Version: 4.0.0.0
```

**注意**

请记住，如果你调试此应用程序，你将看到许多额外的库被加载到每个应用程序域中。

### 以编程方式卸载 AppDomain

需要指出的是，CLR 不允许卸载单个 .NET 程序集。但是，使用 `AppDomain.Unload()` 方法，你可以选择性地从宿主进程中卸载给定的应用程序域。当你这样做时，该应用程序域将依次卸载每个程序集。

回想一下，`AppDomain` 类型定义了 `DomainUnload` 事件，当自定义应用程序域从包含它的进程中卸载时会触发该事件。另一个值得关注的事件是 `ProcessExit` 事件，当默认应用程序域从进程中卸载时会触发该事件（这显然意味着进程本身的终止）。

如果你想以编程方式从宿主进程中卸载 `newAD`，并在关联的应用程序域被销毁时得到通知，你可以使用以下附加逻辑更新 `MakeNewAppDomain()`：

### 理解对象上下文边界

正如你刚刚看到的，`AppDomain`是进程内用于托管 .NET 程序集的逻辑分区。与此相关的是，给定的应用程序域可以进一步细分为许多上下文边界。简而言之，.NET 上下文为单个`AppDomain`提供了一种为给定对象建立“特定家园”的方式。

> **注意**
> 虽然理解进程和应用程序域非常重要，但大多数 .NET 应用程序永远不会要求你处理对象上下文。我包含这些概述材料只是为了描绘一个更完整的图景。

通过使用上下文，CLR 能够通过拦截进出给定上下文的方法调用来确保具有特殊运行时需求的对象以适当且一致的方式得到处理。这个拦截层允许 CLR 调整当前方法调用以符合给定对象的上下文设置。例如，如果你定义了一个需要自动线程安全的 C# 类类型（使用`[Synchronization]`属性），CLR 将在分配期间创建一个“同步上下文”。

正如进程定义了一个默认的`AppDomain`一样，每个应用程序域都有一个默认上下文。这个默认上下文（有时称为上下文 0，因为它始终是应用程序域内创建的第一个上下文）用于分组那些没有特定或独特上下文需求的 .NET 对象。正如你所料，绝大多数 .NET 对象都被加载到上下文 0 中。如果 CLR 确定一个新创建的对象有特殊需求，则会在宿主应用程序域内创建一个新的上下文边界。图 17-3 说明了进程/`AppDomain`/上下文的关系。

![A340876_8_En_17_Fig3_HTML.jpg](img/A340876_8_En_17_Fig3_HTML.jpg)

图 17-3. 进程、应用程序域和上下文边界

#### 上下文灵活和上下文绑定类型

不需要任何特殊上下文处理的 .NET 对象被称为上下文灵活对象。这些对象可以从宿主`AppDomain`内的任何位置访问，而不会干扰对象的运行时需求。构建上下文灵活对象很容易，因为你什么都不用做（具体来说，你不需要用任何上下文属性修饰类型，也不需要从`System.ContextBoundObject`基类派生）。示例如下：

```csharp
// A context-agile object is loaded into context zero.
class SportsCar{}
```

另一方面，确实需要上下文分配的对象被称为上下文绑定对象，它们必须派生自`System.ContextBoundObject`基类。这个基类强化了一个事实，即所讨论的对象只能在其被创建的上下文中正常运行。考虑到 .NET 上下文的作用，可以推断，如果上下文绑定对象以某种方式最终进入不兼容的上下文，那么在最不合时宜的时候肯定会发生糟糕的事情。

除了派生自`System.ContextBoundObject`之外，上下文敏感类型还会被一种特殊的 .NET 属性（毫不奇怪地）称为上下文属性所修饰。所有上下文属性都派生自`ContextAttribute`基类。让我们看一个例子。

#### 定义上下文绑定对象

假设你想定义一个本质上是自动线程安全的类（`SportsCarTS`），即使你没有在成员实现中硬编码线程同步逻辑。为此，请从`ContextBoundObject`派生并应用`[Synchronization]`属性，如下所示：

```csharp
using System.Runtime.Remoting.Contexts;
// This context-bound type will only be loaded into a
// synchronized (hence thread-safe) context.
[Synchronization]
class SportsCarTS : ContextBoundObject
{}
```

带有`[Synchronization]`特性的类型会被加载到线程安全的上下文中。考虑到`SportsCarTS`类类型的特殊上下文需求，想象一下如果已分配的对象从同步上下文移动到非同步上下文会发生什么问题。该对象突然不再线程安全，因此会成为大规模数据损坏的候选对象，因为大量线程正试图与（现在线程易变的）引用对象进行交互。为了确保 CLR 不会将`SportsCarTS`对象移出同步上下文，只需从`ContextBoundObject`派生即可。

### 检查对象的上下文

尽管你编写的应用程序中很少有需要以编程方式与上下文交互的，但这里有一个说明性示例。创建一个名为`ObjectContextApp`的新控制台应用程序项目。该应用程序定义了一个上下文灵活类（`SportsCar`）和一个上下文绑定类型（`SportsCarTS`），如下所示：

```csharp
private static void MakeNewAppDomain()
{
    // Make a new AppDomain in the current process.
    AppDomain newAD = AppDomain.CreateDomain("SecondAppDomain");
    newAD.DomainUnload += (o, s) =>
    {
        Console.WriteLine("The second AppDomain has been unloaded!");
    };
    try
    {
        // Now load CarLibrary.dll into this new domain.
        newAD.Load("CarLibrary");
    }
    catch (FileNotFoundException ex)
    {
        Console.WriteLine(ex.Message);
    }
    // List all assemblies.
    ListAllAssembliesInAppDomain(newAD);
    // Now tear down this AppDomain.
    AppDomain.Unload(newAD);
}
```

如果你想在默认应用程序域被卸载时得到通知，请修改你的`Main()`方法来处理默认应用程序域的`ProcessExit`事件，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Custom AppDomains *****\n");
    // Show all loaded assemblies in default AppDomain.
    AppDomain defaultAD = AppDomain.CurrentDomain;
    defaultAD.ProcessExit += (o, s) =>
    {
        Console.WriteLine("Default AD unloaded!");
    };
    ListAllAssembliesInAppDomain(defaultAD);
    MakeNewAppDomain();
    Console.ReadLine();
}
```

至此，我们对 .NET 应用程序域的探讨就结束了。为了总结本章，让我们看看另一个层次的分区，它用于将对象分组到上下文边界中。

### 源代码

你可以在`Chapter 17`子目录中找到`CustomAppDomains`项目。

```markdown
## 17. 理解 CLR 如何管理进程、应用程序域和上下文

```csharp
using System;
using System.Runtime.Remoting.Contexts; // For Context type.
using System.Threading;  // For Thread type.
// SportsCar has no special contextual
// needs and will be loaded into the
// default context of the AppDomain.
class SportsCar
{
    public SportsCar()
    {
        // Get context information and print out context ID.
        Context ctx = Thread.CurrentContext;
        Console.WriteLine("{0} object in context {1}",
            this.ToString(), ctx.ContextID);
        foreach(IContextProperty itfCtxProp in ctx.ContextProperties)
            Console.WriteLine("-> Ctx Prop: {0}", itfCtxProp.Name);
    }
}
// SportsCarTS demands to be loaded in
// a synchronization context.
[Synchronization]
class SportsCarTS : ContextBoundObject
{
    public SportsCarTS()
    {
        // Get context information and print out context ID.
        Context ctx = Thread.CurrentContext;
        Console.WriteLine("{0} object in context {1}",
            this.ToString(), ctx.ContextID);
        foreach(IContextProperty itfCtxProp in ctx.ContextProperties)
            Console.WriteLine("-> Ctx Prop: {0}", itfCtxProp.Name);
    }
}
```

请注意，每个构造函数都通过静态的`Thread.CurrentContext`属性从当前执行线程获取一个`Context`对象。使用`Context`对象，你可以打印关于上下文边界的信息，例如其分配的 ID，以及通过`Context.ContextProperties`获取的一组描述符。该属性返回一个实现`IContextProperty`接口的对象数组，每个描述符通过`Name`属性暴露。现在，更新`Main()`以分配每个类类型的一个实例，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Object Context *****\n");
    // Objects will display contextual info upon creation.
    SportsCar sport = new SportsCar();
    Console.WriteLine();
    SportsCar sport2 = new SportsCar();
    Console.WriteLine();
    SportsCarTS synchroSport = new SportsCarTS();
    Console.ReadLine();
}
```

当对象创建时，类构造函数将输出各种上下文中心信息（“租约生存期服务属性”输出是.NET 远程处理层的一个底层方面，可以忽略）。

```
***** Fun with Object Context *****
ObjectContextApp.SportsCar object in context 0
-> Ctx Prop: LeaseLifeTimeServiceProperty
ObjectContextApp.SportsCar object in context 0
-> Ctx Prop: LeaseLifeTimeServiceProperty
ObjectContextApp.SportsCarTS object in context 1
-> Ctx Prop: LeaseLifeTimeServiceProperty
-> Ctx Prop: Synchronization
```

由于`SportsCar`类没有用上下文特性进行限定，CLR 将`sport`和`sport2`分配到了上下文 0（即默认上下文）。然而，`SportsCarTS`对象被加载到一个唯一的上下文边界中（其上下文 ID 被分配为 1），因为该上下文绑定类型带有`[Synchronization]`特性。

### 源代码

你可以在`Chapter 17`子目录中找到`ObjectContextApp`项目。

## 总结进程、AppDomain 和上下文

至此，你应该对 CLR 如何托管.NET 程序集有了更好的理解。以下是关键点：

*   一个.NET 进程托管一个或多个应用程序域。每个 AppDomain 能够托管任意数量的相关.NET 程序集。AppDomain 可以由 CLR（或通过`System.AppDomain`类型以编程方式）独立加载和卸载。

*   一个给定的 AppDomain 由一个或多个上下文组成。通过使用上下文，CLR 能够将“特殊需求”对象放入逻辑容器中，以确保其运行时需求得到满足。

如果前面的内容对你来说似乎有点过于底层，请不要担心。大多数情况下，CLR 会自动为你处理进程、应用程序域和上下文的细节。然而，好消息是，这些信息为理解.NET 平台下的多线程编程提供了坚实的基础。

## 总结

本章的重点是研究.NET 可执行映像如何被.NET 平台托管。正如你所见，长期存在的 Windows 进程概念在底层已被修改，以适应 CLR 的需求。单个进程（可以通过`System.Diagnostics.Process`类型以编程方式操作）现在由一个或多个应用程序域组成，这些域代表了进程内隔离且独立的边界。

如你所见，单个进程可以托管多个应用程序域，每个域都能够托管和执行任意数量的相关程序集。此外，单个应用程序域可以包含任意数量的上下文边界。通过使用这种额外的类型隔离级别，CLR 可以确保特殊需求对象得到正确处理。

## 18. 理解 CIL 和动态程序集的作用

当构建一个完整的.NET 应用程序时，你几乎肯定会使用 C#（或类似的托管语言，如 Visual Basic），因为它具有固有的生产力和易用性。然而，正如你在第一章中学到的，托管编译器的作用是将`*.cs`代码文件转换为 CIL 代码、类型元数据和程序集清单。事实证明，CIL 是一种完整的.NET 编程语言，拥有自己的语法、语义和编译器（`ilasm.exe`）。

在本章中，你将了解.NET 的母语。你将理解 CIL 指令、CIL 特性和 CIL 操作码之间的区别。然后，你将学习.NET 程序集的往返工程以及各种 CIL 编程工具的作用。本章的其余部分将引导你使用 CIL 语法定义命名空间、类型和成员的基础知识。本章将以对`System.Reflection.Emit`命名空间作用的考察结束，并解释如何在运行时动态构建程序集（包含 CIL 指令）。

当然，很少有程序员需要日常处理原始的 CIL 代码。因此，我将从探讨几个理由开始本章，说明为什么了解这种底层.NET 语言的语法和语义可能值得你花时间。

### 学习 CIL 语法的动机

CIL 是.NET 平台真正的母语。当你使用你选择的托管语言（C#、VB、F#等）构建.NET 程序集时，相应的编译器会将你的源代码转换为 CIL 代码。像任何编程语言一样，CIL 提供了大量的结构和实现相关的标记。鉴于 CIL 只是另一种.NET 编程语言，因此可以直接使用 CIL 和随.NET Framework SDK 一起提供的 CIL 编译器（`ilasm.exe`）来构建你的.NET 程序集，这应该不足为奇。
```