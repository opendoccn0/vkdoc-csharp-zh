# 一、委托

在包括 C# 在内的许多编程语言中，委托的概念是一个非常强大的功能。我相信，讨论 C# 高级编程离不开委托。在这一章中，你将学习委托以及为什么委托是必不可少的。

让我们回忆一下类和对象的基本原理。为了创建一个对象——比方说，`obA`从一个类 A 中，你可以写一些像下面这样的东西。

```cs
A obA=new A();
```

在这里，对象引用`obA`指向 a 的一个对象，与此类似，委托也是引用类型，但关键区别在于它们指向方法。简单地说，委托是一个知道如何调用方法的对象。委托是从`System.Delegate`类派生的。

让我们从另一个角度来看。你知道变量是什么，它是如何表现的。你已经看到可以放不同的布尔值`(true/false`)、字符串(或、字)、数字(整数、双精度等。)在各自类型的变量中。但是当你使用委托的时候，你可以把一个方法赋给一个变量并传递它。

简而言之，通过使用委托，您可以像对待对象一样对待您的方法。因此，您可以将委托存储在变量中，将其作为方法参数传递，并从方法中返回。

委托的使用有助于促进类型安全。(从广义上讲，术语类型安全只是告诉你，如果一种类型与另一种类型不兼容，你就不能将它们赋值给另一种类型。类型安全检查可以在编译时和运行时出现)。这就是为什么委托经常被称为类型安全函数指针的原因。

在演示 1 中，一个名为 `Sum` 的方法接受两个 integer (`int`)参数并返回一个整数，如下所示。

```cs
public static int Sum(int a, int b)
{
    return a + b;
}
```

在这种情况下，您可以声明一个委托来指向 `Sum` 方法，如下所示。

```cs
DelegateWithTwoIntParameterReturnInt delOb = new DelegateWithTwoIntParameterReturnInt (Sum);
```

但在此之前，您需要定义`DelegateWithTwoIntParameterReturnInt`委托，它必须具有相同的签名，如下所示。

```cs
delegate int DelegateWithTwoIntParameterReturnInt(int x, int y);
```

`Sum` 方法和`DelegateWithTwoIntParameterReturnInt`委托的返回类型、参数以及它们对应的顺序是相同的。为了可读性更好，我为我的委托选择了一个长名字。您可以随时选择自己的委托姓名。

首先要明白的重要一点是，一旦有了`DelegateWithTwoIntParameterReturnInt`，就可以用它来跟踪任何一个以两个整数为输入参数，返回一个整数的方法；例如，计算两个整数的和、两个整数的差、两个整数的乘法、两个整数的除法等等。

**要点回顾**

*   委托实例包含方法的细节，而不是数据。

*   对于匹配委托签名的方法，可以使用委托。例如，顾名思义，`DelegateWithTwoIntParameterReturnInt`兼容任何接受两个 `int` 参数并返回一个 `int` 的方法。

*   当您使用委托来调用方法时，在较高的层次上，整个过程可以分为两个部分。在第一部分，您(调用方)调用委托，在第二部分，委托调用您的目标方法。这种机制将调用方从目标方法中分离出来。

## 定义

委托是从`System.Delegate`派生的引用类型，它的实例用于调用具有匹配签名和返回类型的方法。在这一章的后面，你将了解到差异，你将发现在这个上下文中，单词*兼容*比单词*匹配*更合适。我在努力让事情尽可能简单。

*delegate* 一词的字典含义是“委托或代理人”C# 编程中的委托表示具有匹配签名的方法。这是委托声明的一般形式。

```cs
<modifier> delegate <return type> (parameter list);
```

以下是委托声明的示例。

```cs
delegate void DelegateWithNoParameter();
public delegate int MyDelegateWithOneIntParameter(int i);
public delegate double MakeTotal(double firstNo, double secondNo);
delegate int DelegateWithTwoIntParameterReturnInt(int x, int y);
```

您可能会注意到，这些方法类似于没有主体的方法。但是，当编译器看到关键字`delegate`时，它知道您使用的是从`System.Delegate`派生的类型。

从委托开始，在下面的例子中，我向您展示了两种情况。第一种情况对你来说很熟悉。您只需调用一个方法，而无需使用委托。在第二种情况下，您使用委托来调用方法。

