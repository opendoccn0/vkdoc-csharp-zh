# 四、泛型编程

在这一章中，你将学习泛型编程，并了解 C# 最酷的特性之一`泛型`。它是高级编程不可或缺的一部分。泛型编程仅仅意味着泛型的有效使用。它最早出现在 C# 2.0 中。随着时间的推移，这个强大的特性增加了额外的灵活性，现在，您会发现现实生活中很少有应用的核心不使用泛型。

## 泛型背后的动机

当您在应用中使用泛型类型时，您不必为实例提交特定的类型。例如，当您实例化一个泛型类时，您可以说您希望您的对象处理 `int` 类型，但在另一个时候，您可以说您希望您的对象处理 `double` 类型、`string` 类型、`object` 类型等等。简而言之，这种编程允许您创建一个类型安全的类，而不必提交任何特定的类型。

这不是什么新概念，也绝对不局限于 C#。在其他语言中也可以看到类似的编程，例如 Java 和 C++(使用模板)。以下是使用通用应用的一些优点。

*   你的程序是可重用的。
*   更好的类型安全丰富了你的程序。
*   您的程序可以避免典型的运行时错误，这些错误可能是由于不正确的类型转换引起的。

为了解决这些问题，我将从一个简单的非泛型程序开始，并分析其潜在的缺点。之后，我会向您展示一个相应的泛型程序，并进行对比分析，以发现泛型编程的优势。我们开始吧。

### 演示 1

演示 1 有一个名为`NonGenericEx`的类。这个类有两个实例方法:`DisplayMyInteger`和`DisplayMyString`。

```cs
public int DisplayMyInteger(int myInt)
{
 return myInt;
}
public string DisplayMyString(string myStr)
{
 return myStr;
}
```

你有没有注意到这两个方法基本上在做同样的操作，但是一个方法在处理一个`int`而另一个方法在处理一个`string`？这种方法不仅难看，而且还有另一个潜在的缺点，您将在分析部分看到这一点。但是在我们分析它之前，让我们执行程序。

```cs
using System;

namespace NonGenericProgramDemo1
{
    class NonGenericEx
    {
        public int DisplayMyInteger(int myInt)
        {
            return myInt;
        }
        public string DisplayMyString(string myStr)
        {
            return myStr;
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***A non-generic program demonstration.***");
            NonGenericEx nonGenericOb = new NonGenericEx();
            Console.WriteLine("DisplayMyInteger returns :{0}", nonGenericOb.DisplayMyInteger(123));
            Console.WriteLine("DisplayMyString returns :{0}", nonGenericOb.DisplayMyString("DisplayMyString method inside NonGenericEx is called."));
            Console.ReadKey();
        }
    }
}
```

#### 输出

这是输出。

```cs
***A non-generic program demonstration.***
DisplayMyInteger returns :123
DisplayMyString returns :DisplayMyString method inside NonGenericEx is called.
```

#### 分析

让我们假设现在您需要处理另一个数据类型—一个`double`。使用当前代码，在`Main`中添加下面一行。

```cs
Console.WriteLine("ShowDouble returns :{0}", nonGenericOb.DisplayMyDouble(25.5));//error
```

您会得到下面的编译时错误。

```cs
Error  CS1061  'NonGenericEx' does not contain a definition for 'DisplayMyDouble' and no accessible extension method 'DisplayMyDouble' accepting a first argument of type 'NonGenericEx' could be found (are you missing a using directive or an assembly reference?)
```

这是因为您还没有一个`DisplayMyDouble`方法。同时，您不能使用任何现有的方法来处理`double`数据类型。一个显而易见的方法是引入如下所示的方法。

```cs
public double DisplayMyDouble(double myDouble)
{
 return myDouble;
}
```

但是你能忍受多久呢？如果您的代码大小对于所有其他数据类型都以同样的方式增长，那么您的代码将不能被不同的数据类型重用。与此同时，随着代码的增长，它看起来会很难看，整体的维护会变得非常繁忙。幸运的是，当你喜欢泛型编程胜过非泛型编程时，你有一个简单的解决方案。

首先，以下是你应该记住的要点。

*   泛型类和方法提高了可重用性、类型安全性和效率。它们的非通用对应物不具备这些品质。您经常会看到泛型与集合以及处理它们的方法一起使用。
*   那个。NET Framework 类库包含一个`System.Collections.Generic`名称空间，其中有几个基于泛型的集合类。此命名空间是在 2.0 版中添加的。这就是为什么微软建议任何以。NET Framework 2.0(或更高版本)应该使用泛型集合类，而不是它们的非泛型对应物，比如`ArrayList`。
*   尖括号`<>`用于通用程序。泛型放在尖括号中；比如在你的类定义中的`<T>`。当您只处理单个泛型类型时，`T` 是表示泛型类型的最常见的单个字母。
*   在泛型程序中，可以用占位符定义一个类的方法、字段、参数等类型。稍后，这些占位符将被替换为您想要使用的特定类型。
*   Here is the simple generic class used in demonstration 2:
    ```cs
    class GenericClassDemo<T>
        {
            public T Display(T value)
            {
                return value;
            }
        }
    ```
    `T`称为泛型类型参数。
    The following is an example of instantiation from a generic class:
    ```cs
    GenericClassDemo<int> myGenericClassIntOb = new GenericClassDemo<int>();
    ```
    注意，在这种情况下，类型参数被替换为`int`。
*   您可能会注意到在一个特定的声明中有多个泛型类型参数。例如，下面的类有多个泛型类型:
    ```cs
    public class MyDictionary<K,V>{//Some code}
    ```
*   泛型方法可能使用其类型参数作为其返回类型。它还可以将类型参数用作形参的类型。在`GenericClassDemo<T>`类中，`Display`方法使用 `T` 作为返回类型。该方法还使用 `T` 作为其形参的类型。
*   您可以对泛型类型施加约束。这将在本章后面探讨。

现在进行演示 2。

### 演示 2

演示 2 是一个简单的通用程序。在实例化泛型类之前，需要指定用类型参数替换的实际类型。在这个演示中，下面几行代码在`Main`中。

```markdown
# 泛型编程示例

```cs
GenericClassDemo<int> myGenericClassIntOb = new GenericClassDemo<int>();
GenericClassDemo<string> myGenericClassStringOb = new GenericClassDemo<string>();
GenericClassDemo<double> myGenericClassDoubleOb = new GenericClassDemo<double>();
```

这三行代码告诉你，第一行用一个`int`替代类型参数；第二行用一个`string;`代替类型参数，第三行用一个`double`代替类型参数。

当您进行这种编码时，该类型会在它出现的任何地方替换类型参数。因此，您会得到一个基于您选择的类型构造的类型安全类。当您选择一个`int`类型并使用下面的代码行时，

```cs
GenericClassDemo<int> myGenericClassIntOb = new GenericClassDemo<int>();
```

您可以使用下面的代码行从`Display`方法中获取一个`int`。

```cs
Console.WriteLine("Display method returns :{0}", myGenericClassIntOb.Display(1));
```

这是完整的演示。

```cs
using System;

namespace GenericProgramDemo1
{
    class GenericClassDemo<T>
    {
        public T Display(T value)
        {
            return value;
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Introduction to Generic Programming.***");
            GenericClassDemo<int> myGenericClassIntOb = new GenericClassDemo<int>();
            Console.WriteLine("Display method returns :{0}", myGenericClassIntOb.Display(1));
            GenericClassDemo<string> myGenericClassStringOb = new GenericClassDemo<string>();
            Console.WriteLine("Display method returns :{0}", myGenericClassStringOb.Display("A generic method is called."));
            GenericClassDemo<double> myGenericClassDoubleOb = new GenericClassDemo<double>();
            Console.WriteLine("Display method returns :{0}", myGenericClassDoubleOb.Display(12.345));
            Console.ReadKey();
        }
    }
}
```

### 输出

这是输出。

```cs
***Introduction to Generic Programming.***
Display method returns :1
Display method returns :A generic method is called.
Display method returns :12.345
```

### 分析

让我们对演示 1(非泛型程序)和演示 2(泛型程序)进行比较分析。这两个程序执行相同的操作，但是它们之间有一些关键的区别，如下所示。

*   在演示 1 中，您需要指定诸如`DisplayInteger`、`DisplayString`、`DisplayDouble`等方法来处理数据类型。但是在演示 2 中，只有一个通用的`Display`方法足以处理不同的数据类型，并且您可以用更少的代码行完成这项任务。

*   在演示 1 中，当`Main`中没有`DisplayDouble`方法时，当我们想要处理`double`数据类型时，我们遇到了一个编译时错误。但是在演示 2 中，不需要定义任何额外的方法来处理 double 数据类型(或任何其他数据类型)。所以，你可以看到这个通用版本比非通用版本更灵活。

现在考虑演示 3。

## 演示 3

这个演示展示了一个使用`ArrayList`类的非泛型程序。一个`ArrayList`的大小可以动态增长。它有一个叫做`Add`的方法，可以帮助你在`ArrayList`的末尾添加一个对象。在接下来的演示中，我使用了以下代码行。

```cs
myList.Add(1);
myList.Add(2);
// No compile time error
myList.Add("InvalidElement");
```

因为该方法需要对象作为参数，所以这些行被成功编译。但是如果您使用下面的代码段获取数据，您将会面临这个问题。

```cs
foreach (int myInt in myList)
{
 Console.WriteLine((int)myInt); //downcasting
}
```

第三个元素不是 int(它是一个字符串)，因此您会遇到一个运行时错误。运行时错误比编译时错误更糟糕，因为在这个阶段，您几乎不能做任何有成效的事情。

这是完整的演示。

```cs
using System;
using System.Collections;

