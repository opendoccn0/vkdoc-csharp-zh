# 13. 泛型

泛型是高级编程中不可或缺的一部分。它们是 C# 最酷的特性之一。让我们看看微软是如何描述它们的（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics`](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)）：

> *泛型类和泛型方法兼具可重用性、类型安全性和效率，这是非泛型类和非泛型方法无法做到的。泛型最常用于集合以及对其操作的方法。`System.Collections.Generic` 命名空间包含多个基于泛型的集合类。不推荐使用非泛型集合（例如 `ArrayList`），保留它们仅出于兼容性目的。*

这就是为什么你会发现很少有实际应用不在其核心使用泛型的原因之一。本章重点介绍泛型，涵盖以下主题：

*   泛型背后的动机

*   泛型程序的基础知识

*   泛型接口的使用

*   泛型约束的使用

*   使用泛型实现协变和逆变

*   自引用泛型类型

*   泛型方法的重载和重写实验

*   在泛型上下文中分析静态数据

现在让我们回顾并测试你对这些主题的理解。

## 理论概念

本节包含关于 C# 中泛型的理论问题和答案。

### 动机与用途

**13.T1 泛型程序背后的关键动机是什么？**

**答案：**

当你在应用程序中使用泛型类型时，你无需为其实例承诺特定的类型。例如，当你实例化一个泛型类时，你的对象一次可以处理 `int` 类型，另一次可以处理不同的类型，例如 `double` 类型、`string` 类型、`object` 类型等等。简而言之，这种编程方式允许你创建类型安全的类，而无需承诺任何特定类型。

当然，这并不是一个新概念，也不仅限于 C#。你也可以在其他语言中看到类似的编程方式；例如，在 Java 或 C++（使用模板）中也能看到。核心而言，在 C# 中使用泛型应用程序有以下一些优点：

*   你的程序将具有可重用性。

*   你可以在程序中确保更好的类型安全性。

*   你的程序可以避免因不当强制转换而可能出现的典型运行时错误。

*   你的程序性能更好，因为你可以避免值类型的装箱操作。