### 演示 1

在本演示中，请注意以下代码段。

```cs
// Creating a delegate instance
// DelegateWithTwoIntParameterReturnInt delOb = new DelegateWithTwoIntParameterReturnInt(Sum);
// Or, simply write as follows:
DelegateWithTwoIntParameterReturnInt delOb = Sum;
```

我保留了注释，说明我在创建委托实例时使用了简写形式。你可以使用任何一个。

当您使用`delOb(25,75)`而不是`delOb.Invoke(25,75)`时，您也可以使代码长度更短。这也是为什么我还保留了下面的评论。

```cs
// delOb(25,75) is shorthand for delOb.Invoke(25,75)
```

当您使用缩写形式时(即，您将方法名分配给委托实例，而不使用 new 运算符或显式调用委托的构造函数)，您使用的是一种称为方法组转换的功能。从 2.0 版开始就允许这种形式。

现在让我们来看看完整的示例以及相应的输出和分析。

# 委托示例 1

```cs
using System;

namespace DelegateExample1
{
    delegate int DelegateWithTwoIntParameterReturnInt(int x, int y);

    class Program
    {
        public static int Sum(int a, int b)
        {
            return a + b;
        }

        static void Main(string[] args)
        {
            Console.WriteLine("***A simple delegate demo.***");
            Console.WriteLine("\n Calling Sum(..) method without using a delegate:");
            Console.WriteLine("Sum of 10 and 20 is : {0}", Sum(10, 20));

            //Creating a delegate instance
            //DelegateWithTwoIntParameterReturnInt delOb = new DelegateWithTwoIntParameterReturnInt(Sum);
            //Or,simply write as follows:
            DelegateWithTwoIntParameterReturnInt delOb = Sum;
            Console.WriteLine("\nCalling Sum(..) method using a delegate.");
            int total = delOb(10, 20);
         Console.WriteLine("Sum of 10 and 20 is: {0}", total);

         /* Alternative way to calculate the aggregate of the numbers.*/
         //delOb(25,75) is shorthand for delOb.Invoke(25,75)
         Console.WriteLine("\nUsing Invoke() method on delegate instance, calculating sum of 25 and 75.");
         total = delOb.Invoke(25,75);
         Console.WriteLine("Sum of 25 and 75 is: {0}", total);
         Console.ReadKey();
        }
    }
}
```

### 输出

以下是运行该程序的输出。

```cs
***A simple delegate demo.***

Calling Sum(..) method without using a delegate:
Sum of 10 and 20 is : 30

Calling Sum(..) method using a delegate.
Sum of 10 and 20 is: 30

Using Invoke() method on delegate instance, calculating sum of 25 and 75.
Sum of 25 and 75 is: 100
```

### 分析

让我们仔细看看代码。为了更容易理解，图 1-1 展示了 IL 代码的部分截图。 <sup>1</sup>

![img/494901_1_En_1_Fig1_HTML.jpg](img/494901_1_En_1_Fig1_HTML.jpg)

图 1-1

委托示例 1 的 IL 代码的部分屏幕截图

注意，当你创建一个委托时，C# 编译器把它变成一个从`MulticastDelegate`扩展的类。让我们再深入一层。如果你看到了`MulticastDelegate`的实现，你会发现它是从`System.Delegate`类派生出来的。供大家参考，图 1-2 呈现了来自 Visual Studio 2019 的部分截图。

![img/494901_1_En_1_Fig2_HTML.jpg](img/494901_1_En_1_Fig2_HTML.jpg)

图 1-2

Visual Studio IDE 2019 中 `MulticastDelegate` 类的部分屏幕截图

图 1-3 显示了演示 1 中`Main`方法的 IL 代码。

![img/494901_1_En_1_Fig3_HTML.jpg](img/494901_1_En_1_Fig3_HTML.jpg)

图 1-3

先前演示中的`Main`方法的 IL 代码的部分屏幕截图

在图 1-3 中，箭头指向的那一行表示`delOb(10,20)`是`delOb.Invoke(10,20)`的语法快捷方式。

### 要点回顾

*   .NET 框架定义了`Delegate`和`MulticastDelegate`类。当你创建一个委托时，C# 编译器生成一个从`MulticastDelegate`派生的类，后者从`Delegate`类派生。