namespace NonGenericProgramDemo2
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Use Generics to avoid runtime error***");
            ArrayList myList = new ArrayList();
            myList.Add(1);
            myList.Add(2);
            //No compile time error
            myList.Add("InvalidElement");
            foreach (int myInt in myList)
            {
            /*Will encounter run-time exception for the final element  which is not an int */
                Console.WriteLine((int)myInt); //downcasting
            }
            Console.ReadKey();
           }
        }
}
```

### 输出

该程序不会引发任何编译时错误，但是在运行时，您会看到如图 4-1 所示的异常。

![img/494901_1_En_4_Fig1_HTML.jpg](img/494901_1_En_4_Fig1_HTML.jpg)

图 4-1

出现运行时错误 `InvalidCastException`

现在你明白你遇到这个运行时错误是因为第三个元素(即`ArrayList`中的`myList [2]`)应该是一个 int，但是我存储了一个 string。在编译时，我没有遇到任何问题，因为它是作为对象存储的。

### 分析

由于装箱和向下转换，前面的演示也存在性能开销。

## 快速浏览列表类

在你进一步深入之前，让我们快速看一下内置的`List`类。这个类很常见，应用也很广泛。它是为泛型设计的，所以当你实例化一个`List`类时，你可以在你的列表中提到你想要的类型。例如，在下面

```cs
List<int> myList = new List<int>(); // contains a list of ints.
List<double> myList = new List<double>(); // contains a list of doubles.
List<string> myList = new List<string>(); // contains a list of strings
```
```

`List`类有许多内置方法。我建议你浏览一下。这些现成的构造使您的编程生活更加容易。现在，让我们使用`Add`方法。使用这种方法，您可以将项目添加到列表的末尾。

这是来自 Visual IDE 的方法说明。

```cs
//
// Summary:
//   Adds an object to the end of the System.Collections.Generic.List`1.
//
// Parameters:
//   item:
//     The object to be added to the end of the //     System.Collections.Generic.List`1\. The value can be null //     for reference types.
public void Add(T item);
```

下面的代码段创建了一个`int`列表，然后向其中添加了两个条目。

```cs
List<int> myList = new List<int>();
myList.Add(10);
myList.Add(20);
```

现在来看重要的部分。如果您错误地将一个`string`添加到这个列表中，就会得到一个编译时错误。

这是错误的代码段。

```cs
//Compile time error: Cannot convert from 'string' to 'int'
//myList.Add("InvalidElement");//error
```

### 演示 4

为了与演示 3 进行比较，在下面的例子中，让我们使用`List<int>`而不是`ArrayList`，然后回顾我们到目前为止讨论过的概念。

这是完整的程序。

```cs
using System;
using System.Collections.Generic;

namespace GenericProgramDemo2
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Using Generics to avoid run-time error.***");
            List<int> myList = new List<int>();
            myList.Add(10);
            myList.Add(20);
            //Cannot convert from 'string' to 'int'
            myList.Add("InvalidElement");//Compile-time error
            foreach (int myInt in myList)
            {
                Console.WriteLine((int)myInt);//downcasting
            }
            Console.ReadKey();
        }
    }
}
```

#### 输出

在这个程序中，您会得到以下编译时错误

```cs
CS1503    Argument 1: cannot convert from 'string' to 'int'
```

下面的代码行。

```cs
myList.Add("InvalidElement");
```

您不能在`myList`中添加一个`string`,因为它只用于保存整数(注意我使用的是`List<int>`)。因为错误是在编译时捕获的，所以您不需要等到运行时才捕获这个缺陷。

一旦注释掉错误的行，就可以编译这个程序并生成以下输出。

```cs
***Using Generics to avoid run-time error.***
1
2
```

#### 分析

当您比较演示 3 和演示 4 时，您会发现

*   为了避免运行时错误，您应该更喜欢通用版本，而不是它的对应物—非通用版本。
*   泛型编程有助于避免装箱/拆箱带来的损失。
*   为了存储字符串，您可以使用类似于`List<string> myList2 = new List<string>();`的东西来创建一个只保存字符串类型的列表。类似地，`List<T>`可以用于其他数据类型。这说明`List<T>`版本比非通用版本`ArrayList`更灵活、更实用。

## 通用委托

在第一章中，你学习了用户定义的代理及其重要性。现在，让我们讨论泛型委托。在这一节中，我将介绍三个重要的内置泛型委托——称为`Func`、`Action`和`Predicate`，它们在泛型编程中非常常见。我们开始吧。

### 功能委托

`Func`委托有 17 个重载版本。它们可以接受 0 到 16 个输入参数，但总是有一个返回类型。举个例子，

```cs
Func<out TResult>
Func<in T, out TResult>
Func<in T1, in T2,out TResult>
Func<in T1, in T2, in T3, out TResult>
......

Func<in T1, in T2, in T3,in T4, in T5, in T6,in T7,in T8,in T9,in T10,in T11,in T12,in T13,in T14,in T15,in T16, out TResult>
```

为了理解用法，让我们考虑下面的方法。

```cs
private static string DisplayEmployeeDetails(string name, int empId, double salary)
{
   return string.Format("Employee Name:{0},id:{1}, salary:{2}$", name, empId,salary);
}
```

若要使用自定义委托调用此方法，可以按照下列步骤操作。

1.  定义一个代表(比如说，`Mydel`)；大概是这样的:

    ```cs
    public delegate string Mydel(string n, int r, double d);
    ```

2.  创建一个委托对象并使用代码指向该方法；类似于以下内容:

    ```cs
    Mydel myDelOb = new Mydel(DisplayEmployeeDetails);
    Or in short,
    Mydel myDelOb = DisplayEmployeeDetails;
    ```

3.  像这样调用方法:

    ```cs
    myDelOb.Invoke("Amit", 1, 1025.75);
    ```

    Or, simply with this:

    ```cs
     myDelOb("Amit", 1, 1025.75);
    ```

如果您使用内置的`Func`委托，您可以使您的代码更简单、更短。在这种情况下，您可以如下使用它。

```cs
Func<string, int, double, string> empOb = new Func<string, int, double,string>(DisplayEmployeeDetails);
Console.WriteLine(empOb("Amit", 1,1025.75));
```

`Func`委托完美地考虑了所有三个输入参数(分别是一个`string`、一个`int`和一个`double`)并返回一个`string`。您可能会感到困惑，想知道哪个参数表示返回类型。如果在 Visual Studio 中将光标移到它上面，可以看到最后一个参数(`TResult`)被认为是函数的返回类型，其他的被认为是输入类型(见图 4-2 )。

![img/494901_1_En_4_Fig2_HTML.jpg](img/494901_1_En_4_Fig2_HTML.jpg)

图 4-2

`Func<in T1, in T2, in T3, out TResult>`委托的详细信息

Note

输入和输出参数的魔力将很快向您展示。

### 问答环节

**4.1 在前面的代码段中，`DisplayEmployeeDetails`有三个参数，其返回类型为`string`。通常，我有不同的方法可以接受不同数量的输入参数。我如何在那些上下文中使用`Func`？**

`Func`委托可以考虑 0 到 16 个输入参数。可以使用适合自己需求的重载版本。例如，如果你有一个方法，它接受一个`string`和一个`int`作为输入参数，并且它的返回类型是一个`string`，那么这个方法就像下面这样。

# C# 泛型委托详解

```cs
private static string DisplayEmployeeDetailsShortForm(string name, int empId)
{
   return string.Format("Employee Name:{0},id:{1}", name, empId);
}
```

您可以使用以下重载版本的 `Func`。

```cs
Func<string, int, string> empOb2 = new Func<string, int, string> (DisplayEmployeeDetailsShortForm);
Console.WriteLine(empOb2("Amit", 1));
```

## 动作代表

Visual studio 描述了有关操作委托的以下内容:

封装没有参数且不返回值的方法。

```cs
public delegate void Action();
```

但是通常你会注意到这个委托的通用版本，它可以接受 1 到 16 个输入参数，但是没有返回类型。重载版本如下。

```cs
Action<in T>
Action<in T1,in T2>
Action<in T1,in T2, in T3>
....
Action<in T1, in T2, in T3,in T4, in T5, in T6,in T7,in T8,in T9,in T10,in T11,in T12,in T13,in T14,in T15,in T16>
```

假设您有一个名为 `CalculateSumOfThreeInts` 的方法，它将三个 `int` 作为输入参数，其返回类型为 `void`，如下所示。

```cs
private static void CalculateSumOfThreeInts(int i1, int i2, int i3)
{
    int sum = i1 + i2 + i3;
    Console.WriteLine("Sum of {0},{1} and {2} is: {3}", i1, i2, i3, sum);
}
```

您可以使用动作委托来获取三个整数的和，如下所示。

```cs
Action<int, int, int> sum = new Action<int, int, int>(CalculateSumOfThreeInts);
sum(10,3,7);
```

## 谓词委托

谓词委托计算一些东西。例如，假设您有一个定义了一些标准的方法，您需要检查一个对象是否满足标准。让我们考虑下面的方法。

```cs
private static bool GreaterThan100(int myInt)
{
    return myInt > 100 ? true : false;
}
```

你可以看到这个方法计算一个 `int` 是否大于 100。因此，您可以使用谓词委托来执行相同的测试，如下所示。

```cs
Predicate<int> isGreater = new Predicate<int>(IsGreaterThan100);
Console.WriteLine("101 is greater than 100? {0}", isGreater(101));
Console.WriteLine("99 is greater than 100? {0}", isGreater(99));
```

## 演示 5

这是一个完整的程序，演示了到目前为止讨论的所有概念。

```cs
using System;

