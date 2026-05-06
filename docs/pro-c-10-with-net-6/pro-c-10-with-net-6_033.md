# LINQ 专用编程结构

支持 LINQ 的`编程结构`。在学习本章的过程中，你会发现隐式类型局部变量、对象初始化语法、Lambda 表达式、扩展方法和匿名类型都非常有用（有时甚至是必需的）。

在回顾了这些支持性基础设施之后，本章的其余部分将向你介绍 LINQ 编程模型及其在 .NET 平台中的作用。在这里，你将了解查询运算符和查询表达式的作用，它们允许你定义语句来查询数据源以生成所需的结果集。在此过程中，你将构建许多 LINQ 示例，这些示例与数组以及各种集合类型（泛型和非泛型）中包含的数据进行交互，并了解代表 LINQ to Objects API 的程序集、命名空间和类型。

> **注意** 本章中的信息是本书后续章节（包括第 15 章的并行 LINQ 和第 21 章至第 23 章的 Entity Framework Core）的基础。

## LINQ 专用编程结构

从高层次来看，LINQ 可以理解为一种强类型查询语言，直接嵌入到 C# 的语法中。使用 LINQ，你可以构建任意数量的表达式，这些表达式的外观和感觉类似于数据库 SQL 查询。然而，LINQ 查询可以应用于任意数量的数据存储，包括与字面关系数据库无关的存储。

> **注意** 尽管 LINQ 查询看起来与 SQL 查询相似，但语法*并不*相同。事实上，许多 LINQ 查询的格式似乎与类似的数据库查询完全相反！如果你试图将 LINQ 直接映射到 SQL，你肯定会感到沮丧。为了保持清醒，我建议你尽量将 LINQ 查询视为独特的语句，它们只是“碰巧看起来像”SQL。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_13`](https://doi.org/10.1007/978-1-4842-7869-7_13)

##### 第 13 章：LINQ to Objects

当 LINQ 在 3.5 版本中首次引入 .NET 平台时，C# 和 VB 语言都扩展了许多新的编程结构，用于支持 LINQ 技术集。具体来说，C# 语言使用了以下以 LINQ 为核心的核心特性：

- 隐式类型局部变量
- 对象/集合初始化语法
- Lambda 表达式
- 扩展方法
- 匿名类型

这些特性已经在本书的各个章节中详细探讨过。然而，为了顺利开始，让我们依次快速回顾每个特性，以确保我们都处于正确的思维模式中。

> **注意** 由于以下各节是对本书其他部分所涵盖内容的回顾，因此我没有为此内容包含 C# 代码项目。

###### 局部变量的隐式类型

在第 3 章中，你了解了 C# 的 `var` 关键字。此关键字允许你定义局部变量，而无需显式指定底层数据类型。然而，该变量是强类型的，因为编译器将根据初始赋值确定正确的数据类型。回顾第 3 章中的这个代码示例：

```csharp
static void DeclareImplicitVars()
{
    // 隐式类型局部变量。
    var myInt = 0;
    var myBool = true;
    var myString = "Time, marches on...";

    // 打印底层类型。
    Console.WriteLine("myInt is a: {0}", myInt.GetType().Name);
    Console.WriteLine("myBool is a: {0}", myBool.GetType().Name);
    Console.WriteLine("myString is a: {0}", myString.GetType().Name);
}
```

在使用 LINQ 时，这种语言特性很有帮助，并且通常是必需的。正如你将在本章中看到的，许多 LINQ 查询将返回一个数据类型序列，这些类型在编译时是未知的。鉴于底层数据类型在应用程序编译之前是未知的，你显然无法显式声明变量！

###### 对象和集合初始化语法

第 5 章探讨了对象初始化语法的作用，它允许你创建一个类或结构变量，并一次性设置其任意数量的公共属性。结果是一种紧凑（但仍然易于阅读）的语法，可用于使对象准备好使用。另外，从第 10 章回顾一下，C# 语言允许你使用类似的语法来初始化对象集合。考虑以下代码片段，它使用集合初始化语法来填充一个 `Rectangle` 对象的 `List<T>`，每个对象维护两个 `Point` 对象来表示一个 (x,y) 位置：

```csharp
List<Rectangle> myListOfRects = new List<Rectangle>
{
    new Rectangle {TopLeft = new Point { X = 10, Y = 10 },
                   BottomRight = new Point { X = 200, Y = 200 }},
    new Rectangle {TopLeft = new Point { X = 2, Y = 2 },
                   BottomRight = new Point { X = 100, Y = 100 }},
    new Rectangle {TopLeft = new Point { X = 5, Y = 5 },
                   BottomRight = new Point { X = 90, Y = 75 }}
};
```

虽然你永远不必使用集合/对象初始化语法，但这样做会使代码库更紧凑。此外，这种语法与局部变量的隐式类型结合使用时，允许你声明一个匿名类型，这在创建 LINQ 投影时非常有用。你将在本章后面了解 LINQ 投影。

###### Lambda 表达式

C# Lambda 运算符 (`=>`) 在第 12 章中已全面探讨。回顾一下，此运算符允许你构建一个 Lambda 表达式，该表达式可以在你调用需要强类型委托作为参数的方法时使用。Lambda 极大地简化了你使用委托的方式，因为它们减少了你必须手动编写的代码量。回顾一下，Lambda 表达式可以分解为以下用法：

```
( ArgumentsToProcess ) => { StatementsToProcessThem }
```

在第 12 章中，我向你介绍了如何使用三种不同的方法与泛型 `List<T>` 类的 `FindAll()` 方法进行交互。在使用原始的 `Predicate<T>` 委托和 C# 匿名方法之后，你最终使用以下 Lambda 表达式得到了（极其简洁的）迭代：

```csharp
static void LambdaExpressionSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });

    // C# lambda 表达式。
    List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);

    Console.WriteLine("Here are your even numbers:");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```

在处理 LINQ 的底层对象模型时，Lambda 将非常有用。你很快就会知道，C# LINQ 查询运算符只是对名为 `System.Linq.Enumerable` 的类上的真正方法的一种简写表示法。这些方法通常需要委托（特别是 `Func<>` 委托）作为参数，用于处理你的数据以生成正确的结果集。使用 Lambda，你可以简化代码并让编译器推断底层委托。

###### 扩展方法

C# 扩展方法允许你向现有类添加新功能，而无需创建子类。同样，扩展方法允许你向密封类和结构添加新功能，这些



`could never be subclassed in the first place.` 回顾第 [11](https://doi.org/10.1007/978-1-4842-7869-7_11) 章，当你编写扩展方法时，第一个参数需要用 `this` 关键字修饰，并标记要扩展的类型。同时还要记住，扩展方法必须始终在静态类中定义，因此也必须使用 `static` 关键字声明。示例如下：

```csharp
namespace MyExtensions;