*   只有 C# 编译器可以创建从`Delegate`类或`MulticastDelegate`类派生的类，但你不能这么做。换句话说，这些委托类型是隐式密封的。如果你写类似下面的代码，将会得到编译时错误。

    ```cs
    class MyClass : Delegate { }
    ```

    或者，

    ```cs
    class MyClass : MulticastDelegate { }
    ```

*   在演示中，您看到了`delOb(10,20)`是`delOb.Invoke(10,20)`的语法快捷方式。因此，在实际编程中，最好在调用操作之前进行空检查。

*   委托方法也被称为*可调用实体*。

### 问答环节

**1.1 在演示 1 中，您在 `Program` 类之外定义了委托。这是强制性的吗？**

不。因为它是一个类类型，你可以在类内部，类外部，或者在名字空间的开始定义它。

**1.2 你说只有 C# 编译器可以创建从 `Delegate` 类或者 `MulticastDelegate` 类派生的类，但是你不能这么做。你的意思是这些委托类型是隐式密封的吗？**

是的。

**1.3 委托的使用仅限于静态方法吗？**

您可以使用委托引用静态和非静态方法。委托不关心调用该方法的对象类型。所以，对于这个委托

```cs
delegate int MyDelegate(int aNumber);
```

它可以引用实例方法。

```cs
public int Factorial(int i)
{
    // method body
}
```

也可以引用下面的静态方法。

```cs
public static int MyStaticMethod(int a)
{
    // method body
}
```

但是当您在委托的上下文中使用静态方法或非静态方法时，有一些重要的区别。您将很快看到关于这一点的案例研究。

## 比较静态方法和实例方法

我已经说过，您可以将静态方法和实例方法分配给委托对象。为了演示这一点，我修改了演示 1。我添加了一个新类`OutsideProgram`，并在其中放置了一个名为`CalculateSum`的实例方法。我已经将静态方法`Sum`和实例方法`CalculateSum`分配给委托实例`delOb`，并分析了每种情况。

在每种情况下，您都会看到以下代码行。

```cs
Console.WriteLine("delOb.Target={0}", delOb.Target);
Console.WriteLine("delOb.Target==null? {0}", delOb.Target == null);
Console.WriteLine("delOb.Method={0}",delOb.Method);
```

这些代码行的输出表明，当您将非静态方法分配给委托对象时，该对象不仅维护对该方法的引用，还维护对该方法所属的实例的引用。

委托类中的`Target`属性可用于验证这一点。这就是为什么在这个上下文中比较静态方法和实例方法时，您可能会注意到前两行的输出不同。为了便于参考，我向您展示了 Visual Studio 中对`Target`属性的描述，如下所示。

```cs
// Summary:
// Gets the class instance on which the current delegate invokes //the instance method.
//
// Returns:
//The object on which the current delegate invokes the instance //method, if the delegate represents an instance method; null //if the delegate represents a static method.
[NullableAttribute(2)]
public object? Target { get; }
```

这个来自 Visual Studio 的描述还说，如果你给委托对象`delOb`分配一个静态方法，那么`delOb.Target`将包含`null`。

### 演示 2

```cs
using System;

namespace DelegateExample2
{
    delegate int DelegateWithTwoIntParameterReturnInt(int x, int y);

    class Program
    {
        public static int Sum(int a, int b)
        {
            return a + b;
        }

        static void Main(string[] args)
        {
            Console.WriteLine("***Comparing the behavior of a static method and  instance method when assign them to a delegate instance.***");
            Console.WriteLine("Assigning a static method to a delegate object.");
            //Assigning a static method to a delegate object.
            DelegateWithTwoIntParameterReturnInt delOb = Sum;
            Console.WriteLine("Calling Sum(..) method of Program Class using a delegate.");
            int total = delOb(10, 20);
            Console.WriteLine("Sum of 10 and 20 is: {0}", total);
            Console.WriteLine("delOb.Target={0}", delOb.Target);
            Console.WriteLine("delOb.Target==null? {0}", delOb.Target == null);//True
            Console.WriteLine("delOb.Method={0}", delOb.Method);

            OutSideProgram outsideOb = new OutSideProgram();
            Console.WriteLine("\nAssigning an instance method to a delegate object.");
            //Assigning an instance method to a delegate object.
            delOb = outsideOb.CalculateSum;
            Console.WriteLine("Calling CalculateSum(..) method of OutsideProgram class using a delegate.");
            total = delOb(50, 70);
            Console.WriteLine("Sum of 50 and 70 is: {0}", total);
            Console.WriteLine("delOb.Target={0}", delOb.Target);//delOb.Target=DelegateEx1.OutSideProgramClass
            Console.WriteLine("delOb.Target==null? {0}", delOb.Target == null);//False
            Console.WriteLine("delOb.Method={0}", delOb.Method);
            Console.ReadKey();
        }
    }
    class OutSideProgram
    {
        public int CalculateSum(int x, int y)
        {
            return x + y;
        }

    }
}
```