namespace GenericDelegatesDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Using Generic Delegates.***");
            // Func
            Console.WriteLine("Using Func delegate now.");
            Func<string, int, double,string> empOb = new Func<string, int, double,string>(DisplayEmployeeDetails);
            Console.WriteLine(empOb("Amit", 1,1025.75));
            Console.WriteLine(empOb("Sumit", 2,3024.55));

            // Action
            Console.WriteLine("Using Action delegate now.");
            Action<int, int, int> sum = new Action<int, int, int>(CalculateSumOfThreeInts);
            sum(10, 3, 7);
            sum(5, 10, 15);
            /*
            Error:Keyword 'void' cannot be used in this context
            //Func<int, int, int, void> sum2 = new Func<int, int, int, void>(CalculateSumOfThreeInts);
            */

            // Predicate
            Console.WriteLine("Using Predicate delegate now.");
            Predicate<int> isGreater = new Predicate<int>(IsGreaterThan100);
            Console.WriteLine("101 is greater than 100? {0}", isGreater(101));
            Console.WriteLine("99 is greater than 100? {0}", isGreater(99));

            Console.ReadKey();
        }
        private static string DisplayEmployeeDetails(string name, int empId, double salary)
        {
            return string.Format("Employee Name:{0},id:{1}, salary:{2}$", name, empId,salary);
        }
        private static void CalculateSumOfThreeInts(int i1, int i2, int i3)
        {
            int sum = i1 + i2 + i3;
            Console.WriteLine("Sum of {0},{1} and {2} is: {3}", i1, i2, i3, sum);
        }
        private static bool IsGreaterThan100(int input)
        {
            return input > 100 ? true : false;
        }
    }
}
```

### 输出

```cs
***Using Generic Delegates.***
Using Func delegate now.
Employee Name:Amit,id:1, salary:1025.75$
Employee Name:Sumit,id:2, salary:3024.55$
Using Action delegate now.
Sum of 10,3 and 7 is: 20
Sum of 5,10 and 15 is: 30
 Using Predicate delegate now.
101 is greater than 100? True
99 is greater than 100? False
```

## 问答环节

我见过内置泛型委托的使用。如何使用我自己的泛型委托？

我使用了内置的泛型委托，因为它们让您的生活更轻松。没有人限制你使用自己的泛型委托。不过，我建议您在使用自己的委托之前，先遵循这些泛型委托的构造。例如，在前面的演示中，我使用了如下的动作委托。

```cs
Action<int, int, int> sum = new Action<int, int, int>(CalculateSumOfThreeInts);
sum(10, 3, 7);
```

现在，不使用内置委托，您可以定义自己的泛型委托（比如 `CustomAction`），如下所示。

```cs
// Custom delegate
public delegate void CustomAction<in T1, in T2, in T3>(T1 arg1, T2 arg2, T3 arg3);
```

然后你可以像这样使用它。

```cs
CustomAction<int, int, int> sum2 = new CustomAction<int, int, int>(CalculateSumOfThreeInts);
sum2(10, 3, 7);
```

我发现当你创建代理实例时，你没有使用简写形式。有什么原因吗？

好发现。你总是可以使用简写形式。例如，不使用

```cs
Action<int, int, int> sum = new Action<int, int, int>(CalculateSumOfThreeInts);
```

我可以简单地使用

`Action<int, int, int> sum = CalculateSumOfThreeInts;`

但是由于您刚刚开始学习委托，这些长形式通常可以帮助您更好地理解代码。

### 4.4 我可以用 `Func` 委托指向一个返回 void 的方法吗？

当您的方法具有 void 返回类型时，建议您使用操作委托。如果您在前面的演示中错误地使用了下面的代码行，您会得到一个编译时错误，因为目标方法的返回类型是 void。

```cs
//Error:Keyword 'void' cannot be used in this context
Func<int, int, int, void> sum2 = new Func<int, int, int, void>(CalculateSumOfThreeInts);//error
```

### 4.5 我可以拥有泛型方法吗？

在演示 2 中，您看到了一个泛型方法，如下所示。

```cs
public T Display(T value)
{
   return value;
}
```

它表明，当您有一组除了类型之外完全相同的方法时，您可以选择泛型方法。

例如，在演示 2 中，您已经看到我在调用时使用了相同的命名方法：`Display(1)`、`Display("A generic method is called.")` 和 `Display(12.345)`。

## 泛型中的默认关键字

说明你已经看到了 `default` 关键字在 `switch` 语句中的使用，其中 `default` 指的是一个默认情况。在泛型编程中，它有特殊的含义。您可以使用 `default` 用默认值初始化泛型类型。在这种情况下，您可能会注意到以下几点。

*   参考类型的默认值是 `null`。
*   值类型（`struct` 和 `bool` 类型除外）的默认值为 0。
*   对于 `bool` 类型，默认值是 `false`。
*   对于结构（是值类型）类型，默认值是该结构的对象，其中所有字段都设置有它们的默认值（即，结构的默认值是通过将所有值类型字段设置为它们的默认值并将所有引用类型字段设置为 null 而产生的值。）

### 演示 6

考虑以下输出示例。

```cs
using System;

