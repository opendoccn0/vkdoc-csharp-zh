# 第 12 章

![image](img/image01666.jpeg)

## LINQ to Objects

无论你使用`.NET`平台创建何种类型的应用程序，你的程序在运行时肯定需要访问某种形式的数据。可以肯定的是，数据可以在许多位置找到，包括`XML`文件、关系数据库、内存中的集合以及原始数组。从历史上看，根据所述数据的位置，程序员需要使用不同且不相关的`API`。语言集成查询（`LINQ`）技术集最初在`.NET 3.5`中引入，它提供了一种简洁、对称且强类型的方式来访问各种数据存储。在本章中，你将通过关注`LINQ to Objects`来开始对`LINQ`的研究。

在深入探讨`LINQ to Objects`之前，本章的第一部分将快速回顾支持`LINQ`的关键`C#`编程结构。在学习本章的过程中，你会发现隐式类型局部变量、对象初始化语法、`Lambda`表达式、扩展方法和匿名类型非常有用（有时甚至是必需的）。

在回顾了这些支持性基础设施之后，本章的其余部分将向你介绍`LINQ`编程模型及其在`.NET`平台中的作用。在这里，你将了解查询运算符和查询表达式的作用，它们允许你定义将查询数据源以产生请求结果集的语句。在此过程中，你将构建许多`LINQ`示例，这些示例与数组以及各种集合类型（泛型和非泛型）中包含的数据进行交互，并理解代表`LINQ to Objects API`的程序集、命名空间和类型。

![Image](img/image01664.jpeg) **注意** 本章的信息是本书后续章节的基础，这些章节将研究其他`LINQ`技术，包括`LINQ to XML`（第 24 章）、并行`LINQ`（第 19 章）和`LINQ to Entities`（第 23 章）。

## LINQ 特定的编程结构

从高层次来看，`LINQ`可以被理解为一种强类型查询语言，直接嵌入到`C#`的语法中。使用`LINQ`，你可以构建任意数量的表达式，这些表达式的外观和感觉类似于数据库`SQL`查询。然而，`LINQ`查询可以应用于任意数量的数据存储，包括与字面关系数据库完全无关的存储。

![Image](img/image01664.jpeg) **注意** 尽管`LINQ`查询看起来类似于`SQL`查询，但语法*并不*相同。事实上，许多`LINQ`查询看起来与类似的数据库查询格式完全相反！如果你试图将`LINQ`直接映射到`SQL`，你肯定会感到沮丧。为了保持理智，我建议你尽量将`LINQ`查询视为独特的语句，它们只是“碰巧看起来”类似于`SQL`。

当`LINQ`在`.NET 3.5`版本中首次引入`.NET`平台时，`C#`和`VB`语言都扩展了大量新的编程结构，以支持`LINQ`技术集。具体来说，`C#`语言使用了以下核心的`LINQ`中心特性：

*   隐式类型局部变量

*   对象/集合初始化语法

*   `Lambda`表达式

*   扩展方法

*   匿名类型

这些特性已在本书各章节中详细探讨过。不过，为了开个好头，让我们快速回顾一下每个特性，以确保大家思路一致。

![图片](img/image01664.jpeg) **注意** 由于以下各节是对本书其他部分内容的回顾，因此我没有为此内容提供`C#`代码项目。

### 局部变量的隐式类型

在第 3 章中，你学习了`C#`的`var`关键字。该关键字允许你在不显式指定底层数据类型的情况下定义局部变量。然而，该变量是强类型的，因为编译器会根据初始赋值来确定正确的数据类型。回顾第 3 章中的以下代码示例：

```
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

在使用`LINQ`时，这个语言特性很有帮助，并且通常是必需的。正如你将在本章中看到的，许多`LINQ`查询会返回一个数据类型序列，这些类型直到编译时才能确定。鉴于底层数据类型直到应用程序编译时才知道，你显然无法显式声明一个变量！

### 对象和集合初始化语法

第 5 章探讨了对象初始化语法的作用，它允许你一次性创建一个类或结构变量，并设置其任意数量的公共属性。最终结果是一种简洁（但仍然易于阅读）的语法，可用于让你的对象准备好使用。同样，回顾第 9 章，`C#`语言允许你使用类似的语法来初始化对象集合。考虑以下代码片段，它使用集合初始化语法来填充一个`Rectangle`对象的`List<T>`，每个`Rectangle`对象维护两个`Point`对象来表示一个 (x, y) 位置：