static class ObjectExtensions
{
    // 为 System.Object 定义一个扩展方法。
    public static void DisplayDefiningAssembly(this object obj)
    {
        Console.WriteLine("{0} lives here:\n\t->{1}\n", obj.GetType().Name,
            Assembly.GetAssembly(obj.GetType()));
    }
}
```

要使用此扩展，应用程序必须导入定义该扩展的命名空间（并可能需要添加对外部程序集的引用）。此时，只需导入定义命名空间，然后编写代码即可。

```csharp
// 由于所有类型都扩展自 System.Object，因此所有类和结构
// 都可以使用此扩展。
int myInt = 12345678;
myInt.DisplayDefiningAssembly();

System.Data.DataSet d = new System.Data.DataSet();
d.DisplayDefiningAssembly();
```

在使用 LINQ 时，你几乎不需要手动构建自己的扩展方法。然而，在创建 LINQ 查询表达式时，你会用到许多由微软预先定义的扩展方法。事实上，每个 C# LINQ 查询运算符都是对底层扩展方法进行手动调用的简写形式，这些扩展方法通常由 `System.Linq.Enumerable` 工具类定义。

###### 匿名类型

我想快速回顾的最后一个 C# 语言特性是匿名类型，该特性在第 [11](https://doi.org/10.1007/978-1-4842-7869-7_11) 章中已探讨过。此特性允许编译器根据一组提供的名称-值对，在编译时生成一个新的类定义，从而快速建模数据的“形状”。回顾一下，这种类型将基于值语义构建，并且 `System.Object` 的每个虚方法都会被相应地重写。要定义匿名类型，请声明一个隐式类型变量，并使用对象初始化语法指定数据的形状。

```csharp
// 创建一个由另一个匿名类型组成的匿名类型。
var purchaseItem = new {
    TimeBought = DateTime.Now,
    ItemBought =
        new {Color = "Red", Make = "Saab", CurrentSpeed = 55},
    Price = 34.000};