namespace UsingdefaultKeywordinGenerics
{
    class MyClass
    {
        // Some other stuff as per need
    }
    struct MyStruct
    {
        // Some other stuff as per need
    }
    class Program
    {
        static void PrintDefault<T>()
        {
            T defaultValue = default(T);
            string printMe = String.Empty;
            printMe = (defaultValue == null) ? "null" : defaultValue.ToString();
            Console.WriteLine("Default value of {0} is {1}", typeof(T), printMe);
            // C# 6.0 onwards,you can use interpolated string
            //Console.WriteLine($"Default value of {typeof(T)} is {printMe}.");
        }
        static void Main(string[] args)
        {
            Console.WriteLine("***Using default keyword in Generic Programming.***");
            PrintDefault<int>();//0
            PrintDefault<double>();//0
            PrintDefault<bool>();//False
            PrintDefault<string>();//null
            PrintDefault<int?>();//null
            PrintDefault<System.Numerics.Complex>(); //(0,0)
            PrintDefault<System.Collections.Generic.List<int>>(); // null
            PrintDefault<System.Collections.Generic.List<string>>(); // null
            PrintDefault<MyClass>(); //null
            PrintDefault<MyStruct>();
            Console.ReadKey();
        }
    }
}
```

#### 输出

这是输出。

```cs
***Using default keyword in Generic Programming.***
Default value of System.Int32 is 0
Default value of System.Double is 0
Default value of System.Boolean is False
Default value of System.String is null
Default value of System.Nullable`1[System.Int32] is null
Default value of System.Numerics.Complex is (0, 0)
Default value of System.Collections.Generic.List`1[System.Int32] is null
Default value of System.Collections.Generic.List`1[System.String] is null
Default value of UsingdefaultKeywordinGenerics.MyClass is null
Default value of UsingdefaultKeywordinGenerics.MyStruct is UsingdefaultKeywordinGenerics.MyStruct
```

**注意**

输出的最后一行是打印 `<namespace>.<Name>` 的 `structure`，基本上你不能为一个结构设置默认值。更具体地说，结构的默认值是该结构的默认构造函数返回的值。如前所述，结构的默认值是通过将所有值类型字段设置为默认值并将所有引用类型字段设置为 null 而产生的值。每个结构中的隐式无参数构造函数设置这些默认值。您不能定义显式的无参数构造函数供自己使用。了解 C# 中的简单类型（如 `int`、`double`、`bool` 等）也很有用。通常被称为结构类型。

### 问答环节

#### 4.6 泛型编程中如何使用 `default` 关键字？

您已经看到 `default` 关键字可以帮助您找到类型的默认值。在泛型编程中，有时您可能希望为泛型类型提供默认值。在前面的例子中，您看到了默认值根据值类型或引用类型的不同而不同。在这个例子中，请注意 `PrintDefault<T>()` 方法。

不使用下面的代码行

```cs
T defaultValue = default(T);
```

如果你使用类似

```cs
T defaultValue = null;//will not work for value types
```

你会得到一个编译时错误。

```markdown
## 实现通用接口

就像泛型类一样，你也可以拥有泛型接口。泛型接口可以包含泛型方法和非泛型方法。如果要实现泛型接口方法，可以遵循通常实现非泛型接口方法时使用的相同方法。下面的程序演示如何实现泛型接口的方法。

### 演示 7

为了涵盖这两种场景，在这个例子中，通用接口`GenericInterface<T>`有一个称为`GenericMethod(T param)`的通用方法和一个称为`NonGenericMethod()`的非通用方法。第一个方法有一个通用的返回类型`T`，第二个方法有一个`void`返回类型。

剩下的部分比较好理解，我保留了评论，供大家参考。

```cs
using System;

namespace ImplementingGenericInterface
{
    interface GenericInterface<T>
    {
        //A generic method
        T GenericMethod(T param);
        //A non-generic method
        public void NonGenericMethod();

    }
    //Implementing the interface
    class ConcreteClass<T>:GenericInterface<T>
    {
        //Implementing interface method
        public T GenericMethod(T param)
        {
            return param;
        }

        public void NonGenericMethod()
        {
            Console.WriteLine("Implementing NonGenericMethod of GenericInterface<T>");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Implementing generic interfaces.***\n");
            //Using 'int' type
            GenericInterface<int> concreteInt = new ConcreteClass<int>();
            int myInt = concreteInt.GenericMethod(5);
            Console.WriteLine($"The value stored in myInt is : {myInt}");
            concreteInt.NonGenericMethod();

            //Using 'string' type now
            GenericInterface<string> concreteString = new ConcreteClass<string>();
            string myStr = concreteString.GenericMethod("Hello Reader");
            Console.WriteLine($"The value stored in myStr is : {myInt}");
            concreteString.NonGenericMethod();

            Console.ReadKey();
        }
    }
}
```

#### 输出

这是输出。

```cs
***Implementing generic interfaces.***

