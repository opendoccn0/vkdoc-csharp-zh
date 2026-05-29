# 18. 动态类型与动态语言运行时

.NET 4.0 为 C# 语言引入了一个新关键字，即 `dynamic`。此关键字允许你将类似脚本的行为融入强类型、类型安全、分号和花括号的世界中。使用这种松散类型，你可以大大简化一些复杂的编码任务，并且还能获得与多种兼容 .NET Core 的动态语言进行互操作的能力。

在本章中，你将了解 C# `dynamic` 关键字，并理解如何使用动态语言运行时 (DLR) 将松散类型的调用映射到正确的内存对象。在了解了 DLR 提供的服务之后，你将看到使用动态类型来简化如何执行后期绑定方法调用（通过反射服务）以及轻松与旧版 COM 库通信的示例。

**注意**：不要将 C# `dynamic` 关键字与*动态程序集*的概念混淆（参见第 19 章）。虽然在构建动态程序集时可以使用 `dynamic` 关键字，但它们最终是两个独立的概念。

## C# `dynamic` 关键字的作用

在第 3 章中，你学习了 `var` 关键字，它允许你定义局部变量，其底层数据类型在编译时根据初始赋值确定（回想一下，这被称为*隐式类型*）。一旦完成初始赋值，你就拥有了一个强类型变量，任何尝试分配不兼容值的操作都会导致编译器错误。

为了开始研究 C# 的 `dynamic` 关键字，请创建一个名为 `DynamicKeyword` 的新控制台应用程序项目。现在，在 `Program` 类中编写以下方法，并验证如果取消注释，最后的代码语句确实会触发编译时错误：

```csharp
static void ImplicitlyTypedVariable()
{
    // a 是 List<int> 类型。
    var a = new List<int> {90};
    // 这会导致编译时错误！
    // a = "Hello";
}
```

仅仅为了使用隐式类型而使用它，被一些人认为是不良风格（如果你知道需要一个 `List<int>`，就直接声明一个 `List<int>`）。然而，正如你在第 13 章中看到的，隐式类型在 LINQ 中非常有用，因为许多 LINQ 查询会返回匿名类的枚举（通过投影），而这些匿名类无法直接在 C# 代码中声明。不过，即使在这种情况下，隐式类型变量实际上仍然是强类型的。

与此相关的是，正如你在第 6 章中学到的，`System.Object` 是 .NET Core 框架中最顶层的父类，可以表示任何东西。同样，如果你声明一个 `object` 类型的变量，你拥有的是一个强类型的数据；然而，它在内存中指向的内容可能会根据引用的赋值而不同。要访问对象引用在内存中指向的成员，你需要执行显式转换。

假设你有一个名为 `Person` 的简单类，它定义了两个自动属性（`FirstName` 和 `LastName`），都封装了 `string` 类型。现在，观察以下代码：

```csharp
static void UseObjectVariable()
{
    // 假设我们有一个名为 Person 的类。
    object o = new Person() { FirstName = "Mike", LastName = "Larson" };
    // 必须将 object 转换为 Person 才能访问
    // Person 的属性。
    Console.WriteLine("Person's first name is {0}", ((Person)o).FirstName);
}
```

现在，回到 `dynamic` 关键字。从高层次来看，你可以将 `dynamic` 关键字视为 `System.Object` 的一种特殊形式，因为任何值都可以分配给动态数据类型。乍一看，这可能会显得非常令人困惑，因为你现在似乎有了三种方式来定义底层类型未在代码库中直接指示的数据。例如，这个方法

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

如果从 `Main()` 中调用，将打印出以下内容：

```
s1 is of type: System.String
s2 is of type: System.String
s3 is of type: System.String
```

动态变量与隐式声明或通过 `System.Object` 引用声明的变量之间的巨大区别在于，它*不是强类型*的。换句话说，动态数据不是*静态类型*的。就 C# 编译器而言，使用 `dynamic` 关键字声明的数据点可以分配任何初始值，并且在其生命周期内可以重新分配为任何新的（可能不相关的）值。考虑以下方法及其输出结果：