#### 输出

这是输出。我加粗了几行以引起你的注意。

```cs
***Comparing the behavior of a static method and  instance method when assign them to a delegate instance.***
Assigning a static method to a delegate object.
Calling Sum(..) method of Program Class using a delegate.
Sum of 10 and 20 is: 30
delOb.Target=
delOb.Target==null? True
delOb.Method=Int32 Sum(Int32, Int32)

Assigning an instance method to a delegate object.
Calling CalculateSum(..) method of OutsideProgram class using a delegate.
Sum of 50 and 70 is: 120
delOb.Target=DelegateExample2.OutSideProgram
delOb.Target==null? False
delOb.Method=Int32 CalculateSum(Int32, Int32)
```

## 使用多播代理

通过使用委托实例，可以引用多个目标方法。您可以通过使用`+=`操作符来实现这一点。当一个委托用于封装一个匹配签名的多个方法时，它就是一个*组播委托*。这些委托是`System.MulticastDelegate`的子类型，?? 是`System.Delegate`的子类。

在下面的示例中，您以三个方法为目标。为了演示一般情况，我将静态和实例方法结合到委托对象中。使用了以下带有支持性注释的代码段。

```cs
// Target a static method
MultiDelegate multiDel = MethodOne;
// Target another static method
multiDel += MethodTwo;
// Target an instance method
multiDel += new OutsideProgram().MethodThree;
```

在这种情况下，按照您在调用链中添加委托的顺序调用委托。当您调用`multiDel()`时，这三个方法都会被调用。

Points to Remember

*   下面两行代码在功能上是等效的。

    ```cs
    multiDel += MethodTwo;
    //Same as the following line
    multiDel = multiDel+MethodTwo;
    ```

*   当您使用多播委托时，委托按照您在调用链中添加它们的顺序被调用。

您可以通过使用`+=`操作符来增加方法链。类似地，您可以通过使用`-=`操作符来减少链。为了演示这一点，在下面的例子中我第二次调用`multiDel()`之前，我使用下面的代码行从链中删除了`MethodTwo`。

```cs
multiDel -= MethodTwo;
```

现在来看下面的例子，它展示了使用多播委托的完整演示。

### 演示 3

## 演示 3

```cs
using System;

namespace MulticastDelegateExample1
{
    delegate void MultiDelegate();
    class Program
    {
        public static void MethodOne()
        {
            Console.WriteLine("A static method of Program class- MethodOne() executed.");
        }
        public static void MethodTwo()
        {
            Console.WriteLine("A static method of Program class- MethodTwo() executed.");
        }
        static void Main(string[] args)
        {
            Console.WriteLine("***Example of a Multicast Delegate.***");
            // Target a static method
            MultiDelegate multiDel = MethodOne;
            // Target another static method
            multiDel += MethodTwo;
            //Target an instance method
            multiDel += new OutsideProgram().MethodThree;
            multiDel();
            //Reducing the delegate chain
            Console.WriteLine("\nReducing the length of delegate chain by discarding MethodTwo now.");
            multiDel -= MethodTwo;
            //The following invocation will call MethodOne and MethodThree now.
            multiDel();
            Console.ReadKey();
        }
    }
    class OutsideProgram
    {
        public void MethodThree()
        {
            Console.WriteLine("An instance method of OutsideProgram class is executed.");
        }
    }
}
```

## 输出