关于程序集的讨论超出了本书的范围。但在上下文中，记住另一点会很有帮助。微软（参见 [`https://docs.microsoft.com/en-us/dotnet/standard/generics/`](https://docs.microsoft.com/en-us/dotnet/standard/generics/)）指出：

> *泛型简化了动态生成的代码。当将泛型与动态生成的代码一起使用时，你无需生成类型。这增加了你可以使用轻量级动态方法而不是生成整个程序集的场景数量。*

**13.T2 我知道继承也促进了可重用性。那么为什么我还要使用泛型呢？**

**答案：**

继承和泛型以不同的方式工作。使用继承，你从基类型继承，并且经常使用强制转换和装箱。泛型在这方面得分很高：它们提供了更好的类型安全性，并减少了强制转换和装箱。你也知道，在泛型的情况下，你提供了一个包含占位符类型的模板，这样你就不必为其实例承诺特定的类型。

**13.T3 你提到“你的程序可以避免因不当强制转换而可能出现的典型运行时错误。”能解释一下吗？**

**答案：**

在 13.P2 中，你将看到以下代码，它会引发编译时错误：

```
List myList = new();
myList.Add(10);
myList.Add(20);
myList.Add("InvalidElement");
Console.WriteLine(" The list elements are:");
foreach (int myInt in myList)
{
Console.WriteLine((int)myInt);
}
```

但是，如果你使用此程序的非泛型版本并编写如下代码：

```
using System.Collections;
ArrayList myList2 = new();
myList2.Add(10);
myList2.Add(20);
// 没有编译时错误
myList2.Add("InvalidElement");
foreach (int myInt in myList2)
{
// 对于最后一个不是 int 的元素，将遇到运行时异常
Console.WriteLine((int)myInt);
}
```

那么就不会有编译时错误。然而，这个错误很严重，因为现在你将面临一个运行时错误，提示如下：

```
System.InvalidCastException: 'Unable to cast object of type 'System.String' to type 'System.Int32'.'
```

你也明白，尽早捕获错误是一种良好的实践。因此，编译时错误总是优于运行时错误。

### 泛型方法

**13.T4 以下是一段程序片段。`SomeMethod` 是泛型方法吗？**

```
class A
{
    T SomeMethod(T arg)
    {
        // 一些代码
    }
}
```

**答案：**

是的。

**13.T5 以下是一段程序片段。`SomeMethod` 是泛型方法吗？**

```
class Generic
{
    T SomeMethod(T arg)
    {
        // 一些代码
    }
}
```

**答案：**

根据微软的描述，这个问题的答案是否定的。为什么？请参考微软的文档（`https://docs.microsoft.com/en-us/dotnet/standard/generics/`）：

> *泛型方法可以出现在泛型或非泛型类型上。需要注意的是，一个方法并不仅仅因为它属于泛型类型，甚至因为它具有类型为封闭类型泛型参数的形式参数，就成为泛型方法。只有当方法拥有自己的类型参数列表时，它才是泛型方法。*

**13.T5 以下是一些示例代码：**

```
interface ISample
{
    // 一些代码
}
class Implementor1 : ISample
{
    // 其余代码
}
class Implementor2 : ISample
{
    // 一些代码
}
```

**这段代码能编译吗？**

**答案：**

是的。需要记住的关键点是，实现类必须提供接口所需的参数。例如，在这种情况下，实现类必须包含接口中存在的参数。

### 限制

**13.T6 你能列举一些泛型中的限制吗？**

**答案：**

以下是一些重要的限制：

*   在 13.T7（和 13.P22）中，你将了解到静态数据对于每个封闭类型是唯一的，但*不*同于不同的构造类型。

*   你不能将 `DllImport` 特性应用于泛型方法。此特性通常与 `extern` 修饰符一起使用，用于告知该方法是在 C# 代码外部定义的。这里你只需提及方法名，因为实际代码位于其他位置。此外，这些方法是 `static` 的。因此，以下代码片段：

```
using System.Runtime.InteropServices;
class GenericClassDemo2
{
    [DllImport("Somefile.dll")] // 错误 CS7046
    private static extern void SomeMethod();
}
```

将引发编译时错误，提示如下：

*   *不能将指针类型用作类型参数*。因此，以下代码片段中的最后一行：

    ```
    class Sample
    {
        static unsafe void ShowMe()
        {
            int a = 10; // 正确
            int* p; // 正确
            p = &a; // 正确
            T* _flag; // 错误
        }
    }
    ```

```
错误 CS7042   不能将 DllImport 特性应用于泛型方法或包含在泛型类型中的方法。
```

将引发编译时错误，提示如下：

*   当你应用泛型约束时，必须遵循某些规则。你将在“编程技能”部分看到其中一些规则。例如，在 13.P10 中，你将看到为了消除编译时错误 CS0401，需要将 `new()` 约束放在约束列表的末尾。

```
CS0208   无法获取托管类型（'T'）的地址、获取其大小或声明指向它的指针。
```

### 附加问题

**13.T7 在泛型编程的上下文中，静态数据是如何工作的？**

**答案：**

静态数据对于每个封闭类型是唯一的。因此，你可以看到泛型类型之间不共享相同的 `static` 成员。你可以参考此上下文中的程序 13.P22。

**13.T8 有没有其他方法可以在封闭类型之间共享数据？**

**答案：**

一种可能的解决方案是创建一个非泛型基类来保存静态字段（不带类型参数）。然后创建一个可以继承自它的泛型类型。

## 13.T9 你能举出内置泛型类的例子吗？

**答案：**

在我的程序中，我经常使用 `List` 和 `Dictionary` 类，而不是 `ArrayList` 和 `Hashtable` 类。你可能知道 `List` 和 `Dictionary` 是泛型类，而另外两个是非泛型类。

你将在 13.P2 中看到 `List<int>` 的使用。那么，让我展示一下 `Dictionary` 的使用。考虑以下代码：

```csharp
Dictionary employees = new();
employees.Add(1, "Sam");
employees.Add(2, "Bob");
employees.Add(3, "Kate");
Console.WriteLine("字典元素为：");
foreach( KeyValuePair element in employees)
{
    Console.WriteLine($"ID: {element.Key} 姓名: {element.Value}");
}
```

一旦你编译并运行此程序，你将看到以下输出：

```
字典元素为：
ID: 1 姓名: Sam
ID: 2 姓名: Bob
ID: 3 姓名: Kate
```

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 基本概念

**13.P1 你能编译以下代码吗？**

```csharp
Price intOb = new();
Console.WriteLine($"int 版本显示 {intOb.Display(123)}");
Price stringOb = new();
Console.WriteLine($"string 版本显示 {stringOb.Display("hello")}");
Price doubleOb = new();
Console.WriteLine($"double 版本显示 {doubleOb.Display(456.78)}");
class Price
{
    public T Display(T value) => value;
}
```

**答案：**

是的，这段代码可以成功编译和运行。你将得到以下输出：

```
int 版本显示 123
string 版本显示 hello
double 版本显示 456.78
```

**解释：**

你已经看到了在程序中使用泛型的一个简单示例。

**13.P2 你能编译以下代码吗？**

```csharp
List myList = new();
myList.Add(10);
myList.Add(20);
myList.Add("InvalidElement");
Console.WriteLine("列表元素为：");
foreach (int myInt in myList)
{
    Console.WriteLine((int)myInt);
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS1503   参数 1：无法从 'string' 转换为 'int'
```

**附加说明：**

这就是泛型的力量。你可以在早期（编译时）捕获错误。

### 查找默认值

**13.P3 预测以下代码段的输出：**

```csharp
Sample.PrintDefault();
Sample.PrintDefault();
Sample.PrintDefault();
Sample.PrintDefault();
Sample.PrintDefault();
Sample.PrintDefault();
Sample.PrintDefault();
Sample.PrintDefault();
Sample.PrintDefault>();
Sample.PrintDefault>();
class Sample
{
internal static void PrintDefault()
{
T? defaultValue = default;
string? printMe = (defaultValue == null) ? "null" :
defaultValue.ToString();
Console.WriteLine($"The default value of {typeof(T)}
is {printMe}.");
}
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
The default value of System.Int32 is 0.
The default value of System.Nullable`1[System.Int32] is null.
The default value of System.SByte is 0.
The default value of System.Double is 0.
The default value of System.Boolean is False.
The default value of System.String is null.
The default value of System.Object is null.
The default value of System.Numerics.Complex is (0, 0).
The default value of System.Collections.Generic.List`1[System.Int32] is null.
The default value of System.Collections.Generic.List`1[System.String] is null.
```

**解释：**

在入门课程中，你可能已经见过在 `switch` 语句中使用 `default` 关键字，其中 `default` 用于指代默认情况。但在泛型编程中，它有一个特殊的含义。在这里，你可以使用 `default` 来用默认值初始化泛型类型。在此上下文中，请注意以下几点：

-   引用类型的默认值是 `null`。

-   值类型（结构体和 bool 类型除外）的默认值是 `0`。

-   对于 bool 类型，默认值是 `false`。

-   对于结构体（一种值类型）类型，其默认值是一个该结构体的对象，其中所有字段都设置为其默认值。（换句话说，结构体的默认值是通过将所有值类型字段设置为其默认值，并将所有引用类型字段设置为 `null` 而产生的值。）

**附加说明：**

从 C# 7.1 开始，你可以使用 `default` 字面量。它可以产生与 `default(T)` 相同的值。在此示例中，你已经看到了默认表达式的简化版本。因此，不必编写以下代码：

```csharp
T? defaultValue = default(T);
```

我使用了以下代码：

```csharp
T? defaultValue = default;
```

**13.P4 你能预测以下代码段的输出吗？**

```csharp
Sample.PrintDefault();
Sample.PrintDefault  ();
class MyClass
{
int _flag;
string _name;
public override string ToString()
{
string temp = $"_flag: {_flag} and _name: {_name}";
if (_name != null)
return temp;
else
return $"_flag: {_flag} and _name: null";
}
}
struct MyStruct
{
int _flag;
string _name;
public override string ToString()
{
string temp= $"_flag: {_flag} and _name: {_name}";
if (_name != null)
return temp;
else
return $"_flag: {_flag} and _name: null";
}
}
class Sample
{
internal static void PrintDefault()
{
T? defaultValue = default;
string? printMe = (defaultValue == null) ? "null" :
defaultValue.ToString();
Console.WriteLine($"The default value of {typeof(T)}
is {printMe}.");
}
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
The default value of MyClass is null.
The default value of MyStruct is _flag: 0 and _name: null.
```

**解释：**

你可能注意到 `Console.WriteLine` 只是调用了 `ToString()` 方法。这就是为什么为了向你展示类和结构体内部的默认值，我重写了 `ToString()` 方法。

## 实现泛型接口

**13.P5 你能编译以下代码吗？**

```
IVehicle vehicle = new Car();
string color = vehicle.GetColor("green");
vehicle.Describe();
Console.WriteLine($"Its color is {color}.");
interface IVehicle
{
T GetColor(T color);
public void Describe();
}
class Car : IVehicle
{
public T GetColor(T color) => color;
public void Describe() => Console.WriteLine("This is a car.");
}
```

**答案：**

是的，此代码可以成功编译并运行。你将得到以下输出：

```
This is a car.
Its color is green.
```

**解释：**

你可以看到，与泛型类类似，你也可以拥有泛型接口。在这个程序中，有两个方法，分别叫做 `GetColor(..)` 和 `Describe()`。它说明了泛型接口也可以包含非泛型方法。

当你实现一个泛型接口方法时，可以应用与实现非泛型接口方法相同的方法。这个程序演示了这一事实。微软文档（`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/generic-interfaces`）也指出，适用于类的继承规则同样适用于接口。

**13.P6 假设你有以下两个接口：**

```
interface IColor { }
interface IBrand { }
```

**你能预测以下代码段是否能编译吗？**

```
// 代码段 1:
class Car1 : IColor { }
// 代码段 2:
class Car2 : IBrand { }
// 代码段 3:
class Car3 : IBrand { }
// 代码段 4:
class Car4 : IBrand { }
// 代码段 5:
class Car5 : IBrand { }
// 代码段 6:
class Car6 : IColor { }
// 代码段 7:
class Car7 : IBrand { }
```

**答案：**

只有代码段 2 和代码段 4 无法编译。

对于代码段 2，你将看到以下错误：

```
CS0246   找不到类型或命名空间名称“U”(是否缺少 using 指令或程序集引用?)
```

对于代码段 4，你将看到以下错误：

```
CS0246   找不到类型或命名空间名称“T”(是否缺少 using 指令或程序集引用?)
```

**解释：**

错误信息不言自明：对于代码段 2，`Car2` 不包含参数 `U`；对于代码段 4，`Car4` 不包含参数 `T`。

对于代码段 1 和代码段 3，`Car1` 和 `Car3` 分别具有所需的参数。

对于代码段 5、6 和 7，完全没有问题，因为在这些情况下，各自的类处理的是其构造已关闭的接口。如果你有任何困惑，请再次回顾以下术语：`Sample<T>` 是一个开放构造类型，但当你编写类似 `Sample<int>` 或 `Sample<string>` 的内容时，它是一个封闭构造类型。泛型类可以从具体、封闭构造或开放构造的基类继承。

## 理解泛型约束

**13.P7** 预测以下代码段的输出：

```
// 员工
Employee e1 = new("Suresh", 1.5);
Employee e2 = new("Kate", 5.2);
Employee e3 = new("John", 7);
// 员工仓库
EmployeeStoreHouse empStore = new ();
empStore.AddToStore(e1);
empStore.AddToStore(e2);
empStore.AddToStore(e3);
// 显示仓库中的员工职位
empStore.DisplayStore();
interface IEmployee
{
}
class Employee : IEmployee
{
string _name;
double _yearOfExp;
public Employee(string name, double exp)
{
_name = name;
_yearOfExp = exp;
}
public override string ToString()
{
return $"Name: {_name} Exp:{_yearOfExp}";
}
}
class EmployeeStoreHouse where T : IEmployee
{
readonly List database = new();
public void AddToStore(Employee element)
{
database.Add(element);
}
public void DisplayStore()
{
Console.WriteLine("当前数据库：");
foreach (Employee emp in database)
{
Console.WriteLine(emp.ToString());
}
}
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
当前数据库：
Name: Suresh Exp:1.5
Name: Kate Exp:5.2
Name: John Exp:7
```

**13.P8** 让我们修改之前的程序 **(13.P7)**。这次移除接口声明，如下所示：

```
//interface IEmployee
//{
//
//}
```

程序的其他部分保持不变。现在你能编译这段代码吗？

**答案：**

不能。你将收到以下编译时错误：

```
CS0246   找不到类型或命名空间名称“IEmployee”（是否缺少 using 指令或程序集引用？）
CS0311   类型“Employee”不能用作泛型类型或方法“EmployeeStoreHouse”中的类型参数“T”。没有从“Employee”到“IEmployee”的隐式引用转换。
```

**解释：**

你可以看到这些问题是由于泛型约束引起的，该约束描述如下：

```
class EmployeeStoreHouse where T : IEmployee
```

这意味着 `T` 必须实现 `IEmployee` 接口。

### 要点记忆

通常，你会经常注意到以下约束的使用：

- `where T : struct` 表示类型 `T` 必须是值类型。（请记住，struct 是值类型。）

- `where T : class` 表示类型 `T` 必须是引用类型。（请记住，class 是引用类型。）在 C# 8.0 或更高版本的可空上下文中，`T` 必须是非可空引用类型。

- `where T : class?` 表示类型 `T` 必须是引用类型（可空或非可空）。（请记住，class 是引用类型。）

- `where T : ISample` 表示类型 `T` 必须实现 `ISample` 接口。

- `where T : new()` 表示类型 `T` 必须有一个默认（无参数）构造函数。（如果与其他约束一起使用，请将其放在最后位置。）

- `where T : S` 表示类型 `T` 必须派生自另一个泛型类型 `S`。它有时被称为*裸类型约束*。

还有其他约束，例如 `where T : default`、`where T : unmanaged`、`where T : <interface_name>?` 等。如果有兴趣，你可以从 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters) 了解它们。

从 C# 7.3 开始，你还可以使用 `enum` 约束。因此，你可以在适用的情况下使用 `where T : System.Enum`。

**13.P9** 你能编译以下代码吗？

```
// 员工
Employee e1 = new("Suresh", 1.5);
Employee e2 = new("Kate", 5.2);
Employee e3 = new("John", 7);
// 员工仓库
EmployeeStoreHouse empStore = new
EmployeeStoreHouse();
empStore.AddToStore(e1);
empStore.AddToStore(e2);
empStore.AddToStore(e3);
// 其他代码
interface IEmployee
{
}
class Employee
{
string _name;
double _yearOfExp;
//public Employee() { }
public Employee(string name, double exp)
{
_name = name;
_yearOfExp = exp;
}
public override string ToString()
{
return $"Name:{_name} Exp:{_yearOfExp}";
}
}
class EmployeeStoreHouse where T : new()
{
readonly List database = new();
public void AddToStore(Employee element)
{
database.Add(element);
}
// 其他代码
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0310   “Employee”必须是一个非抽象类型，并且包含一个公共的无参数构造函数，才能用作泛型类型或方法“EmployeeStoreHouse”中的参数“T”
```

**解释：**

注意公共构造函数被注释掉了。要消除此错误，你必须取消注释它，因为你已将泛型约束声明如下：

```
class EmployeeStoreHouse where T : new()
```

**13.P10** 你能编译以下代码吗？

```
// 员工
Employee e1 = new();
Employee e2 = new();
// 员工仓库
EmployeeStoreHouse empStore = new();
empStore.AddToStore(e1);
empStore.AddToStore(e2);
class Employee
{
public Employee() { }
// 其他代码（如果有）
}
class EmployeeStoreHouse where T : new(),Employee
{
readonly List database = new();
public void AddToStore(Employee element)
{
database.Add(element);
}
// 其他代码（如果有）
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0401   new() 约束必须是指定的最后一个约束
```

**附加说明：**

错误信息不言自明。要消除此错误，你需要将 `new()` 约束放在如下位置：

```
class EmployeeStoreHouse where T : Employee,new() // 正确
```

同样重要的是要注意，在这个程序中，你也可以编写以下约束：

```
class EmployeeStoreHouse where T : class, new() // 也正确
```

但是如果你将 `class` 和 `new()` 的顺序更改如下：

```
class EmployeeStoreHouse where T : new(),class // 错误
```

你将看到多个编译时错误，如下所示：

```
CS0401   new() 约束必须是指定的最后一个约束
CS0449   “class”、“struct”、“unmanaged”、“notnull”和“default”约束不能组合或重复，并且必须在约束列表中首先指定。
```

**13.P11** 你能编译以下代码吗？

```
// 一些代码
class Employee
{
readonly int _id;
public Employee(int id)
{
_id = id;
}
// 其他代码（如果有）
}
class EmployeeStoreHouse where T : class, new(int)
{
readonly List database = new();
public void AddToStore(Employee element)
{
database.Add(element);
}
// 其他代码（如果有）
}
```

**答案：**

不能。你将看到多个编译时错误；其中之一如下：

```
CS0701   “int”不是有效的约束。用作约束的类型必须是接口、非密封类或类型参数。
```

因此，重要的是要注意，在这种情况下你不能使用带参数的构造函数约束。以下代码会引发这些错误：

```
class EmployeeStoreHouse where T : class, new(int) // 错误
```

**附加说明：**

在 `T : class` 约束的上下文中，你应该在适用时记住 Microsoft 的指南。该指南（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)）指定了以下内容：

> *在应用 `where T : class` 约束时，避免对类型参数使用 `==` 和 `!=` 运算符，因为这些运算符仅测试引用标识，而不测试值相等性。*

它还进一步说明：

> *如果必须测试值相等性，推荐的做法是同时应用 `where T : IEquatable<T>` 或 `where T : IComparable<T>` 约束，并在任何用于构造泛型类的类中实现该接口。*

**13.P12 以下代码能否编译？**

```
// 其他代码（如有）
// 员工仓库
EmployeeStoreHouse empStore = new();
interface IEmployee
{
// 代码
}
class Employee: IEmployee
{
// 其他代码（如有）
}
class Person
{
public Person()
{
// 代码
}
// 其他代码（如有）
}
class EmployeeStoreHouse where T : Employee?, IEmployee?
where U: new()
{
// 其他代码（如有）
}
```

**答案：**

可以，这段代码将成功编译。

**补充说明：**

该程序片段展示了如何对多个参数应用约束，同时也说明了如何对单个参数应用多个约束。

### 协变

**13.P13 以下代码能否编译？**

```
Console.WriteLine("正常用法：");
Func vehicle = Vehicle.GetOneVehicle;
vehicle();
Func bus=Bus.GetOneBus;
bus();
Console.WriteLine("测试协变：");
vehicle = bus;
vehicle();
class Vehicle
{
public static Vehicle GetOneVehicle()
{
Console.WriteLine("制造一辆车。");
return new Vehicle();
}
}
class Bus : Vehicle
{
public static Bus GetOneBus()
{
Console.WriteLine("制造一辆公交车。");
return new Bus();
}
}
```

**答案：**

可以，这段代码能够成功编译并运行。你将得到以下输出：

```
正常用法：
制造一辆车。
制造一辆公交车。
测试协变：
制造一辆公交车。
```

**解释：**

由于协变支持，以下代码行没有引发任何编译时错误：

```
vehicle = bus;
```

**13.P14 以下代码能否编译？**

```
Bus bus1 = new Bus();
Bus bus2 = new Bus();
// 创建公交车列表
// 记住 List 实现了 IEnumerable
List busList = new();
busList.Add(bus1);
busList.Add(bus2);
IEnumerable vehicleList = busList;
foreach (Vehicle vehicle in vehicleList)
{
    vehicle.Describe();
}
class Vehicle
{
    public virtual void Describe()
    {
        Console.WriteLine($"一辆车已就绪，哈希码为 {GetHashCode()}");
    }
}
class Bus : Vehicle
{
    public override void Describe()
    {
        Console.WriteLine($"一辆公交车已就绪，哈希码为 {GetHashCode()}");
    }
}
```

**答案：**

可以，这段代码能够成功编译并运行。以下是可能的输出：

```
一辆公交车已就绪，哈希码为 18643596
一辆公交车已就绪，哈希码为 33574638
```

**解释：**

在这个示例中，你看到了内置构造 `IEnumerable<T>`。这是 C# 编程中广泛使用的接口。现在你可以使用 `foreach` 循环对集合中的每个项目执行有意义的操作，并逐一处理它们。.NET Framework 中几乎所有包含多个元素的类都实现了此接口。例如，常用的 `List` 类也实现了此接口。

同样，在这个程序中，我使用了 `Vehicle` 作为父类，`Bus` 作为派生类。让我从 Visual Studio 中检索泛型接口 `IEnumerable` 的定义，如下所示：

```
public interface IEnumerable : IEnumerable
{
    //
    // 摘要：
    //     返回一个可遍历集合的枚举器。
    //
    // 返回结果：
    //     可用于遍历集合的枚举器。
    new IEnumerator GetEnumerator();
}
```

你注意到 `out` 参数了吗？这意味着 `T` 是协变的。为什么？请参阅官方文档（[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out-generic-modifier`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out-generic-modifier)），其中说明如下：

> *对于泛型类型参数，`out` 关键字指定该类型参数是协变的。你可以在泛型接口和委托中使用 `out` 关键字。*

这就是以下代码行正常运行的原因：

```
IEnumerable vehicleList = busList;
```

其中 `busList` 是一个公交车列表，定义如下：

```
List busList = new();
busList.Add(bus1);
busList.Add(bus2);
```

编译器允许你将公交车转换为车辆，因为类型参数是协变的。让我们思考一下这个转换。`T` 上的 `out` 关键字确保 `T` 仅用于输出位置，这意味着你希望将其用于方法的返回类型。这种转换也是类型安全的，因为除了 `Bus` 之外，你不能使用其他类型（例如 `Train`）。为什么？请注意，在 `T` 只能出现在输出位置的接口中，无法传入 `Train`。

注意

在许多实际应用中，使用返回 `IEnumerable<T>` 的方法是一种常见做法。当你不想向他人透露具体的具体类型，并且希望能够遍历项目（但并非修改集合，例如，`添加`或`删除`项目）时，这非常有用。

### 逆变

**13.P15 以下代码能否编译？**

```
Vehicle vehicle = new();
Bus bus = new();
Console.WriteLine("Normal usage:");
ContraDelegate<Vehicle> vehicleDel = Sample.ShowVehicle;
vehicleDel(vehicle);
ContraDelegate<Bus> busDel = Sample.ShowBus;
busDel(bus);
Console.WriteLine("Testing contravariance now.");
busDel = vehicleDel;
busDel(bus);

// 一个泛型逆变委托
delegate void ContraDelegate<in T>(T t);

class Vehicle
{
    public virtual void ShowMe()
    {
        Console.WriteLine(" The ShowMe() of the Vehicle is called.");
    }
}

class Bus : Vehicle
{
    public override void ShowMe()
    {
        Console.WriteLine(" The ShowMe() of the Bus is called.");
    }
}

class Sample
{
    internal static void ShowVehicle(Vehicle vehicle)
    {
        vehicle.ShowMe();
    }
    internal static void ShowBus(Bus bus)
    {
        bus.ShowMe();
    }
}
```

**答案：**

可以，这段代码能够成功编译并运行。你将得到以下输出：

```
Normal usage:
The ShowMe() of the Vehicle is called.
The ShowMe() of the Bus is called.
Testing contravariance now.
The ShowMe() of the Bus is called.
```

**解释：**

以下代码段很容易理解，因为它与委托签名匹配。（如有需要，可参考前面程序的输出。）

```
ContraDelegate<Vehicle> vehicleDel = Sample.ShowVehicle;
vehicleDel(vehicle);
ContraDelegate<Bus> busDel = Sample.ShowBus;
busDel(bus);
```

现在到了有趣的部分，它与协变正好相反。请注意以下赋值语句：

```
busDel = vehicleDel; // 现在可以了
```

这个赋值不会引发任何编译错误，因为这次我使用的是逆变委托。

```
// 一个泛型逆变委托
delegate void ContraDelegate<in T>(T t);
```

为什么我说这是一个逆变委托？微软（[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/in-generic-modifier`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/in-generic-modifier)）指出：

> *对于泛型类型参数，`in` 关键字指定该类型参数是逆变的。你可以在泛型接口和委托中使用 `in` 关键字。*

但需要注意的是，如果你没有使用 `in` 参数使委托成为逆变委托，这个赋值将导致编译时错误，提示如下：

```
CS0029   无法将类型 'ContraDelegate<Vehicle>' 隐式转换为 'ContraDelegate<Bus>'
```

**13.P16 以下代码能否编译？**

```
Vehicle vehicle = new();
Bus bus = new();
Console.WriteLine("Normal usage:");
Action<Vehicle> vehicleDel = Sample.ShowVehicle;
vehicleDel(vehicle);
Action<Bus> busDel = Sample.ShowBus;
busDel(bus);
Console.WriteLine("Using contravariance now.");
busDel = vehicleDel;
busDel(bus);

class Vehicle
{
    public virtual void ShowMe()
    {
        Console.WriteLine(" The ShowMe() of the Vehicle is called.");
    }
}

class Bus : Vehicle
{
    public override void ShowMe()
    {
        Console.WriteLine(" The ShowMe() of the Bus is called.");
    }
}

class Sample
{
    internal static void ShowVehicle(Vehicle vehicle)
    {
        vehicle.ShowMe();
    }
    internal static void ShowBus(Bus bus)
    {
        bus.ShowMe();
    }
}
```

**答案：**

这段代码能够成功编译并运行。你将得到以下输出：

```
Normal usage:
The ShowMe() of the Vehicle is called.
The ShowMe() of the Bus is called.
Using contravariance now.
The ShowMe() of the Bus is called.
```

**解释：**

13.P15 和 13.P16 是等价的程序。唯一的区别是，这次你看到我使用了内置的 `Action<T>` 委托，它是逆变的。供你参考，让我展示一下它的定义：

```
public delegate void Action<in T>(T obj);
```

注意这个委托声明中 `in` 关键字的存在。

### 13.P17 以下代码能否编译？

```
Bus aBus = new Bus();
Vehicle aVehicle = new Vehicle();
IContraInterface<Vehicle> vehicle = new Implementor<Vehicle>();
Console.WriteLine(vehicle);
vehicle.Display(aVehicle);
IContraInterface<Bus> bus = new Implementor<Bus>();
Console.WriteLine(bus);
bus.Display(aBus);
bus = vehicle;
Console.WriteLine(bus);
bus.Display(aBus);

interface IContraInterface<in A>
{
    void Display(A obj);
}

class Implementor<A> : IContraInterface<A>
{
    public void Display(A obj)
    {
        Console.WriteLine(obj);
    }
    public override string ToString()
    {
        Type listType = typeof(A);
        return "Implementor[" + listType + "]";
    }
}

class Vehicle
{
    public override string ToString()
    {
        return "One vehicle";
    }
}

class Bus : Vehicle
{
    public override string ToString()
    {
        return "One bus";
    }
}
```

**答案：**

可以，这段代码能够成功编译并运行。你将得到以下输出：

```
Implementor[Vehicle]
One vehicle
Implementor[Bus]
One bus
Implementor[Vehicle]
One bus
```

**解释：**

`bus = vehicle;` 这行代码之所以能工作，是因为逆变。如果你没有使这个接口成为逆变接口，而是使用类似 `interface IContraInterface<A>` 这样的定义，那么对于这个赋值，你将收到以下编译时错误：

```
CS0266   无法将类型 'IContraInterface<Vehicle>' 隐式转换为 'IContraInterface<Bus>'。存在显式转换（是否缺少强制转换？）
```

让我们再思考一下这个转换。请仔细注意这个程序中的接口定义：

```
interface IContraInterface<in A>
```

`A` 上的 `in` 关键字确保 `A` 仅用于输入位置，这意味着你希望将其用于方法参数，而不是返回类型。由于 `IContraInterface<A>` 中没有成员输出 `A`，因此将 `vehicle` 转换为 `bus` 时没有遇到任何问题，这就是 C# 编译器允许此转换的原因。

**要点注意**

泛型类型参数中的协变和逆变适用于引用类型，但不适用于值类型。此外，你可能会有疑问：“当我看到类似 `Func<in T, out TResult>` 或 `Func<in T1, in T2, out TResult>` 这样的定义时，应该如何解释？”答案是，这些定义表明 `Func` 委托具有协变的返回类型，但参数类型是逆变的。

### 自引用泛型类型

#### 13.P18 以下代码能编译吗？

```
Console.WriteLine("Self-referencing generic type demo.");
Employee emp1 = new Employee("Physics", 1);
Employee emp2 = new Employee("Mathematics", 2);
Employee emp3 = new Employee("Computer Science", 1);
Employee emp4 = new Employee("Mathematics", 2);
Employee emp5=null;
Console.WriteLine($"Comparing emp1 and emp3:
{emp1.CompareWith(emp3)}");
Console.WriteLine($"Comparing emp2 and emp4:
{emp2.CompareWith(emp4)}");
Console.WriteLine($"Comparing emp2 and emp5:
{emp2.CompareWith(emp5)}");
interface IIdenticalEmployee
{
string CompareWith(T obj);
}
class Employee : IIdenticalEmployee
{
string _name;
int _id;
public Employee(string name, int id)
{
_name = name;
_id = id;
}
public string CompareWith(Employee obj)
{
if (obj == null)
{
return "Cannot compare with a null object.";
}
else
{
if (_name == obj._name && _id == obj._id)
{
return "Identical Employees.";
}
else
{
return "Different Employees.";
}
}
}
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
Self-referencing generic type demo.
Comparing emp1 and emp3: Different Employees.
Comparing emp2 and emp4: Identical Employees.
Comparing emp2 and emp5: Cannot compare with a null object.
```

**解释：**

当你比较一个类的两个实例时，要么使用内置结构，要么编写自定义比较方法。如果你希望使用内置结构，有多种选择。例如，你可以使用`IComparable<T>`的`CompareTo`方法，或者`IEquitable<T>`的`Equals`方法。但在许多情况下，你可能希望编写自定义比较方法。本程序正是这样做的。

该程序仅检查两个员工的`_name`和`_id`是否相同。如果两者都匹配，则判定员工相同。（使用*相同*一词，仅指这些对象的内容相同，而非堆中的引用。）

该程序还展示了一个类型在关闭类型参数时，可以将自身命名为具体类型。因此，你可以在本程序中看到自引用泛型声明。

### 测试重载与重写

**13.P19 以下代码能编译吗？**

```
Console.WriteLine("---13.P19---");
Sample sample1 = new();
sample1.Display(5, 10.5);
Sample sample2 = new();
sample2.Display(5, 15);
class Sample
{
    public void Display(T p1, U p2)
    {
        Console.WriteLine("Inside Display(T p1, U p2)");
    }
    public void Display(U p1, T p2)
    {
        Console.WriteLine("Inside Display(U p1, T p2)");
    }
}
```

**答案：**

不能。以下代码行：

```
sample2.Display(5, 15);// Error: Ambiguous call
```

将引发编译时错误：

```
CS0121   The call is ambiguous between the following methods or properties: 'Sample.Display(T, U)' and 'Sample.Display(U, T)'
```

**解释：**

你可能认为`Display`方法有两个重载版本，因为泛型类型参数的顺序不同。但存在潜在的歧义，当你执行以下代码段时就能看到：

```
Sample sample2 = new();
sample2.Display(5, 15);// Error: Ambiguous call
```

**13.P20 以下代码能编译吗？**

```
Sample sample = new();
sample.Display(5);
sample.Display(5);
sample.Display(5, 10.7);
sample.Display(5, 10.7);
class Sample
{
    public void Display(T p1)
    {
        Console.WriteLine("Inside Display(T t1)");
    }
    public void Display(T t1, U u2)
    {
        Console.WriteLine("Inside Display(T t1, U u2)");
    }
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
Inside Display(T t1)
Inside Display(T t1)
Inside Display(T t1, U u2)
Inside Display(T t1, U u2)
```

**解释：**

本程序向你展示了泛型的两个重要特性。

- 你可以重载泛型方法。

- 你可以调用泛型方法而无需使用类型参数，因为编译器可以推断它。

因此，以下两行是等价的：

```
sample.Display(5);// Ok
sample.Display(5);// Also OK
```

同样的注释也适用于以下两行：

```
sample.Display(5, 10.7);// OK
sample.Display(5, 10.7);// Also OK
```

在此上下文中，了解微软文档（`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/generic-methods`）中的以下信息对你很有帮助：

> *编译器可以根据你传入的方法参数推断类型参数；它不能仅从约束或返回值推断类型参数。因此，类型推断不适用于没有参数的方法。类型推断发生在编译时，在编译器尝试解析重载方法签名之前。编译器将类型推断逻辑应用于所有共享相同名称的泛型方法。在重载解析步骤中，编译器仅包含那些类型推断成功的泛型方法。*

**13.P21 以下代码能编译吗？**

```
Parent parent = new();
parent.Display(5);
parent = new Derived();
parent.Display("5");
parent.Display("abc");
class Parent
{
    public virtual void Display(T p1)
    {
        Console.WriteLine("Parent's Display");
    }
}
class Derived : Parent
{
    public override void Display(T p1)
    {
        Console.WriteLine("Derived's Display");
    }
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
Parent's Display
Derived's Display
Derived's Display
```

### 分析静态数据

**13.P22 你能预测以下代码的输出吗？**

```
Console.WriteLine("***Testing static in the context of generic programming.***");
Sample intOb = new();
Console.WriteLine("\nUsing intOb now.");
intOb.Increment();
intOb.Increment();
intOb.Increment();
Console.WriteLine("\nUsing strOb now.");
Sample strOb = new();
strOb.Increment();
strOb.Increment();
Sample intOb2 = new ();
Console.WriteLine("\nUsing intOb2 now.");
intOb2.Increment();
intOb2.Increment();
Sample strOb2 = new();
Console.WriteLine("\nUsing strOb2 now.");
strOb2.Increment();
strOb2.Increment();
class Sample
{
    public static int count;
    public void Increment() => Console.WriteLine($"Incremented
value is {++count}");
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
***Testing static in the context of generic programming.***
Using intOb now.
Incremented value is 1
Incremented value is 2
Incremented value is 3
Using strOb now.
Incremented value is 1
Incremented value is 2
Using intOb2 now.
Incremented value is 4
Incremented value is 5
Using strOb2 now.
Incremented value is 3
Incremented value is 4
```

**解释：**

静态数据对于每个封闭类型都是唯一的。因此，你可以看到泛型类型之间不共享相同的`static`成员。