```

当你希望动态投影出新的数据形式时，LINQ 会频繁使用匿名类型。例如，假设你有一个 `Person` 对象的集合，并希望使用 LINQ 获取每个人的年龄和社会安全号码信息。通过 LINQ 投影，你可以让编译器生成一个包含所需信息的新匿名类型。

##### 理解 LINQ 的作用

以上是对使 LINQ 发挥魔力的 C# 语言特性的快速回顾。然而，为什么首先要有 LINQ 呢？作为软件开发人员，我们很难否认大量编程时间都花在了获取和操作数据上。说到“数据”，我们很容易立刻联想到关系数据库中的信息。但另一个常见的数据来源是 XML 文档或简单的文本文件。

除了这两个常见的信息存放位置，数据还可以在许多其他地方找到。例如，假设你有一个包含 300 个整数的数组或泛型 `List<T>` 类型，并且想要获取满足特定条件的子集（例如，容器中仅奇数或偶数成员、仅质数、仅大于 50 的非重复数字）。或者，你可能正在使用反射 API，并且需要仅获取一个 `Types` 数组中所有派生自某个父类的类的元数据描述。确实，数据*无处不在*。

在 .NET 3.5 之前，与不同类型的数据交互要求程序员使用非常多样化的 API。



##### 排版后的内容

考虑表 13-1，该表说明了用于访问各种类型数据的几种常见 API（我相信你还能想到许多其他示例）。

**表 13-1.** 操作各种类型数据的方式

| 你想要的数据 | 如何获取它 |
| --- | --- |
| 关系型数据 | `System.Data.dll`，`System.Data.SqlClient.dll`等 |
| XML 文档数据 | `System.Xml.dll` |
| 元数据表 | `System.Reflection`命名空间 |
| 对象集合 | `System.Array`以及`System.Collections`/`System.Collections.Generic`命名空间 |

当然，这些数据处理方法本身并没有问题。事实上，你可以（并且将会）直接使用`ADO.NET`、XML 命名空间、反射服务以及各种集合类型。然而，基本问题在于，这些 API 中的每一个都是独立的孤岛，在集成方面提供的支持很少。诚然，有可能（例如）将`ADO.NET DataSet`保存为 XML，然后通过`System.Xml`命名空间对其进行操作，但数据处理仍然相当不对称。

`LINQ` API 旨在提供一种一致、对称的方式，使程序员能够获取和操作广义上的“数据”。使用`LINQ`，你可以直接在 C#编程语言中创建称为*查询表达式*的构造。这些查询表达式基于众多查询运算符，这些运算符被有意设计成看起来和感觉上类似于（但不完全相同）`SQL`表达式。

然而，关键在于，查询表达式可用于与多种类型的数据进行交互——甚至包括与关系数据库无关的数据。严格来说，“`LINQ`”是用于描述这种整体数据访问方法的术语。但是，根据你在何处应用`LINQ`查询，你会遇到各种术语，例如：

*   **`LINQ to Objects`**：此术语指将`LINQ`查询应用于数组和集合的行为。
*   **`LINQ to XML`**：此术语指使用`LINQ`操作和查询 XML 文档的行为。
*   **`LINQ to Entities`**：`LINQ`的这一方面允许你在`ADO.NET Entity Framework (EF) Core` API 中使用`LINQ`查询。
*   **`Parallel LINQ`（又称`PLINQ`）**：这允许对从`LINQ`查询返回的数据进行并行处理。

如今，`LINQ`是.NET 基类库、托管语言以及 Visual Studio 本身不可或缺的一部分。

## `LINQ`表达式是强类型的

还需要指出的是，`LINQ`查询表达式（与传统的`SQL`语句不同）是*强类型*的。因此，C#编译器会保持诚实，并确保这些表达式在语法上是良好形成的。像 Visual Studio 和 Visual Studio Code 这样的工具可以使用元数据来实现诸如 IntelliSense、自动完成等有用的功能。

## 核心`LINQ`程序集

`LINQ`程序集包含在`System.Linq`命名空间中，该命名空间由.NET Framework 作为隐式全局 using 提供。

## 将`LINQ`查询应用于基本数组

为了开始研究`LINQ to Objects`，让我们构建一个应用程序，将`LINQ`查询应用于各种数组对象。创建一个名为`LinqOverArray`的控制台应用程序项目，并在`Program.cs`文件中定义一个名为`QueryOverStrings()`的静态辅助方法。在此方法中，创建一个包含六个左右你喜欢的项目的字符串数组（这里，我列出了我库中的一批视频游戏）。确保至少有两个条目包含数值，并且有一些条目包含嵌入的空格。

```csharp
static void QueryOverStrings()
{
    // Assume we have an array of strings.
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
}
```

现在，更新`Program.cs`以调用`QueryOverStrings()`。

```csharp
Console.WriteLine("***** Fun with LINQ to Objects *****\n");
QueryOverStrings();
Console.ReadLine();
```

当你拥有任何数组数据时，通常需要根据给定的条件提取一个子集项。