The value stored in myInt is : 5
Implementing NonGenericMethod of GenericInterface<T>
The value stored in myStr is : 5
Implementing NonGenericMethod of GenericInterface<T>
```

#### 分析

在前一个例子中有一些有趣的地方需要注意。让我们检查他们。

*   如果你有另一个想要实现`GenericInterface<T>`的具体类，并且你编写以下代码块，你会得到编译时错误。

    ```cs
    class ConcreteClass2 : GenericInterface<T>//Error
    {
        public T GenericMethod(T param)
        {
            throw new NotImplementedException();
        }

        public void NonGenericMethod()
        {
            throw new NotImplementedException();
        }
    }
    ```

    这是因为我没有将类型参数`T`传递给`ConcreteClass2`。您有三个相同的编译时错误“错误 `CS0246` 找不到类型或命名空间名称“`T` ”(您是否缺少 `using` 指令或程序集引用？)."*消息。*

*   如果您编写以下代码段，您会得到同样的错误:

```cs
class ConcreteClass2<U> : GenericInterface<T>//Error
```

原因很明显:找不到`T`。

当您实现泛型接口时，实现类需要处理相同的`T`类型参数。这就是下面这段代码有效的原因。

```cs
class ConcreteClass<T> : GenericInterface<T>
{//remaining code}
```

### 问答环节

在前面的例子中，我的实现类可以处理多个类型参数吗？

是的。以下两个代码段也是有效的。

```cs
class ConcreteClass2<U,T> : GenericInterface<T>//valid
{//remaining code}

class ConcreteClass2<T, U> : GenericInterface<T>//also valid
{remaining code}
```

要记住的关键是，你的实现类需要提供接口所需的参数(例如，在这种情况下，实现类必须包含`T`参数，它出现在`GenericInterface<T>`接口中。

假设你有以下两个界面。

```cs
interface IFirstInterface1<T> { }
interface ISecondInterface2<T, U> { }
```

您能预测下面的代码段能否编译吗？

```cs
Segment 1:
class MyClass1<T> : IFirstInterface<T> { }
Segment 2:
class MyClass2<T> : ISecondInterface<T, U> { }
Segment 3:
class MyClass3<T> : ISecondInterface<T, string> { }
Segment 4:
class MyClass4<T> : ISecondInterface<string, U> { }
Segment 5:
class MyClass5<T> : ISecondInterface<string, int> { }
Segment 6:
class MyClass6 : ISecondInterface<string, int> { }
```

只有段 2 和段 4 不会编译。在段 2 中，`MyClass2` 不包括 `U` 参数。在段 4 中，`MyClass4` 不包含 `T` 参数。
```

# 通用约束

在段 1 和段 3 中，`MyClass1` 和 `MyClass3` 分别具有所需的参数。

第 5 段和第 6 段没有任何问题，因为在这些情况下，各自的类在构造封闭的接口上工作。

您可以对泛型类型参数进行限制。例如，您可以选择泛型类型必须是引用类型或值类型，或者它应该从任何其他基类型派生，等等。但是为什么要在代码中允许约束呢？简单的答案是，通过使用约束，你可以对你的代码有很多控制，并且你允许 C# 编译器预先知道你将要使用的类型。因此，C# 编译器可以帮助您在编译时检测错误。

要指定一个约束，可以使用 `where` 关键字和一个冒号（`:`）操作符，如下所示。

```cs
class EmployeeStoreHouse<T> where T : IEmployee
```

或者，

```cs
class EmployeeStoreHouse<T> where T : IEmployee,new()
```

`IEmployee` 是一个接口。

一般来说，使用以下约束。

*   `where T` : `struct` 表示类型 `T` 必须是值类型。（请记住，结构是一种值类型。）
*   `where T: class` 表示类型 `T` 必须是引用类型。（记住，类是一个引用类型。）
*   `where T: IMyInter` 表示 `T` 类型必须实现 `IMyInter` 接口。
*   `where T: new()` 意味着类型 `T` 必须有一个默认的（无参数的）构造函数。（如果与其他约束一起使用，则将其放在最后一个位置。）
*   `where T: S` 意味着类型 `T` 必须从另一个泛型类型 `s` 派生。它有时被称为*裸类型约束*。

现在让我们进行一次演示。

## 演示 8

在演示 8 中，`IEmployee` 接口包含一个抽象的 `Position` 方法。在将雇员的详细信息存储在雇员存储中之前，我使用这个方法来设置雇员的名称（可以把它看作一个简单的雇员数据库）。`Employee` 类继承自 `IEmployee`，所以它需要实现这个接口方法。`Employee` 类有一个公共构造函数，它可以接受两个参数：第一个参数设置雇员姓名，第二个参数表示工作年限。我正在根据员工的经验设定一个名称。（是的，为了简单起见，我只考虑多年的经验来定位。）

在本演示中，您会看到下面一行。

```cs
class EmployeeStoreHouse<T> where T : IEmployee
```

泛型参数的约束只是告诉你泛型类型 `T` 必须实现 `IEmployee` 接口。

最后，我使用了基于范围的 switch 语句，从 C# 7.0 开始就支持这种语句。如果您使用的是遗留版本，可以用传统的 switch 语句替换代码段。

这是完整的演示。

```cs
using System;
using System.Collections.Generic;

namespace UsingConstratintsinGenerics
{
    interface IEmployee
    {
        string Position();
    }
    class Employee : IEmployee
    {
        public string Name;
        public int YearOfExp;
        //public Employee() { }
        public Employee(string name, int yearOfExp)
        {
            this.Name = name;
            this.YearOfExp = yearOfExp;
        }
        public string Position()
        {
            string designation;
      //C#7.0 onwards range based switch statements are allowed.
            switch (YearOfExp)
            {
                case int n when (n <= 1):
                    designation = "Fresher";
                    break;

                case int n when (n >= 2 && n <= 5):
                    designation = "Intermediate";
                    break;
                default:
                    designation = "Expert";
                    break;
            }
            return designation;
        }

    }
    class EmployeeStoreHouse<T> where T : IEmployee
    {
        private List<Employee> EmpStore = new List<Employee>();
        public void AddToStore(Employee element)
        {
            EmpStore.Add(element);
        }
        public void DisplayStore()
        {
            Console.WriteLine("The store contains:");
            foreach (Employee e in EmpStore)
            {
                Console.WriteLine(e.Position());
            }
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Using constraints in generic programming.***\n");
            //Employees
            Employee e1 = new Employee("Suresh", 1);
            Employee e2 = new Employee("Jack", 5);
            Employee e3 = new Employee("Jon", 7);
            Employee e4 = new Employee("Michael", 2);
            Employee e5 = new Employee("Amit", 3);

            //Employee StoreHouse
            EmployeeStoreHouse<Employee> myEmployeeStore = new EmployeeStoreHouse<Employee>();
            myEmployeeStore.AddToStore(e1);
            myEmployeeStore.AddToStore(e2);
            myEmployeeStore.AddToStore(e3);
            myEmployeeStore.AddToStore(e4);
            myEmployeeStore.AddToStore(e5);

            //Display the Employee Positions in Store
            myEmployeeStore.DisplayStore();

            Console.ReadKey();
        }
    }
}
```

### 输出

这是输出。

```cs
***Using constraints in generic programming.***

The store contains:
Fresher
Intermediate
Expert
Intermediate
Intermediate
```

### 问答环节

`4.9` 为什么我在下面一行中得到多个编译时错误？

```cs
class EmployeeStoreHouse<T> where T : new(),IEmployee
```

目前有两个问题。首先，您没有将新的()约束作为最后一个约束。其次，`Employee` 类没有公共的无参数构造函数。Visual Studio 为您提供了关于这两种错误的线索；错误截图如图 4-3 所示。

![img/494901_1_En_4_Fig3_HTML.jpg](img/494901_1_En_4_Fig3_HTML.jpg)

图 4-3 由于不正确使用 `new()` 约束而导致的编译时错误

简单的补救方法是：
*   在最后一个位置放置一个 `new()` 约束。
*   在 `Employee` 类中定义一个公共的无参数构造函数，例如：

```cs
public Employee() { }
```

4.10 我可以对构造函数应用约束吗？

当您为泛型类型使用 `new()` 约束时，您实际上是将约束放在了构造函数上。例如，在下面的代码中，该类型必须有一个无参数的构造函数。

```cs
public class MyClass<T> where T:new()
```

在这种情况下，一定要注意不能使用“参数化”的构造函数约束。例如，如果在下面的代码中使用 `new(int)` 这样的代码，就会出现几个编译时错误。

```cs
class EmployeeStoreHouse<T> where T : IEmployee,new(int) //Error
```

一个错误说，

```cs
Error CS0701 'int' is not a valid constraint. A type used as a constraint must be an interface, a nonsealed class or a type parameter.
```

4.11 我可以在单一类型上应用多个接口作为约束吗？

是的。例如，如果您使用现成的 `List` 类，您将看到以下内容。

```cs
public class List<[NullableAttribute(2)]T>
    : ICollection<T>, IEnumerable<T>, IEnumerable, IList<T>, IReadOnlyCollection<T>, IReadOnlyList<T>, ICollection, IList
    {//some other stuff}
```

你可以看到 `ICollection<T>`、`IEnumerable<T>`、`IList<T>` 应用在 `List<T>` 上。

## 使用协方差和逆变

在第一章关于委托的讨论中，你了解到协变和逆变支持委托最早出现在 C# 2.0 中。从 C# 4.0 开始，这些概念可以应用于泛型类型参数、泛型接口和泛型委托。第一章也与非通用代表探讨了这些概念。在本章中，我们将通过更多的案例继续探讨这些概念。

在继续之前，请记住以下几点。

*   协方差和逆变处理带有参数和返回类型的类型转换。
*   在 .NET 4 以后，您可以在泛型委托和泛型接口中使用这些概念。(在早期版本中，会出现编译时错误。)
*   逆变通常被定义为调整或修改。当你试图在编码世界中实现这些概念时，你就明白了下面的道理(或者类似的道理)。
    *   所有的足球运动员都是运动员，但反过来却不是这样(因为有许多运动员打高尔夫、篮球、曲棍球等。)同样，你可以说所有的公共汽车或火车都是交通工具，但反过来就不一定了。
    *   在编程术语中，所有派生类都是基于类型的类，但反之则不然。例如，假设您有一个名为 `Rectangle` 的类，它是从名为 `Shape` 的类派生而来的。那么你可以说所有的矩形都是形状，但反过来就不成立了。
    *   根据 MSDN 的说法，协方差和逆变处理数组、委托和泛型类型的隐式引用转换。协方差保持赋值兼容性，逆变则相反。

从 .NET Framework 4，在 C# 中，有关键字将接口和委托的泛型类型参数标记为协变或逆变。对于协变接口和委托，您会看到使用了 `out` 关键字(表示值出来了)。逆变接口和委托与关键字 `in` 相关联(表示值正在进入)。

考虑一个内置的 C# 构造。我们来查看一下 `IEnumerable<T>` 在 Visual Studio 中的定义，如图 4-4 。

![img/494901_1_En_4_Fig4_HTML.jpg](img/494901_1_En_4_Fig4_HTML.jpg)

图 4-4 来自 Visual Studio 2019 的 `IEnumerable<T>` 界面部分截图

你可以看到 `out` 与 `IEnumerable` 相关联。这仅仅意味着你可以将 `IEnumerable<DerivedType>` 分配给 `IEnumerable<BaseType>`。这就是为什么你可以将 `IEnumerable<string>` 分配给 `IEnumerable<object>`。所以，你可以说 `IEnumerable<T>` 是 `T` 上的协变。

现在在 Visual Studio 中检查 `Action<T>` 委托的定义，如图 4-5 所示。

![img/494901_1_En_4_Fig5_HTML.jpg](img/494901_1_En_4_Fig5_HTML.jpg)

图 4-5 来自 Visual Studio 2019 的 `Action<T>` 委托的部分截图

或者，你可以在 Visual Studio 中查看 `IComparer<T>` 接口的定义，如图 4-6 所示。

![img/494901_1_En_4_Fig6_HTML.jpg](img/494901_1_En_4_Fig6_HTML.jpg)

图 4-6 Visual Studio 2019 的 `IComparer<T>` 界面部分截图

您可以看到 `in` 与 `Action` 委托和 `IComparer` 接口相关联。这仅仅意味着你可以将 `Action<BaseType>` 分配给 `Action<DerivedType>`。所以，你可以说 `Action<T>` 是 `T` 上的逆变。

类似地，因为 type 参数在 `IComparer` 接口中是逆变的，所以您可以使用您指定的实际类型或者任何更通用(或者更少派生)的类型。

### 问答环节

**4.12 在一个 `Func` 委托中，我看到了同时存在的 `in` 和 `out` 参数。比如在 `Func<in T, out TResult>` 或 `Func<in T1, in T2, out TResult>`，这些定义我该怎么解读？**

它只是告诉你 `Func` 委托有协变的返回类型和逆变的参数类型。

**4.13“任务兼容性”是什么意思？**

下面是一个示例，您可以将更具体的类型(或派生类型)分配给兼容的不太具体的类型。例如，整数变量的值可以存储在对象变量中，如下所示:

```cs
int i = 25;
object o = i;//Assignment Compatible
```

## 具有泛型委托的协方差

让我们用一个泛型委托来检查协方差。在下面的演示中，我声明了一个具有协变返回类型的泛型委托，如下所示。

```cs
delegate TResult CovDelegate<out TResult>();
```

在这个例子中，`Vehicle` 是父类，`Bus` 是派生类，所以您看到了层次结构。(我没有在这些类中添加任何额外的方法/代码，因为本演示不需要它们。)

```cs
class Vehicle
{
      //Some code if needed
}
class Bus : Vehicle
{
     //Some code if needed
 }
```

此外，您会看到以下两个静态方法的存在:`GetOneVehicle()` 和 `GetOneBus()`。第一个返回一个 `Vehicle` 对象，第二个返回一个 `Bus` 对象。

```cs
private static Vehicle GetOneVehicle()
{
    Console.WriteLine("Creating one vehicle and returning it.");
        return new Vehicle();
}
private static Bus GetOneBus()
{
    Console.WriteLine("Creating one bus and returning the bus.");
```

下面的代码段简单易懂，因为它们与委托签名相匹配。

```cs
CovDelegate<Vehicle> covVehicle = GetOneVehicle;
covVehicle();
CovDelegate<Bus> covBus = GetOneBus;
covBus();
```

现在有趣的部分来了。注意下面的赋值。

```cs
covVehicle = covBus;
```

这种赋值不会引发任何编译错误，因为我使用了具有协变返回类型的委托。但是需要注意的是，如果没有使用 `out` 参数使委托的返回类型协变，这种赋值会导致下面的编译时错误。

```markdown
# C# 中的协变

## 错误示例

```cs
Error CS0029  Cannot implicitly convert type 'CovarianceWithGenericDelegates.CovDelegate<CovarianceWithGenericDelegates.Bus>' to 'CovarianceWithGenericDelegates.CovDelegate<CovarianceWithGenericDelegates.Vehicle>'
```

## 演示 9

进行完整的演示。请参考支持性注释来帮助您理解。

```cs
using System;

namespace CovarianceWithGenericDelegates
{
    //A generic delegate with covariant return type
    //(Notice the use of 'out' keyword)
    delegate TResult CovDelegate<out TResult>();