以下是运行该程序的输出。

```cs
***Example of a Multicast Delegate.***
A static method of Program class- MethodOne() executed.
A static method of Program class- MethodTwo() executed.
An instance method of OutsideProgram class is executed.

Reducing the length of delegate chain by discarding MethodTwo now.
A static method of Program class- MethodOne() executed.
An instance method of OutsideProgram class is executed.
```

## 分析

在演示 3 中，您看到了目标方法具有 `void` 返回类型。这是因为多播委托通常用于具有 `void` 返回类型的方法。

## 问答环节

**1.4 你说过多播委托经常用于具有 `void` 返回类型的方法。这是什么原因呢？**

多播委托以调用列表中的多个方法为目标。但是，单个方法或委托调用只能返回单个值。如果在多播委托调用中使用多个具有非 `void` 返回类型的方法，您将从调用列表中的最后一个方法获得返回值。尽管也调用了其他方法，但这些值都被丢弃了。下面的例子让你对此有一个更清晰的了解。

## 演示 4

```cs
using System;

namespace MulticastDelegateExample2
{
    delegate int MultiDelegate();
    class Program
    {
        public static int MethodOne()
        {
            Console.WriteLine("A static method of Program class- MethodOne() executed.");
            return 1;
        }
        public static int MethodTwo()
        {
            Console.WriteLine("A static method of Program class- MethodTwo() executed.");
            return 2;
        }
        public static int MethodThree()
        {
            Console.WriteLine("A static method of Program class- MethodThree() executed.");
            return 3;
        }
        static void Main(string[] args)
        {
            Console.WriteLine("***A case study with a multicast delegate when we target non-void methods.***");
            // Target MethodOne
            MultiDelegate multiDel = MethodOne;
            // Target MethodTwo
            multiDel += MethodTwo;
            // Target MethodThree
            multiDel += MethodThree;
            int finalValue = multiDel();
            Console.WriteLine("The final value is {0}", finalValue);
            Console.ReadKey();
        }
    }
}
```

## 输出

以下是运行该程序的输出。

```cs
***A case study with a multicast delegate when we target non-void methods.***
A static method of Program class- MethodOne() executed.
A static method of Program class- MethodTwo() executed.
A static method of Program class- MethodThree() executed.
The final value is 3
```

## 分析

调用列表中的三个方法(`MethodOne()`、`MethodTwo()`和`MethodThree()`)被调用，但最终返回值是 3，它来自`MethodThree`。

## 问答环节

我知道多播委托对于具有非 `void` 返回类型的方法没有用，因为中间返回值被丢弃了。但是我相信没有什么能阻止我储存这些价值观并以不同的方式使用它们。这是正确的吗？

绝对的。你总是可以收集那些价值，并随心所欲地使用它们；但很少有人做到。此外，在撰写本文时，C# 语言规范中还没有这方面的语法捷径。因此，如果对具有非 `void` 返回类型的方法使用多播委托，中间返回值将会丢失，这通常被认为是功能损失。

此外，您需要特别注意异常处理。如果调用列表中的方法抛出异常，其他方法将没有机会处理它。

你能提供一个例子来说明当我使用多播委托时，为什么异常处理是一个问题吗？

让我们将演示 3 中的`MethodOne()`修改如下。

```markdown
## 演示 5

```cs
public static void MethodOne()
{
    Console.WriteLine("A static method of Program class- MethodOne() executed.");
    // For Q&A 1.6
    // Let's say, some code causes an exception
    // like the following
    int a = 10, b = 0,c;
    c = a / b;
    Console.WriteLine("c={0}",c);
}
```

现在再次执行程序。这一次，您将得到下面的异常，结果，调用列表中的下一个方法将不会执行。这就是`MethodTwo()`不会运行的原因；它没有机会处理异常。图 1-4 是来自 Visual Studio 的运行时截图。

![img/494901_1_En_1_Fig4_HTML.jpg](img/494901_1_En_1_Fig4_HTML.jpg)

图 1-4 Visual Studio IDE 中的运行时错误屏幕截图

### 1.7 在演示 1 中，您使用了以下代码行:

```cs
DelegateWithTwoIntParameterReturnInt delOb = Sum;
```

现在我很担心。如果我重载 `Sum` 方法会发生什么？

没关系。委托的作用类似于类型安全的函数指针，因为它们可以准确地跟踪完整的方法签名(例如，参数的数量、参数的类型、方法的返回类型)。

当您使用委托并具有重载方法时，编译器可以为您绑定正确的方法。为了研究这个问题，考虑下面的例子，其中的`Sum`方法是重载的(我使用了静态方法，但是您也可以使用实例方法)。`Sum` 方法有两个重载版本。一种情况下，`Sum`方法接受两个 `int` 参数，另一种情况下，接受三个 `int` 参数；但是`DelegateWithTwoIntParameterReturnInt`可以适当地绑定预定的方法。

```cs
using System;