```
List<Rectangle> myListOfRects = new List<Rectangle>
{
  new Rectangle {TopLeft = new Point { X = 10, Y = 10 },
                 BottomRight = new Point { X = 200, Y = 200}},
  new Rectangle {TopLeft = new Point { X = 2, Y = 2 },
                 BottomRight = new Point { X = 100, Y = 100}},
  new Rectangle {TopLeft = new Point { X = 5, Y = 5 },
                 BottomRight = new Point { X = 90, Y = 75}}
};
```

虽然你从不强制要求使用集合/对象初始化语法，但这样做会使代码库更紧凑。此外，这种语法与局部变量的隐式类型结合使用时，允许你声明一个匿名类型，这在创建`LINQ`投影时非常有用。你将在本章后面了解`LINQ`投影。

### Lambda 表达式

`C#` `Lambda`运算符 (`=>`) 在第 10 章中已全面探讨过。回顾一下，该运算符允许你构建一个`Lambda`表达式，可以在任何需要将强类型委托作为参数传递给方法时使用。`Lambda`极大地简化了你使用`.NET`委托的方式，因为它们减少了你需要手动编写的代码量。回顾一下，`Lambda`表达式可以分解为以下用法：

```
( 要处理的参数 ) => { 处理它们的语句 }
```

在第 10 章中，我向你展示了如何使用三种不同的方法与泛型`List<T>`类的`FindAll()`方法进行交互。在使用原始的`Predicate<T>`委托和`C#`匿名方法之后，你最终得到了以下（极其简洁的）迭代，它使用了以下`Lambda`表达式：

```
static void LambdaExpressionSyntax()
{
  // 创建一个整数列表。
  List<int> list = new List<int>();
  list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

  // C# lambda 表达式。
  List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);

  Console.WriteLine("以下是你的偶数：");
  foreach (int evenNumber in evenNumbers)
  {
    Console.Write("{0}\t", evenNumber);
  }
  Console.WriteLine();
}
```

在处理`LINQ`的底层对象模型时，`Lambda`将非常有用。你很快就会发现，`C#` `LINQ`查询运算符仅仅是调用名为`System.Linq.Enumerable`的类上真正方法的简写符号。这些方法通常总是需要委托（特别是`Func<>`委托）作为参数，用于处理你的数据以产生正确的结果集。使用`Lambda`，你可以简化代码并让编译器推断底层委托。

### 扩展方法

`C#`扩展方法允许你向现有类添加新功能，而无需创建子类。同样，扩展方法允许你向密封类和结构添加新功能，这些类和结构从一开始就无法被继承。回顾第 11 章，当你编写扩展方法时，第一个参数使用`this`关键字限定，并标记正在扩展的类型。还要记住，扩展方法必须始终在静态类中定义，因此也必须使用`static`关键字声明。示例如下：

# C# 扩展方法与匿名类型

```csharp
namespace MyExtensions
{
  static class ObjectExtensions
  {
    // 为 System.Object 定义一个扩展方法。
    public static void DisplayDefiningAssembly(this object obj)
    {
      Console.WriteLine("{0} 位于此处:\n\t->{1}\n", obj.GetType().Name,
        Assembly.GetAssembly(obj.GetType()));
    }
  }
}
```

要使用此扩展，应用程序必须导入定义该扩展的命名空间（并可能需要添加对外部程序集的引用）。此时，只需导入定义命名空间并编写代码即可。

```csharp
static void Main(string[] args)
{
  // 由于所有内容都扩展了 System.Object，因此所有类和结构
  // 都可以使用此扩展。
  int myInt = 12345678;
  myInt.DisplayDefiningAssembly();

  System.Data.DataSet d = new System.Data.DataSet();
  d.DisplayDefiningAssembly();
  Console.ReadLine();
}
```

在使用 LINQ 时，你很少（如果有的话）需要手动构建自己的扩展方法。然而，当你创建 LINQ 查询表达式时，你实际上会使用许多已由 Microsoft 定义的扩展方法。事实上，每个 C# LINQ 查询运算符都是对底层扩展方法进行手动调用的简写符号，这些扩展方法通常由 `System.Linq.Enumerable` 工具类定义。

## 匿名类型

我想快速回顾的最后一个 C# 语言特性是匿名类型，这在第 11 章中探讨过。此特性可用于快速建模数据的“形状”，它允许编译器在编译时根据提供的一组名称-值对生成一个新的类定义。回顾一下，这种类型将使用基于值的语义组成，并且 `System.Object` 的每个虚方法都将被相应地重写。要定义一个匿名类型，声明一个隐式类型变量，并使用对象初始化语法指定数据的形状。

```csharp
// 创建一个由另一个匿名类型组成的匿名类型。
var purchaseItem = new {
  TimeBought = DateTime.Now,
  ItemBought = new {Color = "红色", Make = "萨博", CurrentSpeed = 55},
  Price = 34.000};
```