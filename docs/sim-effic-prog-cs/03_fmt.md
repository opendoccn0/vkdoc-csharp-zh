# 三、明智地使用代码注释

注释帮助你理解别人的代码。他们可以描述程序逻辑。然而，专业程序员对注释非常挑剔。出于各种原因，他们不喜欢看到不必要的评论，我们将对此进行讨论。你可能同意也可能不同意所有这些观点。本章包含的不同案例研究可以帮助你决定是否在你的申请中加入评论。

## 概述

在程序中使用注释是标准的做法。C# 编译器会忽略这些注释，但是它们可以帮助其他人更好地理解您的代码。让我们考虑一个真实的场景。在一个软件组织中，一群人为客户开发软件。有可能若干年后，一个都没有了。这些成员要么进入了不同的团队，要么离开了组织。在这种情况下，有人需要维护软件并继续为客户修复错误。但是如果没有关于程序逻辑的提示或解释，理解代码是非常困难的。在这种情况下，注释很有用。

在 C# 中，您会看到以下类型的注释:

**Type-1:** 使用双正斜杠(`//`)的单行注释。下面是一段以单行注释开始的代码。

```cs
// Testing whether 2 is greater than 1
Console.WriteLine(2 > 1);
```

**Type-2:** 可以使用多行注释一次注释多行。您可以用它来注释掉一组语句。下面是一段以多行注释开始的代码。

```cs
/*
Now I use multi-line comments.
It spans multiple lines.
Here I multiply 2 with 3.
*/
Console.WriteLine(2 * 3);
```

这些是文档注释，是包含 XML 文本的特殊注释。有两种类型:它们要么以三个斜杠(`///`)开头，通常称为单行文档注释，要么是以一个斜杠和两个星号(`/**`)开头的分隔注释。下面是一段使用单行文档注释的代码。

```cs
/// <summary>
/// <para>This is a custom class.</para>
/// <br>There is no method inside it.</br>
/// </summary>
class MyClass
{

}
```

下面是一段使用不同形式的代码:

```cs
/**
 * <summary>
 * <para>This is another custom class.</para>
 * <br>It is also empty now.</br>
 * </summary>
 */
class MyAnotherClass
{

}
```

最终，目的是一样的:注释帮助其他人理解你为什么写一段代码。

## In a Nutshell

*   注释是简单的注释或一些文本。您可以将它们用于人类读者，而不是 C# 编译器。C# 编译器会忽略注释块中的文本。

*   在软件行业，许多技术评审员评审你的代码。注释有助于他们理解程序逻辑。

*   开发人员也可能在几个月后忘记这个逻辑。这些评论可以帮助他记住自己的逻辑。

## 初始程序

你知道当 C# 编译器看到一个注释时，它会忽略它。演示 1 是一个完整的程序，有许多不同的注释。编译并运行这个程序，以确保您看到预期的输出。

### 演示 1

在这个程序中，你计算一个矩形的面积。

```cs
using System;

namespace Demonstration1
{
    /// <summary>
    /// This is the Rectangle class
    /// </summary>
    class Rectangle
    {
        readonly double l; // length of the rectangle
        readonly double b; // breadth of the rectangle
        public Rectangle(double le, double br)
        {
            l = le;
            b = br;
        }
        // Measuring the area
        public double Area()
        {
            return l * b;
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Measuring the area of a rectangle.***");
            Rectangle r = new Rectangle(2.5, 10);
            double area = r.Area();
            Console.WriteLine($"The area of the rectangle is {area} square units.");
            Console.ReadKey();
        }
    }
}
```

### 输出

以下是输出:

```cs
***Measuring the area of a rectangle.***
The area of the rectangle is 25 square units.
```

### 分析

这个程序使用不同类型的注释来解释代码。这些对项目没有任何损害。现在的问题是:它们有必要吗？你会发现很多软件行业的人不喜欢评论。他们认为普通人不会阅读你的代码。一般来说，程序员或开发人员会阅读您的代码。因此，在程序中使用过多的注释是不必要的。此外，如果您不维护旧的注释，它们可能会产生误导。我个人的信念是，如果有必要，评论是好的。我不喜欢不必要的注释，如果我的代码足够有表现力，我喜欢删除它们。

## 更好的程序

你能在没有注释的情况下重写演示 1 中的程序吗？是的，你可以。你可以删除所有的评论。然后，您可以编译并运行程序，以确认您得到了相同的输出。但是问题是:当你这样做的时候，你的代码是可读的吗？一个人能轻易理解吗？让我们来看看演示 2。

### 演示 2

这是演示 1 的修改版本。有哪些变化？注意，我已经在`Rectangle`类中重命名了变量和 area 方法。这些新名字足够有表现力了。任何阅读这段代码的人都应该很清楚我的目标是什么。

```cs
using System;

namespace Demo1Modified
{
    class Rectangle
    {
        readonly double length;
        readonly double breadth;
        public Rectangle(double length, double breadth)
        {
            this.length = length;
            this.breadth = breadth;
        }

        public double RectangleArea()
        {
            return length * breadth;
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Measuring the area of a rectangle.***");
            Rectangle rectangleObject = new Rectangle(2.5, 10);
            double area = rectangleObject.RectangleArea();
            Console.WriteLine($"The area of the rectangle is {area} square units.");
            Console.ReadKey();
        }
    }
}
```

### 分析

这个演示很容易理解。有没有注意到这次我选择了变量名`length`和`breadth`？在演示 1 中，我分别使用了`l`(小写 L，不是 1)和`b,`。为了让其他人理解这段代码，我需要编写内联注释，比如`// length of the rectangle`或`// breadth of the rectangle`。类似地，当我选择方法名`RectangleArea(),`时，人们可以推测这个方法将要做什么。如果您要处理不同形状的区域，例如圆形、正方形或三角形，类似类型的方法名称会很有用。