namespace CaseStudyWithOverloadedMethods
{
    delegate int DelegateWithTwoIntParameterReturnInt(int x, int y);
    class Program
    {
        public static int Sum(int a, int b)
        {
            return a + b;
        }
        public static int Sum(int a, int b, int c)
        {
            return a + b + c;
        }
        static void Main(string[] args)
        {
            Console.WriteLine("***A case study with overloaded methods.***");
            DelegateWithTwoIntParameterReturnInt delOb = Sum;
            Console.WriteLine("\nCalling Sum(..) method using a delegate.");
            int total = delOb(10, 20);
            Console.WriteLine("Sum of 10 and 20 is: {0}", total);
            Console.ReadKey();
        }
    }
}
```

#### 输出

运行这个程序时，您会得到以下输出。

```cs
***A case study with overloaded methods.***

Calling Sum(..) method using a delegate.
Sum of 10 and 20 is: 30
```

#### 分析

需要注意的是，如果没有正确的重载版本，就会出现编译时错误。例如，如果您注释掉预期的方法，如下所示，

```cs
//public static int Sum(int a, int b)
//{
//    return a + b;
//}
```

您将得到以下编译错误:

```cs
No Overload for 'Sum' matches delegate 'DelegateWithTwoIntParameterReturnInt'
```

图 1-5 是来自 Visual Studio IDE 的部分截图。

![img/494901_1_En_1_Fig5_HTML.jpg](img/494901_1_En_1_Fig5_HTML.jpg)

图 1-5 Visual Studio IDE 中的编译时错误屏幕截图

## 问答环节

### 1.8 如何常用委托？

您会看到在事件处理和回调方法中使用委托(尤其是在异步编程中)。我将在本书后面的章节中讨论这一点。

### 1.9 我可以使用委托来指向构造函数吗？

不会。但是通过编程，您可以实现类似的效果。例如，考虑演示 2。让我们为`OutsideProgram`类提供一个公共构造函数。经过这样的修改，看起来是这样的。

```cs
class OutSideProgram
{
    //For Q&A 1.9
    public OutSideProgram()
    {
        Console.WriteLine("\nOutSideProgram constructor is called.");
    }
    public int CalculateSum(int x, int y)
    {
        return x + y;
    }
}
```

让我们定义一个委托，如下所示。

```cs
delegate OutSideProgram ConsGenerator();
```

现在，在 `Main` 中，你可以写下面几行(我在这里用了一个 lambda 表达式。你将在第三章中学习 lambda 表达式。

```cs
// For Q&A 1.9
ConsGenerator consGenerator =() =>
{
    return new OutSideProgram();
};
consGenerator();
```

如果您现在执行程序，您将在输出中看到消息“OutSideProgram 构造函数被调用”。简而言之，你可以使用一个方法来模仿构造函数的行为。我在那里使用了 lambda 表达式，因为我还没有引入任何可以做同样事情的新方法。

### 1.10 我了解到在方法重载中，方法的返回类型并不重要，但是在委托的上下文中，它看起来很重要。这是正确的吗？

是的。这是需要记住的重要一点。

## 委托的差异

当实例化委托时，可以为它分配一个方法，该方法具有比最初指定的返回类型“更派生”的返回类型。这种支持在 C # 2.0 版及更高版本中可用。另一方面，逆变允许方法的参数类型比委托类型派生得少。总的来说，协方差和逆变称为方法组方差。

为了更好地理解，让我们从数学开始，从数学的角度来探讨重要的术语。让我们假设你有一个整数域。

对于情况 1，假设你有一个函数，*f*(*x*)=*x*+2(对于所有， *x* 属于整数)。如果 *x* ≤ *y* ，那么你也可以说*f*(*x*)≤*f*(*y*)对于所有 *x* 。投影(函数 *f* )保持大小的方向(我的意思是，在使用函数之前，如果左手边的部分小于(或大于)右手边的部分，在应用函数之后，同样会保持)。

对于情况 2，我们再考虑另一个函数:*f*(*x*)=–*x*(对于所有， *x* 属于整数)。在这种情况下，可以看到 10 ≤ 20 但 *f* (10) ≥ *f* (20)(自*f*(10)=–10，*f*(20)=–20 和–10>–20)。所以，投影是反方向的。

对于情况 3，我们来考虑以下函数，*f*(*x*)=*x***x*(对于所有， *x* 属于整数)。在这种情况下，可以看到–1≤0 和*f*(–1)>*f*(0)。另一方面，1 < 2 和*f*(1)<*f*(2)。投影(功能 *f* )既不保持尺寸方向，也不反转尺寸方向。

在情况 1 中，函数 *f* 是协变的；在情况 2 中，函数 *f* 是逆变的；而在情况 3 中，函数 *f* 是不变的。

在 C# 编程中，可以用匹配的签名将方法分配给委托。但是可能有这样的情况，当你的方法的返回类型与委托的返回类型不完全匹配，但是你发现这个方法的返回类型是委托的返回类型的派生类型。在这种情况下，协方差允许您将方法与委托相匹配。因此，简单地说，*协方差允许您匹配具有比委托*中定义的“原始返回类型”更“派生”的返回类型的方法。

逆变处理参数。它允许一个方法拥有一个比委托类型派生程度低的参数类型。
```