```csharp
static void ChangeDynamicDataType()
{
    // 声明一个名为 "t" 的单个动态数据点。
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

在目前的研究阶段，请注意，如果你将 `t` 变量声明为 `System.Object`，上述代码的编译和执行结果将完全相同。然而，你很快就会看到，`dynamic` 关键字提供了许多额外的功能。

### 调用动态声明数据的成员

鉴于动态变量可以随时采用任何类型的身份（就像 `System.Object` 类型的变量一样），你接下来可能会想到的问题是如何调用动态变量的成员（属性、方法、索引器、注册事件等）。从语法上讲，这看起来也没什么不同。只需对动态数据变量应用点运算符，指定一个公共成员，并提供任何参数（如果需要）。

然而（这是一个非常重要的“然而”），你指定的成员的有效性**不会**由编译器检查！请记住，与定义为 `System.Object` 的变量不同，动态数据不是静态类型的。直到运行时，你才会知道所调用的动态数据是否支持指定的成员，是否传递了正确的参数，成员名称是否拼写正确，等等。因此，尽管看起来可能很奇怪，但以下方法可以完美编译：

```csharp
static void InvokeMembersOnDynamicData()
{
    dynamic textData1 = "Hello";
    Console.WriteLine(textData1.ToUpper());
    // 你可能会期望这里出现编译器错误！
    // 但它们编译得很好。
    Console.WriteLine(textData1.toupper());
    Console.WriteLine(textData1.Foo(10, "ee", DateTime.Now));
}
```

注意对 `WriteLine()` 的第二次调用试图在动态数据点上调用一个名为 `toupper()` 的方法（注意大小写错误——应该是 `ToUpper()`）。如你所见，`textData1` 是 `string` 类型，因此，你知道它没有一个全小写字母的方法。此外，`string` 肯定没有一个名为 `Foo()` 的方法，该方法接受 `int`、`string` 和 `DataTime` 对象！

尽管如此，C# 编译器还是满意的。但是，如果你从 `Main()` 内部调用此方法，你将得到类似于以下输出的运行时错误：

```
Unhandled Exception: Microsoft.CSharp.RuntimeBinder.RuntimeBinderException:
'string' does not contain a definition for 'toupper'
```

调用动态数据成员与强类型数据成员的另一个明显区别是，当你对动态数据应用点运算符时，你*不会*看到预期的 Visual Studio IntelliSense。IDE 将允许你输入你能想到的任何成员名称。

# 动态数据与 `dynamic` 关键字

动态数据无法使用 IntelliSense 是合理的。但是，请记住，这意味着你在此类数据点上键入 C# 代码时需要格外小心。任何拼写错误或成员大小写不正确都会引发运行时错误，具体来说是 `RuntimeBinderException` 类的实例。

`RuntimeBinderException` 表示当你尝试调用动态数据类型上实际不存在的成员时（如 `toupper()` 和 `Foo()` 方法的情况）将抛出的错误。如果你为确实存在的成员指定了错误的参数数据，也会引发同样的错误。

由于动态数据非常不稳定，每当你调用使用 C# `dynamic` 关键字声明的变量上的成员时，你可以将这些调用包装在适当的 `try`/`catch` 块中，并以优雅的方式处理错误，如下所示：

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

如果你再次调用此方法，你会发现对 `ToUpper()` 的调用（注意大写的 *T* 和 *U*）工作正常；但是，随后你会发现错误数据显示在控制台上。

```
HELLO
'string' does not contain a definition for 'toupper'
```

当然，将所有动态方法调用包装在 `try`/`catch` 块中的过程相当繁琐。只要你注意拼写和参数传递，这并非必需。但是，当你可能事先不知道目标类型上是否存在某个成员时，捕获异常会很方便。

### `dynamic` 关键字的作用域

回想一下，隐式类型数据（使用 `var` 关键字声明）仅适用于成员作用域内的局部变量。`var` 关键字永远不能用作返回值、参数或类/结构的成员。然而，`dynamic` 关键字并非如此。考虑以下类定义：

```csharp
class VeryDynamicClass
{
    // 一个动态字段。
    private static dynamic _myDynamicField;
    // 一个动态属性。
    public dynamic DynamicProperty { get; set; }
    // 一个动态返回类型和一个动态参数类型。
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

你现在可以按预期调用公共成员；但是，由于你在操作动态方法和属性，你无法完全确定数据类型是什么！可以肯定的是，`VeryDynamicClass` 定义在实际应用程序中可能没什么用，但它确实说明了可以应用此 C# 关键字的作用域。

### `dynamic` 关键字的限制

虽然可以使用 `dynamic` 关键字定义很多东西，但其用法存在一些限制。虽然它们不是致命问题，但要知道，动态数据项在调用方法时不能使用 lambda 表达式或 C# 匿名方法。例如，即使目标方法确实接受一个接受 `string` 值并返回 `void` 的委托参数，以下代码也总是会导致错误：

```csharp
dynamic a = GetDynamicObject();
// 错误！动态数据上的方法不能使用 lambda！
a.Method(arg => Console.WriteLine(arg));
```

要规避此限制，你需要直接使用底层委托，采用第 12 章中描述的技术。另一个限制是动态数据点无法理解任何扩展方法（参见第 11 章）。不幸的是，这也包括来自 LINQ API 的任何扩展方法。因此，使用 `dynamic` 关键字声明的变量在 LINQ to Objects 和其他 LINQ 技术中的用途有限。

```csharp
dynamic a = GetDynamicObject();
// 错误！动态数据找不到 Select() 扩展方法！
var data = from d in a select d;
```

### `dynamic` 关键字的实际用途

鉴于动态数据不具备强类型特性、不会在编译时进行检查、无法触发 IntelliSense 智能提示，也不能作为 LINQ 查询的目标，你完全有理由认为，仅仅为了使用而使用 `dynamic` 关键字是一种糟糕的编程实践。

然而，在某些特定场景下，`dynamic` 关键字可以大幅减少你需要手动编写的代码量。具体来说，如果你正在构建一个大量使用后期绑定（通过反射）的 .NET Core 应用程序，`dynamic` 关键字可以为你节省编码时间。同样，如果你正在构建一个需要与旧版 COM 库（例如 Microsoft Office 产品）通信的 .NET Core 应用程序，通过 `dynamic` 关键字可以极大地简化你的代码库。最后再举一个例子，使用 ASP.NET Core 构建的 Web 应用程序经常使用 `ViewBag` 类型，而该类型也可以通过 `dynamic` 关键字以更简化的方式进行访问。

> **注意**
> COM 交互严格来说是 Windows 平台的范式，并且会移除应用程序的跨平台能力。

就像任何“捷径”一样，你需要权衡利弊。使用 `dynamic` 关键字是在代码简洁性与类型安全性之间的一种权衡。虽然 C# 本质上是一种强类型语言，但你可以在逐个调用的基础上选择启用（或禁用）动态行为。请始终记住，你并非必须使用 `dynamic` 关键字。你总是可以通过手动编写替代代码（通常代码量会多得多）来达到相同的最终结果。

## 动态语言运行时的作用

既然你已经更好地理解了“动态数据”的含义，接下来让我们了解它是如何被处理的。自 .NET 4.0 发布以来，公共语言运行时 (CLR) 得到了一个名为动态语言运行时 (DLR) 的补充运行时环境的增强。“动态运行时”的概念当然并不新鲜。事实上，许多编程语言，如 JavaScript、LISP、Ruby 和 Python，已经使用它多年了。简而言之，动态运行时允许动态语言完全在运行时发现类型，而无需进行编译时检查。

> **注意**
> 虽然 DLR 的许多功能已被移植到 .NET Core（从 3.0 版本开始），但 .NET Core 3.1 和 .NET 4.8 中的 DLR 尚未实现功能对等。预计许多新功能将在 .NET Core 5（也称为 .NET 5）中引入 DLR。

如果你有强类型语言（包括不使用动态类型的 C#）的背景，这种运行时的概念可能看起来并不理想。毕竟，你通常希望尽可能多地收到编译时错误，而不是运行时错误。尽管如此，动态语言/运行时确实提供了一些有趣的功能，包括以下内容：

- 极其灵活的代码库。你可以在不大量更改数据类型的情况下重构代码。
- 一种与在不同平台和编程语言中构建的多种对象类型进行互操作的简单方法。
- 一种在运行时于内存中向类型添加或移除成员的方法。

DLR 的一个作用是使各种动态语言能够在 .NET 运行时上运行，并让它们能够与其他 .NET 代码进行互操作。这些语言存在于一个动态的宇宙中，其中类型仅在运行时被发现。然而，这些语言可以访问丰富的 .NET 基类库。更棒的是，得益于 `dynamic` 关键字的引入，它们的代码库可以与 C# 进行互操作（反之亦然）。

> **注意**
> 本章不会讨论如何使用 DLR 与动态语言进行集成。

### 表达式树的作用

DLR 利用*表达式树*来以中立的方式捕获动态调用的含义。例如，以下 C# 代码：

```csharp
dynamic d = GetSomeData();
d.SuperMethod(12);
```

在这个例子中，DLR 会自动构建一个表达式树，其实际含义是：“在对象 `d` 上调用名为 `SuperMethod` 的方法，并传入数字 `12` 作为参数。” 这些信息（正式称为*有效负载*）随后被传递给正确的运行时绑定器，该绑定器可能是 C# 动态绑定器，或者（稍后会解释）是旧版 COM 对象。

从这里开始，请求被映射到目标对象所需的调用结构中。这些表达式树的好处（除了你不需要手动创建它们之外）在于，它允许你编写固定的 C# 代码语句，而无需担心底层实际目标是什么。

### 表达式树的动态运行时查找

如前所述，DLR 会将表达式树传递给目标对象；然而，这种调度会受到几个因素的影响。如果动态数据类型在内存中指向一个 COM 对象，则表达式树会被发送到一个名为 `IDispatch` 的低级 COM 接口。你可能知道，这个接口是 COM 整合其自身一套动态服务的方式。然而，COM 对象可以在不使用 DLR 或 C# `dynamic` 关键字的情况下在 .NET 应用程序中使用。但这样做（正如你将看到的）往往会导致更复杂的 C# 编码。

如果动态数据不指向 COM 对象，则表达式树可能会被传递给一个实现了 `IDynamicObject` 接口的对象。该接口在幕后被用来允许某种语言（例如 IronRuby）获取 DLR 表达式树并将其映射到 Ruby 特定的细节。

最后，如果动态数据指向的对象*不是* COM 对象，并且*没有*实现 `IDynamicObject`，那么该对象就是一个普通的、日常的 .NET 对象。在这种情况下，表达式树会被分派给 C# 运行时绑定器进行处理。将表达式树映射到 .NET 特定细节的过程涉及反射服务。

在表达式树被给定的绑定器处理之后，动态数据将被解析为真实的内存中数据类型，然后使用任何必要的参数调用正确的方法。现在，让我们看看 DLR 的一些实际用途，从简化后期绑定的 .NET 调用开始。

## 使用动态类型简化后期绑定调用

使用 `dynamic` 关键字的一个典型场景是在处理反射服务时，特别是进行后期绑定方法调用。在第 17 章中，你已经看到了一些此类方法调用有用的例子，最常见的是在构建某种可扩展应用程序时。当时，你学习了如何使用 `Activator.CreateInstance()` 方法创建一个在编译时（除了其显示名称外）一无所知的 `object`。然后，你可以利用 `System.Reflection` 命名空间中的类型通过后期绑定来调用成员。回顾第 17 章中的以下示例：

```
static void CreateUsingLateBinding(Assembly asm)
{
    try
    {
        // 获取 Minivan 类型的元数据。
        Type miniVan = asm.GetType("CarLibrary.MiniVan");
        // 动态创建 Minivan 实例。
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

虽然这段代码能按预期工作，但你可能会同意它有点笨拙。你必须手动使用 `MethodInfo` 类，手动查询元数据，等等。以下是同一方法的另一个版本，现在使用了 C# 的 `dynamic` 关键字和 DLR：

```
static void InvokeMethodWithDynamicKeyword(Assembly asm)
{
    try
    {
        // 获取 Minivan 类型的元数据。
        Type miniVan = asm.GetType("CarLibrary.MiniVan");
        // 动态创建 Minivan 实例并调用方法！
        dynamic obj = Activator.CreateInstance(miniVan);
        obj.TurboBoost();
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

通过使用 `dynamic` 关键字声明 `obj` 变量，反射的繁重工作就由 DLR 代劳了。

### 利用 `dynamic` 关键字传递参数

当你需要对带参数的方法进行后期绑定调用时，DLR 的实用性就更加明显了。当你使用“繁琐”的反射调用时，参数需要被打包成一个 `objects` 数组，然后传递给 `MethodInfo` 的 `Invoke()` 方法。

为了用一个新示例来说明，首先创建一个名为 `LateBindingWithDynamic` 的新 C# 控制台应用程序项目。接下来，向当前解决方案添加一个类库项目（使用 `文件` ➤ `添加` ➤ `新建项目` 菜单选项），命名为 `MathLibrary`（确保 `LateBindingWithDynamic` 仍然是启动项目）。将 `MathLibrary` 项目中的初始 `Class1.cs` 文件重命名为 `SimpleMath.cs`，并按如下方式实现该类：

```
public class SimpleMath
{
    public int Add(int x, int y)
    {
        return x + y;
    }
}
```

使用以下内容更新 `MathLibrary.csproj` 文件（以将编译后的程序集复制到 `LateBindingWithDynamic` 目标目录）：

`注意`

如果你不熟悉此项目项，请查阅第 17 章中的相关技术以获取完整详细信息。

现在，将 `System.Reflection` 和 `Microsoft.CSharp.RuntimeBinder` 命名空间导入到控制台应用程序项目的 `Program.cs` 文件中。接下来，向 `Program` 类添加以下方法，该方法使用典型的反射 API 调用来调用 `Add()` 方法：

```
private static void AddWithReflection()
{
    Assembly asm = Assembly.LoadFrom("MathLibrary");
    try
    {
        // 获取 SimpleMath 类型的元数据。
        Type math = asm.GetType("MathLibrary.SimpleMath");
        // 动态创建 SimpleMath 实例。
        object obj = Activator.CreateInstance(math);
        // 获取 Add 方法的信息。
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

现在，考虑通过以下新方法使用 `dynamic` 关键字对上述逻辑进行的简化：

```
private static void AddWithDynamic()
{
    Assembly asm = Assembly.LoadFrom("MathLibrary");
    try
    {
        // 获取 SimpleMath 类型的元数据。
        Type math = asm.GetType("MathLibrary.SimpleMath");
        // 动态创建 SimpleMath 实例。
        dynamic obj = Activator.CreateInstance(math);
        // 注意我们现在可以多么轻松地调用 Add()。
        Console.WriteLine("Result is: {0}", obj.Add(10, 70));
    }
    catch (RuntimeBinderException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

相当不错！如果你从 `Main()` 方法中调用这两个方法，你会看到相同的输出。然而，使用 `dynamic` 关键字时，你为自己节省了不少工作量。使用动态定义的数据，你不再需要手动将参数打包成对象数组、查询程序集元数据或其他此类细节。如果你正在构建一个大量使用动态加载/后期绑定的应用程序，我相信你能看到这些代码节省量会随着时间的推移而累积。

## 使用动态数据简化 COM 互操作（仅限 Windows）

让我们看看在 COM 互操作项目上下文中 `dynamic` 关键字的另一个有用案例。现在，如果你没有太多 COM 开发背景，请注意，在接下来的示例中，编译后的 COM 库包含元数据，就像 .NET Core 库一样；但是，其格式完全不同。因此，如果 .NET Core 程序需要与 COM 对象通信，首要任务是生成所谓的*互操作程序集*（在以下段落中描述）。这样做非常简单。

> **注意**
>
> 如果你没有安装 `Visual Studio Tools for Office` (VSTO) 独立组件或“Office/SharePoint 开发”工作负载，则需要安装才能完成本节内容。你可以重新运行安装程序以选择缺失的组件，或者使用 Visual Studio 快速启动 (`Ctrl+Q`)。在快速启动中键入 `Visual Studio Tools for Office`，然后选择“安装”选项。

首先，创建一个名为 `ExportDataToOfficeApp` 的新控制台应用程序，激活“添加 COM 引用”对话框，选择“COM”选项卡，然后找到你想要使用的 COM 库（见图 18-1）。

![../images/340876_9_En_18_Chapter/340876_9_En_18_Fig1_HTML.jpg](img/340876_9_En_18_Fig1_HTML.jpg)

**图 18-1.** “添加引用”对话框的“COM”选项卡将显示你机器上所有已注册的 COM 库

> **注意**
>
> 请注意，几个重要的 Microsoft 对象模型（包括 Office 产品）目前只能通过 COM 互操作访问。因此，即使你没有直接构建 COM 应用程序的经验，也可能需要从 .NET Core 程序中使用它们。

一旦你选择了 COM 库，IDE 将生成一个包含 COM 元数据的 .NET 描述的新程序集。正式来说，这些被称为*互操作性程序集*（或简称为*互操作程序集*）。互操作程序集不包含任何实现代码，除了少量有助于将 COM 事件转换为 .NET Core 事件的代码。然而，这些互操作程序集很有用，因为它们使你的 .NET Core 代码库免受 COM 内部复杂底层细节的影响。

在你的 C# 代码中，你可以直接针对互操作程序集进行编程，它将 .NET Core 数据类型映射为 COM 类型，反之亦然。在幕后，数据通过运行时可调用包装器 (RCW) 在 .NET Core 和 COM 应用程序之间进行封送处理，RCW 基本上是一个动态生成的代理。这个 RCW 代理会将 .NET Core 数据类型封送并转换为 COM 类型，并将任何 COM 返回值映射为 .NET Core 等效类型。

### 主互操作程序集的作用

许多由 COM 库供应商创建的 COM 库（例如允许访问 Microsoft Office 产品对象模型的 Microsoft COM 库）会提供一个“官方”互操作程序集，称为*主互操作程序集*（`PIA`）。`PIA` 是经过优化的互操作程序集，它们会清理（并可能扩展）通常在使用 `添加引用` 对话框引用 COM 库时生成的代码。

在引用 `Microsoft Excel 16.0 对象库` 后，检查 `解决方案资源管理器` 中的项目。在 `依赖项` 节点下，你会看到一个名为 `Interop.Microsoft.Office.Interop.Excel` 的新节点（`COM`）。这就是生成的互操作文件。

### 嵌入互操作元数据

在 .NET 4.0 发布之前，当 C# 应用程序使用 COM 库（无论是否为 `PIA`）时，你需要确保客户端计算机上有一份互操作程序集的副本。这不仅增加了应用程序安装包的大小，而且安装脚本还必须检查 `PIA` 程序集是否确实存在，如果不存在，则需将一份副本安装到全局程序集缓存（`GAC`）中。

> **注意**
>
> 全局程序集缓存是 .NET 框架程序集的中央存储库。它在 .NET Core 中已不再使用。

然而，从 .NET 4.0 及更高版本开始，你现在可以将互操作数据直接嵌入到编译后的应用程序中。这样做之后，你就不再需要随 .NET Core 应用程序一起分发互操作程序集的副本，因为必要的互操作元数据已硬编码在你的程序中。对于 .NET Core，嵌入 `PIA` 是必需的。

要嵌入 `PIA`，可以通过 `解决方案资源管理器` 设置“嵌入互操作类型”属性，或者按如下方式更新项目文件中的属性：

```
00020813-0000-0000-c000-000000000046

tlbimp

false
true
true
```

C# 编译器将只包含你实际使用的互操作库部分。因此，如果真实的互操作库包含数百个 COM 对象的 .NET Core 描述，你只会引入你在 C# 代码中实际使用的子集的定义。除了减少需要分发给客户端的应用程序大小之外，你还获得了更简单的安装路径，因为你无需在目标计算机上安装任何缺失的 `PIA`。

### 常见的 COM 互操作痛点

许多 COM 库定义的方法带有可选参数，而 C# 直到 .NET 3.5 才支持这些参数。这要求你在每次出现可选参数时都指定值 `Type.Missing`。值得庆幸的是，从 .NET 3.5 及更高版本（包括 .NET Core）开始，如果你没有指定特定值，`Type.Missing` 值将在编译时自动插入。

与此相关的是，许多 COM 方法支持命名参数，正如你在第 4 章中回忆的那样，这允许你以任意顺序向成员传递值。鉴于 C# 也支持这一特性，因此可以轻松地“跳过”一组你不关心的可选参数，只设置你关心的少数几个参数。

另一个常见的 COM 互操作痛点与许多 COM 方法被设计为接受和返回一种特定数据类型有关，这种数据类型称为 `Variant`。与 C# 的 `dynamic` 关键字非常相似，`Variant` 数据类型可以动态地分配给任何类型的 COM 数据（字符串、接口引用、数值等）。在你拥有 `dynamic` 关键字之前，传递或接收 `Variant` 数据点需要一些额外的操作，通常是通过大量的强制转换操作。

当你将 `嵌入互操作类型` 属性设置为 `True` 时，所有 COM `Variant` 类型都会自动映射为动态数据。这不仅会减少在处理底层 COM `Variant` 数据类型时进行额外强制转换操作的需要，而且还会进一步隐藏一些 COM 复杂性，例如处理 COM 索引器。

使用 COM 互操作和 .NET Core 3.1 时的另一个痛点是缺乏构建和运行时支持。.NET Core 3.1 版本的 `MSBuild` 无法解析互操作库，因此使用 COM 互操作的 .NET Core 项目无法使用 .NET Core CLI 构建或运行。它们必须使用 Visual Studio 构建，并通过 Visual Studio 或使用 Visual Studio 构建的程序集来执行。

## 使用 C# 动态数据类型进行 COM 互操作

为了展示 C# 可选参数、命名参数和 `dynamic` 关键字如何协同工作以简化 COM 互操作，现在你将构建一个使用 Microsoft Office 对象模型的应用程序。添加一个名为 `Car.cs` 的新类，其中包含以下代码：

```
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

接下来，在 `Program.cs` 的 `Main()` 方法中创建一个 `Car` 记录列表，如下所示（确保添加 `System.Collections.Generic` 的 using 语句）：

```
List carsInStock = new List
{
new Car {Color="Green", Make="VW", PetName="Mary"},
new Car {Color="Red", Make="Saab", PetName="Mel"},
new Car {Color="Black", Make="Ford", PetName="Hank"},
new Car {Color="Yellow", Make="BMW", PetName="Davie"}
};
```

将以下命名空间别名添加到窗体的主代码文件中。在与 COM 库交互时，定义别名并非强制要求。但这样做可以为所有导入的 COM 对象提供一个便捷的限定符，如果某些 COM 对象的名称与你的 .NET 类型冲突，这会很有帮助。

```
// 为 Excel 对象模型创建别名。
using Excel = Microsoft.Office.Interop.Excel;
```

## C# 中的动态语言运行时（DLR）与 COM 互操作

由于你使用 `Visual Studio` 导入了 `COM` 库，`PIA` 已自动配置，以便将使用的元数据嵌入到 `.NET Core` 应用程序中。因此，所有 `COM` `Variant` 数据类型都实现为 `dynamic` 数据类型。此外，你还可以使用 `C#` 可选参数和命名参数。鉴于此，请考虑以下 `ExportToExcel()` 的实现：

```csharp
static void ExportToExcel(List carsInStock)
{
    // 加载 Excel，然后创建一个新的空工作簿。
    Excel.Application excelApp = new Excel.Application();
    excelApp.Workbooks.Add();
    // 此示例使用单个工作表。
    Excel._Worksheet workSheet = excelApp.ActiveSheet;
    // 在单元格中建立列标题。
    workSheet.Cells[1, "A"] = "Make";
    workSheet.Cells[1, "B"] = "Color";
    workSheet.Cells[1, "C"] = "Pet Name";
    // 现在，将 List 中的所有数据映射到电子表格的单元格中。
    int row = 1;
    foreach (Car c in carsInStock)
    {
        row++;
        workSheet.Cells[row, "A"] = c.Make;
        workSheet.Cells[row, "B"] = c.Color;
        workSheet.Cells[row, "C"] = c.PetName;
    }
    // 为表格数据提供美观的外观和感觉。
    workSheet.Range["A1"].AutoFormat(Excel.XlRangeAutoFormat.xlRangeAutoFormatClassic2);
    // 保存文件，退出 Excel，并向用户显示消息。
    workSheet.SaveAs($@"{Environment.CurrentDirectory}\Inventory.xlsx");
    excelApp.Quit();
    Console.WriteLine("Inventory.xslx 文件已保存到您的应用程序文件夹");
}
```

此方法首先将 `Excel` 加载到内存中；但是，你不会在计算机桌面上看到它可见。对于此应用程序，你只对使用内部 `Excel` 对象模型感兴趣。但是，如果你确实想要显示 `Excel` 的 UI，请使用以下附加代码行更新你的方法：

```csharp
static void ExportToExcel(List carsInStock)
{
    // 加载 Excel，然后创建一个新的空工作簿。
    Excel.Application excelApp = new Excel.Application();
    // 继续操作，使 Excel 在计算机上可见。
    excelApp.Visible = true;
    ...
}
```

创建空工作表后，你添加三个列，其名称与 `Car` 类的属性类似。然后，你用 `List<Car>` 的数据填充单元格，并将文件保存为（硬编码的）名称 `Inventory.xlsx`。

此时，如果你运行应用程序，添加一些新记录，并将数据导出到 `Excel`，你将能够打开 `Inventory.xlsx` 文件，该文件将保存到项目的 `\bin\Debug\netcoreapp3.1` 文件夹中。

虽然前面的代码中似乎没有使用任何动态数据，但要知道 `DLR` 提供了重要的帮助。如果没有 `DLR`，代码将不得不这样编写：

```csharp
static void ExportToExcelManual(List carsInStock)
{
    Excel.Application excelApp = new Excel.Application();
    // 必须标记缺失的参数！
    excelApp.Workbooks.Add(Type.Missing);
    // 必须将 Object 强制转换为 _Worksheet！
    Excel._Worksheet workSheet =
        (Excel._Worksheet)excelApp.ActiveSheet;
    // 必须将每个 Object 强制转换为 Range 对象，然后调用底层 Value2 属性！
    ((Excel.Range)excelApp.Cells[1, "A"]).Value2 = "Make";
    ((Excel.Range)excelApp.Cells[1, "B"]).Value2 = "Color";
    ((Excel.Range)excelApp.Cells[1, "C"]).Value2 = "Pet Name";
    int row = 1;
    foreach (Car c in carsInStock)
    {
        row++;
        // 必须将每个 Object 强制转换为 Range 并调用底层 Value2 属性！
        ((Excel.Range)workSheet.Cells[row, "A"]).Value2 = c.Make;
        ((Excel.Range)workSheet.Cells[row, "B"]).Value2 = c.Color;
        ((Excel.Range)workSheet.Cells[row, "C"]).Value2 = c.PetName;
    }
    // 必须调用 get_Range 方法，然后指定所有缺失的参数！
    excelApp.get_Range("A1", Type.Missing).AutoFormat(
        Excel.XlRangeAutoFormat.xlRangeAutoFormatClassic2,
        Type.Missing, Type.Missing, Type.Missing,
        Type.Missing, Type.Missing, Type.Missing);
    // 必须指定所有缺失的可选参数！
    workSheet.SaveAs(
        $@"{Environment.CurrentDirectory}\InventoryManual.xlsx",
        Type.Missing, Type.Missing, Type.Missing,
        Type.Missing, Type.Missing, Type.Missing,
        Type.Missing, Type.Missing, Type.Missing);
    excelApp.Quit();
    Console.WriteLine("InventoryManual.xslx 文件已保存到您的应用程序文件夹");
}
```

至此，我们对 `C#` `dynamic` 关键字和 `DLR` 的探讨就结束了。希望你能看到这些特性如何简化复杂的编程任务，并且（或许更重要的是）理解其中的权衡。当你选择使用动态数据时，确实会失去相当多的类型安全性，并且你的代码库更容易出现更多的运行时错误。

虽然关于 `DLR` 肯定还有更多内容要讲，但本章试图侧重于在日常编程中实用且有用的主题。如果你想了解动态语言运行时的更多高级特性，例如与脚本语言集成，请务必查阅 `.NET Core` SDK 文档（从查找主题“动态语言运行时概述”开始）。

## 总结

`dynamic` 关键字允许你定义其真实身份直到运行时才确定的数据。当由动态语言运行时处理时，自动创建的“表达式树”将被传递给正确的动态语言绑定器，在那里有效负载将被解包并发送到正确的对象成员。

使用动态数据和 `DLR`，许多复杂的 `C#` 编程任务可以大大简化，尤其是将 `COM` 库集成到 `.NET Core` 应用程序中的操作。正如你在本章中所见，这为 `COM` 互操作提供了进一步的简化（这与动态数据无关），例如将 `COM` 互操作数据嵌入到应用程序中、可选参数和命名参数。

虽然这些特性肯定可以简化你的代码，但始终要记住，动态数据会使你的 `C#` 代码类型安全性大大降低，并且更容易出现运行时错误。请务必权衡在 `C#` 项目中使用动态数据的利弊，并进行相应的测试！