    //Here 'out' is not used(i.e. it is non-covariant)
    //delegate TResult CovDelegate<TResult>();

    class Vehicle
    {
        //Some code if needed
    }
    class Bus : Vehicle
    {
        //Some code if needed
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Testing covariance with a Generic Delegate.***");
            Console.WriteLine("Normal usage:");
            CovDelegate<Vehicle> covVehicle = GetOneVehicle;
            covVehicle();
            CovDelegate<Bus> covBus = GetOneBus;
            covBus();
            //Testing Covariance
            //covBus to covVehicle (i.e. more specific-> more general) is //allowed through covariance
            Console.WriteLine("Using covariance now.");
            //Following assignment is Ok, if you use 'out' in delegate //definition
Otherwise, you'll receive compile-time error
            covVehicle = covBus;//Still ok
            covVehicle();
            Console.WriteLine("End covariance testing.\n");
            Console.ReadKey();
        }

        private static Vehicle GetOneVehicle()
        {
            Console.WriteLine("Creating one vehicle and returning it.");
            return new Vehicle();
        }
        private static Bus GetOneBus()
        {
            Console.WriteLine("Creating one bus and returning the bus.");
            return new Bus();
        }
    }
}
```

### 输出

这是输出。

```cs
***Testing covariance with a Generic Delegate.***
Normal usage:
Creating one vehicle and returning it.
Creating one bus and returning the bus.
Using covariance now.
Creating one bus and returning the bus.
End covariance testing.
```

## 通用接口的协变

让我们用一个通用接口来检查协方差。在这个例子中，我使用了 C# 中另一个名为`IEnumerable<T>`的内置结构。这是一个为 C# 中最重要的功能提供基础的接口。如果您想对集合中的每一项做一些有意义的事情，并逐个处理它们，那么可以在一个`foreach`循环中使用`IEnumerable<T>`。包含多个元素的 .NET Framework 实现了此接口。例如，常用的`List`类实现了这个接口。

## 演示 10

和前面的演示一样，在这个例子中，`Vehicle`是父类，`Bus`是派生类，但是这次，我在它们中分别放置了一个名为`ShowMe()`的实例方法。你已经在`IEnumerable<T>`中看到，`T`是协变的，所以这一次，我可以应用下面的赋值。

```cs
IEnumerable<Vehicle> vehicleEnumerable= busEnumerable;
```

`busEnumerable`是一个`IEnumerable<Bus>`对象，可能如下所示。

```cs
IEnumerable<Bus> busEnumerable=new List<Bus>();
```

在许多现实生活中的应用中，使用返回`IEnumerable<T>`的方法是一种常见的做法，当您不想向他人公开实际的具体类型并且能够循环遍历项目时，这很有用。

现在浏览完整的演示，如果需要的话可以参考支持性的注释。
```

## 与泛型委托相反

让我们用一个泛型委托来检查 contravariance。在这个演示中，我声明了一个泛型逆变委托，如下所示。

```cs
delegate void ContraDelegate<in T>(T t);
```

同样，`Vehicle`是父类，`Bus`是派生类，它们都包含一个名为`ShowMe()`的方法。您会看到下面的代码段。

```cs
class Vehicle
{
    public virtual void ShowMe()
    {
        Console.WriteLine(" Vehicle.ShowMe()");
    }
}
class Bus : Vehicle
{
    public override void ShowMe()
    {
        Console.WriteLine(" Bus.ShowMe()");
    }
}
```

除了这些类，您还会看到下面两个静态方法的存在:`ShowVehicleType()`和`ShowBusType()`。(第一个从`Vehicle`对象调用`ShowMe()`，第二个从`Bus`对象调用`ShowMe()`。)

```cs
private static void ShowVehicleType(Vehicle vehicle)
{
    vehicle.ShowMe();
}
private static void ShowBusType(Bus bus)
{
    bus.ShowMe();
}
```

下面的代码段简单易懂，因为它们与委托签名相匹配。(输出也显示在注释中。)

```cs
ContraDelegate<Vehicle> contraVehicle = ShowVehicleType;
contraVehicle(obVehicle); // Vehicle.ShowMe()
ContraDelegate<Bus> contraBus = ShowBusType;
contraBus(obBus); // Bus.ShowMe()
```

现在到了有趣的部分，它与协方差相反。注意下面的赋值。

```cs
contraBus = contraVehicle;
```

这个赋值不会引发任何编译错误，因为我使用的是逆变委托。但是需要注意的是，如果没有使用`in`参数使委托逆变，这种赋值会导致下面的编译时错误。

```cs
Error CS0029 Cannot implicitly convert type 'ContravarianceWithGenericDelegates.ContraDelegate<ContravarianceWithGenericDelegates.Vehicle>' to 'ContravarianceWithGenericDelegates.ContraDelegate<ContravarianceWithGenericDelegates.Bus>'
```

### 演示 11

现在浏览完整的演示，并参考支持注释来帮助您理解。

```cs
using System;
using System.Collections.Generic;

namespace CovarianceWithGenericInterface
{
    class Vehicle
    {
        public virtual void ShowMe()
        {
            Console.WriteLine("Vehicle.ShowMe().The hash code is : " + GetHashCode());
        }
    }
    class Bus : Vehicle
    {
        public override void ShowMe()
        {
            Console.WriteLine("Bus.ShowMe().Here the hash code is : " + GetHashCode());
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            //Covariance Example
            Console.WriteLine("***Using Covariance with Generic Interface.***\n");
            Console.WriteLine("**Remember that T in IEnumerable<T> is covariant");
            //Some Parent objects
            //Vehicle vehicle1 = new Vehicle();
            //Vehicle vehicle2 = new Vehicle();
            //Some Bus objects
            Bus bus1 = new Bus();
            Bus bus2 = new Bus();
            //Creating a child List
            //List<T> implements IEnumerable<T>
            List<Bus> busList = new List<Bus>();
            busList.Add(bus1);
            busList.Add(bus2);
            IEnumerable<Bus> busEnumerable = busList;
            /*
             An object which was instantiated with a more derived type argument (Bus) is assigned to an object instantiated with a less derived type argument(Vehicle).Assignment compatibility is preserved here.
            */
            IEnumerable<Vehicle> vehicleEnumerable = busEnumerable;
            foreach (Vehicle vehicle in vehicleEnumerable)
            {
                vehicle.ShowMe();
            }

            Console.ReadKey();
        }
    }
}
```

输出：

```
***Using Covariance with Generic Interface.***

**Remember that T in IEnumerable<T> is covariant
Bus.ShowMe().Here the hash code is : 58225482
Bus.ShowMe().Here the hash code is : 54267293
```

## 与通用接口相反

现在你明白了协变和逆变。您已经看到了在泛型委托中使用协变和逆变，以及使用泛型接口实现协变。我将剩下的情况作为家庭作业，您需要编写一个完整的程序，并使用通用接口实现逆变的概念。

我提供了可以帮助您实现它的部分代码段。如果您愿意，可以使用以下代码段作为参考来验证您的实现。为了更好地理解，您也可以参考相关的注释。

### 部分实施

这是一个通用的逆变接口。

```cs
// Contravariant interface
interface IContraInterface<in T>{ }
// Following interface is neither covariant nor contravariant
//interface IContraInterface< T> { }
class Implementor<T>: IContraInterface<T> { }
```

这是一个继承层次结构。

```cs
class Vehicle
{
   // Some code if needed
}
class Bus : Vehicle
{
    // Some code if needed
}
```

这是关键任务。

```cs
IContraInterface<Vehicle> vehicleOb = new Implementor<Vehicle>();
IContraInterface<Bus> busOb = new Implementor<Bus>();
// Contravarince allows the following
// but you'll receive a compile-time error
// if you do not make the interface contravariant using 'in'
busOb = vehicleOb;
```

### 问答环节

当我使用协方差时，看起来好像是在使用一种简单的多态性技术。例如，在前面的演示中，您使用了以下代码行。

```cs
IEnumerable<Vehicle> vehicleEnumerable = busEnumerable;
```

这是正确的吗？

是的。

#### 4.15 我可以覆盖一个泛型方法吗？

是的。您需要遵循应用于非泛型方法的相同规则。让我们看看演示 12。

### 演示 12

在本演示中，`BaseClass<T>`是父类。它有一个名为`MyMethod`的方法，接受`T`作为参数，它的返回类型也是`T`。`DerivedClass<T>`从此父类派生并覆盖此方法。

# 方法重写演示

## 代码

```cs
using System;

namespace MethodOverridingDemo
{
    class BaseClass<T>
    {
        public virtual T MyMethod(T param)
        {
            Console.WriteLine("Inside BaseClass.BaseMethod()");
            return param;
        }
    }
    class DerivedClass<T>: BaseClass<T>
    {
        public override T MyMethod(T param)
        {
            Console.WriteLine("Here I'm inside of DerivedClass.DerivedMethod()");
            return param;
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Overriding a virtual method.***\n");
            BaseClass<int> intBase = new BaseClass<int>();
            // Invoking Parent class method
            Console.WriteLine($"Parent class method returns {intBase.MyMethod(25)}");//25
            // Now pointing to the child class method and invoking it.
            intBase = new DerivedClass<int>();
            Console.WriteLine($"Derived class method returns {intBase.MyMethod(25)}");//25
            // The following will cause compile-time error
            //intBase = new DerivedClass<double>(); // error
            Console.ReadKey();
        }
    }
}
```

## 输出

这是输出。

```cs
***Overriding a virtual method.***

Inside BaseClass.BaseMethod()
Parent class method returns 25
Here I'm inside of DerivedClass.DerivedMethod()
Derived class method returns 25
```

## 分析

您可以看到，通过遵循一个简单的多态性，我使用父类引用(`intBase`)指向子类对象。这种编码没有问题，因为两种情况都只处理`int`类型。但是下面几行带注释的代码很容易理解，因为使用`intBase`，你不能指向一个处理不同类型的对象(在这个例子中是`double`)。

```cs
// The following will cause compile-time error
//intBase = new DerivedClass<double>(); // error
```

为了打印输出消息，我使用了字符串插值技术。我用它只是为了一个改变，但在这种情况下，你需要使用 C# 6.0 或更高版本；否则，您可以使用传统的方法。

## 问答环节

### 4.16 我可以重载一个泛型方法吗？

是的。在这种情况下，您也需要遵循应用于非泛型方法的相同规则，但是您必须小心使用接受类型参数的方法。在这种情况下，*上的类型差异不被认为是泛型类型****；*** *代替* ***，*** *这要看你把* *替换成什么类型参数了。*

### 4.17 你说泛型类型上不考虑类型差异；相反，它取决于您替换为类型参数的类型参数。你能详细说明一下吗？

我的意思是，有时看起来你已经完美地遵循了重载的规则，但是当你重载一个接受类型参数的泛型方法时，还需要考虑更多的东西。

你知道对于重载，数量和/或类型参数是不同的。所以，如果你的类中有以下两个方法，你可以说这是一个重载的例子。

```cs
public void MyMethod2(int a, double b) { // some code };
public void MyMethod2(double b, int a) { // some code };
```

现在考虑下面的代码段，它涉及泛型类型参数。

```cs
class MyClass<T,U>
{
    public  void MyMethod(T param1, U param2)
    {
        Console.WriteLine("Inside MyMethod(T param1, U param2)");
    }
    public void MyMethod(U param1, T param2)
    {
        Console.WriteLine("Inside MyMethod(U param1, T param2)");
    }
}
```

似乎有两个 `MyMethod` 的重载版本，因为泛型类型参数的顺序不同。但是有潜在的歧义，当你练习下面的代码段时，你就会明白了。

```cs
MyClass<int, double> object1 = new MyClass<int, double>();
object1.MyMethod(1, 2.3); // ok
MyClass<int, int> object2 = new MyClass<int, int>();
// Ambiguous call
object2.MyMethod(1, 2); // error
```

对于这段代码，您会得到下面的编译时错误(对于标有`// error` 的行)。

```cs
CS0121 The call is ambiguous between the following methods or properties: 'MyClass<T, U>.MyMethod(T, U)' and 'MyClass<T, U>.MyMethod(U, T)'
```

## 演示 13

这是完整的演示。

```cs
using System;

namespace MethodOverloadingDemo
{
    class MyClass<T,U>
    {
        public  void MyMethod(T param1, U param2)
        {
            Console.WriteLine("Inside MyMethod(T param1, U param2)");
        }
        public void MyMethod(U param1, T param2)
        {
            Console.WriteLine("Inside MyMethod(U param1, T param2)");
        }
           public void MyMethod2(int a, double b)
        {
            Console.WriteLine("Inside MyMethod2(int a, double b).");
        }
        public void MyMethod2(double b, int a)
        {
            Console.WriteLine("MyMethod2(double b, int a) is called here.");
        }    }

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Method overloading demo.***\n");
            MyClass<int, double> object1 = new MyClass<int, double>();
            object1.MyMethod(1, 2.3);//ok
            object1.MyMethod2(1, 2.3);//ok
            object1.MyMethod2(2.3, 1);//ok
            MyClass<int, int> object2 = new MyClass<int, int>();
            // Ambiguous call
            object2.MyMethod(1, 2); // error
            Console.ReadKey();
        }
    }
}
```

## 输出

同样，您会得到下面的编译时错误。

```cs
CS0121 The call is ambiguous between the following methods or properties: 'MyClass<T, U>.MyMethod(T, U)' and 'MyClass<T, U>.MyMethod(U, T)'
```

您可以注释掉这个不明确的调用，如下所示，然后编译并运行程序。

```cs
//object2.MyMethod(1, 2);//error
```

这一次，您将获得以下输出。

```cs
***Method overloading demo.***

Inside MyMethod(T param1, U param2)
Inside MyMethod2(int a, double b).
MyMethod2(double b, int a) is called here.
```

## 自引用泛型类型

有时你可能需要比较一个类的两个实例。在这种情况下，你有两个选择。

*   使用内置结构。

*   自己写比较法。

当您对使用内置构造感兴趣时，您有多种选择。例如，您可以使用`IComparable<T>`的`CompareTo`方法或`IEquatable<T>`的`Equals`方法。你可能会注意到在 C# 中也有一个非泛型的`IComparable`。

以下是来自 Visual Studio 的关于`CompareTo`的信息。

```cs
//
// Summary:
//     Compares the current instance with another object of the same //     type and returns an integer that indicates whether the current instance //     precedes, follows, or occurs in the same position in the sort //     order as the other object.
//
// Parameters:
//   other:
//     An object to compare with this instance.
//
// Returns:
//     A value that indicates the relative order of the objects being //     compared. The return value has these meanings: Value Meaning Less //     than zero This instance precedes other in the sort order. Zero //     This instance occurs in the same position in the sort order as other. //     Greater than zero This instance follows other in the sort order.
   int CompareTo([AllowNull] T other);
```

以下是来自 Visual Studio 的关于`Equals`的信息。

```cs
//
// Summary:
//     Indicates whether the current object is equal to another object of//     the same type.
//
// Parameters:
//   other:
//     An object to compare with this object.
//
// Returns:
//     true if the current object is equal to the other parameter; //     otherwise, false.
    bool Equals([AllowNull] T other);
```

如果您的类实现了这些接口中的任何一个，您可以使用这些方法并根据需要重写它们。这些接口在`System`名称空间中可用，它们由内置类型实现，如`int`、`double`、`and string`。

然而，在许多情况下，您可能想要编写自己的比较方法。我在演示 14 中这样做了。

当类型关闭类型参数时，它可以将自己命名为具体类型。

### 演示 14

在这个演示中，`Employee`类实现了`IIdenticalEmployee<T>`，它有一个名为`CheckEqualityWith`的抽象方法。让我们假设在您的`Employee`类中，您有员工 id 和部门名称。一旦我实例化了来自`Employee`类的对象，我的任务就是比较这些对象。

为了便于比较，我简单地检查了两个雇员的`deptName`和`employeeID`是否相同。如果匹配，则员工是相同的。(使用单词`同`，我指的只是这些对象的内容，而不是对堆的引用。)

这就是比较法。

```cs
public string CheckEqualityWith(Employee obj)
{
    if (obj == null)
    {
        return "Cannot Compare with a Null Object";
    }
    else
    {
       if (this.deptName == obj.deptName && this.employeeID == obj.employeeID)
       {
           return "Same Employee.";
       }
       else
       {
           return "Different Employees.";
       }
   }
}
```

现在查看完整的实现和输出。

# 自引用泛型类型演示

```cs
using System;

namespace SelfReferencingGenericTypeDemo
{
    interface IIdenticalEmployee<T>
    {
        string CheckEqualityWith(T obj);
    }
    class Employee : IIdenticalEmployee<Employee>
    {
           string deptName;
           int employeeID;
           public Employee(string deptName, int employeeId)
           {
               this.deptName = deptName;
               this.employeeID = employeeId;
           }
           public string CheckEqualityWith(Employee obj)
           {
               if (obj == null)
               {
                   return "Cannot Compare with a null Object";
               }
               else
               {
                   if (this.deptName == obj.deptName && this.employeeID == obj.employeeID)
                   {
                       return "Same Employee.";
                   }
                   else
                   {
                       return "Different Employees.";
                   }
               }
           }
   }
   class Program
   {
        static void Main(string[] args)
        {
            Console.WriteLine("**Self-referencing generic type demo.***\n");
            Console.WriteLine("***We are checking whether two employee objects are same or different.***");
            Console.WriteLine();
            Employee emp1 = new Employee("Chemistry", 1);
            Employee emp2 = new Employee("Maths", 2);
            Employee emp3 = new Employee("Comp. Sc.", 1);
            Employee emp4 = new Employee("Maths", 2);
            Employee emp5 = null;
            Console.WriteLine("Comparing emp1 and emp3 :{0}", emp1.CheckEqualityWith(emp3));
            Console.WriteLine("Comparing emp2 and emp4 :{0}", emp2.CheckEqualityWith(emp4));
            Console.WriteLine("Comparing emp2 and emp5 :{0}", emp2.CheckEqualityWith(emp5));
            Console.ReadKey();
        }
    }
}
```

### 输出

```cs
`Self-referencing generic type demo.`
`We are checking whether two employee objects are same or different.`

Comparing `emp1` and `emp3` :Different Employees.
Comparing `emp2` and `emp4` :Same Employee.
Comparing `emp2` and `emp5` :Cannot Compare with a null Object
```

### 分析

此示例向您展示了当类型关闭类型参数时，它可以将自己命名为具体类型。它演示了如何使用一个`自引用泛型类型`。同样，在这个例子中，我使用了“这个词”，我指的只是对象的内容，而不是对堆的引用。

## 问答环节

**4.18 你能总结一下泛型的关键用法吗？**

您可以促进类型安全，而不必创建大量非常相似的类型，尤其是仅在它们使用的类型上有所不同的类型。因此，您可以避免运行时错误，并降低装箱和拆箱的成本。

**4.19 静态变量如何在泛型编程环境中工作？**

静态数据对于每个封闭类型都是唯一的。考虑下面的程序和输出供您参考。

## 示范 15

在本演示中，让我们关注 `count` 变量，看看当用不同类型实例化 `MyGenericClass<T>` 泛型类时，它是如何递增的。

```cs
using System;

namespace TestingStaticData
{
    class MyGenericClass<T>
    {
        public static int count;
        public void IncrementMe()
        {
            Console.WriteLine($"Incremented value is : {++count}");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Testing static in the context of generic programming.***");
            MyGenericClass<int> intOb = new MyGenericClass<int>();
            Console.WriteLine("\nUsing intOb now.");
            intOb.IncrementMe();//1
            intOb.IncrementMe();//2
            intOb.IncrementMe();//3

            Console.WriteLine("\nUsing strOb now.");
            MyGenericClass<string> strOb = new MyGenericClass<string>();
            strOb.IncrementMe();//1
            strOb.IncrementMe();//2

            Console.WriteLine("\nUsing doubleOb now.");
            MyGenericClass<double> doubleOb = new MyGenericClass<double>();
            doubleOb.IncrementMe();//1
            doubleOb.IncrementMe();//2

            MyGenericClass<int> intOb2 = new MyGenericClass<int>();
            Console.WriteLine("\nUsing intOb2 now.");
            intOb2.IncrementMe();//4
            intOb2.IncrementMe();//5

            Console.ReadKey();
        }
    }
}
```

### 输出

这是输出。

```markdown
## 问答环节

4.20 使用泛型有什么重要的限制？

以下是一些需要注意的重要限制。

*   静态数据对于每个封闭类型是唯一的，但是对于不同的构造类型来说*不是*。

*   不能在泛型方法中使用外部修饰符。因此，下面的代码段

    ```cs
    using System;
    using System.Runtime.InteropServices;
    class GenericClassDemo2<T>
    {
        [DllImport("avifil32.dll")] // error in generic method
        private static extern void AVIFileInit();
    }
    ```

    会引发以下编译时错误：
    `Error CS7042  The DllImport attribute cannot be applied to a method that is generic or contained in a generic type.`

*   不能将指针类型用作类型参数。因此，下面代码段

    ```cs
    class GenericClassDemo2<T>
    {
        static unsafe void ShowMe()
        {
            int a = 10; // ok
            int* p; // ok
            p = &a; // ok

            T* myVar; // error
        }
    }
    ```

    中的最后一行引发了下面的编译时错误：
    `Error CS0208  Cannot take the address of, get the size of, or declare a pointer to a managed type ('T')`

*   在问答环节问题 4.9 中，你看到了如果你有多个约束，`new()`约束必须放在最后。

## 最后的话

我希望这一章能够揭开泛型编程的关键特性。起初，泛型语法可能看起来有点令人不知所措，但是实践和重复使用这些概念将帮助您掌握它们，并且您将能够使用 C# 开发出高质量的软件。

现在让我们跳到下一章，在那里你将学习线程编程。

## 摘要

本章讨论了以下关键问题。

*   什么是泛型程序？为什么它很重要？

*   泛型编程比非泛型编程有什么优势？

*   为什么 `default` 关键字在泛型的上下文中有用？如何在我的程序中使用它？

*   如何在程序中使用内置委托——函数、动作和谓词？

*   在泛型编程中如何施加约束？

*   如何对泛型委托和接口使用协变和逆变？

*   如何重载泛型方法？你为什么要小心呢？

*   如何重写泛型方法？

*   如何使用自引用泛型类型？

*   静态变量在泛型程序中是如何表现的？

*   泛型的一些关键限制是什么？
```