# Points to Remember

让我们记住以下几点。

*   **协方差**允许你在需要父类型的地方传递一个派生类型；对于委托，您可以将这个概念应用于返回类型。

*   **Contravariance** 允许你使用比最初指定的更通用(更少派生)的类型。使用委托，可以将带有基类参数的方法分配给期望获取派生类参数的委托。

*   **不变性**允许你只使用最初指定的类型。它既不是协变的也不是逆变的。

协方差和逆变统称为*方差*。

协方差的概念从 C#1.0 开始就支持数组。你可以这样写:

```cs
Console.WriteLine("***Covariance in arrays(C#1.0 onwards)***");
// It is not type safe
object[] myObjArray = new string[5];
// Following line will cause run-time error
myObjArray[0] = 10;
```

但是这段代码将导致运行时错误，输出如下内容。

```cs
System.ArrayTypeMismatchException: 'Attempted to access an element as a type incompatible with the array.'
```

## 委托中的协方差

从 2.0 版开始，委托就支持协变和逆变。对泛型类型参数、泛型接口和泛型委托的支持始于 C# 4.0。我还没有讨论泛型类型。本节讨论非泛型委托，从协方差开始。在接下来的例子中，`Bus`类派生自`Vehicle`类。所以，你很容易理解我用`Vehicle`作为基础类型，用`Bus`作为派生类型。

### 演示 6

```cs
using System;

namespace CovarianceWithNonGenericDelegate
{
    class Vehicle
    {
        public Vehicle CreateVehicle()
        {
            Vehicle myVehicle = new Vehicle();
            Console.WriteLine(" Inside Vehicle.CreateVehicle, a vehicle object is created.");
            return myVehicle;
        }
    }
    class Bus : Vehicle
    {
        public Bus CreateBus()
        {
            Bus myBus = new Bus();
            Console.WriteLine(" Inside Bus.CreateBus, a bus object is created.");
            return myBus;
        }
    }

    class Program
    {
        public delegate Vehicle VehicleDelegate();
        static void Main(string[] args)
        {
            Vehicle vehicleOb = new Vehicle();
            Bus busOb = new Bus();
            Console.WriteLine("***Testing covariance with delegates. It is allowed C# 2.0 onwards.***\n");
            // Normal case:
            /* VehicleDelegate is expecting a method with return type Vehicle.*/
            VehicleDelegate vehicleDelegate1 = vehicleOb.CreateVehicle;
            vehicleDelegate1();
            /* VehicleDelegate is expecting a method with return type Vehicle(i.e. a basetype) but you're assigning a method with return type Bus( a derived type) Covariance allows this kind of assignment.*/
            VehicleDelegate vehicleDelegate2 = busOb.CreateBus;
            vehicleDelegate2();
            Console.ReadKey();
        }
    }
}
```