## 使用 C# 的强大功能

有时你会看到在开始时看起来很有帮助的评论。考虑下面的类，它包含一个 TODO 注释，说明您将来不打算使用`SayHello()`方法。它还建议从下一个版本开始使用`SayHi()`。

```cs
class SimpleTodo
    {

    // TODO-We'll replace this method shortly.
    // Use SayHi() from the next release(Version-2.0).

        public void SayHello()
        {
            Console.WriteLine("Hello, Reader!");
        }

        public void SayHi()
        {
            Console.WriteLine("Hi, Reader!");
            Console.WriteLine("This is the latest method.");
        }
    }
```

这个 TODO 注释似乎很有用。现在来看一个使用这些方法的示例客户端代码:

```cs
class Program
{
 static void Main(string[] args)
  {
   Console.WriteLine("***TODO comments example.***");
   SimpleTodo simpleTodo = new SimpleTodo();
   simpleTodo.SayHello();
   simpleTodo.SayHi();
   Console.ReadKey();
  }
}
```

这个客户端代码很简单。这段代码没有什么特别之处。现在从公司的角度考虑:公司不与客户共享实际代码。相反，该公司告诉客户如何使用应用的功能。但是客户怎么知道你不打算从 2.0 版本开始使用`SayHello()`呢？一种方法是将此信息包含在用户手册中。但是还有一种替代方法。你可以利用属性的力量。从人类行为经常抵制变化的意义上来说，这是更好的。如果他们能用老方法做工作，很可能他们会懒得去测试新方法。以下是一个示例:

```cs
class SimpleTodo
{
 [ObsoleteAttribute("This method is obsolete.Call SayHi() instead.")]
 public void SayHello()
 {
  Console.WriteLine("Hello, Reader!");
 }

 public void SayHi()
 {
  Console.WriteLine("Hi, Reader!");
  Console.WriteLine("This is the latest method.");
 }
}
```

现在，相同的客户端代码可以判断出`SayHello()`已经过时，客户端应该使用`SayHi()`而不是这个旧方法。图 3-1 是来自 Visual Studio IDE 的截图。

![img/513659_1_En_3_Fig1_HTML.jpg](img/513659_1_En_3_Fig1_HTML.jpg)

图 3-1

`SayHello()`方法已经过时

## 摘要

罗伯特·c·马丁(Robert C. Martin)的名著《干净的代码》(Clean Code)(Pearson Education，Inc .)告诉我们，“*的评论总是失败的。我们必须拥有它们，因为没有它们我们总是不知道如何表达自己，但使用它们并不是值得庆祝的事情。这本书继续写道:*“每次你用代码表达自己的时候，你都应该拍拍自己的背。每次写评论都要做鬼脸，感受自己表达能力的失败。”安德鲁·亨特和戴维·托马斯写的另一本伟大的书《实用程序员》告诉我们:“*程序员被教导要注释他们的代码:好的代码有很多注释。不幸的是，从来没有人教过他们为什么代码需要注释:糟糕的代码需要大量的注释。”***

你可能会也可能不会总是同意这些想法，你会找到能指出正反两面的人。甚至这些书也展示了一些好的和不好的评论的好例子。

有很多实际代码很难理解的例子。在这种情况下，一些维护良好的注释可以帮助第一次阅读/开发的人。对我来说，将鼠标悬停在内置函数上有助于更好地理解它。例如，在本书的许多例子中，我已经生成了一些随机数。有一些重载的方法来完成这个活动。我经常使用下面的形式。相关的注释对于我理解这个方法是如何工作的很简单。我挑选了以下与特定版本的`Next`方法相关联的内置注释。

```cs
//
// Summary:
//     Returns a non-negative random integer that is less than the
//     specified maximum.
//
// Parameters:
//   maxValue:
//     The exclusive upper bound of the random number to be generated.
//     maxValue must
//     be greater than or equal to 0.
//
// Returns:
//     A 32-bit signed integer that is greater than or equal to 0, and less
//     than maxValue;
//     that is, the range of return values ordinarily includes 0 but not
//     maxValue. However,
//     if maxValue equals 0, maxValue is returned.
//
// Exceptions:
//   T:System.ArgumentOutOfRangeException:
//     maxValue is less than 0.
public virtual int Next(int maxValue);
```

这就是我建议您在代码中放置注释之前仔细查看并进行更多分析的原因。当它们真正有益时使用它们。当你的代码通过同行评审时，你会更好地了解什么是有用的。

**Note**

你应该小心。当您看到不再使用的方法或变量时，一行注释代码会变得更糟。当您使用的注释没有贴近实际代码时，也会带来麻烦。在最坏的情况下，你可能会看到给你错误信息的评论。无论如何，你都不应该让不好的或者不必要的评论出现在你的应用中。

最后一点:注释并不总是用来描述代码。您也可以在应用中看到注释掉的代码。保留注释掉的代码不是推荐的做法。但是为了进一步演示，我在书中使用了一些注释代码。例如，我可能会指出调用方法的另一种方式。有时我会保留可能输出的注释代码，以向您展示为什么这是正确的或不正确的。但是根据专家的建议，我不喜欢在企业应用中看到注释代码。这是因为如果需要，你总是可以通过一个源代码版本管理工具如`Git`或`SVN`找到旧代码。

简而言之，本章讨论了以下问题:

*   什么是代码注释？

*   有哪些不同类型的评论？

*   为什么好的评论是有益的？

*   为什么不必要的评论是不好的，你如何避免它们？

*   如何避免使用 C# 属性的普通注释？