#### 输出

以下是运行该程序的输出。

```cs
***Testing covariance with delegates. It is allowed C# 2.0 onwards.***

 Inside Vehicle.CreateVehicle, a vehicle object is created.
 Inside Bus.CreateBus, a bus object is created.
```

#### 分析

请注意这一行代码以及前面程序中的支持注释。

```cs
/* VehicleDelegate is expecting a method with return type
Vehicle(i.e. a basetype)but you're assigning a method with
return type Bus( a derived type)
Covariance allows this kind of assignment.*/
VehicleDelegate vehicleDelegate2 = busOb.CreateBus;
```

编译器没有抱怨这一行，因为协方差提供了这种灵活性。

## 委托的矛盾

逆变与参数有关。假设委托可以指向接受派生类型参数的方法。使用 contravariance，可以使用同一个委托指向接受基类型参数的方法。

### 演示 7

### 输出

以下是运行该程序的输出。

```cs
***Demonstration-7.Exploring Contravariance with non-generic delegates***
Bus.ShowBus is called.
myBus.GetHashCode() is: 58225482
Vehicle.ShowVehicle is called.
myVehicle.GetHashCode() is: 58225482
```

### 分析

您可以看到在前面的例子中，`BusDelegate`接受一个`Bus`类型参数。仍然使用 contravariance，当实例化一个`BusDelegate`对象时，可以指向一个接受`Vehicle`类型参数的方法。因此，逆变允许以下类型的赋值。

```cs
BusDelegate anotherBusDelegate = myVehicle.ShowVehicle;
```

在这两种情况下，我将同一个对象传递给了两个委托对象。因此，您会在输出中看到相同的哈希代码。本例中保留了支持性注释，以帮助您理解。

### 问答环节

**1.11 您使用了术语** `方法组方差`**。为什么叫方法组？**

MSDN 强调以下几点。

*   方法组，它是成员查找产生的一组重载方法。

*   方法组允许出现在 invocation _ expression(*I*n location expressions)、delegate _ creation _ expression(*d*elegate creation expressions)以及 is 运算符的左侧 *-* ，并且可以隐式转换为兼容的委托类型( *m* 方法组转换)。在任何其他上下文中，被分类为方法组的表达式会导致编译时错误。

使用重载方法的演示 5 案例研究包括以下代码行。

```cs
DelegateWithTwoIntParameterReturnInt delOb = Sum;
```

这里，`Sum`指的是一个方法组。当您使用这种语句时(即，方法参数没有括号)，组中的所有方法在相同的上下文中都可用，但是方法组转换可以创建调用预期方法的委托。但是在参数中包含括号的情况下，方法调用可以容易且明确地识别出来。

## 最后的话

您总是可以创建和使用自己的委托，但是在实际编程中，使用现成的构造可能有助于节省时间和精力。在这种情况下，`Func`、`Action`和`Predicate`委托非常有用。但是当你在本书后面学习高级主题时，你可以有效地使用它们；比如 `lambda` 表达式和泛型编程。让我们暂时跳过这个话题，跳到下一个话题:事件。

## 摘要

本章涵盖了以下关键问题。

*   什么是委托？

*   什么是多播代理？

*   什么时候应该使用多播委托？

*   当您用委托定位静态方法和实例方法时，如何区分这些方法？

*   如何使用委托实现协变和逆变？

*   委托通常是如何使用的？

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">Footnotes 1

你知道当我们编译。net 程序使用任何。Net 听话的语言像 C#，最初我们的源代码会被转换成一个中间代码，这就是所谓的 MSIL(微软中间语言)。这个 IL 代码由 CLR(公共语言运行时)解释。在程序执行时，这个 IL 代码将被转换成二进制可执行二进制代码或本机代码。

CLR 是一个框架层，它位于操作系统之上，处理。net 应用。程序必须通过 CLR，这样就不会与操作系统直接通信。

</aside>